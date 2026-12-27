# 02. 저장소 모듈 지도

> **기준**: `datahub-project/datahub` `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 조회 2026-12-28 KST.
> **방법**: GitHub Contents API(`GET /repos/datahub-project/datahub/contents` 및 하위 경로) 조회 결과와 각 모듈의 README·빌드 파일을 근거로 정리했습니다. 하위 디렉터리 개수와 종류는 모두 이 조회에서 확인된 값입니다.

## 1. 루트 한눈에 보기

기준 커밋의 루트 엔트리는 **디렉터리 45개 + 파일 26개**입니다. 45개 디렉터리를 데이터 흐름 순으로 나누면 아래와 같습니다.

| 레이어 | 디렉터리 |
| --- | --- |
| 수집·연동 | `metadata-ingestion`, `metadata-ingestion-modules`, `ingestion-scheduler`, `metadata-integration`, `contrib` |
| 모델·이벤트 | `metadata-models`, `metadata-models-custom`, `metadata-models-validator`, `metadata-events`, `entity-registry` |
| 코어 백엔드 | `metadata-service`, `metadata-dao-impl`, `metadata-io`, `metadata-jobs`, `metadata-auth`, `metadata-operation-context`, `li-utils`, `metadata-utils` |
| API·UI·액션 | `datahub-graphql-core`, `datahub-frontend`, `datahub-web-react`, `datahub-actions` |
| AI 컨텍스트(MCP) | `packages`, `datahub-agent-context` |
| 배포·운영 | `docker`, `datahub-kubernetes`, `env`, `datahub-upgrade` |
| 빌드·테스트·문서·기타 | `buildSrc`, `gradle`, `python-build`, `scripts`, `docs`, `docs-website`, `e2e-test`, `smoke-test`, `perf-test`, `mock-entity-registry`, `test-models`, `wiring-coverage`, `vendor`, `.github`, `.agent-skills`, `.claude`, `.cursor` |

```mermaid
flowchart LR
    MI[metadata-ingestion] --> EV[metadata-events / Kafka]
    MIM[metadata-ingestion-modules] --> MI
    MIT[metadata-integration] --> EV
    SCH[ingestion-scheduler] --> MI

    EV --> MJ[metadata-jobs<br/>mce·mae consumer]
    MJ --> GMS[metadata-service<br/>GMS]
    GMS --> MIO[metadata-io<br/>검색·그래프·DAO]
    GMS --> MM[metadata-models<br/>PDL + entity-registry.yml]
    MM --> ER[entity-registry]
    MDAO[metadata-dao-impl<br/>kafka-producer] --> GMS
    AUTH[metadata-auth] --> GMS
    OPCTX[metadata-operation-context] --> GMS

    GQL[datahub-graphql-core] --> GMS
    FE[datahub-frontend] --> GQL
    WEB[datahub-web-react] --> FE
    ACT[datahub-actions] <--> EV

    PKG[packages<br/>datahub-ai-service · core-mcp-tools] --> GQL
    CTX[datahub-agent-context] --> PKG
    GMS --> UP[datahub-upgrade]
    DOCK[docker · env · Helm] -.-> GMS
    LI[li-utils · metadata-utils] -.-> GMS
