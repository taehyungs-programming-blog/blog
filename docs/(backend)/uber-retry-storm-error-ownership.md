---
layout: default
title: "Uber Retry Storm 방어: Error Ownership 아키텍처 정리"
parent: "Backend"
nav_order: 27
permalink: "/(backend)/uber-retry-storm-error-ownership/"
---

# Uber Retry Storm 방어: Error Ownership 아키텍처 정리

- 출처: [How Uber Protects Against Retry Storms](https://www.uber.com/blog/protecting-against-retry-storms/)
  (Uber Engineering Blog, Deepanshu Mehndiratta · Alok Srivastava · Vibhor Dhingra, 2026-09-17)

## 1. 한 줄 요약

마이크로서비스 호출 체인이 깊을 때 각 hop이 독립적으로 재시도(retry)하면 장애 시 트래픽이 깊이에 따라 기하급수적으로 폭증(**Retry Storm**)하며, Retry Budget(예: 10%)만으로도 깊은 체인에서는 증폭을 막기 어렵다. Uber는 **"어느 hop에서 retry할 것인가"** 를 제어하는 **Error Ownership** 모델을 도입해, 공유 인프라(**SDA** + **Retry Middleware**)가 에러 응답 헤더 `x-uber-error-claim`으로 원인 소유 여부를 자동 전파하고 **에러를 직접 만든 서비스(owner)의 직전 caller에서만 retry**하도록 제한했다. 이를 통해 실제 장애(2025-11-18)에서 **950만 건의 불필요한 재시도 요청을 차단**하고, 서비스 메시 전체의 최대 Retry Storm 반경(radius)을 **25 → 3(평균 20 → 2)** 으로 줄였다.

### 핵심 정량 성과 요약

| 지표 | 적용 전 / 비교군 | 적용 후 (Error Ownership) | 비고 |
| --- | --- | --- | --- |
| 2025-11-18 장애 시 차단한 불필요 요청 | Retry Budget만 적용 시 트래픽 **+46% ~ +135%** 추정 | **950만 건 차단** | 단일 caller 최대 **20만 건** 절감 |
| 최대 Retry Storm Radius (전체 사용자 API) | **25** | **3** | 폭증 가능 호출 경로 최대 깊이 |
| 평균 Retry Storm Radius | **20** | **2** | 서비스 메시 전반 적용 결과 |

---

## 2. 문제 상황: 각 서버가 규칙대로 했는데 왜 트래픽이 폭증하는가

사용자 요청이 `A → B → C → D` 순서로 흐르고, `D`가 사용하는 DB 과부하로 에러가 발생하기 시작했다고 가정해 보자. 모든 서비스에는 *"하위 호출이 실패하면 1번 더 시도(retry)한다"* 라는 지극히 평범한 규칙이 설정되어 있다. *(호출 체인 구조는 1:1 호출·각 hop 1회 retry 기준이며, 초당 요청 수와 DB 과부하는 원리 이해용 예시다.)*

```mermaid
flowchart TD
  U["사용자 요청 1건"] --> A["A (1회)"]
  A -->|"첫 시도"| B1["B ①"]
  A -->|"retry"| B2["B ②"]
  B1 -->|"첫 시도"| C1["C ①"]
  B1 -->|"retry"| C2["C ②"]
  B2 -->|"첫 시도"| C3["C ③"]
  B2 -->|"retry"| C4["C ④"]
  C1 -->|"첫 시도"| D1["D ①"]
  C1 -->|"retry"| D2["D ②"]
  C2 -->|"첫 시도"| D3["D ③"]
  C2 -->|"retry"| D4["D ④"]
  C3 -->|"첫 시도"| D5["D ⑤"]
  C3 -->|"retry"| D6["D ⑥"]
  C4 -->|"첫 시도"| D7["D ⑦"]
  C4 -->|"retry"| D8["D ⑧"]
  style D1 fill:#f88
  style D2 fill:#f88
  style D3 fill:#f88
  style D4 fill:#f88
  style D5 fill:#f88
  style D6 fill:#f88
  style D7 fill:#f88
  style D8 fill:#f88
```

| 노드 | 깊이 (`d`) | 받는 호출 수 | 증폭 경로 |
| --- | --- | --- | --- |
| A | 0 | 1 | 사용자 요청 1건 |
| B | 1 | 2 | A가 1회 + retry 1회 |
| C | 2 | 4 | B의 2회 호출이 각각 C를 2회 호출 |
| D | 3 | **8** | C의 4회 호출이 각각 D를 2회 호출 (`2^3 = 8`) |

### 왜 모든 상위 hop의 retry가 헛수고이자 독이 되는가

```mermaid
sequenceDiagram
  participant B
  participant C
  participant D
  B->>C: 호출 1
  C->>D: 호출
  D-->>C: 에러
  C->>D: retry
  D-->>C: 에러
  C-->>B: 에러 반환 (D는 이미 2회 호출됨)
  Note over B: B 입장에서는 직전 서버 C가 에러 → 규칙대로 retry
  B->>C: 호출 2 (retry)
  C->>D: 호출
  D-->>C: 에러
  C->>D: retry
  D-->>C: 에러
  C-->>B: 에러 반환 (D가 또 2회 호출됨)
  Note over D: B 요청 1건에 D는 총 4회 타격
```

1. **근본 원인**: 모든 서버가 에러를 *"내 직전 하위 서버에서 난 에러"* 로만 인식한다. 아래에서 이미 재시도를 끝내고 올라온 실패인데도 각자 자기가 처음 retry하는 줄 알고 다시 요청을 보낸다.
2. **장애 가속**: 평소 초당 1,000건을 받던 `D`가 이미 DB 과부하로 힘든 상태에서 초당 8,000건의 요청 폭탄을 맞게 되고, 에러율이 더 오르며 회복할 틈 없이 연쇄 장애가 길어진다.
3. **무의미한 상위 retry**: `A`나 `B`가 재시도해 봐야 결국 같은 경로를 타고 과부하 상태의 `D`에 다시 도달한다. 의미 있는 재시도는 `D` 바로 앞의 **`C → D` 단 한 구간**뿐이다.

### Uber의 해법 한눈에 보기

에러 응답에 **"이 에러를 내가 직접 만들었는가(`claim` / `unclaim`)"** 를 헤더로 붙여 올린다.

```mermaid
sequenceDiagram
  participant A
  participant B
  participant C
  participant D
  A->>B: 호출
  B->>C: 호출
  C->>D: 호출
  D-->>C: 에러 + claim (내가 원인)
  Note over C: claim 확인 → 원인 바로 위이므로 1회 retry
  C->>D: retry
  D-->>C: 에러 + claim
  C-->>B: 에러 + unclaim (내 원인이 아님 · 이미 retry 완료)
  Note over B: unclaim 확인 → retry 생략
  B-->>A: 에러 + unclaim
  Note over A: unclaim 확인 → retry 생략
  Note over D: D는 총 2회만 호출됨 (기존 8회 → 2회)
```

| 노드 | 기존 단순 retry | Error Ownership 적용 |
| --- | --- | --- |
| A | 1 | 1 |
| B | 2 | 1 |
| C | 4 | 1 |
| D | **8** | **2** |

### 핵심 용어 정리

| 용어 | 의미와 역할 |
| --- | --- |
| **Retry Storm** | 장애 시 여러 hop의 재시도가 곱해져 하위 서비스 요청량이 기하급수적으로 폭증하는 현상 |
| **Depth (`d`)** | 호출 체인에서 노드의 깊이(최상위 진입 노드가 `0`) |
| **Retry Budget (`B`)** | 전체 요청 대비 retry로 보낼 수 있는 최대 비율 상한(예: `10%`) |
| **Caller / Callee** | 요청을 호출하는 상위 서비스(caller) / 호출받는 하위 서비스(callee) |
| **Error Ownership** | 에러를 직접 발생시킨 원인 서비스가 해당 에러를 "소유"한다는 책임 개념 |
| **`claim` / `unclaim`** | *"이 에러는 내가 만들었다"*(`claim`) vs *"하위에서 전달된 증상이다"*(`unclaim`) 표시 |
| **`x-uber-error-claim`** | `claim` / `unclaim` 상태를 상위로 전파하는 표준 에러 응답 헤더 |
| **SDA** | Service Dependency Analysis Solution. 서비스의 inbound·outbound 실패를 상관 분석해 헤더를 자동 부착하는 인프라 컴포넌트 |
| **Retry Middleware** | caller 측에서 `x-uber-error-claim` 헤더를 보고 retry 실행 여부를 판단하는 공유 미들웨어 |
| **Fail-close / Fail-open** | 의존성 실패 시 나도 함께 실패하는 필수 호출(`fail-close`) vs 실패해도 무시하고 진행하는 선택 호출(`fail-open`) |
| **Context Propagation** | 요청 ID 등 분산 추적 맥락을 하위 호출로 끊기지 않게 전파하는 메커니즘 |
| **Max Retry Storm Radius** | retry storm이 발생할 수 있는 호출 경로의 최대 깊이 |

---

## 3. 기존 방어 전략의 한계와 세 방식 정량 비교

### 3.1 균일 retry와 대안들이 한계에 부딪힌 이유

기존 retry는 **맥락을 모르는(context-agnostic)** 방식이다. 일시적·낮은 실패율에서는 가용성을 높여 주지만, 중간~심각한 장애(degradation)에서는 힘든 서비스에 부하를 덧붙여 상위 전체로 장애를 증폭시킨다.

Uber가 먼저 검토했다가 기각한 대안들은 다음과 같다.

| 검토한 대안 | 기각 이유 |
| --- | --- |
| **서비스별 retry 설정 수동 튜닝** | 수동 관리 부담이 크고, 서비스 여러 hop이 엮인 전체 증폭 효과를 제어하지 못함 |
| **Retry Budget 단독 적용** | 각 hop이 10%만 재시도해도 깊은 호출 체인과 fan-out 구조에서는 곱셈 증폭이 여전히 남음 |
| **하위 에러 코드를 상위로 번역 전파** | 거대한 fan-in/fan-out과 수시로 변하는 호출 그래프 때문에 수천 개 서비스 규모로 확장 불가 |

#### 일반 에러 본문(`errorMsg` / `errorDetail`)과 무엇이 다른가

에러 본문에 원인 메시지를 담아 올리는 방식은 흔하지만, **공유 인프라 차원의 자동 retry 제어**에는 맞지 않는다. 수천 개 서비스가 제각각 다른 JSON 구조·에러 코드를 쓰고, 중간 서비스가 하위 에러를 자기 에러로 감싸면 원인이 묻히기 때문이다.

| 비교 항목 | 에러 본문 (`errorMsg` / `errorDetail`) | `x-uber-error-claim` 헤더 |
| --- | --- | --- |
| **작성 주체** | 각 서비스 애플리케이션 코드가 직접 작성 | 공유 인프라(SDA)가 자동 판정·부착 |
| **포맷 일관성** | 서비스마다 제각각 | 서비스 메시 전체에서 단일 표준 |
| **소비 주체** | 개발자(디버깅) 또는 특정 caller 코드 | 공유 Retry Middleware |
| **전달 의미** | 무엇이 잘못되었는가(상세 사유) | 이 서비스가 원인인가(retry 여부 판단 신호) |

즉, 에러 원인을 위로 알린다는 아이디어 자체보다 **retry 판단 신호를 단일 헤더로 표준화하고 서비스 코드 수정 없이 인프라가 자동으로 채우게 만든 것**이 핵심 엔지니어링 기여다.

---

### 3.2 세 가지 방식의 트래픽 증폭 비교

`A → B → C → D → E → F → G` (1:1 체인, `D`에서 에러 발생, 기본 요청량 `N`, 모든 hop 1회 retry)를 기준으로 비교하면 차이가 극명하다.

```mermaid
flowchart LR
  subgraph Naive["단순 retry (R^d × N)"]
    A1["A (N)"] --> B1["B (2N)"] --> C1["C (4N)"] --> D1["D 에러 (8N)"] --> E1["E~G (8N)"]
  end
  subgraph Owner["Error Ownership (원인 바로 위에서만 retry)"]
    A2["A (N)"] --> B2["B (N)"] --> C2["C (N)"] -->|"여기서만 retry"| D2["D owner (1.1N)"] --> E2["E~G (1.1N)"]
    D2 -. "claimed" .-> C2
    C2 -. "unclaimed" .-> B2
    B2 -. "unclaimed" .-> A2
  end
  style D1 fill:#f88
  style D2 fill:#f88
```

| 노드 (깊이 `d`) | A (0) | B (1) | C (2) | D (3 · 장애) | E~G (4~6) |
| --- | --- | --- | --- | --- | --- |
| **단순 retry (`R^d`)** | `N` | `2N` | `4N` | **`8N`** | `8N` |
| **Retry Budget 10% (`(1+B)^d`)** | `N` | `1.1N` | `1.21N` | **`1.33N`** | `1.33N` |
| **Error Ownership (+ Budget 10%)** | `N` | `N` | `N` | **`1.1N`** | `1.1N` |

- Retry Budget 10%를 적용해도 체인 깊이가 깊어질수록 `(1.1)^d`로 곱해진다. 예를 들어 Uber에 실제로 존재하던 최대 체인 깊이 `25`를 대입하면 `1.1^25 ≈ 10.8배`까지 불어날 수 있다.
- 반면 **Error Ownership은 체인 깊이와 무관하게 `C → D` 한 구간에서만 retry가 허용**되므로 상류 전체로 증폭이 번지지 않는다.

---

### 3.3 Retry는 실제로 가용성을 얼마나 올려 주는가

`C`가 바라보는 `D`의 체감 가용성(Retry Budget `10%`, 최대 1회 retry, 에러가 서로 독립적이라고 가정):

| D 원본 가용성 | D 에러율 (`e`) | Retry 후 에러율 | Retry 후 체감 가용성 |
| --- | --- | --- | --- |
| 99.9% | 0.1% | 0.0001% | **99.9999%** |
| 99% | 1% | 0.01% | **99.99%** |
| 95% | 5% | 0.25% | **99.75%** |
| 90% | 10% | 1% | **99%** |
| 80% | 20% | 12% | 88% |
| 70% | 30% | 23% | 77% |

- 에러율이 Budget 이하(`e ≤ 10%`)일 때는 실패 요청을 모두 재시도할 수 있어 잔여 에러가 `e²`로 급감한다(예: `5% × 5% = 0.25%`).
- 에러율이 Budget을 넘으면(`e > 10%`) 10% 분량만 재시도할 수 있어 효과가 급격히 떨어진다(예: 에러율 20%일 때 미재시도 10% + 재시도 10% 중 실패 2% = `12%`).
- 더 중요한 점은 **실제 고에러 장애(과부하, 불량 DB 호스트, 샤딩 장애)는 독립적·무작위 에러가 아니라는 것**이다. 재시도해도 성공 확률이 낮고 오히려 부하만 키우므로, 재시도를 **원인 서비스 바로 앞 hop 1곳**으로 엄격히 제한하는 것이 합리적이다.

---

## 4. 핵심 메커니즘: Error Ownership 판정과 전파

### 4.1 증상과 원인의 구분: SDA의 자동 판정

요청 경로(request path) 안에서 동작하는 **SDA(`SDA@B`)** 는 서비스 `B`가 에러를 반환하려는 순간 딱 한 가지를 확인한다.

> **"서비스 `B`가 이 요청을 처리하면서 아래로 보낸 outbound 호출 중 실패한 것이 있었는가?"**

```mermaid
flowchart TD
  S["서비스 S가 에러 반환"] --> Q{"S의 outbound 호출 중<br/>실패가 있었는가?"}
  Q -->|"있음"| U["S의 에러는 하위 전파 증상<br/>→ unclaim 헤더 부착"]
  Q -->|"없음"| C["S가 직접 만든 원인 (owner)<br/>→ claim 헤더 부착"]
```

```mermaid
flowchart LR
  A["Upstream A"] --> B1
  subgraph B["서비스 B (공유 인프라 내장)"]
    B1["B 애플리케이션 코드"]
    SDA["SDA@B<br/>(inbound · outbound 상관 분석 후<br/>x-uber-error-claim 헤더 부착)"]
    MW["RetryMW@B<br/>(헤더 기반 retry 여부 결정)"]
  end
  B1 --> C["Downstream C"]
```

| 상황 | SDA가 관측하는 사실 | A로 반환되는 헤더 |
| --- | --- | --- |
| `C`가 실패해서 `B`도 실패 | outbound `C` 호출 실패 존재 | **`unclaim`** |
| `C`는 성공했는데 `B` 로직에서 실패 | outbound 호출 전부 성공 | **`claim`** |

`B`의 서비스 개발자는 헤더를 직접 만질 필요가 없다. 공유 인프라(SDA와 Retry Middleware)가 요청 경로에서 자동으로 판정하고 헤더를 붙인다.

---

### 4.2 Caller의 Retry 의사결정 매트릭스

| Callee 에러 여부 | Callee의 `x-uber-error-claim` 헤더 | Caller Retry 실행? | Caller가 상위로 보내는 헤더 |
| --- | --- | --- | --- |
| 없음 (Caller 자체 에러) | - | - | **`Claim`** |
| 있음 | **`Claimed`** | **Yes** | **`Unclaim`** |
| 있음 | **`Missing`** (헤더 누락) | **Yes** | **`Unclaim`** |
| 있음 | **`Unclaimed`** | **No** | **`Unclaim`** |

### 4.3 비협조적 환경(Missing 헤더) 처리

실제 대규모 서비스 메시에서는 모든 하위 서비스가 SDA를 도입했거나 Context Propagation을 완벽히 지키지 못할 수 있다. 이 경우 에러 응답에 `x-uber-error-claim` 헤더가 아예 빠져(`Missing`) 올라온다.

- **규칙**: 헤더가 없는 에러를 **처음 마주친 상위 노드**가 1회 retry를 수행하고, 실패 시 그 위로는 **`unclaim`** 을 붙여 올려보낸다.
- **효과**: 하위 서비스에 적절한 retry 기회는 살려 주면서도, 그 이상 상위 체인으로 Retry Storm이 번지는 것을 즉시 차단한다.

```mermaid
flowchart LR
  A["A"] --> B["B (SDA · RetryMW 있음)"] --> C["C (SDA 미적용)"]
  C -. "에러 (헤더 Missing)" .-> B
  B -->|"Missing → 1회 retry"| C
  B -. "에러 + unclaimed" .-> A
  A -.-> N["A: unclaimed 확인 → retry 안 함"]
```

---

## 5. 프로덕션 엣지 케이스 3가지와 해결책

### 5.1 우연히 겹친 에러 (Coincidental Errors)

```mermaid
flowchart LR
  A["서비스 A<br/>(자체 캐시/DB 과부하 에러 10%)"] -->|"fail-open 호출"| B["B (무관한 에러 10%)"]
  A -->|"fail-open 호출"| C["C (무관한 에러 10%)"]
```

- **문제**: 서비스 `A`가 SDA가 추적하지 않는 내부 캐시/DB 문제로 자체 에러를 냈는데, 마침 같은 요청 안에서 **fail-open(선택적)** 으로 부른 `B`나 `C`도 무관한 에러를 냈다고 하자.
- 단순 규칙(*"하위 실패가 하나라도 있으면 무조건 unclaim"*)을 적용하면 `A`의 자체 에러가 잘못 `unclaim` 처리되어 `A`의 상위가 retry 기회를 잃게 된다.
  - 이론 예시(`A`, `B`, `C` 각각 10% 에러): `A`의 자체 에러 10건 중 `B` 또는 `C`가 겹칠 확률은 `1 - 0.9² = 19%` → **1.9건**이 오판된다.
  - Uber의 6개월치 SDA 실측 데이터: 분당 실패 100건 이상인 최악의 edge 상위 80% 구간에서도 caller·callee 동시 실패 비율은 약 **2%** 에 불과했다(이 경우 `10 × (1 - 0.98²) ≈ 0.396건`).
- **해결**: SDA가 각 서비스 간 의존성 실패 패턴을 학습·기억해 두고, **inbound 실패가 `fail-close`(필수) 의존성의 outbound 실패와 상관될 때만 `unclaim`** 한다. `fail-open` 실패만 겹친 경우에는 `claim`을 유지해 상위 retry 기회를 보전한다.

```mermaid
flowchart TD
  E["서비스 에러 발생"] --> Q{"fail-close 의존성의<br/>outbound 실패와 상관되는가?"}
  Q -->|"예"| U["unclaim (하위 원인)"]
  Q -->|"아니오 (fail-open 실패만 존재 포함)"| C["claim 유지 → 상위 retry 기회 보전"]
```

---

### 5.2 최소 1회 Retry 보장 (At-Least-Once Retry)

- **문제**: 실제 운영에서는 많은 중간 서비스(`B`)가 fail-close outbound(`C`)에 **retry 설정을 아예 켜 두지 않은 경우**가 있다. 만약 `B`가 retry를 하지도 않았는데 무조건 `unclaim`을 올려 `A`의 retry까지 막아 버리면, **전체 체인에서 retry가 단 한 번도 일어나지 않아 가용성이 떨어진다.**
- **해결 (`retry criteria satisfied` 신호)**: `B` 내부의 `RetryMW`가 *"이 에러가 retry 기준을 충족했는지"* 를 계산해 `SDA@B`에 전달한다. `B`가 retry를 수행하지 못했거나 설정이 없어 넘겨야 하는 경우 `SDA@B`가 소유권을 적절히 판정해 상위 `A`가 최소 1회 retry 기회를 이어받을 수 있도록 한다. *(단, 이 메커니즘이 새로운 retry 정책을 임의로 추가하지는 않으며, 체인 어딘가에 최소 1개의 retry 설정이 있어야 동작한다.)*

```mermaid
sequenceDiagram
  participant A as Upstream A (retry 설정 있음)
  participant B as Service B (retry 설정 없음)
  participant MW as RetryMW@B
  participant SDA as SDA@B
  participant C as Downstream C
  A->>B: 요청
  B->>C: 요청
  C-->>B: 에러 (claimed)
  MW->>MW: retry 기준 충족 여부 계산
  MW->>SDA: retry criteria satisfied 신호 전달
  SDA->>SDA: B의 에러 소유(claim/unclaim) 여부 결정
  B-->>A: 판정된 헤더와 함께 에러 반환
```

---

### 5.3 Context Drop (서비스 내부 맥락 단절)

- **문제**: 서비스 `C` 내부에서 비동기 스레드 전환 등으로 **Context Propagation이 끊기면**, `SDA@C`는 inbound 요청과 outbound(`D`) 호출을 연결하지 못한다.
- 결과적으로 `C`는 `D`의 실패를 자기 inbound와 매칭하지 못해 에러를 **`claim`으로 오판**하고, owner 판정이 한 칸 위(`C`)로 밀린다.

```mermaid
sequenceDiagram
  participant A
  participant B
  participant C as C (내부 context 단절)
  participant D
  A->>B: 요청
  B->>C: 요청
  C->>D: 요청 (C의 inbound와 매칭 끊김)
  D-->>C: 에러 (claimed)
  C->>D: retry (1구간)
  D-->>C: 에러
  C-->>B: 에러 (claimed · 매칭 실패로 C가 소유)
  B->>C: retry (2구간 · C가 D를 다시 호출)
  C-->>B: 에러
  B-->>A: 에러 (unclaimed)
  Note over A: unclaimed 확인 → A에서는 retry 중단
```

- **안전한 열화(Graceful Degradation)**: retry 구간이 원래 1개(`C↔D`)에서 2개(`C↔D`, `B↔C`)로 한 칸 늘어나지만, **`B`가 `A`로 `unclaim`을 보내면서 폭증이 즉시 멈춘다.**
- `B~D` 구간 요청 수는 Error Ownership이 없을 때의 **절반**으로 억제되며, `A` 왼쪽에 상위 노드가 5개 더 있더라도 기존이라면 발생했을 최악 **`32배`(`2^5`)** 폭증을 완벽히 차단한다.

---

## 6. 운영 적용 및 2025-11-18 실제 장애 검증

Error Ownership은 현재 **Uber 서비스 메시 전체의 사용자 대상 API 요청 경로**에서 프로덕션 운영 중이다. 공유 인프라(`Retry Middleware` + `SDA`)에 내장되어 있어 개별 마이크로서비스는 코드 수정 없이 보호받는다.

### 6.1 2025-11-18 실제 장애 사례

```mermaid
flowchart LR
  R["Root API"] --> X1["Hop 1"] --> X2["Hop 2"] --> X3["Hop 3"] --> X4["Hop 4"] --> CE["Core Entity Service<br/>(깊이 5 이상 · 인프라 장애로 에러율 급증)"]
  style CE fill:#f88
```

- **장애 상황**: 인프라 문제로 호출 체인 깊이 5 이상에 위치한 핵심 서비스(`Core Entity service`)의 에러율이 급증했다.
- **방어 결과**:
  - 기존 Retry Budget만 있었다면 장애를 겪던 서비스의 트래픽이 **46% ~ 135% 추가 증가**했을 것으로 계산되었다.
  - Error Ownership 덕분에 장애 서비스 바로 위를 제외한 상위 caller들의 재시도가 즉시 중단되었다.
  - 단일 caller 기준 최대 **20만 건**의 불필요한 요청을 억제했고, 서비스 메시 전체의 조상 노드에서 막아 낸 재시도를 root 기준으로 합산하면 **총 950만 건의 추가 요청을 차단**했다.

### 6.2 서비스 메시 전체 성과: Max Retry Storm Radius

모든 root API 노드의 호출 그래프를 분석해 *"retry storm이 발생할 수 있는 최대 호출 깊이(radius)"* 를 측정한 결과다.

| 지표 | 적용 전 | 적용 후 |
| --- | --- | --- |
| **최대 Retry Storm Radius** | 25 | **3** |
| **평균 Retry Storm Radius** | 20 | **2** |

---

## 7. 설계 결정 · 한계 · 전체 구조 요약

### 7.1 핵심 설계 결정 정리

| 설계 결정 | 채택 이유 |
| --- | --- |
| **횟수가 아닌 retry '위치' 제한** | Retry Budget만으로는 깊은 체인에서 `(1+B)^d` 곱셈 증폭을 막을 수 없음 |
| **공유 인프라(SDA + RetryMW) 구현** | 수천 개 서비스에 에러 코드 번역이나 수동 튜닝을 강제하는 것은 확장 불가 |
| **단일 응답 헤더(`x-uber-error-claim`) 전파** | 상위 caller가 에러의 원인 소유 여부를 표준 방식으로 판별 |
| **Missing 헤더는 최초 관측 노드가 retry 후 unclaim** | SDA 미도입·맥락 누락 서비스가 섞여 있어도 storm 반경을 1구간으로 제한 |
| **`fail-close` 상관일 때만 unclaim** | 우연히 겹친 `fail-open` 실패 때문에 정상적인 상위 retry 기회를 잃지 않도록 보호 |
| **`retry criteria satisfied` 신호 도입** | retry 설정이 없는 중간 서비스 때문에 체인 전체 retry가 0회가 되는 가용성 저하 방지 |

### 7.2 한계 및 원문에 공개되지 않은 영역

- **구조적 한계**:
  - 우연히 겹친 에러로 잘못 `unclaim` 될 가능성(실측 기반 `fail-close` 필터링으로 완화)
  - 호출 체인 전체에 retry 설정이 하나도 없는 경우에는 최소 1회 retry가 보장되지 않음
  - 서비스 내부 `Context Drop`이 발생하면 owner 판정이 한 hop 위로 밀림
  - SDA 미도입 서비스가 많은 구간에서는 `Missing` 폴백 규칙에 의존하게 됨
- **원문에 공개되지 않은 세부 정보**:
  - `x-uber-error-claim` 헤더의 구체적 직렬화 포맷 및 retry 기준 조건 세부(이미지 전용 다이어그램), API별 radius 세부 표
  - SDA의 정확한 배포 형태(인프로세스 라이브러리 vs 사이드카 프록시) 및 중앙 패턴 저장소 구조
  - 2025-11-18 장애의 트래픽 `+46% ~ +135%` 상세 산출식 및 메시 전체 단계적 롤아웃 기간·절차

### 7.3 전체 구조 한눈에 보기

```mermaid
flowchart LR
  Root["Uber Error Ownership<br/>(Retry Storm 방어)"] --> P["문제 정의"]
  Root --> C["핵심 아키텍처"]
  Root --> E["엣지 케이스 대응"]
  Root --> R["운영 성과"]

  P --> P1["hop별 곱셈 증폭 (R^d · (1+B)^d)"]
  P --> P2["증상과 원인의 미구분"]

  C --> C1["SDA: inbound·outbound 상관 → claim/unclaim"]
  C --> C2["x-uber-error-claim 표준 헤더 전파"]
  C --> C3["RetryMW: Claimed/Missing만 retry 후 unclaim"]

  E --> E1["Coincidental Errors: fail-close만 unclaim"]
  E --> E2["At-Least-Once: retry criteria 신호"]
  E --> E3["Context Drop: 한 칸 밀려도 상위서 차단"]

  R --> R1["2025-11-18 장애 950만 요청 차단"]
  R --> R2["Max Radius 25 → 3 · 평균 20 → 2"]
```

---

## 참고 키워드

`Retry Storm` · `Retry Budget` · `Error Ownership` · `x-uber-error-claim` · `SDA (Service Dependency Analysis)` · `Retry Middleware` · `Service Mesh` · `Fail-close / Fail-open` · `Coincidental Errors` · `Context Propagation` · `At-Least-Once Retry` · `Max Retry Storm Radius`
