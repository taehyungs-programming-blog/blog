---
layout: default
title: "Cloudflare Stream Live: Edge 분산 라이브 스트리밍 아키텍처 정리"
parent: "Media & RTC"
nav_order: 9
permalink: "/(media)/cloudflare-stream-live/"
---

# Cloudflare Stream Live: Edge 분산 라이브 스트리밍 아키텍처 정리

- 출처: [Behind the scenes with Stream Live, Cloudflare's live streaming service](https://blog.cloudflare.com/behind-the-scenes-with-stream-live-cloudflares-live-streaming-service/)
  (Cloudflare Blog, 2025-01-02 · 최종 수정 2026-07-15, 2021년 오픈 베타 / 2022년 GA)

## 1. 한 줄 요약

기존의 많은 라이브 스트리밍 서비스가 중앙화된 리전 서버에 방송을 모아 모든 화질을 상시 인코딩하는 것과 달리, **Cloudflare Stream Live**는 전 세계 120개국 이상 330+ 도시의 Edge 네트워크를 활용해 **수신(Ingest)은 방송자와 가장 가까운 데이터 센터에서, 전달(Delivery)은 시청자와 가장 가까운 Worker에서 처리**한다. 영상은 키프레임 단위 원본 조각(`original segment`)만 R2에 저장해 두고, **시청자가 실제로 요청한 화질만 요청 시점에 인코딩(OTFE)** 하되 캐시와 **Request Coalescing**으로 중복 연산을 1회로 압축하는 분산 아키텍처를 채택했다.

### 핵심 설계 목표와 해법 요약

| 설계 목표 | 적용한 아키텍처 해법 |
| --- | --- |
| **수신을 방송자에게 가깝게** | Anycast IP로 방송자와 네트워크상 가장 가까운 데이터 센터에서 수신 |
| **전달을 시청자에게 가깝게** | 시청자 근처의 Edge Worker(`delivery-worker`)가 플레이리스트와 세그먼트 제공 |
| **예상치 못한 사용 사례에 유연하게 대응** | 시청 시점 인코딩(OTFE)으로 미시청 화질 낭비 제거, Worker 코드로 프리페치 등 로직을 유연하게 변경 |
| **자사 인프라의 실전 검증 (Customer Zero)** | Workers, Durable Objects, Spectrum, R2, Tiered Cache 등 Cloudflare 제품군을 직접 조합해 구축 |

---

## 2. 전체 아키텍처와 주요 용어

Stream Live는 **수신(Ingest)** 과 **시청(Delivery)** 두 축으로 깔끔하게 분리되어 있다. 두 축은 직접 통신하지 않으며, 가운데에 놓인 **R2(원본 영상 저장소)** 와 **Durable Object(방송 상태 저장소)** 를 매개로만 연결된다.

| 계층 | 역할 | 실행 위치 |
| --- | --- | --- |
| **수신 (Ingest)** | 방송자 영상을 받아 정제·분할해 원본 조각 저장 | 방송자와 가장 가까운 데이터 센터 |
| **저장 · 상태** | 원본 세그먼트 보관(R2) + 방송 메타데이터·진행 상태 관리(DO) | R2 / Durable Object |
| **시청 (Delivery)** | 플레이리스트 생성 + 시청자가 요청한 품질로 변환·캐싱 전달 | 시청자와 가장 가까운 데이터 센터 |

```mermaid
flowchart LR
  subgraph Ingest["수신: 방송자 근처 데이터 센터"]
    B["방송자"] -->|"RTMPS / SRT / WHIP"| SP["Spectrum<br/>(TLS · DDoS · SRT 다중화)"]
    SP --> IS["Ingest service<br/>(Go relay)"]
  end
  IS <--> DO[("Live Config<br/>Durable Object")]
  IS --> R2[("R2<br/>original segments")]
  IS --> LO["live outputs<br/>(외부 플랫폼 재송출)"]
  subgraph Delivery["시청: 시청자 근처 데이터 센터"]
    V["시청자 플레이어"] --> DW["delivery-worker"]
    DW --> C["Edge Cache<br/>(Tiered + Coalescing)"]
  end
  DW -. "플레이리스트 상태 조회" .-> DO
  C --> OT["OTFE<br/>(시청 시점 인코딩)"]
  OT --> R2
```

### 수신(Ingest) 흐름

1. **방송자 송출**: OBS 같은 인코더가 `RTMPS`, `SRT`, `WHIP` 중 하나의 프로토콜로 영상을 송출한다.
2. **가까운 데이터 센터 진입**: 접속 주소가 Anycast IP로 광고되어 방송자와 네트워크상 가장 가까운 Cloudflare 데이터 센터로 트래픽이 인입된다.
3. **Spectrum 1차 처리**: TLS 암호화를 종료하고 DDoS 공격 트래픽을 걸러 낸 뒤, 같은 서버에서 동작하는 `ingest service`로 연결을 넘긴다.
4. **Ingest service 분배**: 수신한 영상을 세 갈래로 처리한다.
   - 고객이 설정한 외부 플랫폼으로 동시 재송출(**live outputs**)
   - 키프레임 경계로 분할해 **원본 조각(`original segment`)** 형태로 R2에 저장
   - 저장 완료된 세그먼트 정보와 길이를 **Durable Object**에 기록(commit)
5. **Durable Object 상태 확정**: 방송 1건당 1개의 DO가 설정, 현재 연결 상태, 담당 ingest 인스턴스, 확정된 세그먼트 목록을 보관한다. **DO에 확정(commit)된 조각만** 시청자에게 노출된다.

### 시청(Delivery) 흐름

1. **플레이리스트 요청**: 시청자 플레이어가 재생 가능한 조각 목록(예: HLS `M3U8`)을 `delivery-worker`에 요청한다.
2. **실시간 목록 렌더링**: `delivery-worker`가 DO의 방송 상태를 읽어 플레이리스트를 동적으로 생성해 응답한다. 라이브 방송이므로 플레이어는 약 1~10초 주기로 목록을 반복 갱신한다.
3. **세그먼트 요청**: 플레이어가 목록에 있는 세그먼트를 원하는 화질(예: `720p`)로 요청한다.
4. **캐시 조회**: 동일한 세그먼트·화질이 이미 인코딩되어 캐시에 있으면 즉시 반환한다.
5. **시청 시점 인코딩(OTFE)**: 캐시에 없으면 OTFE가 R2에서 원본 조각을 읽어 요청된 화질로 즉시 인코딩한다. 결과는 캐시에 저장되어 뒤따르는 모든 시청자에게 재사용된다.

### 이 구조가 주는 4가지 핵심 특성

| 특성 | 아키텍처적 의미 |
| --- | --- |
| **원본만 저장** | 수신 시점에는 다중 화질 트랜스코딩을 수행하지 않고 원본 조각(`original segment`)만 저장한다 |
| **요청 시 변환** | 실제로 시청자가 요청한 화질·조각만 인코딩하므로 아무도 보지 않는 `240p` 등에 자원을 쓰지 않는다 |
| **단 1회 인코딩** | 수만 명이 같은 세그먼트를 동시에 요청해도 캐시의 Request Coalescing이 하나로 묶어 OTFE는 1번만 인코딩한다 |
| **중앙 병목 제거** | 수신은 방송자 근처, 시청은 시청자 근처, 상태는 방송별 DO에 분산되어 중앙 리전 단일 병목이 없다 |

### 핵심 용어 정리

| 용어 | 의미와 역할 |
| --- | --- |
| **방송자 (Broadcaster)** | 실시간 영상을 서버로 보내는 송출 주체(예: OBS, 하드웨어 인코더) |
| **Ingest** | 방송자가 보낸 실시간 미디어 스트림을 서버가 수신해 처리하는 단계 |
| **RTMPS / SRT / WHIP** | 방송자 → 서버 간 라이브 송출 프로토콜 3종 |
| **Anycast** | 동일한 IP 주소를 전 세계 여러 데이터 센터에서 동시에 광고해 접속자를 네트워크상 가장 가까운 거점으로 자동 안내하는 라우팅 방식 |
| **Spectrum** | Cloudflare의 TCP/UDP L4 프록시. TLS 종료, DDoS 방어, 포트 다중화를 담당 |
| **Durable Object (DO)** | Cloudflare의 분산 상태 객체. 객체 1개가 단일 지점에서 강한 일관성으로 실행되며 방송별 상태를 보관 |
| **R2 / Worker** | Cloudflare의 오브젝트 스토리지(R2)와 전 세계 Edge에서 실행되는 서버리스 컴퓨팅 런타임(Worker) |
| **세그먼트 (Segment)** | 연속된 영상을 수 초 단위로 잘라 놓은 조각 파일 |
| **HLS / DASH / WHEP** | HLS(`M3U8`)·DASH(`MPD`)는 세그먼트 기반 HTTP 스트리밍, WHEP는 세그먼트 없이 WebRTC로 초저지연 시청하는 프로토콜 |
| **Rendition** | 같은 영상을 서로 다른 해상도·비트레이트로 인코딩한 품질 버전(예: `1080p`, `720p`, `240p`) |
| **Original Segment** | 수신한 원본 영상을 키프레임 경계로 자른 fragmented MP4(fMP4). 라이브와 VOD의 공통 정본(Source of Truth) |
| **OTFE** | On-the-fly Encoder. 시청 요청이 들어온 시점에 원본 세그먼트를 원하는 화질로 즉시 인코딩하는 서비스 |
| **Live Output** | 수신한 방송을 YouTube·Twitch 등 다른 플랫폼으로 동시 재송출(Simulcasting)하는 기능 |

---

## 3. 수신 계층 (Ingesting a Broadcast)

### 3.1 Anycast 진입

- 방송자는 `live.cloudflare.com` 또는 고객 커스텀 도메인으로 송출을 시작한다.
- 이 도메인의 IP는 **전 세계 모든 Cloudflare 데이터 센터**에서 Anycast로 광고되므로, 방송자는 자동으로 네트워크상 가장 가까운 서버에 연결된다.
- **트레이드오프**: 반대로 말하면 방송자가 *어느 데이터 센터에 붙을지 사전에 고정되지 않으며*, 네트워크가 끊겼다 재접속할 때 **다른 데이터 센터의 서버에 붙을 수도 있다.** 이 특성이 3.4절의 Durable Object 기반 상태 관리와 재연결 설계의 핵심 전제가 된다.

---

### 3.2 Spectrum: 1차 수신과 SRT 포트 다중화

연결을 받은 데이터 센터에서 **Spectrum**이 가장 앞단에 서서 세 가지를 처리한다.

| Spectrum 역할 | 설명 |
| --- | --- |
| **TLS 종료** | RTMPS의 TLS 핸드셰이크·복호화를 대신 수행해 ingest 구현 부담을 줄임 |
| **DDoS 방어** | 비정상·공격 트래픽이 ingest 프로세스에 도달하기 전에 차단 |
| **SRT 포트 다중화** | Stream ID를 못 보내는 SRT 클라이언트의 다수 포트를 ingest의 단일 포트로 집약 |

#### SRT 포트 다중화가 필요한 이유와 해법

멀티 테넌트 라이브 서비스에서는 *"지금 들어온 SRT 연결이 어느 고객의 방송인지"* 를 식별해야 한다. *(아래 포트 번호 `9000~9003`은 구조 설명용 예시다.)*

**① 일반적인 경우: Stream ID로 식별**

표준 SRT 클라이언트는 접속 시 `Stream ID`(방송 식별자)를 함께 전달하므로, 모든 방송자가 포트 하나(`9000`)로 접속해도 ingest가 손쉽게 구분할 수 있다.

```mermaid
flowchart LR
  A["방송자 A<br/>(Stream ID = A)"] -->|"포트 9000"| IS["Ingest service<br/>(포트 9000 단일 수신)"]
  B["방송자 B<br/>(Stream ID = B)"] -->|"포트 9000"| IS
  IS --> R["Stream ID로 A · B 구분"]
```

**② 문제 상황: Stream ID를 지원하지 않는 클라이언트**

SRT는 원래 방송 장비 간 1:1 전용 연결("포트 하나 = 방송 하나") 용도로 설계되었고, `Stream ID`는 멀티 테넌트 서버를 위해 나중에 추가된 선택 기능이다. 이 때문에 오래된 하드웨어 인코더나 구버전 펌웨어·소프트웨어는 `Stream ID`를 보내지 못하고 **접속 포트 번호 자체로 방송을 구분**해야 한다.

```mermaid
flowchart LR
  A["방송자 A"] -->|"포트 9001"| IS["Ingest service<br/>(9001, 9002, 9003 ...<br/>방송자 수만큼 포트 오픈)"]
  B["방송자 B"] -->|"포트 9002"| IS
  C["방송자 C"] -->|"포트 9003"| IS
```

- 문제는 Cloudflare가 자체 구현한 SRT 서버가 **열어 둔 포트마다 무시할 수 없는(non-trivial) CPU를 소비**한다는 점이다. UDP 위에서 재전송·순서 정렬·타이머를 직접 다루는 SRT 특성상 리스닝 소켓마다 수신 루프와 상태가 유지되기 쉽다.
- 고객 수만큼 포트를 열어 두면 CPU 비용이 선형으로 불어난다.

**③ 해법: 현관문은 Spectrum이 열고, Ingest는 단일 포트만 열기**

반면 L4 프록시인 **Spectrum은 수많은 포트를 열어 두어도 추가 비용이 거의 들지 않는다.** 그래서 두 계층의 역할을 분리했다.

```mermaid
flowchart LR
  A["방송자 A"] -->|"포트 9001"| SP["Spectrum<br/>(다수 포트 오픈 비용 ≈ 0)"]
  B["방송자 B"] -->|"포트 9002"| SP
  C["방송자 C"] -->|"포트 9003"| SP
  SP -->|"Simple Proxy Protocol 헤더(원래 포트 9001) + 데이터"| IS["Ingest service<br/>(단일 포트만 오픈)"]
  SP -->|"Simple Proxy Protocol 헤더(원래 포트 9002) + 데이터"| IS
  SP -->|"Simple Proxy Protocol 헤더(원래 포트 9003) + 데이터"| IS
```

1. 각 방송자는 자신에게 배정된 고유 포트(`9001`, `9002`, ...)로 Spectrum에 접속한다.
2. Spectrum은 패킷 앞에 **Simple Proxy Protocol 헤더**(원래 접속한 대상 포트 등의 메타데이터 포함)를 덧붙여 `ingest service`의 **단일 포트**로 전달한다.
3. `ingest service`는 단일 포트만 열어 둔 채 헤더에 적힌 원래 포트 정보를 보고 어느 고객의 방송인지 판별한다.

| 비교 항목 | Spectrum 없이 직접 수신 | Spectrum 포트 다중화 |
| --- | --- | --- |
| Ingest가 여는 포트 수 | 방송자 수만큼 증가 | **1개 고정** |
| 포트 대기 CPU 비용 | 방송자 수에 비례 | **고정** |
| 방송 식별 방식 | 연결된 리스닝 포트 | Simple Proxy Protocol 헤더의 원래 포트 |

---

### 3.3 Ingest Service (Go Relay)

Spectrum은 복호화·필터링된 연결을 **같은 물리 서버**에 떠 있는 Go 기반 `ingest service`로 넘긴다. `ingest service`는 방송 입력을 받아 필요한 목적지로 분배하는 **중계기(relay)** 다.

| 핵심 역할 | 세부 동작 |
| --- | --- |
| **1. 수신** | RTMPS / SRT / WHIP 프로토콜로 들어오는 미디어 패킷 수신 |
| **2. Live Outputs** | 고객이 지정한 외부 플랫폼으로 실시간 동시 재송출(Simulcasting) |
| **3. 녹화 및 재생용 분할** | 정제 후 키프레임 단위 fMP4(`original segment`) 생성 및 R2 저장 |

#### ① Relay 팬아웃 구조 (입력 1 → 출력 N)

방송자는 Cloudflare로 단 한 번만 송출하면 되고, `ingest service`가 이를 복제해 여러 외부 플랫폼과 녹화 파이프라인으로 동시에 내보낸다. 녹화 역시 relay의 출력 대상 중 하나로 추상화되어 있다.

```mermaid
flowchart LR
  IN["입력 (RTMPS / SRT / WHIP)"] --> N["비디오 형식 정규화"]
  N --> R{"Go Relay"}
  R --> O1["live output 1<br/>(외부 플랫폼 A)"]
  R --> O2["live output 2<br/>(외부 플랫폼 B)"]
  R --> REC["녹화 출력<br/>(original segments → R2)"]
```

#### ② 내부 동시성 구조: 수신·송신 2개 루프 + Go Channel

`ingest service`의 최상위 relay는 **수신 전담 `for` 루프**와 **송신 전담 `for` 루프** 두 개가 `Go channel`을 사이에 두고 결합된 구조다.

```mermaid
flowchart LR
  B["방송자 연결"] --> RX["수신 루프<br/>(패킷 읽기)"]
  RX -->|"Go channel"| TX["송신 루프<br/>(각 출력에 쓰기)"]
  TX --> O1["출력 1"]
  TX --> O2["출력 2"]
  TX --> O3["녹화"]
```

수신과 송신 goroutine을 채널로 분리해 두면 특정 외부 출력 경로가 일시적으로 느려지더라도 수신 루프가 블로킹되지 않고 방송자 패킷을 계속 읽는 데 유리하다.

#### ③ 코덱 패킷 정규화: Annex B vs AVCC

H.264 영상은 **NALU(Network Abstraction Layer Unit)** 라는 작은 패킷 단위로 쪼개져 전송되는데, 프로토콜과 컨테이너마다 NALU 경계를 표시하는 방식이 다르다.

> **쉼표 구분자 vs 길이 표시 비유**
> - **Annex B (구분자 방식)**: 데이터 사이에 특별한 구분 코드(`0x000001` 등)를 끼워 넣어 경계를 표시한다(예: SRT가 싣는 MPEG-TS).
> - **AVCC (길이 접두사 방식)**: 각 NALU 맨 앞에 *"다음 NALU는 몇 바이트입니다"* 라는 길이 숫자를 붙여 경계를 표시한다(예: RTMP, MP4).

```mermaid
flowchart LR
  A["Annex B<br/>(구분자 + NALU + 구분자 + NALU)"] --> N["정규화<br/>(단일 내부 형식으로 변환)"]
  C["AVCC<br/>(길이 + NALU + 길이 + NALU)"] --> N
  N --> OUT["각 출력 프로토콜 · 컨테이너에<br/>맞는 형식으로 재변환"]
```

입력 프로토콜과 출력 대상의 NALU 포맷이 서로 다를 수 있으므로, relay 앞단에서 한 가지 내부 형식으로 정규화한 뒤 각 출력의 요구 포맷에 맞춰 내보낸다.

---

### 3.4 상태 관리: Durable Object와 Anycast 재연결

Stream Live는 중앙 데이터베이스 대신 **방송(live input) 1건당 1개의 Durable Object(DO)** 를 배치해 상태를 관리한다.

- **보관하는 정보**: 고객이 구성한 방송 설정(live outputs 등) + 실시간 진행 상태(단조 증가 타임스탬프 메타데이터, 연결 상태, **현재 이 방송을 담당 중인 ingest 인스턴스**)
- **중앙 DB 대신 DO를 선택한 이유**: 특정 리전에 묶이지 않고 방송자와 가까운 곳에 둘 수 있으며, 방송 단위로 상태가 격리되어 높은 가용성을 확보할 수 있다.

#### `volatile` vs `committed` 상태 분리

| 상태 | 의미 |
| --- | --- |
| **`volatile`** | ingest가 수신했지만 아직 DO에 등록·확정하지 않은 콘텐츠 |
| **`committed`** | DO가 확인(ack)하고 인덱싱을 마친 콘텐츠. **이 시점부터 시청 가능** |

이 분리는 **Anycast 환경에서의 재연결**을 안전하게 처리하기 위한 핵심 장치다.

```mermaid
sequenceDiagram
  participant B as 방송자
  participant S1 as 데이터 센터 X (ingest)
  participant DO as Durable Object
  participant S2 as 데이터 센터 Y (ingest)

  B->>S1: 송출 시작 (Anycast)
  S1->>DO: 세그먼트 저장 완료 commit
  Note over B,S1: 네트워크 순간 단절
  B->>S2: 재접속 (Anycast로 다른 데이터 센터에 연결)
  S2->>DO: 방송 소유권 · 마지막 committed 지점 조회
  DO-->>S2: 마지막 committed 상태 반환
  S2->>DO: 이어서 새 세그먼트 commit
```

중앙 수신 서버라면 방송자가 재접속해도 같은 서버로 돌아오지만, Anycast 환경에서는 재접속 시 **전혀 다른 도시의 데이터 센터**에 붙을 수 있다. 새 `ingest` 서버는 DO에서 *"마지막으로 확정(committed)된 지점"* 을 조회해 끊김 없이 이어서 방송을 인계받는다.

---

### 3.5 Live Playback과 녹화: Original Segments

relay의 녹화 출력 파이프라인은 수신된 미디어를 정제해 **원본 세그먼트(`original segment`)** 를 만든다.

```mermaid
flowchart LR
  P["수신 패킷"] --> CP["복사"]
  CP --> SA["정제 (Sanitize)<br/>단조 타임스탬프 재발급<br/>A/V 크게 어긋난 블록 폐기"]
  SA --> FM["키프레임 경계에서<br/>fragmented MP4(fMP4) 패키징"]
  FM --> R2[("R2 저장")]
  R2 --> DO["DO에 세그먼트 존재 · 길이 commit"]
```

- **타임스탬프 정제**: 다양한 고객 인코더에서 흔히 발생하는 타임스탬프 역전·점프 문제를 막기 위해 단조 증가 타임스탬프를 재발급하고, 주로 방송 시작 구간에 나타나는 A/V 싱크가 크게 어긋난 블록은 과감히 버린다.
- **정본(Source of Truth)으로서의 역할**: 이렇게 R2에 쌓인 `original segment`가 라이브 시청의 원천이자, **방송 종료 후 VOD(다시보기)로 그대로 재사용되는 정본**이다.
- **설계 제약**: 라이브 재생 자체가 `original segment`를 전제로 동작하기 때문에, **라이브 재생을 켜면서 녹화만 끄는 분리 옵션은 제공하지 않는다.** 라이브 재생을 활성화하면 녹화본도 자동으로 남게 되며, 이는 추가 상태 관리 복잡도를 줄이기 위한 선택이기도 하다.

---

## 4. 시청 계층 (Viewing the Broadcast)

### 4.1 세그먼트 기반 재생 (HLS / DASH)

대부분의 인터넷 비디오는 수 초 단위의 작은 세그먼트로 쪼개 HTTP로 전달한다. 점진적 전송과 CDN 캐싱에 최적화되어 있기 때문이다. Stream Live는 WebRTC 기반 초저지연 프로토콜인 **WHEP**도 일부 시나리오에서 지원하지만, 대규모 시청의 주축은 **HLS(`M3U8`)** 와 **DASH(`MPD`)** 다.

```mermaid
sequenceDiagram
  participant P as 시청자 플레이어
  participant DW as delivery-worker

  P->>DW: Primary playlist 요청
  DW-->>P: 가용 화질 목록 (240p, 720p, 1080p ...)
  P->>DW: 선택한 화질의 Variant playlist 요청
  DW-->>P: 현재 세그먼트 목록 반환
  loop 약 1~10초마다 반복
    P->>DW: Variant playlist 재요청
    DW-->>P: 신규 세그먼트가 추가된 목록
    P->>DW: 새 세그먼트 다운로드
  end
```

### 4.2 플레이리스트 2계층과 공통 내부 모델

| 플레이리스트 계층 | 역할 | 예시 태그 (HLS 간략 예시) |
| --- | --- | --- |
| **Primary (Multi-variant)** | 제공 가능한 화질(rendition) 목록과 각 variant 위치 안내 | `#EXT-X-STREAM-INF:RESOLUTION=426x240,CODECS="avc1.42c015,mp4a.40.2"` → `stream_1.m3u8` |
| **Variant (Stream)** | 특정 화질 1개의 실제 세그먼트 시퀀스 나열 | `#EXT-X-MEDIA-SEQUENCE:89281`, `#EXTINF:4.000,` → `seg_89281.mp4` |

- 라이브 variant 플레이리스트에는 스트림 종료 태그(`#EXT-X-ENDLIST` 등)가 없으므로 플레이어가 새 세그먼트를 발견하기 위해 주기적으로 다시 요청한다. 방송이 끝나 VOD로 전환되면 종료 플래그가 붙는다. *(예시의 4초 세그먼트 길이는 설명용 간략 예시이며 실제 운영 설정값은 공개되지 않았다.)*
- HLS(줄 단위 텍스트)와 DASH(XML)는 문법만 다를 뿐 본질적으로 같은 데이터를 담고 있으므로, 내부적으로 **공통 데이터 모델**에서 두 형식을 모두 렌더링한다.

| 공통 내부 모델 개념 | 역할 | 예시 |
| --- | --- | --- |
| **`tracks`** | 미디어 트랙 종류 | `video`, `audio` |
| **`renditions`** | 인코딩 파라미터 조합 | `1080p`, `720p`, `240p` |
| **`muxings`** | 실제 콘텐츠 위치·생성 경로 | `R2 bucket N`, `OTFE 호출 M` |

---

### 4.3 `delivery-worker`: 시청자 최접점 처리

- 모든 Stream 콘텐츠 요청을 앞단에서 받아 처리하는 Cloudflare Worker다.
- 첫 커밋이 **2017년**일 정도로 Cloudflare에서 가장 오래된 프로덕션 Worker 중 하나다.
- 시청자와 물리적으로 가장 가까운 Edge PoP에서 실행되며, DO의 방송 상태를 읽어 플레이리스트를 렌더링하고 세그먼트 요청을 라우팅·프리페치한다.

---

### 4.4 OTFE (On-the-fly Encoding): 시청 시점 인코딩

플레이어가 특정 화질의 세그먼트를 요청하면 `delivery-worker`가 캐시를 거쳐 **OTFE**에 subrequest를 보낸다.

```mermaid
flowchart LR
  P["시청자 플레이어<br/>(seg 89282 · 720p 요청)"] --> DW["delivery-worker"]
  DW -->|"subrequest<br/>(1280x720, H.264,<br/>capped CRF, bitrate cap)"| C{"Edge Cache"}
  C -- "hit" --> DW
  C -- "miss" --> OT["OTFE"]
  OT -->|"original segment 조회"| R2[("R2")]
  OT --> C
  DW -. "동시에 N+1 세그먼트 미리 요청 (Prefetch)" .-> C
```

#### 왜 미리 다 인코딩하지 않는가?

> **"아무 일도 하지 않는 것이 무언가를 하는 것보다 언제나 효율적이다."**
> *(Doing nothing is always more efficient than doing something.)*

| 전략 | 동작 방식 | 특징 |
| --- | --- | --- |
| **Always-Encoding** (기존 대부분 플랫폼) | 방송이 들어오면 모든 화질(1080p·720p·480p·360p·240p)을 상시 인코딩 | 시청자가 없거나 고화질만 봐도 연산·전력·저장 비용 고정 발생 |
| **OTFE** (Stream Live) | 시청자가 실제로 요청한 화질·세그먼트만 그때그때 인코딩 | 미시청 화질 연산 0 → CPU · RAM · 전력 · 네트워크 · 캐시 대폭 절약 |

- 시청자 대부분이 빠른 회선을 쓰는 방송에서는 `240p`·`360p` 인코딩이 거의 버려진다.
- 보안 카메라·블랙박스처럼 **24시간 녹화는 필수지만 실제 재생은 드문 워크로드**에서 비용 효율이 압도적으로 높아진다.

#### OTFE 구현의 두 가지 난제와 해법

| 기술적 난제 | 상세 내용 | Cloudflare의 대응 |
| --- | --- | --- |
| **미디어 정확성** | 대부분의 기존 비디오 인코더는 연속 스트림용이지 **독립 세그먼트 단위 인코딩**용으로 설계되지 않았다. 세그먼트 시작 시각·길이가 미세하게 어긋나면 재생 끊김, A/V 싱크 불일치, 디코더 오류가 발생한다 | 미디어 스펙 분석, 인코더 세부 파라미터 튜닝, fMP4 컨테이너 정밀 조정 |
| **요청 시점 지연** | 첫 시청자가 요청한 뒤에 인코딩을 시작하면 지연이 눈에 띌 수 있다 | **Prefetch**: 세그먼트 `N` 요청을 처리할 때 `delivery-worker`가 **동시에 `N+1` 세그먼트 인코딩을 미리 트리거**한다. Worker 코드로 구현해 로직 실험과 변경이 빠르다 |

---

### 4.5 Tiered Caching과 Request Coalescing

대규모 인기 방송에서 수만 명의 시청자가 새로 올라온 세그먼트를 같은 밀리초에 동시에 요청하면 어떻게 될까?

- Cloudflare의 **Tiered Caching**과 **Request Coalescing(요청 병합)** 이 방패 역할을 한다.
- 캐시에 없는 동일한 `(세그먼트, 화질)` 요청이 동시에 쏟아져도 캐시 계층이 이를 **단 1개의 백엔드 요청으로 합쳐** OTFE에 전달한다.
- OTFE가 단 1회 인코딩해 돌려준 결과를 캐시가 저장하고 대기 중이던 모든 시청자에게 동시에 팬아웃한다.

```mermaid
flowchart LR
  V1["시청자 1"] --> C["Edge Cache<br/>(Request Coalescing)"]
  V2["시청자 2"] --> C
  V3["시청자 N"] --> C
  C -->|"단 1개 요청만 전달"| OT["OTFE"]
  OT -->|"인코딩 1회 수행 후 반환"| C
```

---

## 5. End-to-End 전체 흐름 (12단계)

| # | 처리 단계 | 담당 컴포넌트 |
| --- | --- | --- |
| 1 | 방송자가 RTMPS / SRT / WHIP으로 영상 송출 | 방송자 (인코더) |
| 2 | Anycast IP로 가장 가까운 Cloudflare 데이터 센터로 라우팅 | Cloudflare 네트워크 |
| 3 | TLS 종료, DDoS 트래픽 차단, SRT 포트 다중화 | Spectrum |
| 4 | NALU 형식 정규화 후 Go relay로 다중 출력 분배 | Ingest service |
| 5 | 설정된 외부 플랫폼으로 실시간 재송출(Simulcasting) | Ingest service |
| 6 | 타임스탬프 정제 → 키프레임 단위 fMP4(`original segment`) → R2 저장 | Ingest service · R2 |
| 7 | 세그먼트 존재 여부 및 길이 기록(commit) | Durable Object |
| 8 | 시청자 플레이리스트 요청 → DO 상태 기반 HLS/DASH 동적 렌더링 | `delivery-worker` |
| 9 | 라이브 갱신을 위해 1~10초마다 variant 플레이리스트 재요청 | 시청자 플레이어 |
| 10 | 세그먼트 요청 → 캐시 miss 시 OTFE 인코딩 + `N+1` 세그먼트 prefetch | `delivery-worker` · OTFE |
| 11 | 동시 중복 요청 1회로 병합(Request Coalescing) 및 결과 캐싱 | Tiered Cache |
| 12 | 세그먼트 버퍼링 후 디코딩 및 화면 재생 | 시청자 플레이어 |

---

## 6. 주요 설계 결정과 트레이드오프 요약

| 설계 결정 | 비교 대안 | 채택 이유 |
| --- | --- | --- |
| **Anycast 분산 수신** | 중앙 리전 수신 서버 | 방송자 ↔ 수신 서버 간 첫 홉 지연 최소화 |
| **Spectrum 앞단 배치** | Ingest에 TLS·DDoS·다중 포트 직접 구현 | 구현 기간 단축, DDoS 방어 위임, SRT 포트 오픈 CPU 비용 절감 |
| **SRT 포트 다중화** | 방송자별 SRT 리스닝 포트 오픈 | 자체 SRT는 포트당 CPU 비용이 큰 반면 Spectrum은 거의 0 |
| **Durable Object 상태 관리** | 중앙 관계형/NoSQL DB | 특정 리전에 종속되지 않고 방송자 근처에서 고가용성 유지 |
| **`volatile` / `committed` 분리** | 단순 저장 후 즉시 노출 | Anycast 재연결 시 다른 서버가 안전하게 이어받을 확정 기준점 확보 |
| **`original segment` 정본 통합** | 라이브 스트림과 녹화 파이프라인 분리 | 라이브 재생에 원본 세그먼트가 필수이며 VOD 재사용·상태 단순화 가능 |
| **시청 시점 인코딩 (OTFE)** | 모든 화질 상시 인코딩 | 미시청 화질의 연산·전력·캐시 낭비 제거 |
| **Worker 기반 Prefetch** | 고정 미디어 파이프라인 내장 | 엣지 코드 배포만으로 프리페치 전략을 손쉽게 실험·변경 |
| **Request Coalescing** | 요청별 독립 인코딩 | 동시 시청자 수와 무관하게 세그먼트·화질당 인코딩 1회 보장 |
| **공통 내부 모델로 HLS·DASH 생성** | 포맷별 별도 렌더러 구현 | 본질적으로 동일한 메타데이터를 표현 형식만 다르게 직렬화 |

---

## 7. 한계와 원문에 공개되지 않은 영역

### 구조적 제약 및 한계

- **라이브 재생과 녹화의 강결합**: `original segment`가 라이브 재생의 기반이므로, 라이브 재생만 켜고 녹화를 비활성화하는 분리 옵션을 지원하지 않는다.
- **OTFE의 높은 구현 난이도**: 일반 비디오 인코더가 세그먼트 단위 독립 인코딩을 전제로 만들어지지 않아 타임스탬프·fMP4 정확성과 지연 최적화에 깊은 미디어 엔지니어링 노력이 필요하다.

### 원문에 공개되지 않은 세부 정보

- 구체적인 End-to-End **지연 시간(latency) 정량 수치** ("minimizing latency" 수준의 정성 서술만 제시)
- 프로덕션의 **실제 세그먼트 길이** (플레이리스트 예시의 `4.000`초는 간략화 예시)
- **OTFE 및 Durable Object의 정확한 배치·실행 위치** (어느 PoP/리전에서 도는지 미공개)
- **`ingest service` ↔ Durable Object 간 구체적 통신 프로토콜·API 스펙**

---

## 8. 전체 구조 한눈에 보기 및 실무 시사점

```mermaid
flowchart LR
  Root["Cloudflare Stream Live<br/>(Customer Zero · Edge 분산)"] --> I["수신 (Ingest)"]
  Root --> D["시청 (Delivery)"]
  Root --> P["핵심 원칙"]

  I --> I1["Anycast 최인접 데이터 센터"]
  I --> I2["Spectrum (TLS · DDoS · SRT 다중화)"]
  I --> I3["Go Relay (정규화 · 동시 재송출)"]
  I --> I4["Durable Object 상태 + R2 original segment"]

  D --> D1["delivery-worker (HLS · DASH 렌더링)"]
  D --> D2["OTFE 시청 시점 인코딩"]
  D --> D3["N+1 Prefetch"]
  D --> D4["Tiered Cache + Request Coalescing"]

  P --> P1["수신은 방송자 가까이, 전달은 시청자 가까이"]
  P --> P2["중앙 DB 대신 방송별 분산 상태(DO)"]
  P --> P3["보지 않는 화질은 인코딩하지 않음"]
```

- **분산 수신의 대가를 상태 설계로 해결**: Anycast로 방송자 근접 수신을 얻는 대신 발생하는 *"재연결 시 다른 서버 진입"* 문제를 **방송별 Durable Object + `committed` 지점**으로 깔끔하게 풀었다.
- **불필요한 일을 하지 않는 아키텍처**: 상시 다중 화질 인코딩이라는 관성을 깨고 **원본 정본 저장(R2) + OTFE + Request Coalescing + Prefetch** 조합으로 비용 효율과 체감 지연을 동시에 잡았다.
- **프로토콜 현실과의 타협**: 이상적인 `Stream ID`만 고집하지 않고 구형 SRT 클라이언트를 위해 **Spectrum + Simple Proxy Protocol 포트 다중화**로 하위 호환성과 CPU 효율을 모두 지켰다.

---

## 참고 키워드

`Cloudflare Stream Live` · `Anycast` · `Spectrum` · `SRT 포트 다중화` · `Simple Proxy Protocol` · `Durable Object` · `R2` · `Cloudflare Workers` · `OTFE (On-the-fly Encoding)` · `Request Coalescing` · `Prefetch` · `HLS / DASH / WHEP` · `fMP4` · `H.264 NALU (Annex B / AVCC)`
