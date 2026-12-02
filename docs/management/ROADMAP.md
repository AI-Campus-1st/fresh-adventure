# fresh-adventure — Project Roadmap

| Field | Value |
| --- | --- |
| Document | ROADMAP.md |
| Version | 0.2 |
| Status | DRAFT |
| Last Updated | 2026-12-02 |
| Approved by | Pending |
| Approval Date | Pending |
| Document Owner | 지혜인 (Project Manager) |
| Scope | Project milestones, weekly goals, critical dependencies, schedule decisions, and update rules |
| Task-level source | Notion WBS (kanban). This document summarizes it by week and milestone |

## Korean Summary

- 프로젝트 전체 일정을 주차·마일스톤 단위로 보여 주는 문서다. 일감 단위 진행은 Notion WBS가 기준이다.
- 마일스톤과 작업 목록은 **승인된 TEAM_ROLES v0.8 §14**를 따른다. 기획안 v4.4에서 온 내용(도입 검토 기록 등)은 제안 상태라 [Proposed]로 표시한다.
- 마일스톤 날짜(12/6, 12/13, 12/18 1차 발표, 12/27, 1/3)는 기존 계획을 유지한다. 최종 발표·제출일(1/6 vs 1/8)과 1차 발표 범위는 미정이다.
- 기능별로 어느 마일스톤에 무엇이 들어가는지는 2.1절에 기획안 v4.4 4장 우선순위(P0·P1·P2) 기준으로 정리했다. 12/18 1차 발표에는 도입 검토 기록 실제 구현이 들어가지 않는다.
- 주간 회의 뒤 PM이 달라진 점을 반영하고 Revision History에 남긴다.

## 1. Basis and Status of Inputs

This roadmap does not define scope, ownership, or methods. It links to the documents that do.

| Input | Used for | Status |
| --- | --- | --- |
| [PTS v1.0](../planning/PTS.md) | Product scope, validation scope (V1–V8, PV1) | APPROVED 2026-12-01 (D-003) |
| [TEAM_ROLES v0.8](../planning/TEAM_ROLES.md) §14 | Task set, owners, milestones, reduction order | APPROVED 2026-12-02 (D-004). v0.9 (data sources only, no assignment changes) is PROPOSED |
| [D-005](../DECISION_LOG.md) Representative items and market data sources | 16 items; 정산정보 for BS01; KOSIS background only | APPROVED (team decision) 2026-12-02 |
| [Proposal v4.4](../proposal/proposal_v4.4.md) §14–15 | Weekly goals, Introduction Review Record, open decisions | Proposed |
| [MARKETING_ANALYTICS v0.1](../analytics/MARKETING_ANALYTICS.md) | MK01 definitions, MK04 growth-with-interest signal and its open thresholds | DRAFT 2026-12-02 |
| [Representative items (16)](../analytics/대표품목_16개_확정안.md) | MVP item set and data-collection decisions | Confirmed 2026-12-01 |
| Notion WBS | Task status, dates, assignees | Updated 2026-12-02 |

Status markers: items without a marker follow PTS v1.0, TEAM_ROLES v0.8, or a recorded team decision. **[Proposed]** marks content from a proposed document that may change.

## 2. Milestones

Dates are unchanged from the earlier plan; content follows TEAM_ROLES v0.8 §14.3.

| Date | Milestone | Exit criteria |
| --- | --- | --- |
| 12/6 (Sun) | Data, contracts, interfaces | DATA_FEASIBILITY started; collectors delivered; DATA_SPEC, DATA_CONTRACT, chart component interface agreed; PERSONA and DESIGN started |
| 12/13 (Sun) | Result tables | Data marts; evidence status (DQ01); indicator result tables BS01–BS02 and MK01–MK02; grade specification draft; APIs; pages running on mock data |
| **12/18 (Fri)** | **First demo** | Product exploration and Product Intelligence on real data; AI sourcing as prototype or limited real flow. Final scope is open (R30) |
| 12/27 (Sun) | Feature completion | Sourcing Grade v1 (SG01); AI sourcing and reports (AI01–AI02); briefing signals (MK04); Introduction Simulation if adopted |
| 1/3 (Sun) | Feature freeze | V1–V8 results; PV1 user testing and fixes; deployment |
| 1/6 or 1/8 | Final presentation and submission | Date open (R8) |

### 2.1 Feature Scope by Milestone [Proposed]

Feature priorities are the proposal's discussion proposal (P0 = MVP required, P1 = recommended, P2 = later); MVP and PRD confirm them (proposal v4.4 §4, decision 5).