```

## 2. 모듈별 상세

### 2.1 수집·연동

| 디렉터리 | 역할 | 언어·형태 | 내부 구성 / 연동 지점 |
| --- | --- | --- | --- |
| **`metadata-ingestion`** | 수집 프레임워크 본체. 외부 소스에서 메타데이터를 뽑아 DataHub 모델로 변환하고 Kafka/HTTP로 push. CLI `datahub ingest`로 YAML 레시피 실행. Airflow와 통합해 스케줄 수집·리니지 캡처 가능(README). 라이브러리로도 사용(`as-a-library.md`). | Python (`pyproject.toml`, `setup.py`, `src/datahub`) | `src/datahub/ingestion/{source, sink, extractor, transformer, source_config, reporting, workunit_processors, …}`. 2026-12-27 기준 `ingestion/source` 바로 아래 **디렉터리 90개**(예: abs, airbyte, aws, azure, bigquery_v2, cassandra, confluence, dbt …). `src/datahub/{cli, emitter, api, sdk, sql_parsing, secret, lite, pgqueue, masking, migration}`. 싱크는 `ingestion/sink/{datahub_kafka, datahub_rest, datahub_lite, datahub_pg_queue, file, console, blackhole}.py`. 루트 README는 "150+ integrations"로 표현. |
| **`metadata-ingestion-modules`** | 오케스트레이터·품질 도구 플러그인 모음 | 4개 하위 모듈 | `airflow-plugin`, `dagster-plugin`, `gx-plugin`(Great Expectations), `prefect-plugin` |
| **`ingestion-scheduler`** | 수집 스케줄러. `IngestionScheduler.java` | Java / Gradle | `:metadata-models`, `:metadata-io`, `:metadata-service:restli-client`, `:metadata-service:configuration`에 의존(`build.gradle`) |
| **`metadata-integration`** | Java 기반 통합 라이브러리. Spark 리니지·OpenLineage 등 | Java / Gradle (`java/` 하위) | `java/` 아래 10개 디렉터리: `acryl-spark-lineage`, `custom-plugin-lib`, `datahub-client`, `datahub-event`, `datahub-protobuf`, `datahub-protobuf-example`, `datahub-schematron`, `openlineage-converter`, `docs`, `examples` |
| **`contrib`** | 커뮤니티 기여 incubator. README: "various work contributed and maintained by the community... incubating changes before they're mainlined" | 하위 `metadata-ingestion/`, `metadata-model-extensions/` | 메인라인에 들어가기 전 실험적 기여 |

### 2.2 모델·이벤트

| 디렉터리 | 역할 | 언어·형태 | 내부 구성 / 연동 지점 |
| --- | --- | --- | --- |
| **`metadata-models`** | 메타데이터 모델 정의(PDL)와 엔티티 레지스트리 | PDL(Pegasus) + Gradle | `src/main/pegasus/com/linkedin/<도메인>/…`의 PDL 파일(도메인 예: dataset, chart, dashboard, datajob, dataplatform, ml, glossary, container, domain, incident, query 등). `src/main/resources/entity-registry.yml`(엔티티 75개 등록, aspect 참조 667항목·고유 204개), `JavaSpring/` mustache 템플릿, `docs/` 생성 문서 소스 |
| **`metadata-models-custom`** | 사용자 정의 aspect를 담는 예제 Gradle 프로젝트 | PDL / Gradle | `src/main/pegasus`, `registry/entity-registry.yaml`, `scripts/`. README: 기존/신규 엔티티에 PDL aspect를 추가하고 registry YAML에 등록. 현재 YAML만으로 새 aspect를 직접 추가하는 건 미지원 |
| **`metadata-models-validator`** | 메타데이터 모델 검증기 | Java / Gradle | `src/` |
| **`metadata-events`** | Kafka 기반 메타데이터 변경 이벤트/Avro 스키마 계층 | 4개 하위 모듈 | `mxe-avro`, `mxe-registration`, `mxe-schemas`, `mxe-utils-avro` — MCP/MCL 등 이벤트의 Avro 스키마·등록·유틸 |
| **`entity-registry`** | 엔티티 레지스트리 구현(엔티티·aspect 등록·조회) | Java / Gradle | `src/main/java/com/linkedin/metadata/{aspect, entity, graph, models, utils}`, `custom-test-model/` |

### 2.3 코어 백엔드

| 디렉터리 | 역할 | 언어·형태 | 내부 구성 / 연동 지점 |
| --- | --- | --- | --- |
| **`metadata-service`** | **GMS(Metadata Service)** 본체. 공개 GraphQL API + 내부 Rest.li API | Java(Spring) / Gradle, `war` 배포 | 하위 디렉터리 25개: `auth-config`, `auth-filter`, `auth-impl`, `auth-servlet-impl`, `configuration`, `events-service`, `factories`, `gms-lite`, `graphql-servlet-impl`, `iceberg-catalog`, `openapi-analytics-servlet`, `openapi-entity-servlet`, `openapi-servlet`, `opensearch-embedded`, `plugin`, `rate-limit`, `restli-api`, `restli-client`, `restli-client-api`, `restli-servlet-impl`, `schema-registry-api`, `schema-registry-servlet`, `services`, `servlet`, `war`. `services/`에 Domain·Glossary·Lineage·SearchTemplate·Query·Incident·Document·Tag·Owner 등 도메인 서비스. 엔드포인트: `/aspects?action=ingestProposal`, `/ingest`, `/api/graphiql`, `/restli/docs`. 로컬 의존: Kafka·Schema Registry·Zookeeper, Elasticsearch, MySQL |
| **`metadata-dao-impl`** | DAO 구현체. 하위 `kafka-producer` | Java / Gradle | `kafka-producer/src/main/java/com/linkedin/metadata/dao/producer/`: `KafkaEventProducer`, `GenericProducerImpl`, `KafkaHealthChecker`, `KafkaProducerCallback`, `KafkaUsageEventPublisher` 등 — 변경 이벤트·사용 이벤트를 Kafka로 발행 |
| **`metadata-io`** | 메타데이터 I/O 핵심 라이브러리(DAO, 검색·그래프 인덱스 처리, 시스템 정보 등) | Java / Gradle, `metadata-io-api` + `src/main/java` | `com/linkedin/metadata/` 아래 `aspect`, `authorization`, `buffer`, `cache`, `client`, `config`, `connection`, `dao`, `datahubusage`, `dataproducts`, `domains`, `entity`, `event`, `forms`, `graph`, `ingestion`, `messaging`, `queue`, `recommendation`, `roles`, `schemafields`, `search`, `service`, `shared`, `sqlsetup`, `structuredproperties`, `system_info`, `system_telemetry`, `systemmetadata`, `timeline`, `timeseries`, `trace`, `usage`, `utils`, `version`. README: 설정 속성의 민감/비민감 분류를 테스트(`PropertiesCollectorConfigurationTest`)로 강제해 시스템 정보 엔드포인트를 통한 시크릿 노출을 방지 |
| **`metadata-jobs`** | 비동기 Kafka 컨슈머 잡 | Java / Gradle | 하위 6개: `common`, `mce-consumer-job`, `mce-consumer`, `mae-consumer-job`, `mae-consumer`, `pe-consumer`. README: MCE Consumer Job → GMS, MAE Consumer Job → Elasticsearch & Neo4j. 최신 흐름에서 `mce-consumer-job`은 MCP를 GMS `/ingest`로, `mae-consumer-job`은 MCL을 graph/search index로 반영 |
| **`metadata-auth`** | 인증 API 라이브러리. 하위 `auth-api` | Java / Gradle | `auth-api/src/main/java/...` |
| **`metadata-operation-context`** | 작업/요청 컨텍스트(operation context) 전파 | Java / Gradle | `src/main/java/io/datahubproject/...` |
| **`li-utils`** | LinkedIn Rest.li 공통 유틸리티 | Java / Gradle | `src/main/java/com/linkedin/{metadata, util}` |
| **`metadata-utils`** | 메타데이터 공통 유틸리티 | Java / Gradle | `src/main/java/com/linkedin/metadata` |

### 2.4 API·UI·액션

| 디렉터리 | 역할 | 언어·형태 | 내부 구성 / 연동 지점 |
| --- | --- | --- | --- |
| **`datahub-graphql-core`** | GMS 서비스 계층 위의 GraphQL API 라이브러리 | Java / Gradle | README: **GMS Schema**(`src/main/resources`의 `entity.graphql`), **GMS Data Fetchers**(리졸버), **GMS Data Loaders**, **GraphQLEngine**, **GMSGraphQLEngine**. 배포 모드: standalone(비-Java 환경의 프로그래매틱 접근용 facade), embedded(`datahub-frontend`에서 GMS GraphQL 스키마를 확장) |
| **`datahub-frontend`** | UI 미들 티어. GMS와 React 앱 사이에서 인증·GraphQL 제공 | Java(Play 프레임워크) / Gradle | `app/`, `conf/`(`jaas.conf`), `play.gradle`, `run/`. UI는 `http://localhost:9002`, 기본 계정 `datahub`/`datahub`. JAAS 인증(기본 `DummyLoginModule`은 아무 아이디/비번 허용; LDAP 설정 예시 제공) |
| **`datahub-web-react`** | DataHub UI, React 앱 (기존 Ember 앱 대체) | TypeScript / React, Vite(`vite.config.ts`), `package.json`, Storybook | `src/`, `public/`, `scripts/`, `vite-plugins/`. README 설계 목표: **Configurability**(테마·기능 노출·문구·로고 설정), **Extensibility**(기존 엔티티 확장·새 엔티티 추가 최소화) |
| **`datahub-actions`** | 이벤트 기반 자동화 프레임워크(PyPI `acryl-datahub-actions`) | Python | Key concepts: **Source**(현재 Kafka)·**Filter**·**Transformer**·**Action**. 이벤트: `EntityChangeEvent_v1`(엔티티 메타데이터 변경 시), `MetadataChangeLogEvent_v1`(모든 aspect 쓰기 로그). YAML 파이프라인 `datahub actions -c my_action.yml` |

