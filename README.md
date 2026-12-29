# DataHub 오픈소스 분석 노트

[`datahub-project/datahub`](https://github.com/datahub-project/datahub) 오픈소스를 소스와 공식 문서를 따라가며 정리한 한국어 학습 노트입니다.
공개된 오픈소스 문서·소스 구조만을 근거로 작성했으며, 개인 또는 회사 내부 정보는 담지 않습니다.

## 기준 스냅샷

| 항목 | 값 |
| --- | --- |
| 대상 저장소 | [`datahub-project/datahub`](https://github.com/datahub-project/datahub) |
| 라이선스 | Apache-2.0 |
| 최신 릴리스 | [`v1.10.0`](https://github.com/datahub-project/datahub/releases/tag/v1.10.0) (2026-12-11) |
| 기준 커밋 (`master`) | [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27, `fix(ingest/executor): run the running-contexts test on its own thread (#22541)`) |
| 저장소 설명 | "The Context Platform for your Data and AI Stack" |
| 홈페이지 | <https://datahub.com> |
| GitHub 메타데이터 (2026-12-28 KST 조회) | ⭐ 13,152 · Forks 3,791 · Open issues(PR 포함) 1,546 · 기본 브랜치 `master` · 최근 푸시 2026-12-27 (UTC) |
| 주제(topics) | `data-catalog`, `data-discovery`, `data-governance`, `data-observability`, `metadata`, `agent-platform`, `context-management`, `datahub` |

> 별·포크 수는 조회 시점 값이라 계속 변합니다. 문서 안의 디렉터리·파일 경로와 개수는 위 기준 커밋에서 GitHub Contents API(`/repos/datahub-project/datahub/contents`)로 확인한 결과입니다.

## DataHub 한 줄 정의

DataHub는 LinkedIn에서 시작해 2020년 오픈소스로 공개된 **3세대 데이터 카탈로그(메타데이터 플랫폼)** 입니다.
공식 아키텍처 문서는 DataHub를 *"Data Discovery, Collaboration, Governance, and end-to-end Observability"* 를 가능하게 하는 **3rd generation data catalog** 로, "model-first" 철학 위에 서 있다고 소개합니다.
2026년 README는 한 걸음 더 나아가 **"데이터 스택에 빠진 컨텍스트를 AI 에이전트에게 주는 오픈소스 컨텍스트 플랫폼"** 으로 설명하며, 150+ 통합에서 모은 메타데이터를 MCP(Claude Code·Codex·Claude·ChatGPT·Gemini CLI)로 서빙하는 점을 전면에 내세웁니다.

- **핵심 역할**: 데이터 카탈로그 · 엔드투엔드 리니지 · 거버넌스 · 옵저버빌리티 (+ AI 에이전트용 컨텍스트 MCP)
- **스케일 기준**(공식 아키텍처 문서): LinkedIn 등 프로덕션에서 자산 **1,000만+** · 관계 **O(10억)** 규모까지 검증, Kubernetes 네이티브 설계
- **3대 설계 철학**: **Schema-first(PDL)** · **Streaming-first(Kafka)** · **Federated Serving**
- **연혁**: LinkedIn 내부 데이터 카탈로그로 출발 → 2020년 오픈소스화 → 2026년 기준 3,000+ 조직 사용(README), 커뮤니티 16,000+ 명·기여자 800+

## 문서 목차

| 문서 | 내용 |
| --- | --- |
| [README.md](README.md) | 저장소 소개, 기준 버전, 아키텍처 한눈에 보기, 심층 분석 로드맵 |
| [docs/01-overview-and-architecture.md](docs/01-overview-and-architecture.md) | DataHub 개요, 3대 설계 철학 상세, 전체 데이터 흐름, 1~2세대 카탈로그와의 차이 |
| [docs/02-module-map.md](docs/02-module-map.md) | 루트 디렉터리 기준 실제 모듈 지도(역할·언어·연동 지점) |
| [docs/03-metadata-model.md](docs/03-metadata-model.md) | 메타데이터 모델 — Entity·Aspect·Relationship·URN, `metadata-models` PDL(769파일), `entity-registry.yml`(엔티티 75개·aspect 연결 667개), 모델 확장 방법 |

## 한눈에 보는 아키텍처

```mermaid
flowchart LR
    subgraph SOURCES["메타데이터 소스 (150+ 통합)"]
        direction TB
        S1["Warehouse / DB<br/>Snowflake · BigQuery · Postgres ..."]
        S2["BI / 대시보드<br/>Looker · Tableau · Superset ..."]
        S3["오케스트레이션<br/>Airflow · Dagster · Prefect"]
        S4["dbt · 변환"]
        S5["품질 / 관측"]
    end

    subgraph INGEST["수집 계층"]
        direction TB
        PY["metadata-ingestion<br/>Python · pull / push"]
        JAV["metadata-integration/java<br/>Spark 리니지 · OpenLineage"]
        EMIT["Python emitters · REST"]
    end

    MCP[("Kafka<br/>MCP / MCE 토픽")]

    subgraph SERVING["Serving Tier — datahub-gms (metadata-service)"]
        API["REST (Rest.li) · GraphQL API<br/>검색 · 그래프 질의 API"]
        DB[("문서 저장소<br/>MySQL · Postgres · Cassandra")]
    end

    subgraph JOBS["metadata-jobs (비동기 컨슈머)"]
        MCE["mce-consumer-job"]
        MAE["mae-consumer-job"]
    end

    MCL[("Kafka<br/>MCL / MAE 토픽")]
    SEARCH[("검색 인덱스<br/>Elasticsearch / OpenSearch")]
    GRAPH[("그래프 인덱스<br/>Neo4j (선택)")]
    ACT["datahub-actions<br/>이벤트 기반 자동화"]
    UI["datahub-frontend + datahub-web-react<br/>UI :9002"]
    AI["packages/datahub-ai-service<br/>MCP :9005 · /mcp"]
    AGENT["AI 에이전트 · 외부 소비자<br/>Claude Code · Codex · ChatGPT · SDK"]

    SOURCES --> PY
    SOURCES --> JAV
    PY -->|"비동기 (Kafka)"| MCP
    PY -->|"동기 (HTTP)"| API
    JAV -->|"Kafka"| MCP
    EMIT -->|"Kafka / HTTP"| MCP
    EMIT -->|"HTTP"| API

    MCP --> MCE
    MCE -->|"GMS /ingest"| API
    API -->|"읽기 / 쓰기"| DB
    API -->|"커밋 후 MCL 발행"| MCL

    MCL --> MAE
    MAE --> SEARCH
    MAE --> GRAPH
    SEARCH --> API
    GRAPH --> API

    API --> UI
    UI --> AGENT
    API --> AI
    AI --> AGENT
    MCL --> ACT
    ACT --> EXT["Slack · 웹훅 · 외부 API"]
```

- **수집(Ingest)**: warehouse·dbt·오케스트레이터·BI·문서 등 150+ 통합에서 메타데이터를 모아 MCP(Metadata Change Proposal)로 보냅니다. 비동기는 Kafka, 동기는 GMS HTTP입니다.
- **저장·반영(Serve)**: `datahub-gms`(Metadata Service)가 문서 저장소에 커밋하고, 커밋된 변경은 MCL(Metadata Change Log)로 Kafka에 발행되어 `mae-consumer-job`이 검색 인덱스·그래프 인덱스에 반영합니다.
- **소비(Consume)**: GraphQL/REST/검색·그래프 질의 API, React UI, `datahub-actions` 자동화, 그리고 MCP(`/mcp`)를 통해 AI 에이전트가 읽고 씁니다.

자세한 흐름과 설계 철학은 [docs/01-overview-and-architecture.md](docs/01-overview-and-architecture.md), 모듈별 역할은 [docs/02-module-map.md](docs/02-module-map.md), 메타데이터 모델(Entity·Aspect·URN·관계)은 [docs/03-metadata-model.md](docs/03-metadata-model.md)를 보세요.

## 로컬에서 4개 명령으로 실행 (README 기준)

DataHub Core를 노트북에서 띄우는 공식 Quickstart입니다. 요구 사항은 Docker(메모리 8GB)와 Python 3.10+입니다.

```sh
pip install acryl-datahub
datahub docker quickstart              # UI: http://localhost:9002 (datahub / datahub), MCP: /mcp
datahub docker ingest-sample-data      # 샘플 메타데이터 적재
claude mcp add --transport http datahub http://localhost:9002/mcp
```

> Quickstart는 빠른 시작을 위해 인증을 끈 상태로 뜹니다. 공유 환경이라면 Kubernetes 배포 문서를 따르라고 안내합니다.
> DataHub Core는 v1.10+에서 `/mcp`가 내장이고, DataHub Cloud는 `https://<tenant>.acryl.io/mcp` + OAuth 로그인을 씁니다.

## DataHub Core vs DataHub Cloud (README 요약)

| | DataHub Core | DataHub Cloud |
| --- | --- | --- |
| 실행 | 셀프호스팅, Apache 2.0 | 매니지드, SLA 보장 |
| MCP | `/mcp` 내장 (v1.10+) | 내장, OAuth 로그인, Claude·ChatGPT·Codex 플러그인 |
| 포함 기능 | 리니지, 디스커버리, 거버넌스, 150+ 통합 | Core 전체 + 옵저버빌리티, AI 생성 컨텍스트, 도메인 에이전트용 scoped MCP 서버 |

## 향후 심층 분석 로드맵

- [x] **01. 개요와 아키텍처** — 3대 설계 철학, 전체 데이터 흐름, 1~2세대 카탈로그와의 차이
- [x] **02. 모듈 지도** — 루트 디렉터리 45개 기준 역할·언어·연동 지점
- [x] **03. 메타데이터 모델** — Entity·Aspect·Relationship·URN, `metadata-models` PDL 769파일(@Aspect 282·@Relationship 144), `entity-registry.yml`(엔티티 75개, aspect 연결 667항목·고유 204개), 모델 확장 방법(포크 vs 커스텀 저장소 플러그인)
- [ ] **04. Serving Tier(GMS)** — `metadata-service` 서블릿 구성, REST.li vs GraphQL, `metadata-auth`, 검색·그래프 질의 라우팅
- [ ] **05. 수집 파이프라인** — `metadata-ingestion`의 recipe·source/sink/extractor/transformer, Airflow·Dagster·Prefect·GX 플러그인, Spark 리니지
- [ ] **06. 이벤트와 비동기 처리** — MCP/MCL 스키마(`metadata-events`), `mce-consumer-job`·`mae-consumer-job`·`pe-consumer`, URN 키 순서 보장
- [ ] **07. 검색·그래프 인덱스** — `metadata-io`의 검색·그래프 빌더, 인덱스 템플릿, 재인덱싱(`datahub-upgrade`)
- [ ] **08. 자동화와 AI 컨텍스트** — `datahub-actions`, `packages/datahub-ai-service`, `packages/datahub-core-mcp-tools`, `datahub-agent-context`
- [ ] **09. 배포와 운영** — `docker/` Compose 프로필, Helm(별도 저장소), `env/`, `datahub-upgrade`, 인증 설정
- [ ] **10. 도입 검토** — DataHub Core vs Cloud, 최소 운영 리소스, 인증·권한(정책·역할·PAT) 개요

## 참고 자료 (1차 출처)

- 저장소: <https://github.com/datahub-project/datahub>
- 아키텍처 개요: [`docs/architecture/architecture.md`](https://github.com/datahub-project/datahub/blob/master/docs/architecture/architecture.md)
- Serving Tier: [`docs/architecture/metadata-serving.md`](https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-serving.md)
- 수집 아키텍처: [`docs/architecture/metadata-ingestion.md`](https://github.com/datahub-project/datahub/blob/master/docs/architecture/metadata-ingestion.md)
- Docker 컨테이너 구성: [`docs/architecture/docker-containers.md`](https://github.com/datahub-project/datahub/blob/master/docs/architecture/docker-containers.md)
- 컴포넌트 개요: [`docs/components.md`](https://github.com/datahub-project/datahub/blob/master/docs/components.md)
- 개념 사전: [`docs/what-is-datahub/datahub-concepts.md`](https://github.com/datahub-project/datahub/blob/master/docs/what-is-datahub/datahub-concepts.md)
- 엔티티 레지스트리: [`metadata-models/src/main/resources/entity-registry.yml`](https://github.com/datahub-project/datahub/blob/master/metadata-models/src/main/resources/entity-registry.yml)
- 메타데이터 모델 문서: [`docs/modeling/metadata-model.md`](https://github.com/datahub-project/datahub/blob/master/docs/modeling/metadata-model.md)
- 모델 확장 문서: [`docs/modeling/extending-the-metadata-model.md`](https://github.com/datahub-project/datahub/blob/master/docs/modeling/extending-the-metadata-model.md)
- 3세대 카탈로그 배경 글(LinkedIn Engineering, 2020-12-07): <https://engineering.linkedin.com/blog/2020/datahub-popular-metadata-architectures-explained>
- 공식 문서 사이트: <https://docs.datahub.com>
