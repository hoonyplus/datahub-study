# 10. 도입 검토 — Core vs Cloud, 최소 자원, 인증·권한

> **기준**: [`datahub-project/datahub`](https://github.com/datahub-project/datahub) `master` 커밋 [`0c7f5fc`](https://github.com/datahub-project/datahub/commit/0c7f5fcd6d6813115e0928455a0df4c56924f85a) (2026-12-27), 최신 릴리스 `v1.10.0` (2026-12-11), 조회 2026-12-30 KST.
> **근거**: 루트 [`README.md`](https://github.com/datahub-project/datahub/blob/master/README.md), [`docs/quickstart.md`](https://github.com/datahub-project/datahub/blob/master/docs/quickstart.md), [`docs/deploy/kubernetes.md`](https://github.com/datahub-project/datahub/blob/master/docs/deploy/kubernetes.md), [`docs/authentication/*`](https://github.com/datahub-project/datahub/blob/master/docs/authentication/README.md), [`docs/authorization/*`](https://github.com/datahub-project/datahub/blob/master/docs/authorization/roles.md), [`docs/pgqueue-design.md`](https://github.com/datahub-project/datahub/blob/master/docs/pgqueue-design.md), `docker/quickstart/docker-compose.quickstart-profile.yml`, `metadata-service/gms-lite/README.md`, `docker/profiles/README.md`.
> 저장소 밖 정보(Cloud 요금제·SLA 수치, Helm 차트의 리소스 요청/제한 등)는 확인하지 못한 항목으로 7장에 따로 적었습니다.

## 1. 한눈에

- **DataHub Core**(오픈소스, Apache 2.0)는 **공짜**지만 **직접 굴려야** 합니다. 최소라도 DB + 검색 엔진 + (Kafka 또는 Postgres 큐) + GMS + 프론트엔드 + Actions + 업그레이드 잡이 필요합니다.
- **DataHub Cloud**는 **매니지드(관리형)** 입니다. Core 기능 전체에 옵저버빌리티, AI가 만든 컨텍스트, 도메인 에이전트용 scoped MCP 서버가 더해지고, MCP는 OAuth 로그인·플러그인으로 붙습니다. 대신 **요금·SLA는 저장소에 없어 확인하지 못했습니다**.
- 가장 작은 시작은 **노트북 quickstart**(문서 기준 **2 CPU·8GB RAM·2GB 스왑·13GB 디스크**)이고, 이때 **인증은 꺼져 있습니다**. 공유 배포로 가면 **인증을 켜고**, **역할(Admin/Editor/Reader)** → 필요하면 **정책(Policy)** → 자동화·에이전트용 **PAT** 순서로 권한을 설계합니다.

```mermaid
flowchart LR
    subgraph AUTHN[인증 — 누구인가]
        L[프론트 로그인<br/>Native · OIDC · JAAS] --> S[세션 토큰 24h]
        P[PAT<br/>Bearer 토큰] --> GMS
        O[OAuth 제공자 토큰]
        S --> GMS[GMS 인증 필터<br/>METADATA_SERVICE_AUTH_ENABLED]
        O --> GMS
    end
    subgraph AUTHZ[인가 — 무엇을 할 수 있나]
        GMS --> R[역할<br/>Admin · Editor · Reader]
        GMS --> POL[정책<br/>Platform · Metadata<br/>Privileges · Resources · Actors]
    end
```

## 2. DataHub Core vs DataHub Cloud

루트 README의 비교 표(기준 커밋):

| | DataHub Core | DataHub Cloud |
| --- | --- | --- |
| 실행 | **셀프호스팅**, Apache 2.0 | **관리형**, SLA 보장 |
| MCP | `/mcp` 내장 (**v1.10+**) | 내장. **OAuth 로그인**, Claude·ChatGPT·Codex 플러그인 |
| 포함 기능 | 리니지, 디스커버리, 거버넌스, **150+ 통합** | Core 전체 + **옵저버빌리티, AI 생성 컨텍스트, 도메인 에이전트용 scoped MCP 서버** |
| 시작 | quickstart | 무료 체험(datahub.com) |

- Cloud MCP 주소는 `https://<tenant>.acryl.io/mcp`, Core(로컬)는 `http://localhost:9002/mcp`입니다.
- Core는 "Apache License 2.0" 라이선스이고, README는 "수천 팀이 프로덕션에서 운영(Netflix·Visa·Etsy·Slack·Apple·Miro 등 3,000+ 조직)"이라고 밝힙니다.
- **확인 못 함**: Cloud 요금제·플랜별 한도·SLA 수치. 저장소 문서에는 없고 datahub.com에서 확인해야 합니다.

## 3. Core로 돌릴 때 — 최소 구성과 자원

### 3.1 세 가지 규모의 "최소"

| 시나리오 | 무엇이 뜨나 | 문서에 적힌 자원 기준 |
| --- | --- | --- |
| **노트북 체험**(`datahub docker quickstart`) | Compose **8개 서비스**: MySQL, OpenSearch, Kafka broker, `system-update`(업그레이드), GMS(내장 소비자), Frontend, Actions, AI 서비스 | "시험·확인된 구성" **2 CPU, 8GB RAM, 2GB 스왑, 13GB 디스크**. README도 "Docker (8GB RAM) and Python 3.10+" |
| **Kubernetes**(Helm) | GMS, MAE Consumer, MCE Consumer(선택), Frontend + 의존성 차트(Elasticsearch, Neo4j, MySQL, Kafka) | Minikube 기준 **7GB 이상 RAM** |
| **Docker 없는 로컬**(`gms-lite`) | GMS + 업그레이드 + **내장 OpenSearch**(공유 JVM, 기본 힙 4GB) | JDK 25, Python 3.10+, POSIX |

- quickstart Compose의 힙 설정: GMS `-Xms1g -Xmx1g`, Frontend `-Xms512m -Xmx512m`.
- 기동 의존: `system-update` 성공 → GMS healthy → Frontend·Actions.

### 3.2 외부 의존성 4가지와 선택지

| 의존성 | 기본 | 대안·제약 |
| --- | --- | --- |
| **문서 저장소** | MySQL(`mysql:8.2`) | Postgres·MariaDB 지원(Ebean). **Cassandra**는 있지만 `RestoreIndices`·`LoadIndices` **미지원**, ZDU 권장 안 함 |
| **메시징** | Kafka(`confluentinc/cp-kafka:8.2.2`) + 스키마 레지스트리(GMS 내장) | **pgQueue**(`DATAHUB_MESSAGING_TRANSPORT=pgqueue` + `DATAHUB_PGQUEUE_ENABLED=true`): Postgres가 Kafka·Schema Registry를 대신함. 같은 Avro 스키마·토픽 규칙·컨슈머 그룹. 단 처리량이 Postgres IOPS에 묶여 **"수천 건/초 수준"**까지 |
| **검색 인덱스** | OpenSearch **3.7.0**(현재 기본) | OpenSearch 2.x, Elasticsearch **8.17+**. ES 7.x 미지원, ES 9.x 비인증. OpenSearch 3은 `_id` 512B 제한으로 doc-id 해싱 사용 |
| **그래프 인덱스** | **Elasticsearch**(`GRAPH_SERVICE_IMPL=elasticsearch`, 인덱스 `graph_service_v1`) | Neo4j(`GRAPH_SERVICE_IMPL=neo4j`) |

### 3.3 서비스 목록(무엇이 운영 대상이 되나)

| 서비스 | 필수? | 비고 |
| --- | --- | --- |
| `datahub-gms` | **필수** | 포트 8080. quickstart는 소비자를 GMS 안에 내장해 돌림 |
| `datahub-frontend` | **필수**(UI) | 포트 9002. `/mcp`도 여기서 AI 서비스로 프록시 |
| `datahub-mae-consumer`, `datahub-mce-consumer` | quickstart는 GMS 내장 / 분리 가능 | 분리 시 각각 9091·9090 actuator |
| `pe-consumer` | 내장 기본 | PlatformEvent 소비 |
| `datahub-actions` | 선택 | 액션 파이프라인을 쓸 때. 이미지 `-slim` |
| `datahub-ai-service` | 선택 | MCP `/mcp` (v1.10+). 포트 9005 |
| `datahub-upgrade`(system-update) | **배포·업그레이드마다** | GMS보다 먼저 실행. SystemUpdate, RestoreIndices 등 |
| 모니터링(`docker/monitoring`) | 선택 | Prometheus |

## 4. 인증·권한 개요

### 4.1 인증 — 두 곳에서 확인

| 위치 | 방식 | 기본값·주의 |
| --- | --- | --- |
| **프론트엔드 로그인** | ① Native(아이디·비번) ② **OIDC SSO**(프로덕션 권장) ③ **JAAS** | JAAS 기본 `DummyLoginModule`은 **아무 아이디/비번 허용**. UI 기본 계정 `datahub`/`datahub`. 세션 토큰 **24시간** |
| **백엔드 GMS API** | JWT를 `Authorization: Bearer <token>`으로 | `METADATA_SERVICE_AUTH_ENABLED=true`로 켬. **quickstart는 `false`**, `env/docker/gms.env` 도커 기본은 `true` |

- 백엔드가 받는 토큰: **세션 토큰**, **PAT**, **OAuth 제공자 토큰**(Okta·Auth0·Azure AD 등의 JWT).
- Guest 인증은 **기본 꺼짐**. 켜면 익명 요청이 지정 사용자 권한으로 처리됨.
- 토큰 서명 키·솔트(`DATAHUB_TOKEN_SERVICE_SIGNING_KEY`, `DATAHUB_TOKEN_SERVICE_SALT`)는 직접 정하는 것이 권장되며, v1.5.0부터 기본값이 코드에서 제거됐습니다.

### 4.2 PAT(Personal Access Token) — 자동화·에이전트용

- **조건 2가지**: ① GMS 인증이 켜져 있어야 함 ② 사용자에게 `Generate Personal Access Tokens` 또는 `Manage All Access Tokens` 권한(정책으로 부여)이 있어야 함.
- **생성 경로**: **Settings > Access Tokens > Generate Personal Access Token**.
- **만료 옵션**(GMS 설정 `authentication.accessTokens.allowedDurations`, ISO-8601): 기본 `PT1H`, `P1D`, `P7D`, `P30D`, `P90D`, `P180D`, `P365D`. **무기한("Never")은 기본 비활성** — `ACCESS_TOKEN_ALLOW_NO_EXPIRY=true`로 다시 표시.
- **쓰는 곳**: REST·GraphQL 호출의 `Authorization: Bearer <token>` 헤더, 수집기 `datahub-rest` 싱크의 `token`, MCP 서버(`datahub-ai-service`는 **호출자의 PAT를 그대로 검증**해 그 사용자 권한으로 동작).
- PAT는 **그 사용자를 대표**합니다: 사용자에게 권한이 없으면 토큰도 401. 다른 사용자 이름으로 발급하려면 GraphQL 토큰 관리 API와 `Manage All Access Tokens` 권한이 필요합니다.

### 4.3 역할(Roles) — 가장 단순한 권한 묶음

문서는 **역할을 권한 관리의 기본(권장) 방법**으로 적습니다.

| 역할 | 뜻 |
| --- | --- |
| **Admin** | 플랫폼의 모든 일. 기본 `Admin` 역할에 `Manage Policies`가 있음 |
| **Editor** | 모든 메타데이터를 읽고 편집. 관리자 작업은 못 함 |
| **Reader** | 모든 메타데이터를 읽음. 기본적으로 편집·관리 불가 |

- 역할 관리(목록 보기·사용자 역할 변경)는 **Admin 또는 `Manage Policies`** 권한이 필요합니다.
- 역할이 지정된 초대 링크를 만들려면 **`Manage User Credentials` + `Manage Policies`**, 역할 없는 초대는 `Manage User Credentials`만.
- **VBAC(view-based access control)**가 켜져 있으면 **Admin·Editor·Reader 중 하나라도 있는 사용자는 모든 엔티티를 볼 수 있습니다**(역할이 가시성 제한을 덮어씀 — `policies.md#roles-and-vbac`).

### 4.4 정책(Policies) — "누가 무엇을 어느 자원에"

| 종류 | 구성 | 예 |
| --- | --- | --- |
| **Platform 정책** | Privileges + Actors | "데이터 플랫폼 팀은 사용자·그룹 관리, 분석 보기, 정책 관리 가능", "IT의 John은 새 사용자 초대 가능" |
| **Metadata 정책** | **Privileges(무엇을)** + **Resources(어떤 자원에)** + **Actors(누가: 사용자·그룹·역할)** | "Dataset 소유자는 문서 편집 가능, 태그는 불가", "Jenny는 모든 Dashboard의 태그 편집 가능" |

- 정책 생성: **Settings > Permissions > Policies > Create new Policy**. 정책을 만들려면 `Manage Policies` 권한이 필요하므로 Admins에게만 주라고 문서는 안내합니다.
- **가시성 제한** 정책을 만들려면 `policies.md`의 "Designing policies for view-based access control"을 먼저 읽으라고 문서는 안내합니다. 그룹·도메인·컨테이너 기준 패턴과 성능 주의·안티패턴, 정책 전파(`POLICY_CACHE_REFRESH_INTERVAL_SECONDS`, 로컬 기본 120초)가 정리돼 있습니다.
- **보조 자료**: 그룹 [`docs/authorization/groups.md`](https://github.com/datahub-project/datahub/blob/master/docs/authorization/groups.md), 역할 [`roles.md`](https://github.com/datahub-project/datahub/blob/master/docs/authorization/roles.md), 정책 [`policies.md`](https://github.com/datahub-project/datahub/blob/master/docs/authorization/policies.md)(91KB), [`access-policies-guide.md`](https://github.com/datahub-project/datahub/blob/master/docs/authorization/access-policies-guide.md).

### 4.5 그 밖의 경계

- 인증을 끈 상태에서 **AI 서비스 `/mcp`에 닿는 사람은 시스템 사용자**가 됩니다. 그래서 기본은 `localhost`·`127.0.0.1`만 허용(`DATAHUB_AI_ALLOWED_HOSTS`, `..._ORIGINS`)이고, 프론트엔드 뒤에 두려면 `DATAHUB_AI_TRUSTED_PROXIES`를 지정합니다.
- **Kafka에 직접 MCP를 쓰면 GMS의 접수 전 인가·검증을 건너뜁니다**(소비자는 시스템 컨텍스트로 처리). 그래서 Kafka 접근 권한(ACL)을 제한하라고 문서는 경고합니다.
- `AUTH_POLICIES_ENABLED=false`로 정책 생성을 끌 수도 있습니다(로컬 기본값은 주석 처리).

## 5. 도입 전에 정해야 할 것 — 체크리스트

| 결정 | 선택지 | 근거·기본값 |
| --- | --- | --- |
| 1. Core vs Cloud | 셀프호스팅 / 관리형 | 2장. Cloud 요금은 확인 못 함 |
| 2. 문서 저장소 | MySQL / Postgres / MariaDB / Cassandra | 3.2. 인덱스 재구축 도구는 Cassandra 미지원 |
| 3. 메시징 | Kafka + Schema Registry / **pgQueue**(Postgres) | 부품 수를 줄이려면 pgQueue(처리량 한계 있음) |
| 4. 검색 엔진 | OpenSearch **3.7**(현재 기본) / OpenSearch 2.x / Elasticsearch 8.17+ | ES 7 미지원, ES 9 비인증 |
| 5. 그래프 | **Elasticsearch**(기본) / Neo4j | 기본 ES면 부품 하나 줄어듦 |
| 6. 인증 | 끄기(로컬만) / 켜기 + OIDC SSO + 서명 키·솔트 지정 | 공유 배포는 반드시 켜기 |
| 7. 소스·오케스트레이터 | 소스 **90개 디렉터리**(README "150+ integrations"), Airflow·Dagster·GX·Prefect 플러그인, Spark 에이전트 | 05 문서 |
| 8. AI 에이전트 | `/mcp`(Core v1.10+), 포트 9005 / 프론트 경유 9002 | 08 문서. 인증 모드는 GMS를 따름 |
| 9. 운영 작업 | 업그레이드마다 `SystemUpdate`, 문제 시 `RestoreIndices`, 초기 대량 적재 `LoadIndices` | 07·09 문서 |

## 6. 비용

- **DataHub Core**: Apache 2.0 라이선스 — 소프트웨어 자체 비용은 없음. 비용은 인프라(DB·검색 엔진·Kafka/K8s)와 운영 인력.
- **DataHub Cloud**: 매니지드·SLA 보장이라고만 적혀 있음. **요금·플랜·한도 수치는 저장소에 없어 확인 못 함**.

## 7. 확인 못 한 부분

- DataHub Cloud 요금제·SLA 수치(저장소 밖 • datahub.com 확인 필요).
- Helm 차트(`acryldata/datahub-helm`)의 `values.yaml`에 적힌 **컴포넌트별 기본 CPU/메모리 request·limit** — 별도 저장소 파일을 확인하지 않음. 문서에 있는 것은 Minikube "7GB 이상 RAM"뿐.
- 운영 규모(자산 수별) 권장 하드웨어 사이징 — 저장소 문서에서 확인하지 못함. 아키텍처 문서는 "LinkedIn 등 프로덕션에서 자산 1,000만+, 관계 O(10억) 검증"이라는 규모만 말함.
- DataHub Cloud가 제공하는 "옵저버빌리티·AI 생성 컨텍스트·scoped MCP 서버"의 구체 기능 목록·가격 — 이 저장소에는 이름만 있음.

## 8. 참고 자료

| 자료 | 링크 |
| --- | --- |
| 루트 README(Core vs Cloud, quickstart) | <https://github.com/datahub-project/datahub/blob/master/README.md> |
| Quickstart(자원 요구사항) | <https://github.com/datahub-project/datahub/blob/master/docs/quickstart.md> |
| Docker 프로필 | <https://github.com/datahub-project/datahub/blob/master/docker/profiles/README.md> |
| Kubernetes 배포 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/kubernetes.md> |
| gms-lite | <https://github.com/datahub-project/datahub/blob/master/metadata-service/gms-lite/README.md> |
| pgQueue 설계 | <https://github.com/datahub-project/datahub/blob/master/docs/pgqueue-design.md> |
| 인증 개요 | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/README.md> |
| 인증 개념 | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/concepts.md> |
| PAT | <https://github.com/datahub-project/datahub/blob/master/docs/authentication/personal-access-tokens.md> |
| 인가 개요 | <https://github.com/datahub-project/datahub/blob/master/docs/authorization/README.md> |
| 역할(Roles) | <https://github.com/datahub-project/datahub/blob/master/docs/authorization/roles.md> |
| 정책 가이드 | <https://github.com/datahub-project/datahub/blob/master/docs/authorization/access-policies-guide.md> |
| 정책 전체 목록 | <https://github.com/datahub-project/datahub/blob/master/docs/authorization/policies.md> |
| 그룹 | <https://github.com/datahub-project/datahub/blob/master/docs/authorization/groups.md> |
| 환경변수 기준표 | <https://github.com/datahub-project/datahub/blob/master/docs/deploy/environment-vars.md> |