| Feature (proposal v4.4 §4) | Priority | 12/18 first demo | 12/27 feature completion | W5 |
| --- | --- | --- | --- | --- |
| Product exploration (4-3) | P0 | Real data | — | — |
| Product Intelligence: business and marketing analysis (4-4) | P0 | Real data | Grade evidence added | — |
| AI Sourcing Assistant (4-2) | P0 | Prototype or limited real flow | Tool calling and reports | RAG document evidence |
| Sourcing report (4-6) | P0 | — | Report with evidence; review-record version and one-page export | — |
| Sourcing Grade (§5) | P0 | — | v1 | Stability check (V4) |
| Sourcing briefing (4-1) | P1 | — | Growth-with-interest and other signals | — |
| Candidate comparison (4-5), data sources (4-7) | P1 | — | Included | — |
| Introduction Simulation (4-8) | P1 | — | If adopted | — |
| Introduction Review Record (4-9), stage 1: rule-based review points, MD opinion and status, append-only saving | P1 | Not implemented (synthetic mock-up only, if needed) | If adopted (decision 13) | — |
| Introduction Review Record stage 2: AI reference opinion (LLM), history comparison screen | P2 | — | — | After the report pipeline is complete |

## 3. Weekly Plan

Owners follow TEAM_ROLES v0.8 §14.2.

### W1 — 11/30 to 12/6

| Area | Goals |
| --- | --- |
| Planning | PTS v1.0 approved (12/1); TEAM_ROLES v0.8 approved (12/2); DATA_FEASIBILITY (category, evaluation unit, source terms; 김한승); MVP and PRD start; proposal v4.4 review and decision on the Introduction Review Record **[Proposed]** |
| Data | Collectors: DataLab and standard codes (김민지); KAMIS (이선진; KOSIS for background only, D-005); holiday information (지혜인, done 12/2). Wholesale settlement data, 5 years, split across three members (completed, D-005) |
| Contracts | DATA_SPEC, ERD, DATA_CONTRACT, API_SPEC, chart component interface |
| Research and product experience | PERSONA and USER_SCENARIO (이선진); MARKET_RESEARCH and COMPETITOR_ANALYSIS, DESIGN and first-demo wireframes (지혜인) |

### W2 — 12/7 to 12/13

| Area | Goals |
| --- | --- |
| Planning | MVP and PRD scope (feature priorities in §2.1); analytical specification draft (indicators, grading method, simulation formulas, review-point thresholds P1–P7 if the review record is adopted) |
| Data | Collector integration, preprocessing, marts; evidence status (DQ01); 정산정보 item-code lists and outlier rule (k=10) written into BUSINESS_ANALYTICS (BS01) |
| Indicators | Market growth and price trend and volatility (BS01–BS02, 이선진); consumer interest and seasonality (MK01–MK02, 지혜인); simulation formula specification (BS03, 이선진) |
| Signal thresholds | After the MK01 result table for the 16 items: MK04 selection threshold, N/A market-growth handling, and interest-growth low-volume rule (지혜인 with 이선진; MARKETING_ANALYTICS §5.1) |
| Backend and frontend | API and data access (김한승); app shell, routing, first-demo pages on mock data (지혜인) |

### W3 — 12/14 to 12/20

| Area | Goals |
| --- | --- |
| First demo (12/18) | Integration on real data; rehearsals (2); screen recording |
| Build | Chart components integrated into pages; demo scenario; TEST_PLAN; MK04 growth-with-interest signal implemented on BS01 and MK01 result tables; other MK04 signals specified |
| Follow-up | First-demo feedback and W4 plan adjustment (12/19–12/20) |

### W4 — 12/21 to 12/27

| Area | Goals |
| --- | --- |
| Product | Sourcing Grade v1; AI sourcing (tool calling and reports); briefing signals; simulation calculation function (P1); Introduction Review Record stage 1 if adopted **[Proposed]** |
| Frontend | Remaining MVP pages (AI sourcing, candidate comparison, sourcing report, simulation input) |
| Optional | Customer segment interest (MK03, P2) |

### W5 — 12/28 to 1/3

| Area | Goals |
| --- | --- |
| Validation | V1–V8 (data quality, calculation accuracy and reproducibility, grade stability, evidence traceability, LLM accuracy and groundedness, task completion); PV1 user testing (지혜인), including whether users understand that the AI reference opinion is not a decision; proposal v4.4 §8-3 evaluation set (12 synthetic records × 3 calls) if the review record is adopted **[Proposed]**. Pass criteria are fixed before testing |
| Delivery | RAG document evidence; deployment (owner open, R21); frontend hosting |

### W6 — 1/4 to final date

Bug fixes after feature freeze, final figures check, documentation consistency, rehearsal (1/4), presentation material fixed (1/5).

## 4. Critical Dependencies

