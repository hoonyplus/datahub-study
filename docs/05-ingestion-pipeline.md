# 05. 수집 파이프라인 — metadata-ingestion

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 `v1.10.0` (2026-12-11), 조회 2026-12-30 KST.
> **근거**: `metadata-ingestion/` 소스와 README·`recipe_overview.md`·`source_overview.md`·`sink_overview.md`, `metadata-ingestion-modules/*/README.md`, `metadata-integration/java/*`, [`docs/architecture/metadata-ingestion.md`](https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-ingestion.md).
> 디렉터리 개수는 기준 커밋의 `git/trees?recursive=1` 조회 결과(전체 28,954개 항목)에서 직접 센 값입니다.

## 1. 한눈에

수집기(`metadata-ingestion`)는 **"이삿짐 포장팀"** 입니다.

1. **소스(Source)** — Snowflake·dbt·Looker·Airflow 같은 외부 시스템에 가서 메타데이터를 **캐냅니다**.
2. **변환기(Transformer)** — DataHub 공통 타입으로 **정리·보강합니다**(태그 붙이기, 소유자 붙이기 등).
3. **싱크(Sink)** — Kafka 또는 GMS REST 창구로 **실어 보냅니다**.

이 한 번의 작업을 정의하는 YAML 파일이 **레시피(recipe)** 이고, `datahub ingest -c recipe.yml` 한 줄로 실행합니다. 딱 **소스 하나 + 싱크 하나**가 한 레시피입니다.

그 외에 두 갈래가 더 있습니다.

- **오케스트레이터 플러그인**(Airflow·Dagster·Great Expectations·Prefect): DAG·작업 실행 기록·리니지를 **자동으로** DataHub에 쏩니다.
- **Spark 리니지 에이전트**(Java): Spark 잡이 SQL을 실행할 때 나오는 이벤트를 **실시간으로 듣고** 테이블·컬럼 단위 리니지를 만듭니다.

| 숫자 | 값 | 비고 |
| --- | ---: | --- |
| `ingestion/source` 바로 아래 소스 디렉터리 | **90개** | `abs`·`airbyte`·`dbt`·`looker`·`snowflake`·`tableau`·`kafka` … |
| 싱크 구현 파일 | **7개** | `datahub_rest`, `datahub_kafka`, `datahub_lite`, `datahub_pg_queue`, `file`, `console`, `blackhole` (+ 등록·`__init__`) |
| 변환기 파일 | **31개** | 이름 있는 변환기 **27개** + 베이스·레지스트리 |
| 워크유닛 프로세서 | **15개** | 검증·자동 상태·자동 리니지 등 |
| 오케스트레이터 플러그인 | **4개** | Airflow, Dagster, GX, Prefect |
| 예제 레시피 | **54개** | `metadata-ingestion/examples/recipes/` |

## 2. 모듈 지도

```mermaid
flowchart LR
    SRC[외부 시스템<br/>DB·BI·오케스트레이터] -->|pull| MI[metadata-ingestion<br/>Python · datahub ingest]
    ORC[Airflow · Dagster · GX · Prefect] --> PLG[metadata-ingestion-modules<br/>플러그인 4종]
    SPARK[Spark 잡] --> SLA[acryl-spark-lineage<br/>Java 에이전트]
    OL[OpenLineage 이벤트] --> OLC[openlineage-converter]
    PLG --> MI
    MI -->|datahub-rest :8080| GMS[GMS]
    MI -->|datahub-kafka| K[[Kafka MCP]]
    MI -->|datahub-lite| LITE[gms-lite / 로컬]
    SLA --> GMS
    OLC --> GMS
    SCH[ingestion-scheduler<br/>Java] --> MI
    UI[UI Ingestion] --> SCH
```

