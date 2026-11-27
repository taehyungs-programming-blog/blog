---
layout: default
title: "SSE로 만든 실시간 기상악화 알림 정리"
parent: "Backend"
nav_order: 23
permalink: "/(backend)/woowahan-sse-weather-alert/"
---

# SSE로 만든 실시간 기상악화 알림 정리

- 출처: [비가 오면 사장님이 먼저 압니다: SSE로 만든 실시간 기상악화 알림](https://techblog.woowahan.com/28139/)
  (우아한형제들 기술 블로그, 이림아 / 파트너셀프서비스팀, 2026-11-10)

## SSE(Server-Sent Events)란

서버가 클라이언트에게 **HTTP 연결 하나로 이벤트를 계속 밀어주는**
웹 표준 기술이다 (HTML 표준, 브라우저 `EventSource` API).

- **받기 전용**이다. 서버 → 클라이언트 단방향
- 클라이언트가 서버에 보낼 게 있으면 별도 HTTP 요청을 쓴다
  (이 글의 ACK API, 상태 조회 API가 그 예)

### 핵심: 끝나지 않는 GET 응답

일반 GET은 응답 본문을 다 보내면 끝난다.

```text
요청 → 응답 헤더 + 본문 전체 → 응답 끝
```

SSE는 서버가 응답 헤더만 보내고 본문을 **끝내지 않는다**.
이벤트가 생길 때마다 열린 본문에 텍스트를 이어 쓴다.

```text
요청 → 응답 헤더 (200, text/event-stream)
     → 본문 일부 "event: weather\ndata: ...\n\n"
     → (몇 분 뒤) 본문 일부 ...
     → (계속) ...
```

- 새 요청이 아니라 **처음 GET 하나의 응답이 계속 이어지는 것**이다
- 브라우저는 본문이 도착하는 대로 읽고, 빈 줄마다 이벤트 하나로 처리한다
- 연결이 끊기면 브라우저가 자동으로 재연결한다

```mermaid
sequenceDiagram
  participant C as Client (EventSource)
  participant S as Server
  C->>S: GET /events
  S-->>C: 200 OK (Content-Type: text/event-stream)
  Note over C,S: 응답을 끝내지 않고 연결 유지
  S-->>C: event: weather / data: {...}
  S-->>C: : heartbeat (주기적)
  S-->>C: event: weather / data: {...}
  Note over C,S: 연결 끊김
  C->>S: retry 후 자동 재연결 (Last-Event-ID 헤더)
```

직접 확인: `-N`(버퍼링 끔)을 주면 응답이 끝나지 않고
이벤트가 올 때마다 한 줄씩 찍힌다.

```bash
curl -N -H "Accept: text/event-stream" https://example.com/events
```

이 구조 때문에 이 글에서 따로 처리한 것들:

| 처리 | 이유 |
| --- | --- |
| Nginx `proxy_buffering off` | 켜져 있으면 Nginx가 본문을 모아두고 바로 안 넘김 |
| 30초 heartbeat | 오래 조용하면 ALB·Nginx가 유휴 연결로 보고 끊음 |
| 연결 수 상한 | 접속자 수만큼 연결이 계속 열려 메모리·포트를 점유 |

### 메시지 형식

텍스트 기반이고, 빈 줄 하나가 이벤트 하나의 끝이다.

```text
id: 42             # 이벤트 ID (재연결 시 Last-Event-ID 헤더로 전송됨)
retry: 5000        # 재연결 대기 시간(ms)
event: weather     # 이벤트 종류 (생략 시 message)
data: {"shopOwnerNumber": 123}
                   # 빈 줄 = 이벤트 끝
: ping             # ':'로 시작하면 주석. heartbeat 용도로 씀
```

### 브라우저 사용 예

```js
const es = new EventSource('/events');
es.addEventListener('weather', (e) => {
  const data = JSON.parse(e.data);
  // 최신 상태 재조회 등
});
es.onerror = () => { /* 브라우저가 자동 재연결 시도 */ };
```

### 서버 예 (Spring WebFlux)

```java
@GetMapping(value = "/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> events() {
    return sink.asFlux()
        .map(data -> ServerSentEvent.builder(data).event("weather").build());
}
```

### 특징

| 항목 | 내용 |
| --- | --- |
| 방향 | 서버 → 클라이언트 **단방향** (받기 전용) |
| 프로토콜 | 일반 HTTP. 기존 인증·로드밸런서·프록시 그대로 사용 |
| 데이터 | UTF-8 텍스트만 (바이너리 불가) |
| 재연결 | 브라우저가 자동 처리 (`retry`, `Last-Event-ID`) |
| 연결 수 제한 | HTTP/1.1에서 브라우저당 도메인별 약 6개. HTTP/2는 완화 |
| 전달 보장 | 없음. 끊긴 동안의 이벤트는 서버가 따로 보관해야 함 |

### 그동안 잘 안 쓰인 이유

HTTP는 원래 TCP 위에서 돌고, HTTP/1.1(1997)의 chunked 전송부터
기술적으로는 가능했다. 그런데도 널리 안 쓰인 이유:

1. **IE 미지원**
   - `EventSource`는 IE에서 끝까지 지원 안 됨
   - 엣지도 2020년 크로미움 전환 후에야 지원
2. **서버 모델 비용**
   - 전통적인 서블릿/톰캣은 요청 하나가 스레드 하나를 점유
   - 연결 1만 개 = 스레드 1만 개가 대기
   - Netty, Node.js, WebFlux 같은 논블로킹 서버가 보편화되며 해소
3. **HTTP/1.1 연결 수 제한**
   - 도메인당 약 6개라 SSE 탭 여러 개가 다른 요청을 막음
   - HTTP/2 멀티플렉싱으로 해결
4. **중간 장비 문제**
   - 프록시·로드밸런서가 응답을 버퍼링하거나 유휴 연결을 끊음
5. **WebSocket이 같은 시기(2011) 표준화**
   - "실시간 = WebSocket"으로 자리잡아 단방향에도 WebSocket을 씀

지금은 많이 쓴다.

- ChatGPT, Claude 같은 LLM API의 응답 스트리밍이 SSE다
- 알림, 진행률, 로그 스트리밍 등에 쓴다

### WebSocket 대비 장점

1. **그냥 HTTP다**
   - 기존 인증(쿠키, 토큰), 로그, 지표, LB, WAF 설정을 그대로 사용
   - WebSocket은 HTTP Upgrade 후 별도 프로토콜이라
     프록시 설정·인증·로그를 따로 챙겨야 함
   - **이 글이 SSE를 고른 가장 큰 이유**
2. **재연결 내장**
   - `EventSource`가 자동 재연결, 서버가 `retry`로 간격 지정
   - `Last-Event-ID`로 마지막 수신 이벤트 전달
   - WebSocket은 재연결·백오프·상태 복구를 직접 구현
3. **프로토콜이 단순**
   - 텍스트 줄 + 빈 줄이 전부. `curl -N`으로 바로 디버깅
   - WebSocket은 프레임, ping/pong, close 핸드셰이크가 있음
4. **서버 구현이 가벼움**
   - Spring에서 `Flux`나 `SseEmitter`를 반환하면 끝
   - 별도 핸들러·세션 관리·메시지 라우팅 불필요
5. **HTTP/2와 잘 맞음**
   - 연결 하나에 여러 스트림을 실어 연결 수 부담이 적음
   - WebSocket over HTTP/2(RFC 8441)는 지원이 제한적이라
     대부분 TCP 연결을 따로 엶

### WebSocket과 비교

| 항목 | SSE | WebSocket |
| --- | --- | --- |
| 방향 | 단방향 (받기 전용) | 양방향 |
| 클라이언트→서버 | 별도 HTTP 요청 | 같은 연결로 전송 |
| 프로토콜 | HTTP | HTTP Upgrade 후 별도 프로토콜(`ws://`) |
| 재연결 | 내장 | 직접 구현 |
| 데이터 | 텍스트만 | 텍스트 + 바이너리 |
| 헤더 커스텀 | `EventSource`는 불가 (쿠키 인증이나 fetch 기반 구현 필요) | 핸드셰이크 때만 |
| 메시지 오버헤드 | 텍스트 필드라 약간 큼 | 프레임 헤더 2~14바이트 |
| 적합한 곳 | 알림, 피드, 진행률, LLM 스트리밍 | 채팅, 게임, 협업 편집 |

정리: 서버가 보내기만 하면 되는 곳은 SSE,
양방향으로 자주 주고받는 곳은 WebSocket.

> 이 섹션의 설명과 코드 예시는 원문이 아닌 일반 지식 기반으로 추가했다.

## 0. 배경

- 배민셀프서비스의 '임시배달지역 조정' 기능
  - 기상악화 시 배달 반경을 일시적으로 좁힘
- 문제: 파트너가 기상악화를 제때 알아야 하는데,
  서버가 먼저 알릴 방법이 없었음

## 1. 통신 방식 비교

| 방식 | 구조 | 한계 |
| --- | --- | --- |
| 폴링 | 클라이언트가 주기적으로 REST 조회 | 대상 선별 불가. 1.5만 명 × 30초 주기 = 초당 약 500건. 지연과 부하가 맞바뀜 |
| 롱 폴링 | 서버가 요청을 붙잡다가 이벤트 시 응답 | 응답마다 재요청, 놓친 이벤트 보관 부담 |
| WebSocket | 양방향 채널 | 필요한 건 단방향. 인증·로그·지표·프록시를 새로 챙겨야 함 |
| **SSE (채택)** | 끝나지 않는 GET (`text/event-stream`) | 기존 HTTP 인프라 그대로 사용 |

## 2. 전체 아키텍처

```mermaid
flowchart LR
  EXT[외부팀] -->|SNS| SQS[SQS]
  SQS --> SS[셀프서비스]
  SS -->|재발행| K[(Kafka)]
  K -->|groupId A| PA[Pod A]
  K -->|groupId B| PB[Pod B]
  K -->|groupId C| PC[Pod C]
  PA -->|SSE 신호| BR[브라우저]
  PB -.->|연결 없음: 버림| X1((" "))
  PC -.->|연결 없음: 버림| X2((" "))
  BR -->|REST 재조회| API[상태 조회 API]
```

- 연결이 어느 파드에 붙었는지 알 수 없음
  → 모든 파드에 보내고, 연결이 있는 파드만 전달
- SQS 대신 Kafka를 쓴 이유: 모든 파드가 같은 메시지를 받아야 함
  - groupId를 공유하면 파드끼리 메시지를 나눠 가짐
  - 그래서 파드마다 다른 groupId 사용
- 파티션 키: 파트너 번호

## 3. Reactor Sink 구조

- 파트너 번호를 키로 **파트너당 Sink 하나**
- `multicast` → 여러 탭·기기 동시 구독 허용
- `Flux`로 변환해 SSE 응답으로 반환
- 구독자가 모두 빠지면 Sink 정리
- 구독자가 없는 파트너에게 이벤트가 오면 Sink를 만들지 않고 즉시 실패
  (메모리 누수 방지)
- 느린 수신자: `directBestEffort` → 밀린 이벤트는 버림

## 4. Nginx 사이드카 설정

| 설정 | 역할 |
| --- | --- |
| `proxy_buffering off` | 응답을 모으지 않고 즉시 전달 |
| `proxy_buffer_size` | 연결당 버퍼. 연결 수만큼 곱해짐 |
| `proxy_read_timeout` | 무응답 시 끊는 시간. heartbeat 주기보다 길게 |
| `limit_conn` | 동시 연결 상한. 초과 시 새 연결만 503 |

수치:

- 연결당 메모리 약 **43KB** (환경마다 측정 필요)
- 파드당 최대 연결 수 = 사이드카 메모리 ÷ 연결당 메모리
- 상한이 없으면 커널 포트(약 28K)가 먼저 고갈 → 502

상한이 필요한 이유 (OOM 악순환):

```mermaid
flowchart LR
  A[메모리 부족] --> B[OOM killer가<br/>Nginx 워커 종료]
  B --> C[전체 연결 끊김]
  C --> D[브라우저가 retry 후<br/>일제히 재연결]
  D --> A
```

기타:

- 로그 레벨 조정으로 연결 수에 비례하는 로그량 억제
- 트레이싱 로그는 비동기 저장 (DB 부하가 알림 경로에 영향 X)

## 5. 연결 생명주기

| 항목 | 값 |
| --- | --- |
| heartbeat | **30초** (ALB·Nginx 유휴 연결 정리 회피) |
| `retry` 지터 | 연결마다 **3~10초** 랜덤 |
| 백오프 | 프론트에서 지수 증가 + 최대 횟수 초과 시 중단 |
| 최대 연결 유지 시간 | 주기적 강제 종료 → 재연결 유도 |
| 평균 연결 수명 | 약 22분 (4개월 모니터링) |
| 최대 연결 수명 | 약 15일 (PC를 안 끈 경우) |
| 종료 사유 | 대부분 CANCEL, ON_ERROR 0건 |

- 지터는 **분산**, 백오프는 **제동**. 둘 다 있어야 재연결 폭주를 막음
- 종료 신호 없이 사라진 연결은 서버가 구별 불가
  → 최대 유지 시간으로 주기적 정리

## 6. Zero-payload 이벤트

- 이벤트에 상태를 싣지 않고 **식별자만** 전송
  (예: `shopOwnerNumber`, `uuid`)
- 프론트는 신호를 받으면 REST API로 최신 상태 조회
- 효과
  - 유실·순서 역전이 있어도 마지막 이벤트 하나만 도착하면 최신 상태
  - 서버가 이벤트 보관·재전송할 필요 없음

```mermaid
sequenceDiagram
  participant P as Pod (Sink)
  participant B as 브라우저
  participant API as REST API
  participant C as 캐시 (TTL 30s)
  P-->>B: SSE event (shopOwnerNumber, uuid)
  B->>API: ACK (uuid)
  B->>API: 최신 상태 조회
  API->>C: 캐시 확인
  alt 캐시 hit
    C-->>API: 상태
  else 캐시 miss
    API->>API: 원본 조회 후 캐시 저장
  end
  API-->>B: 최신 상태
```

- 조회 부담 → 파트너·가게 단위 캐시 **TTL 30초**
  - 여러 탭, 연속 이벤트, 지역 단위 동시 발생을 한 번의 조회로 합침
  - 조회가 몰리는 시점: 이벤트 발생 순간, 재연결 시

## 7. 추적과 ACK

- 이벤트 생성 시 UUID 부여
  → SNS · SQS · Kafka · Sink · 브라우저까지 같은 키로 추적
- 프론트는 수신 후 ACK API 호출
- ACK 유무로 구분
  - ACK 없음: 알림을 못 받음
  - ACK 있음 + 설정 없음: 받았지만 조치 안 함

## 8. 결론과 트레이드오프

| 선택 | 얻은 것 | 대가 |
| --- | --- | --- |
| SSE (단방향) | 기존 인프라 재사용 | 클라이언트→서버 불가 |
| 유실 허용 (정책) | 복구·순서 보장·백프레셔 단순화 | 결제·정산 등 무손실 요구엔 부적합 |
| zero-payload | 유실·순서 문제 동시 해결 | 조회 증가, 외부 API 부하 전이 |
| 밀리면 버림 | 메모리 증가·타 파트너 지연 방지 | (최근 30일 실제 버린 건 0건) |
| 연결 상한 503 | OOM 악순환 차단 | 상한 초과 시 신규 연결 거부 |

핵심:

- SSE는 **빠른 알림 채널**이지 **반드시 도달하는 채널**이 아니다
- 최종 상태 일관성은 REST 재조회가 담당한다
- 양방향이 필요하면 WebSocket,
  유실 불가면 도착 확인·재전송이 있는 다른 설계가 필요하다