### 2.5 AI 컨텍스트(MCP)

| 디렉터리 | 역할 | 언어·형태 | 내부 구성 / 연동 지점 |
| --- | --- | --- | --- |
| **`packages`** | Python 패키지 2개 | Python (`pyproject.toml`) / Gradle 빌드 통합 | **`datahub-ai-service`**: DataHub MCP 도구를 streamable HTTP `/mcp`(기본 포트 9005)와 `/health`로 서빙. GMS 인증 모드(`METADATA_SERVICE_AUTH_ENABLED`)를 따르며, 인증이 켜져 있으면 호출자의 DataHub PAT를 Bearer로 받아 GMS에 검증 후 그 호출자 권한으로 호출. 꺼져 있으면 시스템 사용자로 동작하되 허용 호스트·오리진(`DATAHUB_AI_ALLOWED_HOSTS`/`_ORIGINS`) 제한. 도구 목록 `/catalog/tools`, Prometheus `/metrics`, 도구 호출은 `ToolInvocation` 사용 이벤트로 기록. **`datahub-core-mcp-tools`**: FastMCP 기반 MCP 도구 패키지(OSS DataHub 전용). `datahub-mcp-stdio`로 표준입출력 서버 실행(`uvx --from datahub-core-mcp-tools datahub-mcp-stdio`) |
| **`datahub-agent-context`** | AI 에이전트용 MCP 도구 Python 패키지(PyPI `datahub-agent-context`) | Python | 검색(`search`, `search_documents`, `grep_documents`), 엔티티(`get_entities`, `list_schema_fields`), 리니지(`get_lineage`, `get_lineage_paths_between`), 쿼리(`get_dataset_queries`), 인시던트(`list_incidents`), 변경(mutation: `add_tags`, `update_description`, `set_domains`, `create_data_product`, `add_owners`, `add_glossary_terms`, `save_document`, `raise_incident` 등). LangChain·Google ADK 에이전트 빌딩 블록, `datahub agent create snowflake` CLI |

