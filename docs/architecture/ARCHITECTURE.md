# fresh-adventure — System Architecture (ARCHITECTURE)

| Item | Value |
| --- | --- |
| Document | ARCHITECTURE.md (system level) |
| Status | **APPROVED** (v0.3) |
| Version | 0.3 |
| Date | 2026-12-10 |
| Approved by | v0.3: team agreement (main issue #104); agreed in main issue #125 by 지혜인, 김한승, 이선진; recorded by 김민지 (document owner). First approval. [Proposed] and [Open] items are not part of the approval. Details: revision history |
| Approval date | 2026-12-14 (v0.3) |
| Document owner | 김민지 (TEAM_ROLES §5) |
| Consulted | 김한승 (backend, API, AI), 지혜인 (frontend), 이선진 (KAMIS, KOSIS, 정산정보 analysis) |
| Source | [TECHSTACK](TECHSTACK.md) v0.5 (APPROVED); [DATA_CONTRACT](../contracts/DATA_CONTRACT.md) v0.1; [API_SPEC](../contracts/API_SPEC.md) v0.1; [TEAM_ROLES](../planning/TEAM_ROLES.md) v0.10 §5–§6; [DECISION_LOG](../DECISION_LOG.md) D-002, D-008; data repository `compose.yaml`, [DATA_SPEC](https://github.com/AI-Campus-1st/fresh-adventure-data/blob/main/docs/DATA_SPEC.md) v0.1, [ERD](https://github.com/AI-Campus-1st/fresh-adventure-data/blob/main/docs/ERD.md) v0.1; team meeting 2026-12-09 |

> This document describes how the parts of the system fit together: repositories, data flow, run order, the shared database, configuration, and the deployment candidate. Technologies are chosen in TECHSTACK; table definitions are in DATA_SPEC and ERD; handoff rules in DATA_CONTRACT; API shapes in API_SPEC. **[Proposed]** marks choices made here that need team review; **[Open]** marks items not yet decided.

---

## Korean Summary

- **구성:** 저장소 4개(main 문서, data 파이프라인, be API, fe 화면)를 한 폴더에 나란히 clone해 쓴다. 공유 Compose는 data 레포에 있다.
- **데이터 흐름:** 외부 API → data 레포 수집기 → `data/raw` → `data/processed`(지표 결과 파일) → `build_marts.py` → 마트 CSV → `load_marts.py` → PostgreSQL 마트 표 → 백엔드 API(`/v1`) → 프런트엔드. 데이터는 손으로 다시 받는다(자동 스케줄 없음).
- **실행 순서:** `db`(healthy) → `mart-load`(적재 후 종료, 성공해야 다음 단계) → `backend`(healthy) → `frontend`.
- **DB:** `fresh_adventure` 하나. 마트 표는 data 레포 `sql/schema/`, 앱 테이블은 be 레포 Alembic. 앱 테이블은 마트 표를 외래키로 참조하지 않는다. 백엔드 전용 DB 사용자 분리는 후속 작업이고, 12/11 통합 실행은 공유 계정 하나로 한다.
- **[제안]** DB 사용자·GRANT 설정은 data 레포 스크립트로 두고 `mart-load` 단계에서 적재 전에 실행한다.
- **승인:** v0.3을 2026-12-14 팀 합의로 처음 승인했다(main #125). [제안]·[미정] 항목은 승인 범위 밖이다.
- **배포:** EC2 한 대 + Docker Compose(+ 필요하면 Nginx·HTTPS)가 후보다. 배포 DB와 프런트엔드 호스팅은 [미정]이다(배포 담당 R21).

---

## 1. System Overview

| Repository | Role | Owner | Runs in Compose as |
| --- | --- | --- | --- |
| `fresh-adventure` (main) | Project documents: planning, contracts, analytics, architecture | 이선진 (repository), document owners | — |
| `fresh-adventure-data` | Collectors, indicator scripts, marts, shared Compose file | 김민지 | `db`, `mart-load` |
| `fresh-adventure-be` | FastAPI backend: API, simulation, AI calls | 김한승 | `backend` (to be added) |
| `fresh-adventure-fe` | React frontend | 지혜인 | `frontend` (to be added) |

```mermaid
flowchart LR
    subgraph EXT[External sources]
        S1[정산정보 data.go.kr]
        S2[KAMIS]
        S3[NAVER DataLab]
        S4[KOSIS]
        S5[Standard codes]
    end
    subgraph DATA[fresh-adventure-data]
        C[Collectors<br/>scripts/*/fetch*.py]
        R[(data/raw)]
        P[(data/processed<br/>indicator result files)]
        B[build_marts.py]
        M[(data/mart/*.csv)]
        L[mart-load<br/>load_marts.py]
    end
    DB[(PostgreSQL<br/>fresh_adventure)]
    subgraph BE[fresh-adventure-be]
        API[FastAPI /v1]
        LLM[LLM provider<br/>Open]
    end
    FE[fresh-adventure-fe<br/>React]
    EXT --> C --> R --> P --> B --> M --> L --> DB
    DB -->|mart tables, read only| API
    API -->|application tables| DB
    API --> FE
    API -.->|derived indicators only| LLM
```

- The backend is the only reader of the database for screens; the frontend calls the API and never the database (TECHSTACK §4.5, §4.7).
- LLM calls go through the backend only; DataLab raw values are never sent (TECHSTACK §4.6). The LLM provider and the retrieval store are **[Open]** (TECHSTACK §6 items 3–4).

## 2. Data Flow and ETL Order

The pipeline is a set of Python command-line scripts run by hand (TECHSTACK §4.3). There is no scheduler in the MVP (TECHSTACK §5).

| Step | What | Where | Output | Owner |
| --- | --- | --- | --- | --- |
| 1 | Collect from each source | `scripts/{source}/fetch*.py` | `data/raw/{source}/` | Script owner; DataLab only by the key holder (김민지) |
| 2 | Process and compute indicators | `scripts/settlement/`, `scripts/kamis/`, `scripts/datalab/` | `data/processed/{source}/` result files (DATA_SPEC §5) | Indicator owners (BS 이선진, MK 지혜인) |
| 3 | Build marts: check and reshape result files | `scripts/mart/build_marts.py` | `data/mart/*.csv`: 10 tables; `build_dq01.py` adds the 2 DQ01 tables (12 in all) | 김민지 |
| 4 | Load marts in one transaction | `scripts/mart/load_marts.py` (Compose `mart-load`) | PostgreSQL mart tables | 김민지 |
| 5 | Serve | Backend `/v1` | API responses (API_SPEC) | 김한승 |

- **Snapshot.** One set of the twelve mart CSV files plus the schema commit is one data snapshot (shared as `mart_csv_2026-12-10_v3.zip`, data issue #41). Each indicator row keeps its own `fetched_at` and `source`. A dataset manifest with a `dataset_version` is **[Proposed]** for W3 (DATA_CONTRACT §1).
- **Failure handling.** `build_marts.py` writes nothing if any check fails; `load_marts.py` rolls back on any error, so the previous snapshot stays loaded (DATA_CONTRACT §1.1).
- **Refresh.** Data is fetched again by hand, for example before a presentation or demo. The mart files are then rebuilt, shared, and reloaded (§3.3).
- **Files outside Git.** `data/**` is never committed. DataLab raw files stay with the key holder; only derived indicators leave the data repository (DATA_SPEC §2).

## 3. Local Runtime (shared Docker Compose)

### 3.1 Layout

The four repositories are cloned side by side, with the repository names as folder names. The shared Compose file is `fresh-adventure-data/compose.yaml`; it refers to the other repositories by relative paths (TECHSTACK v0.5 §4.8).

```text
<workspace>/
├── fresh-adventure/
├── fresh-adventure-be/        ← backend Dockerfile
├── fresh-adventure-data/      ← compose.yaml, .env, data/mart/
└── fresh-adventure-fe/
```

### 3.2 Services and Run Order

| Order | Service | Starts after | Ready when | Status |
| --- | --- | --- | --- | --- |
| 1 | `db` (PostgreSQL 17, volume `pgdata`) | — | `pg_isready` healthcheck passes | In `compose.yaml` |
| 2 | `mart-load` (`python:3.13-slim`, runs `load_marts.py` once) | `db` healthy | Exits with code 0 | In `compose.yaml` (data PR #40) |
| 3 | `backend` (own Dockerfile in `fresh-adventure-be`) | `mart-load` completed successfully | Image `HEALTHCHECK` passes: it calls `GET /health` (process liveness, no database check; be #9) | In `compose.yaml` (data PR #50) |
| 4 | `frontend` (local dev server during development; in Compose behind Nginx for integrated runs) | `backend` healthy | — | To be added by 지혜인 |

- If the mart load fails, the backend does not start (`depends_on: condition: service_completed_successfully`).
- Backend migrations: Alembic manages application tables only and excludes mart tables (TECHSTACK §4.5). When migrations run: there are no application tables yet, so the backend `Dockerfile` starts only `uvicorn`. The PR that adds the first application table changes the start command to `alembic upgrade head`, then `uvicorn` (김한승, be #11, 2026-12-10).
- Each owner adds and tests their service; 김민지 reviews changes to `compose.yaml` (team meeting 2026-12-09).

### 3.3 Mart Data for a Run

`data/mart/*.csv` is not in Git. Before a run, either build it with `build_marts.py` (needs the processed result files) or use the shared mart files: a dated zip on the team drive (data issue #41), unpacked into `fresh-adventure-data/data/`. Then `docker compose up -d --build` loads it.

### 3.4 Ports and Addresses

| What | Inside Compose | From this computer |
| --- | --- | --- |
| Database | `db:5432` | `localhost:5433` (bound to 127.0.0.1) |
| Backend | `backend:8000` | `localhost:8000` (bound to 127.0.0.1; data PR #50) |
| Frontend | Set by 지혜인 when the service is added | **[Open]** (§7 item 2) |

- **Frontend to backend API:** the frontend calls the API at the relative path `/v1`. In Compose, Nginx forwards (proxies) `/v1` requests to `backend`; during development, the Vite dev server proxy does the same. The browser only calls the frontend's address, so CORS is not needed when the proxy is used (지혜인, PR #88 review, 2026-12-09). The backend keeps its CORS setting that allows only `FRONTEND_ORIGIN` (TECHSTACK v0.5 §4.5) for cases where the frontend calls the API directly.

## 4. Database

| Item | Decision |
| --- | --- |
| Database | One PostgreSQL database, `fresh_adventure`, shared by the pipeline and the backend (TECHSTACK v0.5 §4.4) |
| Mart tables | Defined in `fresh-adventure-data/sql/schema/`; loaded only by the mart load step; diagram in data ERD |
| Application tables | Defined in `fresh-adventure-be/migrations/` (Alembic); written by the backend |
| Cross-references | Application tables do not reference mart tables with foreign keys; a reference would block the `TRUNCATE` in each reload. They store `item_id` as a plain value |
| Schema changes | Mart schema changes are Level 3 (data ERD §6). A change that is not additive needs a new volume (`docker compose down -v`) |

### 4.1 Database Users and Grants

TECHSTACK v0.5 §4.4 requires separate users so the backend can only read marts. It leaves the location of the setup to this document.

| User | Rights | Status |
| --- | --- | --- |
| Pipeline user (`DB_USER`, today `fresh`) | Owns and loads the mart tables | In use |
| Backend user | `SELECT` on mart tables (including tables added later); creates and writes its application tables | Not yet created |

- **[Proposed] Location:** a setup script in the data repository, run by the `mart-load` step before loading. It creates the backend user if missing and grants rights; it is safe to run again. The backend user's password comes from the shared `.env` (a new key, added with the script).
- **Timing:** user separation is a follow-up (김한승, data PR #40 review). The first integrated run on 2026-12-11 uses the shared `fresh` user; until separation, the backend keeps to reading marts by agreement (Alembic exclusion, no foreign keys).
- A permission change is Level 3 and needs 김한승's GitHub Approve.

## 5. Configuration and Secrets

- One `.env` next to `compose.yaml` for integrated runs; each repository's own `.env` when it runs alone, with the same key names. Only `.env.example` (key names) is committed (TECHSTACK v0.5 §4.8).
- Database address: services inside Compose use `DB_HOST=db`, `DB_PORT=5432` (set in `compose.yaml`); scripts on the host use `localhost:5433` from `.env`.
- Keys are never printed or logged (TECHSTACK §3). The frontend holds no keys; only `VITE_`-prefixed variables reach the browser (TECHSTACK §4.7).

## 6. Deployment (candidate)

| Item | Current state |
| --- | --- |
| Host | Candidate: a single AWS EC2 host running Docker Compose, with Nginx and HTTPS if needed (TECHSTACK §4.8) |
| Database | **[Open]**: AWS RDS for PostgreSQL, or PostgreSQL on the EC2 host; backup and restore decided with it (TECHSTACK §6 item 5) |
| Frontend hosting | **[Open]**: same EC2 host behind Nginx, or static hosting |
| Raw files | AWS S3 (`S3_RAW_BUCKET`) only for data whose storage is permitted; DataLab raw files are not uploaded |
| Database access | The deployed database is not exposed publicly |
| Owner | Deployment owner (R21) **TBD**; decided in W3–W5 |

## 7. Open Items

| # | Item | Who | When |
| --- | --- | --- | --- |
| 1 | When backend migrations run (§3.2): decided — `alembic upgrade head` is added to the start command with the first application table (be #11). Closes with the PR that adds the first application table. Health endpoint and port are done (be #9, data PR #50; issue #96) | 김한승 | First application table PR (be #11) |
| 2 | Frontend service in Compose (Nginx) and its port (API connection decided: §3.4) | 지혜인 | Before the integrated run with the frontend |
| 3 | Database users and grants: location (§4.1 [Proposed]) and implementation | 김민지 with 김한승 | Follow-up issue (김한승), before deployment |
| 4 | Dataset manifest and snapshot activation | 김민지 with 김한승 (DATA_CONTRACT) | W3 |
| 5 | Deployed database, frontend hosting, deployment owner | Deployment owner (R21) | W3–W5 |

## Revision History

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.3 approval | 2026-12-14 | APPROVED | First approval, by team agreement (main issue #104): agreed in main issue #125 by 지혜인, 김한승, and 이선진, at main `d080335` (ARCHITECTURE unchanged through `fe1e569`). [Proposed] and [Open] items stay open. Next version: §1 `backend` without "(to be added)", already in `compose.yaml` (data PR #50; 지혜인, 이선진); §4.1 database users after data PR #72 (김한승). No content change. |
| 0.3 | 2026-12-10 | DRAFT | Mart count updated after data PR #59 (MK02 and MK04 marts, `003_mk.sql`): twelve tables in the ETL order and the snapshot (§2) |
| 0.2 wording | 2026-12-10 | DRAFT | Removed the Korean sentences in §3.2 and §7 item 1 that repeated the English text (김한승, PR #106 review). No content change. |
| 0.2 | 2026-12-10 | DRAFT | Implemented items from issue #96: backend service in `compose.yaml` (data PR #50) with the image `HEALTHCHECK` on `GET /health` (be #9, no database check) (§3.2); backend port `backend:8000`, `localhost:8000` bound to 127.0.0.1 (§3.4); open item 1 narrowed to when migrations run, decided in be #11 (§3.2, §7). Migration timing decided in be #11 (김한승): `alembic upgrade head` is added to the start command with the first application table (§3.2, §7 item 1) |
| 0.1 | 2026-12-09 | DRAFT | Initial system architecture: repositories and roles, data flow and ETL order, shared Compose layout and run order (db → mart-load → backend → frontend), mart data for a run, ports, shared database and table ownership, no foreign keys from application tables to marts, database users and grants ([Proposed] setup in the data repository; separation after 2026-12-11), configuration, deployment candidate, open items. Frontend-to-backend API through the `/v1` proxy, no CORS needed with the proxy; backend `FRONTEND_ORIGIN` CORS kept per TECHSTACK §4.5 (PR #88 review). |
