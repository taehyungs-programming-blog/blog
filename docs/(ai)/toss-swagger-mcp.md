---
layout: default
title: "토스 사내 MCP 서버(Swagger MCP) 개발기 정리"
parent: "AI 🤖"
nav_order: 1
permalink: "/(ai)/toss-swagger-mcp/"
---

# 토스 사내 MCP 서버(Swagger MCP) 개발기 정리

- 출처: [API 연동 자동화를 위한 여정: 토스는 왜 사내 MCP 서버를 개발하였는가? with Spring-AI](https://toss.tech/article/internal-mcp-server)
  (토스 테크 블로그, 조민규 · 토스 Server Developer, 2025-10-27)

## 1. 한 줄 요약

토스가 마이크로서비스 간 반복적인 API 스펙 공유와 단순 연동 코드 작성 비용을 줄이기 위해 **Spring AI 기반 사내 Swagger MCP 서버**를 구축한 실전 기록이다. 원격 MSA 환경에서 잦은 연결 끊김을 해결하기 위해 **Stateless Streamable HTTP**를 채택하고, 대형 서버의 토큰 한도 초과를 막기 위해 **4단계 지연 조회(`$ref` 분리)**·스펙 경량화·그룹 페이징을 설계했으며, LLM의 Tool 미호출 문제와 SpringDoc 문서 품질 이슈까지 해결한 과정을 담고 있다.

### 도입 전후 비교

| 구분 | 도입 전 | 도입 후 |
| --- | --- | --- |
| **서버 개발자** | Swagger에서 해당 API 링크를 찾아 메신저에 공유 | `"외국인 여권 등록 API 개발 완료했습니다."` 한 줄 공유 |
| **연동 개발자** | 며칠 뒤 스레드에서 링크를 다시 찾아 스펙 직접 해석 | LLM이 MCP로 스펙을 조회해 분석 및 호출 코드 자동 생성 |
| **스펙 변경 시** | 변경된 스펙 링크를 메신저로 재공유 | MCP가 대상 서버에서 항상 최신 Swagger 스펙을 실시간 조회 |

---

## 2. 배경: 반복되는 API 스펙 공유를 자연어로 바꾸기

MSA 환경에서 서버 개발자가 신규 API를 만들면 아래와 같은 커뮤니케이션 비용이 매번 반복된다.

1. 서버 개발자가 Swagger UI에 접속해 API 경로를 찾고, 링크를 복사해 사내 메신저에 공유한다.
2. API를 연동하는 개발자는 자신의 스프린트 일정에 맞춰 며칠 뒤에야 작업에 착수하고, 지나간 스레드에서 링크를 다시 찾거나 재공유를 요청한다.
3. API 스펙이 중간에 수정되면 이전 링크와 스펙 해석이 어긋나면서 재확인 비용이 추가된다.

토스는 **"API 호출 코드는 복잡한 비즈니스 로직이 없는 단순 데이터 교환(요청·응답 DTO 정의와 HTTP 클라이언트 호출)일 뿐"**이라는 점에 주목했다. LLM에 최신 API 스펙만 정확히 공급할 수 있다면, 개발자 간에는 자연어 한 줄로 개발 완료 사실만 알리고 실제 스펙 파악과 호출 코드 구현은 LLM에 위임할 수 있다고 판단했다.

```text
[도입 전]
서버 개발자 ──(Swagger 링크 탐색·복사)──▶ 메신저 ──(며칠 뒤 스레드 재탐색·수동 해석)──▶ 연동 개발자

[도입 후]
서버 개발자 ──("여권 등록 API 완료")──▶ 연동 개발자 ──▶ LLM 클라이언트 ◀──(MCP 실시간 스펙 조회)──▶ Swagger MCP
```

---

## 3. MCP 핵심 개념과 Spring AI 기술 선택

### 3.1 MCP(Model Context Protocol)란?

**MCP**는 AI 모델(LLM)과 외부 도구·데이터 소스를 연결하기 위한 개방형 표준 프로토콜이다.

기존에는 IDE(IntelliJ 등)나 사내 챗봇에 GitHub, 메신저, 내부 Swagger 등을 붙이려면 각 도구마다 전용 플러그인이나 커넥터를 따로 개발해야 했다(`M개 AI 클라이언트 × N개 도구` 조합 폭발). MCP는 USB-C 규격처럼 **표준 인터페이스 하나만 구현하면 어떤 MCP 지원 클라이언트(IDE, 에이전트 등)에서도 같은 도구를 즉시 연결**할 수 있게 한다.

MCP 서버는 LLM에 컨텍스트를 제공하기 위해 세 가지 핵심 빌딩 블록을 제공한다.

| 기능 | 제어 주체 | 역할 설명 | 대표 예시 |
| --- | --- | --- | --- |
| **Prompts** | 사용자 제어 | 사용자가 명시적으로 선택하고 인자를 넣어 실행하는 대화 템플릿 | 슬래시 명령어(`/search-apis`), 메뉴 옵션 |
| **Resources** | 애플리케이션 제어 | 클라이언트가 컨텍스트로 첨부·관리하는 구조화된 읽기 전용 데이터 | 파일 내용, Git 히스토리, DB 스키마 |
| **Tools** | 모델(LLM) 제어 | LLM이 대화 맥락을 보고 스스로 호출 시점과 인자를 판단해 실행하는 함수 | 외부 API 호출, 스펙 조회, 파일 쓰기 |

### 3.2 전송 프로토콜 비교: 왜 Stateless Streamable HTTP인가?

MCP는 2025-03-26 스펙 개정부터 **Streamable HTTP**를 공식 전송 메커니즘으로 채택했다. Spring AI가 지원하는 네 가지 전송 방식을 원격 사내 서버 관점에서 비교하면 다음과 같다.

| 전송 방식 | 세션 상태 유지 | 동작 특성 및 사내 원격 서버 적용 시 한계 | 채택 여부 |
| --- | --- | --- | --- |
| **STDIO** | 로컬 프로세스 | 표준 입출력 기반 통신. 개발자 PC 내 로컬 도구용으로 원격 사내 서버 제공에 부적합 | 미채택 |
| **SSE** | Stateful (세션 유지) | 서버가 장시간 연결과 세션을 유지. 서버 배포·네트워크 순단 시 세션이 유실되어 실사용 불가 수준으로 끊김 | 미채택 |
| **Streamable HTTP** | Stateful (세션 유지) | HTTP POST/GET 기반 다중 클라이언트 지원이나, 세션을 유지하면 배포·재연결 시 동일한 세션 유실 문제 발생 | 미채택 |
| **Stateless Streamable HTTP** | **Stateless (세션 없음)** | 요청 간 서버 상태를 저장하지 않아 롤링 배포·로드밸런서 분산·재연결에 강함 | **채택** |

> **왜 원격 사내 MCP에서 Stateful 세션이 치명적인가?**
> SSE나 Stateful Streamable HTTP는 서버 메모리에 클라이언트 세션 ID와 상태를 들고 있다. 사내 공용 서버는 하루에도 여러 번 무중단 롤링 배포가 일어나고, 여러 인스턴스 앞단에 로드밸런서가 놓인다. 세션이 서버 인스턴스에 묶여 있으면 배포나 일시적 네트워크 끊김 직후 클라이언트의 후속 요청이 404/세션 만료로 실패하며, 개발자가 매번 MCP 연결을 수동 재시작해야 하는 불편으로 이어진다.

### 3.3 Spring AI 기반 구현 구성

기존 백엔드 스택과의 일관성을 위해 **Spring AI**를 선택했다. 작성 시점 기준 Streamable HTTP를 지원하는 `1.1.0-M3`(프리릴리스) 버전을 사용했다.

| 항목 | 선택 값 | 선택 이유 |
| --- | --- | --- |
| **의존성** | `org.springframework.ai:spring-ai-starter-mcp-server-webmvc:1.1.0-M3` | 기존 Spring 스택 활용 + Streamable HTTP 지원 |
| **프로토콜** | `spring.ai.mcp.server.protocol=STATELESS` | MSA 환경의 배포·장애 시 세션 유실 방지 |
| **실행 타입** | `spring.ai.mcp.server.type=ASYNC` | SwaggerCenter 및 각 서비스 서버로의 네트워크 I/O 비중이 높음 |
| **Tool 정의** | `@Tool`, `@ToolParam` + `MethodToolCallbackProvider` | 프로그래밍 방식(`MethodToolCallback`) 대비 간결한 선언형 구조 |

#### 선언형 `@Tool` 등록 방식

```kotlin
class DateTimeTools {
    @Tool(description = "Get the current date and time from the user's timezone")
    fun getCurrentDateTimeWithZone(
        @ToolParam(description = "Zone Id ex) Asia/Seoul")
        zoneId: ZoneId
    ): String {
        return LocalDateTime.now().atZone(zoneId).toString()
    }
}

@Configuration
class DateTimeToolsConfig {
    @Bean
    fun dateTimeTools(dateTimeTools: DateTimeTools): ToolCallbackProvider {
        return MethodToolCallbackProvider.builder()
            .toolObjects(dateTimeTools)
            .build()
    }
}
```

- **`@Tool` 주요 속성**: `name`(고유 이름), `description`(LLM이 호출 시점과 용도를 판단하는 핵심 설명), `returnDirect`(결과를 LLM 가공 없이 클라이언트에 직접 반환할지 여부), `resultConverter`(반환값 직렬화 컨버터).
- **`@ToolParam` 주요 속성**: `description`(인자 형식과 의미 안내), `required`(필수 여부, 기본값 `true`).

> **실무 적용 시 참고 (WebMVC + ASYNC 조합 검증 필요)**
> Spring AI MCP 서버에서 `spring.ai.mcp.server.type=ASYNC`는 일반적으로 리액티브 스택(`spring-ai-starter-mcp-server-webflux`)과 짝을 이루며, 서블릿 기반 `webmvc` 스타터는 통상 `SYNC` 모드와 함께 사용된다. 원문 댓글에서도 이 불일치에 대한 지적이 있었고 작성자의 별도 정정은 없었으므로, 실제 프로젝트에 도입할 때는 사용 중인 Spring AI 릴리스 버전의 `webmvc` vs `webflux` 지원 매트릭스를 먼저 확인하는 것이 안전하다.

---

## 4. 아키텍처와 4단계 지연 조회(Lazy Lookup) Tool 설계

대규모 사내 MSA 환경에서는 서비스 수십~수백 개와 API 수천 개가 존재한다. 전체 Swagger JSON을 한 번에 LLM에 넘기면 컨텍스트 윈도우를 즉시 초과하므로, **사람이 API 문서를 탐색하는 흐름 그대로 4단계에 걸쳐 필요한 정보만 점진적으로 조회**하도록 Tool을 분할했다.

```mermaid
sequenceDiagram
    participant Dev as 연동 개발자
    participant LLM as LLM 클라이언트
    participant MCP as Swagger MCP 서버<br/>(Spring AI)
    participant SC as SwaggerCenter
    participant Svc as 각 서비스 서버

    Dev->>LLM: "foreigner 서버 여권 등록 API 연동해줘"
    LLM->>MCP: 1. 전체 서비스 목록 조회
    MCP->>SC: 등록된 서비스 메타데이터 조회
    SC-->>MCP: serviceName, domain, Swagger URL
    MCP-->>LLM: 유효 서비스 목록 (serviceName, apiGroups)

    LLM->>MCP: 2. 특정 서비스 API 목록 조회 (foreigner)
    MCP->>Svc: Swagger JSON 요청
    Svc-->>MCP: 원본 Swagger JSON
    MCP-->>LLM: 경량 API 목록 (URL, method, operationId, summary)

    LLM->>MCP: 3. 특정 API 상세 조회 (PUT /passport)
    MCP-->>LLM: parameters, requestBody, responses ($ref 경로만 포함)

    LLM->>MCP: 4. 컴포넌트 상세 조회 (#/components/schemas/ErrorMessage)
    MCP-->>LLM: 해당 스키마 상세 정의

    LLM-->>Dev: API 스펙 요약 및 호출 코드 생성
```

### 4단계 Tool 입출력 명세

| 단계 | Tool 역할 | 주요 입력 | 주요 출력 | 핵심 최적화 포인트 |
| --- | --- | --- | --- | --- |
| **Step 1** | 전체 서비스 목록 조회 | 없음 | `serviceName`, `apiGroups` | 중앙 `SwaggerCenter` 조회 시 테스트 서비스 및 유효하지 않은 Swagger 주소 제외 |
| **Step 2** | 특정 서비스 API 목록 조회 | `serviceName`, `apiGroup` | `URL`, `HTTP Method`, `tags`, `operationId`, `summary` | 대상 서버의 원본 Swagger JSON에서 탐색에 필요한 핵심 요약 필드만 추출 |
| **Step 3** | 특정 API 상세 조회 | `serviceName`, `apiGroup`, `requestUrl`, `httpMethod` | `parameters`, `requestBody`, `responses` | 중첩 스키마(`$ref`)는 펼치지 않고 참조 경로 문자열만 남겨 응답 크기 통제 |
| **Step 4** | 컴포넌트 상세 조회 | `$ref` 경로 목록 (`#/components/schemas/Name`) | 해당 컴포넌트 스키마 정의 | LLM이 실제로 코드 생성에 필요한 참조 스키마만 선택적으로 지연 로딩 |

#### 왜 `$ref`를 3단계에서 바로 펼치지 않는가?

OpenAPI(Swagger) 명세에서 공통 에러 응답이나 재사용 DTO는 `"$ref": "#/components/schemas/ErrorMessage"` 같은 포인터로 연결된다. 만약 3단계 응답에서 모든 `$ref`를 재귀적으로 인라인 전개하면, 공통 객체가 여러 필드에 중복 삽입되거나 자기 참조(순환 참조) 구조가 있을 때 JSON 크기가 기하급수적으로 커진다. 3단계에서는 참조 경로만 넘기고 4단계 Tool로 분리하면 **LLM이 정말 필요한 스키마만 골라 요청**하므로 토큰 소비와 응답 지연을 동시에 줄일 수 있다.

---

## 5. 실전 도입 과정의 문제와 해결

### 5.1 SSE 세션 끊김 문제

- **현상**: 초기 구현에 SSE 전송 방식을 사용했으나, 연결이 수시로 끊겨 사실상 사내 도구로 배포·운영하기 어려웠다.
- **해결**: Spring AI 1.1.0의 **Stateless Streamable HTTP**(`protocol=STATELESS`)로 전환해 세션 의존성을 완전히 제거했다.

### 5.2 대형 서버의 토큰 초과 에러

- **현상**: 수백 개의 엔드포인트를 가진 대형 서버의 API 목록을 한 번에 반환하자 LLM 입력 토큰 한도를 초과했다.
- **해결 (3단계 컨텍스트 경량화)**:
  1. **미사용 API 정리**: 실제로 쓰이지 않는 레거시 API를 제거해 유지보수성과 LLM 컨텍스트 품질을 동시에 높였다.
  2. **Swagger JSON 가공**: OpenAPI 스펙의 부가 메타데이터를 덜어내고 탐색·코드 생성에 꼭 필요한 필드만 남겼다.
  3. **용도별 그루핑 기반 페이징**: API를 사용자용·어드민용·디버깅용 등 역할별 그룹(`apiGroups`)으로 나누고, 이 그룹 키를 페이징 단위로 활용해 한 번에 조회하는 스펙 범위를 좁혔다.

### 5.3 LLM이 MCP Tool을 호출하지 않는 문제

- **현상**: Tool과 `@Tool(description = ...)`을 충실히 작성했는데도, 실무에서 LLM이 사내 MCP Tool을 호출하지 않고 자체 추측으로 답하거나, 엉뚱한 Tool을 여러 번 호출해 토큰을 낭비하는 사례가 빈번했다.
- **원인**: Tool 호출 결정권이 전적으로 모델(LLM)에 있기 때문에, Tool 개수가 많아지거나 프롬프트 맥락이 모호하면 모델이 도구 호출을 건너뛰는 확률이 높아진다.
- **해결**: 사용자 제어 영역인 **MCP Prompt**(`search-toss-servers-apis`)를 추가해, 개발자가 MCP 호출을 명시적으로 강제할 수 있게 했다. 이를 통해 의도한 서버·API 탐색 흐름을 고정하고 불필요한 Tool 탐색 토큰도 절감했다.

```kotlin
@Configuration
class SwaggerPrompt {
    @Bean
    fun searchApisPrompt(): List<McpStatelessServerFeatures.AsyncPromptSpecification> {
        val prompt = Prompt(
            "search-toss-servers-apis",
            "Search relevant apis from one of toss-servers",
            listOf(
                PromptArgument("serverName", "The name of toss server", true),
                PromptArgument("apiDesc", "Description of api to search", true),
            )
        )
        val promptSpecification = McpStatelessServerFeatures.AsyncPromptSpecification(prompt) { _, promptRequest ->
            val serverName = promptRequest.arguments()["serverName"] as String
            val apiDesc = promptRequest.arguments()["apiDesc"] as String
            val userMessage = PromptMessage(
                Role.USER,
                TextContent("target server name: $serverName, search command: $apiDesc"),
            )
            Mono.just(
                GetPromptResult(
                    "Search result for APIs from $serverName matching '$apiDesc'",
                    listOf(userMessage),
                )
            )
        }
        return listOf(promptSpecification)
    }
}
```

### 5.4 Swagger 컴포넌트 이름 충돌

- **현상**: 서로 다른 패키지에 같은 이름의 DTO 클래스(예: `a.b.UserResponse`와 `c.d.UserResponse`)가 존재할 때 Swagger 스키마가 덮어쓰여 잘못된 필드가 노출됐다.
- **원인**: SpringDoc이 기본적으로 패키지 경로를 제외한 단순 클래스명(Simple Name)을 `#/components/schemas/`의 키로 사용하기 때문이다.
- **해결**: `springdoc.use-fqn=true` 설정을 활성화해 전체 패키지 경로(Fully Qualified Name)가 스키마 키에 포함되도록 변경했다.

### 5.5 ArgumentResolver 파라미터 노출 문제

- **현상**: 컨트롤러에서 로그인 사용자 정보를 Spring `HandlerMethodArgumentResolver`로 주입받도록 구현한 경우, Swagger 문서에 실제 HTTP 요청 규격이 아닌 서버 내부 `User` 객체 구조가 그대로 노출됐다.

> **왜 ArgumentResolver가 Swagger 스펙을 왜곡하는가?**
> Spring MVC에서 `HandlerMethodArgumentResolver`는 HTTP 헤더나 토큰 같은 원시 요청 값을 가로채 컨트롤러가 쓰기 편한 도메인 객체(예: `@LoginUser user: User`)로 변환해 주입한다. 하지만 SpringDoc은 컨트롤러 메서드 시그니처만 정적으로 스캔하기 때문에, 실제 클라이언트가 보내야 하는 것은 `user-id` 헤더 하나뿐인데도 `User` 객체 전체를 요청 파라미터로 문서화해 버린다. 이 스펙을 그대로 읽은 LLM은 존재하지 않는 쿼리/바디 필드를 채우는 잘못된 연동 코드를 생성하게 된다.

- **해결**: SpringDoc의 `OperationCustomizer` 빈을 등록해, `@LoginUser` 애노테이션이 붙은 핸들러에서 내부 객체 파라미터(`loginUser`)를 제거하고 실제 HTTP 계약인 `user-id` 헤더(`integer`, 필수)로 치환했다.

```kotlin
@Bean
fun loginUserOperationCustomizer(): OperationCustomizer {
    return OperationCustomizer { operation: Operation, handlerMethod: HandlerMethod ->
        val hasLoginUser = handlerMethod.methodParameters.any {
            it.hasParameterAnnotation(LoginUser::class.java)
        }
        if (hasLoginUser) {
            operation.parameters?.removeIf { param ->
                param.name == "loginUser" || param.schema?.`$ref`?.contains("User") == true
            }
            val userIdParameter = Parameter()
                .name("user-id")
                .`in`("header")
                .description("User ID")
                .required(true)
                .schema(Schema<String>().type("integer"))

            if (operation.parameters == null) {
                operation.parameters = mutableListOf()
            }
            operation.parameters.add(userIdParameter)
        }
        operation
    }
}
```

### 5.6 Swagger 문서 품질 자동화 (개발 중)

- **배경**: MCP 서버가 아무리 정교해도 원본 Swagger에 `@Tag`, `@Operation` 설명이 비어 있거나 부실하면 LLM이 원하는 API를 찾지 못한다.
- **접근**: PR 단계에서 Swagger 문서화를 자동 보조하는 **GitHub Actions + Gemini** 워크플로를 구축 중이다.

```mermaid
flowchart LR
    A["Controller 파일<br/>변경 감지"] --> B["Gemini AI로<br/>@Tag, @Operation 자동 추가"]
    B --> C["변경사항 커밋 및<br/>PR 브랜치 푸시"]
    C --> D["PR 코멘트로<br/>자동 생성 결과 공유"]
```

- **한계 및 향후 과제**: 코드 변경분(diff)만으로는 비즈니스 도메인 맥락과 기획 의도가 충분히 드러나지 않아 설명이 부정확할 수 있다. 향후 **RAG(검색 증강 생성)** 구성이나 사내 도메인 컨텍스트 추가 공급이 필요하다.

---

## 6. 운영 경험과 보안 환경

- **MCP Inspector 활용**: MCP 서버 개발·디버깅 과정에서 공식 디버깅 도구인 **MCP Inspector**가 결정적인 도움이 됐다. 프로토콜 핸드셰이크, Tool 목록 스키마, 실제 호출 입출력을 눈으로 확인하며 검증하지 않으면 원인 파악에 많은 시간이 소모된다.
- **망분리 및 보안 경계**: 금융권 보안 정책상 이 시스템은 외부 AI 서비스 연계가 허용된 **R&D(연구·개발) 네트워크**에서만 사용되며, 망분리된 실제 서비스 내부망과의 통신은 일절 존재하지 않는다.
- **확장 로드맵**: Swagger MCP Tools를 시작으로 **Elasticsearch MCP Tools** 등 사내 인프라 조회·생산성 도구 전반으로 MCP 서버를 확장할 계획이다.

---

## 7. 전체 이슈 및 해결 요약표

| 영역 | 문제 현상 | 근본 원인 | 해결 방법 |
| --- | --- | --- | --- |
| **전송 계층** | SSE 세션이 수시로 끊겨 실사용 불가 | 원격 MSA 배포·연결 단절 시 Stateful 세션 유실 | Spring AI 1.1.0 **Stateless Streamable HTTP** 전환 |
| **컨텍스트 한도** | 대형 서버 API 전체 조회 시 토큰 초과 에러 | 방대한 Swagger 원본 JSON을 일괄 전달 | 4단계 지연 조회(`$ref` 분리) + 미사용 API 제거 + JSON 경량화 + 용도별 그룹 페이징 |
| **도구 호출 신뢰도** | LLM이 Tool을 호출하지 않거나 오호출로 토큰 낭비 | Tool 호출 결정이 모델에 전적으로 의존 | **MCP Prompt**(`search-toss-servers-apis`) 제공으로 호출 경로 강제 |
| **스키마 정확성** | 서로 다른 패키지의 동명 DTO 스키마 충돌 | SpringDoc이 기본값으로 단순 클래스명을 키로 사용 | `springdoc.use-fqn=true` 설정으로 전체 패키지 경로(FQN) 키 사용 |
| **HTTP 계약 불일치** | 인증 객체(`loginUser`) 구조가 Swagger에 노출 | `ArgumentResolver` 변환 전 HTTP 헤더 대신 메서드 파라미터 객체를 스캔 | `OperationCustomizer`로 `loginUser` 제거 후 필수 `user-id` 헤더 명시 |
| **문서 품질 유지** | Swagger 설명 부실 시 LLM 검색·생성 정확도 저하 | 개발자가 수동으로 애노테이션을 최신화하기 어려움 | GitHub Actions + Gemini로 `@Tag`/`@Operation` 자동 PR 제안 (향후 RAG 보강) |

---

## 8. 실무 시사점

1. **LLM용 API는 "일괄 반환"이 아니라 "단계적 지연 조회"로 설계한다**: 전체 목록 → 요약 → 상세 → `$ref` 스키마로 쪼개는 4단계 패턴은 Swagger뿐 아니라 사내 위키, 로그, DB 메타데이터용 MCP 서버 설계에도 그대로 적용할 수 있는 정석 패턴이다.
2. **사내 공용 원격 MCP 서버는 Stateless가 기본값이다**: 로드밸런서와 무중단 배포가 일상인 서버 환경에서 Stateful 연결(SSE)은 운영 부담이 크다. 요청 단위로 완결되는 Stateless Streamable HTTP를 우선 고려해야 한다.
3. **Tool 설명 최적화만으로 부족할 때는 Prompt로 진입점을 고정한다**: 모델 자율 호출(`Tools`)은 유연하지만 비결정적이다. 사내에서 반복 빈도가 높은 핵심 워크플로는 `Prompts`로 명시적 트리거를 함께 제공해야 정확도와 토큰 비용을 동시에 제어할 수 있다.
4. **AI 생산성 도구의 품질 상한선은 기존 메타데이터 품질이 결정한다**: FQN 충돌 방지, `OperationCustomizer` 헤더 보정, PR 기반 Swagger 자동 작성처럼 기존 백엔드 문서가 **실제 HTTP 계약과 1:1로 일치하도록 정비하는 엔지니어링**이 MCP 도입의 성패를 가른다.

---

## 참고 키워드

MCP (Model Context Protocol), Spring AI, Stateless Streamable HTTP, SSE, `@Tool`, `@ToolParam`, `MethodToolCallbackProvider`, MCP Prompts / Resources / Tools, Swagger / OpenAPI, JSON Schema `$ref`, Lazy Lookup, SpringDoc (`springdoc.use-fqn`), `HandlerMethodArgumentResolver`, `OperationCustomizer`, MCP Inspector, GitHub Actions, Gemini, RAG