### 2.6 배포·운영

| 디렉터리 | 역할 | 언어·형태 | 내부 구성 / 연동 지점 |
| --- | --- | --- | --- |
| **`docker`** | Dockerfile·Compose 프로필·로컬 스택 구성 | Docker / Compose / Gradle | 서비스 이미지: `datahub-gms`, `datahub-gms-onnx`, `datahub-frontend`, `datahub-mae-consumer`, `datahub-mce-consumer`, `datahub-actions`, `datahub-ai-service`, `datahub-ingestion`, `datahub-ingestion-base`, `datahub-upgrade`, `datahub-upgrade-onnx`. 데이터스토어·기반: `mysql`, `postgres`, `mariadb`, `elasticsearch`, `neo4j`, `cassandra`, `zookeeper`, `schema-registry`, `broker`, `kafka-rest-proxy`, `kafka-topics-ui`, `schema-registry-ui`, `kibana`, `monitoring`, `profiles`, `quickstart`, `airflow`, `ingestion`, `examples` |
| **`datahub-kubernetes`** | Helm 차트는 **2021-07 별도 저장소로 이전**했다는 안내 README만 존재 | README | 새 저장소: <https://github.com/acryldata/datahub-helm>. Helm repo: `helm repo add datahub https://helm.datahubproject.io` 후 `helm install datahub datahub/datahub` |
| **`env`** | 로컬 스택 서비스 환경변수 파일 | env 파일 | `common/`, `docker/`(`shared/`, `variants/<name>/`), `docker-free/`. Docker-free 스택은 `metadata-service/gms-lite/bin/gms-lite-stack.py`와 `scripts/dev/datahub-dev.sh start --local`이 읽음. Compose 프로필은 `common/` + `docker/` + job 폴더(`DATAHUB_ENV_JOB_DIR`)를 읽음 |
| **`datahub-upgrade`** | 시스템 업그레이드·마이그레이션 잡 | Java / Gradle | `Upgrade`, `UpgradeStep`, `UpgradeManager`, `UpgradeCli` 등. `impl/` 하위: `cleanup`, `common`, `conditions`, `config`, `impl`, `ingestion`, `kubernetes`, `loadindices`, `removeunknownaspects`, `restorebackup`, `restoreindices`, `shared`, `sqlsetup`, `system`. Compose/Helm에서 `SystemUpdate`·`NoCodeDataMigration` 단계로 실행 |

