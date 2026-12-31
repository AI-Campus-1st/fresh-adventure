# fresh-adventure — Technology Stack (TECHSTACK)

| Item | Value |
| --- | --- |
| Document | TECHSTACK.md |
| Status | **APPROVED** (v0.9) |
| Version | 0.9 |
| Date | 2026-12-23 |
| Approved by | v0.9: team agreement (main issue #104); agreed in main issue #205 by 이선진, 지혜인, 김한승; recorded by 김민지 (document owner). v0.8: team agreement (main issue #104); agreed in main issue #139 by 이선진 (change author), 지혜인, 김민지 (document owner), 김한승; recorded by 김민지. v0.7: team agreement; agreed in data issue #58 by 이선진, 지혜인, 김한승; recorded by 김민지 (document owner). v0.6: GitHub Approve on PR #103 by 이선진, 김민지, 김한승. Earlier versions: revision history |
| Approval date | 2026-12-31 (v0.9); 2026-12-16 (v0.8); 2026-12-10 (v0.7; v0.6 also 2026-12-10) |
| Document owner | 김민지 (TEAM_ROLES §5) |
| Consulted | 김한승 (backend, AI), 지혜인 (frontend), 이선진 (KOSIS·KAMIS collectors, BS03 formulas) |
| Source | [PTS v1.0](../planning/PTS.md) §18–§19; [proposal v5.2](../proposal/proposal_v5.2.md); [RULES](../../RULES.md) §7, §9; [conventions](../conventions.md) v0.4 §4, §5; [DECISION_LOG](../DECISION_LOG.md) D-001, D-002, D-005, D-008; [TEAM_ROLES](../planning/TEAM_ROLES.md) §5.1; [ROADMAP](../management/ROADMAP.md) v0.5; [MVP](../planning/MVP.md) v0.4 (DRAFT, reference) |

> This document records the technologies for each layer. Proposed items were approved in v0.3 (2026-12-07), and the items proposed in v0.4, v0.5, v0.6, v0.7, v0.8, and v0.9 with those versions (2026-12-08, 2026-12-09, 2026-12-10, 2026-12-10, 2026-12-16, 2026-12-31). [Open] items are not installed or initialized until their own approval (§7).
>
> TECHSTACK is phase 3 in TEAM_ROLES §5.1, the same phase as MVP and PRD. Items that depend on the MVP scope (retrieval store, embedding model; the LLM provider until v0.9) are marked **[Open]** and are decided after the MVP scope is set and before the related feature is built. MVP v0.4 (DRAFT) is the current reference; [Open] items that depend on it stay open until MVP approval. Deployment items (deployed database, frontend hosting) are also **[Open]** and are decided in W3–W5; there is no single deployment owner, each member deploys (R21, team decision 2026-12-21). The capstone guide's deployment requirement was confirmed by 김한승 on 2026-12-07. ROADMAP v0.5 sets approval before page implementation (by 12/13).
>
> This document only decides **which technologies are used**. Procedures, verification criteria, and policies are set in their owner documents; this document links to them (CLAUDE.md rule 7).

---

## Korean Summary

- 이 문서는 레이어별 기술 선택을 기록한다. Proposed 항목은 v0.3에서 승인됐고(2026-12-07), v0.4·v0.5·v0.6·v0.7·v0.8·v0.9에서 제안된 항목은 각 버전과 함께 승인됐다(2026-12-08, 2026-12-09, 2026-12-10, 2026-12-10, 2026-12-16, 2026-12-31). [Open] 항목은 승인 전에 설치·초기화하지 않는다.
- **제안:** Python(수집·전처리·분석), PostgreSQL + psycopg(DB), FastAPI + Uvicorn(백엔드), React + TypeScript + Vite, Node.js 24 LTS·npm(프런트엔드), Apache ECharts(차트), Docker Compose(로컬 실행), AWS EC2(배포, 가이드 확인됨: 김한승, 2026-12-07).
- **로컬 실행(v0.5, 2026-12-09 회의·승인):** 공유 Compose는 data 저장소에 두고, 4개 저장소를 한 폴더에 나란히 clone해 상대경로로 연결한다. DB 하나(`fresh_adventure`)를 같이 쓰고, 마트 테이블은 data 저장소 `sql/schema/`, 백엔드 앱 테이블은 be 저장소 `migrations/`에서 관리하고 서로의 테이블은 바꾸지 않는다. 백엔드는 마트를 읽기만 하고 앱 테이블은 읽기·쓰기 한다. 이는 DB 사용자를 나눠 권한(GRANT)으로 지킨다. 통합 실행은 Compose 파일 옆 `.env` 하나를 쓰고, 저장소별로 따로 실행할 때는 각 저장소의 `.env`를 쓴다(키 이름은 같음). DB 접속 주소는 Compose 안에서는 `db:5432`, 노트북에서는 `localhost:5433`으로 다르다. 커밋은 `.env.example`(변수 이름만)만 한다. 백엔드·프런트엔드 서비스는 각 담당이 추가·테스트하고 김민지가 리뷰한다.
- **프런트엔드 단위 테스트(v0.6, 2026-12-10 승인):** Vitest. 차트 어댑터(API 응답 → 차트 props)를 단위 테스트로 확인하기 위해 앱 골격과 함께 넣는다(fe #20, #22). 사용자 흐름 테스트(Playwright 후보)와 코드 품질 도구는 계속 [Open].
- **EDA 개발 도구(v0.7, 2026-12-10 승인, data #58):** `ipykernel`, `matplotlib`. BI01 노트북용으로 data 저장소 `requirements-dev`에만 넣고, 배포·`mart-load` 이미지에는 넣지 않는다. `jupyterlab`은 넣지 않는다.
- **RAG 문서(v0.8, 2026-12-16 승인):** DA4 결정을 2026-12-14에 기록했다(DATA_FEASIBILITY v0.3 4.8절, data PR #75). 법령·고시 4개, 농식품부 공공누리 1유형 보도자료, 팀 지표 설명 절만 쓰고, 농안법과 4유형·표시 없는 문서는 뺀다. 김한승 리뷰나 TEAM_ROLES v0.11 승인 뒤 확정한다.
- **데이터 자동 갱신(v0.9, main #171, 2026-12-21 네 명 합의):** 손으로 하던 수집·갱신을 **cron**으로 돌린다. 데이터랩 키 보유자(김민지)의 서버 한 곳에서만 수집 → 확인 → 지표 → 마트 → DQ01 → 적재를 `scripts/pipeline/run_refresh.py`(표준 라이브러리) 하나로 돌리고, 다른 배포는 그 마트 CSV를 받아 적재한다. 주기는 데이터랩 주 1회, 정산정보·KAMIS 월 1회(그달이 끝난 뒤). 멈출 때는 cron을 끄고 날짜를 #171에 적는다(V4 시험 중, 1/4 동결 뒤). 실패는 로그로 확인하고, 실패하면 이전 마트가 그대로 남는다. EventBridge·Lambda 같은 관리형 스케줄러는 계속 쓰지 않는다(§5).
- **LLM (v0.9):** OpenAI `gpt-6.2-sol`로 정했다(김한승, main #157, 2026-12-17). 백엔드에서만 부르고 모델 이름은 `LLM_MODEL`에서 읽는다.
- **[Open]:** RAG 저장소·임베딩은 DA4 확인 후 RAG 구현 전, 배포 구성·프런트엔드 호스팅은 W3–W5에 정한다. AWS 배포는 한 사람이 맡지 않고 각자 한다(R21, 2026-12-21 팀 결정, ROADMAP).
- **쓰지 않음:** 판매·수요 예측용 ML 라이브러리(Prophet, LightGBM 등). PTS가 예측을 범위 밖으로 정했다.
- 키는 환경변수로만 다루고, LLM은 백엔드에서만 호출한다. 데이터랩 원본 수치는 외부 LLM에 보내지 않고 파생 지표만 보낸다. 정산정보는 AI 활용까지 가능함을 확인했다(BUSINESS_ANALYTICS §3.2, DA3). 이용 조건이 확인되지 않은 출처의 외부 전송은 DATA_FEASIBILITY에서 확인한 뒤 정한다.

---

## 1. Purpose and Scope

This document records the technologies used by the four repositories and the reason for each choice. It covers:

- languages and runtimes,
- data collection, storage, and processing,
- backend, AI, and frontend layers,
- local runtime and deployment,
- collaboration tools,
- test tools.

The following are set in other documents and are not duplicated here.

| Content | Owner document (owner) |
| --- | --- |
| System structure, data flow, ETL run order, deployment topology | ARCHITECTURE (김민지) |
| Tables, columns, keys, data quality rules | DATA_SPEC, ERD (김민지) |
| Source usage terms (storage, processing, external transfer) | DATA_FEASIBILITY (김한승) |
| Screen and feature scope; report storage and output scope | MVP, PRD (김한승) |
| AI tool calls, response validation, evidence linking | AI_CONTEXT (김한승) |
| Verification methods, pass criteria, AI evaluation sets | TEST_PLAN, AI_EVALUATION (김한승) |
| API contracts | API_SPEC (김한승) |
| Simulation formulas | [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) BS03 (이선진) |

## 2. Decision Basis

The choices follow these constraints.

| Constraint | Source |
| --- | --- |
| Independent public data only; reproducible pipeline with raw and processed data separated | PTS §12.1, §18 |
| Docker and AWS EC2 deployment | PTS §18; capstone guide confirmed (김한승, 2026-12-07): Docker required, AWS EC2 specified |
| Data analysis integrated with AI, including RAG with source attribution | PTS §18 |
| AI techniques, model provider, vector database, and orchestration are decided in TECHSTACK and ARCHITECTURE | PTS §19.2 |
| No forecasting of sales, demand, or cost | PTS §7, §12.1 |
| Four independent repositories; no submodules or parent repository; proportionate implementations | RULES §7, D-002 |
| Secrets only in local `.env` or runtime environment variables; never in frontend code | RULES §9, conventions §4 |
| Claude Code as the AI coding tool | D-001 |

## 3. Stack Overview

| Layer | Technology | Status | Owner |
| --- | --- | --- | --- |
| Language (data, backend) | Python 3.13 | Proposed | 김민지 |
| Language / runtime (frontend) | TypeScript, Node.js 24 LTS, npm (`package-lock.json` committed) | Proposed (issue #44) | 지혜인 |
| Dependency management (Python) | pip; `requirements.in` (direct) and `requirements.txt` (full pinned list); dev tools in `requirements-dev.in` / `requirements-dev.txt` | Proposed (issue #56) | Repository owners |
| Data collection | Python scripts with `requests`; standard library where possible | **In use** (data repository `scripts/`) | Collector owners |
| Data processing and analysis | Python; `pandas` for preprocessing and marts | Proposed | 김민지, analytical owners |
| EDA (development only) | `ipykernel`, `matplotlib` in the data repository `requirements-dev` (§4.3) | Approved in v0.7 (data issue #58) | 김민지 |
| ETL runs | Python CLI, `logging` | Proposed | 김민지 |
| Raw data storage | Local files under `data/raw/` (not in Git); object storage for deployment | In use (local); deployment storage Proposed | 김민지 |
| Database | PostgreSQL | Proposed | 김민지 (schema), 김한승 (data access) |
| DB driver, access, migrations | psycopg, SQLAlchemy, Alembic | Proposed | 김한승 (data-repository loading with 김민지) |
| Backend API | FastAPI, Uvicorn | Proposed | 김한승 |
| LLM provider and model | OpenAI, `gpt-6.2-sol` (backend only, from `LLM_MODEL`) | Decided (main #157, 2026-12-17) | 김한승 |
| Retrieval store (RAG) | **[Open]** — candidate: `pgvector` in the same PostgreSQL | After the MVP scope and DA4, before RAG work | 김한승 |
| Frontend framework | React, Vite | Proposed (issue #44) | 지혜인 |
| Chart library | Apache ECharts | Proposed (issue #44) | 김민지 |
| Test tools | pytest, FastAPI TestClient (Python); frontend unit: Vitest (§4.7); frontend user flows: **[Open]**, candidate Playwright | Proposed (Python); frontend unit approved in v0.6; user flows [Open] | Each owner |
| Local runtime | Docker and Docker Compose | Proposed | 김민지 (shared Compose), component owners |
| Deployment | AWS EC2 with Docker | Proposed; no single owner (R21, 2026-12-21) | Each member (R21) |
| Collaboration | GitHub (Issues, PRs), Claude Code, Notion (WBS) | **In use** | All |

## 4. Layers

### 4.1 Language and Runtime

- Data and backend use **Python 3.13**, pinned in dependency files, virtual environments, and Docker images.
- **Dependencies (issue #56):** the data and backend repositories each use pip with:
  - `requirements.in`: direct dependencies only, edited by hand. Includes `requests`, `python-dotenv`, and `openpyxl`, which the existing collectors use.
  - `requirements.txt`: all direct and indirect dependencies with exact versions, generated by `pip freeze` in a clean virtual environment inside a `python:3.13` container (Linux, as in deployment). Not generated on local Windows or macOS.
  - `requirements-dev.in` / `requirements-dev.txt`: development tools such as `pytest` and `ruff`; not installed in deployment images. `requirements-dev.txt` is generated in the same environment after installing `requirements.txt` and then `requirements-dev.in`, so shared indirect dependencies keep the same versions.
  - Updates: the repository owner (data 김민지, backend 김한승) regenerates the files and commits them in the same PR as the `requirements.in` change.
  - If reviewing changes to the full list becomes hard, move to pip-tools (`pip-compile`) with the same files. uv is considered only if needed.
- The frontend uses **Node.js 24 LTS** with **npm**; `package-lock.json` is committed to pin dependencies (proposed by 지혜인, issue #44). Node.js 24 is chosen over 26 for longer-tested library compatibility within the project schedule. After approval, the fe repository pins the version in `.nvmrc` (`24`) and `package.json` `engines.node` (`>=24 <25`), and the Docker build uses a `node:24` image whose build output is served by Nginx.

### 4.2 Data Collection

| Item | Decision |
| --- | --- |
| Collectors | Python scripts, one folder per source in `fresh-adventure-data/scripts/` (settlement, KAMIS, standard codes, KOSIS). Already in use |
| HTTP | `requests`; standard library `urllib` is acceptable for small collectors (KOSIS uses it) |
| Reliability | Request timeouts, limited retries, `logging` of errors and collection time; API call limits respected |
| Keys | Read from the repository `.env` (`DATA_GO_KR_SERVICE_KEY`, `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`, `KOSIS_API_KEY`). Never printed or logged |
| Raw output | `data/raw/{source}/`, excluded from Git (`data/**` in `.gitignore`) |
| Processed output | `data/processed/{source}/`, excluded from Git |
| New periods | 정산정보 and KAMIS collectors fetch only months that have ended and are not collected yet (data PRs #101, #102); the DataLab collector fetches again in full up to the last complete week, because each request is scaled to its own maximum (data repository `scripts/pipeline/README.md`) |
| Refresh run | `scripts/pipeline/run_refresh.py` in the data repository, standard library only (main issue #171; data PRs #94, #99, #105): optional collection (`--fetch`) → collection check → indicators → marts → DQ01 → optional load (`--load`). It calls the owners' scripts unchanged. The first failing step stops the run and restores `data/processed/` and `data/mart/`; the load is one transaction. Log `data/interim/refresh/refresh_<start time>.log` with counts and derived values only; a lock file stops a second run |
| Schedule | **cron** on one server, the DataLab key holder's (김민지; main issue #171, agreed by all four members 2026-12-21): DataLab weekly; 정산정보 and KAMIS monthly, after the month ends. Other deployments do not collect; they load the mart CSV files built there. Paused by turning cron off, with the dates recorded in main issue #171 (V4 test, and after the 1/4 freeze). Until the server is ready, `run_refresh.py` is run by hand. cron times **[Open]** (김민지, with the server); status Proposed (main #171) |
| DataLab | Terms reviewed (proposal v3.4 5-7; conventions §4). 김민지 is the sole key holder and caller. Collector in the data repository `scripts/datalab/` (data PR #14, merged 2026-12-07): weekly Shopping Insight and Search Trend, monthly Shopping Insight by age. Raw values are not committed. |

Sources and their usage terms are decided in DATA_FEASIBILITY, not here.

### 4.3 Processing and Analysis

- **`pandas`** for preprocessing, joins, and mart tables. Current analysis scripts (BS01, BS02) compute with the standard library, without `pandas`, and stay as they are; BS01 (`make_bs01_k10.py`) loads the collection module `national_fetch.py`, so running it needs `requests` and `python-dotenv`. New processing code may use `pandas`.
- Statistics needed by the analysis specifications (for example coefficient of variation) are computed with the standard library or `pandas`. No additional statistics package is added until an analysis specification needs one.
- ETL runs as a **Python CLI** that can be run and re-run manually, logging counts, failure reasons, and run time with `logging`. Secrets and raw values are not logged. The same scripts run in order from `run_refresh.py`, by hand or from cron (§4.2).
- Database loading uses psycopg and SQLAlchemy. Mart loading (data repository `scripts/mart/load_marts.py`) uses psycopg with PostgreSQL `COPY` in one transaction.
- Code moves from `scripts/` into the package `src/fresh_adventure_data/` when the structure is approved (data repository README).
- ETL order, deduplication keys, transaction scope, and data quality rules are set in ARCHITECTURE and DATA_SPEC.
- **EDA development tools (v0.7, data issue #58):** `ipykernel` and `matplotlib`, in the data repository `requirements-dev` only, for the BI01 notebooks in `notebooks/exploration/`. They are not installed in deployment or `mart-load` images, and `jupyterlab` is not added. For EDA, `pandas` is also a development dependency until processing code uses it.

### 4.4 Storage

| Item | Decision | Status |
| --- | --- | --- |
| Database engine | **PostgreSQL** | Proposed |
| DB driver | psycopg | Proposed |
| Data marts | PostgreSQL relational tables and SQL queries | Proposed |
| Local database | PostgreSQL container in the shared Docker Compose (D21), data kept in a Docker volume | Proposed |
| Database layout | One database (`fresh_adventure`) shared by the pipeline and the backend. Mart tables are defined in the data repository (`sql/schema/`) and loaded by its load step; backend application tables are defined in `fresh-adventure-be/migrations/` (§4.5). Each side changes only its own tables. The backend has read-only access to mart tables and read-write access to its application tables (team meeting, 2026-12-09). This is enforced by separate database users: the pipeline user owns and loads the mart tables; the backend user has only `SELECT` on them and creates and writes its application tables (`GRANT`; where the user and grant setup lives is set in ARCHITECTURE) | Proposed |
| Deployed database | AWS RDS for PostgreSQL, or PostgreSQL on the EC2 host; backup and restore decided with it | **[Open]** — decided by the members; each member deploys (R21, 2026-12-21) |
| Raw files (deployment) | AWS S3 (`S3_RAW_BUCKET` in `.env.example`), only for data whose storage is permitted | Proposed; to be reviewed with the deployment design |

Why PostgreSQL: relational marts and result tables fit the analysis outputs; it was the planned database since proposal v3.4; and `pgvector` can hold RAG embeddings in the same database if chosen (§4.6).

Where raw and processed data are stored after deployment is decided with ARCHITECTURE (conventions §5).

### 4.5 Backend

| Item | Decision | Status |
| --- | --- | --- |
| Framework | **FastAPI** | Proposed (matches the existing `fresh-adventure-be/app/` layout: `api/v1`, `services`, `repositories`, `schemas`, `ai`) |
| ASGI server | Uvicorn | Proposed |
| Validation | Pydantic (with FastAPI) | Proposed |
| DB access | SQLAlchemy, psycopg | Proposed |
| Migrations | Alembic (`fresh-adventure-be/migrations/` exists), for backend application tables only; mart tables are defined in the data repository (§4.4). Because the database is shared, `env.py` limits autogenerate to application tables (`include_object`), so it never drops or alters mart tables | Proposed |
| Tests | `pytest`, FastAPI TestClient (`tests/unit`, `tests/integration`, `tests/api` exist) | Proposed |
| CORS | Allow only `FRONTEND_ORIGIN` | Proposed |

The backend owns the simulation calculation function and the AI endpoints (TEAM_ROLES). API contracts are written in API_SPEC.

**Introduction Simulation (proposal v5.2 §4-1)**

- Technologies: a pure Python function, `decimal.Decimal` for amounts, Pydantic for input validation, pytest for tests.
- It calculates only from MD-entered assumptions; the LLM does not create values. KAMIS market prices are shown only as reference values and are never auto-filled. Results do not affect the Sourcing Grade.
- Formulas, rounding, and input ranges are set in BUSINESS_ANALYTICS BS03 (이선진); the API shape in API_SPEC. Whether results are stored is decided in PRD. The Introduction Review Record is decided after the 12/18 first demonstration (MVP v0.4 §3).

### 4.6 AI Layer

| Item | Decision | Status |
| --- | --- | --- |
| LLM provider and model | **OpenAI, `gpt-6.2-sol`** (김한승, main issue #157, 2026-12-17), called through the Responses API in the backend (`app/ai/llm/client.py`); the model name comes from `LLM_MODEL`. Criteria used: data-handling terms for prompts, Korean output quality, structured output and tool-calling support, cost within the team budget | Decided 2026-12-17 (main issue #157) |
| Where the LLM is called | **Backend only.** Keys in `LLM_API_KEY` and `LLM_MODEL` (backend `.env`); never in the frontend | Proposed |
| Data sent to the LLM | DataLab raw values are never sent; derived indicators only (`AI_EXCLUDE_DATALAB` setting kept on). 정산정보 terms permit AI use ([BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) §3.2, DA3). External transfer of sources whose terms are not yet confirmed is decided after DATA_FEASIBILITY confirms them. MVP v0.4 §5 also proposes keeping absolute supplier amounts and unrestricted commercial free text out of LLM inputs (effective on MVP approval) | Proposed (proposal v3.4 §5-7; be repository CLAUDE.md) |
| LLM permissions | No arbitrary SQL execution or database writes by the LLM; it calls only tool functions defined by the backend | Proposed |
| Response validation | Pydantic validation of tool inputs and structured responses | Proposed |
| Call limits | Call timeout; output length, call count, and cost limits. Values are set in AI_CONTEXT. MVP v0.4 §6 requires an enforceable spending limit before live use | Proposed |
| Retrieval store | **[Open]**. Candidate: `pgvector` extension in the same PostgreSQL, to avoid a separate service | After the MVP scope and DA4, before RAG work |
| Embedding model | **[Open]**. Chosen for RAG; the LLM provider is OpenAI (v0.9) | After DA4, before RAG work |
| Orchestration | Direct SDK calls with the backend's own tool functions first. A framework is added only if MVP needs one | Proposed |
| RAG documents | Only documents whose usage rights are confirmed (DA4). No document collection or embedding before then | DA4 decision recorded on 2026-12-14 (DATA_FEASIBILITY v0.3 §4.8, DRAFT; data PR #75): four statutes and notices (원산지표시법, 농수산물 품질관리법, 농산물 표준규격, 식품표시광고법), MAFRA KOGL type-1 press releases, and the team's indicator sections; 농수산물 유통 및 가격안정에 관한 법률 and type-4 or unmarked documents excluded. Final after 김한승's review or the approval of TEAM_ROLES v0.11 (DATA_FEASIBILITY §4.8). Collection follows the manifest and collection methods in DATA_FEASIBILITY §4.7. If the corpus is not collected at the first demonstration, AI answers use approved analysis only and mark document-dependent requests as unavailable. This mode does not meet the final V7 (RAG) requirement |

The LLM interprets requests and explains results. It does not create, calculate, or change numbers, grades, or simulation inputs (PTS §7.4, §9.1). Tool-call flow, evidence linking, handling of insufficient evidence, and briefing summaries are set in AI_CONTEXT and MARKETING_ANALYTICS.

### 4.7 Frontend

| Item | Decision | Status |
| --- | --- | --- |
| Framework | **React with Vite** (single-page app). Chosen by 지혜인 (issue #44): the `fresh-adventure-fe/src/` layout (`app`, `pages`, `components`, `hooks`, `services/api`) is already component-based; `vite build` produces static files that can be served from the same EC2 host. Not chosen: Next.js (no server rendering needed; adds a Node server), Streamlit (does not fit the separate FastAPI backend or the planned screen layouts), Vue and vanilla JS (no advantage over React for this repository) | Proposed |
| Language | **TypeScript**, so that screen types follow the API_SPEC responses | Proposed |
| Chart library | **Apache ECharts** (Apache License 2.0). Chosen by 김민지 with 지혜인 (issue #44): line, bar, and heatmap charts (planned use: the BS02 item × month price index heatmap, [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) §4.8, output added in data PR #11); zoom over long weekly series such as MK01 (2017–2026) with several items overlaid; accessible labels (`aria`). Only the needed chart modules are imported to keep the bundle small. Not chosen: Recharts (basic charts; a heatmap would need another library) | Proposed |
| Unit tests | **Vitest**. Chosen by 지혜인 (fe #22): it reuses the Vite configuration and TypeScript handling, so no separate test build is set up; first use is the chart adapter unit tests in `tests/unit/` (API response → chart props, fe #20; verification criteria in TEST_PLAN). Added as a development dependency with the app skeleton. A browser-like test environment (for example jsdom) and component testing libraries are added only when a test needs them. Not chosen: Jest (needs its own TypeScript and module transform setup alongside Vite) | Proposed (v0.6) |
| User-flow tests | Candidate: Playwright. Decided when user-flow tests are planned in TEST_PLAN | [Open] |
| API base URL | `VITE_API_BASE_URL` (Vite exposes only `VITE_`-prefixed variables to the client). The fe `.env.example` currently uses `API_BASE_URL` and is renamed after approval. No keys in the frontend | Proposed |
| Prototype | `prototype/` (HTML, CSS, vanilla JS, synthetic data) stays as a reference only | In place |

Screens show the values returned by the backend API and do not recalculate grades or indicators. BI verification methods (for example DB, API, and screen value checks) are set in TEST_PLAN.

### 4.8 Local Runtime and Deployment

| Item | Decision | Status |
| --- | --- | --- |
| Containers | Docker | Proposed (PTS §18) |
| Local orchestration | **Docker Compose**, one shared file (D21, 김민지): PostgreSQL and pipeline services first. The pipeline service `mart-load` runs the mart load once after the database is healthy, from a `python:3.13-slim` image with `requirements.txt` (data PR #40); backend and frontend services added and tested by their owners and reviewed by 김민지. The backend runs from its own Dockerfile; the frontend runs locally during development and in Compose (behind Nginx) for integrated runs (team meeting, 2026-12-09) | Proposed |
| Compose location | The data repository (`fresh-adventure-data/compose.yaml`). The four repositories are cloned side by side in one folder, and Compose refers to the others by relative paths (for example `../fresh-adventure-be`). The four independent repositories stay; no parent Git repository is created. Integrated runs use one `.env` next to the Compose file; a repository run on its own uses its own `.env` (for example the backend `LLM_API_KEY`, §4.6, and the frontend `VITE_API_BASE_URL`, §4.7), with the same key names. The database address differs by where the code runs: `db:5432` inside Compose, `localhost:5433` from the host, so `DB_HOST` and `DB_PORT` (or a `DATABASE_URL` built from them) differ between the two; port assignment is set in ARCHITECTURE. Only `.env.example` (key names) is committed (team meeting, 2026-12-09) | Proposed |
| Deployment | AWS EC2 with Docker. Candidate: a single EC2 host with Docker Compose, with Nginx and HTTPS if needed | Proposed (PTS §18; capstone guide confirmed by 김한승, 2026-12-07); each member deploys (R21, 2026-12-21) |
| Frontend hosting | **[Open]**. Same EC2 host, or static hosting (for example S3 with CloudFront, as in proposal v3.4). The frontend owner prefers the same EC2 host behind Nginx (issue #44) | 지혜인 (frontend static hosting, J14) |
| Database access | The deployed database is not exposed publicly | Proposed |
| Cost control | Run AWS resources only when needed; set an AWS Budgets alert. Check remaining costs such as EBS and S3 after stopping EC2. An alert is not a spending cap | Proposed |

Compose run order, health checks, and migration and load checks are set in ARCHITECTURE.

### 4.9 Collaboration and Tooling

| Item | Decision | Status |
| --- | --- | --- |
| Version control | GitHub, four repositories; Issues and PRs (conventions) | In use |
| AI coding tool | Claude Code; CLAUDE.md per repository (D-001) | In use |
| Task tracking | Notion WBS (PM: 지혜인) | In use |
| Secrets | Local `.env` and runtime environment variables only; `.env.example` holds key names | In use |
| Code quality tools | Ruff (Python) and ESLint (frontend), added if needed after the runtime is set | [Open] |

### 4.10 Sourcing Report and Proposal

Technology candidates for proposal v5.2 §4-4 (sourcing report, and a proposal generated only on request). MVP v0.4 makes Reports (F5) and on-request proposals (F6) P0. Storage scope, export, and whether to use sign-in or a shared team workspace are decided in PRD (MVP v0.4 §6, §11).

| Item | Technology | Status |
| --- | --- | --- |
| Question and analysis records | PostgreSQL, FastAPI | Proposed; storage scope [Open] |
| Proposal generation | Only on user request: LLM SDK with a backend template, using verified analysis results | Proposed |
| Display format | HTML or Markdown, rendered safely | [Open] |
| File export | Browser print or PDF, if needed | [Open] |

## 5. Not Adopted

| Technology | Reason |
| --- | --- |
| Forecasting libraries (Prophet, LightGBM, and similar) from proposal v3.4 | PTS excludes sales, demand, and cost forecasting |
| Weather, production, and customs data pipelines | Not data sources (D-005; TEAM_ROLES §8.2) |
| Managed scheduler services (EventBridge, Lambda) from proposal v3.4 | Not needed: the refresh runs from cron on one server (§4.2, main issue #171). Until v0.8 the data was refreshed by hand and no scheduler was used |
| Git submodules or a parent repository | RULES §7, D-002 |

## 6. Open Items

| # | Item | Decided by | When |
| --- | --- | --- | --- |
| 1 | Frontend framework, language, and runtime: proposed in §4.1 and §4.7 — React, TypeScript, Vite, Node.js 24 LTS, npm (issue #44) | 지혜인 | Proposed 2026-12-07 (binding on approval) |
| 2 | Chart library: proposed in §4.7 — Apache ECharts (issue #44) | 김민지 with 지혜인 | Proposed 2026-12-07 (binding on approval) |
| 3 | Embedding model (LLM provider and model decided in v0.9: OpenAI `gpt-6.2-sol`, main issue #157) | 김한승 | After DA4, before RAG work |
| 4 | Retrieval store (`pgvector` or other) | 김한승 | After the MVP scope and DA4, before RAG work |
| 5 | Deployed database (RDS or PostgreSQL on EC2) and frontend hosting | Each member (R21, 2026-12-21); frontend static hosting 지혜인 (J14) | W3–W5 |
| 6 | Confirm the capstone guide's deployment requirement (Docker, AWS EC2) | 김한승 (PTS owner) | Confirmed 2026-12-07 (Docker required, AWS EC2 specified, no frontend constraint; #45) |
| 7 | Move the DataLab collector script into the data repository (data repository PR #14) | 김민지 | Done 2026-12-07 |
| 8 | Dependency pinning method: proposed in §4.1 — `requirements.in` plus a full `pip freeze` list built on Linux, dev files separate (issue #56) | 김민지, 김한승 | Proposed 2026-12-07 (binding on approval) |
| 9 | Shared Compose location and repository linking: proposed in §4.8 — data repository, side-by-side clones with relative paths (team meeting, 2026-12-09) | 김민지 with component owners | Proposed 2026-12-09 (binding on approval) |
| 10 | Report storage and output scope; whether authentication is needed | PRD (김한승), with backend and frontend | After the MVP scope, before the related work |
| 11 | Frontend test tools and code quality tools. Unit tests: proposed in §4.7 — Vitest (fe #22). User-flow tests and code quality tools remain open | 지혜인 (frontend); each owner | Unit tests approved 2026-12-10 (v0.6); the rest after the related need is set |
| 12 | Refresh server and cron times; switch from manual runs to cron (§4.2) | 김민지 | 12/30–12/31, or the day the server is ready (main issue #171) |

## 7. Approval

- Only **Proposed** items approved after team review become binding. **[Open]** items stay open and are filled in later versions after the MVP scope and each prerequisite are confirmed.
- The common stack may be reviewed and approved before MVP. Open technologies are not installed or initialized before their own decision and approval.
- After approval: dependency files and Docker images use the approved versions; the shared Docker Compose (D21) is added.

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-07 | 김민지 | Initial draft: stack overview, layers (language, collection, processing, storage, backend, AI, frontend, runtime and deployment, collaboration), not-adopted list, open items |
| 0.2 | 2026-12-07 | 김민지 | Decision timing made specific; tools added (psycopg, Uvicorn, ETL CLI and logging, Pydantic response validation, Vitest and Playwright candidates, Ruff and ESLint); frontend and chart candidates; DataLab status corrected; LLM data transfer aligned with the existing rule (derived indicators only); simulation and report technologies; Compose location, deployment candidate, cost control. Procedures and verification criteria linked to their owner documents (ARCHITECTURE, DATA_SPEC, AI_CONTEXT, TEST_PLAN, PRD); Python 3.13 agreed by the team (all members installed). Frontend React + TypeScript + Vite, runtime Node.js 24 LTS with npm, and chart library Apache ECharts proposed (issue #44); API base URL variable `VITE_API_BASE_URL`; frontend test tools kept [Open]. Review fixes: LLM data-transfer source corrected to proposal v3.4 §5-7; 정산정보 AI use confirmed (DA3); DataLab collector move (data PR #14); D-008 and conventions v0.4 added to sources; BS01 runtime dependencies (`requests`, `python-dotenv`) stated; BS02 heatmap named as the ECharts heatmap use |
| 0.3 | 2026-12-07 | 김민지 | MVP v0.4 (DRAFT) added as reference: simulation result storage, LLM input limits and spending limit, DA4 date, Reports and proposal scope. DataLab collector move done (data PR #14). Review fixes (김한승): DA4 analytics-only mode marks document-dependent requests unavailable and does not meet V7; §6 item 10 decided in PRD |
| 0.3 approval | 2026-12-07 | 김한승 (project lead) | Approved by the project lead (PR #55, commit `f7bd121`); GitHub Approve by the main repository owner (이선진). Scope: Proposed items only; [Open] items excluded. No content change. |
| 0.4 | 2026-12-07 | 김민지 | Dependency pinning (issue #56, agreed with 김한승): `requirements.in` and a full `pip freeze` list built in a `python:3.13` container; dev files separate; updates by the repository owner; pip-tools as the fallback. Wording updated after the v0.3 approval. |
| 0.4 approval | 2026-12-08 | 김한승 (project lead) | Approved by the project lead (PR #57, through commit `c9a171a`); GitHub Approve by the main repository owner (이선진). Scope: §3 dependency management, §4.1 Dependencies, §6 item 8 (issue #56), wording after the v0.3 approval; [Open] items excluded. No content change. |
| 0.5 | 2026-12-09 | 김민지 | Team meeting decisions (2026-12-09): shared Compose file in the data repository with side-by-side clones and relative paths (§4.8, §6 item 9); one `.env` next to it, only `.env.example` committed; one shared database, mart tables in the data repository `sql/schema/`, backend application tables in `fresh-adventure-be/migrations/`, each side changes only its own tables, backend read-only on marts and read-write on its tables (§4.4, §4.5); backend and frontend Compose services added by their owners and reviewed by 김민지, backend from its own Dockerfile, frontend in Compose (Nginx) for integrated runs (§4.8). Review fixes (이선진): `.env` for integrated runs versus a repository run on its own (§4.8); mart read-only access enforced by separate database users and `GRANT` (§4.4); Alembic autogenerate limited to application tables with `include_object` (§4.5). Mart load step in Compose (`mart-load`, data PR #40) and mart loading with psycopg `COPY` (§4.3, §4.8). Review fixes (김한승): database address inside Compose (`db:5432`) versus the host (`localhost:5433`) (§4.8); user and grant setup location left to ARCHITECTURE (§4.4); header shows v0.4 approved and v0.5 proposed. |
| 0.5 approval | 2026-12-09 | 김한승 (project lead) | Approved by the project lead (PR #83, through commit `9380557`); GitHub Approve by the main repository owner (이선진, through `d0258c5`). Scope: v0.5 changes (§4.3 mart loading, §4.4 Database layout, §4.5 Migrations, §4.8 Local orchestration and Compose location, §6 item 9); [Open] items excluded. No content change. |
| 0.6 | 2026-12-10 | 지혜인; 김민지 | Frontend unit test tool proposed: Vitest (§3, §4.7, §6 item 11; fe #22), for the chart adapter unit tests (fe #20); added with the fe app skeleton after approval. Frontend user-flow tests (Playwright candidate) and code quality tools stay [Open]. Header shows v0.5 approved and v0.6 proposed. DA4 proposed decision date 2026-12-13 → 2026-12-14 in §4.6 RAG documents (MVP v0.7, ROADMAP v0.7 working days; issue #91; 김민지). |
| 0.6 approval | 2026-12-10 | 김민지 (record) | Approved by team agreement (main issue #104): GitHub Approve on PR #103 by 이선진, 김민지, and 김한승 (through `9cfa2c4`); merged by 지혜인 at `49d35dc`. Scope: v0.6 changes (§3, §4.7 Vitest, §6 item 11, §4.6 DA4 date); [Open] items excluded. Header: 'Project lead' removed. The approval rows for 0.3–0.5 stay as records and are read under D-009 (main issue #104, PR #109). No content change. |
| 0.7 | 2026-12-10 | 김민지 | EDA development tools added: `ipykernel`, `matplotlib` in the data repository `requirements-dev` only, for BI01 notebooks (§3, §4.3); not in deployment or `mart-load` images; `jupyterlab` not added. Approved by team agreement (main issue #104): agreed in data issue #58 by 이선진, 지혜인, and 김한승 (2026-12-10); recorded by 김민지 (document owner). |
| 0.8 | 2026-12-15 | 이선진 (document owner 김민지) | §4.6 RAG documents: DA4 decision recorded (DATA_FEASIBILITY v0.3 §4.8, data PR #75) — the corpus, exclusions, and when it becomes final; the analytics-only fallback now applies if the corpus is not collected by the first demonstration. Korean summary line. Status DRAFT for v0.8; v0.7 stays approved. |
| 0.8 approval | 2026-12-16 | 김민지 (record) | Approved by team agreement (main issue #104): agreed in main issue #139 by 이선진 (change author), 지혜인, and 김민지 (document owner) on 2026-12-15 and 김한승 on 2026-12-16, at main `0b34ee1` (TECHSTACK unchanged through `0cc29cc`). [Open] items (LLM provider and model, retrieval store, embedding, deployment) are not part of the approval. Next version: §4.6 RAG documents — the DA4 condition "after 김한승's review" is met (data PR #75 review, 2026-12-16), so the corpus decision can read as final. No content change. |
| 0.9 | 2026-12-23 | 김민지 | Automatic data refresh (main issue #171, agreed by 김민지, 지혜인, 김한승, 이선진 on 2026-12-21): §4.2 new-period collection, refresh run (`run_refresh.py`), schedule (cron on the DataLab key holder's server only; DataLab weekly, 정산정보 and KAMIS monthly; paused by turning cron off; failures in the log); §4.3 the same CLI scripts run from `run_refresh.py`; §5 managed schedulers stay not adopted, manual refresh replaced by cron; §6 item 12 (server and cron times). LLM provider and model recorded: OpenAI `gpt-6.2-sol` (김한승, main issue #157, 2026-12-17; §3, §4, §6 item 3 now the embedding model only). Korean summary and the note at the top, including deployment by each member (R21, 2026-12-21) |
| 0.9 approval | 2026-12-31 | 김민지 (record) | Approved by team agreement (main issue #104): agreed in main issue #205 by 이선진, 지혜인 (2026-12-29), and 김한승 (2026-12-31), at main `1846990`; covers v0.9. [Open] items stay open. No content change. Status APPROVED |
