# 07. 검색·그래프 인덱스 — metadata-io와 재인덱싱

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 `v1.10.0` (2026-12-11), 조회 2026-12-30 KST.
> **근거**: `metadata-io` 소스(검색·그래프 패키지), `metadata-utils/.../IndexConventionImpl.java`, `metadata-service/configuration`의 매핑·분석기 기본값, `datahub-upgrade` 소스, [`docs/how/restore-indices.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/restore-indices.md), [`docs/how/load-indices.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/load-indices.md), [`docs/how/search.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/search.md), [`docs/advanced/parallel-reindexing.md`](https://github.com/datahub-project/datahub/blob/master/docs/advanced/parallel-reindexing.md).

## 1. 한눈에

- **문서 저장소(MySQL/Postgres)가 "원본 장부"** 입니다. 엔티티의 모든 aspect가 여기 있습니다.
- **검색 인덱스**(Elasticsearch/OpenSearch)는 **"책 뒤의 찾아보기 색인"** — 이름·설명으로 빨리 찾고 필터·정렬을 하기 위한 **파생물**입니다.
- **그래프 인덱스**는 **"관계 지도"** — 리니지처럼 A에서 B로 따라가는 질문을 위한 **파생물**입니다. 기본은 Elasticsearch의 `graph_service_v1` 인덱스이고, Neo4j를 고를 수도 있습니다.
- 둘 다 파생물이라 **원본 장부에서 다시 만들 수 있습니다**. 그 도구가 `datahub-upgrade`의 **`RestoreIndices`**(정확성 우선, MCL 재생)와 **`LoadIndices`**(속도 우선, DB에서 바로 벌크 적재)입니다.

| 숫자(기준 커밋, main 비테스트 Java) | 값 |
| --- | ---: |
| `metadata-io` 검색 패키지 Java 파일 | **329개** |
| `metadata-io` 그래프 패키지 Java 파일 | **78개** (그중 `graph/cache` 59개) |
| `search/elasticsearch/query/template` 파일 | **65개** |
| `search/elasticsearch/indexbuilder` 파일 | **25개** (`ESIndexBuilder.java` 한 파일이 187KB) |
| `search/elasticsearch/index/entity/v3` 파일 | **32개** (멀티 엔티티 V3 색인) |
| 검색 엔진 지원 | **Elasticsearch 8.17+**, **OpenSearch 2.x·3.x** (ES 7 미지원, ES 9 비인증) |

## 2. 한 장 그림

```mermaid
flowchart TB
    MCL[[Kafka MCL]] --> MAE[mae-consumer-job]
    MAE --> H[UpdateIndicesHook]
    H --> SS[SearchService<br/>EntitySearchService]
    H --> GS[GraphService]
    SS --> ESB[ESIndexBuilder / ESBulkProcessor]
    GS --> GES[ElasticSearchGraphService<br/>graph_service_v1]
    GS -.선택.-> NEO[Neo4jGraphService]
    ESB --> IDX[(엔티티 색인<br/>datasetindex_v2 · …index_v3)]
    DB[(원본 장부<br/>metadata_aspect_v2)] -->|RestoreIndices: RESTATE MCL 재생| MCL
    DB -->|LoadIndices: 직접 벌크| IDX
    UP[datahub-upgrade<br/>SystemUpdate·RestoreIndices·LoadIndices] --> ESB
```

- **색인 쓰기**: MCL → `UpdateIndicesHook` → `SearchService`/`GraphService` → `ESBulkProcessor`·`ESIndexBuilder` → 색인.
- **색인 읽기**: GraphQL/Rest.li 검색 → `SearchService` → `ElasticSearchService` → 쿼리 템플릿 렌더링 → 색인.

## 3. `metadata-io` 패키지 지도

| 패키지 | 파일 수 | 대표 클래스·역할 |
| --- | ---: | --- |
| `search` | 6 | `SearchService`, `LineageSearchService`, `SemanticSearchService`, `SearchServiceSearchRetriever` |
| `search/elasticsearch` | — | `ElasticSearchService`(본체), `SearchClients`, `SearchWriteAccess` |
| `search/elasticsearch/client/shim` | 7+ | **멀티 클라이언트 심**: `SearchClientShim`, `Es8SearchClientShim`(ES 8.17+), `OpenSearchSearchClientShim`(2.x·3.x) |
| `search/elasticsearch/index` | 11+ | `MappingsBuilder`, `SettingsBuilder`, 엔티티별 v2/v3 매핑(아래 4장) |
| `search/elasticsearch/indexbuilder` | 25 | `ESIndexBuilder`, `ReindexConfig`, `ParallelReindexOrchestrator`, `IncrementalReindexState`, `CircuitBreakerState`, `IndexCostEstimator`, `SearchV3CutoverStamp` |
| `search/elasticsearch/query` | 7+ | 쿼리 빌더. `template`(65개, Mustache 템플릿), `filter`, `request`(v3 12개), `v3/ranking` |
| `search/elasticsearch/update` | 14 | `ESBulkProcessor` — 벌크 색인·갱신 |
| `search/embedding` · `semantic` · `hybrid` | 15 · 3(+profile 12) · 9 | 임베딩·시맨틱 프로필·하이브리드 검색 |
| `search/ranker`, `rescore` | 2 · 2 | 랭킹·재점수 |
| `graph` | 4 | `GraphService`(인터페이스), `SiblingGraphService`, `JavaGraphClient`, `SystemGraphRetriever` |
| `graph/elastic` | 10 | `ElasticSearchGraphService`, `ESGraphQueryDAO`, `ESGraphWriteDAO`, `GraphRelationshipMappingsBuilder`, `GraphQueryPITDAO` |
| `graph/neo4j` | 1 | `Neo4jGraphService` |
| `graph/cache` | 59 | 엔티티 그래프 캐시: `snapshot`(8), `store`(7), `service/rebuild`(4), `invalidation`, `read`, `strategy`, `client`(17), `config`(4). 문서: [`docs/deploy/gms-entity-graph-cache.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/gms-entity-graph-cache.md) |

