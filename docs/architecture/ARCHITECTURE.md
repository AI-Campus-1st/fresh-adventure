# fresh-adventure — System Architecture (ARCHITECTURE)

| Item | Value |
| --- | --- |
| Document | ARCHITECTURE.md (system level) |
| Status | **APPROVED** (v0.8) |
| Version | 0.8 |
| Date | 2026-12-29 |
| Approved by | v0.3: team agreement (main issue #104); agreed in main issue #125 by 지혜인, 김한승, 이선진; recorded by 김민지 (document owner). First approval. [Proposed] and [Open] items are not part of the approval. v0.4: team agreement (main issue #104); agreed in main issue #129 by 이선진, 지혜인, 김한승; recorded by 김민지 (document owner). [Open] items are not part of the approval. v0.5: team agreement (main issue #104); agreed in main issue #168 by 지혜인, 이선진, 김한승; recorded by 김민지 (document owner). [Open] items are not part of the approval. v0.8 (with v0.6, v0.7): team agreement (main issue #104); agreed in main issue #205 by 이선진, 지혜인, 김한승; recorded by 김민지 (document owner). [Proposed] and [Open] items are not part of the approval. Details: revision history |
| Approval date | 2026-12-31 (v0.8, with v0.6 and v0.7); 2026-12-21 (v0.5); 2026-12-16 (v0.4); 2026-12-14 (v0.3) |
| Document owner | 김민지 (TEAM_ROLES §5) |
| Consulted | 김한승 (backend, API, AI), 지혜인 (frontend), 이선진 (KAMIS, KOSIS, 정산정보 analysis) |
| Source | [TECHSTACK](TECHSTACK.md) v0.5 (APPROVED); [DATA_CONTRACT](../contracts/DATA_CONTRACT.md) v0.1; [API_SPEC](../contracts/API_SPEC.md) v0.1; [TEAM_ROLES](../planning/TEAM_ROLES.md) v0.10 §5–§6; [DECISION_LOG](../DECISION_LOG.md) D-002, D-008; data repository `compose.yaml`, DATA_SPEC (`fresh-adventure-data/docs/DATA_SPEC.md`) v0.1, ERD (`fresh-adventure-data/docs/ERD.md`) v0.1; team meeting 2026-12-09. Version 0.4: data PR #72 (database users, data issue #52). Version 0.5: main issue #129 (김한승, 2026-12-16). Version 0.6: be PR #34 (김한승, 2026-12-22), data PR #108. Version 0.7: main issue #171 (agreed 2026-12-21), data PRs #103, #105 |

> This document describes how the parts of the system fit together: repositories, data flow, run order, the shared database, configuration, and the deployment candidate. Technologies are chosen in TECHSTACK; table definitions are in DATA_SPEC and ERD; handoff rules in DATA_CONTRACT; API shapes in API_SPEC. **[Proposed]** marks choices made here that need team review; **[Open]** marks items not yet decided.

---

## Korean Summary

- **구성:** 저장소 4개(main 문서, data 파이프라인, be API, fe 화면)를 한 폴더에 나란히 clone해 쓴다. 공유 Compose는 data 레포에 있다.
- **데이터 흐름:** 외부 API → data 레포 수집기 → `data/raw` → `data/processed`(지표 결과 파일) → `build_marts.py` → 마트 CSV → `load_marts.py` → PostgreSQL 마트 표 → 백엔드 API(`/v1`) → 프런트엔드. v0.7: 갱신은 `run_refresh.py` 하나로 돌리고, 데이터랩 키 보유자(김민지) 서버 한 곳에서 cron으로 자동 실행한다(데이터랩 주 1회, 정산정보·KAMIS 월 1회, main #171). 다른 배포는 그 마트 CSV를 받아 적재한다. 실패하면 이전 마트가 그대로 남고, 멈출 때는 cron을 끈다(V4 시험 중, 1/4 동결 뒤).
  v0.8: 업체 목록 표 2개(`supplier`, `supplier_offer`)가 더해져 마트 표는 15개다(data #112). 1년에 한 번 나오는 파일이라 자동 갱신에서는 새로 받지 않고 그대로 복사한다.
- **실행 순서:** `db`(healthy) → `mart-load`(적재 후 종료, 성공해야 다음 단계) → `backend`(healthy) → `frontend`. 백엔드는 시작할 때 `alembic upgrade head`로 앱 표를 맞춘 뒤 `uvicorn`을 띄운다(be #34, `DB_USER`가 없으면 마이그레이션을 건너뜀).
- **DB:** `fresh_adventure` 하나. 마트 표는 data 레포 `sql/schema/`, 앱 테이블은 be 레포 Alembic. 앱 테이블은 마트 표를 외래키로 참조하지 않는다. DB 계정은 둘이다(data #72): `mart-load`는 `DB_USER`(`fresh`)로 마트 표를 적재하고, 적재 전에 백엔드 계정 `fresh_backend`를 만들거나 맞춘다. 백엔드는 `fresh_backend`로 접속해 마트 표는 읽기만 하고, 자기 앱 표(`app_`)만 만들고 쓴다. Alembic 버전 표 `alembic_version`은 `app_` 접두사가 없지만 같은 백엔드 계정이 만들고 소유한다. 계정을 나누기 전 볼륨에서 다른 계정 소유로 남아 있으면 `mart-load`가 백엔드 계정으로 옮긴다(data #108).
- **승인:** v0.3을 2026-12-14 팀 합의로 처음 승인했고(main #125), v0.4(DB 계정 분리 반영)를 2026-12-16 팀 합의로 승인했다(main #129). v0.5(`alembic_version` 소유 한 줄)를 2026-12-21 팀 합의로 승인했다(main #168). v0.6(백엔드 시작 시 마이그레이션, `alembic_version` 소유 정리), v0.7(자동 데이터 갱신), v0.8(업체 목록 표)을 2026-12-31 팀 합의로 승인했다(main #205). [제안]·[미정] 항목은 승인 범위 밖이다.
- **배포:** EC2 한 대 + Docker Compose(+ 필요하면 Nginx·HTTPS)가 후보다. 백엔드는 컨테이너 하나·워커 하나로 돌린다(시작할 때 끝나지 않은 분석 기록을 실패로 바꾸므로, be #34). 배포는 한 사람이 맡지 않고 각자 한다(R21, 2026-12-21 팀 결정). 배포 DB는 [미정]이다.

---

## 1. System Overview

| Repository | Role | Owner | Runs in Compose as |
| --- | --- | --- | --- |
| `fresh-adventure` (main) | Project documents: planning, contracts, analytics, architecture | 이선진 (repository), document owners | — |
| `fresh-adventure-data` | Collectors, indicator scripts, marts, shared Compose file | 김민지 | `db`, `mart-load` |
| `fresh-adventure-be` | FastAPI backend: API, simulation, AI calls | 김한승 | `backend` |
| `fresh-adventure-fe` | React frontend | 지혜인 | `frontend` (to be added) |

```mermaid
flowchart LR
    subgraph EXT[External sources]
        S1[정산정보 data.go.kr]
        S2[KAMIS]
        S3[NAVER DataLab]
        S4[KOSIS]
        S5[Standard codes]
        S6[Supplier list<br/>aT 온라인도매시장, 공정위]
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

The pipeline is a set of Python command-line scripts (TECHSTACK §4.3). `scripts/pipeline/run_refresh.py` runs them in the order below; cron starts it on the refresh server (TECHSTACK §4.2, main issue #171).

| Step | What | Where | Output | Owner |
| --- | --- | --- | --- | --- |
| 1 | Collect new periods from each source (`--fetch`) | `scripts/{source}/fetch*.py`, `national_fetch.py` | `data/raw/{source}/` | Script owner; runs only on the refresh server, because DataLab is called only by the key holder (김민지) |
| 1a | Check that the end months are fully collected; stop otherwise | `settlement/national_fetch.py verify`, `kamis/verify_collection.py` | Collection records read by DQ01 | 김민지 |
| 2 | Process and compute indicators | `scripts/settlement/`, `scripts/kamis/`, `scripts/datalab/` | `data/processed/{source}/` result files (DATA_SPEC §5) | Indicator owners (BS 이선진, MK 지혜인) |
| 3 | Build marts: check and reshape result files | `scripts/mart/build_marts.py` | `data/mart/*.csv`: 13 tables; `build_dq01.py` adds the 2 DQ01 tables (15 in all, with the KAMIS retail reference price from data PR #103 and the 2 supplier list tables from data PR #112) | 김민지 |
| 4 | Load marts in one transaction | `scripts/mart/load_marts.py` (Compose `mart-load`) | PostgreSQL mart tables | 김민지 |
| 5 | Serve | Backend `/v1` | API responses (API_SPEC) | 김한승 |

- **Snapshot.** One set of the fifteen mart CSV files plus the schema commit is one data snapshot (zip v7 on 2026-12-29; after that, built by each refresh run). Row counts of monthly tables grow with each refresh, so figures in documents and tests are written with their snapshot (main issue #171). Each indicator row keeps its own `fetched_at` and `source`. A dataset manifest with a `dataset_version` is **[Proposed]** for W3 (DATA_CONTRACT §1).
- **Failure handling.** The first failing step stops the run and `data/processed/` and `data/mart/` are restored from the copy taken at the start; `build_marts.py` writes nothing if any check fails; `load_marts.py` rolls back on any error, so the previous snapshot stays loaded (DATA_CONTRACT §1.1). Failures are found in the run log (`data/interim/refresh/`); no other alert yet (main issue #171). A lock file stops a second run while one is running.
- **Refresh.** On the refresh server (김민지), cron runs `run_refresh.py --fetch --load`: DataLab weekly; 정산정보 and KAMIS monthly, after the month ends (main issue #171, agreed 2026-12-21). Other deployments do not collect; they load the mart CSV files built there (§3.3). The mart CSV files are not put anywhere public (main is a public repository); they are shared as now until the team chooses a place (김한승, main issue #171). Paused by turning cron off, with the dates recorded in main issue #171: during the V4 test (main issue #159) and after the 1/4 figure snapshot. Until the server is ready, the same command is run by hand.
- **Supplier list.** Not collected by the refresh run: the aT 온라인도매시장 file is published once a year, so `scripts/online_wholesale/make_suppliers.py` is run by hand for a new file and each refresh copies the result unchanged (DATA_SPEC §4.7). It is not an input to any indicator or calculation. The backend gives the supplier e-mail for one supplier at a time (DATA_CONTRACT §1.1, main issue #195).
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
| 2 | `mart-load` (`python:3.13-slim`, runs `setup_backend_user.py`, then `load_marts.py` once) | `db` healthy | Exits with code 0 | In `compose.yaml` (data PR #40) |
| 3 | `backend` (own Dockerfile in `fresh-adventure-be`) | `mart-load` completed successfully | Image `HEALTHCHECK` passes: it calls `GET /health` (process liveness, no database check; be #9). Start command: `alembic upgrade head`, then `uvicorn` (be #34) | In `compose.yaml` (data PR #50) |
| 4 | `frontend` (local dev server during development; in Compose behind Nginx for integrated runs) | `backend` healthy | — | To be added by 지혜인 |

- If the mart load fails, the backend does not start (`depends_on: condition: service_completed_successfully`).
- Backend migrations: Alembic manages application tables only and excludes mart tables (TECHSTACK §4.5). When migrations run: the backend `Dockerfile` runs `alembic upgrade head`, then starts `uvicorn`; without `DB_USER` (no database configured) the migration is skipped. Added with the first application table `app_research` (김한승, be #34, 2026-12-22; decided in be #11, 2026-12-10). If the migration fails, the container exits and the backend does not become healthy.
- Each owner adds and tests their service; 김민지 reviews changes to `compose.yaml` (team meeting 2026-12-09).

### 3.3 Mart Data for a Run

`data/mart/*.csv` is not in Git. Before a run, either build it with `build_marts.py` (needs the processed result files) or use the shared mart files: a dated zip on the team drive (data issue #41 through zip v4; zip v5 announced in data PR #103, zip v6 and v7 in main issue #171; later zips built by the refresh server, §2), unpacked into `fresh-adventure-data/data/`. Then `docker compose up -d --build` loads it.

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
| Pipeline user (`DB_USER`, default `fresh`) | Owns and loads the mart tables | In use |
| Backend user (`BACKEND_DB_USER`, default `fresh_backend`) | `SELECT` only on mart tables, including tables the pipeline user creates later; cannot insert, delete, empty, or drop them. Creates and writes its own application tables, named with the prefix `app_`. Alembic's version table `alembic_version` has no `app_` prefix but is created and owned by the same backend user | In use (data PR #72, 2026-12-14) |

- **Location:** `scripts/mart/setup_backend_user.py` in the data repository, run by the `mart-load` service before `load_marts.py` (data PR #72, data issue #52). It creates the backend user if missing, or resets its password and grants when it exists; it is safe to run again. If `alembic_version` exists and is owned by another user (a volume made before the users were split, be #9), it makes the backend user the owner, so the backend's startup migration can write it (data PR #108, be #34); it does nothing when the table is missing.
- **Password:** `BACKEND_DB_PASSWORD` in the shared `.env`, different from `DB_PASSWORD`. It is required: Compose does not start without it (announced in data issue #41).
- **History:** the first integrated run on 2026-12-11 used the shared `fresh` user, with the read-only rule held by agreement (Alembic exclusion, no foreign keys).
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
| Backend processes | One backend container with one uvicorn worker. At startup the backend marks research records left `queued` or `running` as failed, because a restart ends the thread that ran them (be #34). With more workers or containers, one process would fail records another is still running, so scaling out needs that recovery changed first (김민지, be #34 review) |
| Owner | No single owner: each member deploys (R21, team decision 2026-12-21, ROADMAP); one deployment is chosen for 1/8 |
| Data refresh | Only on the refresh server (김민지, DataLab key holder; §2). Other deployments load its mart CSV files |

## 7. Open Items

| # | Item | Who | When |
| --- | --- | --- | --- |
| 1 | When backend migrations run (§3.2): done — the start command runs `alembic upgrade head`, then `uvicorn`, with the first application table `app_research` (be #34; decided in be #11). `alembic_version` owner on old volumes: data PR #108. Health endpoint and port are done (be #9, data PR #50; issue #96) | 김한승 | Done 2026-12-22 (be #34) |
| 2 | Frontend service in Compose (Nginx) and its port (API connection decided: §3.4) | 지혜인 | Before the integrated run with the frontend |
| 3 | Database users and grants: done — `setup_backend_user.py` in `mart-load` (§4.1; data PR #72, data issue #52). The backend README update follows (김한승) | 김민지 with 김한승 | Done 2026-12-14 |
| 4 | Dataset manifest and snapshot activation | 김민지 with 김한승 (DATA_CONTRACT) | W3 |
| 5 | Deployed database and frontend hosting (deployment owner decided: each member, R21, 2026-12-21) | Each member; frontend static hosting 지혜인 (J14) | W5 |
| 6 | Refresh server and cron times (§2) | 김민지 | 12/30–12/31, or the day the server is ready (main issue #171) |

## Revision History

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.8 approval | 2026-12-31 | APPROVED | Approved by team agreement (main issue #104): agreed in main issue #205 by 이선진, 지혜인 (2026-12-29), and 김한승 (2026-12-31), at main `1846990`; covers v0.6–v0.8. [Open] and [Proposed] items stay open. No content change. |
| 0.8 | 2026-12-29 | DRAFT | Supplier list marts after data PR #112 (main issues #194, #195): §1 diagram source; §2 fifteen marts, snapshot (zip v7), and the supplier list outside the automatic collection; §3.3 zip v6 and v7. Korean summary. Status DRAFT for v0.8; v0.6 and v0.7 not yet approved; v0.5 stays approved (2026-12-21). |
| 0.7 | 2026-12-23 | DRAFT | Automatic data refresh (main issue #171, agreed by all four members 2026-12-21; TECHSTACK v0.9 §4.2): §2 `run_refresh.py` with collection of new periods, collection check, restore on failure, log and lock; cron on the refresh server only (DataLab weekly, 정산정보 and KAMIS monthly), other deployments load its mart CSV files, pause by turning cron off; thirteen marts (data PR #103) and snapshot per refresh. §3.3 shared zips after data issue #41. §6 owner: each member deploys (R21, 2026-12-21); data refresh row. §7 item 5 updated, item 6 added. Korean summary. Status DRAFT for v0.7; v0.6 (2026-12-22) not yet approved; v0.5 stays approved (2026-12-21). |
| 0.6 | 2026-12-22 | DRAFT | Backend migrations at startup after be PR #34 (김한승): §3.2 the backend start command runs `alembic upgrade head`, then `uvicorn` (skipped without `DB_USER`), with the first application table `app_research`; §4.1 `setup_backend_user.py` makes the backend user the owner of an existing `alembic_version` left from a volume made before the users were split (data PR #108, 김한승 be #34); §7 item 1 done; §6 backend processes: one worker, because startup recovery fails unfinished research records (be #34 review); Korean summary. Status DRAFT for v0.6; v0.5 stays approved (2026-12-21). |
| 0.5 approval | 2026-12-21 | APPROVED | Approved by team agreement (main issue #104): agreed in main issue #168 by 지혜인, 이선진, and 김한승 (2026-12-21), at main `aa26379` (ARCHITECTURE unchanged through `d6f73c8`). [Open] items (§3.4 frontend port, §6 deployment, §7 items 2, 4, 5) stay open. No content change. |
| 0.5 | 2026-12-21 | DRAFT | §4.1 backend user: Alembic's version table `alembic_version` has no `app_` prefix but is created and owned by the same backend user (김한승, main issue #129, 2026-12-16); Korean summary. No change to grants, run order, or open items (the backend still has no application tables: be `Dockerfile` starts only `uvicorn`, `migrations/versions/` empty). Status DRAFT for v0.5; v0.4 stays approved (2026-12-16). |
| 0.4 approval | 2026-12-16 | APPROVED | Approved by team agreement (main issue #104): agreed in main issue #129 by 이선진 (2026-12-14), 지혜인 (2026-12-15), and 김한승 (2026-12-16), at main `5785c84` (ARCHITECTURE unchanged through `654c390`). [Open] items (§3.4 frontend port, §6 deployment, §7 items 2, 4, 5) stay open. Next version: §4.1 note that the Alembic table `alembic_version` has no `app_` prefix but is owned by the same backend user (김한승, main issue #129). No content change. |
| 0.4 | 2026-12-14 | DRAFT | Database users after data PR #72 (data issue #52): §4.1 backend user `fresh_backend` in use (`SELECT` only on marts, own `app_` tables), setup script location no longer [Proposed], required `BACKEND_DB_PASSWORD`; §3.2 `mart-load` runs `setup_backend_user.py` first; §7 item 3 done; Korean summary. §1: `backend` without "(to be added)", in `compose.yaml` since data PR #50 (지혜인, 이선진, main issue #125). Status DRAFT for v0.4; v0.3 stays approved (2026-12-14). |
| 0.3 approval | 2026-12-14 | APPROVED | First approval, by team agreement (main issue #104): agreed in main issue #125 by 지혜인, 김한승, and 이선진, at main `d080335` (ARCHITECTURE unchanged through `fe1e569`). [Proposed] and [Open] items stay open. Next version: §1 `backend` without "(to be added)", already in `compose.yaml` (data PR #50; 지혜인, 이선진); §4.1 database users after data PR #72 (김한승). No content change. |
| 0.3 | 2026-12-10 | DRAFT | Mart count updated after data PR #59 (MK02 and MK04 marts, `003_mk.sql`): twelve tables in the ETL order and the snapshot (§2) |
| 0.2 wording | 2026-12-10 | DRAFT | Removed the Korean sentences in §3.2 and §7 item 1 that repeated the English text (김한승, PR #106 review). No content change. |
| 0.2 | 2026-12-10 | DRAFT | Implemented items from issue #96: backend service in `compose.yaml` (data PR #50) with the image `HEALTHCHECK` on `GET /health` (be #9, no database check) (§3.2); backend port `backend:8000`, `localhost:8000` bound to 127.0.0.1 (§3.4); open item 1 narrowed to when migrations run, decided in be #11 (§3.2, §7). Migration timing decided in be #11 (김한승): `alembic upgrade head` is added to the start command with the first application table (§3.2, §7 item 1) |
| 0.1 | 2026-12-09 | DRAFT | Initial system architecture: repositories and roles, data flow and ETL order, shared Compose layout and run order (db → mart-load → backend → frontend), mart data for a run, ports, shared database and table ownership, no foreign keys from application tables to marts, database users and grants ([Proposed] setup in the data repository; separation after 2026-12-11), configuration, deployment candidate, open items. Frontend-to-backend API through the `/v1` proxy, no CORS needed with the proxy; backend `FRONTEND_ORIGIN` CORS kept per TECHSTACK §4.5 (PR #88 review). |