| Upstream | Downstream | Needed by |
| --- | --- | --- |
| DATA_FEASIBILITY (category, evaluation unit) | Indicators, grading, marts | W1 |
| DATA_CONTRACT and indicator output schemas | Grading module, APIs, charts | 12/6 |
| PERSONA and USER_SCENARIO (이선진) | DESIGN, PV1 test tasks (지혜인) | W1–W2 |
| MARKET_RESEARCH and COMPETITOR_ANALYSIS (지혜인) | BS01 category mapping, SG01 indicator selection | W1–W3 |
| Indicator result tables (BS01–BS02, MK01–MK02, DQ01) | Sourcing Grade, briefing signals, charts | 12/13 |
| MK01 result table (16 items) | MK04 thresholds and low-volume rule (TBD in MARKETING_ANALYTICS) | W2 |
| Chart component interface (V02) | Page integration | 12/6 |
| First-demo scope (R30) | Wireframes, demo scenario | Before W2 |
| Sourcing Grade v1 | AI sourcing and reports | W4 |

Handoff rules (result tables are the handoff; one implementation per indicator) are defined in TEAM_ROLES v0.8 §7.2 and §13.

## 5. Progress Snapshot (2026-12-02)

| Item | State |
| --- | --- |
| PTS v1.0 | Approved 12/1 (D-003) |
| TEAM_ROLES v0.8 | Approved 12/2 (D-004); context ownership paired (R32) |
| Proposal | v4.4 proposed 12/2 (정산정보 as BS01 source, item scope, outlier rule k=10) |
| Market data sources | D-005 approved 12/2: 정산정보 for BS01, KOSIS background only, customs excluded |
| Representative items | 16 items confirmed 12/1 (Notion J03 done) |
| Holiday collector (D13) | Done 12/2 |
| MARKETING_ANALYTICS | v0.1 draft 12/2: MK01 interest growth and momentum defined; MK04 growth-with-interest signal agreed (issue #17); briefing header copy accepted; thresholds TBD |
| Wholesale settlement data, 2021-01 to 2026-10 | Collected for all 16 items, split by period across three members (TEAM_ROLES v0.9 §3, D-005); item code lists and outlier rule (k=10) confirmed 12/2, to be written into BUSINESS_ANALYTICS |
| Notion WBS | Updated 12/2: tasks removed by PTS v1.0 stopped (H03, H05, H06, B13·B16, MA03, MA04, J06) and D10 stopped; suspended tasks marked; renamed to TEAM_ROLES v0.8 IDs; B01 and B02 assigned to 지혜인; new tasks MK01, MK04, SG01, AI02, SIM added. Pending: B04 suspension mark and J01 split to 이선진 (J01a PERSONA, J01b USER_SCENARIO) |

## 6. Open Schedule Decisions

| ID | Decision | Affects | Source |
| --- | --- | --- | --- |
| R8 | Final presentation and submission date (1/6 vs 1/8) | W6 | TEAM_ROLES §16, proposal v4.4 decision 11 |
| R30 | First-demo (12/18) scope | W2–W3 | TEAM_ROLES §16, proposal v4.4 decision 6 |
| R27 | Workload re-estimation for the PTS v1.0 task set | All weeks | TEAM_ROLES §16 (before W2) |
| R21, R22 | AWS deployment and end-to-end integration owners | W3, W5 | TEAM_ROLES §16 |
| R2, R3 | Presenter and presentation material owner | W3, W6 | TEAM_ROLES §16 |
| R31 | BA02–BA04 treatment | W2–W4 | TEAM_ROLES §16 |
| — | ~~BS01 data source~~ — **Resolved by D-005 (2026-12-02)**: 정산정보 volume for market size and growth; KOSIS online shopping for background only (no item-level growth); D10 stays stopped in Notion. TEAM_ROLES v0.9 records this and awaits approval | W1–W2 | D-005; TEAM_ROLES v0.9 §8.2; proposal v4.4 §7-2 |
| — | Introduction Review Record: adoption and priority; review-point thresholds; storage scope; external LLM data scope; call limits and budget | W2–W5 | Proposal v4.4 decisions 13–23 **[Proposed]** |
| — | MVP screen scope (P0/P1, whether briefing, comparison, and simulation are included) | W2 | Proposal v4.4 decision 5 |
| — | Data terms checks: 정산정보 (DA3: storage, reuse, publication, AI use); 식품안전나라 RAG usage rights; FIS and 참가격 coverage and terms | W1–W2 | Proposal v4.4 §7-2, DATA_FEASIBILITY |

## 7. Scope Reduction

If the schedule slips, reduce scope in the order defined in TEAM_ROLES v0.8 §14.4. The first items to drop are optional documentation and MK03. Data quality, indicator validity, Sourcing Grade with evidence, attributed reports, V1–V8, PV1, and integration and deployment testing are preserved.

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