## 4. 인덱스 이름과 템플릿

### 4.1 인덱스 이름 규칙(`IndexConventionImpl`, `Constants`)

| 인덱스 | 이름 패턴 | 예 |
| --- | --- | --- |
| 엔티티 검색(V2) | `<prefix><entity>index_v2` | `datasetindex_v2` |
| 엔티티 검색(V2 시맨틱) | `<prefix><entity>index_v2_semantic` | |
| 엔티티 검색(V3, 검색 그룹 단위) | `<prefix><searchGroup>index_v3` | 여러 엔티티 타입을 한 인덱스에 |
| 시계열 | `<prefix><entity>_<aspect>` | |
| 그래프 | `graph_service_v1` | `Constants.GRAPH_SERVICE_INDEX` |
| 시스템 메타데이터 | `system_metadata_service_v1` | `Constants.SYSTEM_METADATA_SERVICE_INDEX` |
| 사용 이벤트 | `datahub_usage_event` | `Constants.DATAHUB_USAGE_EVENT_INDEX` |

- 접두사는 `INDEX_PREFIX`(기본 빈 값). 클러스터별로 `ELASTICSEARCH_CLUSTERS_PRIMARY_INDEX_PREFIX`·`..._SECONDARY_INDEX_PREFIX` 오버레이도 있습니다.
- **OpenSearch 3.x는 `_id` 512바이트 제한**이 있어 스키마 필드 문서 id를 해시합니다(`ELASTICSEARCH_INDEX_DOC_IDS_SCHEMA_FIELD_HASH_ID_ENABLED=true`가 로컬 기본, [`env/docker/shared/datastore.env`](https://github.com/datahub-project/datahub/blob/master/env/docker/shared/datastore.env)). 2.x는 끔.

### 4.2 엔티티 인덱스는 "코드로 만드는 템플릿"

기준 커밋에서 **엔티티 인덱스용 정적 템플릿 JSON 파일은 찾지 못했습니다**. 매핑과 설정을 Java 빌더가 만들어 인덱스 생성 시 적용하는 구조입니다.

| 위치 | 내용 |
| --- | --- |
| `search/elasticsearch/index/MappingsBuilder`, `SettingsBuilder`, `Delegating*` | 공통 매핑·설정 빌드 |
| `search/elasticsearch/index/entity/v2/V2MappingsBuilder`, `V2LegacySettingsBuilder` | V2 엔티티 색인 |
| `search/elasticsearch/index/entity/v3/MultiEntityMappingsBuilder`, `MultiEntitySettingsBuilder`, `FieldTypeMapper`, `SearchFieldResolver`, `ConflictResolver`, `StructuredPropertyMappingBuilder` | V3 멀티 엔티티 색인 |
| `metadata-service/configuration/.../search/SearchClusterIndexSettings` | 클러스터별 오버레이: `prefix`, `numShards`, `numReplicas`, `numRetries`, `refreshIntervalSeconds`, `mainTokenizer`, `analyzerConfig`, `mappingConfig` |
| [`search_entity_mapping_config.yaml`](https://github.com/datahub-project/datahub/blob/master/metadata-service/configuration/src/main/resources/search_entity_mapping_config.yaml) | 기본 매핑: `dynamic: false`, `urn` keyword(ignore_above 512), `_entityType`, `_system`(created/modified time·actor), `runId`, `systemCreated`, `systemIndexModified`, `_v3Tombstone` |
| [`search_entity_analyzer_config.yaml`](https://github.com/datahub-project/datahub/blob/master/metadata-service/configuration/src/main/resources/search_entity_analyzer_config.yaml) | 분석기·정규화기. 예: `keyword_normalizer`(trim·lowercase·asciifolding), V3 전문 텍스트 분석기 `v3_text`/`v3_stemmed`(+`_search` 변형: 동의어 `default_syn_graph`, 스톱워드, `stem_override`, `snowball`) |

실제 JSON 템플릿 파일이 있는 것은 **사용 이벤트 인덱스**뿐입니다.

- `metadata-service/restli-servlet-impl/src/main/resources/index/usage-event/`: `index_template.json`(Elasticsearch, `index_patterns: PREFIXdatahub_usage_event*`, `priority: 500`, `settings.index.lifecycle.name: PREFIXdatahub_usage_event_policy`), `aws_es_index_template.json`, `aws_es_index.json`, `policy.json`, `aws_es_ism_policy.json`
- `datahub-upgrade/src/main/resources/index/usage-event/`: `elasticsearch_template.json`, `opensearch_template.json`(rollover alias, `refresh_interval`), `elasticsearch_policy.json`, `opensearch_policy.json`
- 공통 매핑 필드: `@timestamp`, `type`, `timestamp`, `userAgent`, `browserId`, `language`, `appLanguage`.

### 4.3 검색 엔진 클라이언트 심(shim)

- DataHub는 ES 8.17+와 OpenSearch 2.x·3.x를 **하나의 인터페이스 `SearchClientShim`** 으로 다룹니다(`Es8SearchClientShim`, `OpenSearchSearchClientShim`).
- Elasticsearch **7.x 미지원**. ES 9.x는 공식 인증 대상이 아님(8.x 클라이언트로 붙음). OpenSearch 호환 모드(`compatibility.override_main_response_version`, 7.10.2로 보고)도 미지원.
- 환경변수: `ELASTICSEARCH_SHIM_ENABLED=true`, `ELASTICSEARCH_SHIM_ENGINE_TYPE`(`AUTO_DETECT`/`ELASTICSEARCH_8`/`ELASTICSEARCH_9`/`OPENSEARCH_2`/`OPENSEARCH_3`), `ELASTICSEARCH_SHIM_AUTO_DETECT=true`. 읽기/쓰기 연결 풀 분리 옵션 `ELASTICSEARCH_READ_POOL_ENABLED=true`. 상세는 [`docs/how/elasticsearch-search-client-shim.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/elasticsearch-search-client-shim.md).

## 5. 검색 질의 — Search V3 템플릿

- 질의 DSL은 **`searchTemplate` 엔티티**(`urn:li:searchTemplate:<id>`)에 **Mustache JSON 본문**으로 저장됩니다. 기본 제공 템플릿은 `editable: false`(시스템 템플릿)이라 시스템 액터만 수정할 수 있습니다.
- 기본 제공 시드 이름(문서 `docs/how/search.md`): `search`(전문 검색 라우터), `searchLight`, `fulltext`·`fulltext-plain`·`light`(계단식), `list`·`listUrn`, `exact`, `structured`·`structuredExact`, `semantic`·`similarity`, `identity`, `autocomplete`.
- 스위치: `SEARCH_V3_TEMPLATES_ENABLED`(기본 켜짐), `SEARCH_V3_TEMPLATES_ROLLOUT`(`off`/`shadow`/`active`/`percent`). 끄면 Java 쿼리 빌더로 되돌아갑니다.
- 템플릿 쓰기: 그래프·Rest.li의 일반 엔티티 API 또는 GraphQL `createSearchTemplate`·`updateSearchTemplate`·`deleteSearchTemplate`. **UI는 없습니다.**
- 시맨틱/하이브리드 검색: `embedding`·`semantic`·`hybrid` 패키지와 `semantic` 템플릿(`combine: vector`), `fulltext`는 `keywordRerank`. 문서 [`docs/how-to/semantic-search-configuration.md`](https://github.com/datahub-project/datahub/blob/master/docs/how-to/semantic-search-configuration.md).
- 검색 결과 한도: `SEARCH_SERVICE_LIMIT_RESULTS_MAX=10000`, `SEARCH_SERVICE_LIMIT_RESULTS_API_DEFAULT=5000`, 배치 `SEARCH_SERVICE_BATCH_SIZE=100`.
- 인덱스 갱신 주기: `ELASTICSEARCH_INDEX_BUILDER_REFRESH_INTERVAL_SECONDS` 기본 3초(엔티티·그래프·시스템 인덱스), 시계열은 따로 `ELASTICSEARCH_INDEX_REFRESH_INTERVAL_TIMESERIES_SECONDS`(로컬 3초).

## 6. 그래프 인덱스

- **구현 선택**: `GRAPH_SERVICE_IMPL`. 기본 **`elasticsearch`**, `neo4j` 선택 가능(도커 변형 `env/docker/variants/neo4j/`).
- **Elasticsearch 그래프**: `ElasticSearchGraphService`가 `graph_service_v1` 인덱스에 엣지 문서를 쓰고 `ESGraphQueryDAO`·`GraphQueryPITDAO`(point-in-time)·`GraphQueryBaseDAO`로 관계를 질의합니다. `GraphRelationshipMappingsBuilder`가 매핑을 만듭니다.
- **Neo4j 그래프**: `Neo4jGraphService`. 문서 [`docs/what/graph.md`](https://github.com/datahub-project/datahub/blob/master/docs/what/graph.md)는 "모든 엔티티와 관계를 그래프 DB(Neo4j)에 저장"한다는 옛 서술이며, 구현 이전 안내는 [`docs/how/migrating-graph-service-implementation.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/migrating-graph-service-implementation.md).
- **엔티티 그래프 캐시**: `graph/cache`가 그래프 탐색 결과를 스냅샷으로 캐시·재구축합니다(`SnapshotStore`, `rebuild`, `invalidation`). 문서 `docs/deploy/gms-entity-graph-cache.md`.
- 그래프 인덱스는 "현재 상태"만 담아 **버전·이력이 없고**, 원본 aspect에서 언제든 다시 만들 수 있습니다(같은 문서).

## 7. 재인덱싱 — `datahub-upgrade`

### 7.1 `RestoreIndices` — 원본 장부에서 MCL을 **재생**

- 원본 DB(`metadata_aspect_v2`)에서 각 aspect의 **최신 버전**을 읽어 **MCL(`RESTATE`)로 다시 흘려보내** 검색·그래프 인덱스를 다시 만듭니다.
- **Cassandra 미지원**: Cassandra에서는 아무 단계도 돌지 않고(인덱스 삭제도 안 함) 검색·그래프를 그대로 둡니다. ZDU(zero-downtime upgrade)를 Cassandra에서 켜지 말라고 문서는 적습니다.
- 기본은 **오래된(stale) 문서를 지우지 않습니다**. 완전 정합이 필요하면 `-a clean`(인덱스 전체를 비운 뒤 재생, 이때 urn/aspect 필터는 무시됨) 또는 빈 인스턴스로 재인덱싱.

| 인자 | 뜻 |
| --- | --- |
| `batchSize` | 배치 크기, 기본 **1000** |
| `batchDelayMs` | 배치 간 지연, 기본 **250** |
| `numThreads` | 동시 스레드, 기본 1 (`urnBasedPagination`이면 무시) |
| `urnBasedPagination` | OFFSET 대신 URN 기반 페이지(대용량 권장) |
| `lastUrn`, `lastAspect` | URN 페이지 이어하기 |
| `orderByCreatedOn`, `lastCreatedOn` | createdOn, urn, aspect 순 페이지(시간 필터와 함께 최적). 셋을 함께 넘겨야 이어하기 |
| `gePitEpochMs`, `lePitEpochMs` | 시각 필터 |
| `aspectNames`, `urnLike` | aspect 이름 목록, URN LIKE 패턴(예: `urn:li:dataset%`) |
| `clean` | 인덱스 문서를 먼저 전체 삭제 |
| `createDefaultAspects` | 누락 기본 aspect 생성(읽기 전용 복제본이면 끄기) |

```bash
datahub docker quickstart --restore-indices                 # quickstart(자동으로 비우고 복구)
./docker/datahub-upgrade/datahub-upgrade.sh -u RestoreIndices [-a clean]
kubectl create job --from=cronjob/datahub-datahub-restore-indices-job-template datahub-restore-indices-adhoc
```

- **2,000 aspect 이상이면 Kubernetes Job 권장**(타임아웃 없음, GMS 자원 미소모). API(Rest.li·OpenAPI restoreIndices)는 **2,000개 미만의 표적 복구**·응급 복구용 — GMS 한 대에서 실행되어 타임아웃될 수 있음.
- 대상 좁히기: `urnLike=urn:li:dataset:%`(엔티티 타입), `aspectNames=ownership`(aspect), 단일 URN 지정.

### 7.2 `LoadIndices` — DB에서 검색 인덱스로 **직접 벌크**

- `metadata_aspect_v2`을 **Kafka·MCL을 건너뛰고** Elasticsearch/OpenSearch로 바로 스트림합니다. **속도 우선, 정합성 양보**.
- 두 단계: `BuildIndicesStep`(인덱스 생성·설정) → `LoadIndicesStep`(벌크 적재).
- **쓰면 안 되는 경우**(문서의 경고): 동시 수집이 돌 때, MCL 기반 시스템, **Neo4j 그래프 저장소**, 적재 중 실시간 검색이 필요할 때, 실서비스 트래픽. `READ_UNCOMMITTED` 트랜잭션으로 읽으며 refresh interval을 잠시 끕니다. **Elasticsearch 그래프일 때만** 그래프도 갱신됩니다.
- **쓰기 좋은 경우**: 빈 새 배포, 오프라인 마이그레이션, 서비스 없이 독립 실행, DR. 필요한 것은 MySQL/Postgres와 Elasticsearch/OpenSearch뿐(Cassandra 미지원).
- 실행: Gradle `./gradlew runLoadIndices [-PesThreadCount=6]`, 인자 `batchSize`(기본 **10000**), `limit`, `gePitEpochMs`/`lePitEpochMs`, `urnLike`, `aspectNames`, `lastUrn`, `v3BackfillMode`(`baseline`/`catchup`), `skipConversionErrors`.

### 7.3 평시 업그레이드·무중단 재색인

- **`SystemUpdate`**(+ `SystemUpdateBlocking`, `SystemUpdateNonBlocking`): 버전을 올릴 때마다 실행. 인덱스 매핑·설정 적용, 기본 설정 적재, 백필 단계(`BuildIndicesStep`, `Backfill*Step` 등 `system/` 152개 파일)를 실행합니다. Helm에서는 **pre-install hook**, Compose에서는 `datahub-gms`가 `system-update` 완료를 기다립니다.
- **무중단 색인 교체**: `ESIndexBuilder`가 새 이름의 인덱스(`getNextIndexName`)를 만들어 벌크 재색인 → `validateAndSwapAlias`/`swapAlias`로 **앨리어스**를 새 인덱스로 바꿉니다. `cleanOrphanedIndices`로 고아 인덱스를 정리합니다.
- **증분 재색인**: `IncrementalReindexState`, `buildIndexIncremental` — 바뀐 문서만 따라잡기.
- **병렬 재색인**(`ParallelReindexOrchestrator`, 문서 `docs/advanced/parallel-reindexing.md`): 비용 `(documentCount × primaryShards) / dataNodeCount`로 **NORMAL(2~4 동시)** / **LARGE(1~2 동시, 먼저 직렬)** 등급을 나누고, `CircuitBreakerState`가 10~30초마다 클러스터 상태(RED, heap≥90%, 쓰기 거절≥50%)를 보고 속도를 조절합니다. 문서 예시로 시스템 인덱스 99개를 다룹니다.
- 관련 환경변수: `ELASTICSEARCH_INDEX_BUILDER_MAPPINGS_REINDEX`·`..._SETTINGS_REINDEX`(환경변수 기준표 기본 `false`; 로컬 `env/docker/shared/indexing.env`는 `true`), `ELASTICSEARCH_INDEX_BUILDER_MAX_REINDEX_HOURS`(0=무제한), `..._NUM_RETRIES=3`, `..._SETTINGS_OVERRIDES`(JSON).
- **`CleanIndices`**, **`RestoreBackup`**(SQL 문서 저장소만 parquet 백업에서 복구 → 그다음 `RestoreIndices` 필요), **`EvaluateTests`**(메타데이터 테스트 배치)도 같은 `datahub-upgrade`의 작업입니다(09 문서).

## 8. 참고 자료

| 자료 | 링크 |
| --- | --- |
| 재인덱싱(RestoreIndices) 가이드 | <https://github.com/datahub-project/datahub/blob/master/docs/how/restore-indices.md> |
| LoadIndices 가이드 | <https://github.com/datahub-project/datahub/blob/master/docs/how/load-indices.md> |
| 병렬 재색인 | <https://github.com/datahub-project/datahub/blob/master/docs/advanced/parallel-reindexing.md> |
| 검색 가이드(Search V3 템플릿 포함) | <https://github.com/datahub-project/datahub/blob/master/docs/how/search.md> |
| 검색 클라이언트 심 | <https://github.com/datahub-project/datahub/blob/master/docs/how/elasticsearch-search-client-shim.md> |
| 그래프 구현 이전 | <https://github.com/datahub-project/datahub/blob/master/docs/how/migrating-graph-service-implementation.md> |
| 엔티티 그래프 캐시 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/gms-entity-graph-cache.md> |
| 시맨틱 검색 설정 | <https://github.com/datahub-project/datahub/blob/master/docs/how-to/semantic-search-configuration.md> |
| IndexConventionImpl | <https://github.com/datahub-project/datahub/blob/master/metadata-utils/src/main/java/com/linkedin/metadata/utils/elasticsearch/IndexConventionImpl.java> |
| Constants(인덱스 상수) | <https://github.com/datahub-project/datahub/blob/master/li-utils/src/main/java/com/linkedin/metadata/Constants.java> |
| ESIndexBuilder | <https://github.com/datahub-project/datahub/blob/master/metadata-io/src/main/java/com/linkedin/metadata/search/elasticsearch/indexbuilder/ESIndexBuilder.java> |
| ElasticSearchGraphService | <https://github.com/datahub-project/datahub/blob/master/metadata-io/src/main/java/com/linkedin/metadata/graph/elastic/ElasticSearchGraphService.java> |
| 기본 매핑 YAML | <https://github.com/datahub-project/datahub/blob/master/metadata-service/configuration/src/main/resources/search_entity_mapping_config.yaml> |
| 기본 분석기 YAML | <https://github.com/datahub-project/datahub/blob/master/metadata-service/configuration/src/main/resources/search_entity_analyzer_config.yaml> |
| 사용 이벤트 인덱스 템플릿 | <https://github.com/datahub-project/datahub/blob/master/metadata-service/restli-servlet-impl/src/main/resources/index/usage-event/index_template.json> |
| datahub-upgrade 잡 목록 | <https://github.com/datahub-project/datahub/blob/master/docker/datahub-upgrade/README.md> |
