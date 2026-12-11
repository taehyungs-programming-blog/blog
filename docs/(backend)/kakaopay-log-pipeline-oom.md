---
layout: default
title: "로그 수집기(Alloy) OOM 해결과 Loki 로그 파이프라인 튜닝 정리"
parent: "Backend"
nav_order: 26
permalink: "/(backend)/kakaopay-log-pipeline-oom/"
---

# 로그 수집기(Alloy) OOM 해결과 Loki 로그 파이프라인 튜닝 정리

- 출처: [로그 수집기가 왜 자꾸 OOM으로 죽었나 - 누적 드롭 8.9억 건을 기록한 로그 파이프라인을 고친 이야기](https://tech.kakaopay.com/post/no-more-oom-log-pipeline/)
  (카카오페이 기술 블로그, ciel.sea · 카카오페이손해보험 클라우드플랫폼팀, 2026-10-27)

## 1. 한 줄 요약

카카오페이손해보험 EKS 환경에서 로그 수집기(Grafana Alloy)가 메모리 부족(OOM)으로 반복 재시작되고 로그 조회 속도까지 떨어지자 메모리 증설 요청이 들어왔다. **Alloy 메모리를 늘리는 대신**, ① clustering 미설정 API 수집으로 인한 **노드 수 배수 중복 수집**을 노드 로컬 파일 수집으로 전환하고, ② `emptyDir`에 있던 `position` 파일을 `hostPath`로 옮겨 **과거 로그 재수집**을 끊었으며, ③ Loki 인덱스 레이블 카디널리티와 불필요한 DEBUG 로그를 정리해 **수집 안정성과 조회 속도를 함께 개선**한 트러블슈팅 기록이다.

### 핵심 지표 변화 요약 (샌드박스)

| 지표 | Before (2026-01) | After (2026-06) | 변화 |
| --- | --- | --- | --- |
| 활성 스트림 | 4,024 | 899 | **-78%** |
| `app` 레이블 오염 비율 | 51% (105 / 206) | 9% (20 / 214) | **-42%p** |
| Loki 총 CPU | 16.9 cores | 0.37 cores | **-98%** |
| Loki 쿼리 P99 | 0.245s | 0.025s | **-90%** |
| 24h 범위 쿼리 벤치 | 12.6s | 0.56s | **-96%** |
| S3 버킷 크기 | 32.9 TB | 4.54 TB | **-86%** |

> 여러 튜닝 변경을 같은 기간에 겹쳐 배포했기 때문에, 위 수치는 개별 작업이 아닌 전체 파이프라인 개선의 합산 효과다(상세 해석 주의사항은 7장 참고).

---

## 2. 파이프라인 구조와 주요 용어

중요 서비스가 모두 Amazon EKS에서 서빙되는 환경이며, 금융감독원 규제 대상 로그는 정해진 보관 기간에 맞춰 저장해야 한다. 앱이 남긴 로그가 Pod에서 Grafana 조회 화면까지 도달하는 흐름은 다음과 같다.

```mermaid
flowchart LR
  subgraph Node["노드 1대 (EC2 서버)"]
    P1["Pod: order-api"] -- "stdout" --> F["/var/log/pods/<br/>노드 로그 파일"]
    P2["Pod: user-api"] -- "stdout" --> F
    F --> A["Alloy Pod<br/>(노드마다 1개 · DaemonSet)"]
  end
  A -- "push" --> W["Loki write"]
  W --> S[("S3 · 인덱스")]
  G["Grafana<br/>(사용자 조회)"] --> R["Loki read"]
  R --> S
```

1. **Pod 로그 출력**: 애플리케이션(Pod)은 별도 파일이 아니라 표준 출력(`stdout`)으로 로그를 쓴다.
2. **노드 디스크 기록**: Kubernetes(컨테이너 런타임)가 `stdout` 출력을 노드 디스크의 `/var/log/pods/` 경로 아래에 Pod별 파일로 저장한다.
3. **Alloy 수집**: 모든 노드에 하나씩(DaemonSet) 떠 있는 Grafana Alloy가 해당 파일을 읽어 들인다.
4. **Loki 전송**: Alloy가 수집한 로그를 Loki write 컴포넌트로 push한다.
5. **Loki 저장**: 로그 본문(청크)은 S3에, 검색 기준이 되는 레이블은 인덱스에 나누어 저장한다.
6. **조회**: 개발자·SRE가 Grafana에서 검색하면 Loki read가 인덱스와 S3에서 로그를 찾아 보여 준다.

위 그림은 **개선 이후** 구조다. 개선 전에는 3단계에서 Alloy가 자기 노드의 파일을 읽지 않고 `kube-apiserver`에 클러스터 전체 Pod 로그를 API로 요청해, 노드 20대의 Alloy가 같은 로그를 20번씩 중복 수집하는 구조였다(4.1절). *(다이어그램의 `order-api`, `user-api`는 이해를 돕기 위한 예시 이름이다.)*

이번 튜닝은 파이프라인에서 두 지점에 집중했다.

1. **수집·전송 계층**: Alloy가 로그를 읽고 Loki로 push하는 방식
2. **저장·인덱싱 계층**: Loki가 인덱싱하는 레이블 구조와 로그 볼륨

### 핵심 용어 정리

| 용어 | 의미와 역할 |
| --- | --- |
| **Grafana Alloy** | Kubernetes 노드마다 DaemonSet으로 1개씩 떠서 로그·메트릭을 수집해 전송하는 에이전트 |
| **Grafana Loki** | 로그 적재·인덱싱·조회를 담당하는 중앙 로그 저장소(본문 청크는 S3 등 오브젝트 스토리지에 보관) |
| **SimpleScalable** | Loki의 중간 규모 배포 모드(read/write/backend 역할 분리). 권장 처리 규모는 일 약 1TB/day 수준 |
| **스트림 (Stream)** | Loki에서 **동일한 레이블 키-값 조합을 공유하는 로그 묶음**. 레이블 값이 하나라도 다르면 별도 스트림이 생성된다 |
| **카디널리티 (Cardinality)** | 서로 다른 레이블 값 조합(= 스트림)의 총개수. 값이 계속 변하는 필드가 인덱스에 들어가면 카디널리티가 폭증한다 |
| **Structured Metadata** | 인덱스(스트림 키)에 넣지 않고 개별 로그 라인에 붙여 두는 메타데이터. 스트림을 늘리지 않으면서 필터 조회를 지원한다 |
| **`position` 파일** | 파일 기반 로그 수집기가 *"어느 파일의 몇 번째 바이트까지 읽었는지"* 기록해 두는 **책갈피 파일** |
| **`emptyDir` vs `hostPath`** | `emptyDir`은 Pod 생명주기에 묶인 임시 볼륨(Pod 재생성 시 초기화), `hostPath`는 호스트 노드 디스크 경로를 직접 마운트하는 볼륨(Pod가 재생성되어도 노드 디스크에 유지) |
| **`GOMEMLIMIT`** | Go 런타임에 부여하는 소프트 메모리 상한. 이 선에 가까워지면 Go GC가 더 공격적으로 동작해 OOM을 피하려 한다 |

---

## 3. 증상과 배경: Loki는 여유로운데 Alloy만 과로하는 상황

장애 제보 시점의 클러스터 현황은 다음과 같았다.

| 항목 | 관측 값 |
| --- | --- |
| 일일 로그 볼륨 | **1.3TB/day** (SimpleScalable 권장 약 1TB/day 초과) |
| 사용자 제보 | "Grafana에서 로그 조회가 너무 느리다" |
| Alloy 메모리 | 2Gi limit의 **95% 근접**, 우상향 후 OOM 재시작 반복 |
| Alloy 누적 드롭 카운터 | **8.9억 건** |
| Alloy `GOMEMLIMIT` | **1,843Mi** (2Gi의 90%, Helm 차트 자동 설정) |
| Terraform apply 시간 | Alloy 설정 변경 하나를 반영하는 데 약 **1시간** 소요 |

반면 같은 시점 수신 측인 **Loki write**의 리소스 상태는 매우 여유로웠다.

| Loki write 지표 | 관측 값 |
| --- | --- |
| Memory / CPU 사용률 | **18% / 11%** (memory limit 6Gi) |
| ingester append 실패 | **0건** |
| `GOMEMLIMIT` | 무제한 |

> **지표 해석 시 체크한 포인트**
> - **누적 드롭 8.9억 건**은 재전송·재수집 과정에서 중복 집계되었을 가능성이 있어, 곧바로 "고유 로그 8.9억 건 영구 유실"을 의미하지는 않는다.
> - **Terraform apply 1시간 지연**은 Alloy가 OOM으로 계속 재시작되면서 DaemonSet rollout이 안정화되지 못한 영향으로 추정했다.

핵심 판단은 명확했다. 수신 측 Loki는 멀쩡한데 **수집기 Alloy만 홀로 과부하에 시달리고 있었다.** 따라서 메모리를 무작정 증설하기 전에 **Alloy를 과로시키는 구조적 원인부터 제거**하기로 방향을 잡았다.

---

## 4. 근본 원인 분석

### 4.1 원인 1: `clustering` 꺼진 API 수집으로 인한 노드 수 배수 중복 수집

Alloy가 Kubernetes Pod 로그를 수집하는 방식은 크게 두 가지다.

| 수집 방식 | Alloy 컴포넌트 | 동작 방식 |
| --- | --- | --- |
| **파일 방식** | `loki.source.file` | Alloy가 떠 있는 노드의 `/var/log/pods` 파일을 직접 tail |
| **API 방식** | `loki.source.kubernetes` | `kube-apiserver`에 `GET .../log?follow=true` 스트림 요청 |

당시 환경은 **API 방식(`loki.source.kubernetes`)** 을 쓰고 있었고, 타깃 분배 옵션인 **`clustering`은 기본값 `false`** 상태였다.

- `clustering`이 꺼져 있으면 각 노드의 Alloy가 자기 노드 Pod만 보는 것이 아니라 **클러스터 전체 Pod 로그를 각자 전부 요청**한다.
- 노드가 20개라면 똑같은 Pod 로그를 Alloy 20대가 동시에 `kube-apiserver`에서 긁어 와 Loki로 20번 push하는 구조가 된다.

노드 3대, Pod 3개(`a`, `b`, `c`가 각각 노드 1, 2, 3에 배치)로 단순화해 보면 입력 구조의 차이가 한눈에 드러난다.

**① 개선 전: `clustering` 꺼짐 + API 방식**

```mermaid
flowchart LR
  K["kube-apiserver<br/>(Pod a·b·c 전체 로그)"]
  K -- "a, b, c" --> A1["노드1 Alloy"]
  K -- "a, b, c" --> A2["노드2 Alloy"]
  K -- "a, b, c" --> A3["노드3 Alloy"]
  A1 -- "a, b, c" --> L["Loki"]
  A2 -- "a, b, c" --> L
  A3 -- "a, b, c" --> L
```

- 모든 Alloy가 클러스터 전체 Pod의 로그 스트림 연결을 붙잡고 있어야 하므로 메모리 사용량이 치솟고, Loki에도 동일 로그가 노드 수만큼 중복 유입된다.

**② `clustering`만 켠 경우 (API 방식 유지)**

```mermaid
flowchart LR
  K["kube-apiserver"]
  K -- "a" --> A1["노드1 Alloy"]
  K -- "b" --> A2["노드2 Alloy"]
  K -- "c" --> A3["노드3 Alloy"]
  A1 -- "a" --> L["Loki"]
  A2 -- "b" --> L
  A3 -- "c" --> L
```

- Alloy 인스턴스끼리 수집 대상 Pod를 샤딩해 중복은 사라지지만, 모든 로그 본문 트래픽이 여전히 컨트롤 플레인(`kube-apiserver`)을 경유한다.

**③ 최종 구조: 파일 방식 (노드 로컬 수집, 5.2절)**

```mermaid
flowchart LR
  F1["노드1 디스크 파일: a"] --> A1["노드1 Alloy"]
  F2["노드2 디스크 파일: b"] --> A2["노드2 Alloy"]
  F3["노드3 디스크 파일: c"] --> A3["노드3 Alloy"]
  A1 -- "a" --> L["Loki"]
  A2 -- "b" --> L
  A3 -- "c" --> L
```

- 각 Alloy가 자기 노드 디스크의 로그 파일만 직접 읽는다. `kube-apiserver`에는 가벼운 Pod 메타데이터 목록 watch만 남고 로그 스트리밍 부하가 완전히 사라진다.

중복 수집으로 인한 부하는 양방향으로 터졌다.

| 영향 대상 | 발생한 현상 |
| --- | --- |
| **`kube-apiserver` 방향** | API 요청이 폭증하면서 Alloy 내부 Kubernetes 클라이언트가 스스로 속도를 제한(**client-side throttling**)하고 `"Waited before sending request"` 경고가 누적됨 |
| **Loki 방향** | 같은 로그가 노드 수(예: 20배)만큼 중복 push되어 write 트래픽과 처리량이 불필요하게 부풀려짐 |

> **Client-side throttling이란?**
> API 서버가 `429 Too Many Requests`로 거부하기 전에, Kubernetes 클라이언트 라이브러리(`client-go`)가 자체 QPS/Burst 제한을 걸어 요청 발송 자체를 지연시키는 안전장치다. 즉, 이 경고는 `kube-apiserver`의 거부가 아니라 Alloy 클라이언트 쪽이 감당할 수 없을 만큼 많은 요청을 쏟아내고 있다는 신호였다.

---

### 4.2 원인 2: `emptyDir` position 유실과 오래된 로그 재수집

Loki 측에서는 push 요청을 거부하며 다음 에러가 반복 기록되고 있었다.

```text
entry too far behind, oldest acceptable timestamp is ...
```

마지막 배포가 한참 지난 Pod의 과거 로그가 다시 수집되어 Loki로 쏟아지고 있었고, Loki가 허용 가능한 타임스탬프 범위를 벗어난 과거 엔트리를 거부한 것이다. 원인은 `position` 파일의 저장 경로가 **`emptyDir`** 로 잡혀 있었기 때문이다.

> **왜 `emptyDir`이면 과거 로그를 다시 읽는가?**
> 두꺼운 책을 읽다 꽂아 둔 **책갈피(`position` 파일)**를 책상 서랍(`emptyDir`)에 넣어 둔 셈이다. 컨테이너만 OOM으로 재시작될 때는 같은 Pod 안이라 서랍이 유지되지만, 재배포나 노드 교체로 **Pod 자체가 새로 생성되면 `emptyDir`이 통째로 비워진다.** 책갈피를 잃어버린 Alloy는 노드에 남아 있는 로그 파일을 1페이지(처음)부터 다시 읽기 시작한다.

| 재시작 유형 | `emptyDir`의 `position` 상태 | 결과 |
| --- | --- | --- |
| OOM (컨테이너만 재시작) | 유지됨 | 읽던 위치부터 이어서 수집 |
| 재배포 · 노드 교체 (Pod 재생성) | **유실됨** | 노드에 남은 로그 파일을 처음부터 재수집 |

```mermaid
flowchart LR
  O["Alloy 과부하"] --> M["OOM / 재배포"]
  M --> P["Pod 재생성<br/>(emptyDir position 유실)"]
  P --> R["노드 잔존 과거 로그 재수집"]
  R --> X["Loki 거부<br/>(entry too far behind)"]
  R --> O
```

- 디버그 레벨 로그에서도 조회 시작 시점 제한 없이 과거 로그를 요청하는 패턴이 확인되었다.
- 다만 "2년 전 배포된 Pod면 2년치 로그를 전부 읽는다"는 뜻은 아니며, 실제 재수집 범위는 해당 노드에 남아 있는 로그 파일과 컨테이너 로그 로테이션 보존 범위까지로 한정된다.
- 한편 재수집 부하가 OOM을 증폭시킨다고 판단했지만, 당시 관측 지표만으로 정확한 인과 비율을 수치로 분리 확정하거나 API 소스 내부에서 어떤 상태가 어느 재시작 경로에서 유실되었는지까지는 완전히 분리 검증하지 못했다.

---

## 5. 해결 1: 수집 구조 전환 (노드 로컬 파일 수집 + position 영속화)

세 가지 변경을 묶어 함께 배포했다.

| # | 변경 내용 | 해결한 문제 |
| --- | --- | --- |
| 1 | `clustering { enabled = true }` | API 수집 단계의 중복 수집 차단 |
| 2 | `loki.source.kubernetes` → `loki.source.file` | `kube-apiserver` Pod 로그 스트리밍 API 의존 제거 |
| 3 | `position` 저장 경로 `emptyDir` → **`hostPath`** | Pod 재생성 시 책갈피 유실 및 과거 로그 재수집 차단 |

### 5.1 `clustering` 활성화

- `loki.source.kubernetes`가 수집할 타깃을 Alloy 인스턴스끼리 나눠 맡도록(샤딩) 활성화했다.
- 이 옵션은 API 방식에서의 중복 수집을 끊는 역할이며, 파일 방식 수집 자체의 필수 전제 조건은 아니다.

### 5.2 파일 방식으로 전환 (노드 로컬 수집)

원래 의도했던 *"노드마다 Alloy 1대, 자기 노드 로그만 수집"* 원칙을 파일 기반으로 구현했다.

```mermaid
flowchart LR
  subgraph N1["노드 1"]
    F1["/var/log/pods"] --> A1["Alloy"]
  end
  subgraph N2["노드 2"]
    F2["/var/log/pods"] --> A2["Alloy"]
  end
  A1 --> L["Loki"]
  A2 --> L
  K["kube-apiserver"] -. "가벼운 Pod 목록 watch만" .-> A1
  K -. "가벼운 Pod 목록 watch만" .-> A2
```

핵심 파이프라인 구성(요지 기준)은 4개 컴포넌트가 연쇄 동작하는 형태다.

| Alloy 컴포넌트 | 역할 |
| --- | --- |
| `discovery.kubernetes "pod"` | `kube-apiserver`에서 Pod **목록·메타데이터만** watch (로그 본문은 읽지 않음) |
| `discovery.relabel "pod_logs"` | Pod UID를 이용해 `__path__`를 `/var/log/pods/*$1/*/*.log`로 매핑 |
| `local.file_match "pod_logs"` | relabel된 경로 패턴에 해당하는 실제 로컬 파일을 매칭 |
| `loki.source.file "pod_logs"` | 매칭된 파일을 tail해 `loki.write.default.receiver`로 전달 |

- 노드의 `/var/log/pods` 디렉터리를 `hostPath`(`readOnly`)로 마운트한다.
- `__path__`가 노드 로컬 경로이므로, discovery가 전체 Pod 메타데이터를 보더라도 **실제로 자기 노드 디스크에 파일이 존재하는 Pod만** 자연스럽게 매칭된다.
- 무거운 `log?follow=true` API 호출이 사라지고 훨씬 가벼운 Pod 목록 watch만 남았다. *(실제 운영 설정에는 추가 relabel 규칙과 write 세부 설정이 포함된다.)*

### 5.3 `position` 파일 영속화 (`hostPath`)

- `position` 파일 저장 위치를 노드 디스크의 `hostPath`로 옮겼다.
- **Pod 재생성 시**: 같은 노드에 Alloy가 다시 뜨면 `hostPath`에 남아 있는 `position`을 읽어 중단 지점부터 이어서 수집한다.
- **노드 교체 시**: 노드가 교체되면 `position` 파일도 함께 사라지지만, 그 노드의 `/var/log/pods` 로그 파일도 동시에 사라지므로 재수집할 과거 로그 자체가 존재하지 않는다.
- 적용 이후 전체 기간 재수집과 `entry too far behind` 거부 에러는 더 이상 관찰되지 않았다.

### 5.4 수집 구조 전환 결과 (샌드박스 · 세 변경 합산)

| 시점 | 초당 로그 인입량 | Loki RX | Loki TX |
| --- | --- | --- | --- |
| 배포 전 (2026-03-12) | 1.27 MB/s | 13.60 MB/s | 12.47 MB/s |
| 배포 후 (2026-03-26) | **0.09 MB/s** | **1.53 MB/s** | **1.52 MB/s** |

- 초당 로그 인입량이 **약 14배 감소**했다. 당시 노드 수와 비슷한 배율로, 중복 수집이 깔끔하게 제거되었음을 보여 준다.
- Loki pusher 요청 수와 Alloy CPU 사용량 역시 기존의 **약 10% 수준**으로 내려갔다.
- 세 변경을 한 번에 배포해 `clustering` 단독 효과는 분리 측정하지 않았지만, 핵심 목표였던 **"메모리 limit을 늘리지 않고 부하 자체를 줄여 OOM 해결"** 을 달성했다.

---

## 6. 해결 2: 레이블 카디널리티 정리와 로그 레벨 최적화

Alloy는 안정화되었지만, 처음 제보되었던 **"로그 조회가 너무 느리다"** 는 문제는 남아 있었다. 조회 성능의 핵심 병목은 **Loki 레이블 카디널리티(활성 스트림 폭증)** 였다.

### 6.1 왜 스트림이 많으면 Loki 조회가 느려지는가

Loki는 Elasticsearch처럼 로그 본문 전체를 역인덱싱하지 않고, **레이블 조합(= 스트림)만 인덱싱**하고 본문은 청크(chunk) 단위로 압축해 S3에 저장한다. 이 구조 때문에 레이블 설계가 곧 조회 성능을 좌우한다.

> **파일철(스트림)과 목차(인덱스)로 이해하기**
> `order-api` 서비스에 Pod가 3개 떠 있고, 배포를 3번 진행해 Pod 이름이 매번 바뀐다고 가정해 보자. *(아래 앱·Pod 이름과 숫자는 원리 설명용 예시다.)*
> - `{app}`만 인덱스에 두면 배포를 몇 번 해도 파일철(스트림)은 **1개**로 유지된다.
> - `{app, pod}`까지 인덱스에 넣으면 3 Pod × 3 배포 = **9개의 잘게 쪼개진 파일철**이 생긴다.

| 레이블 설계 | 1회 배포 시 스트림 수 | 3회 배포 후 스트림 수 |
| --- | --- | --- |
| `{app}` 만 사용 | 1 (`{app="order-api"}`) | **1** |
| `{app, pod}` 사용 | 3 (`order-api-x1`, `x2`, `x3`) | **9** (배포마다 무한 증가) |

```mermaid
flowchart LR
  subgraph Low["스트림이 적을 때 (1개)"]
    S1["app=order-api"] --> C1["충분히 큰 청크 1개"]
  end
  subgraph High["스트림이 많을 때 (9개 이상)"]
    S2["pod=x1"] --> D1["작은 청크"]
    S3["pod=x2"] --> D2["작은 청크"]
    S4["..."] --> D3["작은 청크 다수"]
  end
```

- Loki는 스트림마다 별도 청크를 만든다. 같은 로그량이라도 스트림이 수천 개로 갈라지면 **인덱스 항목이 비대해지고, 청크가 잘게 쪼개져** 조회 시 수많은 인덱스와 작은 청크를 일일이 열어야 한다.
- 여기에 `app` 레이블 자체에 배포마다 바뀌는 ReplicaSet 해시가 붙어 있으면(`app="order-api-7d9f8c6b5"`), 배포할 때마다 의도치 않게 새 스트림이 끝없이 증식한다(**`app` 레이블 오염**).

```mermaid
flowchart LR
  D1["배포 1"] --> V1["app=order-api-7d9f8c6b5"]
  D2["배포 2"] --> V2["app=order-api-5c4b2a1f8"]
  D3["배포 3"] --> V3["app=order-api-9e8d7c6b4"]
  V1 --> X["배포마다 새 스트림 폭증"]
  V2 --> X
  V3 --> X
```

- 반면 `namespace`나 `pod`처럼 검색 필터로는 필요하지만 스트림을 쪼갤 필요는 없는 값은 **Structured Metadata**로 옮길 수 있다. 목차(인덱스)에서는 빼되 로그 한 줄마다 메타데이터 꼬리표로 붙여 두는 방식이다.

| 구분 | 스트림 분할 여부 | LogQL 조회 방식 |
| --- | --- | --- |
| **인덱스 레이블** | 스트림을 나눔 | `{app="order-api"}` 스트림 선택자 |
| **Structured Metadata** | 스트림을 나누지 않음 | `\| namespace="payment"` 파이프라인 필터 |

```mermaid
flowchart LR
  Q["{app='order-api'} | namespace='payment'"] --> I["1단계: 인덱스로<br/>app 스트림 빠르게 탐색"]
  I --> F["2단계: 좁혀진 로그 안에서<br/>Structured Metadata 필터링"]
  F --> R["조회 결과 반환"]
```

각 정리 작업이 줄이는 대상도 서로 다르다.

| 작업 | 줄어드는 대상 |
| --- | --- |
| `app` 레이블 해시 제거 | 배포마다 신규 생성되는 스트림 수 |
| `namespace` · `pod` 등의 Structured Metadata 이동 | 값 조합으로 갈라지는 스트림 수 |
| DEBUG 로그 레벨 축소 | S3 저장 용량 (스트림 수와는 별개) |

---

### 6.2 실제 환경 진단 결과

```mermaid
flowchart LR
  L["레이블 값 조합 증가"] --> S["활성 스트림 폭증"]
  S --> I["인덱스 비대화"]
  S --> C["청크 파편화"]
  I --> Q["Loki 조회 지연"]
  C --> Q
```

| 진단 항목 | 현황 |
| --- | --- |
| 활성 스트림 수 | **4,024개** |
| `app` 레이블 오염 | **105 / 206 (51%)** — 절반 이상에 ReplicaSet 해시 등 가변 값 포함 |
| `max_global_streams_per_user` | **0 (무제한)** — 스트림 폭증을 막는 안전 상한 없음 |

현황 점검에서 드러난 운영 문제들은 다음과 같았다.

- 초기에 넣어 둔 인덱스 레이블 상당수가 실제로는 조회에 쓰이지 않고 있었다.
- 동일한 값이 여러 레이블 이름으로 중복 저장되고 있었다.
- EKS 외 다른 출처(EC2, CloudWatch, IDC)와 레이블 체계가 달라 통합 쿼리가 불편했다.

이 과정에서 핵심은 *"무엇을 더 인덱싱할까"* 가 아니라 **"불필요한 인덱싱을 과감히 지우는 것"** 이었다. 실제 쿼리 사용 흔적을 전수 조사하고 개발자·SRE와 *"이 레이블을 정말 쓰는지"* 합의하는 과정이 전체 작업 중 가장 많은 시간을 차지했다.

---

### 6.3 인덱스 레이블과 Structured Metadata 분리

Structured Metadata를 활용하기 위해 **schema v13(TSDB) + Loki 3.0 이상** 전제 조건을 맞춘 뒤, Alloy 파이프라인 stage를 세 단계로 재구성했다.

| Alloy stage | 대상 필드 | 적용 결과 |
| --- | --- | --- |
| `stage.static_labels` | `cluster`, `vpc`, `provider = "aws"`, `network` | 저카디널리티 핵심 축만 인덱스 레이블로 유지 |
| `stage.structured_metadata` | `namespace`, `pod`, `filename`, `stream`, `detected_level`, `dag_id`, `job_name` | 인덱스에서 빼고 Structured Metadata로 이동(필터 조회 유지) |
| `stage.label_drop` | `filename`, `stream`, `container_runtime`, `job`, `namespace`, `pod`, `dag_id`, `job_name`, `service_name` | 스트림 정의(인덱스)에서 제외 |

인덱스 구조가 바뀌면서 LogQL 쿼리 문법도 함께 달라졌다.

| 시점 | LogQL 쿼리 예시 |
| --- | --- |
| **변경 전** | `{namespace="payment", app="order-api"}` |
| **변경 후** | `{app="order-api"} \| namespace="payment"` |

`namespace`가 스트림 선택자에서 파이프라인 필터로 이동했기 때문에, 전 개발 직군에 새로운 쿼리 작성법을 안내하고 기존 Grafana 대시보드도 하나씩 수정했다.

---

### 6.4 `app` 레이블 오염 제거

`__meta_kubernetes_pod_controller_name`에 정규식 `^(.+)-[a-z0-9]{8,10}$`을 적용해 중간 라벨(`__tmp_controller_name`)을 거쳐 해시 접미사를 떼어 내고, 순수 controller 이름만 `app` 레이블로 복사했다.

```mermaid
flowchart LR
  C["controller 이름<br/>(order-api-해시)"] --> R["정규식 ^(.+)-[a-z0-9]{8,10}$<br/>pod-template-hash 제거"]
  R --> A["정제된 레이블<br/>app = order-api"]
```

실무 적용 시 주의할 점 두 가지가 짚어졌다.

1. **해시 문자셋 주의**: Kubernetes의 `pod-template-hash`는 16진수가 아닌 영숫자(base32 계열)를 사용하므로 `[a-f0-9]`로 작성하면 일부 해시를 놓친다. 반드시 `[a-z0-9]`를 써야 한다.
2. **오탐 사전 검증**: 해시가 아닌데도 이름이 우연히 `-{8~10자리 영숫자}` 패턴에 맞는 controller가 있을 수 있으므로, 프로덕션 적용 전에 실제 매칭 결과를 반드시 확인해야 한다.

---

### 6.5 불필요한 DEBUG 로그 축소

레이블 카디널리티를 정리했는데도 S3 버킷 사용량은 쉽게 줄지 않았다. 원인은 레이블이 아니라 **로그 레벨**이었다.

- 운영 환경에서 불필요하게 `DEBUG` 로그를 찍고 있는 애플리케이션들이 있었고, 그 분량만 **3개월치 28TB**에 달했다.
- `detected_level` 메타데이터를 활용해 앱별 로그 레벨 분포를 집계하고, DEBUG 비중이 비정상적으로 높은 앱을 찾아 하나씩 `INFO` 레벨로 조정했다.

---

## 7. 최종 결과 및 해석 시 주의점

### 7.1 샌드박스 성과 (Before 2026-01 / After 2026-06)

| 지표 | Before | After | 변화 |
| --- | --- | --- | --- |
| 활성 스트림 | 4,024 | 899 | **-78%** |
| `app` 레이블 오염 | 51% (105 / 206) | 9% (20 / 214) | **-42%p** |
| Loki 총 CPU | 16.9 cores | 0.37 cores | **-98%** |
| Loki 쿼리 P99 | 0.245s | 0.025s | **-90%** |
| S3 버킷 크기 | 32.9 TB | 4.54 TB | **-86%** |
| 24h 범위 쿼리 벤치 | 12.6s | 0.56s | **-96%** |
| 1h 범위 쿼리 벤치 | 0.165s | 0.115s | **-30%** |

### 7.2 프로덕션 성과 (Before 2026-04-09 / After 2026-06-10)

| 지표 | Before | After | 변화 |
| --- | --- | --- | --- |
| 활성 스트림 | 2,891 | 1,725 | **-40%** |
| Loki 총 CPU | 7.20 cores | 1.25 cores | **-83%** |
| Loki 네트워크 RX | 140.7 MB/s | 9.3 MB/s | **-93%** |
| Loki ingest rate | 16.3 MB/s | 0.97 MB/s | **-94%** |
| Alloy RSS (평균) | 1,172 Mi | 564 Mi | **-52%** |
| Alloy CPU (평균) | 0.290 cores | 0.057 cores | **-80%** |
| Alloy push P99 | 236 ms | 52 ms | **-78%** |

### 7.3 수치 해석 시 주의할 점

| 항목 | 주의 내용 |
| --- | --- |
| **측정 클러스터·시점 차이** | 쿼리 성능·S3 표는 샌드박스(1월→6월), 자원·트래픽 표는 프로덕션(4월→6월) 기준이다 |
| **동시 배포된 추가 튜닝** | `max_chunk_age` 상향(4h → 168h), `chunks-cache` 증설, DEBUG 로그 정리가 몇 주에 걸쳐 겹쳐 배포되었다 *(구체적 `max_chunk_age`·`chunks-cache` 설정 코드는 비공개)* |
| **"증설 없음"의 정확한 범위** | Alloy 메모리 limit 증설을 하지 않았다는 뜻이며, Loki 측 `chunks-cache`는 증설했다 |
| **S3 -86%의 실제 원인** | 레이블 재설계 효과가 아니라 **DEBUG 로그 정리(28TB) + 비규제 로그 retention 단축** 결과다 |
| **RX vs ingest rate** | Loki 네트워크 RX와 ingest rate는 집계 범위가 다른 별개 지표다 |
| **1h 쿼리 -30% (미해결 과제)** | 24h 쿼리(-96%)에 비해 1h 단기 쿼리 개선 폭이 작다. 청크가 여전히 잘게 쪼개져 있어 추가 청크 크기 튜닝이 필요하다 |

---

## 8. 전체 문제 · 원인 · 해결 요약표

| 문제 현상 | 근본 원인 | 적용한 해결책 |
| --- | --- | --- |
| **Alloy OOM 반복 & 8.9억 건 드롭** | `clustering` 꺼진 API 수집(`loki.source.kubernetes`)으로 노드 수만큼 중복 수집 + client-side throttling | `loki.source.file` 노드 로컬 파일 수집 전환 + `clustering` 활성화 |
| **오래된 로그 재수집 & Loki 거부** | `position` 파일이 `emptyDir`에 있어 Pod 재생성 시 유실 | `position` 저장 경로를 노드 `hostPath`로 영속화 |
| **Grafana 로그 조회 지연** | 활성 스트림 4,024개, `app` 레이블 51% 오염, 스트림 상한(`0`) 미설정 | 저카디널리티 인덱스 레이블만 유지, 나머지 Structured Metadata 이동, 정규식으로 `app` 해시 제거 |
| **S3 로그 저장량 과다** | 운영 앱의 불필요한 DEBUG 로그 3개월치 28TB 누적 | `detected_level` 기반 앱별 로그 레벨 `INFO` 조정 + 비규제 로그 retention 단축 |

---

## 9. 교훈 및 실무 시사점

```mermaid
flowchart LR
  Root["Alloy OOM 및<br/>로그 파이프라인 개선"] --> C["원인 진단"]
  Root --> S["핵심 해결"]
  Root --> L["운영 교훈"]

  C --> C1["clustering 꺼짐 → 중복 수집"]
  C --> C2["emptyDir position → 재수집"]
  C --> C3["레이블 카디널리티 폭증 · DEBUG 과다"]

  S --> S1["노드 로컬 파일 수집 + hostPath 영속화"]
  S --> S2["인덱스 최소화 + Structured Metadata"]
  S --> S3["app 해시 제거 + 로그 레벨 정리"]

  L --> L1["o11y의 o11y (자체 메트릭 관측)"]
  L --> L2["기본값은 규모가 커지면 부채"]
  L --> L3["증설 전에 원인부터 확인"]
  L --> L4["변경은 쪼개서 배포 · 측정"]
```

| 교훈 | 실무 시사점 |
| --- | --- |
| **옵저버빌리티의 옵저버빌리티** | 로그·메트릭을 수집하는 인프라(Alloy·Loki) 자체의 메트릭을 제대로 관측해야 병목이 수집기인지 저장소인지 정확히 가를 수 있다 |
| **기본값은 기술 부채가 될 수 있다** | 튜닝 없이 올린 기본 Helm 차트 설정(`clustering=false`, `emptyDir`, 무제한 스트림)은 트래픽이 1TB/day를 넘는 순간 장애 원인으로 돌아온다 |
| **스케일업 유혹 이기기** | 메모리 증설 요청이 들어왔을 때 바로 limit을 올리지 않고 *"왜 메모리를 쓰는지"* 부터 추적해 근본 구조를 고쳤다 |
| **변경은 쪼개서 배포·측정하기** | 여러 튜닝을 한꺼번에 배포하면 총합 성과는 좋더라도 개별 변경의 기여도를 분리 측정하기 어렵다. 최소한 측정 시점이라도 변경 단위로 나누는 습관이 필요하다 |

### 향후 과제

- **레이블 거버넌스 유지**: 정리한 인덱스 레이블·Structured Metadata 규칙이 신규 서비스 추가 후에도 깨지지 않도록 가이드 및 가드레일 정착
- **청크 크기 최적화**: 실제 개발자·SRE의 단기 쿼리 패턴에 맞춰 Loki 청크 크기를 조정해 1h 범위 쿼리 성능 추가 개선

---

## 참고 키워드

`Grafana Alloy` · `Grafana Loki` · `OOM` · `Kubernetes DaemonSet` · `loki.source.file` · `hostPath` · `position 파일` · `카디널리티 (Cardinality)` · `Structured Metadata` · `TSDB schema v13` · `GOMEMLIMIT` · `client-side throttling` · `Observability`
