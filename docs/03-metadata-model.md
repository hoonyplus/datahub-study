# 03. 메타데이터 모델 — Entity · Aspect · Relationship · URN

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 조회 2026-12-30 KST.
> **방법**: 기준 커밋의 `metadata-models/`, `metadata-models-custom/`, `entity-registry/`, `docs/modeling/`, `docs/what/`, `docs/advanced/aspect-versioning.md` 파일을 직접 읽고, 개수는 기준 커밋 체크아웃에서 스크립트로 집계했습니다.
> 01·02 문서와 같은 기준 커밋을 씁니다.

## 0. 한눈에 — 쉬운 요약

DataHub의 메타데이터 모델을 **도서관 목록 카드함**에 비유하면 이렇습니다.

- **엔티티(Entity)** 는 카드함에 들어 있는 **대상 하나의 종류**입니다. 예: `dataset`(테이블·뷰·스트림), `dashboard`, `chart`, `dataJob`, `mlModel`, `corpuser`. (비유: 책 한 권)
- **URN** 은 그 대상 하나하나를 가리키는 **청구기호**입니다. `urn:li:dataset:(urn:li:dataPlatform:hive,fct_users_created,PROD)` 처럼 생겼고, 이 문자열 하나로 어느 엔티티를 말하는지 전 세계에서 유일하게 정해집니다. (비유: 책등의 청구기호)
- **Aspect(애스펙트)** 는 엔티티 뒤에 꽂히는 **색인 카드 한 장**입니다. "누가 소유자다"는 소유 카드(`ownership`), "컬럼은 이렇다"는 스키마 카드(`schemaMetadata`), "이 태그가 붙었다"는 태그 카드(`globalTags`)가 각각 따로 놓입니다. 카드는 **쓰기와 버전의 최소 단위**라서 소유자만 바꿀 때 스키마 카드를 다시 쓸 필요가 없습니다.
- **Relationship(관계)** 은 카드 안의 URN 필드가 만드는 **엔티티 사이의 화살표(그래프 엣지)** 입니다. 예: 소유 카드의 "owner" 필드가 `urn:li:corpuser:jdoe`를 가리키면 `dataset → corpuser` 사이에 `OwnedBy` 엣지가 생깁니다.
- **PDL** 은 카드의 **양식지**입니다. Pegasus Data Language로 레코드(필드·타입)를 적고, `@Aspect`·`@Relationship`·`@Searchable` 같은 주석을 붙여 "이건 카드다 / 이 필드는 관계다 / 이 필드는 검색에 색인한다"를 표시합니다.
- **`entity-registry.yml`** 은 **어떤 대상에 어떤 카드를 꽂아 두는지 적은 목록표**입니다. 기준 커밋에서 **엔티티 75개**, 그 엔티티들에 붙은 aspect 연결 **667항목**(고유 aspect 이름 **204개**)이 들어 있습니다.

```mermaid
flowchart LR
    subgraph ENTS["엔티티 (노드)"]
        U["corpuser<br/>urn:li:corpuser:jdoe"]
        T["tag<br/>urn:li:tag:PII"]
        D["domain<br/>urn:li:domain:finance"]
        S["schemaField"]
    end

    subgraph DS["dataset 엔티티 한 건<br/>urn:li:dataset:(urn:li:dataPlatform:hive,fct_users_created,PROD)"]
        direction TB
        A1["ownership<br/>(소유 카드)"]
        A2["schemaMetadata<br/>(스키마 카드)"]
        A3["globalTags<br/>(태그 카드)"]
        A4["domains<br/>(도메인 카드)"]
        A5["status · datasetProperties · upstreamLineage · ...<br/>(총 45개 aspect)"]
    end

    A1 -->|"OwnedBy"| U
    A3 -->|"TaggedWith"| T
    A4 -->|"AssociatedWith"| D
    A2 -.->|"포함(schema field)"| S
```

