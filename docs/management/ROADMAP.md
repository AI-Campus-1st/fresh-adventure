# fresh-adventure — Project Roadmap

| Field | Value |
| --- | --- |
| Document | ROADMAP.md |
| Version | 0.7 |
| Status | DRAFT |
| Last Updated | 2026-12-09 |
| Approved by | Pending |
| Approval Date | Pending |
| Document Owner | 지혜인 (Project Manager) |
| Scope | Project milestones, weekly goals, critical dependencies, schedule decisions, and update rules |
| Task-level source | Notion WBS (kanban). This document summarizes it by week and milestone |

## Korean Summary

- 프로젝트 전체 일정을 주차·마일스톤 단위로 보여 주는 문서다. 일감 단위 진행은 Notion WBS가 기준이다.
- 마일스톤과 작업 목록은 **승인된 PTS v1.0, TEAM_ROLES v0.8 §14, 기획안 v5.2**를 따른다. 제안·초안 문서에서 온 내용(v4.5 우선순위 등)은 [Proposed]로 표시한다.
- 기획안 기준은 **v5.2 (2026-12-03 승인, PR #24·#30, 검토 이슈 #25 종료)** 다. v5.2는 세부 요구사항과 결정 1~33을 컨텍스트 문서(MVP, PRD, DATA_FEASIBILITY, ANALYTICS, AI 평가)가 승인될 때까지 **v4.5**를 기준으로 한다고 정했다. 그래서 우선순위(P0·P1·P2), 회의 액션 아이템, 결정 1~33은 v4.5를 참고로 쓴다.
- **일정은 평일 기준이다.** 주말과 공휴일(12/25, 1/1)에는 일하지 않으므로, 주말에 끝나던 마일스톤·주차를 그 주 금요일(공휴일이면 목요일)로 당겼다(2026-12-09, Notion WBS 50개 카드와 같은 날짜). **12/24(목)는 팀 전원 휴가**라 기능 완성을 12/23(수)로 당겼다.
- 일정: 12/18 1차 발표·주요 기능 시연, **1/8 경진대회(발표) 확정**(2026-12-03 PM 확인). **최종 결과물 제출일은 [미정]**(TEAM_ROLES R8)이다. PTS §18은 1/7을 제약 조건으로 적었지만 팀 확정 일정은 아니다. 제출일이 정해지면 W6을 다시 확인한다.
- 기능: 핵심 기능은 AI 소싱 어시스턴트와 상품 인텔리전스 두 가지다. 브리핑은 AI 소싱 화면 안에 있고(키워드는 질문 입력창과 같은 박스, 대표 품목 16개 안에서만), 상품 탐색과 후보 비교가 하나로 묶였고, 리포트에 '제안서 생성'(요청 시에만)이 붙었다.
- **도입 시뮬레이션은 v5.2에서 상품 인텔리전스의 일부로 [확정]됐다**(PTS §7.2, D6). 결과는 MD 가정에 따른 계산이고 등급과 분리된다. 채택 여부가 남은 추가 기능은 도입 검토 기록뿐이며, 기록 안에서 시뮬레이션을 실행할 수 있다(화면 배치는 MVP·PRD).
- v5.2 8-2의 '일반 LLM 활용 방식과 비교'는 [제안]이고 PTS §16 필수 검증(V1–V8, PV1)에 없으므로 선택 항목으로 둔다.
- 문서 순서는 TEAM_ROLES §5.1 단계를 따른다(이슈 #36): **TECHSTACK은 MVP·PRD와 함께 W1~W2**(화면 구현 전 승인), **DATA_SPEC·ERD·ARCHITECTURE·DATA_CONTRACT는 MVP·PRD 다음인 W2 후반~W3**. API와 1차 시연 차트가 쓸 지표 결과 테이블 스키마(BS01·BS02, MK01·MK02)는 W2에 먼저 정한다. TEAM_ROLES §14.3은 DATA_SPEC과 계약을 12/6 마일스톤에 두고 있어 §6에 불일치로 적었다.
- 주간 회의 뒤 PM이 달라진 점을 반영하고 Revision History에 남긴다.

## 1. Basis and Status of Inputs

This roadmap does not define scope, ownership, or methods. It links to the documents that do.

| Input | Used for | Status |
| --- | --- | --- |
| [PTS v1.0](../planning/PTS.md) | Product scope (§7.2, including Introduction Simulation), validation scope (§16: V1–V8, PV1; V9, S1 optional), project schedule constraint (§18) | APPROVED 2026-12-01 (D-003) |
| [TEAM_ROLES v0.8](../planning/TEAM_ROLES.md) §14 | Task set, owners, milestones, reduction order; document phase order (§5.1) | APPROVED 2026-12-02 (D-004). v0.9 (data sources only, no assignment changes) is still PROPOSED; its BS01 wording was corrected in PR #28 (merged 12/3) |
| [D-005](../DECISION_LOG.md) Representative items and market data sources | 16 items; 정산정보 for BS01; KOSIS background only | APPROVED (team decision) 2026-12-02; BS01 rule wording clarified in PR #28 (merged 12/3) |
| [Proposal v5.2](../proposal/proposal_v5.2.md) ([Korean review version](../proposal/proposal_v5.2_ko.md)) | Service composition (§4, including Introduction Simulation under Product Intelligence), data scope (§6), validation scope (§8-2), key schedule (§9-2), remaining decisions (§10) | APPROVED 2026-12-03 (project lead 김한승, team confirmation; PR #24, #30; review issue #25 closed). Where it differs from PTS v1.0, PTS v1.0 prevails |
| [Proposal v4.5](../proposal/proposal_v4.5.md) §4, §14–15 | Feature priorities (P0–P2), 12/2 meeting action items, decisions 1–33 | Proposed (merged 2026-12-02, PR #22). v5.2 names it the detailed reference until MVP, PRD, DATA_FEASIBILITY, ANALYTICS, and the AI evaluation document are approved |
| [MARKETING_ANALYTICS v0.2](../analytics/MARKETING_ANALYTICS.md) | MK01 definitions and data and period rules, MK04 growth-with-interest signal and its open thresholds | DRAFT 2026-12-03 (PR #26 merged) |
| [BUSINESS_ANALYTICS v0.1](../analytics/BUSINESS_ANALYTICS.md) | BS01 market size and growth, BS02 price volatility, BS03 scope | DRAFT 2026-12-03 (PR #27 merged) |
| [Representative items (16)](../analytics/대표품목_16개_확정안.md) | MVP item set and data-collection decisions | Confirmed 2026-12-01 |
| Notion WBS | Task status, dates, assignees | Updated 2026-12-03 |

Status markers: items without a marker follow PTS v1.0, TEAM_ROLES v0.8, proposal v5.2, or a recorded team decision. **[Proposed]** marks content from a proposed or draft document that may change.

## 2. Milestones

Milestone dates are working days. On 2026-12-09 milestones that ended on a weekend moved to that week's Friday, or to Thursday when Friday is a holiday (12/25, 1/1), matching the Notion WBS. 12/24 is a team-wide day off, so feature completion is 12/23. Content follows TEAM_ROLES v0.8 §14.3, whose weekly table still shows the earlier dates (update requested). The project competition (presentation) on 1/8 is confirmed (PM, 2026-12-03). The final deliverable submission date is still [미정] (TEAM_ROLES R8); PTS v1.0 §18 lists 1/7 as a schedule constraint, and proposal v5.2 §9-2 marks both dates [미정].

| Date | Milestone | Exit criteria |
| --- | --- | --- |
| 12/4 (Fri) | Data, contracts, interfaces | DATA_FEASIBILITY started; collectors delivered; TECHSTACK draft started with MVP and PRD; chart component interface agreed; PERSONA and DESIGN started. DATA_SPEC, ERD, and DATA_CONTRACT follow MVP and PRD in W2–W3 (TEAM_ROLES §5.1 phase 4; issue #36) |
| 12/11 (Fri) | Result tables | TECHSTACK approved before page implementation; data marts; evidence status (DQ01); indicator result tables BS01–BS02 and MK01–MK02 with their schemas agreed (interim contract for APIs and charts); grade specification draft; APIs; pages running on mock data |
| **12/18 (Fri)** | **First presentation and demo of key features** | Product search and Product Intelligence on real data; AI sourcing as prototype or limited real flow. The actual data and AI demo scope is decided by implementation progress (R30) |
| 12/23 (Wed) | Feature completion | Sourcing Grade v1 (SG01); AI sourcing and reports (AI01–AI02); briefing signals (MK04); Introduction Simulation (SIM); Introduction Review Record stage 1 if adopted |
| 12/31 (Thu) | Feature freeze | V1–V8 results; PV1 user testing and fixes; deployment |
| [미정] | **Final deliverable submission** | Date not decided (R8 open). PTS §18 lists 1/7 (Thu) as a constraint; proposal v5.2 §9-2 marks it [미정] |
| **1/8 (Fri)** | **Project competition (presentation)** | Confirmed (PM, 2026-12-03); matches PTS §18 |

### 2.1 Feature Scope by Milestone

Features follow proposal v5.2 §4 (approved). v5.2 does not assign priorities or milestones; the priority column is the v4.5 §4 discussion proposal (P0 = MVP required, P1 = recommended, P2 = later) and milestone placement follows v4.5 §14. Both are **[Proposed]** until MVP and PRD confirm them.

| Feature (proposal v5.2 §4) | v4.5 priority [Proposed] | 12/18 first demo | 12/23 feature completion | W5 |
| --- | --- | --- | --- | --- |
| AI Sourcing Assistant (4-1) | P0 | Prototype or limited real flow | Tool calling and reports | RAG document evidence (sources and rights [미정], DA4) |
| Product Intelligence: market size and growth, interest, seasonality, price (4-1, 6-2) | P0 | Real data | Grade evidence added | — |
| Sourcing Grade (PTS §8; v5.2 6-3) | P0 | — | v1 (N/A when evidence is insufficient) | Calculation, reproducibility, and consistency checks (V2–V4) |
| Introduction Simulation — part of Product Intelligence, [확정] in v5.2 4-1 (PTS §7.2, D6). MD-assumption calculation, separate from the grade; KAMIS shown only as a reference value | P1 | — | Calculation function (SIM) and input screen; screen placement set in MVP and PRD | Formula check (V2) |
| AI Sourcing Briefing on the AI Sourcing screen: one-line weekly AI summary, three keyword buttons in the same box as the question input, keyword detail screen, detailed briefing in a separate tab, suggested questions (4-2) [Meeting Decision]. Principles: keywords only from the 16 items; briefing, summary, and keywords are review signals, not purchase recommendations; the AI summary does not create numbers | P1 | Screen layout only | Briefing signals (MK04) and keyword selection | — |
| Product search and candidate comparison (4-3) | P0 (search), P1 (comparison) | Product search on real data | Candidate comparison | — |
| Sourcing report and proposal: question and analysis records; proposal generated only on user request (4-4) [Meeting Decision] | P0 | — | Report with evidence; 'Generate proposal' | — |
| AI research progress display ('탐험 중' text and animation) (4-5) [Meeting Decision] | — | If the AI flow is shown | Final graphic | — |
| Introduction Review Record (4-6, additional candidate; adoption decided in MVP). The MD can run the simulation inside it ('내 가정으로 계산하기'); screen placement set in MVP and PRD | P1 (stage 1), P2 (stage 2) | Not implemented | Stage 1 if adopted | Stage 2 after the report pipeline, if adopted |

The data-sources screen (v4.5 4-7, P1) is not listed as a feature in v5.2; its place is decided with the MVP screen list (v4.5 decision 26).

## 3. Weekly Plan

Owners follow TEAM_ROLES v0.8 §14.2.

### W1 — 11/30 to 12/4

| Area | Goals |
| --- | --- |
| Planning | PTS v1.0 approved (12/1); TEAM_ROLES v0.8 approved (12/2); proposal v4.5 merged (12/2); proposal v5.2 approved (12/3; PR #24, #30, issue #25); DATA_FEASIBILITY (category, evaluation unit, source terms; 김한승); MVP and PRD start |
| 12/2 meeting follow-up (owners and due dates open) | Each member reviews the briefing and question-area layout and shares it; prototype revisions (AI summary, three keywords, bottom tab, question area); keyword detail navigation; date display in 3-month units; 'Generate proposal' button; '탐험 중' progress UI review (v4.5 §14) |
| Data | Collectors: DataLab and standard codes (김민지); KAMIS (이선진); KOSIS online shopping collector for market background only (이선진, integration 김민지; data PR #7 merged 12/3, D-005); holiday information (지혜인, done 12/2). Wholesale settlement data, 5 years, split across three members (completed, D-005) |
| Contracts | TECHSTACK draft with MVP and PRD (김민지; LLM provider, vector store, and other MVP-dependent items [미정]); API_SPEC draft (issue #14); chart component interface. DATA_SPEC, ERD, and DATA_CONTRACT move to W2–W3 (issue #36) |
| Research and product experience | PERSONA and USER_SCENARIO (이선진); MARKET_RESEARCH and COMPETITOR_ANALYSIS, DESIGN and first-demo wireframes (지혜인) |

### W2 — 12/7 to 12/11

| Area | Goals |
| --- | --- |
| Planning | MVP and PRD scope: final screen and menu list; Introduction Review Record adoption; simulation screen placement; how the briefing, product search, and AI questions connect (proposal v5.2 §10) |
| Technology stack | TECHSTACK approved before page implementation and package installs (김민지; CLAUDE.md rule 4) |
| Analysis specification | Indicators, grading method, simulation formulas (BS03, 이선진, R28); review-point thresholds only if the review record is adopted |
| Contracts | DATA_SPEC sections for collected raw data (정산정보, KAMIS, DataLab, KOSIS, standard codes) and BS01–BS02 and MK01–MK02 result-table schemas first; then DATA_SPEC, ERD, ARCHITECTURE, and DATA_CONTRACT after MVP and PRD (김민지; DATA_CONTRACT with 김한승), continuing into W3 |
| Data | Collector integration, preprocessing, marts; evidence status (DQ01); BS01 code lists and outlier rule (k=10, zero and negative amounts excluded) in BUSINESS_ANALYTICS v0.1 |
| Indicators | Market growth and price trend and volatility (BS01–BS02, 이선진); consumer interest and seasonality (MK01–MK02, 지혜인; MK01 data and period rules in MARKETING_ANALYTICS v0.2) |
| Briefing | After the MK01 result table for the 16 items: final briefing indicators and keyword selection, MK04 selection threshold, N/A market-growth handling, interest-growth low-volume rule (지혜인 with 이선진; MARKETING_ANALYTICS §5.1); briefing detail tab behavior after a question is entered (지혜인 draft, DESIGN and PRD) |
| Backend and frontend | API and data access (김한승); app shell, routing, AI Sourcing screen layout and first-demo pages on mock data (지혜인) |

### W3 — 12/14 to 12/18

| Area | Goals |
| --- | --- |
| First presentation (12/18) | Integration on real data; rehearsals (2); screen recording |
| Contracts | DATA_SPEC, ERD, ARCHITECTURE, and DATA_CONTRACT completed by 12/17 (김민지; DATA_CONTRACT with 김한승) |
| Build | Chart components integrated into pages; demo scenario; TEST_PLAN; MK04 growth-with-interest signal implemented on BS01 and MK01 result tables; other briefing signals specified |

### W4 — 12/21 to 12/23 (12/24 team day off, 12/25 holiday)

| Area | Goals |
| --- | --- |
| Follow-up | First-presentation feedback and W4 plan adjustment (12/21) |
| Product | Sourcing Grade v1; AI sourcing (tool calling and reports); briefing signals and weekly AI summary; proposal generation on request; simulation calculation function (SIM, 김한승); Introduction Review Record stage 1 if adopted **[Proposed]** |
| Frontend | Remaining MVP pages (AI Sourcing with briefing and '탐험 중' progress, product search and candidate comparison, sourcing report with 'Generate proposal', simulation input) |
| Optional | Customer segment interest (MK03, P2) |

### W5 — 12/28 to 12/31 (1/1 holiday)

| Area | Goals |
| --- | --- |
| Validation | Mandatory (PTS §16): V1–V8 (data quality, calculation accuracy including simulation formulas, reproducibility, grade stability, evidence traceability, LLM and RAG accuracy and groundedness, task completion) and PV1 user testing (지혜인). Optional: V9, S1; comparison of general LLM use with the AI sourcing feature (proposal v5.2 §8-2, marked [제안]; criteria defined in the AI evaluation document; making it mandatory needs a PTS change, §19.4); review-record evaluation set (v4.5 §8-3) only if adopted. Pass criteria are fixed before testing |
| Delivery | RAG document evidence; deployment (owner open, R21); frontend hosting |

### W6 — 1/4 to 1/8

Bug fixes after feature freeze (1/4–1/6), final figures check, documentation consistency, rehearsal (1/4), presentation material fixed (1/5), competition presentation (1/8, confirmed). The final deliverable submission date is [미정] (R8; PTS §18 lists 1/7); rehearsal and material dates are rechecked once it is decided.

## 4. Critical Dependencies

| Upstream | Downstream | Needed by |
| --- | --- | --- |
| DATA_FEASIBILITY (category, evaluation unit) | Indicators, grading, marts | W1 |
| MVP and PRD (stored data, simulation inputs, review-record adoption); DATA_FEASIBILITY (source terms, evaluation unit) | DATA_SPEC, ERD, DATA_CONTRACT | W2 → W3 |
| TECHSTACK | Package installs, framework setup, pages on mock data | Before W2 page work |
| Indicator result-table schemas (BS01–BS02, MK01–MK02) | APIs, first-demo charts (interim contract until DATA_CONTRACT) | W2 |
| PERSONA and USER_SCENARIO (이선진) | DESIGN, PV1 test tasks (지혜인) | W1–W2 |
| MARKET_RESEARCH and COMPETITOR_ANALYSIS (지혜인) | BS01 category mapping, SG01 indicator selection | W1–W3 |
| Indicator result tables (BS01–BS02, MK01–MK02, DQ01) | Sourcing Grade, briefing signals, charts | 12/11 |
| MK01 result table (16 items) | Briefing indicators, MK04 thresholds and low-volume rule (TBD in MARKETING_ANALYTICS) | W2 |
| AI Sourcing screen layout (12/2 meeting follow-up) | Wireframes, first-demo pages | W1–W2 |
| Simulation formula specification (BS03) | Simulation calculation function (SIM), input screen | W2 → W4 |
| MVP decision on the Introduction Review Record | Review-point thresholds, W4 scope | W2 |
| Chart component interface (V02) | Page integration | 12/4 |
| First-presentation scope (R30) | Wireframes, demo scenario | Before W2 |
| Sourcing Grade v1 | AI sourcing, reports, and proposals | W4 |

Handoff rules (result tables are the handoff; one implementation per indicator) are defined in TEAM_ROLES v0.8 §7.2 and §13.

## 5. Progress Snapshot (2026-12-03)

| Item | State |
| --- | --- |
| PTS v1.0 | Approved 12/1 (D-003) |
| TEAM_ROLES | v0.8 approved 12/2 (D-004); v0.9 (data sources) still PROPOSED; BS01 wording corrected (PR #28 merged 12/3) |
| Proposal | **v5.2 approved 12/3** (PR #24 merged with v5.0–v5.2; approval record PR #30; issue #25 closed). v5.1–v5.2 applied the review: "Sourcing Grade" term, simulation [확정] under Product Intelligence, general-LLM comparison as [제안], briefing principles, proposal presentation 11/27, final dates [미정] (R8). The detail migration table was dropped; v4.5 remains the detailed reference |
| Market data sources | D-005 approved 12/2: 정산정보 for BS01, KOSIS background only, customs excluded; BS01 rule wording clarified (PR #28 merged 12/3). KOSIS online shopping collector merged 12/3 (data PR #7): monthly 2017-01 to 2026-10, market background only |
| Representative items | 16 items confirmed 12/1 (Notion J03 done) |
| Holiday collector (D13) | Done 12/2 |
| MARKETING_ANALYTICS | v0.2 draft merged 12/3 (PR #26): MK01 defined with data and period rules; MK04 growth-with-interest signal agreed (issue #17); briefing header copy accepted; thresholds TBD |
| BUSINESS_ANALYTICS | v0.1 draft merged 12/3 (PR #27): BS01 market size and growth, BS02 price volatility (KAMIS 2021-01 to 2026-11); BS03 formulas after 12/18 |
| Wholesale settlement data, 2021-01 to 2026-10 | Collected for all 16 items, split by period across three members (D-005); item code lists and outlier rule (k=10) confirmed 12/2 |
| Notion WBS | Updated 12/2: tasks removed by PTS v1.0 stopped (H03, H05, H06, B13·B16, MA03, MA04, J06) and D10 stopped; suspended tasks marked; renamed to TEAM_ROLES v0.8 IDs; J01 split to 이선진; new tasks MK01, MK04, SG01, AI02, SIM added. D10 (stopped 12/2) marked done 12/3 after the KOSIS collector for market background was merged (data PR #7). Updated 12/3 to this roadmap: D08p, D08s, and P06 done; D09, B01–B03, J01a·J01b, H07, and J12 in progress; B04 marked suspended (R31); BS01 card and the 1/8 competition added; first presentation renamed; D02 (TECHSTACK) to 12/13, D04 (DATA_SPEC) to 12/20, D06 (ERD) and D20 (DATA_CONTRACT) to 12/10–12/20 (issue #36); D01 (proposal, now v5.2 approved) done |

## 6. Open Schedule Decisions

| ID | Decision | Affects | Source |
| --- | --- | --- | --- |
| R8 | Final deliverable submission date: TEAM_ROLES lists 1/6 vs 1/7; PTS §18 gives 1/7; proposal v5.2 §9-2 marks it [미정]. The competition (presentation) on 1/8 is confirmed (PM, 2026-12-03). Internal presentation schedule also open | W6 | TEAM_ROLES §16; PTS §18; proposal v5.2 §9-2, §10 |
| R30 | First-presentation (12/18) demo scope; tied to implementation progress | W2–W3 | TEAM_ROLES §16; proposal v5.2 §10 |
| R27 | Workload re-estimation for the PTS v1.0 task set | All weeks | TEAM_ROLES §16 (before W2) |
| — | Document phase order vs the 12/6 milestone: TEAM_ROLES §5.1 puts DATA_SPEC, ERD, ARCHITECTURE, and DATA_CONTRACT (phase 4) after MVP, PRD, and TECHSTACK (phase 3), but §14.3 lists DATA_SPEC and contracts for 12/6. This roadmap follows §5.1 (issue #36); §14.3 needs an update by the TEAM_ROLES owner | W1–W3 | TEAM_ROLES §5.1, §14.2, §14.3; issue #36 |
| R21, R22 | AWS deployment and end-to-end integration owners | W3, W5 | TEAM_ROLES §16 |
| R2, R3 | Presenter and presentation material owner | W3, W6 | TEAM_ROLES §16 |
| R31 | BA02–BA04 treatment (v4.5 proposes reuse as Introduction Simulation) | W2–W4 | TEAM_ROLES §16; proposal v4.5 decision 8 |
| — | Final MVP screen scope and menu list; Introduction Review Record adoption and simulation screen placement (inside the record or standalone) | W2, W4 | Proposal v5.2 §4-1, §4-6, §10; v4.5 decisions 5, 13–23, 26 |
| — | AI Sourcing screen: how the briefing, product search, and AI questions connect; keyword detail screen target; question-type blocks; briefing detail tab after a question is entered | W2–W4 | Proposal v5.2 §10; v4.5 decisions 28–30 |
| — | Briefing: final indicators and keyword selection (지혜인 with 이선진); date display format | W2–W3 | Proposal v5.2 §10; v4.5 decision 27; MARKETING_ANALYTICS §5 |
| — | Sourcing report and proposal: main information, relation between report and proposal, menu and button names | W2–W4 | Proposal v5.2 §10; v4.5 decision 31 |
| — | '탐험 중' graphic and animation; token use and call method for AI summary and proposal generation | W3–W4 | v4.5 decisions 32–33, 20 |
| — | Data terms and sources: 정산정보 terms (DA3: storage, reuse, publication, AI use); RAG document sources and usage rights ([미정] in proposal v5.2 §6-2, DA4); FIS and 참가격 coverage and terms | W1–W2 | Proposal v5.2 §6-2; v4.5 §7-2, decision 3; BUSINESS_ANALYTICS §6; DATA_FEASIBILITY |

## 7. Scope Reduction

If the schedule slips, reduce scope in the order defined in TEAM_ROLES v0.8 §14.4. The first items to drop are optional documentation and MK03. Data quality, indicator validity, Sourcing Grade with evidence, attributed reports, V1–V8, PV1, and integration and deployment testing are preserved. The Introduction Review Record is not scheduled unless the MVP adopts it.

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
