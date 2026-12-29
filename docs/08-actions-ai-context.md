# 08. 자동화와 AI 컨텍스트 — Actions · MCP

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 `v1.10.0` (2026-12-11), 조회 2026-12-30 KST.
> **근거**: `datahub-actions/` 소스와 README, [`docs/actions/*`](https://github.com/datahub-project/datahub/blob/master/docs/actions/README.md), `packages/datahub-ai-service/README.md`, `packages/datahub-core-mcp-tools/README.md`·`mcp_server.py`, `datahub-agent-context/README.md`, 루트 README, `docker/quickstart/docker-compose.quickstart-profile.yml`.

## 1. 한눈에

DataHub에는 "메타데이터가 바뀌면 **알아서 뭔가 하게**" 만드는 두 가지 도구가 있습니다.

- **DataHub Actions** = **현관 벨 자동 응답기**. "누가 dataset에 `PII` 태그를 붙이면 거버넌스 팀에 슬랙 알림", "태그가 붙으면 Snowflake에도 반영"처럼 이벤트를 **실시간으로 듣고** 조건에 맞을 때만 동작합니다. 흐름은 **Source → Filter → Transformer → Action** 네 칸입니다.
- **AI 컨텍스트(MCP)** = **에이전트용 질문 창구**. Claude Code·ChatGPT·Cursor 같은 AI 도구가 `http://<호스트>/mcp`로 DataHub에 물어보면, DataHub가 **검색·리니지·스키마·소유자·문서**를 찾아 주고 **다시 쓰기**(설명·태그·소유자 저장)까지 대신합니다. 이 창구를 여는 서버가 `packages/datahub-ai-service`이고, 그 안에 들어가는 도구가 `packages/datahub-core-mcp-tools`입니다.

| 숫자(기준 커밋) | 값 |
| --- | ---: |
| Actions 액션 플러그인 | **9개** (execution, hello_world, metadata_change_sync, propagation, slack, snowflake, tag, teams, term) |
| Actions 이벤트 소스 | **3개** (kafka, pgqueue, acryl=DataHub Cloud 이벤트) |
| Actions 필터/변환기 | `event_type` 필터, `filter` 변환기 |
| MCP 도구 등록(`mcp_server.py` `add()` 호출) | **48개** — 검색·읽기 14, 변경 23, 수집 10, 사용자 1(`get_me`) |
| MCP 도구 그룹 | `read_metadata`, `write_metadata`, `ingestion` |
| AI 서비스 기본 포트 | **9005** (`/mcp`, `/health`, `/catalog/tools`, `/metrics`) |
| Core MCP를 붙이는 주소(README) | `http://localhost:9002/mcp` (프론트엔드가 9005로 프록시) |

## 2. 한 장 그림

```mermaid
flowchart LR
    subgraph EV[이벤트]
        MCL[[MetadataChangeLogEvent_v1<br/>MCL 저수준]]
        ECE[[EntityChangeEvent_v1<br/>상위 의미 이벤트]]
    end

    subgraph ACT[datahub-actions 파이프라인]
        S[Source<br/>kafka · pgqueue · acryl] --> F[Filters<br/>event_type]
        F --> TR[Transformers<br/>filter]
        TR --> A[Action<br/>slack · teams · tag · term ·<br/>propagation · execution · snowflake ...]
    end
    EV --> S
    A --> OUT[Slack 알림 · Jira · Snowflake 태그<br/>· API 호출 · 커스텀 코드]

    AG[Claude Code · ChatGPT · Cursor] -->|/mcp 9002→9005| AI[datahub-ai-service<br/>:9005]
    AI --> TOOLS[datahub-core-mcp-tools<br/>48개 도구]
    TOOLS -->|GraphQL·OpenAPI<br/>호출자 PAT| GMS[GMS]
```

## 3. DataHub Actions

### 3.1 개념

| 개념 | 뜻 |
| --- | --- |
| **Pipeline** | 계속 도는 한 프로세스. 설정 파일 하나 = 파이프라인 하나. 이름(`name`)이 고유 식별자이며 Kafka 소스에서는 **컨슈머 그룹 id**로 쓰여 같은 설정을 여러 개 띄워 확장 가능 |
| **Event** | DataHub의 변경을 담은 JSON 객체. 타입은 `EntityChangeEvent_v1`, `MetadataChangeLogEvent_v1` |
| **Event Source** | 이벤트를 공급하고 `ack`로 처리 완료를 확인 |
| **Filter** | 통과 여부 결정. 여러 개면 **AND**. 떨어진 이벤트는 조용히 버림 |
| **Transformer** | 이벤트를 가공·보강(선택) |
| **Action** | 실제 동작(알림·API 호출·다른 시스템 동기화·커스텀 코드) |

- 문서가 드는 용도: **알림**(PII 태그 추가 시 거버넌스 팀 통지), **워크플로 통합**(태그·용어 제안 시 Jira 티켓), **동기화**(DataHub 태그를 Snowflake에 반영), **감사**(누가 무엇을 바꿨는지 기록).

### 3.2 설정 파일(YAML)

```yaml
name: tag_watcher                  # 1. 파이프라인 이름(필수, 고유)

source:                             # 2. 이벤트 소스(필수)
  type: kafka
  config:
    connection:
      bootstrap: ${KAFKA_BOOTSTRAP_SERVER:-localhost:9092}
      schema_registry_url: ${SCHEMA_REGISTRY_URL:-http://localhost:8081}

filters:                            # 3. 필터(권장: 목록, 모두 AND)
  - type: event_type
    config:
      filter:
        EntityChangeEvent_v1:
          event:
            - category: "TAG"
              operation: "ADD"
              modifier: "urn:li:tag:pii"

transform:                          # 4. 변환기(선택)
  - type: filter
    config: { ... }

action:                             # 5. 동작(필수)
  type: hello_world

options:                            # 6. 재시도·실패 처리(선택)
  retry_count: 0
  failure_mode: "CONTINUE"          # CONTINUE | THROW
  failed_events_dir: "/tmp/logs/datahub/actions"

datahub:                            # 7. DataHub API 연결(선택, 일부 액션 필요)
  server: "http://localhost:8080"
  token: "<PAT>"                    # 인증을 켰을 때
```

- 실행: `pip install acryl-datahub acryl-datahub-actions` → `datahub actions -c my_action.yml` (`datahub` CLI가 v0.8.34 이상).
- `event_type` 필터 규칙: **이벤트 타입 키 사이는 OR**, 한 타입 아래 **본문 조건 목록은 OR**, 한 조건 안의 **필드 쌍은 AND**. 예전 `filter:` 섹션을 대신하는 권장 방식입니다.
- **성능 팁**: Kafka 소스에 `enable_mcl_pre_deserialization_filter: true`를 주면 **MCL 메시지를 Avro 역직렬화 전에** 버립니다(ECE는 역직렬화 후에만 볼 수 있어 영향 없음). Slack·Teams 알림처럼 ECE만 쓰는 파이프라인에 유효.

### 3.3 코드에 있는 플러그인

| 구분 | 이름 |
| --- | --- |
| **Action** (9) | `execution/executor_action`(외부 실행기로 전달), `hello_world`(로그 출력), `metadata_change_sync`(외부 시스템 동기화), `propagation`(문서 전파), `slack`, `teams`, `snowflake`(태그 전파·유틸), `tag`(태그 전파), `term`(용어 전파) |
| **Source** (3) | `kafka`, `pgqueue`, `acryl`(DataHub Cloud 이벤트 소스) |
| **Transformer** (1) | `filter` |
| **Filter** (1) | `event_type` |

- 문서: [`docs/actions/README.md`](https://github.com/datahub-project/datahub/blob/master/docs/actions/README.md), [`concepts.md`](https://github.com/datahub-project/datahub/blob/master/docs/actions/concepts.md), [`quickstart.md`](https://github.com/datahub-project/datahub/blob/master/docs/actions/quickstart.md), 액션 예제 `docs/actions/actions/{executor,hello_world,slack}.md`, 소스 `docs/actions/sources/{kafka-event-source,datahub-cloud-event-source}.md`.

### 3.4 어떤 이벤트를 받나

| 이벤트 | 언제 | 필드 |
| --- | --- | --- |
| **`EntityChangeEvent_v1`** | 엔티티의 태그·소유자·용어·도메인 등 **의미 있는** 변경 | `entityUrn`, `entityType`, `category`(TAG, GLOSSARY_TERM, DOMAIN, LIFECYCLE …), `operation`(ADD, REMOVE, MODIFY), `modifier`, `parameters`, `auditStamp{actor, time}` |
| **`MetadataChangeLogEvent_v1`** | **모든** aspect 쓰기(버전형·시계열형) | `entityUrn`, `entityType`, `changeType`, `aspectName`, `aspect{value, contentType}`, `previousAspectValue`, `systemMetadata`, `previousSystemMetadata`, `created{time, actor}` |

- 문서는 "MCL 이벤트는 강력하지만 **저수준이라 구조가 더 자주 바뀐다**. 가능하면 상위의 Entity Change Event를 쓰라"고 권합니다.
- EntityChangeEvent는 `mae-consumer`의 `PlatformEventGeneratorHook`이 MCL을 보고 `PlatformEvent_v1`(이름 `entityChangeEvent`)로 만들어 흘려보냅니다(06 문서).

## 4. AI 컨텍스트(MCP)

### 4.1 세 패키지

| 패키지 | 무엇 | 핵심 |
| --- | --- | --- |
| **`packages/datahub-ai-service`** | DataHub의 **AI 서비스**. MCP 도구를 **streamable HTTP `/mcp`** 로 서빙 | `/health`(인증 없음), `/catalog/tools`, `/metrics`. 기본 `0.0.0.0:9005`. `datahub-ai-service serve` 또는 이미지 `acryldata/datahub-ai-service:head`(비루트 사용자) |
| **`packages/datahub-core-mcp-tools`** | MCP 도구 모음(FastMCP). **OSS DataHub 전용** | `register_tools(mcp, is_oss=True)`. 표준입출력 서버 `uvx --from datahub-core-mcp-tools datahub-mcp-stdio` |
| **`datahub-agent-context`** | 에이전트용 MCP 도구 Python 패키지(PyPI) | LangChain(`build_langchain_tools`), Google ADK 도구, `mcp_tools`. Snowflake 에이전트: `datahub agent create snowflake` |

### 4.2 `datahub-ai-service` 동작

- **인증은 GMS를 따른다.** `METADATA_SERVICE_AUTH_ENABLED=true`이면 모든 `/mcp` 요청이 **호출자의 PAT를 `Authorization: Bearer`로** 받고, GMS에 검증을 맡기고 **그 호출자의 권한으로** DataHub를 호출합니다. 서비스는 **공유·시스템 자격증명을 갖지 않습니다**(`DATAHUB_GMS_TOKEN`은 거부).
- GMS 인증이 꺼져 있으면 토큰 없이 **시스템 사용자**로 동작합니다. 이때 아무나 `/mcp`로 시스템 사용자가 되지 않도록 `DATAHUB_AI_ALLOWED_HOSTS`(기본 `localhost,127.0.0.1,[::1]`)와 `DATAHUB_AI_ALLOWED_ORIGINS`로 호스트·오리진을 제한합니다(DNS 리바인딩 방지용이지 인증은 아님). 프론트엔드 뒤에 두면 `DATAHUB_AI_TRUSTED_PROXIES`에 프론트엔드를 지정합니다.
- **설정 페이지**: **Settings > Platform > AI > MCP Servers**가 `/mcp`를 제어합니다. 서비스는 호출자 토큰으로 GraphQL `mcpSettings`를 읽어 **최대 60초 캐시**합니다. 끄면 `/mcp`가 404, 설정을 읽지 못하면 503(기본값으로 몰래 돌아가지 않음). `TOOLS_IS_MUTATION_ENABLED=false`가 선택보다 항상 우선.
- **도구 목록**: `GET /catalog/tools` — 등록 도구의 `toolId`, 설명, `category`(`read_only`/`mutation`), `groups`, `minVersion`. `get_me`는 항상 제공.
- **사용 이벤트**: 도구 호출마다 `ToolInvocation` 이벤트를 GMS `/openapi/v1/tracking/track`에 **호출자 토큰으로** 보냅니다(도구 이름·읽기/쓰기·클라이언트 이름/버전·UA·소요시간·결과 크기·오류 클래스 — **인자·결과·오류 메시지는 기록하지 않음**). 보내기는 백그라운드, 밀리면 버림.
- **텔레메트리**: DataHub CLI처럼 익명 텔레메트리를 보냄(`DATAHUB_TELEMETRY_ENABLED=false`로 끔).

| 환경변수 | 기본값 | 뜻 |
| --- | --- | --- |
| `DATAHUB_GMS_URL` | 필수 | GMS 주소(경로 접두사 가능) |
| `DATAHUB_AI_HOST` / `DATAHUB_AI_PORT` | `0.0.0.0` / `9005` | 바인딩 |
| `DATAHUB_AI_MCP_ENABLED` | `true` | `/mcp` 서빙 |
| `DATAHUB_AI_MCP_RESPONSE_MODE` | `sse` | `sse` 스트리밍, `json`은 한 번에 응답 |
| `DATAHUB_AI_AUTH_MODE` | `auto` | GMS 인증을 따름 / `required`는 GMS 인증이 켜져 있을 때만 서빙 |
| `DATAHUB_AI_ALLOWED_HOSTS` / `..._ORIGINS` | localhost·127.0.0.1·[::1] | 인증 꺼졌을 때 제한 |
| `DATAHUB_MCP_TOKEN_CACHE_TTL_SECONDS` | `300` | 검증된 토큰 캐시 |
| `DATAHUB_AI_GMS_TIMEOUT_SECONDS` | `30` | GMS 요청 타임아웃 |
| `DATAHUB_AI_TOOL_TIME_LIMIT_SECONDS` | `300` | 도구 한 번 호출의 최대 시간 |
| `DATAHUB_AI_USAGE_EVENTS_ENABLED` | `true` | `ToolInvocation` 기록 |
| `DATAHUB_AI_METRICS_ENABLED` | `true` | Prometheus `/metrics` |

- GMS 요청은 **GMS가 아예 처리하지 않은 경우(연결 거절, 429)에만** 재시도합니다 → 쓰기가 두 번 적용되지 않음.
- 프롬프트를 시험할 때: `claude mcp add --transport http datahub http://localhost:9005/mcp --header "Authorization: Bearer <PAT>"`.

### 4.3 `datahub-core-mcp-tools` — 도구 48개

`mcp_server.py`의 `register_tools`가 문자열 이름으로 등록하는 도구(기준 커밋) — 일부는 환경변수로 조건부 활성(`LIST_SCHEMA_FIELDS_ENABLED`, `INGESTION_TOOLS_ENABLED`, `TOOLS_IS_MUTATION_ENABLED`).

| 구분 | 수 | 도구 이름 |
| --- | ---: | --- |
| **사용자** | 1 | `get_me` (항상 제공) |
| **검색·읽기** (`read_metadata` 그룹) | 14 | `search`, `get_entities`, `list_schema_fields`, `get_lineage`, `get_lineage_paths_between`, `get_dataset_queries`, `get_dataset_usage_history`, `get_aspect_history`, `search_documents`, `grep_documents`, `grep_entities`, `list_lifecycle_stages`, `get_glossary_term_versions`, `compare_glossary_term_versions` |
| **변경** (`write_metadata` 그룹) | 23 | `create_tag`, `add_tags`, `remove_tags`, `add_terms`, `remove_terms`, `create_glossary_term`, `add_related_terms`, `create_domain`, `set_domains`, `remove_domains`, `move_domain`, `create_data_product`, `add_assets_to_data_product`, `remove_assets_from_data_product`, `add_owners`, `remove_owners`, `update_description`, `add_structured_properties`, `remove_structured_properties`, `set_lifecycle_stage`, `save_document`, `update_document`, `create_glossary_term_version` |
| **수집** (`ingestion` 그룹, Cloud에선 opt-in) | 10 | `list_connector_types`, `get_recipe_schema`, `validate_recipe`, `list_ingestion_sources`, `create_ingestion_source`, `update_ingestion_source`, `run_ingestion`, `list_ingestion_runs`, `list_ingestion_run_entities`, `rollback_ingestion_run` |

- 도구 그룹은 **태그로 계산**됩니다: `read_metadata`(SEARCH·READ_ONLY 태그), `write_metadata`(MUTATION), `ingestion`(INGESTION). 관리자가 도구를 하나씩 고르는 대신 그룹을 고릅니다.
- 쓰기 도구는 **호출자 자신의 권한**으로만 동작합니다(UI에서 할 수 있는 일만).
- 로컬 stdio 설정 예:

```json
{
  "mcpServers": {
    "datahub": {
      "command": "uvx",
      "args": ["--from", "datahub-core-mcp-tools", "datahub-mcp-stdio"],
      "env": { "DATAHUB_GMS_URL": "http://localhost:8080", "DATAHUB_GMS_TOKEN": "<PAT>" }
    }
  }
}
```

  `DATAHUB_GMS_URL`이 없으면 `datahub init`이 만든 `~/.datahubenv`를 씁니다. 인증이 꺼져 있으면 토큰 불필요.

### 4.4 `datahub-agent-context`

- PyPI 패키지. LangChain: `build_langchain_tools(client, include_mutations=False|True)`, Cloud면 `build_langchain_cloud_tools(client, ask_datahub=True)`. Google ADK 도구도 있음.
- README의 도구 목록: **검색** `search()`, `search_documents()`, `grep_documents()` · **엔티티** `get_entities()`, `list_schema_fields()` · **리니지** `get_lineage()`, `get_lineage_paths_between()` · **쿼리** `get_dataset_queries()` · **인시던트** `list_incidents()` · **변경** `add_tags()`, `remove_tags()`, `update_description()`, `set_domains()`, `remove_domains()`, `create_domain()`, `move_domain()`, `create_data_product()`, `add_assets_to_data_product()`, `remove_assets_from_data_product()`, `add_owners()`, `add_glossary_terms()`, `add_structured_properties()`, `save_document()`, `raise_incident()`, `resolve_incident()` · **Cloud 전용** `ask_datahub_chat()`.
- Snowflake AI 에이전트 설정: `datahub agent create snowflake --datahub-url ... --datahub-token ...` (`src/datahub_agent_context/snowflake/`에 UDF 생성 코드).

### 4.5 Core에서 실제로 붙이는 법

루트 README(기준 커밋):

```sh
pip install acryl-datahub
datahub docker quickstart        # UI http://localhost:9002 (datahub/datahub), MCP /mcp
claude mcp add --transport http datahub http://localhost:9002/mcp
```

- quickstart Compose에는 `datahub-ai-service-quickstart`가 함께 뜹니다(`DATAHUB_AI_PORT: '9005'`, `DATAHUB_AI_TRUSTED_PROXIES: datahub-frontend-react`, `DATAHUB_AI_MCP_ENABLED: ${DATAHUB_AI_MCP_ENABLED:-true}`). **프론트엔드(`:9002`)가 `/mcp`를 AI 서비스(`:9005`)로 프록시**합니다(`DATAHUB_AI_SERVICE_URL: http://datahub-ai-service:9005`).
- GMS 환경에도 `MCP_SERVER_ENABLED: ${MCP_SERVER_ENABLED:-true}`가 있습니다.
- **DataHub Cloud**는 `https://<tenant>.acryl.io/mcp`에서 DataHub 계정으로 OAuth 로그인(Claude·ChatGPT·Codex 플러그인 제공).
- DataHub Skills: `npx skills add datahub-project/datahub-skills`.

## 5. 문서를 읽을 때 주의할 점

- `datahub-actions/README.md`는 Source를 "현재는 Kafka"라고 적지만, 코드에는 **pgqueue**와 **acryl**(Cloud) 소스도 있습니다(3.3절).
- MCP 도구 수(48개)는 `mcp_server.py`의 `add("...")` 호출을 직접 센 값입니다. 일부는 조건부(환경변수) 활성이며, Cloud는 여기에 더 많은 도구·그룹(proposals, evals 등)을 정의하고 `datahub-core-mcp-tools` 자체는 Cloud에서 빌드하지 않는다고 README에 적혀 있습니다.
- `datahub-agent-context` README의 도구 목록은 `datahub-core-mcp-tools`의 48개 목록과 이름이 다릅니다(더 이전 인터페이스 계열). 어느 패키지를 쓰는지에 따라 확인이 필요합니다.

## 6. 참고 자료

| 자료 | 링크 |
| --- | --- |
| Actions README | <https://github.com/datahub-project/datahub/blob/master/docs/actions/README.md> |
| Actions 개념 | <https://github.com/datahub-project/datahub/blob/master/docs/actions/concepts.md> |
| Actions 퀵스타트 | <https://github.com/datahub-project/datahub/blob/master/docs/actions/quickstart.md> |
| datahub-actions README | <https://github.com/datahub-project/datahub/blob/master/datahub-actions/README.md> |
| Entity Change Event | <https://github.com/datahub-project/datahub/blob/master/docs/actions/events/entity-change-event.md> |
| Metadata Change Log Event | <https://github.com/datahub-project/datahub/blob/master/docs/actions/events/metadata-change-log-event.md> |
| AI 서비스 README | <https://github.com/datahub-project/datahub/blob/master/packages/datahub-ai-service/README.md> |
| core-mcp-tools README | <https://github.com/datahub-project/datahub/blob/master/packages/datahub-core-mcp-tools/README.md> |
| core-mcp-tools 도구 등록 | <https://github.com/datahub-project/datahub/blob/master/packages/datahub-core-mcp-tools/src/datahub_core_mcp_tools/mcp_server.py> |
| 도구 그룹 정의 | <https://github.com/datahub-project/datahub/blob/master/packages/datahub-core-mcp-tools/src/datahub_core_mcp_tools/tool_groups.py> |
| agent-context README | <https://github.com/datahub-project/datahub/blob/master/datahub-agent-context/README.md> |
| 루트 README(MCP 연결) | <https://github.com/datahub-project/datahub/blob/master/README.md> |
| Quickstart Compose | <https://github.com/datahub-project/datahub/blob/master/docker/quickstart/docker-compose.quickstart-profile.yml> |
