---
layout: default
title: "Discord Voice를 Cloudflare Edge로 이전한 과정 정리"
parent: "Media & RTC"
nav_order: 8
permalink: "/(media)/discord-voice-edge/"
---

# Discord Voice를 Cloudflare Edge로 이전한 과정 정리

- 출처: [How We Moved Discord Voice to the Edge](https://discord.com/blog/how-we-moved-discord-voice-to-the-edge)
  (Discord Engineering & Developers 블로그, David Chen · Audio/Video Infrastructure EM, 2026-06-09)

## 1. 한 줄 요약

Discord가 기존 약 30개 도시(하이퍼스케일러 데이터센터)에 분산되어 있던 실시간 음성·영상 SFU 인프라를 **Cloudflare의 300+ 도시 Edge PoP**으로 1년에 걸쳐 이전(현재 트래픽 **80% 이상**)하면서 겪은 네트워크(호스트 배치·피어링), 운영(디스커버리·Spot형 수명주기·NIC 큐 경합), 시스템·커널(25초 페이지 캐시 행, Tokio write starvation, virtio-net softirq 경합) 문제와 해결 과정을 정리한 실전 기록이다.

### 핵심 정량 성과 (이전 1년 시점, 2026년 6월 기준)

| 지표 | 결과 |
| --- | --- |
| Cloudflare 이전 트래픽 비중 | 전체 음성·영상 트래픽의 **80% 이상** |
| 전년 대비(YoY) 품질 개선 리전 | 이전 리전의 **70% 이상** |
| 프랑크푸르트(Frankfurt) | 평균 핑 **34% 감소**, 패킷 로스 **42% 감소** |
| 유럽·남미(Europe & LatAm) | 다수 리전 패킷 로스 **20~60% 감소** |
| 산티아고(Santiago) | 오디오 **expand ratio 40% 감소** |

> **Expand ratio란?**
> 패킷 손실이나 지터로 오디오 프레임이 제때 도착하지 않아 빈 구간(gap)이 생겼을 때, 클라이언트가 오디오 프레임을 늘려(stretch) 빈 구간을 메우는 비율이다. 이 수치가 낮을수록 음성이 자연스럽고 끊김이 적다.

---

## 2. 배경: 왜 Edge 네트워크로 옮겼는가?

- 실시간 음성/영상 통화에서는 사용자와 음성 서버 사이의 물리적 거리가 매 패킷의 지연(latency)으로 직결된다.
- 기존 구조: 주요 클라우드(hyperscaler)는 전 세계 **약 30~40개 리전(도시)** 에 대형 데이터센터를 둔다.
  - 샌프란시스코 베이 지역, 프랑크푸르트 등 대도시는 문제없지만, 아이슬란드(레이캬비크), 뉴질랜드(오클랜드), 하와이, 라고스 등은 수백~수천 km 떨어진 리전으로 우회해야 했다.
- Cloudflare 접근: 소수의 초대형 데이터센터 대신 **전 세계 300개 이상 도시의 소규모 PoP(Point of Presence)** 에 분산 배치.
  - 원래 CDN은 정적 콘텐츠 캐싱용이지만, Cloudflare 플랫폼이 일반 워크로드까지 확장되면서 **실시간 저지연 UDP 미디어 라우팅**에도 적용을 시도했다.

### 2.1 Edge 네트워크란 무엇이고, 왜 효과가 있는가?

**Edge 네트워크**는 중앙 대형 데이터센터가 아니라 **사용자와 가장 가까운 인터넷 끝단(각 도시·지역 통신사 접점)** 에 소규모 서버 거점(**PoP**)을 전 세계에 촘촘히 배치한 인프라다. (과거엔 정적 파일 캐싱용 CDN이었지만, 지금은 컨테이너·음성 서버 같은 컴퓨팅 워크로드도 직접 실행한다.)

"결국 서버를 여러 군데 많이 두는 것뿐인데, 왜 품질이 크게 좋아지는가?"에 대한 핵심 이유는 세 가지다.

1. **같은 지역 사용자끼리의 왕복 거리 자체를 줄인다 (대다수 통화)**
   - 아이슬란드 친구 4명이 통화할 때 기존에는 5km 떨어진 옆집 친구와 말하는데도 패킷이 수백 km 떨어진 로테르담 SFU를 왕복했다.
   - 같은 도시 PoP에 SFU가 있으면 패킷이 외부로 멀리 나가지 않고 도시 안에서 바로 돌아오므로 RTT와 패킷 로스가 즉시 줄어든다.
2. **혼잡한 '공용 인터넷' 구간(First-Mile)을 최소화한다**
   - 인터넷 지연·패킷 손실의 상당 부분은 물리 거리보다 **여러 ISP를 거치며 발생하는 우회 라우팅(BGP)·중간 구간 혼잡**에서 생긴다.
   - Cloudflare 같은 Edge 사업자는 전 세계 300+ 도시에서 **각 지역 ISP와 직접 연결(피어링)** 되어 있어, 사용자 패킷이 혼잡한 공용 인터넷을 아주 짧게만 거치고 안정적인 네트워크로 진입한다.
   - 실제로 기존 벤더도 데이터센터가 있던 **프랑크푸르트에서 평균 핑 -34%, 패킷 로스 -42%** 가 나온 이유가 단순히 "도시가 가까워져서"가 아니라 **ISP 접점·네트워크 경로 품질이 좋아졌기 때문**이다.
3. **패킷 손실 복구(재전송) 왕복 시간 단축**
   - 실시간 미디어(UDP)에서도 사용자↔SFU 구간 RTT가 짧아지면, 패킷 손실 시 재전송 요청(NACK/RTX)이 돌아오는 시간이 짧아져 오디오 끊김(expand ratio)과 지터 버퍼 지연이 함께 줄어든다.

```text
[기존 대형 클라우드: 30~40개 리전]
사용자 ──(혼잡한 공용 인터넷 · 여러 ISP 경유 · 장거리)──▶ 대형 데이터센터 SFU

[Edge 네트워크: 300+ 도시 PoP]
사용자 ──(짧은 First-Mile · 지역 ISP 직결)──▶ 가장 가까운 도시 PoP SFU
```

> 단, 아래 **Phase 0(아이슬란드)** 와 **Phase 1(로테르담)** 사례가 보여주듯, 단순히 거점이 많다고 무조건 좋아지는 것은 아니다. 통화 참가자 위치에 맞는 **호스트 배치**와 지역 ISP와의 **피어링 여유**가 뒷받침되어야 Edge의 효과가 살아난다.

---

## 3. 초기 파일럿의 두 가지 예상 밖 교훈

단순히 "가까운 Cloudflare PoP에 서버를 띄우고 트래픽을 옮기면 된다"는 초기 가설은 첫 두 번의 롤아웃에서 깨졌다.

### 3.1 Phase 0: 아이슬란드 (2025년 2월 말) — "가까운 PoP ≠ 좋은 호스트"

- **배경**: 기존 벤더는 아이슬란드에 서버가 없어 수백 km 떨어진 로테르담을 경유했다. Cloudflare 레이캬비크(Reykjavik) PoP에 음성 서버를 배포했다.
- **결과**:
  - **아이슬란드 내부 통화**: 핑 **9% 감소**, 패킷 로스 **11% 감소** (기대대로 개선).
  - **혼합 리전(mixed-region) 통화**: 아이슬란드 외 참가자의 핑 **2.7배 급증**, 패킷 로스 **9% 증가**.
- **원인**: Discord는 통화 1건에 **단일 SFU(Selective Forwarding Unit) 인스턴스**를 배정하고 통화가 끝날 때까지 모든 참가자가 그 서버에 붙는다. 아이슬란드 사용자 1명이 독일 사용자 3명과 통화를 시작했을 때 레이캬비크 서버에 배정되면, 독일 3명의 패킷이 서로 대화할 때조차 아이슬란드를 왕복하게 된다.

```mermaid
flowchart TB
  subgraph Local["아이슬란드 내부 통화 (개선: 핑 -9%, 로스 -11%)"]
    direction LR
    L1["아이슬란드 A"] <--> RKV1["레이캬비크 PoP<br/>단일 SFU"]
    L2["아이슬란드 B"] <--> RKV1
    L3["아이슬란드 C"] <--> RKV1
  end

  subgraph Mixed["혼합 리전 통화 (악화: 비아이슬란드 핑 2.7배, 로스 +9%)"]
    direction LR
    IS["아이슬란드 1명<br/>(통화 시작 → SFU 배정)"] <-->|"짧은 경로"| RKV2["레이캬비크 PoP<br/>단일 SFU (통화 종료까지 고정)"]
    DE1["독일 사용자 1"] <-->|"장거리 왕복"| RKV2
    DE2["독일 사용자 2"] <-->|"장거리 왕복"| RKV2
    DE3["독일 사용자 3"] <-->|"장거리 왕복"| RKV2
  end
```

- **전략 수정**:
  - 커버리지 공백(레이캬비크·오클랜드 등)을 먼저 채우는 전략을 보류하고, **기존 리전을 하나씩 대체하는 방식**으로 전환했다.
  - 소규모 지역 신규 PoP 확대는 향후 **더 똑똑한 통화 배치(call placement) 로직**과 함께 장기 로드맵으로 미뤘다.

### 3.2 Phase 1: 로테르담 (2025년 4월 말) — "물리 거리보다 피어링 경로"

- **배경**: 로테르담 트래픽을 Cloudflare 암스테르담(Amsterdam) PoP으로 이전. 대부분의 ISP는 정상이었다.
- **장애 발생**: 수 시간 만에 프랑스 대형 ISP **Orange** 사용자에게 피크 시간대 **지연 1초 초과**, 음성 **freeze ratio 30% 악화**가 발생했다.
- **원인**: 인터넷에서 모든 ISP가 서로 직결(direct peering)되지는 않는다. Orange → Cloudflare 암스테르담 구간은 **Telia 트랜짓(transit) 백본**을 경유했는데, 피크 시간대 **Telia–Orange 핸드오프(연동 구간)가 이미 포화** 상태였다. 트래픽을 옮길수록 포화가 심해졌다.
- **대응**:
  - 약 10일 만에 롤백(암스테르담 드레인, 기존 벤더 복귀).
  - Cloudflare는 Orange와 **직접 피어링 협상**을 시작했고, Discord에는 Orange 트래픽 경로를 단축할 수 있도록 **파리(Paris)·런던(London) PoP**에 SFU를 추가 배포할 것을 권고했다(수개월 뒤 오픈하여 해결).
- **롤아웃 프로세스 개편**:
  - 이전: 용량(capacity) 준비 여부 기준으로 빠르게 롤아웃.
  - 이후: **사전 피어링 분석(peering analysis)** 필수화 — 해당 리전 주요 ISP와 Cloudflare 간 피어링 여유(headroom)를 먼저 검증하고, 여유가 없으면 롤아웃을 보류한다.

#### Telia 트랜짓(Transit) 백본과 피어링 이해하기

인터넷은 하나의 거대한 단일 망이 아니라 전 세계 수많은 통신사(ISP)·클라우드·기업 네트워크(AS)가 서로 연결된 집합이다.

- **백본(Backbone)**: 대륙·국가·대형 통신사 사이를 초고속 광케이블로 잇는 인터넷의 고속도로 기간망.
- **트랜짓(Transit) 사업자 & Telia**: 전 세계 모든 ISP와 클라우드가 일일이 직통선을 깔 수 없기 때문에, 중간에서 통행료를 받고 서로 다른 네트워크 간 트래픽을 대신 이어주는 **글로벌 최상위(Tier-1) 기간망 중계 사업자**가 존재한다. **Telia**(구 Telia Carrier, 현 Arelion)가 유럽·글로벌에서 가장 큰 Tier-1 트랜짓 백본 사업자 중 하나다.
- **피어링(Peering) vs 트랜짓(Transit)**:
  - **직접 피어링(Direct Peering)**: Orange와 Cloudflare처럼 두 네트워크가 중간 사업자 없이 직통으로 연결해 트래픽을 주고받는 방식. 경로가 짧고 혼잡 시 양쪽이 직접 증설·제어하기 쉽다.
  - **트랜짓(Transit) 경유**: 직통선이 없어 `Orange ↔ Telia(제3자 백본) ↔ Cloudflare`처럼 외부 기간망을 거쳐 우회하는 방식.
- **핸드오프(Handoff) 포화란?**: Orange 망과 Telia 망이 맞물리는 경계 접점(고속도로 톨게이트 같은 연동 구간)의 대역폭이 피크 시간대에 이미 꽉 막혀 있는 상태를 말한다. Discord 트래픽까지 그 구간으로 몰리면서 지연이 1초 넘게 치솟았고, 제3자 구간이라 즉시 통제할 수 없어 롤백 후 **직접 피어링 협상 + 파리/런던 PoP 증설**로 해결했다.

```mermaid
flowchart TB
  subgraph Before["문제 경로: Transit 경유 (제3자 연동 구간 포화)"]
    direction LR
    O1["Orange ISP<br/>(프랑스)"] -- "Telia-Orange 핸드오프 포화<br/>(피크 지연 >1s)" --> T1["Telia Transit 백본<br/>(글로벌 Tier-1 중계망)"]
    T1 --> C1["Cloudflare<br/>Amsterdam PoP"]
  end

  subgraph After["개선 방향: Direct Peering + 가까운 PoP"]
    direction LR
    O2["Orange ISP<br/>(프랑스)"] -- "직접 피어링 (짧은 경로 · 혼잡 해소)" --> C2["Cloudflare<br/>Paris / London PoP"]
  end
```

---

## 4. 운영 구조 재설계: Cloudflare 환경에 맞추기

Cloudflare는 원래 몇 시간씩 켜두는 일반 서버가 아니라, 요청 1건을 처리하고 바로 꺼지는 초단기 실행 환경인 **V8 Isolates**에 맞춰 설계된 플랫폼이다. 이 때문에 기존 클라우드(오래 켜두는 VM·베어메탈)와 서버를 생성·발견·배포하는 방식이 완전히 달랐다.

> **V8 Isolates란?**
> 크롬(Chrome) 브라우저의 자바스크립트 엔진(V8)이 웹페이지 탭마다 메모리를 격리해 실행하는 아주 가벼운 샌드박스 단위다. VM이나 컨테이너처럼 OS를 통째로 띄우지 않고 수 밀리초(ms) 만에 켜져 짧은 HTTP 요청을 처리하고 바로 사라진다. 반면 Discord 음성 서버는 통화가 이어지는 몇 시간 동안 계속 켜져 있어야 해서 플랫폼의 기본 전제와 정면으로 충돌했다.

### 4.1 서비스 디스커버리 역전: Hosts Dial In (etcd → Valkey)

**서비스 디스커버리(Service Discovery)** 는 사용자가 음성 채널에 접속할 때 *"지금 살아있고 여유 있는 음성 서버 IP가 어디지?"* 를 찾아주는 **실시간 서버 출석부(전화번호부)** 다.

- **기존 방식 (중앙에서 프로비저닝 후 등록)**:
  - **프로비저닝(Provisioning)** 은 서버(VM·머신)를 새로 빌려 켜고 IP·설정을 세팅해 쓸 수 있는 상태로 만드는 작업이다.
  - 기존 클라우드에서는 Discord가 직접 "이 도시에 서버 10대 켜줘" 하고 프로비저닝했기 때문에, 서버가 켜지기 전부터 IP와 이름을 알고 출석부(디스커버리)에 직접 등록할 수 있었다.
- **Cloudflare 방식 (호스트가 스스로 등록하는 Dial-in 구조로 역전)**:
  - Cloudflare에서는 플랫폼 스케줄러가 유지보수나 트래픽 분산 때문에 **Discord에 사전 예고 없이** 컨테이너를 알아서 띄웠다 회수한다.
  - Discord 쪽에서는 새 서버가 언제 어디서 생겼는지 알 수 없으므로, **새로 부팅된 음성 서버가 디스커버리에 직접 전화를 걸듯 "저 지금 떴고 IP는 OOO입니다" 하고 자진 등록(Dial-in)** 하도록 방향을 뒤집었다.
  - 실행 중에는 주기적으로 "아직 살아있음"을 재등록(체크인)하고, 정상 종료 시 등록을 해제한다.

```mermaid
sequenceDiagram
  participant CF as Cloudflare 스케줄러
  participant H as Voice Host (SFU)
  participant V as Discovery Service / Valkey (GCP)

  CF->>H: 예고 없이 컨테이너 생성 (유지보수·부하 이동)
  H->>V: 부팅 후 자진 등록 (Dial-in, 10분 TTL)
  loop 실행 중 주기적 체크인
    H->>V: 주기적 재등록 (10분 TTL 연장)
  end
  Note over H,V: 갑작스러운 장애/회수로 체크인이 끊기면 10분 뒤 자동 삭제
  H->>V: 정상 종료 시 등록 해제 (Unregister)
```

- **출석부 저장소 교체 (`etcd` → `Valkey`)**:
  - **etcd**: Kubernetes 등에서 설정·서버 목록을 저장하는 **강한 일관성(Raft 합의) 기반 키-값 저장소**다. 정확성은 높지만 모든 쓰기를 여러 노드가 합의해야 해, 소규모 플릿 시절 설계로는 **25,000대** 호스트의 빈번한 체크인을 감당하지 못하고 지연이 치솟아 장애 직전까지 몰렸다.
  - **Valkey**: Redis에서 파생된 오픈소스 **인메모리 키-값 저장소**로, 메모리 기반이라 대량 체크인과 TTL 만료 처리에 훨씬 빠르다.
  - Discord는 GCP 매니지드 **Valkey**에 **10분 TTL**(Time To Live, 유효기간 10분 내 재등록 없으면 자동 삭제)을 붙여 신규 Cloudflare 호스트를 먼저 분리 수용했다. 이후 기존 레거시 SFU 레코드도 전환 기간 동안 etcd와 Valkey 양쪽에 동시에 기록하는 **이중 쓰기(double-write)** 를 거쳐 안전하게 Valkey로 이관한 뒤 etcd를 은퇴시켰다.

### 4.2 Spot 인스턴스처럼 다루기: Recreate와 5분 종료 지연

일반 클라우드 서버는 내가 끄기 전까지 계속 켜져 있지만, Cloudflare 컨테이너는 남는 자원을 쓰다 클라우드가 필요하면 언제든 예고 없이 회수(**load-shed**)해 가는 **Spot 인스턴스**와 비슷하게 동작한다. 게다가 정기 유지보수로 **최소 월 1회 컨테이너가 강제 재부팅**된다.

- Discord 음성 호스트 하나에는 두 계층이 함께 올라간다.
  - **Stateful Control Plane (상태 유지 제어 계층)**: 통화 참가자 목록, 음소거 여부, 누가 누구에게 스트림을 보낼지 기억한다.
  - **Stateless Media Plane (무상태 미디어 계층)**: 오디오·영상 UDP 패킷을 실시간 중계한다(통화가 끝날 때까지 UDP 연결 유지).
  - 따라서 배포나 회수로 호스트가 갑자기 사라지면 진행 중인 통화가 끊긴다.
- **Recreate, Not Restart (재시작이 아닌 재생성)**:
  - Cloudflare에서는 코드 배포 시 기존 서버의 프로세스만 껐다 켜는(restart) 대신, 새 이미지로 컨테이너를 아예 **새로 생성(recreate)** 해야 한다.
  - Discord는 구버전 이미지 호스트의 recreate를 요청하고 새 컨테이너 복귀를 확인(폴링)하는 자체 디플로이어를 만들었다.
  - 한 PoP의 컨테이너를 동시에 recreate하면 순간적으로 가용 서버가 0대가 될 수 있다. 이를 막기 위해 컨테이너 내부 관리 프로세스(**supervisor**)가 종료 신호를 가로채 **실제 종료를 5분 지연**시킨다. 이 5분 사이 새 호스트가 먼저 뜨므로, 끊긴 통화가 먼 다른 리전으로 튕기지 않고 같은 리전의 새 호스트에 바로 재연결된다.

### 4.3 호스트당 워커 밀도 튜닝: 4 → 2 → 4 → 8

| 시점 | 호스트당 워커 수 | 상황 및 조치 |
| --- | --- | --- |
| 초기 배포 (2025.05 초) | **4개** | 기존 벤더 표준 밀도 적용 → US East에서 패킷 로스 **1.5~2%** 발생 (기존 <0.5%) |
| 단기 완화 | **2개** | 밀도 절반 축소 → 패킷 로스 즉시 기존 수준으로 복귀 (단, 호스트당 수용력 감소) |
| 파일럿 (2025.06 초) | **4개** | Cloudflare의 **UDP 버퍼 수정** 적용 후 암스테르담에서 4워커 재검증 |
| 글로벌 기본값 (2025.09 말) | **8개** | 최종적으로 초기 목표의 2배인 호스트당 8워커로 확장 정착 |

- **US East 패킷 로스 원인 — NIC 송신 큐 경합(NIC Queue Contention)**:
  - 네트워크 카드(NIC)에서 패킷을 밖으로 내보내는 출구를 **송신 큐(transmit queue)** 라고 한다.
  - 기존 베어메탈에서는 워커 4개가 각자 전용 차선(멀티큐 NIC)을 썼지만, 당시 Cloudflare 컨테이너 런타임은 멀티큐 NIC를 컨테이너에 노출하지 않아 **4개 워커가 외길 차선(단일 큐)을 공유**했다.
  - 결국 피크 시간대에 패킷이 몰리면서 리눅스 커널의 송신 버퍼(send-buffer)에서 UDP 패킷이 버려졌고, Cloudflare의 UDP 버퍼 수정 이후 오히려 호스트당 **8워커**까지 밀도를 높일 수 있었다.

---

## 5. 심층 장애 분석 ①: 25초 무응답 행 (The 25-Second Hangs)

- **증상 (2026년 초)**: 일부 PoP(특히 **LA PoP**)의 음성 인스턴스가 **최대 25초 이상 완전 무응답** 상태에 빠졌으나, 애플리케이션 로그에는 아무 흔적도 남지 않았다.
- **원인 규명**: Cloudflare 커널 팀이 다른 고객 제보와 함께 호스트 VM 레벨의 I/O 스톨을 포착했다.
  - 원인은 **신규 디스크 환경의 페이지 캐시(Page Cache) 누적**이었다.
  - 쓰기(write)가 많은 워크로드가 메모리 페이지 캐시를 가득 채운 뒤, 커널이 **수 GB 분량의 dirty page를 한꺼번에 디스크로 flush**하는 순간 해당 블록 디바이스의 모든 writer가 flush 완료까지 통째로 멈췄다(stall).
  - 최신 하드웨어가 들어간 PoP에 Discord 워크로드가 더 많이 배치되어 빈도가 높았다.
- **해결 (Cloudflare 측 수정)**:
  1. 커널 튜닝으로 dirty page를 더 자주(작은 단위로) flush하도록 변경.
  2. VMM(가상 머신 모니터)의 **동기 I/O 경로(sync I/O path)** 개선.
- Discord가 상세 텔레메트리를 제공해 호스트 메트릭과 상관관계를 입증함으로써 Cloudflare 전체 고객에게 개선이 적용됐다.

---

## 6. 심층 장애 분석 ②: 유럽 피크 타임 핑 스파이크 (2중 근본 원인)

2025년 말 부쿠레슈티(Bucharest)·스톡홀름(Stockholm)에 신규 **Rust 기반 SFU**를 Cloudflare로 이전한 뒤 피크 타임 핑이 상승하기 시작해, 2026년 2월에는 **클라이언트 핑 500ms(0.5초) 초과** 및 로봇 음성(robotic audio) 제보가 잇따랐다. 라우팅 이상, 피어링, DDoS 가설은 모두 기각되었다.

### 6.1 결정적 단서: eBPF Passive Probe로 지연 구간 격리

```text
[물리 NIC] ──(정상)──▶ [가상 NIC] ──▶ [VM / Discord Rust SFU 내부 ★지연 발생★] ──▶ [가상 NIC] ──(정상)──▶ [물리 NIC]
     ▲                                                                                                ▲
     └─────────────────────── Cloudflare eBPF 프로브 (헬스체크 시그니처 타임스탬프 비교) ────────────────────────┘
```

- Discord 음성 헬스체크 패킷은 연결 상태를 추적하지 않고도 와이어에서 식별 가능한 **고정 페이로드 시그니처**를 가진다.
- Cloudflare 성능 팀이 호스트 네트워크 스택에 **eBPF 프로그램**을 붙여 모든 헬스체크 패킷의 NIC 도착·출발 시각을 비침투적(passive)으로 측정했다.
- **구간 분리 결과**: `물리 NIC ↔ 가상 NIC` 구간은 양방향 모두 정상 → 병목은 **VM 내부(Discord 앱)** 임을 확정.
- 문제 리전 컨테이너 접근 권한 공유 후 수 분 만에 **최대 860ms futex 스톨**, 스파이크 시점 **단일 코어 CPU 100% 점유 스레드**, **소켓 수신 버퍼 증가**를 확인했고, 며칠 뒤 플레임 그래프(flame graph)로 끝단 원인을 규명했다.

### 6.2 근본 원인 A (애플리케이션): Rust Tokio `select!`의 Write Starvation

- **구조**: SFU는 워커 스레드 8개 실행. 각 워커는 전용 UDP 소켓 + 싱글 스레드 **Tokio** 런타임 + `select!` 이벤트 루프를 가진다.
- **경합하는 두 Future**:
  - `recv` future: 소켓에서 수신 패킷을 꺼냄.
  - `flush` timer: 송신 큐에 쌓인 패킷을 밖으로 보냄(`send()`).
- **발생 메커니즘**:
  - 피크 트래픽에서 소켓 수신 버퍼가 비지 않으면 `recv` future가 **항상 Ready** 상태가 된다.
  - Tokio에는 이를 막기 위한 **128-poll yield budget**이 있지만, 피크 트래픽에서는 128번 폴링이 **수 마이크로초** 만에 소진되고 다시 `recv`가 Ready 상태라 이벤트 루프가 `recv`만 무한 폴링한다.
  - 결과적으로 `flush` 타이머가 실행되지 못하는 **송신 기아(write starvation)** 발생 → 스레드 CPU 100%, `media_batch.latency_microseconds`(송신 큐 대기 시간)가 평소 **~1ms → 수백 ms**로 폭증.
- **해결 (2026년 3월 초)**: **9ms budget** 도입.
  - 마지막 `send()` flush 이후 **9ms**가 지났으면 해당 poll에서 `select!`의 `recv` 분기를 비활성화하여 `flush` 타이머를 강제 실행한다.
  - 배포 직후 p99 지연이 급감했으나, 피크 시간대 잔여 스파이크가 여전히 남아 있었다.

### 6.3 근본 원인 B (인프라/커널): Softirq Noisy Neighbor

```mermaid
flowchart LR
  subgraph Before["수정 전: 단일 vCPU 충돌"]
    VN1["단일 virtio-net 큐"] --> IRQ1["Receive softirq<br/>(vCPU 0 집중)"]
    W1["Discord SFU 워커 스레드"] -. "같은 vCPU 0 스케줄링 시<br/>softirq가 워커를 선점(스톨)" .-> IRQ1
  end

  subgraph After["수정 후: 코어 격리 (taskset + RPS)"]
    VN2["단일 virtio-net 큐"] --> RPS["RPS<br/>(Receive Packet Steering)"]
    RPS --> C0["vCPU 0, 1 (IRQ / softirq 전용)"]
    W2["Discord SFU 워커 스레드"] -- "taskset CPU affinity 격리" --> C2["vCPU 2..N (워커 전용)"]
  end
```

- **원인**: 당시 Cloudflare VM은 **VM당 단일 virtio-net 큐**만 노출해 모든 수신 softirq 처리가 **단일 vCPU**에 몰렸다.
  - Discord 워커 스레드가 하필 그 동일한 vCPU에 스케줄링되면, 패킷 버스트 시 softirq(`net_rx_action`, `local_bh_enable`)가 워커 스레드를 실행 도중 선점(preempt)해 지터를 유발했다.
  - 1차 수정 이후 수집한 플레임 그래프에서 `net_rx_action`과 `local_bh_enable` 프레임이 잔여 스파이크 시점과 정확히 일치했다.
- **해결 (2026년 3월 11일경)**:
  1. 컨테이너 entrypoint에서 **`taskset`**으로 CPU affinity를 설정해 Discord 워커 스레드가 Receive IRQ가 고정된 vCPU에 배치되지 않도록 격리.
  2. **RPS(Receive Packet Steering)**를 활용해 softirq 처리를 워커가 없는 다른 코어들로 분산.
- **결과**: 두 수정 적용 직후 첫 피크 타임부터 스파이크가 완전히 사라졌고(스톡홀름 p95 핑·Bad Ping 비율 급감), 유럽 트래픽을 Cloudflare로 복귀시키고 fallback 용량을 철수했다.
- **장기 계획**: Cloudflare가 **multi-queue virtio-net**을 지원하는 하이퍼바이저로 컨테이너 플랫폼을 이전 중이며, 완료되면 CPU affinity 워크어라운드는 제거할 예정이다.

---

## 7. 전체 이슈 및 해결 요약표

| 단계/영역 | 문제 현상 | 근본 원인 | 해결 방법 |
| --- | --- | --- | --- |
| **Phase 0 (아이슬란드)** | 혼합 리전 통화 핑 2.7배 급증, 로스 +9% | 통화당 단일 SFU 고정 배치로 원격 참가자 패킷 왕복 | 기존 리전 대체 우선으로 전환, 스마트 통화 배치는 장기 과제로 분리 |
| **Phase 1 (로테르담)** | Orange ISP 피크 지연 >1s, freeze +30% | Orange–Cloudflare 간 Telia 트랜짓 핸드오프 포화 | 롤백 후 직접 피어링 협상 + 파리/런던 PoP 배포, 사전 피어링 검증 프로세스 도입 |
| **디스커버리** | 25,000 호스트 규모에서 etcd 지연·한계 + 예고 없는 호스트 생성 | Pull/예고 없는 스케줄링 모델 + etcd 확장 한계 | 호스트 자체 등록(Dial-in) + GCP Valkey(10분 TTL), 이중 쓰기 후 etcd 은퇴 |
| **호스트 생명주기** | 배포/유지보수 중 통화 끊김, 순간 인스턴스 0 위험 | V8 Isolate 기반 Spot형 회수 + 월 1회 재부팅 | Recreate 디플로이어 + supervisor 종료 5분 지연으로 교체 윈도우 확보 |
| **US East 패킷 로스** | 4워커 구성에서 패킷 로스 1.5~2% | 멀티큐 NIC 미노출로 4워커가 단일 송신 큐 경합 | 임시 2워커 축소 → Cloudflare UDP 버퍼 수정 후 4 → **8워커** 확장 |
| **25초 무응답 행** | LA PoP 등에서 25초+ 무응답, 앱 로그 없음 | 신규 디스크 페이지 캐시 누적 후 수 GB 일괄 flush로 I/O 스톨 | Cloudflare dirty page 빈번 flush 튜닝 + VMM sync I/O 경로 수정 |
| **유럽 핑 스파이크 ①** | 피크 핑 >500ms, 송신 큐 지연 수백 ms | Tokio `select!`에서 `recv` 항상 Ready → `flush` 타이머 기아 | 9ms 경과 시 `recv` 분기 비활성화(9ms budget)해 강제 flush |
| **유럽 핑 스파이크 ②** | 앱 수정 후에도 피크 잔여 지터 지속 | 단일 virtio-net 큐의 softirq가 동일 vCPU의 워커 선점 | `taskset` CPU affinity 격리 + RPS 분산 (향후 multi-queue virtio-net 이전) |

---

## 8. 향후 계획 및 실무 시사점

### 향후 계획
- 남은 일부 리전과 원래 동기였던 **레이캬비크·오클랜드** 등 신규 커버리지 리전은 스마트 통화 배치(call placement) 작업과 함께 점진적 확대.
- 원칙: **메트릭 기반 점진적 램프업(slow ramps) + 사전 피어링 분석 + 인프라 벤더와의 공동 디버깅**.

### 실시간 미디어/VoIP 엔지니어링 시사점
1. **지리적 거리만으로 품질이 결정되지 않는다**: 단일 SFU 구조에서의 참가자 분포(혼합 리전 배치)와 ISP–벤더 간 **피어링/트랜짓 경로**가 물리적 거리만큼 중요하다.
2. **HTTP/정적 워크로드에서는 안 보이는 커널·스케줄링 병목이 실시간 UDP에서는 즉시 드러난다**: NIC 단일 큐 경합, 페이지 캐시 flush 스톨, 이벤트 루프의 read/write starvation, virtio-net softirq 선점 모두 저지연 미디어 워크로드에서 치명적이다.
3. **경계 구간 관측성(eBPF)의 위력**: 앱과 인프라 경계에서 책임을 가릴 때, 와이어 시그니처 기반 eBPF 패시브 프로브로 `물리 NIC ↔ 가상 NIC ↔ VM 내부`를 정확히 분리한 것이 수 주간의 디버깅 돌파구가 되었다.

---

## 참고 키워드

SFU, Edge PoP, Direct Peering, Transit Backbone, Valkey, etcd, Graceful Drain, NIC Queue Contention, Page Cache Flush, VMM Sync I/O, eBPF Passive Probe, Futex Stall, Rust Tokio `select!`, Write Starvation, virtio-net, Softirq (`net_rx_action`, `local_bh_enable`), `taskset`, Receive Packet Steering (RPS), Expand Ratio