### 2.7 빌드·테스트·문서·기타

| 디렉터리 | 역할 | 비고 |
| --- | --- | --- |
| **`buildSrc`** | Gradle 컨벤션·공통 빌드 로직 | `build.gradle`, `settings.gradle`, `src/` |
| **`gradle`** | Gradle wrapper·공통 스크립트 | 루트의 `gradlew`, `gradlew.bat`과 함께 |
| **`python-build`** | Python 패키지 빌드·릴리스 스크립트 | `build_site.py`, `copy_wheels.py`, `generate_ingestion_docker.py`, `generate_release_scripts.py`, `version_updater.py` |
| **`scripts`** | 저장소 유틸 스크립트 | `dev/`, `cleanup-zh-tw-spacing.py`, `fix-zh-tw-glossary.py` |
| **`docs`** | 사용자 문서 원본(Markdown) | `architecture/`, `quickstart.md`, `features/`, `api/`, `authentication/`, `authorization/`, `actions/`, `lineage/`, `modeling/`, `deploy/`, `what-is-datahub/` 등 |
| **`docs-website`** | Docusaurus 문서 사이트 | `docusaurus.config.js`, `sidebars.js`, `src/`, `static/`, `graphql/`, `genJsonSchema/`, `sphinx/`, `standards/` |
| **`e2e-test`** | E2E 테스트 | `ui/`(Playwright), `perf/` |
| **`smoke-test`** | pytest 기반 스모크 테스트 | `smart_testing/`, `run-quickstart.sh`, `env/`, `test_resources/`, 샤딩 스크립트(`shard_pack.py`) |
| **`perf-test`** | Locust 성능 테스트 | `locustfiles/`, `authz-perf/`, `locust.conf` |
| **`mock-entity-registry`** | 테스트용 목(mock) 엔티티 레지스트리 | Gradle 모듈 |
| **`test-models`** | 테스트용 모델 | Gradle 모듈 |
| **`wiring-coverage`** | 의존성 와이어링(wiring) 커버리지 검증 | Gradle 모듈 |
| **`vendor`** | 벤더링한 포크 | `rest-li-fork`, `avroutil1-helper-all-fork` |
| **`.github`** | GitHub 설정·CI | 조회 시점 `workflows/`에 워크플로 파일 **58개** |
| **`.agent-skills`** | AI 에이전트 스킬 | `test-review/` |
| **`.claude`**, **`.cursor`** | AI 코딩 도구용 설정 디렉터리 | 루트에 `AGENTS.md`(32,688 bytes), `CLAUDE.md`(11 bytes) |

## 3. 루트 파일 (26개)

