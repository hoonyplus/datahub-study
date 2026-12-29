# 06. 이벤트와 비동기 처리 — MCP/MCL과 컨슈머 잡

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 `v1.10.0` (2026-12-11), 조회 2026-12-30 KST.
> **근거**: `metadata-events/`(Avro 스키마·토픽 상수), `metadata-jobs/`(소비자 잡) 소스와 README, `metadata-dao-impl/kafka-producer/KafkaEventProducer.java`, [`docs/advanced/mcp-mcl.md`](https://github.com/datahub-project/datahub/blob/master/docs/advanced/mcp-mcl.md), [`docs/how/kafka-config.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/kafka-config.md), [`docs/pgqueue-design.md`](https://github.com/datahub-project/datahub/blob/master/docs/pgqueue-design.md).

## 1. 한눈에

DataHub의 메타데이터 변경은 **우체국**처럼 흘러갑니다.

1. 수집기가 "이 dataset의 설명을 이렇게 바꾸고 싶다"는 **제안서 = MCP(Metadata Change Proposal)** 를 냅니다. 우체통(Kafka)에 넣거나 GMS 창구에 직접 냅니다.
2. GMS가 심사·저장을 마치면 **"바뀌었다"는 증명서 = MCL(Metadata Change Log)** 를 Kafka에 발행합니다.
3. **배달부 `mae-consumer-job`** 이 MCL을 받아 **검색 인덱스와 그래프 인덱스**를 고쳐 씁니다.
4. 같은 집(**엔티티 URN**)의 우편은 **같은 줄(key)** 로 보내져, 한 집의 변경은 **한 스레드에서 순서대로** 처리됩니다.

| 이름 | 뜻 | 누가 만들고 누가 받나 |
| --- | --- | --- |
| **MCP** | Metadata Change **Proposal** — "바꿔 주세요" (aspect 1개) | 수집기·SDK·GMS API → `mce-consumer-job` → GMS `/ingest` |
| **MCL** | Metadata Change **Log** — "실제로 커밋됐습니다" | GMS → `mae-consumer-job` → 검색·그래프 인덱스, Actions, 커스텀 소비자 |
| **FailedMCP** | 실패한 제안 | `mce-consumer-job` → `FailedMetadataChangeProposal_v1` |
| **PlatformEvent(PE)** | 상위 수준의 뜻 있는 사건(예: `entityChangeEvent`) | GMS/MAE hook → `pe-consumer` → 훅 실행 |
| (옛 이름) MCE / MAE | Metadata Change Event / Metadata Audit Event | v0.8.7 이전 모델. 토픽 이름이 아직 남아 있음(일부 deprecated) |

| 숫자 | 값 |
| --- | ---: |
| `metadata-events` 하위 모듈 | **4개** (`mxe-avro`, `mxe-registration`, `mxe-schemas`, `mxe-utils-avro`) |
| `metadata-events` 안 Avro 스키마 파일 | **11개** (`MetadataChangeProposal.avsc`, `MetadataChangeLog.avsc` …) |
| `metadata-jobs` 하위 모듈 | **6개** (`common`, `mce-consumer`, `mce-consumer-job`, `mae-consumer`, `mae-consumer-job`, `pe-consumer`) |
| MCL 처리 훅(`MetadataChangeLogHook` 구현) | **8개** (아래 5.2절) |
| MCP 소비자 기본 컨슈머 그룹 | `generic-mce-consumer-job-client` |
| PE 소비자 기본 컨슈머 그룹 | `generic-platform-event-job-client` |

## 2. 한 장 그림

```mermaid
sequenceDiagram
    participant P as 수집기 · SDK
    participant MCP as Kafka<br/>MetadataChangeProposal_v1
    participant MCE as mce-consumer-job
    participant GMS as GMS
    participant MCL as Kafka<br/>MetadataChangeLog_Versioned_v1<br/>_Timeseries_v1
    participant MAE as mae-consumer-job
    participant IDX as 검색·그래프 인덱스
    participant PE as Kafka<br/>PlatformEvent_v1
    participant PEC as pe-consumer

    P->>MCP: MCP 발행 (key = entityUrn)
    MCP->>MCE: 소비
    MCE->>GMS: 적재 (내장이면 직접 호출)
    GMS-->>MCE: 실패 시 FailedMetadataChangeProposal_v1
    GMS->>MCL: 커밋 성공 → MCL (key = entityUrn)
    MCL->>MAE: 소비 (URN별 순서 보장)
    MAE->>IDX: UpdateIndicesHook 등
    MAE->>PE: PlatformEventGeneratorHook (entityChangeEvent 등)
    PE->>PEC: 소비 → PlatformEventHook
```

## 3. `metadata-events` — 스키마와 토픽

### 3.1 모듈 구성

| 모듈 | 내용 |
| --- | --- |
| `mxe-avro` | Avro 생성 산출물 |
| `mxe-registration` | 토픽 이름·컨슈머 그룹 상수: `Topics`, `TopicConvention`, `TopicConventionImpl`, `ConsumerGroups`, `Configs` |
| `mxe-schemas` | 스키마(빌드 산출) |
| `mxe-utils-avro` | `EventUtils`, `EventSchemaConstants`, `EventSchemaData`, `SchemaConfigLoader` + `resources/v1/avro/com/linkedin/mxe/*.avsc` |

### 3.2 Avro 스키마 11개 (`mxe-utils-avro/src/main/resources/v1/avro/com/linkedin/mxe/`)

| 파일 | 크기 | 설명 |
| --- | ---: | --- |
| [`MetadataChangeProposal.avsc`](https://github.com/datahub-project/datahub/blob/master/metadata-events/mxe-utils-avro/src/main/resources/v1/avro/com/linkedin/mxe/MetadataChangeProposal.avsc) | 7.8KB | MCP — "커밋되면 MCL이, 아니면 FailedMCP가 나온다" |
| [`MetadataChangeLog.avsc`](https://github.com/datahub-project/datahub/blob/master/metadata-events/mxe-utils-avro/src/main/resources/v1/avro/com/linkedin/mxe/MetadataChangeLog.avsc) | 9.7KB | MCL = MCP + 이전 값 |
| `FailedMetadataChangeProposal.avsc` | 8.9KB | 실패한 MCP |
| `MetadataChangeEvent.avsc` | 251KB | (구) MCE — 스냅샷 전체 |
| `MetadataAuditEvent.avsc` | 253KB | (구) MAE |
| `FailedMetadataChangeEvent.avsc` | 276KB | (구) 실패 MCE |
| `PlatformEvent.avsc` | 1.3KB | `header.timestampMillis`, `name`, `payload{value, contentType}` |
| `PlatformEventHeader.avsc`, `GenericAspect.avsc`, `GenericPayload.avsc`, `SystemMetadata.avsc` | — | 공통 조각 |

### 3.3 스키마 버전표(`schema-config.yaml`)

`mxe-utils-avro/src/main/resources/schema-config.yaml`이 각 이벤트 스키마의 버전과 ordinal id를 정의합니다. `compatibility`는 PlatformEvent만 `BACKWARD`, 나머지는 `NONE`(버전 간 파괴적 변경 허용).

| 스키마 | 버전 → ordinal id(요약) |
| --- | --- |
| MetadataChangeProposal | 1 `METADATA_CHANGE_PROPOSAL_V1` · 2 `…_V1_FIX` · 3 `METADATA_CHANGE_PROPOSAL`(aspectCreated 추가) |
| FailedMetadataChangeProposal | 1 · 2(호환) · 3 |
| MetadataChangeLog | 1 `METADATA_CHANGE_LOG_V1` · 2 `…_TIMESERIES_V1` · 3 `…_V1_FIX` · 4 … · 5 `METADATA_CHANGE_LOG` · 6 `METADATA_CHANGE_LOG_TIMESERIES` |
| MetadataChangeEvent | 1 · 2(호환) · 3 |
| PlatformEvent | 1 `PLATFORM_EVENT` |

### 3.4 토픽 카탈로그(`Topics.java`)

| 토픽 | 용도 | 비고 |
| --- | --- | --- |
| `MetadataChangeProposal_v1` | MCP | 수집기 → MCE 소비자 |
| `FailedMetadataChangeProposal_v1` | 실패한 MCP | MCE 소비자가 생산 |
| `MetadataChangeLog_Versioned_v1` | **버전 있는** aspect의 MCL | 기본 보존 **7일** |
| `MetadataChangeLog_Timeseries_v1` | 시계열 aspect의 MCL | 원본 장부가 없어 **90일** 보존, 이 토픽 재생으로 백업 |
| `PlatformEvent_v1` | 플랫폼 이벤트 | `entityChangeEvent`, `relationshipChangeEvent` 등 |
| `DataHubUsageEvent_v1` | UI 사용 이벤트 | 사용 분석 |
| `MetadataChangeEvent_v4`, `MetadataAuditEvent_v4`, `FailedMetadataChangeEvent_v4` | 옛 MCE/MAE | **deprecated** |
| `MetadataGraphEvent_v4`, `MetadataSearchEvent_v4` | (구) 그래프·검색 이벤트 | — |

- `TopicConventionImpl`은 **토픽 이름을 바꿀 수 있게** 해 둡니다. 기본 이름은 위이고, 엔티티·aspect별 `%EVENT%_%ENTITY%_%ASPECT%_v%VERSION%` 패턴(예: `MetadataAuditEvent_CorpUser_CorpUserInfo_v2`)도 상수로 남아 있습니다. 환경변수는 `METADATA_CHANGE_PROPOSAL_TOPIC_NAME`, `FAILED_METADATA_CHANGE_PROPOSAL_TOPIC_NAME`, `METADATA_CHANGE_LOG_VERSIONED_TOPIC_NAME`, `METADATA_CHANGE_LOG_TIMESERIES_TOPIC_NAME`, `PLATFORM_EVENT_TOPIC_NAME`, `DATAHUB_USAGE_EVENT_NAME` 등입니다.
- 토픽 자동 생성: `DATAHUB_PRECREATE_TOPICS` 기본 true(DataHub가 토픽을 만듦), `DATAHUB_AUTO_INCREASE_PARTITIONS` 기본 false(파티션은 **늘릴 수만** 있음 — Kafka 제약).

## 4. MCP/MCL 스키마

### 4.1 공통 필드(`MetadataChangeProposal.avsc`)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `auditHeader` | KafkaAuditHeader | Kafka 감사 헤더. 스키마 주석: "open source에서는 쓰지 않음" |
| `entityType` | string | 쓸 엔티티의 종류 (예: `dataset`) |
| `entityUrn` | string(Urn) | 쓸 엔티티의 URN. `entityUrn`·`entityKeyAspect` 중 **정확히 하나** |
| `entityKeyAspect` | GenericAspect | 키 구조로 식별(문서상 아직 미지원) |
| `changeType` | enum | `UPSERT`(없으면 넣고 있으면 갱신), `CREATE`(없을 때만), `CREATE_ENTITY`(엔티티가 없을 때만), `UPDATE`(문서: 아직 미지원), `DELETE`, `PATCH`(전체 교체 대신 부분 패치), `RESTATE`(인덱스 재생성 때 다시 반영) |
| `aspectName` | string | aspect 이름. 비우면 엔티티 전체에 대한 요청(CREATE/UPSERT/DELETE에만 유효) |
| `aspect` | GenericAspect `{value: bytes, contentType: string}` | 새 aspect 값. 공식 지원 contentType은 `application/json` |
| `systemMetadata` | SystemMetadata | `lastObserved`, `runId`, `lastRunId`, `pipelineName`, `registryName`, `registryVersion`, `properties`, `version` |
| `headers` | map[string,string] | HTTP 헤더처럼 조건부 쓰기에 사용 예: `If-Version-Match` — 기대한 `version`과 실제 `version`이 다르면 쓰기 실패(없던 aspect면 `-1`) |

### 4.2 MCL = MCP + 이전 값

`MetadataChangeLog`는 MCP의 모든 필드에 아래를 더합니다.

| 추가 필드 | 뜻 |
| --- | --- |
| `previousAspectValue` | 바뀌기 전 aspect 값 |
| `previousSystemMetadata` | 바뀌기 전 시스템 메타데이터 |
| `created` (`AuditStamp`: `time`, `actor`, `impersonator`, `message`) | 누가 언제 바꿨는지 |

- **aspect 하나가 쓰기의 최소 단위**입니다(2020년 v0.8.7에서 MCE/MAE의 "여러 aspect 목록"을 대신함).
- 대신 이벤트 본문의 aspect는 `GenericAspect` 안에 JSON 문자열로 들어 있어 **이중 역직렬화**가 필요하고, 스키마 검증은 GMS가 맡습니다.
- **조건부 쓰기**: `If-Version-Match` 헤더로 낙관적 동시성 제어.

## 5. 소비자 잡(`metadata-jobs`)

### 5.1 세 잡 비교

| 잡 | 소비 토픽 | 하는 일 | 컨슈머 그룹 기본값 | 헬스 |
| --- | --- | --- | --- | --- |
| **`mce-consumer-job`** | `MetadataChangeProposal_v1` (+ deprecated `MetadataChangeEvent_v4`) | MCP를 GMS에 적재. 실패 시 `FailedMetadataChangeProposal_v1` 생산 | `generic-mce-consumer-job-client` (`METADATA_CHANGE_PROPOSAL_KAFKA_CONSUMER_GROUP_ID`) | `:9090/actuator/health` |
| **`mae-consumer-job`** | `MetadataChangeLog_Versioned_v1`, `MetadataChangeLog_Timeseries_v1` | MCL을 검색·그래프 인덱스 등 **2차 색인**에 반영. 훅 실행 | `KAFKA_CONSUMER_GROUP_ID` | `:9091/actuator/health` |
| **`pe-consumer`** | `PlatformEvent_v1` | 플랫폼 이벤트 훅 실행 | `generic-platform-event-job-client` (`PLATFORM_EVENT_KAFKA_CONSUMER_GROUP_ID`) | — |

- 셋 다 **GMS 안에서 내장으로** 돌 수도(quickstart 기본), **별도 컨테이너로** 돌 수도 있습니다. 환경변수 `MAE_CONSUMER_ENABLED`, `MCE_CONSUMER_ENABLED`, `PE_CONSUMER_ENABLED`.
- **이름 이야기**: `mce-consumer-job`의 "Metadata Change Event"는 옛 이름에서 온 것입니다. 지금은 MCP를 MCE로 받치던 시절의 이름을 그대로 씁니다(README).
- **단독 모드(MCE)**: 병렬 처리가 `CPU 코어 수 + 1`로 정해집니다(동시 Kafka 컨슈머 수, 내장 Rest.li 스레드, SQL 연결 최대치). 다만 **처리량 상한은 소스 토픽의 파티션 수**라서, 파티션보다 많은 코어나 컨슈머를 줘도 빨라지지 않습니다.
- **배치 모드**: `MCL_CONSUMER_BATCH_ENABLED=true`(로컬 기본), `MCP_CONSUMER_BATCH_ENABLED` → `MCLBatchKafkaListener`·`BatchMetadataChangeProposalsProcessor`.
- **CDC 모드**: `mce-consumer`에 `CDCKafkaListener`, `CDCProcessor`(문서 [`docs/how/configure-cdc.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/configure-cdc.md)).

### 5.2 `mae-consumer`의 MCL 훅(`.../kafka/hook/`)

| 훅 | 하는 일 |
| --- | --- |
| `UpdateIndicesHook` | 검색·그래프 인덱스 갱신(핵심) |
| `PlatformEventGeneratorHook` | MCL을 보고 PlatformEvent(예: `entityChangeEvent`)를 만들어 `PlatformEvent_v1`에 발행 |
| `SiblingAssociationHook` | 같은 실제 자산을 가리키는 엔티티끼리 "형제" 연결 |
| `FormAssignmentHook` | 폼(거버넌스 양식) 자동 배정 |
| `IncidentsSummaryHook` | 인시던트 요약 갱신 |
| `AssertionRunSummaryHook` | 어설션 실행 요약 |
| `IngestionSchedulerHook` | 예약 수집 실행 |
| `IngestionSourceRunEventHook` | 수집 소스 실행 이벤트 |

- 훅은 `MetadataChangeLogHook`(=`EventHook<MetadataChangeLog>`) **"at most once"** 의미론입니다(같은 메시지로 다시 불리지 않음).
- 사용 이벤트(`DataHubUsageEvent_v1`)는 별도 경로입니다: `DataHubUsageEventHook`(인터페이스) · `DataHubUsageEventsProcessor` · `DataHubUsageEventTransformer` · `ElasticsearchDataHubUsageEventIndexer`가 `datahub_usage_event` 인덱스로 적재합니다.
- 훅마다 **컨슈머 그룹 접미사**로 병렬화·우선순위를 줄 수 있습니다: `UPDATE_INDICES_CONSUMER_GROUP_SUFFIX`, `SIBLINGS_HOOK_CONSUMER_GROUP_SUFFIX`, `INGESTION_SCHEDULER_HOOK_CONSUMER_GROUP_SUFFIX`, `INCIDENTS_HOOK_CONSUMER_GROUP_SUFFIX`, `ECE_CONSUMER_GROUP_SUFFIX`(기본 빈 값 — 모두 같은 그룹).
- 데이터를 "불러오는" 하이드레이터: `ChartHydrator`, `CorpUserHydrator`, `DashboardHydrator`, `DataFlowHydrator`, `DataJobHydrator`, `DatasetHydrator`, `EntityHydrator`.
- **PE 훅**(`pe-consumer`): `BusinessAttributeUpdateHook`, `PlatformEventHook`. `PlatformEventProcessor`가 `isEnabled()`인 훅만 모아 실행합니다.

### 5.3 공통 계층과 pgQueue

- `metadata-jobs/common`은 **Kafka와 pgQueue를 같은 봉투(`InboundMetadataEnvelope`)로 감싸** 컨슈머 코드가 전송 방식을 몰라도 되게 합니다: `AbstractKafkaListener`, `GenericKafkaListener`, `PgQueuePollWorker`, `PgQueuePollerSource`, `InboundContextResolver`, `ConsumerPauseSupport`.
- **pgQueue**(PostgreSQL 네이티브 메시징): `DATAHUB_MESSAGING_TRANSPORT=pgqueue` + `DATAHUB_PGQUEUE_ENABLED=true`로 켭니다. Kafka와 Schema Registry를 Postgres가 대신하지만 **같은 Avro 스키마·토픽 이름 규칙·컨슈머 그룹**을 씁니다. 트레이드오프: 처리량이 Postgres IOPS·연결 풀에 묶여 "수천 건/초 수준"까지, 고처리량 토픽은 보존이 짧아 재생이 안 될 수 있음. `quickstart-postgres` 프로필이 이 모드로 돕니다(09 문서).
- 이벤트 생산 쪽 구현: `metadata-io/event/{EventProducer, GenericProducer, PgQueueEventProducer, PgQueueGenericProducer}`, `metadata-dao-impl/kafka-producer/{KafkaEventProducer, GenericProducerImpl, KafkaUsageEventPublisher, KafkaHealthChecker}`.

## 6. URN 키와 순서 보장

- **생산자**: [`KafkaEventProducer.java`](https://github.com/datahub-project/datahub/blob/master/metadata-dao-impl/kafka-producer/src/main/java/com/linkedin/metadata/dao/producer/KafkaEventProducer.java)가
  - MCP: `new ProducerRecord<>(topic, urn.toString(), record)`
  - MCL: `new ProducerRecord<>(topic, urn.toString(), record)`
  - PlatformEvent: 키가 없으면 `name`을 키로
  로 보냅니다. 즉 **키 = 엔티티 URN**.
- **효과**: Kafka는 같은 키를 같은 파티션에 넣고, 같은 파티션은 **한 컨슈머 스레드**가 순서대로 처리합니다. 문서(`metadata-serving.md`): "MCLs are keyed by the entity URN — meaning all MAEs for a particular entity will be processed sequentially by a single thread."
- **동시성 설정**: `KAFKA_LISTENER_CONCURRENCY` 기본 **1**, `KAFKA_CONSUMER_MCP_AUTO_OFFSET_RESET`·`..._MCL_AUTO_OFFSET_RESET` 기본 `earliest`, `..._PE_AUTO_OFFSET_RESET` 기본 `latest`. 생산자 기본값: `KAFKA_PRODUCER_COMPRESSION_TYPE=snappy`, `KAFKA_PRODUCER_MAX_REQUEST_SIZE=5,242,880`(5MB), 재시도 3·전송 타임아웃 30,000ms.
- **중복 변경은 MCL이 되지 않음**: GMS가 같은 값이라고 판단하면 MCL을 내지 않습니다(metadata-serving.md).
- **실패 시**: MCE 소비자가 실패한 MCP를 `FailedMetadataChangeProposal_v1`에 남깁니다. GMS의 async 적재(`async=true`)는 접수 전 검증만 동기로 하고, **나중 소비 단계 실패는 이 Failed 토픽에만 남아 원 호출자에게 전달되지 않습니다**(`docs/api/datahub-apis.md`).

## 7. 이벤트의 소비자들

| 소비자 | 무엇을 받나 | 방식 |
| --- | --- | --- |
| `mae-consumer-job` | `MetadataChangeLog_Versioned_v1`, `..._Timeseries_v1` | 검색·그래프 색인, 훅 |
| `pe-consumer` | `PlatformEvent_v1` | 플랫폼 이벤트 훅 |
| **DataHub Actions** | `EntityChangeEvent_v1`, `MetadataChangeLogEvent_v1`(Kafka source) | Source → Filter → Transformer → Action. `enable_mcl_pre_deserialization_filter: true`로 MCL을 **역직렬화 전에** 버릴 수 있음(08 문서) |
| 외부 시스템·커스텀 소비자 | MCL은 "공개 API" | 예: PII 필드가 생긴 순간 그 데이터셋을 잠그는 접근제어 집행기 |
| `RestoreIndices`(datahub-upgrade) | 생산자 역할 | 원본 DB의 최신 aspect를 `RESTATE` MCL로 재생해 인덱스를 복구(07 문서) |

- `EntityChangeEvent_v1`은 `entityUrn`, `entityType`, `category`(TAG·GLOSSARY_TERM·DOMAIN·LIFECYCLE …), `operation`(ADD·REMOVE·MODIFY), `modifier`, `parameters`, `auditStamp{actor, time}`로 이루어집니다.
- `MetadataChangeLogEvent_v1`은 aspect 원본 모델을 그대로 노출하는 **저수준** 이벤트라서 "구조가 더 자주 바뀔 수 있으니, 가능하면 상위의 Entity Change Event를 쓰라"고 문서는 안내합니다.

## 8. 참고 자료

| 자료 | 링크 |
| --- | --- |
| MCP·MCL 사건 문서 | <https://github.com/datahub-project/datahub/blob/master/docs/advanced/mcp-mcl.md> |
| 이벤트 개요(MXE) | <https://github.com/datahub-project/datahub/blob/master/docs/what/mxe.md> |
| Kafka 설정·토픽 이름 | <https://github.com/datahub-project/datahub/blob/master/docs/how/kafka-config.md> |
| pgQueue 설계 | <https://github.com/datahub-project/datahub/blob/master/docs/pgqueue-design.md> |
| 토픽 상수 | <https://github.com/datahub-project/datahub/blob/master/metadata-events/mxe-registration/src/main/java/com/linkedin/mxe/Topics.java> |
| MCP 스키마(Avro) | <https://github.com/datahub-project/datahub/blob/master/metadata-events/mxe-utils-avro/src/main/resources/v1/avro/com/linkedin/mxe/MetadataChangeProposal.avsc> |
| MCL 스키마(Avro) | <https://github.com/datahub-project/datahub/blob/master/metadata-events/mxe-utils-avro/src/main/resources/v1/avro/com/linkedin/mxe/MetadataChangeLog.avsc> |
| Kafka 생산자(URN 키) | <https://github.com/datahub-project/datahub/blob/master/metadata-dao-impl/kafka-producer/src/main/java/com/linkedin/metadata/dao/producer/KafkaEventProducer.java> |
| mce-consumer-job README | <https://github.com/datahub-project/datahub/blob/master/metadata-jobs/mce-consumer-job/README.md> |
| mae-consumer-job README | <https://github.com/datahub-project/datahub/blob/master/metadata-jobs/mae-consumer-job/README.md> |
| metadata-jobs README | <https://github.com/datahub-project/datahub/blob/master/metadata-jobs/README.md> |
| Serving Tier(순서 보장 설명) | <https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-serving.md> |
| Entity Change Event | <https://github.com/datahub-project/datahub/blob/master/docs/actions/events/entity-change-event.md> |
| MCL Event(Actions 문서) | <https://github.com/datahub-project/datahub/blob/master/docs/actions/events/metadata-change-log-event.md> |