정리하면 네 가지입니다. **엔티티**는 관리 대상의 타입, **URN**은 인스턴스의 주소, **Aspect**는 그 인스턴스에 붙는 속성 묶음, **Relationship**은 aspect 안의 URN 필드에서 뽑아낸 엔티티 사이의 연결입니다. 이 네 가지를 PDL로 적고 `entity-registry.yml`에 등록해 두면, DataHub의 저장·서빙·검색 인덱싱·수집 계층이 같은 모델 위에서 강한 타입으로 동작합니다([`docs/modeling/metadata-model.md`](https://github.com/datahub-project/datahub/blob/master/docs/modeling/metadata-model.md)).

| 용어 | 비유 | 공식 문서의 한 줄 정의 | 이 문서 장 |
| --- | --- | --- | --- |
| **Entity** | 책 한 권(대상) | 메타데이터 그래프의 기본 노드. 타입(`dataset`), URN, aspect 묶음으로 이루어짐 | [1.1](#11-entity-엔티티) |
| **Aspect** | 뒤에 꽂힌 색인 카드 한 장 | 엔티티의 특정 측면을 기술하는 속성 묶음. DataHub 쓰기의 최소 원자 단위 | [1.2](#12-aspect-애스펙트--key-aspect) |
| **Relationship** | 카드에 적힌 화살표 | 이름 붙은 두 엔티티 사이의 간선. Aspect 안의 외래 키 필드와 `@Relationship`으로 선언 | [1.3](#13-relationship-관계) |
| **URN** | 책등의 청구기호 | 엔티티 한 건을 유일하게 가리키는 URI. `urn:<Namespace>:<Entity Type>:<ID>` | [1.4](#14-urn) |
| **PDL** | 카드 양식지 | Pegasus 스키마 언어에 DataHub 주석을 얹어 aspect·entity를 정의 | [2장](#2-pdl--모델을-적는-언어) |
| **entity-registry.yml** | 목록표(어떤 책에 어떤 카드) | 엔티티와 그 aspect·keyAspect를 선언하는 YAML. GMS 기동 시 로드 | [3장](#3-entity-registryyml--모델의-목록표) |

---

## 1. 네 가지 기둥

### 1.1 Entity (엔티티)

메타데이터 그래프의 **노드**입니다. 공식 문서의 정의는 이렇습니다.

> "An entity is the primary node in the metadata graph. For example, an instance of a Dataset or a CorpUser is an Entity. An entity is made up of a type, e.g. 'dataset', a unique identifier (e.g. an 'urn') and groups of metadata attributes (e.g. documents) which we call aspects."
> — [`docs/modeling/metadata-model.md`](https://github.com/datahub-project/datahub/blob/master/docs/modeling/metadata-model.md)

- 엔티티 **타입**(= `entity-registry.yml`의 `name`)이 URN의 "Entity Type" 자리에 그대로 들어갑니다. 예: `dataset`, `dashboard`, `chart`, `dataJob`, `dataFlow`, `corpuser`, `domain`, `glossaryTerm`, `tag`, `container`, `mlModel`, `aiAgent` …
- 엔티티 **인스턴스 하나**는 (1) 타입, (2) URN, (3) 붙은 aspect 묶음으로 표현됩니다.
- 공식 문서가 꼽는 **핵심(core) 엔티티** 6종은 `dataPlatform`, `dataset`, `chart`, `dashboard`, `dataJob`, `dataFlow`입니다. DataHub "core" 범주의 실제 등록 엔티티는 기준 커밋에서 51개로 훨씬 넓습니다(3.2절).
- 엔티티마다 **key aspect**가 하나씩 있고(`keyAspect`), 이것이 URN을 만듭니다.

### 1.2 Aspect (애스펙트) · key aspect

**엔티티의 한 측면을 적은 문서**입니다. 공식 문서(`docs/what/aspect.md`)는 aspect를 "구조화된 문서, 더 정확히는 PDL의 `record`"라고 정의하고, aspect 하나만으로는 의미가 없어(소유자라면 *누구의* 소유자인가?) 반드시 특정 엔티티에 붙어야 한다고 설명합니다.

| 성질 | 내용 | 근거 |
| --- | --- | --- |
| 최소 쓰기 단위 | 같은 엔티티의 여러 aspect를 서로 독립적으로 갱신 | `metadata-model.md` |
| 불변(immutable) | aspect 변경은 새 버전을 만듦. `v0`가 최신, `v1`이 가장 오래된 버전 | [`docs/advanced/aspect-versioning.md`](https://github.com/datahub-project/datahub/blob/master/docs/advanced/aspect-versioning.md) |
| 재사용 | `ownership`, `globalTags`, `glossaryTerms` 같은 공통 aspect는 여러 엔티티가 공유 | `metadata-model.md` |
| 두 종류 | **Versioned**(기본, 버전 숫자)와 **Timeseries**(타임스탬프, `@Aspect`에 `"type": "timeseries"`) | `metadata-model.md` |

**Aspect의 종류(예시)** — criterion: `metadata-models`에서 이름을 확인한 것들입니다.

| aspect | PDL 파일 | 무엇을 담나 | 이 aspect를 붙인 엔티티 수 |
| --- | --- | --- | --- |
| `status` | `common/Status.pdl` | 삭제(soft delete) 여부 `removed`, `lifecycleStage` URN | 47 |
| `ownership` | `common/Ownership.pdl` | `owners: array[Owner]`(URN + 유형), `ownerTypes` | 38 |
| `globalTags` | `common/GlobalTags.pdl` | `tags: array[TagAssociation]` | 32 |
| `institutionalMemory` | `common/InstitutionalMemory.pdl` | 관련 링크·문서 모음 | 31 |
| `subTypes` | `common/SubTypes.pdl` | 더 일반적인 엔티티의 하위 타입(예: View, Stream) | 29 |
| `structuredProperties` | `structured/StructuredProperties.pdl` | 사용자 정의 구조화 속성 | 28 |
| `dataPlatformInstance` | `common/DataPlatformInstance.pdl` | 플랫폼 인스턴스(환경·클러스터 구분) | 26 |
| `domains` | `domain/Domains.pdl` | 소속 도메인 | 24 |
| `testResults` | `test/TestResults.pdl` | 데이터 품질 테스트 결과 | 24 |
| `glossaryTerms` | `common/GlossaryTerms.pdl` | 용어집 용어 | 23 |
| `dataProducts` | `dataproduct/DataProducts.pdl` | 데이터 프로덕트 소속 | 21 |
| `deprecation` | `common/Deprecation.pdl` | 사용 중단(deprecation) 표시 | 21 |
| `forms` | `common/Forms.pdl` | 거버넌스 양식(Form) 할당 | 19 |
| `applications` | `application/Applications.pdl` | 애플리케이션 소속 | 17 |
| `browsePathsV2` | `common/BrowsePathsV2.pdl` | 탐색 트리 경로(신형) | 15 |
| `schemaMetadata` | `schema/SchemaMetadata.pdl` | 컬럼 목록 `fields`, `platformSchema` union, `hash` 등 | 2 (`dataset`, `glossaryTerm`) |
| `upstreamLineage` | `dataset/UpstreamLineage.pdl` | `upstreams: array[Upstream]`, `fineGrainedLineages` | 3 (`dataset`, `semanticModel`, `aiAgent`) |
| `datasetProperties` | `dataset/DatasetProperties.pdl` | 표시 이름 `name`, `qualifiedName`, 설명 등 | 1 (`dataset`) |
| `aiContext` | `common/AiContext.pdl` | AI 에이전트용 컨텍스트 | 4 (`dataset`, `schemaField`, `semanticModel`, `metric`) |
| `documentation` | `common/Documentation.pdl` | 문서(새 문서 엔티티와 별개 aspect) | 15 |

> 개수는 기준 커밋 `entity-registry.yml`에서 해당 이름이 등재된 엔티티 수입니다. `datasetProperties`처럼 그 엔티티 전용인 aspect도 있고, `status`처럼 사실상 거의 모두에 붙는 aspect도 있습니다.

**Key aspect** — 특별한 aspect로, 엔티티 하나를 **유일하게 식별하는 필드들**을 담습니다.

- URN과 서로 변환됩니다(URN ↔ key aspect 구조체). 문서는 key aspect를 "가상(virtual) aspect"라고 부릅니다.
- 공식 문서의 제약: 모든 필드는 `STRING` 또는 `ENUM` 타입, 모두 `REQUIRED`. 실제 PDL에서는 URN 타이퍼프(내부적으로 문자열)도 키 필드로 씁니다(예: `DatasetKey.platform: Urn`, `DataJobKey.flow: Urn`).
- 관례상 `metadata-models/src/main/pegasus/com/linkedin/metadata/key/` 아래에 두지만, 기준 커밋에서는 65개 key PDL이 그 폴더에 있고 나머지 10개는 해당 도메인 폴더에 있습니다(예: `application/ApplicationKey.pdl`, `structured/StructuredPropertyKey.pdl`).
- 예시: [`DatasetKey.pdl`](https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/pegasus/com/linkedin/metadata/key/DatasetKey.pdl)

```pdl
namespace com.linkedin.metadata.key

@Aspect = {
  "name": "datasetKey",
  "schemaVersion": 3
}
record DatasetKey {
  @Searchable = { ... }
  platform: Urn        // 플랫폼 URN (중첩 URN)

  @Searchable = { ... }
  name: string

  @Searchable = { ... }
  origin: FabricTypeName   // enum: PROD, DEV, ...
}
```

**두 가지 Aspect 타입**

| 타입 | 식별자 | 저장·질의 | 예 |
| --- | --- | --- | --- |
| **Versioned** | 숫자 버전 (`v0`이 최신, `v1`…은 이력) | 관계형 저장소(MySQL·Postgres 등)에 영속화, 버전별 조회 | `ownership`, `globalTags`, `schemaMetadata`, `datasetProperties`, `domains` |
| **Timeseries** | `timestampMillis` | 관계형 저장소에는 남기지 않고 **검색 인덱스와 Kafka**에만 저장. 시간 범위 질의(`/aspects?action=getTimeseriesAspectValues`)와 집계(`/analytics?action=getTimeseriesStats`) 지원 | `datasetProfile`, `datasetUsageStatistics`, `operation`, `assertionRunEvent`, `chartUsageStatistics` 등 12개 |

기준 커밋에서 `@Aspect`에 `"type": "timeseries"`가 붙은 aspect는 **12개**입니다.

| timeseries aspect | 등록된 엔티티 |
| --- | --- |
| `datasetProfile` | `dataset` |
| `datasetUsageStatistics` | `dataset` |
| `operation` | `dataset` |
| `chartUsageStatistics` | `chart` |
| `dashboardUsageStatistics` | `dashboard` |
| `assertionRunEvent` | `assertion` |
| `dataProcessInstanceRunEvent` | `dataProcessInstance` |
| `documentUsageStatistics` | `document` |
| `queryUsageStatistics` | `query` |
| `dataHubIngestionSourceRunEvent` | `dataHubIngestionSource` |
| `datahubIngestionCheckpoint` | `dataJob` |
| `datahubIngestionRunSummary` | `dataJob` |

**그 밖의 특이 aspect**

- **key aspect**: 위에서 설명.
- **browsePaths / browsePathsV2**: 탐색(Explore) 트리의 계층 경로를 담는 aspect. `browsePathsV2`가 15개 엔티티에 붙어 있습니다.
- **`dataHubAction`**: 75개 엔티티 중 유일하게 `aspects` 목록이 비어 있는 엔티티(키만 있고 붙은 aspect 없음, `keyAspect: dataHubActionKey`).

### 1.3 Relationship (관계)

**이름 붙은 두 엔티티 사이의 간선(엣지)** 입니다. 별도 테이블이 아니라 **aspect 안의 URN 필드**에 `@Relationship` 주석을 붙여 선언합니다. 그 엔티티를 수집(ingest)할 때 주석이 달린 필드의 URN을 따라 엣지가 만들어집니다([`docs/what/relationship.md`](https://github.com/datahub-project/datahub/blob/master/docs/what/relationship.md)).

- **양방향 순회**: `OwnedBy` 엣지는 Chart에서 CorpUser로, 또는 CorpUser에서 Chart로 걸어갈 수 있습니다.
- **엔티티 중립(entity-neutral)**: 같은 `OwnedBy` 관계를 Dataset→User, Dashboard→User에 그대로 씁니다. 필드 타입은 일반 `Urn`/`<Entity>Urn`이고, 허용 대상을 좁히는 역할을 `@Relationship`의 `"entityTypes"`가 합니다.
- **방향은 이름에 드러남**: `HasMember` vs `IsMemberOf`처럼 어느 쪽 aspect에 정보가 저장되는지에 따라 이름이 정해집니다. 방향 자체는 스타일 문제이고 그래프 질의는 역방향도 지원합니다.
- **Aspect 소유 유일성**: 같은 `(출처 엔티티 타입, 목적지 엔티티 타입, 관계 이름)` 조합은 **그 출처 엔티티의 단 하나의 aspect**에서만 만들어질 수 있습니다(모델·레지스트리 로드 시와 레지스트리 병합 시 검증).

관계 예시(기준 커밋 PDL에서 확인):

| 관계 이름 | 선언 위치 | 목적지 엔티티 타입 | 비고 |
| --- | --- | --- | --- |
| `OwnedBy` | `common/Owner.pdl` | `corpuser`, `corpGroup` | ownership |
| `TaggedWith` | `common/GlobalTags.pdl` | `tag` | globalTags |
| `TermedWith` | `common/GlossaryTermAssociation.pdl` | `glossaryTerm` | glossaryTerms |
| `AssociatedWith` | `domain/Domains.pdl` | `domain` | domains |
| `DownstreamOf` | `dataset/Upstream.pdl` / `dataset/UpstreamLineage.pdl` | `dataset`, `schemaField` | `isLineage: true` |
| `Contains` | `dashboard/DashboardInfo.pdl` | `chart` | `isLineage: true` |
| `IsPartOf` | `container/Container.pdl` | `container` | 상위 컨테이너 |
| `Consumes` / `Produces` | `datajob/DataJobInputOutput.pdl` | `dataset` (필드 단위 `schemaField` 포함) | `isLineage: true` |
| `Asserts` | `assertion/AssertionInfo.pdl` | `dataset` 등 | 10곳에서 선언 |
| `DerivedFrom` | (여러 파일) | — | 3곳 |

**관계 선언 예시** — `UpstreamLineage.pdl`의 `fineGrainedLineages`와 `Upstream.pdl`의 `dataset` 필드:

```pdl
@Relationship = {
  "/*/upstreams/*": {
    "name": "DownstreamOf",
    "entityTypes": [ "dataset", "schemaField" ]
  }
}
fineGrainedLineages: optional array[FineGrainedLineage]
```

```pdl
@Relationship = {
  "name": "DownstreamOf",
  "entityTypes": [ "dataset" ],
  "isLineage": true,
  "createdOn": "upstreams/*/created/time",
  "createdActor": "upstreams/*/created/actor",
  "updatedOn": "upstreams/*/auditStamp/time",
  "updatedActor": "upstreams/*/auditStamp/actor",
  "via": "upstreams/*/query"
}
dataset: DatasetUrn
```

`@Relationship` 파라미터(공식 확장 문서 기준):

| 파라미터 | 의미 |
| --- | --- |
| `name` | 관계 타입 이름 (그래프 엣지의 이름) |
| `entityTypes` | 이 URN 필드가 가리킬 수 있는 엔티티 타입 목록(선택) |
| `isLineage` | 리니지 엣지로 취급(`true`) — 리니지 조회에 쓰임 |
| `createdOn` · `createdActor` · `updatedOn` · `updatedActor` · `properties` · `via` | 엣지에 실을 메타데이터(생성/수정 시각·행위자, 속성, 경유 쿼리 등)의 경로 |

**관계 질의 예시** (Rest.li 엔드포인트, `metadata-model.md`):

```sh
curl --location --request GET --header 'X-RestLi-Protocol-Version: 2.0.0' \
  'http://localhost:8080/relationships?direction=OUTGOING&urn=urn%3Ali%3Achart%3Acustomers&types=List(OwnedBy)'
```

**집계 수치** (기준 커밋 `metadata-models` PDL 전체):

| 항목 | 값 |
| --- | --- |
| `@Relationship` 블록 수 | 144 |
| 고유 관계 이름 수 | 89 |
| `isLineage: true`인 `@Relationship` 블록 | 40 |
| 가장 많이 쓰인 이름 | `Consumes` 15, `IsPartOf` 11, `Asserts` 10, `Produces` 6, `DownstreamOf` 4 |

### 1.4 URN

**엔티티 한 건의 전역 주소**입니다. 공식 개념 문서(`docs/what/urn.md`, `datahub-concepts.md`)의 형식은 이렇습니다.

```text
urn:<Namespace>:<Entity Type>:<ID>
```

- **Namespace**: DataHub의 모든 URN은 `li`를 씁니다. 포크하면 바꿀 수 있습니다.
- **Entity Type**: 엔티티 타입 이름(`dataset`, `corpuser`, `chart`, `dashboard`, `tag`, `domain` …).
- **ID**: 그 타입 안에서 유일한 식별자. 쓸 수 있는 형태는 세 가지입니다.
  1. **단일 필드**: `urn:li:dataPlatform:kafka`, `urn:li:corpuser:jdoe`, `urn:li:tag:PII`
  2. **튜플(키 필드 여러 개)**: 키 aspect 필드를 정의 순서대로 괄호 안에 쉼표로 나열
     - `ChartKey(dashboardTool, chartId)` → `urn:li:chart:(<tool>,<id>)`
     - `DashboardKey(dashboardTool, dashboardId)` → `urn:li:dashboard:(<tool>,<id>)`
     - `DataFlowKey(orchestrator, flowId, cluster)` → `urn:li:dataFlow:(<orchestrator>,<flowId>,<cluster>)`
  3. **중첩 URN(다른 URN을 ID 필드로)**: `DatasetKey(platform: Urn, name: string, origin: FabricTypeName)`
     - `urn:li:dataset:(urn:li:dataPlatform:hive,fct_users_created,PROD)`
     - `urn:li:dataset:(urn:li:dataPlatform:kafka,PageViewEvent,PROD)`

`metadata-model.md`가 적은 변환 규칙은 다음과 같습니다.

```text
// 키 필드가 1개일 때
urn:li:<entity-name>:key-field-1

// 키 필드가 2개 이상일 때
urn:li:<entity-name>:(key-field-1, key-field-2, ... key-field-n)
```

**제약** (`docs/what/urn.md`):

- URN 어디에도 `(` `)`, 단위 구분자 문자 `␟`(U+241F)는 쓸 수 없습니다.
- URN 튜플 안에는 쉼표 `,`를 쓸 수 없습니다. 예: `urn:li:dashboard:(looker,dashboards.thelook)`는 유효, `...dashboards.the,look)`은 무효. 필요하면 URL 인코딩을 씁니다.
- URN은 key aspect로 다시 변환할 수 있어, 클라이언트가 플랫폼 이름·데이터셋 이름 같은 주요 키 필드를 바로 읽을 수 있습니다.

---

## 2. PDL — 모델을 적는 언어

### 2.1 PDL이란

- **Pegasus Data Language(PDL)**: LinkedIn Rest.li의 스키마 언어입니다. Protobuf와 형식이 비슷하지만 JSON으로 직렬화됩니다(<https://linkedin.github.io/rest.li/pdl_schema>).
- DataHub는 PDL에 **자체 주석(annotation)** 을 얹어 aspect·entity·관계·검색 색인을 표현합니다. 공식 문서는 "DataHub의 저장·서빙·인덱싱·수집 계층이 메타데이터 모델 위에서 직접 동작하고 클라이언트부터 저장 계층까지 강한 타입을 지원한다"고 설명합니다(`metadata-model.md`).
- PDL 파일 규칙(`metadata-models-custom/README.md`): **파일 이름 = 클래스 이름**, **디렉터리 경로 = 패키지(namespace) 경로**.

### 2.2 `metadata-models` 모듈의 구조 (기준 커밋 집계)

| 위치 | 내용 |
| --- | --- |
| `metadata-models/src/main/pegasus/com/linkedin/<도메인>/…` | PDL 모델 정의. `<도메인>` 최상위 디렉터리 **76개** (예: `dataset`, `chart`, `dashboard`, `datajob`, `ml`, `glossary`, `container`, `domain`, `incident`, `query`, `semanticmodel`, `dataproduct`, `structured`, `agentskill`, `assertion` …) |
| PDL 파일 수 | **769개** (`metadata-models/src/main/pegasus` 아래 `*.pdl`) |
| `src/main/resources/entity-registry.yml` | 엔티티 레지스트리. 1,052줄 / 26,627 bytes |
| `src/main/resources/JavaSpring/` | OpenAPI 생성 모델(Java Spring) 템플릿 |
| `build.gradle` | Gradle `pegasus` 플러그인으로 PDL→Java/Avro 생성. `generateJsonSchema` → `openApiGenerate`로 OpenAPI 모델도 생성. `pegasus.main.generationModes = [PEGASUS, AVRO]` |
| `docs/entities/*.md` | 엔티티별 생성 문서(기준 커밋 **44개** 파일), `docs/entity_descriptions.yaml` |
| 대표 도메인별 파일 수(상위) | `metadata` 182, `common` 82, `assertion` 46, `search` 42, `schema` 37, `ml` 33, `dataset` 29, `settings` 18, `identity` 15, `timeseries` 13, `mxe` 12, `incident` 11, `datajob` 11, `knowledge` 10 |

### 2.3 PDL 주석(annotation) 정리

| 주석 | 붙는 곳 | 뜻 | 기준 커밋 사용량 |
| --- | --- | --- | --- |
| `@Aspect = { "name": ..., "type"?, "autoRender"?, "renderSpec"?, "schemaVersion"? }` | 레코드 전체 | "이 레코드는 aspect다". `name`이 레지스트리에 적는 이름과 같아야 함 | `@Aspect` **282개** |
| `@Relationship = { "name", "entityTypes", ... }` | URN 타입 필드 | 이 필드가 가리키는 URN과의 사이에 명명된 그래프 엣지를 만든다 | **144개 블록, 고유 이름 89개** |
| `@Searchable = { "fieldType", "queryByDefault", ... }` | 원시 타입·맵 필드 | 검색 인덱스(Elasticsearch/OpenSearch)에 색인할 필드. `fieldType`에 `KEYWORD`, `TEXT`, `BOOLEAN`, `COUNT`, `DATETIME`, `OBJECT`, `DOUBLE`, `MAP_ARRAY` 등 | **529개** |
| `@UrnValidation = { "exist"?, "strict"?, "entityTypes"? }` | URN 필드 | URN 존재 여부·형식·허용 엔티티 타입 강제 | **18개** |
| `@Entity = { "name", "keyAspect"? }` | 스냅샷 레코드 | **레거시**. Snapshot 모델 시절 주석으로, 지금은 레지스트리 YAML이 이를 대신함 | **21개** 파일에 남아 있음 |

**`@Aspect` 개수 풀이** (기준 커밋):

| 구분 | 개수 | 설명 |
| --- | --- | --- |
| `entity-registry.yml`의 `aspects` 목록에 등재된 고유 aspect 이름 | 204 | 667항목의 중복 제거 값(`#` 뒤 주석 제거 기준) |
| `keyAspect`로 등재된 key aspect 이름 | 75 | 엔티티 75개와 1:1 |
| PDL에는 `@Aspect`가 있지만 레지스트리에 없는 이름 | 3 | `incidentSource`, `mlHyperParam`, `mlMetric` (용도 미확인) |
| PDL `@Aspect` 판별 이름 합계 | **282** | 204 + 75 + 3 |

**예시 1 — 공통 aspect `Ownership.pdl`** ([`common/Ownership.pdl`](https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/pegasus/com/linkedin/common/Ownership.pdl))

```pdl
namespace com.linkedin.common

@Aspect = {
  "name": "ownership"
}
record Ownership {
  owners: array[Owner]

  @Searchable = {
    "/$key": {
      "fieldType": "MAP_ARRAY",
      "queryByDefault": false
    }
  }
  ownerTypes: optional map[string, array[Urn]] = {}

  lastModified: AuditStamp = {
    "time": 0,
    "actor": "urn:li:corpuser:unknown"
  }
}
```

`Ownership`의 원소 타입 `Owner`는 `common/Owner.pdl`에 있고, 여기에 `OwnedBy` 관계가 달립니다.

```pdl
@Relationship = {
  "name": "OwnedBy",
  "entityTypes": [ "corpuser", "corpGroup" ]
}
owner: Urn
```

**예시 2 — `GlobalTags.pdl`의 배열 원소에 주석 덮어쓰기(override)**

```pdl
@Relationship = {
  "/*/tag": {
    "name": "TaggedWith",
    "entityTypes": [ "tag" ]
  }
}
@Searchable = {
  "/*/tag": {
    "fieldName": "tags",
    "fieldType": "URN",
    "queryByDefault": true,
    "addToFilters": true,
    "hasValuesFieldName": "hasTags",
    "filterNameOverride": "Tagged With",
    ...
  }
}
tags: array[TagAssociation]
```

배열(`array[TagAssociation]`) 자체에는 주석을 직접 못 붙이므로, `"/*/tag"`처럼 **필드 경로를 지정한 덮어쓰기**로 각 원소의 `tag` 필드에 주석을 적용합니다. 공식 문서(`extending-the-metadata-model.md`)의 "Annotating Collections & Annotation Overrides" 절이 이 패턴을 설명합니다.

**예시 3 — `DatasetProperties.pdl`(dataset 전용 aspect)**

```pdl
@Aspect = {
  "name": "datasetProperties"
}
record DatasetProperties includes CustomProperties, ExternalReference {
  @Searchable = { "fieldType": "WORD_GRAM", "enableAutocomplete": true, ... }
  name: optional string
  ...
}
```

레코드는 다른 레코드를 `includes`로 상속할 수 있습니다(`CustomProperties`·`ExternalReference`는 공통 필드 묶음).

**예시 4 — `SchemaMetadata.pdl`(스키마 aspect)**

```pdl
@Aspect = {
  "name": "schemaMetadata"
}
record SchemaMetadata includes SchemaMetadataKey, ChangeAuditStamps {
  dataset: optional DatasetUrn
  cluster: optional string
  hash: string
  platformSchema: union[
    EspressoSchema, OracleDDL, MySqlDDL, PrestoDDL, KafkaSchema,
    BinaryJsonSchema, OrcSchema, Schemaless, KeyValueSchema, OtherSchema
  ]
  fields: array[SchemaField]
  primaryKeys: optional array[SchemaFieldPath]
  ...
}
```

관계를 거의 쓰지 않는 `schemaMetadata`와 달리 `dataset` 엔티티에는 `schemaField`를 다루는 별도 엔티티도 있습니다(`schemaField` 엔티티: key `schemaFieldKey`, aspect 19개).

### 2.4 `@Searchable` 정리 (요약)

| 파라미터 | 의미 |
| --- | --- |
| `fieldType` | 검색 인덱스 필드 타입: `KEYWORD`(정확 일치·필터), `TEXT`(형태소/단어 분리), `BOOLEAN`, `COUNT`, `DATETIME`, `DOUBLE`, `OBJECT`(속성마다 컬럼), `MAP_ARRAY`(배열을 맵으로 저장) |
| `fieldName` | 색인 문서의 필드 이름(기본값은 필드 이름) |
| `queryByDefault` | 기본 검색 질의가 이 필드를 읽을지 여부 |
| `enableAutocomplete` | 자동완성 사용 여부 |
| `addToFilters` · `addHasValuesToFilters` | UI 필터로 노출할지 |
| `hasValuesFieldName` | "값 있음" 불리언 필드 이름(예: `hasTags`, `hasDescription`) |
| `filterNameOverride` | 필터 표시 이름 |
| `v3` | Search V3 전용 설정(`searchLabel`, `degree`, `boostScore`, `queryByDefault`, `mappings` …) |

기준 커밋 문서에는 `TEXT_PARTIAL`, `WORD_GRAM`, `BROWSE_PATH`, `URN`, `URN_PARTIAL` 등이 **deprecated**로 표시되어 있고, `v3.searchLabel` 기반의 "Shared search fields" 체계로 이동 중이라고 적혀 있습니다. 지금도 PDL 곳곳에 deprecated 타입이 남아 있습니다.

> **확인 못 함**: `@Aspect`·`@Relationship`·`@Searchable`·`@UrnValidation` 주석 자체를 선언하는 PDL 정의 파일은 이번에 확인한 `metadata-models` 범위 안에서 찾지 못했습니다(별도의 Pegasus 주석 레지스트리로 등록되는 것으로 보이지만 근거 파일은 확인 못 함).

---

## 3. `entity-registry.yml` — 모델의 목록표

### 3.1 파일 구조

[`metadata-models/src/main/resources/entity-registry.yml`](https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/resources/entity-registry.yml) (기준 커밋 1,052줄, 26,627 bytes).

| 최상위 키 | 내용 |
| --- | --- |
| **`entities:`** | 엔티티 75개 목록. 엔티티 항목의 키: `name`(75), `keyAspect`(75), `aspects`(74개 엔티티에 존재; `dataHubAction`은 없음), `category`(67), `doc`(29), `viewUnrestricted`(24) |
| **`events:`** | 비어 있음 (기준 커밋 파일에서 내용 없음 — 용도 확인 못 함) |
| **`plugins:`** | 플러그인 4종의 기본 설정: `aspectPayloadValidators`, `mcpSideEffects`, `mcpObservers`, `mutationHooks` (각각 `com.linkedin.gms.factory.plugins` 패키지 스캔, `enabled: true`) |

엔티티 항목 예:

```yaml
entities:
  - name: dataset
    doc: Datasets represent logical or physical data assets stored or represented in various data platforms. Tables, Views, Streams are all instances of datasets.
    category: core
    keyAspect: datasetKey
    aspects:
      - datasetProperties
      - schemaMetadata
      - ownership
      - globalTags
      - glossaryTerms
      - upstreamLineage
      ...
```

### 3.2 엔티티 75개

| 구분 | 수 | 엔티티 |
| --- | --- | --- |
| **category: core** | 51 | `dataPlatform`, `role`, `dataset`, `dataFlow`, `chart`, `domain`, `container`, `tag`, `glossaryTerm`, `glossaryNode`, `document`, `assertion`, `mlModel`, `mlModelGroup`, `mlModelDeployment`, `mlFeatureTable`, `mlFeature`, `mlPrimaryKey`, `test`, `schemaField`, `versionSet`, `versionSnapshotPolicy`, `incident`, `dataHubRole`, `post`, `dataHubView`, `query`, `dataProduct`, `application`, `semanticModel`, `metric`, `ownershipType`, `lifecycleStageType`, `customFabricType`, `businessAttribute`, `dataContract`, `entityType`, `dataType`, `structuredProperty`, `relationshipType`, `form`, `dataHubPageTemplate`, `searchTemplate`, `dataHubPageModule`, `dataHubFile`, `platformResource`, `service`, `aiAgent`, `api`, `repository`, `agentSkill` |
| **category: internal** | 16 | `dataHubPolicy`, `dataHubIngestionSource`, `dataHubSecret`, `dataHubExecutionRequest`, `dataHubRetention`, `dataPlatformInstance`, `telemetry`, `dataHubAccessToken`, `dataHubUpgrade`, `inviteToken`, `globalSettings`, `dataHubStepState`, `dataHubPersona`, `dataHubAction`, `dataHubConnection`, `dataHubOpenAPISchema` |
| **category 없음** | 8 | `dataJob`, `dataProcess`, `dataProcessInstance`, `dashboard`, `notebook`, `corpuser`, `corpGroup`, `erModelRelationship` |

> `category`는 67개 엔티티에만 있습니다(core 51 + internal 16). 나머지 8개는 `category` 키가 없는 오래된 core 엔티티들(`dataJob`, `dashboard`, `corpuser` 등)입니다.

**aspect가 많은 엔티티(상위 12)** — 엔티티 하나에 붙는 aspect 목록 길이:

| 순위 | 엔티티 | aspect 수 | keyAspect |
| --- | --- | --- | --- |
| 1 | `dataset` | 45 | `datasetKey` |
| 2 | `mlModel` | 32 | `mlModelKey` |
| 3 | `dataJob` | 27 | `dataJobKey` |
| 4 | `dashboard` / `chart` | 26 | `dashboardKey` / `chartKey` |
| 6 | `dataFlow` | 23 | `dataFlowKey` |
| 7 | `container` | 21 | `containerKey` |
| 8 | `mlModelGroup` / `mlFeatureTable` / `mlFeature` | 20 | 각각 `ml*Key` |
| 11 | `schemaField` | 19 | `schemaFieldKey` |
| 12 | `metric` | 18 | `metricKey` |

**`dataset`의 aspect 45개** (목록 순서 그대로):
`viewProperties`, `semanticModelProperties`, `subTypes`, `datasetProfile`, `datasetUsageStatistics`, `usageFeatures`, `storageFeatures`, `operation`, `domains`, `dataProducts`, `applications`, `schemaMetadata`, `status`, `container`, `deprecation`, `testResults`, `siblings`, `embed`, `incidentsSummary`, `datasetProperties`, `editableDatasetProperties`, `datasetDeprecation`, `datasetUpstreamLineage`, `upstreamLineage`, `upstreamMetrics`, `institutionalMemory`, `ownership`, `editableSchemaMetadata`, `editablePrimaryKeys`, `globalTags`, `glossaryTerms`, `browsePaths`, `dataPlatformInstance`, `browsePathsV2`, `access`, `structuredProperties`, `forms`, `partitionsSummary`, `versionProperties`, `icebergCatalogInfo`, `logicalParent`, `assetSettings`, `documentation`, `aliases`, `aiContext`.

**가장 많이 공유되는 aspect(상위 15)**:

| aspect | 엔티티 수 | aspect | 엔티티 수 |
| --- | --- | --- | --- |
| `status` | 47 | `domains` | 24 |
| `ownership` | 38 | `testResults` | 24 |
| `globalTags` | 32 | `glossaryTerms` | 23 |
| `institutionalMemory` | 31 | `dataProducts` | 21 |
| `subTypes` | 29 | `deprecation` | 21 |
| `structuredProperties` | 28 | `forms` | 19 |
| `dataPlatformInstance` | 26 | `applications` | 17 |
| | | `browsePathsV2` | 15 |

### 3.3 수치 교차 확인 (02 문서와 비교)

| 항목 | 02 문서 값 | 기준 커밋(`0c7f5fc`) 재집계 | 판정 |
| --- | --- | --- | --- |
| `entity-registry.yml` 등록 엔티티 | 75개 | **75개** | 일치 |
| aspect 목록 항목 | 667항목 | **667항목** | 일치 |
| 고유 aspect 이름 | 204개 | **204개** (`#` 뒷부분 주석 제거 기준) | 일치(단, 원문 문자열 그대로 세면 `browsePaths # unclear if this will be used`가 별도 문자열이 되어 205개) |
| keyAspect | (02 문서 미기재) | **75개** (엔티티 75개와 1:1) | 신규 확인 |

### 3.4 레지스트리가 코드에서 쓰이는 곳

`entity-registry` 모듈(Java/Gradle)에 엔티티·aspect 명세를 만드는 구현이 있습니다.

| 클래스 | 역할 (소스 주석·이름 기준) |
| --- | --- |
| `EntityRegistry` (인터페이스) | 엔티티 이름 → `EntitySpec`, 이벤트 이름 → `EventSpec`, 전체 `EntitySpec` 맵 제공. "엔티티의 공통 이름, 구성 aspect, 검색 인덱스·관계 인덱스 정보를 조회하는 메커니즘"이라고 주석에 적힘 |
| `ConfigEntityRegistry` | `entity-registry.yml`을 읽어 `DefaultEntitySpec`을 만드는 구현 |
| `PatchEntityRegistry` | 플러그인(커스텀 모델) 레지스트리를 반영 |
| `MergedEntityRegistry` | 두 레지스트리를 합침(뒤의 것이 우선). GMS 기동 시 코어 + 플러그인을 병합 |
| `PluginEntityRegistryLoader` | 플러그인 디렉터리를 스캔해 레지스트리 버전별 로드 결과를 관리(로드 실패 횟수 상한 5회, `IGNORE_FAILURE_WHEN_LOADING_ENTITY_REGISTRY_PLUGIN` 옵션과 연계) |
| `RelationshipEdgeUniquenessValidator` | 관계 엣지 유일성(같은 출처·목적지·이름은 aspect 하나에서만) 검증 |

공식 문서에 따르면 레지스트리는 GMS에 기동 시 전달되고, 기동 시점에 구조를 검증하며 각 aspect 이름에 해당하는 PDL 스키마(`@Aspect` 주석으로 찾음)가 있는지 확인합니다(`metadata-model.md` "The Entity Registry"). 2022년 1월에 Snapshot 모델(`DatasetSnapshot.pdl` + `DatasetAspect.pdl` union)을 새 엔티티 추가 수단으로 쓰는 방식은 deprecated 되었고, 지금은 YAML의 `aspects` 목록이 그 역할을 합니다.

---

## 4. 모델 확장 방법 (공식 문서 기준)

근거: [`docs/modeling/extending-the-metadata-model.md`](https://github.com/datahub-project/datahub/blob/master/docs/modeling/extending-the-metadata-model.md), [`metadata-models-custom/README.md`](https://github.com/datahub-project/datahub/blob/master/metadata-models-custom/README.md), [`docs/how/add-new-aspect.md`](https://github.com/datahub-project/datahub/blob/master/docs/how/add-new-aspect.md).

### 4.1 먼저 갈림길: 포크 vs 커스텀 저장소

공식 문서는 확장 방법을 두 갈래로 나눕니다.

| 방식 | 모델 파일 위치 | 레지스트리 위치 | 특징 |
| --- | --- | --- | --- |
| **오픈소스 포크** | 본 저장소 `metadata-models` 모듈의 `src/main/pegasus/com/linkedin/<도메인>/` | `metadata-models/src/main/resources/entity-registry.yml` | 저장소 전체를 빌드·재배포해야 함 |
| **커스텀 저장소** | 별도 저장소(예제: `metadata-models-custom/src/main/pegasus/`) | `registry/entity-registry.yaml` (`id:` 필수) | DataHub를 포크하지 않고 플러그인으로 배포. **PDL aspect만** 지원(YAML만으로 새 aspect 추가는 아직 미지원) |

### 4.2 절차 A — 기존 엔티티에 aspect 추가하기 (가장 흔한 확장)

1. **PDL 작성**: 해당 namespace 디렉터리에 `@Aspect = { "name": "<이름>" }` 레코드를 만든다. 파일 이름 = 레코드 이름, 경로 = 패키지 경로.
2. **레지스트리에 부착**: `entity-registry.yml`의 해당 엔티티 `aspects:` 목록에 aspect 이름을 추가한다(이름은 `@Aspect`의 `name`과 정확히 같아야 함).
3. **빌드·재배포**: 오픈소스 포크라면 루트에서 `./gradlew build` 후 `metadata-service`(GMS), `mae-consumer`, `mce-consumer`(언번들로 운영 중이면) 재배포. 호환성 경고가 나오면 먼저 `./gradlew :metadata-service:restli-servlet-impl:build -Prest.model.compatibility=ignore` 실행.

> 참고: 옛 문서 `docs/how/add-new-aspect.md`는 "Aspect union을 확장하고 IDL·snapshot을 재빌드"하는 2022년 이전 절차를 적고 있습니다. 확장 문서는 "더 이상 Aspect union에 모든 aspect를 넣을 필요가 없다(This is no longer required)"고 명시합니다.

### 4.3 절차 B — 새 엔티티 추가하기

1. **Key Aspect PDL 정의** — 엔티티를 유일하게 식별하는 필드들. `@Aspect = { "name": "<entity>Key" }`. 각 필드는 String 또는 Enum(실제로는 URN 타이퍼프도 사용). 필드 순서가 URN 튜플 순서가 됨. 예:

```pdl
namespace com.linkedin.metadata.key

@Aspect = {
  "name": "dashboardKey",
}
record DashboardKey {
  dashboardTool: string
  dashboardId: string
}
// → URN: urn:li:dashboard:(<tool>,<id>)
```

2. **엔티티 선언** — 레지스트리에 이름·설명·keyAspect를 적는다.

```yaml
- name: dashboard
  doc: A container of related data assets.
  keyAspect: dashboardKey
```

3. **aspect 정의·부착** — 새 aspect를 `@Aspect`로 정의하고(또는 `ownership`, `globalTags`, `status` 같은 기존 공통 aspect를 그대로 가져와) `aspects:` 목록에 적는다.
4. **빌드·재배포** — 절차 A의 3번과 동일.
5. (선택) **Python SDK에서 쓰기** — `<Entity>Snapshot`/aspect 스키마 클래스는 빌드 시 Avro에서 생성됨. 다른 곳에서도 쓰려면 커스텀 모델 파이썬 패키지를 만든다:
   ```sh
   cd metadata-ingestion
   ../gradlew customPackageGenerate -Ppackage_name=my-company-datahub-models -Ppackage_version="0.0.1"
   ```
6. (선택) **GraphQL·React UI 확장** — 자동 렌더(`@Aspect`의 `autoRender`/`renderSpec`)로 충분하지 않으면 `datahub-graphql-core`, `datahub-web-react`에 코드를 추가한다.

### 4.4 절차 C — 커스텀 모델 저장소(`metadata-models-custom`)로 배포

DataHub를 포크하지 않고 저장소에서 `.pdl`과 레지스트리만 만들어 플러그인으로 올리는 방법입니다.

```yaml
# metadata-models-custom/registry/entity-registry.yaml
id: mycompany-dq-model
entities:
  - name: dataset
    aspects:
      - customDataQualityRules
      - customDataQualityRuleEvent
  - name: container
    aspects:
      - customDataQualityRules
```

```pdl
// metadata-models-custom/src/main/pegasus/com/mycompany/dq/DataQualityRules.pdl
namespace com.mycompany.dq

@Aspect = {
  "name": "customDataQualityRules",
  "autoRender": true,
  "renderSpec": {
    "displayType": "tabular",
    "key": "rules",
    "displayName": "DQ Rules"
  }
}
record DataQualityRules {
  rules: array[DataQualityRule]
}
```

절차:

1. `metadata-models-custom/src/main/pegasus/` 아래에 PDL을 추가한다(이 모듈은 "기존/신규 엔티티에 PDL aspect를 추가"하는 예제).
2. `registry/entity-registry.yaml`(또는 `.yml`)에 aspect를 등록한다. 파일 이름이 `entity-registry.yaml`/`entity-registry.yml`이어야 인식됨. `id:`가 레지스트리 이름이자 배포 폴더 이름.
3. 빌드: `cd metadata-models-custom && ../gradlew build` → `build/dist/` 아래 zip 생성. 버전을 붙이려면 `../gradlew -PprojVersion=0.0.1 build`.
4. 배포: 루트에서 `./gradlew :metadata-models-custom:modelDeploy` → `~/.datahub/plugins/models/<registry-id>/<version>/`에 풀림(기본 배포 경로는 grade user home 기준 `~/.datahub/plugins/models`, `-PpluginModelsDir`로 변경 가능). 원격 Kubernetes는 `modelArtifact` zip을 configmap으로 만들어 GMS 파드의 `/etc/plugins/models/<registry-id>/<version>`에 볼륨 마운트(`ENTITY_REGISTRY_PLUGIN_PATH`, 기본 `/etc/datahub/plugins/models`).
5. 로드 확인: `curl -s http://localhost:8080/config | jq .` → `models.<registry-id>.<version>.loadResult`가 `"SUCCESS"`인지 확인.
6. 데이터 넣기: 예제 스크립트 `scripts/insert_one.sh`(CLI) 또는 `scripts/insert_custom_aspect.py`(Python SDK, 원시 dict 사용).
7. 되돌리기: `datahub delete by-registry --registry-id=mycompany-dq-model:0.0.1 --hard`는 해당 레지스트리 이름·버전으로 쓴 데이터를 삭제.
8. 모델 진화: 새 버전을 배포하면 DataHub가 이전 버전과의 **하위 호환성**을 검사하고, 호환되지 않는 모델은 로드를 거부.

**커스텀 플러그인**(고급) — aspect만으로 충분하지 않을 때, 같은 `entity-registry.yaml`의 `plugins:` 아래에 Java 플러그인 클래스를 등록합니다. 공식 README는 `mutationHooks`, `mcpSideEffects`, `mclSideEffects`를 "고급 사용자 전용, 시스템을 망가뜨릴 수 있음"이라고 경고합니다.

| 플러그인 종류 | 베이스 클래스 | 시점·역할 |
| --- | --- | --- |
| `aspectPayloadValidators` | `AspectPayloadValidator` | 요청 시(`validateProposedAspects`) / 커밋 전 트랜잭션 안(`validatePreCommitAspects`)에서 값 검증 |
| `mutationHooks` | `MutationHook` | 저장 전 쓰기 변경(`writeMutation`) 또는 읽을 때 변형(`readMutation`) |
| `mcpSideEffects` | `MCPSideEffect` | 입력 aspect를 보고 새 aspect 생성(SQL·검색 인덱스 모두) |
| `mclSideEffects` | `MCLSideEffect` | MCL에서 새 aspect(주로 timeseries) 생성(검색 인덱스만) |
| `mcpObservers` | `MCPObserver` | 엔티티 레지스트리 기본 YAML의 `plugins:`에 등록된 종류(기본 예시는 이 문서 범위에서 사용법을 확인 못 함) |

Spring 주입을 쓰려면 플러그인 항목에 `spring: { enabled: true }`와 `packageScan`을 추가합니다. 플러그인은 GMS `/config`에서 로드 상태·클래스 목록을 확인합니다.

**`referenceableFrom`** — 플러그인이 정의한 새 엔티티 타입을 기존 aspect의 URN 필드가 받아들일 수 있게 선언하는 레지스트리 항목입니다(예: `dataProductProperties`의 `assets/*/destinationUrn`). 자세한 규칙은 확장 문서의 "Referencing a plugin entity from existing URN fields" 절에 있습니다.

### 4.5 No-code 편집은 어디까지인가

- 아키텍처 문서(`docs/architecture/architecture.md`, 01 문서 2.1절 인용)는 "no-code metadata model edits"를 로드맵 항목으로 적어 두었습니다.
- 기준 커밋의 `metadata-models-custom/README.md`는 "현재 이 프로젝트는 엔티티에 대한 PDL aspect만 지원하며, YAML 설정만으로 메타데이터 모델에 새 aspect를 직접 추가할 수는 아직 없다"고 명시합니다(GMS `/config` 출력에 `"noCode": "true"`가 보이는 것은 있지만, 이 값의 의미·범위는 이번 범위에서 확인 못 함).

---

## 5. 검증된 수치 요약

2026-12-30 KST, 기준 커밋 `0c7f5fc` 체크아웃에서 직접 집계한 값입니다.

| 항목 | 값 | 근거 |
| --- | --- | --- |
| `entity-registry.yml` 등록 엔티티 | **75** | `metadata-models/src/main/resources/entity-registry.yml` |
| aspect 목록 항목 / 고유 이름 | **667 / 204** | 같은 파일(`#` 주석 제거 기준; 원문 문자열 기준 205) |
| keyAspect 등재 수 | **75** | 같은 파일(엔티티 1:1) |
| category 분포 | core 51 · internal 16 · 없음 8 | 같은 파일 |
| 레지스트리 파일 크기 | 1,052줄 · 26,627 bytes | 같은 파일 |
| `entities:`/`events:`/`plugins:` | plugins 하위 4종(validators, mcpSideEffects, mcpObservers, mutationHooks), `events:`는 비어 있음 | 같은 파일 |
| `metadata-models` PDL 파일 | **769** | `metadata-models/src/main/pegasus/**/*.pdl` |
| `com/linkedin` 하위 도메인 디렉터리 | **76** | `metadata-models/src/main/pegasus/com/linkedin/` |
| PDL `@Aspect` 이름 | **282** (등록 aspect 204 + key aspect 75 + 미등록 3) | PDL 전체 정규식 집계 |
| timeseries aspect | **12** | `@Aspect`에 `"type": "timeseries"` |
| `@Relationship` 블록 / 고유 이름 / `isLineage` | **144 / 89 / 40** | PDL 전체 정규식 집계 |
| `@Searchable` / `@UrnValidation` | **529 / 18** | PDL 전체 정규식 집계 |
| 레거시 `@Entity` 스냅샷 파일 | **21** | PDL 전체 |
| `metadata-models/docs/entities` 생성 문서 | 44개 파일 | 해당 디렉터리 |
| aspect가 가장 많은 엔티티 | `dataset` 45개 (다음 `mlModel` 32, `dataJob` 27) | `entity-registry.yml` |
| 가장 많이 공유된 aspect | `status` 47개 엔티티 (다음 `ownership` 38, `globalTags` 32) | `entity-registry.yml` |
| aspect 0개인 엔티티 | `dataHubAction` (1개) | `entity-registry.yml` |
| 이 문서의 표에 실린 공통 aspect 예시 | `ownership`, `schemaMetadata`, `status`, `globalTags`, `glossaryTerms`, `domains`, `institutionalMemory`, `subTypes`, `structuredProperties`, `deprecation`, `upstreamLineage` 등 | 각 PDL 파일 |

> 수치는 기준 커밋 체크아웃의 스냅샷입니다. 커밋이 쌓이면 엔티티·aspect·PDL 개수는 바뀔 수 있습니다.

---

## 6. 확인 못 함 / 열어 둔 것

| 항목 | 상태 |
| --- | --- |
| `@Aspect`·`@Relationship`·`@Searchable`·`@UrnValidation` 주석 정의 파일의 위치 | `metadata-models` 안에서 찾지 못함(별도 Pegasus 주석 레지스트리로 보이나 근거 파일 확인 못 함) |
| `entity-registry.yml`의 `events:` 섹션 용도 | 기준 커밋 파일에서 비어 있음. 어떤 이벤트를 적는 자리인지 확인 못 함 |
| 레지스트리 미등재 `@Aspect` 3개(`incidentSource`, `mlHyperParam`, `mlMetric`) | 왜 등록되지 않았는지 확인 못 함 |
| `mcpObservers` 플러그인의 상세 사용법 | 엔티티 레지스트리 기본 YAML에 클래스만 등록되어 있고, 문서·예제에서 사용법 문단은 확인 못 함 |
| Derived aspects (`docs/advanced/derived-aspects.md`) | 문서 내용이 "WIP" 한 줄뿐 |
| no-code 모델 편집의 현재 지원 범위, `/config`의 `"noCode": "true"` 의미 | 문서 로드맵 문구와 README 제약("YAML만으로 새 aspect 추가 미지원")만 확인. 구현 범위는 확인 못 함 |
| timeseries aspect의 저장 세부 경로(검색 인덱스·Kafka만 저장, 관계형 저장소에는 안 남김) | 공식 문서(`metadata-model.md`) 문장 기준이며 코드 레벨 확인은 하지 않음 |
| `metadata-models/docs/entities` 44개 문서와 엔티티 75개의 대응 | 44개 파일만 있어 75개 전부를 다루지 않음. 생성 기준은 확인 못 함 |

---

## 7. 참고 자료

| 자료 | 링크 |
| --- | --- |
| 메타데이터 모델 문서 | <https://github.com/datahub-project/datahub/blob/master/docs/modeling/metadata-model.md> |
| 모델 확장 문서 | <https://github.com/datahub-project/datahub/blob/master/docs/modeling/extending-the-metadata-model.md> |
| 커스텀 모델 모듈 README | <https://github.com/datahub-project/datahub/blob/master/metadata-models-custom/README.md> |
| 커스텀 모델 예제 레지스트리 | <https://github.com/datahub-project/datahub/blob/master/metadata-models-custom/registry/entity-registry.yaml> |
| 새 aspect 추가하기(옛 절차) | <https://github.com/datahub-project/datahub/blob/master/docs/how/add-new-aspect.md> |
| URN이란 | <https://github.com/datahub-project/datahub/blob/master/docs/what/urn.md> |
| Aspect란 | <https://github.com/datahub-project/datahub/blob/master/docs/what/aspect.md> |
| Relationship이란 | <https://github.com/datahub-project/datahub/blob/master/docs/what/relationship.md> |
| Aspect 버전 관리 | <https://github.com/datahub-project/datahub/blob/master/docs/advanced/aspect-versioning.md> |
| 개념 사전(URN·용어) | <https://github.com/datahub-project/datahub/blob/master/docs/what-is-datahub/datahub-concepts.md> |
| 엔티티 레지스트리 | <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/resources/entity-registry.yml> |
| `metadata-models` PDL 디렉터리 | <https://github.com/datahub-project/datahub/tree/master/metadata-models/src/main/pegasus/com/linkedin> |
| `dataset` Key Aspect PDL | <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/pegasus/com/linkedin/metadata/key/DatasetKey.pdl> |
| `Ownership` PDL | <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/pegasus/com/linkedin/common/Ownership.pdl> |
| `GlobalTags` PDL | <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/pegasus/com/linkedin/common/GlobalTags.pdl> |
| `SchemaMetadata` PDL | <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/pegasus/com/linkedin/schema/SchemaMetadata.pdl> |
| `UpstreamLineage` PDL | <https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/pegasus/com/linkedin/dataset/UpstreamLineage.pdl> |
| `entity-registry` 모듈 | <https://github.com/datahub-project/datahub/tree/master/entity-registry> |
| PDL 스키마 문서(Rest.li) | <https://linkedin.github.io/rest.li/pdl_schema> |
