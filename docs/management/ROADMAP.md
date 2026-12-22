# fresh-adventure — Project Roadmap

| Field | Value |
| --- | --- |
| Document | ROADMAP.md |
| Version | 0.11 |
| Status | DRAFT |
| Last Updated | 2026-12-22 |
| Approved by | Pending |
| Approval Date | Pending |
| Document Owner | 지혜인 (Project Manager) |
| Scope | Project milestones, weekly goals, critical dependencies, schedule decisions, and update rules |
| Task-level source | Notion WBS (kanban). This document summarizes it by week and milestone |

## Korean Summary

- 프로젝트 전체 일정을 주차·마일스톤 단위로 보여 주는 문서다. 일감 단위 진행은 Notion WBS가 기준이다.
- 기준 문서: **PTS v1.0, TEAM_ROLES v0.10(승인 기준선; v0.11 PROPOSED), 기획안 v5.4(2026-12-10 승인), TECHSTACK v0.7(승인), DATA_SPEC v0.4(승인, data 레포)**. MVP v0.8·PRD v0.1은 아직 DRAFT라, 그 문서에서 온 내용(우선순위 등)은 [Proposed]로 표시한다.
- **일정은 평일 기준이다.** 주말과 공휴일(12/25, 1/1)에는 일하지 않는다. **12/24(목)는 팀 전원 휴가**라 기능 완성은 12/23(수)이다.
- 일정: 12/18 1차 발표·주요 기능 시연, 12/23 기능 완성, 12/31 기능 동결, **1/8 경진대회(발표) 확정**. **최종 결과물 제출일은 [미정]**(TEAM_ROLES R8).
- 화면 구성(기획안 v5.4): AI 소싱(브리핑 포함, 키워드 버튼 삭제), 상품 인텔리전스(도입 시뮬레이션 포함), 후보 비교(상품 탐색 화면 삭제, #82), 소싱 리포트·제안서, 기록·모아 보기. 도입 검토 기록은 **12/18 뒤에 채택 여부를 정하고**, 프로토타입에는 `2차 시연`으로 둔다.
- **12/11 결과 테이블 마일스톤 상태:** 마트 12개(BS01·BS02·MK01·MK02·MK04·DQ01), 공유 Compose 통합 실행 4명 성공(#113), 백엔드 지표 API 6개·`/items`·`/evidence`, 프런트 앱 골격·차트 어댑터·Vitest, 등급 명세 초안(#119)까지 됐다. **남은 것:** MK02·MK04 API, 차트 컴포넌트, React 1차 화면.
- **1차 시연 위험:** React 1차 화면(12/16) ← 차트 컴포넌트(V03) ← MK02·MK04 API가 이어져 있다. 등급(SG01)은 명세 초안 단계라 12/18 화면의 등급 표시 방법을 정해야 한다. 통합 테스트 담당(R22)은 이선진으로 확정됐다(2026-12-21).
- **12/18 1차 발표 완료.** 멘토 피드백 후속(판매가, EDA 보강, 품목 인사이트 → 다음 분석, 목표 범위와 현재 범위, 강조)은 §3.1에 담당·마감과 함께 정리했다. 담당은 TEAM_ROLES v0.12(PROPOSED)의 제안이라 [Proposed]다.
- **최종 발표 자료와 발표는 지혜인**이 맡는다(PM, 2026-12-21). 발표 재료(EDA, 품목 인사이트, 범위 표)는 12/29–12/30까지 각 담당이 넘긴다. **발표 준비는 12/30–1/7**(자료 제작 12/30·12/31·1/4, 1차 리허설 1/5, 자료 확정 1/6, 최종 리허설 1/7)이고, 팀 개발 일정(12/31 동결, 1/4–1/6 버그 수정)은 그대로다. 예상 질문·답은 각 담당이 1/4까지 초안을 넘기고 1/6에 확정한다.
- 통합 테스트 조율(R22)은 이선진으로 확정(2026-12-21). AWS EC2 배포는 **필수**다(과정 안내서, TECHSTACK §2·§6, MVP 최종 합격 조건). 담당자를 따로 두지 않고 **팀원 모두 각자 배포해 본다**(R21, 팀 결정 2026-12-21). 각자 PC에서 실행하는 것(12/17)은 개발할 때의 방식이다.
- **AWS 비용 규칙(TEAM_ROLES §3.1):** 비용은 각자 자기 계정이 책임진다. 배포 전에 AWS Budgets 알림을 설정한다(알림은 비용을 막지 않는다). 안 쓸 때는 EC2를 끈다. 확인이 끝나면 EBS·S3·고정 IP·RDS까지 지운다. 1/8 발표용 배포는 한 개만 정하고 나머지는 정리한다. **AWS 비용 관리는 이선진**(2026-12-21): 1인당 예산과 비용 부담 안을 정리해 팀에 올리고(결정은 다 같이), 배포 확인 뒤 네 명 모두 정리했는지 확인한다. 1인당 예산과 비용 부담은 아직 정하지 않았다.
- **데이터 자동 갱신(main #171, 김민지 제안, 2026-12-21 네 명 합의):** 손으로 받던 수집·마트 갱신을 자동으로 바꾼다. 데이터랩 키 보유자인 **김민지 서버 한 곳**에서 수집 → 지표 → 마트 → DQ01까지 돌리고, 다른 배포는 그 마트 CSV를 받아 적재한다. 주기는 데이터랩 주 1회, 정산정보·KAMIS 월 1회(전월이 끝난 뒤). 실패하면 이전 마트를 그대로 두고, 알림은 로그로 시작한다. **V4 시험(12/22–12/23)** 동안은 마트를 바꾸지 않고, **1/4 동결 때 발표 숫자를 한 번 맞춘 뒤 갱신을 끈다.** 멈춘 날과 다시 켠 날은 #171에 남긴다. 일정: 한 번에 돌리는 실행 스크립트 12/22–12/23(12/21 병합: data #92·#93·#94·#96·#97·#99·#100), 수집기 새 기간 모드·BI04 칸·형식 검사 12/28–12/29, cron과 TECHSTACK §5·ARCHITECTURE §2·DATA_SPEC 문서 12/30–12/31(서버가 없으면 12/31까지 손으로 실행). 문서와 시험의 숫자는 기준 스냅샷과 함께 적는다.
- **사용자 테스트(PV1, USER_TEST 0.1, fe #68):** 12/28(월) 10:30–11:10, 처음 방문하는 멘토님 한 분을 대리 참가자로 로컬·마트 zip v5에서 진행한다(v6 갱신은 세션 뒤). 12/29 결과 정리, 12/31 동결 전 수정. 사용자 검증 완료가 아니라 초기 사용성 테스트로 표현한다.
- 주간 회의 뒤 PM이 달라진 점을 반영하고 Revision History에 남긴다.

## 1. Basis and Status of Inputs

This roadmap does not define scope, ownership, or methods. It links to the documents that do.

| Input | Used for | Status |
| --- | --- | --- |
| [PTS v1.0](../planning/PTS.md) | Product scope (§7.2, including Introduction Simulation), validation scope (§16: V1–V8, PV1; V9, S1 optional), project schedule constraint (§18) | APPROVED 2026-12-01 (D-003) |
| [TEAM_ROLES](../planning/TEAM_ROLES.md) §14 | Task set, owners, milestones (§14.3, working days), reduction order (§14.4) | v0.10 APPROVED 2026-12-07 (baseline). v0.11 PROPOSED: DA4, DATA_FEASIBILITY, and the simulation calculation function (SIM) move to 이선진; §14.3 dates aligned with this roadmap; D-009 wording. v0.12 PROPOSED: first-presentation feedback owners, final presentation (R2, R3), integration coordination (R22, 이선진 decided 2026-12-21), AWS deployment by each member with cost rules (R21, §3.1) |
| [DECISION_LOG](../DECISION_LOG.md) | D-005 items and market data sources; D-007 merge approval; D-008 document placement; D-009 no project-lead role (approval by team agreement) | v0.10 APPROVED 2026-12-07; D-009 PROPOSED (agreed in issue #104); D-010 LLM provider PROPOSED (PR #121) |
| [Proposal v5.4](../proposal/proposal_v5.4.md) ([Korean review version](../proposal/proposal_v5.4_ko.md)) | Service composition (§4), data scope (§6), validation scope (§8-2), key schedule (§9-2), remaining decisions (§10) | APPROVED 2026-12-10 (team agreement, PR #87, record #97). Where it differs from PTS v1.0, PTS v1.0 prevails. [Proposal v4.5](../proposal/proposal_v4.5.md) stays the detailed reference until MVP, PRD, DATA_FEASIBILITY, ANALYTICS, and the AI evaluation document are approved |
| [MVP v0.8](../planning/MVP.md), [PRD v0.1](../planning/PRD.md) | Feature priorities (P0–P2), acceptance criteria, first-demonstration scope (MVP §8) | DRAFT |
| [TECHSTACK v0.7](../architecture/TECHSTACK.md) | Technologies installed before page work; [Open] items (LLM provider, RAG store, deployment) | APPROVED 2026-12-10 (v0.6 Vitest, v0.7 EDA tools) |
| DATA_SPEC v0.4 (`fresh-adventure-data`), [DATA_CONTRACT v0.5](../contracts/DATA_CONTRACT.md), [API_SPEC v0.2](../contracts/API_SPEC.md) | Mart tables and the DATA–BE–FE handoff | DATA_SPEC APPROVED 2026-12-10 (data #67, #68); DATA_CONTRACT and API_SPEC DRAFT |
| [BUSINESS_ANALYTICS v0.9](../analytics/BUSINESS_ANALYTICS.md), [MARKETING_ANALYTICS v0.11](../analytics/MARKETING_ANALYTICS.md), [ANALYTICS v0.2](../analytics/ANALYTICS.md) | BS01–BS03, MK01–MK04, Sourcing Grade (SG01; v0.3 draft in PR #119) | DRAFT |
| [Representative items (16)](../analytics/대표품목_16개_확정안.md) | MVP item set | Confirmed 2026-12-01 (D-005) |
| Notion WBS | Task status, dates, assignees | Updated 2026-12-11 to match the repositories |

Status markers: items without a marker follow PTS v1.0, TEAM_ROLES v0.10, proposal v5.4, or a recorded team decision. **[Proposed]** marks content from a proposed or draft document that may change.

## 2. Milestones

Milestone dates are working days (weekends, 12/25, and 1/1 excluded; 12/24 is a team-wide day off). The project competition (presentation) on 1/8 is confirmed (PM, 2026-12-03). The final deliverable submission date is still [미정] (TEAM_ROLES R8); PTS v1.0 §18 lists 1/7 as a schedule constraint.

| Date | Milestone | Exit criteria | Status (2026-12-21) |
| --- | --- | --- | --- |
| 12/4 (Fri) | Data, contracts, interfaces | Collectors delivered; DATA_FEASIBILITY started; TECHSTACK draft with MVP and PRD; chart component interface agreed; PERSONA and DESIGN started | Done |
| 12/11 (Fri) | Result tables | TECHSTACK approved before page implementation; data marts; evidence status (DQ01); indicator result tables BS01–BS02 and MK01–MK02 with agreed schemas; grade specification draft; APIs; pages running on mock data | Mostly done: TECHSTACK v0.7 and DATA_SPEC v0.4 approved; 12 mart tables (BS01, BS02, MK01, MK02, MK04, DQ01); shared Compose run by all four members (issue #113); item metric APIs, `/items`, `/evidence`; SG01 draft (PR #119); pages on mock data in prototype v2. **Open:** MK02 and MK04 APIs; React pages |
| **12/18 (Fri)** | **First presentation and demo of key features** | Product Intelligence and Candidate Comparison on real data; AI sourcing as prototype or limited real flow (analytics-only path if DA4 is open). The actual scope follows implementation progress (R30) | Held on 12/18. Grades shown with the "명세 승인 전 · 경계 미확정" label (R30, main issue #157). Mentor feedback follow-up in §3.1 |
| 12/23 (Wed) | Feature completion | Sourcing Grade v1 (SG01); AI sourcing and reports (AI01–AI02); briefing signals (MK04); Introduction Simulation (SIM function and API); remaining MVP pages | In progress (W4) |
| 12/31 (Thu) | Feature freeze | V1–V8 results; PV1 user testing and fixes; deployment | Planned |
| [미정] | **Final deliverable submission** | Date not decided (R8). PTS §18 lists 1/7 (Thu) | Open |
| **1/8 (Fri)** | **Project competition (presentation)** | Confirmed (PM, 2026-12-03) | Confirmed |

### 2.1 Feature Scope by Milestone

Features follow proposal v5.4 §4 (approved). Priorities are from MVP v0.8 §3 (DRAFT) and stay **[Proposed]** until MVP approval.

| Feature (proposal v5.4 §4) | Priority, MVP v0.8 [Proposed] | 12/18 first demo | 12/23 feature completion | W5 |
| --- | --- | --- | --- | --- |
| AI Sourcing Assistant (4-1) | P0 | Prototype or limited real flow; analytics-only path if DA4 is open | Tool calling and reports (AI01–AI02); LLM provider per D-010 once approved | RAG document evidence (DA4, decision 12/14) |
| AI Sourcing Briefing on the AI Sourcing screen (4-2): signal cards with [근거 보기] and the ⓘ notice; no keyword buttons (proposal v5.3, #73); item names open Product Intelligence | P0 core, P1 detail tab | Signal cards from the MK04 mart (interest surge, upcoming season, growth with interest, evidence gap) | Weekly AI summary line | — |
| Product Intelligence (4-1): market size and growth, interest, seasonality calendar, price and monthly price index, shipping season. Opens the items in the last 7 days of reports (★ included) and this week's signal cards (#82) | P0 | Real data. Seasonality is the calendar (interest start week, shipping months, last 12 months of the price index); no interest trend line or sparklines (MARKETING_ANALYTICS §3, fe #19) | Grade evidence added | — |
| Sourcing Grade (PTS §8; ANALYTICS SG01) | P0 | Display method to decide (§6): spec draft only | v1 (N/A when evidence is insufficient) | V2–V4 |
| Candidate Comparison (4-3): product search screen removed (#82); candidates from the items Product Intelligence opens; comparison table, bars, and price-index heatmap (2–4 items) | P0 (two candidates) | Real data if the pages are ready | Complete | — |
| Introduction Simulation — part of Product Intelligence (PTS §7.2). MD-assumption calculation, separate from the grade; KAMIS wholesale price as a reference only | P0 | Prototype screen only (`2차 시연`) | Calculation function done (be #13); API `POST /v1/simulations` and screen (fe #30) | Formula check (V2) |
| Sourcing report and proposal (4-4); proposal only on user request | P0 | Prototype | Report with evidence; 'Generate proposal' | — |
| AI research progress display ('탐험 중') (4-5) | — | If the AI flow is shown | Final graphic (DESIGN v0.6 burrow loading) | — |
| Introduction Review Record (4-6, additional candidate) | P1 (stage 1), P2 (stage 2) | Not implemented; prototype marked `2차 시연` | Adoption decided after 12/18 (MVP §3) | Stage 2 only if adopted |

## 3. Weekly Plan

Owners follow TEAM_ROLES v0.10 §14.2, with the v0.11 changes (SIM, DA4, DATA_FEASIBILITY to 이선진) marked where they apply.

### W1 — 11/30 to 12/4 (done)

PTS v1.0 (12/1), TEAM_ROLES v0.8 (12/2), and proposal v5.2 (12/3) approved; collectors delivered (DataLab, standard codes, KAMIS, KOSIS background, holiday information, wholesale settlement data for 16 items); TECHSTACK, MVP, PRD, PERSONA, DESIGN, MARKET_RESEARCH, and COMPETITOR_ANALYSIS started.

### W2 — 12/7 to 12/11 (done except the items below)

| Area | Result |
| --- | --- |
| Planning | conventions v0.4, TEAM_ROLES v0.10, D-007, D-008 approved (12/7); proposal v5.3 (12/9) and v5.4 (12/10) approved; MVP v0.8 and PRD v0.1 drafts; D-009 agreed in issue #104 |
| Technology stack | TECHSTACK v0.3–v0.7 approved (12/7–12/10): Python 3.13, PostgreSQL, FastAPI, React + TypeScript + Vite, ECharts, Docker Compose, Vitest, EDA tools |
| Contracts | DATA_SPEC v0.2–v0.4 approved (data repository); DATA_CONTRACT v0.5, ERD v0.3, ARCHITECTURE v0.3, API_SPEC v0.2 drafts |
| Data | 12 mart tables and one-transaction load (`load_marts.py`); DQ01 evidence status and source coverage; BI01 EDA; BI02 comparison model |
| Indicators | BS01, BS02 (volatility, monthly price index, shipping season), BS03 formulas and test cases (BUSINESS_ANALYTICS v0.8–v0.9); MK01 relative interest, MK02 rising start week, MK04 weekly surge and briefing signals (MARKETING_ANALYTICS v0.11) |
| Backend | FastAPI structure, Dockerfile, Alembic; item metric APIs (`/market`, `/market/monthly`, `/prices/monthly`, `/price-index/monthly`, `/price-volatility`, `/interest`), `/items`, `/evidence`; simulation calculation function and unit tests (이선진, be #13) |
| Frontend | DESIGN v0.5–v0.6 (fe repository); CHART_INTERFACE v0.1 and chart adapters C1–C5; app skeleton (Vite, React, TypeScript, ECharts, `/v1` proxy); Vitest with adapter tests; prototype v2 (seasonality calendar, simulation screen) |
| Integration | Shared Compose (db → mart-load → backend) run by all four members (12/10–12/11, issue #113) |
| **Carried to W3** | MK02 and MK04 APIs (김한승); chart components (V03, 김민지); React first-demo pages (J08b, 지혜인); SG01 review (PR #119) |

### W3 — 12/14 to 12/18

| Date | Goals |
| --- | --- |
| 12/14 (Mon) | DA4 decision (RAG document corpus; 이선진, 김한승). MK02 and MK04 APIs for the seasonality calendar and briefing (김한승; date to agree, needed before the pages are finished on 12/16) |
| 12/14–12/16 | React first-demo pages on real APIs: app shell, routing, AI Sourcing with briefing, Product Intelligence (J08b, 지혜인, by 12/16); chart components and data–visualization link (V03, D22v, 김민지, by 12/16); first-demo integration, data checks, and fixes (all, 12/14–12/15) |
| 12/17 (Thu) | DATA_CONTRACT, DATA_SPEC, and ERD revisions closed for the demo (김민지); TEST_PLAN (김한승); MK02 section and MARKET_RESEARCH, COMPETITOR_ANALYSIS (지혜인); presentation material, two rehearsals, and screen recording (all, 12/14–12/17); demo scenario (J13, 지혜인) |
| **12/18 (Fri)** | **First presentation** |

### W4 — 12/21 to 12/23 (12/24 team day off, 12/25 holiday)

| Area | Goals |
| --- | --- |
| Follow-up | First-presentation feedback and W4 plan adjustment (12/21; actions in §3.1); Introduction Review Record adoption decision; DESIGN colour pass 2 (Q9) |
| Product | Sourcing Grade v1 (SG01); AI sourcing (tool calling and reports, AI01–AI02); weekly AI summary; proposal generation on request; simulation API wiring (이선진, reviewed by 김한승) |
| Frontend | Remaining MVP pages: Candidate Comparison, sourcing report with 'Generate proposal', Introduction Simulation (fe #30; DESIGN §14.5 by 12/23) (J09b); BI chart components in pages (J15) |
| Data and BI | Remaining charts (V04); BI04 reconciliation; ARCHITECTURE. Data refresh (main #171, 김민지): one script for indicators → marts → DQ01 → load, with period arguments for the indicator scripts (definitions unchanged; each owner reviews), 12/22–12/23 (merged 12/21: data #92 BS02, #93 build_marts, #94 refresh script, #96 BS01, #97 MK01, #99 BS01 and MK01 steps; load row-count check, data #100). The shared marts stay on zip v4 during V4 (#159, 12/22–12/23) |
| Optional | Customer segment interest (MK03, P2) |

### 3.1 First-Presentation Feedback Follow-up (12/18)

Mentor feedback from the first presentation (12/18), as recorded in the W3 weekly log (`docs/weekly/`). Owners are **[Proposed]** in TEAM_ROLES v0.12 and become firm when it is approved. Dates are working days.

| Feedback | Action | Owner [Proposed] | Due |
| --- | --- | --- | --- |
| Add a selling price so the rough margin is visible; wholesale quality is a later task | Use the KAMIS distributor (대형마트 등) retail price as the selling-price reference in the Introduction Simulation (main issue #164). Extract the distributor rows from the collected KAMIS retail data, check one item against the KAMIS web download, and load into a mart | 김민지 | Web check: 12/23. Mart load (Level 3 schema change): 12/23, or 12/28 if that is not possible (data #91) |
| | Unit, variety, and grade rules (decided in #164 on 12/18); BUSINESS_ANALYTICS §5 update. The margin is calculated from the selling price the MD enters; the KAMIS distributor price is shown beside it as a reference only and does not fill the selling-price field (#164) | 이선진 | 12/23 |
| | API fields `kamis_retail_reference_price`, `kamis_retail_reference_unit`, and `kamis_retail_reference_ym` (BUSINESS_ANALYTICS v0.13 §5.8); API_SPEC §3.1 | 김한승 (main #169 §6 item 13) | 12/28–12/29 (after the mart is merged) |
| | Selling-price reference on the simulation screen (wording 이선진, as in fe #30) | 지혜인 (J09b) | After the data PR and the API field (order in #164: data → be → fe) |
| Show the EDA properly: how large the outliers are and what the trends are | Common EDA and sourcing insights: BI01_FINDINGS v0.3 on the v4 marts, with eight sourcing insights, outlier shares, and presentation charts (data issue #89) | 김민지 | 12/30 |
| | Review and interpret the price and volume insights in data #89 (insights 1–3 and 5–7) from the BS01 and BS02 definitions; no separate price and volume EDA | 이선진 | 12/30 |
| | Consumer interest EDA: review data #89 insight 4 (interest start before shipping start, MK02) and cover insight 8 (holiday effect needs weekly data): weekly interest around 설 and other holidays, spikes, and season-start outliers (MK01, MK02). BI01 reads only the MK01 derived values, so the weekly part is not covered yet. Uses derived values (YoY %, multiples of the 3-year same-week baseline, surge flags, ISO weeks) prepared locally by 김민지 from the analyses 지혜인 specifies; DataLab raw values stay with the key holder and are not committed to any repository (DATA_SPEC §2, ARCHITECTURE §2). Charts are drawn from the derived values | 지혜인 | 12/30 |
| Show the flow "this insight on one item led to the next analysis" | One item, one slide per domain owner: 김민지 (evidence status), 이선진 (price and volume → simulation), 지혜인 (MK01: all items negative → cause check → relative interest growth, MARKETING_ANALYTICS_EVIDENCE), 김한승 (grade sensitivity V4 → boundaries) | All (each domain owner) | 12/30 |
| Separate "what we aimed for" from "what we have now"; explain how it extends for MDs | One table: original goal, current scope, and extension path (for example BA02–BA04 suspended, weather data deferred) | 김한승 (PTS, MVP, PRD owner) | 12/29 |
| Emphasize what matters most | Applied in the final deck | 지혜인 (final deck); all members at the rehearsals (1/5, 1/7); expected questions and answers drafted by each domain owner by 1/4 | 1/6 |

Feedback from the 12/14 mentoring (fill one-month price gaps, mark long gaps such as 딸기 as unavailable) was applied in fe #42, #43, and #45.

### W5 — 12/28 to 12/31 (1/1 holiday)

| Area | Goals |
| --- | --- |
| Validation | Mandatory (PTS §16): V1–V8 and PV1 user testing (USER_TEST, 지혜인). Optional: V9, S1; comparison of general LLM use with AI sourcing (proposal §8-2, [제안]). Pass criteria are fixed before testing. PV1 schedule (USER_TEST 0.1, fe #68): plan by 12/23; one session on 12/28 (Mon) 10:30–11:10 with the first-visit mentor as a proxy participant, run locally on mart zip v5 (the v6 refresh runs after the session); results on 12/29; fixes by all members before the 12/31 freeze. Described as an early usability test, not completed user validation |
| Delivery | RAG document evidence; deployment on AWS EC2 with Docker is required (capstone guide, TECHSTACK; MVP final acceptance): no single owner, each member deploys on their own (R21, team decision 2026-12-21). AWS cost rules (TEAM_ROLES v0.12 §3.1): each member pays for their own account; set an AWS Budgets alert before deploying (an alert does not stop spending); stop EC2 when not in use; after checking, delete EBS, S3, Elastic IP, and RDS too; choose one deployment for 1/8 and clean up the rest. AWS cost management: 이선진 (2026-12-21), who drafts the budget and payment proposal and confirms cleanup. Open: budget per member and payer. Frontend static hosting (J14, 지혜인) on 12/28, before each member deploys: Nginx serves the React build on EC2 (`/v1` relative path and Nginx proxy, fe #88). Running the app on each member's PC (12/17) is the development setup |
| Data refresh | Main #171 (김민지; agreed by all four members 2026-12-21): runs on 김민지's server only (DataLab key holder); other deployments load the mart CSVs it builds. DataLab weekly; 정산정보 and KAMIS monthly, after the month ends. 12/28–12/29: new-period modes for the three collectors (started 12/21 without API calls: KAMIS data #101 merged, 정산정보 data #102 in review, DataLab open) and BI04 column and format checks instead of row counts; first refresh after V4 (with the DataLab refetch in #172). 12/30–12/31: cron on that server and TECHSTACK §5 (scheduler), ARCHITECTURE §2, DATA_SPEC updates; if the server is not ready, the script is run by hand until 12/31 and cron starts when it is. A failed step keeps the previous marts; failures are logged. Figures in documents and tests are written with their snapshot |
| Presentation | Inputs for the final deck by 12/29–12/30 (§3.1). Presentation preparation (지혜인) starts 12/30: deck built on 12/30, 12/31 (draft shown at the mentor visit), and 1/4 |

### W6 — 1/4 to 1/8

Bug fixes after feature freeze (1/4–1/6), final figures check (figures fixed with the 1/4 data snapshot; the automatic refresh is turned off after it, main #171), documentation consistency, first rehearsal (1/5), presentation material and expected questions fixed (1/6), final rehearsal with mock Q&A (1/7), competition presentation (1/8, confirmed). Screen changes after 1/6 are told to 지혜인 first. Final presentation material and delivery: 지혜인 (R2, R3; PM, 2026-12-21); all members review the deck at the rehearsals. The final deliverable submission date is [미정] (R8); rehearsal and material dates are rechecked once it is decided.

## 4. Critical Dependencies

| Upstream | Downstream | Needed by | Status (2026-12-11) |
| --- | --- | --- | --- |
| Mart tables (BS01, BS02, MK01, MK02, MK04, DQ01) | APIs, charts, briefing, grade | 12/11 | Done (12 tables) |
| MK02 and MK04 APIs | Seasonality calendar interest row; briefing signal cards | Before 12/16 (date to agree) | Not started (marts ready) |
| Chart components (V03) on the adapters (C1–C5) | First-demo pages | 12/16 | Adapters done (fe #29); components open |
| React first-demo pages (J08b) | Presentation recording, demo scenario | 12/16 | App skeleton only |
| SG01 specification (PR #119) | Grade module, grade display, AI reports | Spec agreed before W4 | Draft in review (D1, D2, D7, D8 answered) |
| DA4 (RAG corpus) | AI01 retrieval, V7 | 12/14 | Scheduled |
| LLM provider (D-010) | AI01 implementation | Before W4 | PROPOSED (PR #121); client skeleton (be #16) |
| Simulation screen structure (fe #30) and function (be #13) | Simulation API and page | W4 | Ready |
| Introduction Review Record adoption | W4 scope | After 12/18 | Open |
| PERSONA and USER_SCENARIO (이선진) | PV1 test tasks (지혜인) | W4 | Drafts (v0.5, v0.2) |
| Data refresh server and cron (main #171, 김민지) | Automatic refresh; 1/4 figure snapshot | 12/30 (manual runs until then) | Added 2026-12-21: refresh script partly merged; collectors and cron open |

Handoff rules (result tables are the handoff; one implementation per indicator) are defined in TEAM_ROLES §7.2 and §13.

## 5. Progress Snapshot (2026-12-11)

| Item | State |
| --- | --- |
| Governance | conventions v0.4, TEAM_ROLES v0.10, DECISION_LOG v0.10 (D-007, D-008) approved 12/7. D-009 (no project-lead role; document approval by team agreement) agreed in issue #104; TEAM_ROLES v0.11, conventions v0.5, RULES v0.8 PROPOSED |
| Proposal | v5.4 approved 12/10 (product search screen removed, Product Intelligence item scope, shipping season) |
| Approved technical documents | TECHSTACK v0.7 (12/10); DATA_SPEC v0.4 (12/10, data repository) |
| Draft documents | MVP v0.8, PRD v0.1, API_SPEC v0.2, ANALYTICS v0.2 (v0.3 SG01 in PR #119), TEST_PLAN v0.2, DATA_CONTRACT v0.5, ARCHITECTURE v0.3, ERD v0.3 (data), BUSINESS_ANALYTICS v0.9, MARKETING_ANALYTICS v0.11, PERSONA v0.5, USER_SCENARIO v0.2, DATA_FEASIBILITY v0.2, DESIGN v0.6 (fe), MARKET_RESEARCH v0.12, COMPETITOR_ANALYSIS v0.4 |
| Data | 12 mart tables loaded by the shared Compose `mart-load` step; mart CSVs outside Git, shared as a dated zip (data issue #41) |
| Backend | Item metric APIs, `/items`, `/evidence`, health; simulation function; LLM client skeleton in review (be #16) |
| Frontend | App skeleton, chart adapters with 28 Vitest tests, prototype v2 on GitHub Pages; React pages not started |
| Integration | All four members ran db → mart-load → backend (issue #113) |
| Notion WBS | Updated 12/11 to match the repositories: data, DQ01, BS01–BS03, SIM function, backend structure, chart interface and BI specification marked done; V03 in progress; integration retry (12/14) stopped |

## 6. Open Schedule Decisions

| ID | Decision | Affects | Source |
| --- | --- | --- | --- |
| R8 | Final deliverable submission date (PTS §18 lists 1/7). The competition on 1/8 is confirmed | W6 | TEAM_ROLES §16; PTS §18 |
| R27 | Workload re-estimation for the PTS v1.0 task set | W4 | TEAM_ROLES §16 |
| R31 | BA02–BA04 treatment (suspended in Notion) | W4 | TEAM_ROLES §16 |
| — | Introduction Review Record adoption (after 12/18) | W4 | MVP §3; proposal v5.4 §4-6 |
| — | Monthly interest curve (seasonal index) and holiday alignment, decided after the first demonstration | W4 | MARKETING_ANALYTICS §3 |
| — | LLM provider (D-010) and RAG corpus (DA4, 12/14) | W3–W4 | DECISION_LOG; DATA_FEASIBILITY §4 |
| — | Where the refresh server hands mart CSVs to the other deployments (not in the public repository; the team drive until decided) | W5 | Main #171 (김한승, 김민지) |

Resolved in v0.10: data refresh moves from manual to automatic (main #171; place, frequency, pause rule, failure handling, and dates agreed by all four members, 2026-12-21).

Resolved in v0.9: R30 first-demo scope (grades shown with the "명세 승인 전 · 경계 미확정" label, main issue #157); R2 and R3 for the final presentation (지혜인, PM, 2026-12-21); R21 AWS deployment (required; no single owner, each member deploys on their own; team decision, 2026-12-21; cost rules in TEAM_ROLES §3.1, cost management 이선진); R22 end-to-end integration coordination (이선진, with 김민지 for the shared Compose; decided 2026-12-21).

Resolved since v0.7: document phase order versus TEAM_ROLES §14.3 (§14.3 dates aligned in TEAM_ROLES v0.11); briefing keyword buttons removed (proposal v5.3); product search and AI question connection (product search screen removed, proposal v5.4); TECHSTACK approval before page work (v0.3–v0.7); 정산정보 terms (DA3, BUSINESS_ANALYTICS v0.3).

## 7. Scope Reduction

If the schedule slips, reduce scope in the order defined in TEAM_ROLES §14.4. The first items to drop are optional documentation and MK03. Data quality, indicator validity, Sourcing Grade with evidence, attributed reports, V1–V8, PV1, and integration and deployment testing are preserved. The Introduction Review Record is not scheduled unless it is adopted after 12/18.

## 8. Update Rules

- The Project Manager updates this document after each weekly meeting and records changes in the Revision History.
- Notion WBS is the source for task status. When the two differ, update this document to match Notion, or raise the difference at the next meeting.
- When TEAM_ROLES, PTS, MVP, or the proposal changes, update the affected sections and the Basis table (§1).
- Do not record DataLab values, credentials, or private repository internals here; this repository is public.

---

## Revision History

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-02 | DRAFT | Initial draft based on PTS v1.0, TEAM_ROLES v0.7 (proposed), proposal v4.2 (proposed), and Notion WBS as of 2026-12-02. |
| 0.2 | 2026-12-02 | DRAFT | Rebased on TEAM_ROLES v0.8 (approved 2026-12-02) and proposal v4.3: removed [Proposed] markers from TEAM_ROLES content; applied paired context ownership (PERSONA and USER_SCENARIO to 이선진; MARKET_RESEARCH and COMPETITOR_ANALYSIS to 지혜인) and the BS05 and MK05–MK06 handoffs; added the BS01 data-source discrepancy and R2, R3, R31 to open decisions. Same day: added D-005 and proposal v4.4 to the basis; marked the BS01 data-source item resolved (D-005); noted TEAM_ROLES v0.9 as proposed. Added MARKETING_ANALYTICS v0.1 (basis, W2 signal thresholds, W3 MK04 implementation, dependency, snapshot). Added §2.1 feature scope by milestone from proposal v4.4 §4 (priorities, 12/18 exclusions, review record stages 1–2); expanded W5 validation (V1–V8 contents, PV1 understanding check, §8-3 evaluation set); added BS01 code lists to W2; added MVP screen scope, review-record decisions 13–23, and data terms checks to open decisions; updated the Notion WBS snapshot. |
| 0.3 | 2026-12-03 | DRAFT | Moved the proposal basis to v5.2 (approved 2026-12-03; PR #24, #30; issue #25 closed), with v4.5 as the detailed reference for priorities, meeting action items, and decisions 1–33 until the context documents are approved (v5.2 header). §1: added PTS §7.2, §16, §18; proposal v5.2 approved; MARKETING_ANALYTICS v0.2 and BUSINESS_ANALYTICS v0.1 (both merged); PR #28 merged. §2: final deadline 1/7 and competition 1/8 from PTS §18, noted as [미정] in v5.2 §9-2 (R8 open); 12/18 renamed to first presentation and demo of key features. §2.1: rebuilt on the v5.2 feature set (briefing inside the AI Sourcing screen with keywords in the question box and three briefing principles, product search merged with candidate comparison, report with on-request proposal, '탐험 중' progress display); Introduction Simulation [확정] under Product Intelligence (v5.2 4-1, PTS §7.2); only the Introduction Review Record remains subject to adoption, with the simulation runnable inside it; "Sourcing Grade" per PTS §8 and v5.2 6-3; v4.5 priorities kept as [Proposed]. §3: added 12/2 meeting follow-up and v5.2 approval to W1; MVP decisions, BS03, and briefing detail tab to W2; proposal generation to W4; split W5 into mandatory (PTS §16) and optional validation, with the general-LLM comparison as optional ([제안] in v5.2 §8-2); dates to W6. §4: added screen layout, simulation, and review-record dependencies. §5: snapshot as of 12/3. §6: R8 restated; added v5.2 §10 decisions; data row adds RAG sources [미정] (DA4). KOSIS: collector merged 12/3 (data PR #7), recorded in §3 W1 and §5; the Notion D10 card was marked done (12/3), and the earlier KOSIS status gap is removed from §6. |
| 0.4 | 2026-12-03 | DRAFT | Schedule: the project competition (presentation) on 1/8 is confirmed (PM, 2026-12-03); the final deliverable submission date remains [미정] under R8 (PTS §18 lists 1/7). Updated the Korean summary, §2 note and milestone table, W6, and the R8 row. |
| 0.5 | 2026-12-03 | DRAFT | Document phase order per TEAM_ROLES §5.1 (issue #36): added TECHSTACK to W1–W2 with MVP and PRD (approved before page work); moved DATA_SPEC, ERD, ARCHITECTURE, and DATA_CONTRACT to W2–W3 after MVP and PRD, with collected-source sections and BS01–BS02 and MK01–MK02 result-table schemas first in W2 as an interim contract. Updated the Korean summary, §1 (TEAM_ROLES §5.1; Notion date), §2 12/6 and 12/13 exit criteria, §3 W1 Contracts, W2 Technology stack and Contracts, W3 Contracts, §4 dependencies, §5 Notion WBS (12/3 alignment), and §6 (§5.1 vs §14.3 gap). |
| 0.6 | 2026-12-09 | DRAFT | Working days only (weekends and the 12/25 and 1/1 holidays excluded), matching the Notion WBS reschedule of 2026-12-09: milestones 12/6 → 12/4, 12/13 → 12/11, 12/27 → 12/24, 1/3 → 12/31 (feature freeze; bug fixes 1/4–1/6); weeks W1–W5 end on Friday (W4 on 12/24, W5 on 12/31); contracts by 12/17; first-presentation follow-up on 12/21; dependency dates 12/11 and 12/4. No scope change |
| 0.7 | 2026-12-09 | DRAFT | 12/24 is a team-wide day off: feature completion 12/24 → 12/23 (Wed); W4 is 12/21–12/23. Matches the Notion WBS. No scope change |
| 0.8 | 2026-12-11 | DRAFT | Rebased on proposal v5.4 (approved 2026-12-10), TEAM_ROLES v0.10 (approved; v0.11 proposed), TECHSTACK v0.7 and DATA_SPEC v0.4 (approved), MVP v0.8 and PRD v0.1 (drafts), D-007 to D-010. §1 basis table rewritten. §2: status column; 12/11 milestone mostly met (12 marts, Compose run by all members, item APIs, SG01 draft), MK02 and MK04 APIs and React pages carried over. §2.1: v5.4 features (no keyword buttons, product search screen removed, Candidate Comparison, Product Intelligence item scope); priorities from MVP v0.8 [Proposed] (Introduction Simulation, briefing core, two-candidate comparison as P0, per the MVP follow-up note); first-demo seasonality calendar; Introduction Review Record decided after 12/18. §3: W1 and W2 recorded as done with results; W3 by date (DA4 12/14, J08b and V03 by 12/16, documents and rehearsals 12/17); W4 adds DESIGN pass 2, simulation API wiring (이선진), J09b, J15. §4: dependency status column, new MK02 and MK04 API, chart component, SG01, D-010 rows. §5: snapshot as of 12/11. §6: R30 now includes grade display before SG01 v1; R22 first; resolved items listed |
| 0.9 | 2026-12-21 | DRAFT | First-presentation follow-up. Korean summary updated. §1 TEAM_ROLES row notes v0.12 (PROPOSED). §2 status as of 12/21: 12/18 held, grades shown with the label agreed in main issue #157 (R30); 12/23 in progress. §3 W4 links the follow-up; new §3.1 lists the 12/18 mentor feedback with actions, [Proposed] owners (TEAM_ROLES v0.12), and dates: selling-price reference from KAMIS distributor retail prices (#164), EDA by domain (interest EDA by 지혜인), one-item insight slides by each domain owner, goal-versus-current-scope table (김한승), emphasis in the final deck. W5 adds presentation inputs and records AWS EC2 deployment as required, by each member (team decision 2026-12-21), with local runs as the development setup; §3.1 EDA split follows data #89 (김민지 common EDA and eight insights; 이선진 reviews the price and volume insights; 지혜인 reviews insight 4 and covers the weekly holiday effect from insight 8); margin from the MD-entered selling price with the KAMIS price as a reference only, screen after data and API (#164), interest EDA from derived values only (DataLab raw values stay with the key holder); W6 records the final presentation owner. §6: R30, R2, R3, R21, R22 resolved (R22 이선진, 2026-12-21). Revision 2 (main #166 review, 이선진): AWS cost rules in the Korean summary and W5 (TEAM_ROLES §3.1), AWS cost management owner 이선진 (2026-12-21); selling-price API fields and API_SPEC §3.1 owner 김한승 (main #169) Revision 3 (2026-12-21): presentation preparation week 12/30–1/7 for the final deck owner, team development dates unchanged; rehearsals 1/5 and 1/7, material and expected questions fixed 1/6; PV1 dates; J14 on 12/28 before deployment. Matches the Notion WBS. Revision 4 (main #165 review, 김한승): selling-price API field names from BUSINESS_ANALYTICS v0.13 §5.8, due 12/28–12/29 after the mart is merged; mart load 12/23, or 12/28 (data #91); Korean summary R22 decided |
| 0.10 | 2026-12-21 | DRAFT | Data refresh (main #171, 김민지; agreed by all four members 2026-12-21): Korean summary bullet; W4 refresh script and period arguments (12/22–12/23; merged 12/21 in data #92, #93, #94, #96, #97, #99, #100; collectors started in #101, #102) with marts unchanged during V4; W5 row for collectors, BI04 checks, cron, and TECHSTACK §5, ARCHITECTURE §2, DATA_SPEC (12/28–12/31); W6 refresh turned off after the 1/4 snapshot; §4 dependency row; §6 open item for mart CSV handoff and resolved note. Owners and dates as agreed in #171; no other schedule change |
| 0.11 | 2026-12-22 | DRAFT | PV1 session (USER_TEST 0.1, fe #68, merged 2026-12-22): Korean summary bullet; W5 Validation row changes "sessions 12/28–12/29" to one session on 12/28 10:30–11:10 with the first-visit mentor as a proxy participant, local, mart zip v5 (the v6 refresh after the session; 김민지 in fe #68), results 12/29, described as an early usability test (김한승 review in fe #68). No other schedule change |