| 구분 | 파일 |
| --- | --- |
| Gradle 빌드 | `settings.gradle`, `build.gradle`, `gradle.properties`, `repositories.gradle`, `gradlew`, `gradlew.bat`, `lombok.config` |
| 문서·거버넌스 | `README.md`, `AGENTS.md`, `CLAUDE.md`, `CODEOWNERS`, `ADOPTERS.md`, `SECURITY.md`, `LICENSE`(Apache-2.0), `NOTICE` |
| 린트·보안·CI 설정 | `.pre-commit-config.yaml`, `.betterleaks.toml`(시크릿 스캔 설정), `trivy.yaml`(Trivy 취약점 스캔 설정), `.aikido`(스캔 제외 경로 설정), `.jscpd.json`(중복 코드 검사 설정) |
| 개발환경·배포 도구 | `mise.toml`, `depot.json`, `vercel.json`, `.dockerignore`, `.gitattributes`, `.gitignore` |

## 4. 검증된 수치 요약

2026-12-28 KST, 커밋 `0c7f5fc` 기준으로 GitHub API·파일 직접 집계한 값입니다.

| 항목 | 값 | 근거 |
| --- | --- | --- |
| 루트 디렉터리 / 파일 | 45 / 26 | `GET /contents` |
| `entity-registry.yml` 등록 엔티티 | 75개 | `metadata-models/src/main/resources/entity-registry.yml` 집계 |
| `entity-registry.yml` aspect 목록 항목 | 667항목(고유 이름 204개) | 같은 파일 집계 |
| `metadata-ingestion` 소스 패키지 디렉터리 | 90개 | `metadata-ingestion/src/datahub/ingestion/source` 하위 디렉터리 수 |
| `metadata-service` 하위 디렉터리 | 25개 | `metadata-service/` 조회 |
| `metadata-integration/java` 하위 디렉터리 | 10개 | `metadata-integration/java/` 조회 |
| `metadata-ingestion-modules` 하위 모듈 | 4개 | airflow·dagster·gx·prefect |
| `metadata-jobs` 하위 모듈 | 6개 | common·mce-consumer(-job)·mae-consumer(-job)·pe-consumer |
| `metadata-events` 하위 모듈 | 4개 | mxe-avro·mxe-registration·mxe-schemas·mxe-utils-avro |
| `packages` 하위 패키지 | 2개 | datahub-ai-service·datahub-core-mcp-tools |
| `.github/workflows` 파일 | 58개 | `.github/workflows` 조회 |
| 루트 `AGENTS.md` 크기 | 32,688 bytes | 루트 조회 |

> GitHub의 디렉터리 구성은 커밋이 쌓이며 바뀔 수 있습니다. 위 수치는 기준 커밋 시점의 스냅샷으로 읽어 주세요.

## 5. 참고 자료

- 루트 디렉터리 조회: <https://github.com/datahub-project/datahub/tree/master>
- `metadata-ingestion`: <https://github.com/datahub-project/datahub/tree/master/metadata-ingestion>
- `metadata-models` 엔티티 레지스트리: <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/resources/entity-registry.yml>
- `metadata-service`: <https://github.com/datahub-project/datahub/tree/master/metadata-service>
- `metadata-jobs`: <https://github.com/datahub-project/datahub/blob/master/metadata-jobs/README.md>
- `datahub-graphql-core`: <https://github.com/datahub-project/datahub/blob/master/datahub-graphql-core/README.md>
- `datahub-frontend`: <https://github.com/datahub-project/datahub/blob/master/datahub-frontend/README.md>
- `datahub-web-react`: <https://github.com/datahub-project/datahub/blob/master/datahub-web-react/README.md>
- `datahub-actions`: <https://github.com/datahub-project/datahub/blob/master/datahub-actions/README.md>
- `datahub-agent-context`: <https://github.com/datahub-project/datahub/blob/master/datahub-agent-context/README.md>
- `packages/datahub-ai-service`: <https://github.com/datahub-project/datahub/blob/master/packages/datahub-ai-service/README.md>
- `packages/datahub-core-mcp-tools`: <https://github.com/datahub-project/datahub/blob/master/packages/datahub-core-mcp-tools/README.md>
- `docker`: <https://github.com/datahub-project/datahub/tree/master/docker>
- `datahub-kubernetes` 안내: <https://github.com/datahub-project/datahub/blob/master/datahub-kubernetes/README.md>
- `env`: <https://github.com/datahub-project/datahub/blob/master/env/README.md>