| 모듈 | 언어·형태 | 역할 |
| --- | --- | --- |
| **`metadata-ingestion`** | Python / Gradle, PyPI `acryl-datahub` | 수집 프레임워크 본체 + CLI(`datahub`). README가 "50+ ready-made connectors", 루트 README가 "150+ integrations"로 표현 |
| **`metadata-ingestion-modules`** | Python 4개 | `airflow-plugin`, `dagster-plugin`, `gx-plugin`, `prefect-plugin` |
| **`metadata-integration/java`** | Java / Gradle | `acryl-spark-lineage`, `openlineage-converter`, `datahub-client`, `datahub-event`, `datahub-protobuf`, `datahub-protobuf-example`, `datahub-schematron`, `custom-plugin-lib`, `docs`, `examples` (10개 디렉터리) |
| **`ingestion-scheduler`** | Java | `IngestionScheduler.java` — 예약 수집 실행. `:metadata-models`, `:metadata-io`, `:metadata-service:restli-client` 등에 의존 |
| **`contrib`** | — | 메인라인 전 커뮤니티 기여 incubator |

## 3. 레시피(YAML)

### 3.1 가장 작은 레시피

```yaml
# recipe.dhub.yaml
source:
  type: mysql
  config:
    host_port: localhost:3306
    username: root
    password: ${MYSQL_PASSWORD}   # 환경변수에서 읽기
```

```bash
pip install --upgrade 'acryl-datahub[mysql]'   # 커넥터는 따로 설치
datahub ingest -c recipe.dhub.yaml
```

- **`source`만 적으면 유효**합니다. 싱크를 생략하면 `datahub init`이 기억한 주소의 **`datahub-rest`** 로 보냅니다(0.8.33.2부터 기본 싱크는 `datahub-rest`).
- 레시피는 **정확히 소스 하나 + 싱크 하나**입니다. 여러 시스템은 레시피를 여러 개 만들고 각자 `pipeline_name`을 줍니다.
- 모르는 최상위 필드는 무시하지 않고 **거부**합니다(오타로 조용히 넘어가지 않게).

### 3.2 최상위 필드

| 필드 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `source` | **예** | — | 읽어올 시스템과 커넥터 설정(`type` + `config`) |
| `sink` | 아니오 | `datahub-rest` | 적재 대상 |
| `transformers` | 아니오 | `[]` | 싱크 전에 순서대로 적용 |
| `pipeline_name` | 아니오 | 없음 | 반복 작업의 고정 식별자. **소스 설정마다 고유해야 함** |
| `datahub_api` | 아니오 | 싱크 설정에서 유도 | DataHub에서 **읽을** 때 쓰는 연결 |
| `run_id` | 아니오 | 실행마다 자동 | 한 번의 실행 식별자 |
| `reporting` | 아니오 | `[]` | 실행 텔레메트리 전송 |
| `failure_log` | 아니오 | 꺼짐 | 거부된 레코드를 로컬 파일로 |
| `recording` | 아니오 | 꺼짐 | 실행 기록 후 재생(베타) |

### 3.3 소스(Source)

