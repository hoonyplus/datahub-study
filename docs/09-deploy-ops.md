# 09. 배포와 운영 — Docker · Helm · datahub-upgrade

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 `v1.10.0` (2026-12-11), 조회 2026-12-30 KST.
> **근거**: `docker/`(Dockerfile·Compose 프로필·quickstart), `env/`(환경변수 파일), `metadata-service/gms-lite/README.md`, `datahub-upgrade/` 소스, [`docs/quickstart.md`](https://github.com/datahub-project/datahub/blob/master/docs/quickstart.md), [`docs/deploy/kubernetes.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/kubernetes.md), [`docs/deploy/environment-vars.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/environment-vars.md), `docker/datahub-upgrade/README.md`, `docs/authentication/*`, Helm 차트 저장소 [`acryldata/datahub-helm`](https://github.com/acryldata/datahub-helm).

## 1. 한눈에

DataHub는 부품이 많아서 **"세트 메뉴"** 로 묶어 배포합니다.

| 세트 | 무엇 | 누구에게 |
| --- | --- | --- |
| **Docker Compose** (`docker/profiles`, `datahub docker quickstart`) | MySQL·Kafka·OpenSearch·GMS·프론트·Actions 등 8개 서비스를 한 번에 | 노트북 체험·개발·CI. 문서 기준 시험 구성 **2 CPU / 8GB RAM / 2GB 스왑 / 13GB 디스크** |
| **Kubernetes Helm** (`acryldata/datahub-helm`, **별도 저장소**) | 같은 부품을 K8s 차트로. Minikube는 **7GB 이상 RAM** 필요 | 공유 운영 환경 |
| **gms-lite** (Docker 없음) | `war`를 로컬에서 돌리는 실행기. JDK 25 + Python 3.10+, **내장 OpenSearch** | Docker·Kafka·DB 없이 가볍게 로컬 실행 |

- 설정은 대부분 **환경변수**이고, 그 기본값은 `env/` 폴더의 `.env` 파일들에 **계층 순서**로 들어 있습니다(4장).
- 버전을 올릴 때는 `datahub-upgrade` 컨테이너가 **`SystemUpdate`**(스키마·색인 설정·기본 데이터) → 필요하면 **`RestoreIndices`**(재색인) 같은 작업을 실행합니다(6장).
- **인증은 quickstart에서 꺼져 있습니다**(`METADATA_SERVICE_AUTH_ENABLED: 'false'`). 공유 배포에서는 켜고 서명 키·솔트를 직접 정합니다(7장).

## 2. 리포지토리 배치(`docker/` · `env/`)

```mermaid
flowchart LR
    subgraph DOCKER[docker/]
        DF[Dockerfile 12개<br/>gms · frontend · mae/mce-consumer · actions ·<br/>ai-service · ingestion · upgrade · postgres ...]
        PR[profiles/ 29개 항목<br/>Compose 프로필]
        QS[quickstart/<br/>docker-compose.quickstart-profile.yml]
        DS[데이터스토어<br/>mysql · postgres · mariadb · cassandra ·<br/>elasticsearch · neo4j · broker · schema-registry]
        MON[monitoring/<br/>Prometheus 설정]
    end
    subgraph ENV[env/]
        C[common/gms.env]
        SH[docker/shared/<br/>datastore · indexing · neo4j · search]
        SV[docker/&lt;service&gt;.env]
        VR[docker/variants/<br/>postgres · cassandra · neo4j · localstack · debug · onnx]
        DFREE[docker-free/]
    end
    ENV --> DOCKER
```

- **Dockerfile 12개**: `datahub-gms`, `datahub-frontend`, `datahub-mae-consumer`, `datahub-mce-consumer`, `datahub-actions`, `datahub-ai-service`, `datahub-ingestion`, `datahub-ingestion-base`(+`smoke.Dockerfile`), `datahub-upgrade`, `postgres`, `examples/Dockerfile.bundled`. ONNX 변형용 `datahub-gms-onnx`·`datahub-upgrade-onnx`는 Gradle 빌드로 이미지를 만듭니다.
- **Compose 파일 17개**: `docker/profiles/docker-compose.{gms,frontend,actions,ai,prerequisites,ollama,onnx-override,zdu-test-override}.yml`, `docker/quickstart/docker-compose.quickstart-profile.yml`, 각 데이터스토어용(`mysql`, `mariadb`, `cassandra`), `monitoring`, `airflow`, `ingestion` 등.
- `docker/datahub-upgrade/datahub-upgrade.sh` — 업그레이드 작업 실행 스크립트. `docker/datahub-ingestion/` — 수집 전용 이미지.

## 3. Docker Compose와 quickstart

### 3.1 프로필(`docker/profiles/README.md`)

- 전제: **docker compose >= 2.24** (`env_file` 목록의 optional 항목 사용).
- 실행: `cd docker/profiles && docker compose --profile <name> up`, 또는 Gradle `./gradlew quickstart`(=`quickstart` 프로필), `./gradlew quickstartDebug`, 정리 `./gradlew quickstartNuke`.
- 빠른 프로필은 `quickstart` 태그 이미지(마스터 스모크 테스트 뒤 함께 갱신)를 쓰고, `DATAHUB_VERSION=v0.12.1`처럼 안정 릴리스 태그로 바꿀 수 있습니다.

| 프로필 | 구성 |
| --- | --- |
| `quickstart` | **MySQL + OpenSearch(현재 기본 3.x) + Kafka + GMS(내장 소비자) + 프론트 + Actions + SystemUpdate** |
| `quickstart-consumers` | 위와 같되 **MAE·MCE를 별도 컨테이너**로 |
| `quickstart-postgres` | MySQL 대신 **Postgres**, Kafka 대신 **pgQueue**(`DATAHUB_MESSAGING_TRANSPORT=pgqueue`). OpenSearch는 그대로 |
| `quickstart-opensearch2` | OpenSearch **2.19.3** 고정(볼륨 `osdata`) |
| `quickstart-opensearch3` | OpenSearch **3.7.0** 고정(볼륨 `os3data`, `ELASTICSEARCH_SHIM_ENGINE_TYPE=OPENSEARCH_3`, 스키마 필드 doc-id 해싱) |
| `quickstart-cassandra` | Cassandra + **Neo4j** |
| `quickstart-storage` | 데이터스토어만(앱은 로컬에서 실행) |
| `quickstart-frontend`, `quickstart-backend` | UI만 / 백엔드만 |
| 개발용 | `debug`, `debug-consumers`, `debug-neo4j`, `debug-elasticsearch`, `debug-opensearch2`, `debug-opensearch3`, `debug-backend-aws`(Localstack) |

> **기본 검색 엔진**: 버전 없는 `quickstart*`·`debug*`(제외: `debug-elasticsearch`, `-opensearch2/3` 변형)는 "현재 기본" OpenSearch — 기준 커밋 시점 **3.7.0**(`opensearchproject/opensearch:3.7.0`, 볼륨 `os3data`). 2.x Lucene 인덱스는 3.x에서 읽히지 않아 볼륨이 다릅니다.

### 3.2 `quickstart` Compose의 서비스(8개)

`docker/quickstart/docker-compose.quickstart-profile.yml`의 `quickstart` 프로필 서비스:

| 서비스 | 이미지 | 포트(호스트) |
| --- | --- | --- |
| `mysql` | `mysql:8.2` | 3306 |
| `opensearch` | `opensearchproject/opensearch:${DATAHUB_SEARCH_TAG:-3.7.0}` | 9200 |
| `kafka-broker` | `confluentinc/cp-kafka:8.2.2` | 9092 |
| `system-update-quickstart` | `acryldata/datahub-upgrade:${DATAHUB_VERSION}` | — (한 번 돌고 끝) |
| `datahub-gms-quickstart` | `acryldata/datahub-gms:${DATAHUB_VERSION}` | `${DATAHUB_MAPPED_GMS_PORT:-8080}` → 8080, 4319 |
| `frontend-quickstart` | `acryldata/datahub-frontend-react:${DATAHUB_VERSION}` | `${DATAHUB_MAPPED_FRONTEND_PORT:-9002}` → 9002 |
| `datahub-actions-quickstart` | `acryldata/datahub-actions:${DATAHUB_VERSION}-slim` | — |
| `datahub-ai-service-quickstart` | `acryldata/datahub-ai-service:${DATAHUB_AI_VERSION:-…}` | `127.0.0.1:${DATAHUB_MAPPED_AI_PORT:-9005}` → 9005 |

- **기동 순서**(`depends_on`): `system-update-quickstart` 성공 → GMS healthy → frontend·actions. GMS에서는 소비자를 내장으로 켭니다(`MAE_CONSUMER_ENABLED=true`, `MCE_CONSUMER_ENABLED=true`, `PE_CONSUMER_ENABLED=true`, 배치 `MCL_CONSUMER_BATCH_ENABLED=true`, `MCP_CONSUMER_BATCH_ENABLED=true`).
- **스키마 레지스트리**는 GMS 내장(`SCHEMA_REGISTRY_TYPE=INTERNAL`, `KAFKA_SCHEMAREGISTRY_URL=http://datahub-gms:8080/schema-registry/api/`).
- **MCP**는 프론트엔드의 `/mcp`가 `datahub-ai-service:9005`로 프록시(`DATAHUB_AI_SERVICE_URL`).

### 3.3 `datahub docker quickstart` CLI

- 전제: Docker + Docker Compose v2, **Python 3.10+**. Docker 엔진에 **2 CPU·8GB RAM·2GB 스왑·13GB 디스크** 할당을 문서가 "시험·확인된 구성"으로 적습니다(루트 README도 8GB RAM).
- 설치: `pip install acryl-datahub`(macOS는 `brew install datahub-project/tap/datahub`).
- 실행: `datahub docker quickstart` → Compose 파일을 `~/.datahub/quickstart`에 내려받아 띄웁니다. UI **<http://localhost:9002>**(`datahub` / `datahub`).
- 샘플 데이터: `datahub docker ingest-sample-data`(README) / `datahub datapack load showcase-ecommerce`(quickstart 문서 안내).
- 그 밖에: `--restore-indices`(인덱스 비우고 복구), `datahub docker nuke`(전체 삭제).
- **버전·검색 엔진**: `--version` 없이 실행하면 master Compose + `v1.10.0` 이미지, OpenSearch 3.7(`os3data`). 기존 2.x 설치(볼륨 `osdata`)는 CLI가 2.x에 고정해 줍니다. 직접 고정하려면 `DATAHUB_SEARCH_TAG=2.19.3`, `DATAHUB_SEARCH_VOLUME=osdata`, `ELASTICSEARCH_INDEX_DOC_IDS_SCHEMA_FIELD_HASH_ID_ENABLED=false`.
- **인증 꺼짐**이 quickstart 기본값입니다(위험하니 공유 배포에는 쓰지 말라고 README가 명시).

### 3.4 모니터링

- `docker/monitoring/`: `docker-compose.monitoring.yml`(Prometheus 설정 `prometheus.yaml`), `docker-compose.consumers.monitoring.yml`, `client-prometheus-config.yaml`.
- 문서 [`docs/advanced/monitoring.md`](https://github.com/datahub-project/datahub/blob/master/docs/advanced/monitoring.md).
- 상태 확인 경로: GMS `/health`, `/health/live`, `/health/detailed`, `/check/ready`; 소비자 actuator `/actuator/health`(MCE `:9090`, MAE `:9091`); AI 서비스 `/health`, `/metrics`.

## 4. 환경변수 파일(`env/`)과 우선순위

`env/README.md`가 정의하는 계층입니다. Docker 스택 서비스 이름은 `gms`, `system-update`, `mae-consumer`, `mce-consumer`, `frontend`, `actions`, `ai-service`.

| 계층 | 내용 |
| --- | --- |
| `common/` | 모든 스택·잡에서 같은 값. Docker에서는 **GMS만** 읽음: `common/gms.env`(예: `MCL_CONSUMER_BATCH_ENABLED=true`, `VIEW_AUTHORIZATION_ENABLED=false`, `DATAHUB_BASE_PATH=/`, `ZDU_STAGE_*`) |
| `docker/shared/` | 여러 서비스가 공유하는 그룹 파일: `datastore.env`(MySQL·스키마 레지스트리·OpenSearch·ES 그래프), `search.env`(`ELASTICSEARCH_HOST=search`, `:9200`), `indexing.env`, `neo4j.env` |
| `docker/<service>.env` | 서비스별 기본값. 예 `docker/gms.env`: `METADATA_SERVICE_AUTH_ENABLED=${METADATA_SERVICE_AUTH_ENABLED:-true}`, `KAFKA_BOOTSTRAP_SERVER=broker:29092`, `ENTITY_REGISTRY_CONFIG_PATH=…/entity-registry.yml` |
| `docker/variants/<name>/` | 데이터스토어(`postgres`, `cassandra`), 그래프(`neo4j`), 클라우드(`localstack`), `debug`, `onnx` 변형. 예 `postgres/shared.env`: `DATAHUB_PGQUEUE_ENABLED=true` |
| `docker-free/` | Docker 없는 스택 값(H2, pgqueue, 내장 OpenSearch, 포트) |
| 잡 레이어 | `smoke-test/env/`, `smoke-test/env/gen-ai/`, `smoke-test/env/zdu/`, `e2e-test/ui/playwright/env/`, Spark 스모크용 `metadata-integration/java/acryl-spark-lineage/spark-smoke-test/env/` |

**한 서비스의 값 결정 순서(낮음 → 높음)**: ① 런처 자체 환경 ② 계층 순서대로 `env/common`(GMS만) → `env/docker-free` → 확장 → `--job` 폴더(`all.env` → 서비스 파일 → `local/` 또는 `ci/`) ③ `--env-file` 임시 파일 ④ 셸(파일이 `KEY=${KEY:-default}`로 쓴 키만).

- 계층 파일은 **모두 선택 사항**입니다. `--job playwright`는 `smoke-test/env` 다음에 `e2e-test/ui/playwright/env`를 겹쳐 적용합니다.
- **실제 기본값 예**(`docker/shared/datastore.env`): `EBEAN_DATASOURCE_HOST=mysql:3306`, `SCHEMA_REGISTRY_TYPE=INTERNAL`, `KAFKA_SCHEMAREGISTRY_URL=http://schema-registry:8081`, `ELASTICSEARCH_IMPLEMENTATION=opensearch`, `ELASTICSEARCH_INDEX_DOC_IDS_SCHEMA_FIELD_HASH_ID_ENABLED=true`, `GRAPH_SERVICE_IMPL=elasticsearch`.
- `docker/shared/indexing.env`: 로컬 스택은 `ELASTICSEARCH_INDEX_BUILDER_SETTINGS_REINDEX=true`, `..._MAPPINGS_REINDEX=true`, 시계열 refresh 3초(이미지 기본은 60초; 문서 주석).
- **`docs/deploy/environment-vars.md`**(345KB)**가 환경변수 기준표**입니다. 예: `METADATA_SERVICE_AUTH_ENABLED`(GMS 기본 `true`), `GRAPH_SERVICE_IMPL`(`elasticsearch`), `KAFKA_LISTENER_CONCURRENCY`(`1`), `KAFKA_PRODUCER_COMPRESSION_TYPE`(`snappy`), `SEARCH_SERVICE_BATCH_SIZE`(`100`), `SEARCH_SERVICE_LIMIT_RESULTS_MAX`(`10000`), `INDEX_PREFIX`(빈 값), `ELASTICSEARCH_INDEX_BUILDER_MAPPINGS_REINDEX`(`false`).
- **주의**: 같은 변수라도 어디서 읽느냐가 다릅니다. 예 `METADATA_SERVICE_AUTH_ENABLED`는 기준표에 GMS 기본 `true`·프론트엔드 기본 `false`로 따로 적혀 있고, quickstart Compose는 GMS에도 `false`를 넣습니다.

## 5. gms-lite — Docker 없는 로컬 스택

`metadata-service/gms-lite/README.md`:

- 요구: **Python 3.10+, POSIX(Linux/macOS), JDK 25**. Python은 표준 라이브러리만 사용.
- 실행: `python3 metadata-service/gms-lite/bin/gms-lite-stack.py` (또는 `scripts/dev/datahub-dev.sh start --local`). `--skip-build`, `--heap 1g`(GMS·업그레이드 힙 상한) 등 옵션.
- 동작: GMS·업그레이드 jar와 **내장 OpenSearch** `installDist`를 빌드 → 공유 OpenSearch 노드 확보 → 새 인스턴스마다 `datahub-upgrade.jar -u SystemUpdate` → `-u RestoreIndices`를 **직렬로** 실행 → GMS 기동. 준비 완료 조건은 HTTP 헬스(인증이 켜져 있으면 부트스트랩 사용자의 정책까지).
- **내장 OpenSearch**: 메이저 버전별로 JVM 하나, **기본 힙 4GB**(빌드 시 `EMBEDDED_OPENSEARCH_HEAP`). 버전 `2.19.1.0`(2.x)·`3.7.0.0`(3.x), 기본값은 루트 `gradle.properties`의 `embeddedOpenSearchDefault=3`. `--opensearch 2|3`로 선택. 데이터는 `~/.datahub/local/opensearch-<major>/`.
- `env/docker-free/`의 값들(H2, pgqueue, 내장 OpenSearch, 포트)을 읽습니다.

## 6. Kubernetes Helm(별도 저장소)

`docs/deploy/kubernetes.md`와 `datahub-kubernetes/README.md`:

- 차트는 **`acryldata/datahub-helm`** 저장소에 있습니다(2021-07 이전). 차트 2종: `charts/datahub`(본체: GMS·MAE Consumer·MCE Consumer(선택)·Frontend 서브차트)와 `charts/prerequisites`(Elasticsearch, 선택적 Neo4j, MySQL, Kafka).
- 전제: K8s 클러스터(EKS·GKE·AKS 또는 Minikube — **7GB 이상 RAM**), `kubectl`, **Helm 3**.
- 설치:

```bash
helm repo add datahub https://helm.datahubproject.io/
helm install prerequisites datahub/datahub-prerequisites
helm install datahub datahub/datahub
```

- **그래프**: 기본 prerequisites 차트는 Neo4j를 포함합니다. Neo4j를 빼려면 `prerequisites/values.yaml`의 `neo4j.enabled=false`, `datahub/values.yaml`의 `graph_service_impl`을 `elasticsearch`로.
- **업그레이드·초기화**: Helm 차트는 **system-update 잡(`datahub-system-update`)을 pre-install hook**으로 돌려 DB·색인 설정을 합니다. 독립 잡 `elasticsearchSetupJob`·`mysqlSetupJob`은 기본 비활성(`false`), SQL·색인 셋업은 `datahubSystemUpdate.sql.setup.enabled`, `datahubSystemUpdate.elasticsearch.setup.enabled`(기본 true)로 제어.
- `values.yaml`은 `metadata_service_authentication`의 서명 키·솔트를 **자동 생성**합니다(직접 값 지정도 가능).
- 클라우드별 안내 문서: `docs/deploy/{aws,azure,gcp,confluent-cloud}.md`. 렌더링된 매니페스트로 배포할 때의 순서는 `docs/deploy/rendered-manifest-upgrade.md`(SystemUpdateBlocking → 롤아웃 → SystemUpdateNonBlocking).

## 7. `datahub-upgrade` 작업

`docker/datahub-upgrade/README.md`. `-u <작업>`으로 고르고, `-a key=value`로 인자를 넘깁니다. 필수 환경변수: `EBEAN_DATASOURCE_*`, `KAFKA_BOOTSTRAP_SERVER`, `KAFKA_SCHEMAREGISTRY_URL`, `ELASTICSEARCH_HOST`·`PORT`, (Neo4j면) `NEO4J_*`, `DATAHUB_GMS_HOST`·`PORT`, `DATAHUB_MAE_CONSUMER_HOST`·`PORT`.

| 작업 | 하는 일 |
| --- | --- |
| **`SystemUpdate`** | 버전이 오를 때마다 실행. 색인 설정·기본 설정 적재·백필 등. **다른 컨테이너보다 먼저**(Helm pre-install hook / Compose `depends_on`) |
| `SystemUpdateBlocking` / `SystemUpdateNonBlocking` | SystemUpdate의 차단/비차단 부분집합(매니페스트 배포 파이프라인용) |
| **`RestoreIndices`** | 원본 DB의 최신 aspect를 `RESTATE` MCL로 재생해 검색·그래프 인덱스 복구(07 문서) |
| **`LoadIndices`** | DB → 검색 인덱스 직접 벌크 적재(07 문서) |
| **`RestoreBackup`** | parquet 백업에서 **SQL 문서 저장소만** 복구. 인덱스는 이어서 `RestoreIndices` 필요. `BACKUP_READER=LOCAL_PARQUET`, `BACKUP_FILE_PATH` |
| **`EvaluateTests`** | 메타데이터 테스트 일괄 실행(하루 1회 CronJob 권장) |
| (레거시) `NoCodeDataMigration`, `NoCodeDataMigrationCleanup` | v1.0.0 이상에서는 무관 |

- `datahub-upgrade` 코드 구성: `conditions/`(SystemUpdateCondition, LoadIndicesCondition, SqlSetupCondition …), `config/`(33개 설정), `system/`(152개 파일 — SystemUpdate 단계·백필), `sqlsetup/`, `restoreindices/`, `loadindices/`, `restorebackup/`, `cleanup/`, `kubernetes/`(스케일 다운), `common/`, `ingestion/`, `removeunknownaspects/`.
- 실행 예: `./docker/datahub-upgrade/datahub-upgrade.sh -u RestoreIndices -a clean`, `docker run --env-file <env> acryldata/datahub-upgrade:quickstart -u <Job> -a k=v`.

## 8. 인증·보안 설정 요약

| 항목 | 내용 |
| --- | --- |
| 백엔드 인증 켜기 | GMS `METADATA_SERVICE_AUTH_ENABLED=true` (quickstart Compose는 `false`, `env/docker/gms.env` 도커 기본은 `true`) |
| 토큰 서명 | `DATAHUB_TOKEN_SERVICE_SIGNING_KEY`, `DATAHUB_TOKEN_SERVICE_SALT`(+ `..._ALGORITHM` 기본 `HS256`). v1.5.0부터 기본값 제거 — 직접 지정 권장 |
| 프론트 로그인 | JAAS(`datahub-frontend/conf/jaas.conf`, 기본 `DummyLoginModule`은 아무 아이디/비번 허용), Native, **OIDC SSO(운영 권장)**. 세션 토큰 기본 24시간(`MAX_SESSION_TOKEN_AGE`, `AUTH_SESSION_TTL_HOURS`) |
| PAT | GMS 인증이 켜져 있고 `Generate Personal Access Tokens` 또는 `Manage All Access Tokens` 권한이 있을 때 **Settings > Access Tokens**에서 생성. 만료 기본 PT1H·P1D·P7D·P30D·P90D·P180D·P365D, 무기한은 `ACCESS_TOKEN_ALLOW_NO_EXPIRY=true` |
| 게스트 | 기본 꺼짐. 켜면 지정 사용자 권한으로 익명 허용 |
| 경로 접두사 | `DATAHUB_BASE_PATH`, `DATAHUB_GMS_BASE_PATH` (예 `/datahub`) — [`docs/deploy/BASE_PATH_CONFIGURATION.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/BASE_PATH_CONFIGURATION.md) |
| 속도 제한 | [`docs/deploy/gms-rate-limiting.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/gms-rate-limiting.md), `rate-limit` 모듈 |
| 텔레메트리 | 기본 켜짐(0.8.35부터). `DATAHUB_TELEMETRY_ENABLED=false`(GMS·actions·ai-service·CLI) — [`docs/deploy/telemetry.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/telemetry.md) |

## 9. 참고 자료

| 자료 | 링크 |
| --- | --- |
| Quickstart 가이드 | <https://github.com/datahub-project/datahub/blob/master/docs/quickstart.md> |
| Docker 프로필 README | <https://github.com/datahub-project/datahub/blob/master/docker/profiles/README.md> |
| quickstart Compose | <https://github.com/datahub-project/datahub/blob/master/docker/quickstart/docker-compose.quickstart-profile.yml> |
| env/ README(계층·우선순위) | <https://github.com/datahub-project/datahub/blob/master/env/README.md> |
| 환경변수 기준표 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/environment-vars.md> |
| gms-lite README | <https://github.com/datahub-project/datahub/blob/master/metadata-service/gms-lite/README.md> |
| Kubernetes 배포 가이드 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/kubernetes.md> |
| Helm 차트 저장소 | <https://github.com/acryldata/datahub-helm> |
| datahub-upgrade README | <https://github.com/datahub-project/datahub/blob/master/docker/datahub-upgrade/README.md> |
| Base path 설정 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/BASE_PATH_CONFIGURATION.md> |
| Rate limiting | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/gms-rate-limiting.md> |
| 텔레메트리 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/telemetry.md> |
| 모니터링 | <https://github.com/datahub-project/datahub/blob/master/docs/advanced/monitoring.md> |
| Docker 컨테이너 관계 | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/docker-containers.md> |
| 인증 개요 | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/README.md> |
| PAT | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/personal-access-tokens.md> |
