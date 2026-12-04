---
layout: default
title: "배포 직후 응답 지연 해결 과정 (JVM 웜업) 정리"
parent: "Backend"
nav_order: 25
permalink: "/(backend)/kakaopay-jvm-warmup/"
---

# 배포 직후 응답 지연 해결 과정 (JVM 웜업) 정리

- 출처: [배포 직후 발생하는 응답 지연을 해결하기 위한 여정 (feat. JVM 웜업)](https://tech.kakaopay.com/post/jvm-warm-up/)
  (카카오페이 기술 블로그, 에덴 · 굿딜 서버 개발, 2026-02-25)

## 1. 한 줄 요약

카카오페이 굿딜 서버가 운영 배포 직후마다 반복적으로 겪던 **HikariCP DB Connection Timeout과 초기 응답 지연**을 추적한 결과, 커넥션 풀 부족이나 트래픽 과다가 아니라 **첫 요청 처리 도중 DB 커넥션을 점유한 채 진행되는 JVM 클래스 지연 로딩(Jackson·JPA·QueryDSL 등)** 이 진짜 병목이었음을 메트릭과 클래스 로딩 로그로 입증하고, **`ApplicationRunner` 기반 JVM 웜업 + Kubernetes `startupProbe`** 조합으로 근본 해결한 트러블슈팅 기록이다.

### 핵심 지표 변화 요약

| 지표 | 평소 안정 상태 | 배포 직후 (웜업 전) | 배포 직후 (웜업 후) |
| --- | --- | --- | --- |
| HikariCP `usage time` (커넥션 점유 시간) | 3~5ms 이하 | 최대 **1~1.5s** (평균 1s 초과) | 유저 요청 **2ms 이내** |
| HikariCP `acquire time` (커넥션 획득 대기) | 1ms 이하 | 5~**10s** (타임아웃 발생) | 평소 수준 유지 |
| Active 커넥션 상태 | 여유 있음 (소수 커넥션으로 처리) | 풀 최대치(30 → 50개) **전량 Active 고갈** | 풀 크기 고정, Active 몰림 해소 |
| 배포 직후 에러 / 초기 지연 | 정상 | `JDBCConnectionException` 타임아웃 반복 | 초기 지연·타임아웃 해소 |

---

## 2. 배경: 배포 직후마다 반복된 DB Connection Timeout

- **서비스 맥락**: 굿딜은 카카오페이의 무제한 할인 결제 서비스로, 타임어택 프로모션과 노출 영역 확대에 따라 조회 쿼리를 유발하는 트래픽이 빠르게 증가했다.
- **장애 증상**: 운영 배포 직후 새로 뜬 파드에 트래픽이 유입되는 순간 응답 속도가 급격히 느려지며 HikariCP 타임아웃 에러가 반복 발생했다.

```text
JDBCConnectionException
(Unable to acquire JDBC Connection [HikariPool-1 - Connection is not available, request timed out after 10007ms.] [n/a])
```

- **예외 발생 지점**: `HikariPool.getConnection(hardTimeout)` 내부에서 `connectionBag.borrow(timeout, MILLISECONDS)`로 유휴 커넥션을 빌려오려 시도하다가, 설정된 `connectionTimeout`(10초) 동안 커넥션을 얻지 못하면 `createTimeoutException()`이 `SQLTransientConnectionException`을 던진다.
- **특이 패턴**:
  - 배포 직후에는 설정된 최대 커넥션이 **모두 Active 상태**로 차오르며 후속 요청이 대기하다 타임아웃에 걸린다.
  - 그러나 몇 초 지나 초기 지연이 잠잠해지고 나면, 훨씬 적은 커넥션만으로도 트래픽을 문제없이 처리했다.

---

## 3. 1·2차 시도: 커넥션 풀 튜닝과 점진적 배포 (실패와 단서)

처음에는 에러 로그 문구 그대로 **커넥션 풀 부족**과 **배포 직후 트래픽 집중**을 의심해 두 차례 완화 시도를 진행했다.

### 3.1 1차 시도: HikariCP 옵션 조정

| 옵션 | 변경 내용 | 의도 및 관찰 결과 |
| --- | --- | --- |
| `connectionTimeout` | 10,000ms (10s) 유지 | 10초 대기 후 예외 발생 확인 |
| `maximumPoolSize` | **30 → 50** 증설 | DB의 `max_connections` 한도 내에서 여유 확보 시도 (`애플리케이션 서버 수 × 최대 레플리카 × 풀 크기 < MySQL max_connections`) |
| `minimumIdle` | 20 설정 후 고정 풀(Fixed Size Pool) 검토 | 유휴 커넥션 부족 시 요청 처리 도중 새 커넥션을 실시간으로 맺는 오버헤드 확인 |

> **왜 `minimumIdle`을 `maximumPoolSize`와 같게 두는(고정 크기 풀) 편이 유리한가?**
> 카페에 손님이 몰리기 직전에야 아르바이트생을 불러 출근시키는 것과 비슷하다. `minimumIdle`이 `maximumPoolSize`보다 작으면 평소에 커넥션을 줄여 두었다가 트래픽이 몰리는 순간 요청 스레드가 기다리는 와중에 DB와 새 TCP 핸드셰이크·인증 커넥션을 맺어야 한다. HikariCP 공식 문서 역시 응답 지연 스파이크를 막기 위해 가변 풀보다 `minimumIdle`을 별도 지정하지 않는(기본값 = `maximumPoolSize`) **고정 크기 풀**을 권장한다.
> (참고: 원문 본문에서는 오버헤드 때문에 `minimumIdle`을 제거해 고정 풀로 바꿨다고 설명하지만, 함께 첨부된 최종 YAML 스니펫에는 `minimum-idle: 20`이 남아 있는 문서 내 불일치가 있다.)

- **결과**: `maximumPoolSize`를 30에서 50으로 늘렸는데도 배포 직후 **50개 전부가 Active로 고갈**되며 동일한 10초 타임아웃이 재발했다. 안정화 후에는 여전히 20개 안팎으로 충분했다.
- **얻은 단서**: 30개면 30개, 50개면 50개를 다 써버린다는 것은 **커넥션 리소스 총량이 부족한 것이 아니라 커넥션이 제때 반환되지 못해 회전율이 막힌다**는 뜻이다.

### 3.2 2차 시도: 롤링 업데이트 → 블루/그린 점진적 트래픽 전환

- **가설**: 신규 파드가 아직 준비되지 않은 상태에서 롤링 업데이트로 기존 파드 몫의 트래픽을 한꺼번에 받아서 생기는 문제라면, 적응 기간을 주면 완화되지 않을까?
- **적용**: 블루/그린 배포를 고도화해 새 파드 그룹에 **30초 간격으로 20%씩** 트래픽을 점진적으로 유입시켰다.
- **결과**:
  - 초반에는 지연 기둥이 줄어들고 타임아웃이 사라져 임시로 완화되는 듯 보였다.
  - 그러나 서비스가 더 성장해 **20% 트래픽의 절대량 자체**가 커지자, 배포 직후 응답 지연 기둥이 다시 길어지며 문제가 재발했다.
- **얻은 단서**: 트래픽을 깎는 것은 임시방편일 뿐이며, **새 파드에 일정 수준 이상의 트래픽이 들어오는 시점부터 처리량이 급격히 무너지는 내부 병목**이 존재한다.

---

## 4. 메트릭 분석: "쿼리는 빠른데 커넥션 점유 시간만 길다"

에러 로그와 트래픽 비율에만 매달리지 않고 **서버 전반의 메트릭**(CPU·메모리·GC·Spring Boot Actuator 기반 HikariCP 대시보드)을 함께 확인하면서 결정적 단서를 잡았다.

- **CPU & 메모리**: 배포 직후 트래픽 유입 전후로 CPU 사용량이 치솟고, 메모리 할당 증가에 따라 **Young GC**가 활발하게 발생했다.
- **DB 쿼리 응답 시간**: 네트워크 I/O를 포함한 실제 DB 쿼리 실행 시간은 평소와 **동일**했다.
- **HikariCP 세부 메트릭**:

| HikariCP 메트릭 | 평소 | 배포 직후 | 의미 |
| --- | --- | --- | --- |
| `usage time` (빌린 뒤 반환까지) | **3~5ms 이하** | **최대 1~1.5s** (평균 1s 초과) | 쿼리는 빠른데 커넥션을 쥔 채 앱 내부에서 무거운 작업 수행 |
| `acquire time` (풀에서 빌리기까지) | **1ms 이하** | **5~10s (타임아웃)** | 커넥션 반환 지연으로 후속 스레드가 줄줄이 대기 |

### 왜 `usage time` 증가가 수 초 만에 풀 고갈로 이어지는가?

외부 요인을 단순화해 계산하면 구조가 명확해진다.

- **평소 (`usage time` ≈ 5ms)**: 커넥션 1개가 초당 약 **150~200건**을 처리한다. 풀이 30개라면 이론상 초당 수천 건을 거뜬히 소화한다.
- **배포 직후 (`usage time` ≈ 1,000ms = 1s)**: 점유 시간이 200배 길어지면 커넥션 1개가 초당 **1건**밖에 처리하지 못한다. 풀이 50개여도 초당 50건을 넘는 순간 모든 커넥션이 Active로 묶이고, 나머지 요청은 대기열에서 10초를 버티다 타임아웃에 빠진다.

```mermaid
flowchart LR
  subgraph Normal["평소 안정 상태 (usage time 3~5ms)"]
    direction LR
    R1["유저 요청"] --> B1["커넥션 획득<br/>(1ms 이하)"]
    B1 --> Q1["DB 쿼리 실행<br/>및 빠른 반환 (3~5ms)"]
    Q1 --> P1["풀 순환 원활<br/>(커넥션 1개당 150~200 TPS)"]
  end

  subgraph Cold["배포 직후 콜드 스타트 (usage time 1~1.5s)"]
    direction LR
    R2["첫 유저 요청들"] --> B2["커넥션 획득"]
    B2 --> L2["커넥션 점유 상태로<br/>ORM·QueryDSL 클래스 지연 로딩<br/>(CPU·Young GC 급증, 1~1.5s)"]
    L2 --> E2["풀 50개 전량 Active 고갈"]
    E2 --> T2["후속 요청 acquire 대기<br/>→ 10s Connection Timeout"]
  end
```

---

## 5. 진짜 원인: JVM 지연 로딩과 커넥션 점유의 충돌

굿딜 서버는 Kotlin으로 작성되었지만, Kotlin 역시 컴파일러를 거쳐 자바 바이트코드(`.class`)로 변환되어 **JVM 위에서 동일하게 동작**한다.

### 5.1 JVM 클래스 동적·지연 로딩(Lazy Loading)

JVM은 애플리케이션을 시작할 때 프로젝트의 모든 `.class` 파일을 한꺼번에 메모리에 올리지 않는다. **실제로 그 클래스가 처음 참조되는 순간**에 **로딩(Loading) → 링킹(Linking) → 초기화(Initialization)** 과정을 거쳐 메서드 영역에 적재한다.

> **지연 로딩이 왜 배포 직후 커넥션 고갈을 만드는가?**
> 식당 문을 열 때 요리사가 모든 레시피 책을 미리 꺼내두지 않고, 첫 손님이 특정 요리를 주문한 뒤에야 창고에서 레시피를 찾아 읽고 조리 도구를 꺼내는 것과 같다. 그 자체로도 첫 주문이 느려지는데, 스프링 트랜잭션(`@Transactional`)이나 JPA 실행 흐름 안에서는 **손님 테이블(DB 커넥션)을 이미 배정해 붙잡아 둔 상태에서** 레시피를 꺼내느라 회전율 전체가 마비된다.

### 5.2 클래스 로딩 로그(`-Xlog:class+load`)로 입증한 3단계 타임라인

어떤 클래스가 기동 시점에 로딩되고 어떤 클래스가 첫 요청까지 미뤄지는지 확인하기 위해, 테스트 환경에 JVM 옵션을 붙여 실제 로딩 로그를 추적했다.

```text
-Xlog:class+load=info:file=classloading.log
```

| 구간 (테스트 환경) | 트리거 | 로딩되는 주요 클래스 | 배포 시점 상태 |
| --- | --- | --- | --- |
| **1단계: 0~26s** | 애플리케이션 기동 (`main()` → `SpringApplication.run()`) | Bootstrap 핵심 클래스(`Object`, `String`, `ClassLoader`), Spring Boot Context, 내장 Tomcat, `@Component` 기반 `Controller`·`Service`·`Repository`·`Config`·`Client` 빈 | 기동 시 자동 로딩 완료 |
| **2단계: 39~40s** | `GET /api/ping` 호출 | Tomcat HTTP 요청 처리(`SocketBufferHandler`, `Http11Processor`, `InputBuffer`, `OutputBuffer`), Spring MVC 기본 요청 처리(`ServletWebRequest`) | K8s 헬스체크 프로브가 ping을 호출하므로 배포 시 미리 로딩됨 |
| **3단계: 58~63s (수 초 소요)** | **첫 실제 서비스 API 호출** | **Jackson**(`BaseNodeDeserializer`), Spring Web 바인딩(`@RequestBody`, `@PathVariable`, `RequestEntity`), 미호출 순수 Kotlin Util, **Transaction / JPA / JDBC / Spring Data JPA / QueryDSL**(`TransactionInterceptor`, `EntityManagerHolder`, `DataSourceUtils`, `EntityGraph`, `JoinExpression`, `GroupBy`) | **첫 유저 요청이 들어와서야 로딩 → 커넥션 점유 시간 급증의 직접 원인** |

- **핵심 확인 사항**:
  - `@Component` 계열 빈은 스프링 컨테이너가 기동 시 싱글톤 인스턴스로 생성하면서 이미 참조되므로 웜업 대상이 아니다.
  - 반면 **직렬화/역직렬화(Jackson), 요청 바인딩, 트랜잭션 인터셉터, ORM(JPA)·QueryDSL·JDBC** 계층의 핵심 실행 클래스들과 호출된 적 없는 순수 유틸 클래스들은 **첫 실제 API 요청이 들어오는 순간** 비로소 로딩되며 수 초를 소모했다.
  - 이 작업이 DB 커넥션을 획득한 트랜잭션 경계 안에서 동시에 일어나면서 `usage time`이 1초 이상으로 튀었고, 곧바로 커넥션 풀 고갈과 타임아웃으로 이어졌다.

### 5.3 JIT 컴파일러와 Tiered Compilation (Level 0~4)

JVM 웜업에는 두 가지 층위의 목표가 존재한다.

1. **클래스 지연 로딩 해소 및 외부 리소스 사전 초기화** (이번 장애의 직접 목표)
2. **JIT(Just-In-Time) 컴파일을 통한 실행 성능 최적화**

> **인터프리터 vs JIT 컴파일러**
> JVM이 바이트코드를 처음 실행할 때는 **인터프리터**가 명령어를 한 줄씩 통역하듯 해석해 실행한다. 이후 실행 중에 자주 호출되는 메서드(**Hot Spot**)를 감지하면, **JIT 컴파일러**가 그 메서드를 아예 CPU가 직접 실행할 수 있는 **네이티브 기계어**로 번역해 **Code Cache** 메모리에 저장해 둔다. 자주 가는 출근길은 매번 내비게이션을 보지 않고 몸이 기억해 바로 달리는 것과 같다.

HotSpot JVM은 호출 횟수와 루프 반복 횟수(Back-edge)에 따라 **Level 0(인터프리터) ~ Level 4(C2 최고 수준 최적화)** 로 단계적 컴파일(**Tiered Compilation**)을 수행한다. 현재 JVM의 기본 임계값은 아래 명령으로 확인할 수 있다.

```bash
java -XX:+PrintFlagsFinal -version | grep Threshold
```

| 플래그 | 기본값 | 의미 |
| --- | --- | --- |
| `Tier3InvocationThreshold` | 200 | C1(프로파일링 포함) 컴파일 진입 메서드 호출 횟수 |
| `Tier3CompileThreshold` | 2,000 | C1 컴파일 진입 총 실행/루프 임계값 |
| `Tier3BackEdgeThreshold` | 60,000 | C1 컴파일 진입 루프 백엣지 임계값 |
| `Tier4InvocationThreshold` | 5,000 | C2(고급 최적화) 컴파일 진입 메서드 호출 횟수 |
| `Tier4CompileThreshold` | 15,000 | C2 컴파일 진입 총 실행/루프 임계값 |
| `Tier4BackEdgeThreshold` | 40,000 | C2 컴파일 진입 루프 백엣지 임계값 |

- 임계값이 수천~만 단위이므로 **소수 반복 웜업만으로는 배포 직후 JIT Level 4까지 도달하기 어렵다.**
- 다만 굿딜 사례에서는 **클래스 로딩을 사전에 끝내는 것만으로도 배포 직후 지연과 타임아웃이 완전히 해소**되었고, 이후 실제 트래픽을 받으며 자연스럽게 JIT 최적화 단계로 진입했다.

---

## 6. 해결: `ApplicationRunner` 웜업 + Kubernetes `startupProbe`

유저 트래픽이 새 파드에 들어오기 **전**에 핵심 조회 경로를 미리 실행해 클래스 로딩을 끝내고, 완료되기 전까지 Kubernetes가 트래픽을 차단하도록 배포 파이프라인을 구성했다.

### 6.1 웜업 로직 구현 (`ApplicationRunner` + `/api/warmup`)

- Spring Boot의 `ApplicationRunner`는 애플리케이션 컨텍스트 구동 직후 실행되는 훅이다.
- 배포 직후 호출 비중이 가장 높고, **캐싱 없이 DB 조회 및 데이터 조합을 수행하는 핵심 조회 로직**(전체 브랜드 조회·추천 브랜드 조회)을 `repeatCount`회 반복 호출한 뒤 `isCompleted = true`로 전환한다.
- 신규 엔드포인트 `GET /api/warmup`이 이 완료 플래그를 반환하도록 구성했다.

```kotlin
@Component
class WarmupApplicationRunner(
    private val repeatCount: Int,
    private val brandService: BrandService
) : ApplicationRunner {

    private var isCompleted = false

    override fun run(args: ApplicationArguments) {
        log.info { "WarmUpApplicationRunner Start - repeatCount : $repeatCount" }
        for (i in 0 until repeatCount) {
            brandService.findActiveBrandList()
            brandService.findRecommendBrandList()
        }
        this.isCompleted = true
        log.info { "WarmUpApplicationRunner End" }
    }

    fun isCompleted(): Boolean = isCompleted
}
```

### 6.2 배포 파이프라인 통합 (`startupProbe`)

기존에는 `livenessProbe`와 `readinessProbe`가 `200 OK`를 받으면 곧바로 유저 트래픽이 유입되었다. 여기에 **`startupProbe` 단계를 추가**해 `GET /api/warmup`이 완료를 반환할 때까지 `liveness`·`readiness` 프로브 자체를 비활성화하고 트래픽 유입을 차단했다.

```mermaid
sequenceDiagram
  participant K8s as Kubernetes
  participant App as "굿딜 애플리케이션"
  participant DB as Database

  App->>App: "기동 완료 (Spring 싱글톤 빈 생성)"
  App->>DB: "ApplicationRunner: 주요 조회 로직 N회 호출"
  Note over App,DB: "Jackson · JPA · JDBC · QueryDSL 클래스 사전 로딩"
  App->>App: "isCompleted = true"
  K8s->>App: "startupProbe (GET /api/warmup)"
  App-->>K8s: "200 OK (웜업 완료)"
  Note over K8s: "liveness / readiness 프로브 활성화"
  K8s->>App: "liveness / readiness 체크 통과"
  K8s->>App: "실제 유저 트래픽 유입 시작"
```

| Kubernetes Probe | 역할 | 웜업 파이프라인에서의 의미 |
| --- | --- | --- |
| **Startup Probe** | 컨테이너 내 애플리케이션이 완전히 기동·준비되었는지 확인. **성공 전까지 다른 모든 프로브를 비활성화** | 웜업이 진행되는 동안 Liveness 실패로 컨테이너가 강제 재시작되거나, 준비 전에 트래픽이 새어 들어오는 것을 차단 |
| **Liveness Probe** | 컨테이너가 정상 생존 중인지 주기적 확인. 실패 시 컨테이너 재시작 | Startup 통과 후 런타임 장애 감지 담당 |
| **Readiness Probe** | 실제 유저 트래픽을 받을 준비가 되었는지 확인. 실패 시 로드밸런서(Service) 대상에서 제외 | Startup 통과 후 트래픽 라우팅 개시 담당 |

### 6.3 클래스 로딩 외 기타 웜업 대상

- **사전 연결(Lazy Connect) 대상**: 첫 요청이 들어올 때 비로소 네트워크 커넥션을 맺는 **HTTP Client 커넥션 풀, Redis Client** 등은 웜업 시점에 가벼운 ping이나 조회 호출을 보내 미리 연결을 맺어 두면 효과적이다.
- **웜업 대상에서 제외**: `@Component` 어노테이션이 붙은 일반 스프링 빈은 기동 시 싱글톤으로 이미 생성·참조되므로 별도 웜업이 필요하지 않다.

---

## 7. 적용 결과 및 전체 이슈·해결 요약표

### 7.1 적용 결과

- **초기 지연 및 타임아웃 완전 해소**: 이슈 발생 당시보다 전체 트래픽이 더 늘어난 상황에서도 배포 직후 응답 지연 그래프가 평평하게 안정화되었다.
- **`connection usage time`**: 웜업 실행 구간에서만 일시적으로 올라간 뒤, 실제 유저 요청이 들어오는 시점부터는 **2ms 이내**로 안정 유지.
- **`connection acquire time` & API 응답 시간**: 커넥션 풀 순환 병목이 사라져 배포 직후에도 평소 수준 유지.
- **HikariCP 커넥션 풀**: 커넥션 수는 최대치로 고정 유지되지만 Active로 몰리지 않고 원활하게 순환.

### 7.2 트러블슈팅 단계별 요약

| 단계 | 가설 / 관점 | 조치 / 분석 | 결과 및 핵심 교훈 |
| --- | --- | --- | --- |
| **초기 증상** | 배포 직후 `HikariPool` 10s Connection Timeout 반복 | 에러 로그(`getConnection()`) 확인 | 배포 직후만 전량 Active, 수 초 후 소수 커넥션으로 안정 |
| **1차 시도** | 커넥션 풀 크기 부족 | `maximumPoolSize` 30→50 증설, `minimumIdle` 검토 | 50개 전부 Active로 동일하게 고갈 → **풀 총량 문제가 아님** |
| **2차 시도** | 초기 트래픽 유입량 과다 | 블루/그린 배포로 30초마다 20%씩 점진 전환 | 일시 완화 후 트래픽 증가로 재발 → **일정 트래픽 이상에서 내부 병목 발생** |
| **3차 분석** | 서버 전반 메트릭 교차 확인 | CPU·Young GC·Actuator HikariCP(`usage`/`acquire time`) 점검 | DB 쿼리는 빠른데 `usage time`만 1~1.5s 급증 → **커넥션 점유 중 앱 내부 작업이 원인** |
| **원인 입증** | JVM 동적·지연 로딩 추적 | `-Xlog:class+load` 로그 3단계 타임라인 분석 | 첫 실제 API 호출 시 **Jackson·JPA·QueryDSL** 클래스가 수 초간 로딩되며 커넥션을 점유 |
| **최종 해결** | 트래픽 유입 전 사전 로딩 | `ApplicationRunner` 핵심 조회 로직 반복 + `GET /api/warmup` + K8s `startupProbe` | 실제 유저 요청 `usage time` **2ms 이내** 안정화, 배포 지연 해소 |

> **원문에 구체 수치가 공개되지 않은 항목 (참고)**
> 웜업 반복 횟수(`repeatCount`), `startupProbe`의 세부 주기·임계값(`periodSeconds`, `failureThreshold`), 사용한 JVM 및 Spring Boot 버전, 웜업 전후 API 응답 시간의 정확한 수치(원문은 Grafana 추이 그래프만 제시)는 원문에 명시되어 있지 않다.

---

## 8. 한계, 트레이드오프 및 실무 시사점

1. **JIT 최적화의 한계와 고성능 대안**
   - 몇 번의 조회 호출만으로는 `Tier4CompileThreshold`(15,000) 같은 JIT Level 4 임계값에 도달하지 못한다.
   - 만약 단순 지연 로딩 해소를 넘어 배포 직후부터 최고 수준의 CPU 처리 성능이 필수인 초고트래픽 환경이라면, **임계값을 고려한 충분한 반복 웜업(또는 트래픽 리플레이)** 을 수행하거나 아예 빌드 시점에 네이티브 기계어로 컴파일하는 **GraalVM Native Image(AOT)** 도입을 검토할 수 있다.
2. **웜업 구현 시 실무 주의사항**
   - **읽기 전용·멱등 경로 선택**: 웜업 호출은 DB 쓰기나 외부 API 부작용(결제·알림·메트릭 오염)이 전혀 없는 조회 전용 경로여야 하며, 실제 첫 트래픽이 타는 핵심 라이브러리(Jackson·JPA·QueryDSL·HTTP Client 등) 경로를 골고루 밟도록 구성해야 한다.
   - **`startupProbe` 타임아웃 여유 확보**: `periodSeconds × failureThreshold`가 웜업 완료 시간보다 짧으면 웜업 도중 파드가 강제 종료되어 `CrashLoopBackOff`에 빠질 수 있으므로 충분한 여유 시간을 산정해야 한다.
   - **HTTP 계층까지 포함할지 판단**: `ApplicationRunner`에서 서비스 메서드만 직접 호출하면 JPA·QueryDSL·JDBC는 미리 로딩되지만, 컨트롤러의 Jackson 직렬화·역직렬화나 필터·인터셉터 계층은 여전히 첫 HTTP 요청에 로딩될 수 있다. 필요 시 로컬 루프백(`localhost`)으로 실제 HTTP 엔드포인트를 호출하는 방식도 함께 고려할 만하다.
3. **트러블슈팅 관점의 회고: 에러 로그는 원인이 아니라 증상이다**
   - `Connection Timeout` 에러 로그에만 집중하면 자연스럽게 커넥션 풀 증설 같은 대증요법으로 흐르기 쉽다.
   - 장애 발생 시점에 **CPU·GC·커넥션 `usage time` vs `acquire time`·DB 쿼리 시간**을 나란히 놓고 병목 구간을 좁히는 습관이 근본 원인에 훨씬 빠르게 도달하게 해준다.

---

## 9. 참고 키워드

- `JVM Warm-up` · `Cold Start` · `Class Lazy Loading` · `-Xlog:class+load`
- `HikariCP` · `Connection Usage Time` · `Connection Acquire Time` · `Fixed Size Connection Pool`
- `JIT Compiler` · `Tiered Compilation` · `HotSpot VM` · `Code Cache` · `GraalVM Native Image (AOT)`
- `Spring Boot ApplicationRunner` · `Kubernetes startupProbe` · `Liveness Probe` · `Readiness Probe`