- 소스는 "메타데이터를 캐내는 데이터 시스템"입니다. 상태 표시가 있습니다: **GA**(수집 팀 유지, 프로덕션 광범위) / **Beta**(제한된 도입) / **Alpha**(실험적, 커뮤니티·필드 팀 유지).
- 소스 디렉터리 90개에 들어 있는 이름(예시): `bigquery_v2`, `snowflake`, `redshift`, `dbt`, `looker`, `tableau`, `powerbi`, `quicksight`, `metabase`, `sigma`, `airflow`, `kafka`, `kafka_connect`, `iceberg`, `delta_lake`, `unity`, `sac`(SAP Analytics Cloud), `s3`, `gcs`, `aws`, `github_documents`, `gitlab_documents`, `google_drive`, `notion`, `confluence`, `slack`, `powerbi_report_server`, `pinecone`, `langfuse`, `sqlmesh`, `hightouch`, `fivetran`, `airbyte`, `montecarlo` …
- 인증·비밀값은 환경변수(`${VAR}`)로 두는 것이 문서의 기본 예시입니다. 비밀 해석 규칙은 [`docs/secret-resolution.md`](https://github.com/datahub-project/datahub/blob/master/docs/secret-resolution.md) 참고.

### 3.4 싱크(Sink)

| `type` | 하는 일 | 언제 |
| --- | --- | --- |
| `datahub-rest` | HTTP로 GMS에 기록. **기본값** | 거의 항상(DataHub Cloud 포함) |
| `datahub-kafka` | 불변 이벤트를 Kafka에 발행 | GMS를 막지 않아야 하는 대용량 수집 |
| `file` | 이벤트를 로컬 JSON 파일로 | DataHub에 안 쓰고 결과를 확인할 때 |
| `console` | 표준출력 | 빠른 디버깅 |
| `datahub_lite`, `datahub_pg_queue`, `blackhole` | gms-lite/Postgres 큐로 적재, 버리기 | 코드에 구현된 나머지 싱크 |

`datahub-rest` 주요 설정: `server`(필수), `token`(PAT, 인증 켜져 있을 때 필수), `timeout_sec`, `retry_max_times`, `max_threads`(기본 15), `ca_certificate_path`, `disable_ssl_verification`.

### 3.5 변환기(Transformer)

`transformers[].type` + `config` 목록으로 적고 **적은 순서대로** 실행합니다. 코드에 있는 이름 있는 변환기 27개를 기능별로 묶으면:

| 목적 | 변환기 |
| --- | --- |
| 태그·용어집 | `add_dataset_tags`, `add_dataset_terms`, `add_dataset_schema_tags`, `add_dataset_schema_terms`, `add_dataset_terms`, `tags_to_terms`, `tags_to_structured_properties`, `extract_dataset_tags`, `add_domain` |
| 소유자 | `add_dataset_ownership`, `add_ownership`, `extract_ownership_from_tags`, `remove_dataset_ownership`, `pattern_cleanup_ownership` |
| 도메인·데이터 제품 | `dataset_domain`, `dataset_domain_based_on_tags`, `add_dataset_dataproduct`, `dataset_dataproduct_based_on_tags` |
| 브라우즈 경로·속성 | `add_dataset_browse_path`, `set_browse_path`, `add_dataset_properties`, `set_attribution`, `mark_dataset_status`, `replace_external_url`, `rewrite_upstream_urns` |
| 일반 | `generic_aspect_transformer`, `auto_helper_transformer`, `pattern_cleanup_dataset_usage_user` |

### 3.6 `pipeline_name`과 상태 저장(stateful ingestion)

- 상태 저장(이전 실행에서 본 엔티티 목록 기록 → 없어진 엔티티 소프트 삭제 등)은 `pipeline_name`에 묶입니다. 체크포인트 URN은
  `urn:li:dataJob:(urn:li:dataFlow:(datahub,<pipeline_name>,PROD),<job_id>)` (대개 `<platform>_stale_entity_removal`).
- 그래서 **두 레시피가 같은 `pipeline_name`을 쓰면** 서로의 체크포인트를 덮어써 마지막에 돌지 않은 쪽이 본 엔티티를 삭제하려 듭니다. 안전장치 `stateful_ingestion.fail_safe_threshold`(기본 **75.0**)가 `(1 - overlap / previous entity count) × 100`로 계산해 그 이상이면 삭제를 막습니다.
- `pipeline_name`이 없으면 상태 저장·스테일 삭제·중복 실행 제거가 꺼집니다. `stateful_ingestion` 블록을 아예 안 쓰고 `pipeline_name`이 있으면 자동으로 켜집니다.
- 각 실행은 `systemMetadata.pipelineName`으로 표시되어 **어느 레시피가 쓴 메타데이터인지** 추적할 수 있습니다.

## 4. 실행 흐름

```mermaid
sequenceDiagram
    participant CLI as datahub ingest -c recipe.yml
    participant SRC as Source 커넥터
    participant TR as Transformer 체인
    participant WP as WorkUnitProcessor
    participant SINK as Sink (rest·kafka·file…)
    participant GMS as GMS / Kafka

    CLI->>SRC: 설정으로 커넥터 생성
    SRC->>TR: WorkUnit(메타데이터 묶음) 스트림
    TR->>WP: 변환된 WorkUnit
    WP->>WP: 검증·자동 보강(상태·브라우즈 경로·소유자·리니지 등)
    WP->>SINK: 최종 WorkUnit
    SINK->>GMS: MCP(제안) HTTP / Kafka 발행
    SINK-->>CLI: 실행 리포트(reporting)
```

- **추출(extractor)**: `ingestion/extractor/`에 `extractor_registry`, `mce_extractor`, `json_ref_patch`, `schema_util` 등.
- **워크유닛 프로세서 15개** (`ingestion/workunit_processors/`): `auto_status_aspect`(상태 aspect 자동), `auto_browse_path_v2`, `auto_incremental_lineage`, `auto_incremental_ownership`, `auto_incremental_properties`, `auto_materialize_referenced_tags_terms`, `auto_patch_last_modified`, `auto_resolve_lineage_urns`, `auto_stale_entity_removal`, `auto_workunits_reporter`, `auto_lowercase_urns`, `ensure_aspect_size`, `validate_input_fields`, `validate_duplicate_schema_field_paths`, `validate_empty_schema_field_paths`.
- **UI 실행**: README의 "UI Ingestion" — UI **Data Sources → Create Source**에서 설정·실행. GMS 환경값 `UI_INGESTION_ENABLED=true`(로컬 기본).
- **예약 실행**: UI에서 만든 수집 소스는 `ingestion-scheduler`·`IngestionSchedulerHook`이 예약합니다.

## 5. 오케스트레이터·품질 플러그인 4종

| 플러그인 | 배포판 | 무엇을 하나 | 핵심 설정 |
| --- | --- | --- | --- |
| **Airflow** | `acryl-datahub-airflow-plugin` | DAG 구조·태스크 입출력·실행 이력을 자동 수집, SQL 연산자에서 **데이터셋·컬럼 수준 리니지** 추출, Airflow OpenLineage 추출기를 DataHub SQL 파서로 보강 | `airflow.cfg [datahub] enabled=True, conn_id=datahub_rest_default`. 옵션 `enable_extractors`(기본 True), `patch_sql_parser`(True), `enable_multi_statement_sql_parsing`(False) |
| **Dagster** | `acryl-datahub-dagster-plugin` | 자산(asset) 리니지·잡 실행 상태를 센서로 전송 | `DatahubDagsterSourceConfig(datahub_client_config, dagster_url)` → `make_datahub_sensor(...)` → `Definitions(sensors=[...])` |
| **Great Expectations** | `acryl-datahub-gx-plugin` | GX Checkpoint 결과를 **어설션(데이터 품질)** 으로 전송 | GX 0.17/0.18: `datahub_gx_plugin.action.DataHubValidationAction`, GX 1.x: `datahub_gx_plugin.action_v1.DataHubValidationAction` |
| **Prefect** | `prefect-datahub` | 플로우·태스크 메타데이터와 데이터셋 리니지 전송 | `DatahubEmitter(datahub_rest_url, env).save("my-datahub")`, 태스크에서 `add_task(inputs=..., outputs=...)`, 끝에 **`emitter.emit_flow()` 필수** |

- **Airflow 버전**: 3.0+ 정식 지원. 2.x는 `acryl-datahub-airflow-plugin <= 1.6.0` 사용.
- 네 플러그인 모두 self-hosted·Cloud 어느 쪽에도 붙습니다.

## 6. Spark 리니지와 OpenLineage

### 6.1 Spark 리니지 에이전트(`metadata-integration/java/acryl-spark-lineage`)

- README 첫 문장: "Spark 애플리케이션·잡 이벤트를 듣고 실시간으로 메타데이터를 DataHub로 밀어내는 **가벼운 Java 에이전트**".
- `spark.extraListeners = datahub.spark.DatahubSparkListener`로 붙이고, 애플리케이션 시작/종료·**SQLExecution 시작/종료** 이벤트를 받아 파이프라인(`DataFlow`)과 태스크(`DataJob`), 읽고 쓴 데이터셋 리니지를 만듭니다.
- 설치 예:

```text
spark.jars.packages     io.acryl:acryl-spark-lineage_2.12:0.2.18   # Scala 2.13은 _2.13
spark.extraListeners    datahub.spark.DatahubSparkListener
spark.datahub.rest.server http://localhost:8080
spark.datahub.rest.token  <PAT>   # 인증을 켰을 때
```

- Scala **2.12/2.13** 별 jar가 따로 있고, jar 버전은 DataHub 릴리스 버전을 따라갑니다(README: `acryl-spark-lineage_2.12:1.7.0.10`은 `v1.7.0.10`의 에이전트).
- 문서에 다룬 환경: `spark-submit`, **Amazon EMR**, **Databricks**, 노트북, 독립 Java 애플리케이션. **컬럼 수준 리니지와 변환 유형**, HDFS 기반 URN 설정, 크로스 플랫폼 `connections`도 지원합니다.

### 6.2 OpenLineage 변환기와 기타 Java 라이브러리

| 모듈 | 역할 |
| --- | --- |
| `openlineage-converter` | 임의의 OpenLineage 이벤트를 DataHub aspect로 변환. README: Spark·Airflow·Trino 이벤트로만 시험됨 |
| `datahub-client` | Java REST/Kafka 클라이언트 |
| `datahub-event` | 이벤트 모델 |
| `datahub-protobuf`, `datahub-schematron`, `custom-plugin-lib` | 프로토부프 분류·스키마트론 검증·커스텀 플러그인 |

## 7. SDK와 CLI

README의 최소 Python SDK 예:

```python
from datahub.sdk import DataHubClient, Dataset

client = DataHubClient.from_env()
dataset = Dataset(platform="snowflake", name="mydb.schema.table")
dataset.set_description("My table description")
dataset.set_owners(["urn:li:corpuser:jane"])
client.entities.upsert(dataset)
```

| 용도 | 명령 |
| --- | --- |
| 초기 연결 | `datahub init` |
| 수집 실행 | `datahub ingest -c recipe.yml` |
| 검색 | `datahub search "my table"` / `--filter platform=snowflake` |
| GraphQL | `datahub graphql --list-operations` / `--query "{ me { corpUser { urn } } }"` |
| 조회·삭제·이력 | `datahub get --urn <urn>`, `datahub delete --urn <urn>`, `datahub timeline --urn <urn>` |

- CLI 모듈 목록(일부): `ingest_cli`, `recipe_cli`, `search_cli`, `graphql_cli`, `timeline_cli`, `get_cli`, `delete_cli`, `docker_cli` …
- 수집기 보안 규칙은 [`docs/metadata-ingestion-security.md`](https://github.com/datahub-project/datahub/blob/master/docs/metadata-ingestion-security.md)에 따로 정리되어 있습니다.

## 8. 참고 자료

| 자료 | 링크 |
| --- | --- |
| 수집 아키텍처 | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-ingestion.md> |
| metadata-ingestion README | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/README.md> |
| 레시피 개요 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/recipe_overview.md> |
| 소스 개요 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/source_overview.md> |
| 싱크 개요 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/sink_overview.md> |
| CLI 수집 가이드 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/cli-ingestion.md> |
| 라이브러리로 사용 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/as-a-library.md> |
| 커스텀 소스 만들기 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/adding-source.md> |
| Airflow 플러그인 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion-modules/airflow-plugin/README.md> |
| Dagster 플러그인 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion-modules/dagster-plugin/README.md> |
| GX 플러그인 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion-modules/gx-plugin/README.md> |
| Prefect 플러그인 | <https://github.com/datahub-project/datahub/blob/master/metadata-ingestion-modules/prefect-plugin/README.md> |
| Spark 리니지 | <https://github.com/datahub-project/datahub/blob/master/metadata-integration/java/acryl-spark-lineage/README.md> |
| OpenLineage 변환기 | <https://github.com/datahub-project/datahub/blob/master/metadata-integration/java/openlineage-converter/README.md> |
| 수집 보안 | <https://github.com/datahub-project/datahub/blob/master/docs/metadata-ingestion-security.md> |
