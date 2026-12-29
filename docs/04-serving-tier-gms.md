# 04. Serving Tier — GMS(메타데이터 서비스)

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 `v1.10.0` (2026-12-11), 조회 2026-12-30 KST.
> **근거**: `metadata-service/` 소스와 README, [`docs/architecture/metadata-serving.md`](https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-serving.md), [`docs/authentication/*`](https://github.com/datahub-project/datahub/blob/master/docs/authentication/README.md), [`docs/api/datahub-apis.md`](https://github.com/datahub-project/datahub/blob/master/docs/api/datahub-apis.md).

## 1. 한눈에

GMS(**Metadata Service**)는 DataHub의 **"모든 질문을 받아서 알맞은 곳으로 넘겨 주는 안내소"** 입니다.

- 건물(GMS 컨테이너) 하나에 **창구가 여러 개** 있습니다. 정문은 **GraphQL**(앱·외부에서 쓰는 공개 창구), 직원 전용 후문은 **Rest.li**(수집기 같은 내부 시스템용), 새로 만든 통합 창구는 **OpenAPI**, 그 밖에 상태 확인(`/health`), 설정(`/config`), 인증(`/auth`), Iceberg 카탈로그, 스키마 레지스트리 창구가 있습니다.
- 창구에 들어오기 전에 **경비(인증 필터)** 를 먼저 거칩니다. 누구인지 확인(추출) → 막을지 결정(강제) → 속도 제한(rate limit) 순서입니다.
- 질문을 받으면 **어디에 물어볼지**가 정해져 있습니다. 번호(URN)로 콕 집는 질문은 원본 장부(문서 저장소), 찾기·검색은 검색 인덱스, 리니지처럼 관계를 따라가는 질문은 그래프 인덱스로 갑니다(6장).
- GMS가 원본 저장소에 **변경을 커밋하면** Kafka에 **MCL**(변경 증명서)을 발행합니다. 이 증명서를 `mae-consumer-job`이 받아 검색·그래프 인덱스를 고칩니다(06 문서).

| 궁금한 것 | 답 |
| --- | --- |
| `metadata-service` 하위 모듈 | **25개** (`.cursor` 제외) |
| 서비스 계층 Java 파일 | **173개** (`metadata-service/services/src/main/java`) |
| 공개 API | GraphQL `/api/graphql`, GraphiQL `/api/graphiql` |
| 내부 API | Rest.li — `/aspects`, `/entities`, `/entitiesV2` … **10개 경로** |
| 새 API | OpenAPI — `/openapi/entities/v1`, `/openapi/v3/entity` 등 |
| 기본 포트 | GMS `8080`, 프론트엔드(UI·프록시) `9002`, AI 서비스 `9005` |

## 2. 한 장 그림

```mermaid
flowchart LR
    UI[UI datahub-web-react<br/>:9002] --> FE[datahub-frontend<br/>Play · :9002]
    SDKS[SDK · 수집기 · 커서] --> GMS
    FE -->|/api/gms 프록시| GMS
    FE -->|/mcp 프록시| AI[datahub-ai-service<br/>:9005]
    AI --> GMS

    subgraph GMS[datahub-gms :8080]
        direction TB
        F1[AuthenticationExtractionFilter] --> F2[AuthenticationEnforcementFilter] --> F3[RateLimitFilter] --> F4[ClientWriteTrackingFilter]
        F4 --> GQL[GraphQLController<br/>/api/graphql]
        F4 --> RL[RestliHandlerServlet<br/>/aspects /entities /entitiesV2 ...]
        F4 --> OA[OpenAPI controllers<br/>/openapi/...]
        F4 --> MISC[Config · Health · Auth ·<br/>Iceberg · Schema Registry]
        GQL --> SVC[services 계층<br/>EntityService · SearchService · GraphService ...]
        RL --> SVC
        OA --> SVC
        SVC --> DB[(문서 저장소<br/>MySQL·Postgres·Cassandra)]
        SVC --> MIO[metadata-io]
        MIO --> ES[(검색·그래프 인덱스<br/>Elasticsearch/OpenSearch·Neo4j)]
        SVC -->|커밋 성공 후 MCL| K[[Kafka]]
    end
```

- 프론트엔드는 [Play 프레임워크](https://github.com/datahub-project/datahub/blob/master/datahub-frontend/README.md) 서비스로 GMS와 React UI 사이의 중간 계층입니다. 쿠키 세션 인증을 맡고, `http://localhost:9002`에서 UI와 GraphQL 프록시를 제공합니다(기본 계정 `datahub` / `datahub`).
- 컨테이너 안에서 **소비자(MCE/MAE/PE consumer)를 함께 돌릴 수도**(quickstart 기본: `MAE_CONSUMER_ENABLED=true`, `MCE_CONSUMER_ENABLED=true`, `PE_CONSUMER_ENABLED=true`) **따로 띄울 수도** 있습니다(06 문서).

## 3. 부팅과 서블릿 구성

### 3.1 Spring Boot 진입점

- [`GMSApplication.java`](https://github.com/datahub-project/datahub/blob/master/metadata-service/war/src/main/java/com/linkedin/gms/GMSApplication.java): `@SpringBootApplication`에 `SpringBootServletInitializer`. Elasticsearch·Cassandra 자동 설정은 제외하고 [`CommonApplicationConfig`](https://github.com/datahub-project/datahub/blob/master/metadata-service/war/src/main/java/com/linkedin/gms/CommonApplicationConfig.java)·[`ServletConfig`](https://github.com/datahub-project/datahub/blob/master/metadata-service/war/src/main/java/com/linkedin/gms/ServletConfig.java)를 가져옵니다. `war`로도 배포됩니다.
- 서블릿 설정은 [`ServletConfig.java`](https://github.com/datahub-project/datahub/blob/master/metadata-service/war/src/main/java/com/linkedin/gms/ServletConfig.java) 한 곳에 모여 있습니다. 소스 주석에 따르면 Rest.li 서블릿은 "**intended to be deprecated and removed**"이고, 새 기능은 Spring 쪽에 붙습니다.
- 서브 설정 클래스: `AuthServletConfig`, `GraphQLServletConfig`, `OpenAPIServletConfig`, `RestliServletConfig`, `IcebergCatalogServletConfig` (`war/.../gms/servlet/`).

### 3.2 필터 체인(모든 요청 `/*`)

| 순서 | 클래스 | 하는 일 |
| --- | --- | --- |
| `HIGHEST_PRECEDENCE + 1` | `AuthenticationExtractionFilter` ([`auth-filter`](https://github.com/datahub-project/datahub/blob/master/metadata-service/auth-filter/src/main/java/com/datahub/auth/authentication/filter/AuthenticationExtractionFilter.java)) | **항상 실행.** 인증 정보를 뽑아 `AuthenticationContext`를 세팅. 실패해도 막지 않고 익명으로 통과시킴 |
| `+ 2` | `AuthenticationEnforcementFilter` | 인증이 필요한 경로만 골라 검사. 없으면 401. 제외 경로(`/health`, `/config` 등)는 `AuthenticationExcludedPathProvider`가 관리 |
| `+ 3` | `RateLimitFilter` ([`rate-limit`](https://github.com/datahub-project/datahub/blob/master/metadata-service/rate-limit/src/main/java/com/linkedin/metadata/ratelimit/RateLimitFilter.java)) | 요청 속도 제한 |
| `+ 4` | `ClientWriteTrackingFilter` | 설정(`clientWriteTracking`)이 켜져 있을 때만 등록. 인증·속도 제한 뒤에 실행 |

### 3.3 창구(서블릿·컨트롤러) 목록

| 경로 | 구현 | 용도 |
| --- | --- | --- |
| `/api/graphql` (POST·GET), `/api/graphiql` | `GraphQLController`, `GraphiQLController` ([`graphql-servlet-impl`](https://github.com/datahub-project/datahub/blob/master/metadata-service/graphql-servlet-impl/src/main/java/com/datahub/graphql/GraphQLController.java)) | 공개 GraphQL API와 브라우저 탐색 도구 |
| `/aspects/*`, `/entities/*`, `/entitiesV2/*`, `/entitiesVersionedV2/*`, `/usageStats/*`, `/platform/*`, `/relationships/*`, `/analytics/*`, `/operations/*`, `/runs/*` | `RestliHandlerServlet` ([restli-servlet-impl](https://github.com/datahub-project/datahub/blob/master/metadata-service/restli-servlet-impl/src/main/java/com/linkedin/metadata/resources/entity/AspectResource.java)) | Rest.li API. 문서는 `/restli/docs`. `loadOnStartup=2`, `order=Integer.MAX_VALUE`(가장 낮은 우선순위) |
| `/openapi/entities/v1`, `/openapi/v2/entity`, `/openapi/v3/entity`, `/openapi/v3/lineage`, `/openapi/v3/relationship` | `EntitiesController`, `EntityController`(v2·v3), `LineageController`, `RelationshipController` ([openapi-servlet](https://github.com/datahub-project/datahub/blob/master/metadata-service/openapi-servlet/src/main/java/io/datahubproject/openapi/v3/controller/EntityController.java)) | 범용 엔티티·관계·리니지 API |
| `/openapi/relationships/v1`, `/openapi/v2/timeline/v1`, `/openapi/timeline/v1`, `/openapi/v2/timeseries` | `RelationshipsController`, `TimelineControllerV1/V2`, `TimeseriesController` | 관계·변경 이력(타임라인)·시계열 조회 |
| `/openapi/v1/registry/models`, `/openapi/v1/registry/lineage`, `/openapi/v2/platform/entities/v1` | `EntityRegistryController`, `LineageRegistryController`, `PlatformEntitiesController` | 레지스트리(스키마) 조회 |
| `/openapi/v1/events`, `/openapi/v1/files`, `/openapi/v1/tracking`, `/openapi/v1/system-info`, `/openapi/openlineage/api/v1` | `ExternalEventsController`, `FilesController`, `TrackingController`, `SystemInfoController`, `LineageApiImpl` | 외부 이벤트 폴링·파일·사용 이벤트 기록·시스템 정보·OpenLineage 수신 |
| `/health`, `/health/live`, `/health/detailed`, `/check/ready`, `/check/elastic`, `/debug/ready`, `/debug/elastic` | `HealthCheckController` | 상태 확인(쿠버네티스 프로브 등) |
| `/config`, `/config/search/export` | `Config`, `ConfigSearchExport` ([`servlet`](https://github.com/datahub-project/datahub/blob/master/metadata-service/servlet/src/main/java/com/datahub/gms/servlet/Config.java)) | 프론트엔드 설정, 검색 설정 내보내기 |
| `/auth/*` (`generateSessionTokenForUser`, `signUp`, `resetNativeUserCredentials`, `verifyNativeUserCredentials`, `track`, `getSsoSettings`) | `AuthServiceController` ([`auth-servlet-impl`](https://github.com/datahub-project/datahub/blob/master/metadata-service/auth-servlet-impl/src/main/java/com/datahub/auth/authentication/AuthServiceController.java)) | 로그인·세션·SSO 설정 |
| Iceberg REST 카탈로그 | [`iceberg-catalog`](https://github.com/datahub-project/datahub/blob/master/docs/iceberg-catalog.md) 모듈 (`io.datahubproject.iceberg.catalog.rest`) | Apache Iceberg REST Catalog API |
| 스키마 레지스트리 API | `schema-registry-api`, `schema-registry-servlet` | Confluent 호환 스키마 레지스트리. Compose에서 `http://datahub-gms:8080/schema-registry/api/` |

**Rest.li 리소스 클래스**(`restli-servlet-impl/.../resources/`):

| 리소스 | 대표 경로 | 하는 일 |
| --- | --- | --- |
| `AspectResource` | `/aspects?action=ingestProposal` | aspect 하나를 **제안(MCP)** 으로 적재. `UPSERT`·`DELETE` 지원 |
| `EntityResource` | `/entities` | (레거시) 스냅샷 단위 적재·조회 |
| `EntityV2Resource` | `/entitiesV2/<urn>` | 엔티티의 최신 aspect 묶음 조회 (`?aspects=List(...)`로 제한) |
| `EntityVersionedV2Resource` | `/entitiesVersionedV2/*` | 버전별 조회 |
| `Relationships` | `/relationships/*` | 관계 조회 |
| `BatchIngestionRunResource` | `/runs/*` | 배치 수집 실행 기록 |
| `OperationsResource`, `PlatformResource`, `Analytics`, `UsageStats` | `/operations`, `/platform`, `/analytics`, `/usageStats` | 운영·플랫폼·분석·사용 통계 |

Rest.li 호출 예(공식 README):

```sh
curl --location --request POST 'http://localhost:8080/aspects?action=ingestProposal' \
  --header 'X-RestLi-Protocol-Version: 2.0.0' \
  --header 'Content-Type: application/json' \
  --data-raw '{ "proposal": { "entityType": "dataset",
    "entityUrn": "urn:li:dataset:(urn:li:dataPlatform:hive,SampleHiveDataset,PROD)",
    "changeType": "UPSERT", "aspectName": "datasetUsageStatistics",
    "aspect": { "value": "{...}", "contentType": "application/json" } } }'
```

## 4. REST.li vs GraphQL vs OpenAPI

| | GraphQL | Rest.li | OpenAPI |
| --- | --- | --- | --- |
| 공식 설명 | "**platform의 1차 공개 API**". UI 기능을 그대로 비춤 | "**저장 계층의 PDL 모델을 그대로 노출**". GraphQL을 내부적으로 뒷받침하고 수집기가 직접 사용 | "고급 사용자를 위한 **더 낮은 수준**의 API". 가장 강력·유연 |
| 주 소비자 | 프론트엔드(UI), 외부 개발자, AI 서비스 | DataHub 내부 컴포넌트·수집 프레임워크 | SDK·운영 도구·마이그레이션 |
| 장점 | 직관적, GraphiQL 탐색, UI와 동일 결과 | 저장 모델 그대로, 대량 적재에 적합 | 표현 범위가 넓음. OpenAPI 스펙이 제품 안에서 생성 |
| 주의점 | "의도적으로 범위가 제한"됨. 프로그래밍 대량 작업에는 SDK 권장 | **사실상 내부용.** "가능하면 GraphQL 위에 얹으라"는 안내. 서블릿 주석에 폐지 예정 표기 | 단순한 작업에는 과함. 대응 SDK 없음 |

- 공식 API 안내서는 일반 용도로는 **Python/Java SDK**(수집기의 `datahub.sdk`·`metadata-integration/java`)를 가장 추천하고, 표로 GraphQL·SDK·OpenAPI가 되는 작업을 비교합니다(예: 데이터셋 **생성**은 GraphQL 🚫, SDK·OpenAPI ✅; 소프트 삭제는 셋 다 ✅).
- **비동기 MCP 적재 주의**: `async=true`로 제출해도 GMS는 스키마 검사·엔티티 권한(`isAPIAuthorized`)·aspect 검증기를 **먼저** 돌려 403/422면 동기적으로 거절하고 Kafka에 넣지 않습니다. 통과한 것만 `MetadataChangeProposal_v1`에 발행되고, 나중에 소비자가 처리하다 실패한 건은 `FailedMetadataChangeProposal_v1`에 남아 원 호출자에게 돌아오지 않습니다. **Kafka에 직접 쓰면** GMS의 이 검사·인가를 건너뜁니다(소비자는 시스템 권한으로 처리). 그래서 Kafka 접근 권한을 제한하라고 문서는 경고합니다.

## 5. 인증·권한(`metadata-auth` 계열)

### 5.1 인증이 일어나는 두 곳

| 위치 | 방식 |
| --- | --- |
| **프론트엔드 로그인** | ① Native(아이디·비번) ② **OIDC SSO**(운영 환경 권장) ③ JAAS(간단한 배포). 로그인 후 세션 토큰을 브라우저 쿠키에 저장. 기본 수명 **24시간**(`MAX_SESSION_TOKEN_AGE`, 브라우저 쿠키는 `AUTH_SESSION_TTL_HOURS`) |
| **백엔드 GMS API** | JWT를 `Authorization: Bearer <token>` 헤더로 제출. 토큰 종류: **세션 토큰**, **PAT(Personal Access Token)**, **OAuth 제공자 토큰** |

- 백엔드 인증은 `METADATA_SERVICE_AUTH_ENABLED=true`일 때 켜집니다. **quickstart 프로필은 일부러 `false`**(로컬 편의)로 두고, [`env/docker/gms.env`](https://github.com/datahub-project/datahub/blob/master/env/docker/gms.env)의 도커 기본값은 `true`입니다.
- 토큰 서명용 `DATAHUB_TOKEN_SERVICE_SIGNING_KEY`, `DATAHUB_TOKEN_SERVICE_SALT`는 직접 정하는 것이 권장되며, v1.5.0부터 기본값이 코드에서 제거됐습니다.
- Guest 인증은 기본 꺼짐. 켜면 지정한 guest 사용자 권한으로 익명 요청이 처리됩니다.

### 5.2 2단계 인증 구조와 인증기(authenticator)

- **1단(추출)**: `AuthenticationExtractionFilter`가 `AuthenticatorChain`을 돌려 Actor를 찾고 `AuthenticationContext`(스레드 로컬)를 세팅합니다. 절대 막지 않습니다.
- **2단(강제)**: `AuthenticationEnforcementFilter` 등이 그 컨텍스트를 보고 401을 돌려줍니다. 컨트롤러가 직접 판단할 수도 있습니다.
- 문서가 꼽는 기본 인증기 3종: `DataHubSystemAuthenticator`(항상 존재, DataHub 내부 요청 확인), `DataHubTokenAuthenticator`(DataHub 발급 액세스 토큰 확인 — 인증 켜면 필수), `DataHubGuestAuthenticator`(기본 비활성).
- 코드에 추가로 있는 인증기: `DataHubJwtTokenAuthenticator`, `DataHubOAuthAuthenticator`, `HealthStatusAuthenticator`, `NoOpAuthenticator`, `AuthenticationOutcome`, `JwksUriResolver`, `OAuthConfigurationFetcher` (`auth-impl/.../authenticator/`).
- 토큰 서비스: `StatefulTokenService`(폐기 맵 `TokenRevocationMap` 사용) · `StatelessTokenService`, `TokenClaims`, `TokenVersion` (`auth-impl/.../token/`).

### 5.3 인가(authorization)

| 구성요소 | 위치 | 역할 |
| --- | --- | --- |
| `AuthorizerChain`, `DataHubAuthorizer`, `PolicyEngine`, `PolicyFetcher` | `auth-impl/.../authorization/` | 정책을 읽어 요청 허용 여부 결정 |
| `RoleService` | `auth-impl/.../role/RoleService.java` | 역할(Admin·Editor·Reader) 관리 |
| 필드 리졸버 11종 | `auth-impl/.../authorization/fieldresolverprovider/` | Container, DataPlatformInstance, Domain, Entity, EntityType, EntityUrn, Glossary, GroupMembership, Owner, StructuredProperty, Tag 기준으로 정책 범위 판정 |
| `RoleService`, `NativeUserService`, `GroupService`, `InviteTokenService` | `auth-impl/.../{user,group,invite}` | 사용자·그룹·초대 |
| 설정 클래스 | [`auth-config`](https://github.com/datahub-project/datahub/blob/master/metadata-service/auth-config/src/main/java/com/datahub/authentication/AuthenticationConfiguration.java) | `AuthenticationConfiguration`, `AccessTokenConfiguration`, `TokenServiceConfiguration`, `AuthenticatorConfiguration`, `AuthorizerConfiguration` |
| 인증 API 라이브러리 | [`metadata-auth/auth-api`](https://github.com/datahub-project/datahub/blob/master/metadata-auth/auth-api) | 인증 추상 API |

정책·역할·PAT 운용은 [10 문서](10-adoption-review.md)에서 한 번에 정리합니다.

## 6. 검색·그래프 질의 라우팅

`docs/architecture/metadata-serving.md`가 적는 라우팅 규칙:

| 질의 종류 | 어디로 |
| --- | --- |
| **기본 키 기반 읽기** (예: `dataset-urn`으로 스키마 메타데이터 조회) | 문서 저장소(MySQL·Postgres·Cassandra) |
| **보조 인덱스 기반 읽기** | 검색 인덱스 |
| **전문 검색·고급 검색** | 검색 인덱스(Elasticsearch/OpenSearch) |
| **리니지 같은 복잡한 그래프 질의** | 그래프 인덱스 |

- **GraphQL이 그 위에서 어떤 계층을 타나**: `datahub-graphql-core`의 리졸버(데이터 페처·로더) → `metadata-service/services`의 서비스 → `metadata-io`의 `SearchService`/`GraphService`.
- **그래프 구현 기본값은 Elasticsearch**입니다(`GRAPH_SERVICE_IMPL=elasticsearch`, [`env/docker/shared/datastore.env`](https://github.com/datahub-project/datahub/blob/master/env/docker/shared/datastore.env)). 그래프 인덱스 이름은 `graph_service_v1`([`li-utils Constants`](https://github.com/datahub-project/datahub/blob/master/li-utils/src/main/java/com/linkedin/metadata/Constants.java)). Neo4j 구현(`Neo4jGraphService`)도 남아 있고 `GRAPH_SERVICE_IMPL=neo4j`로 고릅니다.
- **검색 인덱스 이름**은 엔티티 타입별 `<prefix><entity>index_v2`(예: `datasetindex_v2`), 새 V3는 검색 그룹별 `<group>index_v3`입니다(07 문서).
- **중복 변경은 무시**합니다. GMS가 이미 같은 값이라고 판단한 MCP는 MCL을 내보내지 않습니다.

### 6.1 `services` 계층(비즈니스 로직)

`metadata-service/services`는 구현 라이브러리(Elasticsearch·Ebean·Neo4j)를 몰라도 되는 서비스만 모아 둔 모듈입니다(README).

| 패키지 | 파일 수 | 대표 클래스 |
| --- | ---: | --- |
| `entity` | 47 | `EntityService`, `DeleteEntityService`, `HardDeleteService`, `RollbackService`, `RetentionService`, `SearchIndicesService`, `EntityVersioningService` |
| `service` | 53 | `DomainService`, `GlossaryTermService`, `LineageService`, `SearchTemplateService`, `DocumentService`, `IncidentService`, `TagService`, `OwnerService`, `QueryService`, `SettingsService`, `ServiceAccountService`, `ViewService`, `ApplicationService`, `AssertionService`, `DataProductService`, `FormService` |
| `datahubusage` | 23 | 사용 이벤트 집계 |
| `recommendation` | 13 | 추천 |
| `timeline` | 11 | `TimelineService`, `ChangeEvent`, `SemanticDifference` — 변경 이력 |
| `graph` | 9 | `GraphService`, `GraphClient`, `LineageGraphFilters` |
| `search` | 5 | `EntitySearchService`, `LatestIngestionRuns` |
| `systemmetadata` | 5 | 시스템 메타데이터 |
| `timeseries` | 3 | `TimeseriesAspectService` |
| `registry` | 2 | `SchemaRegistryService` |
| `resource` | 2 | — |

### 6.2 그 밖의 부속 모듈

| 모듈 | 내용 |
| --- | --- |
| [`rate-limit`](https://github.com/datahub-project/datahub/blob/master/metadata-service/rate-limit/src/main/java/com/linkedin/metadata/ratelimit/RateLimitEngine.java) | `RateLimitEngine`, `GraphqlDocumentAnalyzer`(GraphQL 문서별 비용 분석), `ClientClassifier`, `AdaptiveCapacityLimiter`, `EndpointRateLimitStore`, `RateLimitHeaderWriter`. 문서: [`docs/deploy/gms-rate-limiting.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/gms-rate-limiting.md) |
| [`events-service`](https://github.com/datahub-project/datahub/blob/master/metadata-service/events-service/src/main/java/io/datahubproject/event/ExternalEventsService.java) | `ExternalEventsService`, `KafkaExternalEventsPollHandler`, `KafkaConsumerPool` — `/openapi/v1/events/poll`으로 외부 이벤트를 폴링 |
| [`configuration`](https://github.com/datahub-project/datahub/blob/master/metadata-service/configuration) | 설정 클래스 424개 파일. `search_entity_analyzer_config.yaml`, `search_entity_mapping_config.yaml` 같은 검색 기본값 포함 |
| [`factories`](https://github.com/datahub-project/datahub/blob/master/metadata-service/factories) | Spring 팩토리 580개 파일 — 빈(bean) 조립 |
| [`plugin`](https://github.com/datahub-project/datahub/blob/master/metadata-service/plugin) | 플러그인 로딩 |
| [`openapi-entity-servlet`](https://github.com/datahub-project/datahub/blob/master/metadata-service/openapi-entity-servlet), [`openapi-analytics-servlet`](https://github.com/datahub-project/datahub/blob/master/metadata-service/openapi-analytics-servlet) | 엔티티·분석 OpenAPI 확장 |
| [`gms-lite`](https://github.com/datahub-project/datahub/blob/master/metadata-service/gms-lite/README.md) | Docker·Kafka·DB 없이 `war`를 로컬에서 띄우는 실행기(JDK 25, Python 3.10+, 내장 OpenSearch). 09 문서 참고 |
| `opensearch-embedded` | gms-lite가 쓰는 내장 OpenSearch 배포본 |

## 7. 문서를 읽을 때 주의할 점

- `metadata-service/README.md`는 "GMS는 여러 서블릿으로 이루어진 Java 서비스"라며 **GraphQL·Rest.li 두 API**만 소개하지만, 실제 소스에는 **OpenAPI·Iceberg 카탈로그·스키마 레지스트리·`/auth`·`/config`·`/health`** 창구가 더 있습니다(3.3절).
- README는 오래된 부분이 있습니다(예: 1.10의 `/mcp`는 frontend의 `/mcp` 프록시를 통해 AI 서비스로). 실제 경로는 Compose 환경값(`DATAHUB_AI_SERVICE_URL: http://datahub-ai-service:9005`)으로 확인했습니다.
- `metadata-service/README.md`의 로컬 실행 설명은 "기본적으로 `metadata-service` 쪽 GraphQL에는 인증이 걸려 있지 않다"고 적지만, 이는 **quickstart 설정(`METADATA_SERVICE_AUTH_ENABLED=false`)** 때문입니다. 공유 배포에서는 켜야 합니다.

## 8. 참고 자료

| 자료 | 링크 |
| --- | --- |
| Serving Tier 아키텍처 문서 | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-serving.md> |
| GMS README | <https://github.com/datahub-project/datahub/blob/master/metadata-service/README.md> |
| ServletConfig (필터·서블릿 등록) | <https://github.com/datahub-project/datahub/blob/master/metadata-service/war/src/main/java/com/linkedin/gms/ServletConfig.java> |
| GraphQL 컨트롤러 | <https://github.com/datahub-project/datahub/blob/master/metadata-service/graphql-servlet-impl/src/main/java/com/datahub/graphql/GraphQLController.java> |
| Rest.li Aspect 리소스 | <https://github.com/datahub-project/datahub/blob/master/metadata-service/restli-servlet-impl/src/main/java/com/linkedin/metadata/resources/entity/AspectResource.java> |
| OpenAPI v3 Entity 컨트롤러 | <https://github.com/datahub-project/datahub/blob/master/metadata-service/openapi-servlet/src/main/java/io/datahubproject/openapi/v3/controller/EntityController.java> |
| API 비교 가이드 | <https://github.com/datahub-project/datahub/blob/master/docs/api/datahub-apis.md> |
| 인증 개요 | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/README.md> |
| 인증 개념(Actor·Authenticator·2단계) | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/concepts.md> |
| PAT | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/personal-access-tokens.md> |
| 인가 개요 | <https://github.com/datahub-project/datahub/blob/master/docs/authorization/README.md> |
| Frontend README | <https://github.com/datahub-project/datahub/blob/master/datahub-frontend/README.md> |
| GraphQL Core README | <https://github.com/datahub-project/datahub/blob/master/datahub-graphql-core/README.md> |
| Rate limiting 문서 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/gms-rate-limiting.md> |
| 환경변수 기준표 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/environment-vars.md> |
