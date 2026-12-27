# 01. DataHub 개요와 아키텍처

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 [`v1.10.0`](https://github.com/datahub-project/datahub/releases/tag/v1.10.0) (2026-12-11), 조회 2026-12-28 KST.
> 이 문서의 모든 구조 설명은 위 저장소의 `docs/architecture/*.md`, `docs/components.md`, 각 모듈 README, 그리고 아키텍처 문서가 링크하는 LinkedIn Engineering 글을 근거로 합니다.

## 1. DataHub란 무엇인가

### 1.1 공식 정의

공식 아키텍처 문서는 DataHub를 이렇게 소개합니다.

> "DataHub is a 3rd generation data catalog that enables Data Discovery, Collaboration, Governance, and end-to-end Observability that is built for the Modern Data Stack. DataHub employs a model-first philosophy, with a focus on unlocking interoperability between disparate tools & systems."
> — [`docs/architecture/architecture.md`](https://github.com/datahub-project/datahub/blob/master/docs/architecture/architecture.md)

- **3세대 데이터 카탈로그**: 메타데이터를 이벤트 로그 중심으로 다루는 3세대 아키텍처를 구현한 카탈로그입니다(4장 참고).
- **model-first**: 도구마다 제각각인 메타데이터를 하나의 타입이 있는 모델(Entity·Aspect)로 통합해 서로 다른 도구 사이의 상호운용성을 노립니다.
- **역할**: 데이터 디스커버리, 협업(소유자·문서·태그·용어집), 거버넌스(PII 태그·도메인·정책), 엔드투엔드 옵저버빌리티(품질·인시던트·신선도).

### 1.2 연혁과 규모

- LinkedIn의 데이터 카탈로그로 출발해 **2020년 오픈소스**로 공개되었습니다. README 기준으로 현재 수천 팀이 프로덕션에서 운영하며, "Trusted in production by teams at Netflix, Visa, Etsy, Slack, Apple, Miro, and 3,000+ organizations worldwide"라고 밝힙니다.
- 커뮤니티: 16,000+ 커뮤니티 멤버, 800+ 기여자(README).
- 라이선스: Apache-2.0 (`Copyright 2015-2026 LinkedIn Corporation`, `Copyright 2025-Present DataHub Project Contributors`).
- 확장성 기준(아키텍처 문서 "At a Glance"): LinkedIn 등 프로덕션에서 **자산 1,000만+**, **관계 O(10억)** 규모 검증.
- GitHub 메타데이터(2026-12-28 KST 조회): ⭐ 13,152 · Forks 3,791 · Open issues 1,546 · 최신 릴리스 v1.10.0.

### 1.3 2026년 포지셔닝 — AI 에이전트를 위한 컨텍스트 플랫폼

현재 저장소 README의 제목은 **"Give your AI agent the context your data stack is missing"** 이고, DataHub를 *"the open-source context platform for your data"* 로 소개합니다.

- Claude Code, Codex, Claude, ChatGPT, Gemini CLI 같은 AI 도구를 DataHub에 연결하면, 에이전트가 "테이블이 무엇을 뜻하는지, 누가 의존하는지, 바꾸면 무엇이 깨지는지"를 안다고 설명합니다.
- 이를 위해 150+ 통합에서 모은 컨텍스트(컬럼 단위 리니지, 사용 쿼리 이력, 합의된 정의, 소유자, 용어집, PII 태그, 런북, 품질 검사, 인시던트)를 **MCP**(Model Context Protocol)로 서빙합니다.
  - DataHub Core(셀프호스팅): `http://localhost:9002/mcp` (v1.10+ 내장)
  - DataHub Cloud: `https://<tenant>.acryl.io/mcp` (OAuth 로그인, Claude·ChatGPT·Codex 플러그인)
- 읽기뿐 아니라 다시 쓰기(write-back)도 가능합니다: 에이전트가 설명·소유자·용어집 용어·도메인을 DataHub에 저장.

README의 Core vs Cloud 비교는 아래와 같습니다.

| | DataHub Core | DataHub Cloud |
| --- | --- | --- |
| 실행 | 셀프호스팅, Apache 2.0 | 매니지드, SLA 보장 |
| MCP | `/mcp` 내장 (v1.10+) | 내장, OAuth 로그인, Claude·ChatGPT·Codex 플러그인 |
| 포함 기능 | 리니지, 디스커버리, 거버넌스, 150+ 통합 | Core 전체 + 옵저버빌리티, AI 생성 컨텍스트, 도메인 에이전트용 scoped MCP 서버 |

### 1.4 아키텍처 문서의 "At a Glance" 5가지

| 항목 | 공식 문서 표현 | 의미 |
| --- | --- | --- |
| **Streaming-First** | Real-time metadata updates via Kafka | 메타데이터 변경이 Kafka 스트림으로 초 단위 반영·구독됨 |
| **API-First** | All features accessible via APIs | UI 기능 포함 모든 기능이 REST·GraphQL·MCP 등 API로 접근 가능 |
| **Extensible** | Plugin architecture for custom entity types | 커스텀 엔티티 타입·aspect를 플러그인/레지스트리로 확장 |
| **Scalable** | Proven to 10M+ assets and O(1B) relationships | LinkedIn 등 프로덕션 규모 검증 |
| **Cloud-Native** | Designed for Kubernetes deployment | 컨테이너·K8s 배포 전제 설계 |

## 2. 3대 설계 철학 상세

아키텍처 문서는 DataHub 아키텍처의 세 가지 핵심을 **Schema-first 메타데이터 모델링**, **스트림 기반 실시간 메타데이터 관리**, **연합(federated) 메타데이터 서빙**으로 꼽습니다.

### 2.1 Schema-first — PDL로 정의하는 메타데이터 모델

**공식 문서 요지**

> "DataHub's metadata model is described using a serialization agnostic language (PDL). Both REST as well as GraphQL API-s are supported. In addition, DataHub supports an AVRO-based API over Kafka to communicate metadata changes and subscribe to them. Our roadmap includes a milestone to support no-code metadata model edits very soon, which will allow for even more ease of use, while retaining all the benefits of a typed API."

**풀어서 설명하면**

1. **PDL(Pegasus Data Language)** — LinkedIn Rest.li의 스키마 언어로, Protobuf와 형식이 비슷하되 JSON으로 직렬화됩니다(<https://linkedin.github.io/rest.li/pdl_schema>). DataHub는 이 직렬화에 종속되지 않는 언어로 메타데이터 모델을 정의해, 같은 모델을 REST·GraphQL·Avro/Kafka 어디로든 노출합니다.
2. **모델의 3요소: Entity · Aspect · Relationship**
   - **Entity**: 메타데이터 자산의 클래스. 예: `dataset`, `dashboard`, `chart`, `dataJob`, `dataFlow`, `pipeline`, `corpuser`, `domain`, `glossaryTerm`, `tag`, `container`, `mlModel` …
   - **Aspect**: 엔티티 인스턴스에 붙는 데이터 묶음. 예: 설명(`datasetProperties`), 스키마(`schemaMetadata`), 소유자(`ownership`), 태그(`globalTags`), 리니지(`upstreamLineage`), 도메인(`domains`) …
   - **Relationship**: aspect가 다른 엔티티를 참조하면서 생기는 관계(예: 소유자 aspect → `corpuser` 엔티티).
   - 각 엔티티 인스턴스는 **URN**으로 식별됩니다: `urn:<Namespace>:<Entity Type>:<ID>`
     - 예: `urn:li:dataset:(urn:li:dataPlatform:hive,fct_users_created,PROD)`, `urn:li:corpuser:jdoe`
     - 출처: [`docs/what-is-datahub/datahub-concepts.md`](https://github.com/datahub-project/datahub/blob/master/docs/what-is-datahub/datahub-concepts.md)
3. **강한 타입의 이점** — 3세대 아키텍처 글은 타입이 없으면 "제네릭 property bag"만 남아 프로그래매틱 소비자가 하위 호환성을 보장받기 어렵다고 말합니다. PDL로 타입을 강제하고, 새 aspect는 기존 엔티티에 붙이거나 새 엔티티를 정의해 팀별로 진화시킬 수 있습니다.
4. **저장소 안에서의 위치**
   - 모델 정의(PDL): `metadata-models/src/main/pegasus/com/linkedin/<도메인>/…` (예: `dataset`, `chart`, `dashboard`, `datajob`, `ml`, `glossary` …)
   - 엔티티 레지스트리: [`metadata-models/src/main/resources/entity-registry.yml`](https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/resources/entity-registry.yml) — 2026-12-27 기준 **엔티티 75개**가 등록되어 있고, aspect 참조 목록은 667항목(고유 이름 204개)입니다. `dataset` 하나에만 `schemaMetadata`, `ownership`, `globalTags`, `glossaryTerms`, `upstreamLineage`, `domains`, `dataProducts`, `structuredProperties`, `testResults`, `incidentsSummary` 등 수십 개 aspect가 붙습니다.
   - 등록된 엔티티 예시: `dataPlatform`, `dataset`, `dataJob`, `dataFlow`, `chart`, `dashboard`, `notebook`, `corpuser`, `corpGroup`, `domain`, `container`, `tag`, `glossaryTerm`, `glossaryNode`, `document`, `assertion`, `incident`, `mlModel`, `query`, `dataProduct`, `application`, `semanticModel`, `metric`, `structuredProperty`, `form`, `dataContract`, `aiAgent`, `api`, `repository`, `agentSkill` …
   - 커스텀 모델 예제: `metadata-models-custom/` (PDL로 aspect를 정의하고 `registry/entity-registry.yaml`에 등록)
5. **노출 API**
   - REST(Rest.li): 저장 모델(PDL)을 그대로 노출 — 시스템 내부/수집기용.
   - GraphQL: 공개 API — 엔티티 지향으로 읽고 씀.
   - Kafka(Avro): 메타데이터 변경 이벤트를 주고받고 구독 — `metadata-events` 모듈.

### 2.2 Streaming-first — Kafka 기반 실시간 메타데이터 관리

**공식 문서 요지**

> "DataHub's metadata infrastructure is stream-oriented, which allows for changes in metadata to be communicated and reflected within the platform within seconds. You can also subscribe to changes happening in DataHub's metadata, allowing you to build real-time metadata-driven systems."

**풀어서 설명하면**

1. **MCP(Metadata Change Proposal)가 중심** — 수집기는 메타데이터 변경 "제안"을 만듭니다. MCP는 **Kafka**로 보내 대규모 비동기 발행을 하거나, GMS의 **HTTP 엔드포인트**로 직접 보내 동기 성공/실패 응답을 받을 수 있습니다(아키텍처 문서 `metadata-ingestion.md`).
2. **MCL(Metadata Change Log)** — GMS가 변경을 영속 저장소에 성공적으로 **커밋**하면, 그 사실을 **MCL** 커밋 이벤트로 Kafka에 발행합니다. MCL은 공개 API로 외부 시스템(예: Actions Framework)이 구독해 실시간 반응할 수 있습니다. 단, GMS는 중복 변경을 무시하므로 **모든 MCP가 MCL이 되지는 않습니다**.
3. **실시간 반응 예시** — 문서가 드는 예: 접근 제어 시스템이 "누구나 읽을 수 있던 데이터셋에 PII가 담긴 새 스키마 필드가 추가"되는 MCL을 관찰해 곧바로 해당 데이터셋을 잠그고 접근 검토를 트리거합니다.
4. **순서 보장** — MCL은 엔티티 **URN을 키(key)** 로 Kafka에 쓰입니다. 그래서 한 엔티티에 대한 MAE(Metadata Change Log 적용)는 **단일 스레드에서 순차적으로** 처리됩니다(`metadata-serving.md`).
5. **컨슈머 잡**
   - `mce-consumer-job`: Kafka의 MCP를 소비해 GMS의 `/ingest` 엔드포인트로 씁니다(`metadata-ingestion.md`).
   - `mae-consumer-job`: Kafka의 MCL을 소비해 **graph와 search index**에 변경을 반영합니다. 엔티티-불가지론(entity-agnostic) 잡으로, 특정 aspect가 바뀌면 그 aspect에 해당하는 graph/search index builder를 실행합니다(`metadata-serving.md`).
   - 구 문서(`metadata-jobs/README.md`)는 토픽을 `MetadataChangeEvent`(MCE), `MetadataAuditEvent`(MAE)로 부르고, MCE Consumer Job → GMS, MAE Consumer Job → Elasticsearch & Neo4j라고 적습니다. 최신 문서의 MCP→MCL 흐름과 같은 경로를 가리키는 말로 이해하면 됩니다.
6. **스트림이 주는 복구력** — 3세대 아키텍처 글에 따르면 변경 로그가 중심에 있으면 검색·그래프 인덱스를 로그로부터 **결정적으로(deterministic) 재구축**하거나 오류를 고칠 수 있습니다. 1~2세대의 "변경 로그 없음" 약점을 정면으로 해결한 부분입니다.

### 2.3 Federated Metadata Serving — 중앙 검색·그래프 + 분산 소유

**공식 문서 요지**

> "DataHub comes with a single metadata service (gms) as part of the open source repository. However, it also supports federated metadata services which can be owned and operated by different teams –– in fact, that is how LinkedIn runs DataHub internally. The federated services communicate with the central search index and graph using Kafka, to support global search and discovery while still enabling decoupled ownership of metadata. This kind of architecture is very amenable for companies who are implementing data mesh."

**풀어서 설명하면**

- 오픈소스 기본 구성은 **GMS(Metadata Service) 하나**를 중심으로 한 아키텍처입니다.
- 그러나 **연합(federated) 모드**를 지원합니다: 도메인/팀마다 자기 GMS를 소유·운영하고, 각 GMS가 **Kafka**로 중앙 검색 인덱스와 그래프 인덱스에 변경을 흘려보내 **전역 검색·디스커버리**는 유지하면서 메타데이터 소유권은 분리합니다.
- LinkedIn은 내부에서 이 방식으로 DataHub를 운영한다고 문서는 말합니다.
- 데이터 메시(data mesh) 조직 구조와 잘 맞습니다([martinfowler.com: data monolith to mesh](https://martinfowler.com/articles/data-monolith-to-mesh.html)).

### 2.4 세 철학이 맞물리는 방식

| 철학 | 해결하는 문제 | 구현 수단 |
| --- | --- | --- |
| Schema-first | 도구마다 다른 메타데이터 → 통합 불가, 하위 호환성 없음 | PDL 기반 Entity–Aspect–Relationship, `entity-registry.yml`, REST·GraphQL·Avro 공통 모델 |
| Streaming-first | 배치 크롤링의 낡은 메타데이터, 실시간 반응 불가 | MCP/MCL Kafka 토픽, `mce/mae-consumer-job`, URN 키 순서 보장, 인덱스 재구축 |
| Federated Serving | 중앙 메타데이터 팀 병목 | 도메인별 GMS + Kafka로 중앙 search/graph 인덱스 연합 |

## 3. 전체 데이터 흐름

### 3.1 아키텍처 문서가 꼽는 컴포넌트

`docs/components.md` 기준으로 DataHub 플랫폼은 다음 컴포넌트로 구성됩니다.

| 컴포넌트 | 역할 |
| --- | --- |
| **Metadata Store** | Entity·Aspect(메타데이터 그래프)를 저장. Rest.li API 엔드포인트를 열고(메타데이터 수집, PK 조회, 검색, 관계 조회), MySQL·Elasticsearch·Kafka를 기반 저장·인덱싱에 사용하는 Spring Java 서비스 |
| **Metadata Models** | Entity·Aspect·Relationship의 스키마. PDL로 정의 |
| **Ingestion Framework** | Python 라이브러리. 외부 소스(Snowflake, Looker, MySQL, Kafka…)에서 메타데이터를 추출해 DataHub 모델로 변환하고 Kafka 또는 Metadata Store REST API로 기록 |
| **GraphQL API** | 강타입·엔티티 지향 API. 엔티티에 태그·소유자·링크 추가/제거 등. UI가 주로 소비 |
| **User Interface** | React UI. 디스커버리·거버넌스·디버깅 |

### 3.2 단계별 흐름 — Ingestion → GMS → DB/Kafka → MAE/MCL → Search/Graph Index → API/UI/Actions

```mermaid
sequenceDiagram
    participant SRC as 소스 시스템 / 수집기
    participant K as Kafka (MCP 토픽)
    participant MCE as mce-consumer-job
    participant GMS as datahub-gms (metadata-service)
    participant DB as 문서 저장소 (MySQL·Postgres·Cassandra)
    participant MCL as Kafka (MCL 토픽)
    participant MAE as mae-consumer-job
    participant IDX as 검색·그래프 인덱스
    participant C as UI · API · Actions · MCP

    SRC->>K: MCP 발행 (비동기)
    K->>MCE: MCP 소비
    MCE->>GMS: POST /ingest
    SRC->>GMS: MCP 동기 HTTP (예: /aspects?action=ingestProposal)
    GMS->>DB: aspect 저장 (중복 변경은 무시)
    GMS->>MCL: 커밋 성공 후 MCL 발행
    MCL->>MAE: MCL 소비 (URN 키, 엔티티별 순차)
    MAE->>IDX: graph/search index builder 실행
    C->>GMS: GraphQL · REST · 검색 · 그래프 질의
    GMS->>DB: PK 기반 읽기
    GMS->>IDX: 보조 인덱스 · 전문 검색 · 리니지(그래프) 질의
```

#### 0단계. 수집 방식 — push/pull × async/sync

`metadata-ingestion.md`는 DataHub 수집이 **push, pull, 비동기, 동기** 모델을 모두 지원한다고 적습니다.

| 방식 | 설명 |
| --- | --- |
| **Pull** | Python `metadata-ingestion`이 소스에 접속해 메타데이터를 끌어와 Kafka 또는 HTTP로 DataHub 저장 계층에 push. **Airflow와 통합**해 스케줄 수집·리니지 캡처 가능. 지원되지 않는 소스도 커스텀 소스로 쉽게 작성 |
| **Push** | Kafka로 MCP 이벤트를 보내거나 HTTP REST를 호출할 수 있으면 어떤 시스템이든 연결 가능. DataHub는 **Python emitters**도 제공해 데이터 발생 지점에서 MCP를 직접 방출 |
| **비동기** | Kafka 토픽으로 발행 (고확장) |
| **동기** | GMS HTTP 엔드포인트로 직접 발행 → 즉시 성공/실패 응답 |

실제 소스 쪽 구현은 이런 모듈이 맡습니다.

- `metadata-ingestion` — 수집 프레임워크 본체 (CLI `datahub ingest`, YAML 레시피)
- `metadata-ingestion-modules` — `airflow-plugin`, `dagster-plugin`, `gx-plugin`, `prefect-plugin`
- `metadata-integration/java` — Spark 리니지(`acryl-spark-lineage`), OpenLineage 변환(`openlineage-converter`), `datahub-client`, `datahub-event`, `datahub-protobuf`, `datahub-schematron` 등
- `ingestion-scheduler` — 수집 스케줄러 (`IngestionScheduler.java`)

#### 1단계. MCP(Metadata Change Proposal) 전달

- **HTTP 동기 경로**: GMS의 Rest.li 엔드포인트. 공식 README 예:

```sh
curl --location --request POST 'http://localhost:8080/aspects?action=ingestProposal' \
  --header 'X-RestLi-Protocol-Version: 2.0.0' \
  --header 'Content-Type: application/json' \
  --data-raw '{ "proposal": { "entityType": "dataset", "entityUrn": "urn:li:dataset:(urn:li:dataPlatform:hive,SampleHiveDataset,PROD)", ... } }'
```

- **Kafka 비동기 경로**: `mce-consumer-job`이 MCP를 소비해 GMS `/ingest`로 기록합니다.

#### 2단계. GMS(Metadata Service) — 검증·영속화

- `metadata-service`는 Java(Spring) 서비스로 두 API를 제공합니다(`metadata-service/README.md`).
  1. **GraphQL API** — 플랫폼의 1차 공개 API. 메타데이터 조회·변경. GraphiQL: `localhost:8080/api/graphiql`(`metadata-service`), `localhost:9002/api/graphiql`(`datahub-frontend-react`, 쿠키 인증). 기본적으로 `metadata-service` 쪽에는 인증이 걸려 있지 않다고 문서는 경고합니다.
  2. **Rest.li API** — 저장 계층의 PDL 모델을 그대로 노출하는 범용 API. GraphQL API를 내부적으로 뒷받침하고, Metadata Ingestion Framework가 메타데이터를 직접 밀어 넣을 때 사용합니다. 문서는 "사실상 시스템 내부용이므로 가능하면 더 친화적인 GraphQL API 위에 얹으라"고 안내합니다. 문서화는 `/restli/docs`.
- **영속화**: 메타데이터를 **문서 저장소**(MySQL, Postgres, Cassandra 같은 RDBMS/문서 DB)에 저장합니다(`metadata-serving.md`).
- 로컬 실행 의존성: Kafka, Schema Registry & Zookeeper, Elasticsearch, MySQL(`metadata-service/README.md`).
- 커밋 성공 시 **MCL**을 Kafka로 발행합니다. 중복 변경은 무시합니다.

#### 3단계. 비동기 인덱스 반영 — MCL → MAE

- `mae-consumer-job`이 MCL을 소비해 **graph index**와 **search index**에 반영합니다(`metadata-serving.md`).
- 잡은 엔티티에 독립적이고, 바뀐 aspect에 맞는 graph/search index builder를 실행합니다.
- MCL이 엔티티 URN으로 키잉되므로 한 엔티티의 적용은 단일 스레드에서 순서대로 이뤄집니다.
- 구 README 기준 대상 저장소는 **Elasticsearch**와 **Neo4j**(선택)입니다(`metadata-jobs/README.md`).

#### 4단계. 질의 라우팅 — 어떤 읽기는 어디로 가나

`metadata-serving.md` 기준:

| 질의 유형 | 라우팅 대상 |
| --- | --- |
| 기본 키 기반 읽기 (예: `dataset-urn`으로 스키마 메타데이터 조회) | 문서 저장소 |
| 보조 인덱스 기반 읽기 | 검색 인덱스 (또는 강한 일관성을 제공하는 보조 인덱스) |
| 전문 검색·고급 검색 | 검색 인덱스 |
| 리니지 같은 복잡한 그래프 질의 | 그래프 인덱스 |

- **GraphQL 구현**: `datahub-graphql-core`가 GMS 서비스 계층 위의 GraphQL 라이브러리입니다. 구성요소는 **GMS Schema**(`src/main/resources/entity.graphql`), **GMS Data Fetchers**(리졸버), **GMS Data Loaders**(배치 조회), **GraphQLEngine**, **GMSGraphQLEngine**이고, **standalone**(비-Java 환경용 facade) 또는 **embedded**(다른 Java 서버 안에서 스키마 확장) 모드로 배포됩니다.

#### 5단계. 소비 계층 — API · UI · Actions · MCP

| 소비자 | 모듈 | 역할 |
| --- | --- | --- |
| **UI** | `datahub-frontend` + `datahub-web-react` | `datahub-frontend`는 Java Play 서비스로 GMS와 React 앱 사이의 미들 티어. UI 포트 9002, JAAS 인증(기본 `DummyLoginModule`은 아무 아이디/비번 허용, 기본 계정 `datahub`/`datahub`), GMS 그래프 위에 GraphQL API 노출. `datahub-web-react`는 React UI(기존 Ember 앱과 기능 동등성 달성). |
| **자동화** | `datahub-actions` | Kafka 이벤트(`EntityChangeEvent_v1`, `MetadataChangeLogEvent_v1`)를 Source → Filter → Transformer → Action 파이프라인으로 처리. 슬랙 알림, API 호출, 파이프라인 트리거 등. `datahub actions -c my_action.yml` |
| **AI 에이전트 컨텍스트(MCP)** | `packages/datahub-ai-service`, `packages/datahub-core-mcp-tools`, `datahub-agent-context` | MCP 도구를 HTTP `/mcp`(기본 포트 9005, frontend 뒤 `/mcp`로도 노출)로 서빙. GMS 인증이 켜져 있으면 호출자의 PAT(Bearer)를 그대로 검증해 그 사용자 권한으로 GMS를 호출. 도구 호출은 DataHub usage analytics에 `ToolInvocation` 이벤트로 기록. `/health`, Prometheus `/metrics` 제공. `datahub-agent-context`는 LangChain·Google ADK용 MCP 도구 패키지. |
| **프로그래매틱** | REST · GraphQL · Python SDK | `docs.datahub.com`의 API 가이드와 Python SDK 사용 |

### 3.3 Docker Compose / Helm 컨테이너 관계

`docs/architecture/docker-containers.md`가 그리는 컨테이너 관계는 아래와 같습니다. Helm은 helm hooks로, docker-compose는 일련의 health check로 기동 순서를 정합니다.

```text
                datahub-frontend-react  datahub-actions
                                     \   /
                                       |   datahub-upgrade (NoCodeDataMigration, helm only)
                                       |   /
                                datahub-gms (healthy)
                                       |
                                datahub-upgrade (SystemUpdate completed)
            /--------------------/   |      \------------------------------------------------\
           /                         |                                                         \
    mysql (healthy)         elasticsearch (healthy)  kafka-setup (completed)      (if apply) neo4j (healthy)
```

- `datahub-upgrade`의 `SystemUpdate`가 끝나야 `datahub-gms`가 뜨고, `datahub-gms`가 healthy여야 `datahub-frontend-react`·`datahub-actions`·(helm) `NoCodeDataMigration`이 뜹니다.
- `mysql`·`elasticsearch`·`kafka-setup`(완료)·선택적 `neo4j`가 GMS의 기반입니다.

## 4. 기존 1~2세대 카탈로그와의 차이

DataHub 아키텍처 문서는 DataHub를 "3rd generation data catalog"라고 부르며, 그 근거로 LinkedIn Engineering의 글 **"DataHub: Popular metadata architectures explained"**(Shirshanka Das, 2020-12-07)을 링크합니다. 이 글은 카탈로그 아키텍처를 세 세대로 나눕니다. (아래 분류는 **2020년 시점**의 글 기준입니다.)

### 4.1 세대별 비교

| 세대 | 구조 | 수집 | 변경 로그 | 모델 확장 | 대표 시스템(2020년 분류) | 약점 |
| --- | --- | --- | --- | --- | --- | --- |
| **1세대** | 모놀리식 앱 + 기본 저장소(MySQL/Postgres) + 검색(Elasticsearch), 1.5세대에서 그래프(Neo4j) 추가 | pull 기반 크롤링 ETL, 보통 단일 프로세스·하루 1회 | 없음 | 앱 안에 내장된 변환 | Amundsen, 초기 WhereHows(2016), Spotify Lexikon, Shopify Artifact, Airbnb Dataportal | push vs pull 운영 부담(방화벽·자격증명·배치 부하가 소스 시스템을 압박), 메타데이터 신선도 저하 |
| **2세대** | 3-tier: 서비스 API + 단일 메타데이터 저장소 | push API 가능(스키마 계약 기반) | 없음 | 제한적(중앙 팀이 모델 소유) | Collibra, Alation, Marquez, WhereHows 2세대 | 변경 로그가 없어 실시간 구독·인덱스 재구축·반응형 시스템 구축이 어렵고, 중앙 팀이 병목이 되어 유즈케이스별 별도 카탈로그가 난립 |
| **3세대 (DataHub)** | 이벤트 소싱: 로그 중심의 "비결합(unbundled) 메타데이터 DB" — 문서 저장소 + 검색 인덱스 + 그래프 인덱스 | push/pull, 스트림 기반 | **MCL**(메타데이터 변경 로그)이 1차 시민 | 도메인별 강타입 Entity/Aspect 모델을 팀 단위로 확장 | DataHub, Apache Atlas, Egeria, Uber Databook | 움직이는 부품이 많아 소규모 데이터 엔지니어링 팀에는 초기 투자 부담 |

### 4.2 DataHub(3세대)가 1~2세대와 다른 점 세 가지

1. **이벤트 로그 중심 (Log-oriented metadata architecture)**
   - 메타데이터 제공자는 스트림 API(Kafka)로 push하거나 서비스 API(CRUD)를 호출합니다. 그 결과 생긴 모든 변경이 **메타데이터 변경 로그(MCL)** 로 남습니다.
   - 로그에서 검색 인덱스·그래프 인덱스 같은 저장소를 결정적으로 다시 materialize할 수 있어, 불일치가 생기면 인덱스를 자유롭게 재구축·복구할 수 있습니다. 2세대의 "변경 로그 없음" 문제(폴링·전체 스캔·야간 ETL 스냅샷에 의존)를 없앱니다.
2. **도메인 지향의 분리 가능한 메타데이터 모델**
   - Entity Type·Aspect·Relationship으로 이루어진 강타입 모델을 여러 팀이 협업해 확장합니다. 예: 컴플라이언스 팀은 Ownership aspect, 코어 팀은 Schema aspect, 수집 팀은 ReplicationConfig aspect를 각각 독립적으로 추가.
   - 타입이 없으면 제네릭 속성 묶음만 남아 프로그래매틱 소비자가 하위 호환성을 보장받을 수 없다는 것이 이 글의 논지입니다. PDL 기반 모델이 이 지점을 받칩니다.
3. **연합 소유(federated ownership)**
   - 2세대까지는 중앙 팀이 모델·서비스·저장소·인덱스·소비자를 모두 떠안았습니다. 3세대는 메타데이터가 사방에서 소비·보강될 수 있게 하고, 팀별 GMS가 Kafka로 중앙 검색·그래프와 연결되는 연합 서빙을 제공합니다(2.3절).

### 4.3 참고: 규모 수치

- 2020년 LinkedIn 배포(블로그): 하루 **1,000만 건 이상**의 엔티티·관계 변경 이벤트 처리, **500만+** 엔티티·관계 인덱싱, 밀리초대 운영 메타데이터 질의 SLA. datasets, schemas, streams, compliance annotations, GraphQL endpoints, metrics, dashboards, features, AI models를 포함.
- 2026년 아키텍처 문서: **10M+ 자산, O(1B) 관계**까지 프로덕션 검증.
- 2020년 글은 3세대의 단점으로 "복잡성"을 꼽습니다. 움직이는 부품이 많아 소규모 팀에는 초기 셋업 비용이 든다는 점이지요. DataHub가 이후 Docker Compose·helm·`datahub docker quickstart` 등으로 진입 장벽을 낮긴 맥락을 함께 기억하면 좋습니다.

## 5. 문서를 읽을 때 주의할 점

- **용어 혼재**: 새 문서는 **MCP → MCL**, 오래된 README(`metadata-jobs/README.md`)는 **MCE(MetadataChangeEvent) → MAE(MetadataAuditEvent)** 를 씁니다. 같은 수집·반영 파이프라인의 옛 이름과 새 이름이 섞여 있으므로, 코드와 최신 아키텍처 문서 기준으로는 MCP/MCL 흐름으로 읽는 게 안전합니다.
- **문서 속 이미지·링크 일부는 오래됨**: 아키텍처 문서의 그림은 외부 `static-assets` 저장소를 가리키며, 링크 중 일부(예: `[here]()`)는 비어 있습니다.
- **버전 차이**: 이 노트는 `v1.10.0`(2026-12-11) 이후의 `master`(2026-12-27) 기준입니다. 특히 MCP 서버(`/mcp`)는 README가 "v1.10+"로 표기합니다.

## 6. 참고 자료

| 자료 | 링크 |
| --- | --- |
| 아키텍처 개요 | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/architecture.md> |
| Serving Tier | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-serving.md> |
| 수집 아키텍처 | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-ingestion.md> |
| Docker 컨테이너 구성 | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/docker-containers.md> |
| 컴포넌트 개요 | <https://github.com/datahub-project/datahub/blob/master/docs/components.md> |
| 개념 사전(URN 등) | <https://github.com/datahub-project/datahub/blob/master/docs/what-is-datahub/datahub-concepts.md> |
| 메타데이터 모델링 문서 | <https://github.com/datahub-project/datahub/blob/master/docs/modeling/metadata-model.md> |
| GMS README | <https://github.com/datahub-project/datahub/blob/master/metadata-service/README.md> |
| GraphQL Core README | <https://github.com/datahub-project/datahub/blob/master/datahub-graphql-core/README.md> |
| Frontend README | <https://github.com/datahub-project/datahub/blob/master/datahub-frontend/README.md> |
| Actions README | <https://github.com/datahub-project/datahub/blob/master/datahub-actions/README.md> |
| Agent Context README | <https://github.com/datahub-project/datahub/blob/master/datahub-agent-context/README.md> |
| AI Service README(MCP) | <https://github.com/datahub-project/datahub/blob/master/packages/datahub-ai-service/README.md> |
| 엔티티 레지스트리 | <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/resources/entity-registry.yml> |
| 3세대 카탈로그 배경 글 | <https://engineering.linkedin.com/blog/2020/datahub-popular-metadata-architectures-explained> |
| 공식 문서 사이트 | <https://docs.datahub.com> |
