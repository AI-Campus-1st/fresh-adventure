# fresh-adventure — Team Roles, Context Ownership, and Workload

## 1. Document Metadata

| Item | Value |
| --- | --- |
| Status | **PROPOSED** |
| Version | 0.13 |
| Date | 2026-12-22 |
| Approved by | Pending |
| Approval date | Pending |
| Document owner | 김한승 |
| Team | 땅굴탐험대 (4 members) |
| Strategy baseline | [PTS v1.0 (approved 2026-12-01)](PTS.md) — Intelligent Sourcing |
| Planning reference | [Proposal v4.3](../proposal/proposal_v4.3.md) (proposed; Proposal Owner: 김민지); proposal v4.4 under review (PR #10). Workstreams were mapped from proposal v4.1 §12; v4.2–v4.4 do not change assignments. Representative items and market data sources: [대표품목_16개_확정안](../analytics/대표품목_16개_확정안.md) (team decisions, D-005). Earlier proposals are not modified |
| Previous approved versions | v0.10 (approved 2026-12-07; the baseline until v0.11 is approved). v0.8 (approved 2026-12-02; superseded by v0.10 on 2026-12-07). v0.9 was not approved separately; its changes are included in v0.10. v0.7 (approved 2026-12-02; superseded the same day by v0.8). v0.6 (approved 2026-11-26, Golden Time scope) — `SUPERSEDED` 2026-12-02, retained in Git history |
| Scope | Team organization, analytical and implementation ownership for the PTS v1.0 product, context ownership, BI/frontend boundaries, validation ownership, and open decisions. No MVP features, technologies, architecture, or milestone dates are decided here |

Member names are listed in Korean alphabetical order (가나다순): 김민지, 김한승, 이선진, 지혜인.

### 1.0 What v0.7–v0.11 Change

1. **Strategy baseline:** PTS v0.2 (Golden Time Discovery) → PTS v1.0 (Intelligent Sourcing). Analytical workstreams are remapped to the integrated product: Product Intelligence (with Introduction Simulation) and the AI Sourcing Assistant (PTS §7).
2. **Roles and organization unchanged:** primary roles, Team Leader, Project Manager, and Proposal Owner stay as in v0.6 (§2); repository administration is replaced by repository owners in v0.10 (§6).
3. **Removed workstreams:** Golden Time, Rising Point, Peak, Demand Lead Time, cost-risk analysis, AV1–AV3, MA03 marketing timing rules, MA04 promotion opportunity scoring. BA02–BA04 are suspended pending the PTS §19.2 decision on proposal v3.4 profitability analyses.
4. **New or remapped workstreams:** Sourcing Grade and AI Sourcing Assistant (김한승); market size, price trend and volatility, and Introduction Simulation formula specification (이선진); consumer interest, seasonality, and briefing signals (지혜인); data integration, evidence status, candidate comparison, and visualization (김민지). Mapping follows proposal v4.1 §12.
5. **Validation ownership:** aligned with PTS §16 — technical validation V1–V8 and user testing PV1; V9 and S1 optional; business-outcome validation (B1–B3, S2) out of scope.
6. **Workload model:** the v0.6 hour estimates were built on the Golden Time task list and are withdrawn for task content. This revision lists the new task set without hours; re-estimation is an open decision (R27).
7. **Context ownership (v0.8):** documents are assigned in pairs. 이선진 owns **PERSONA and USER_SCENARIO** (user definition); 지혜인 owns **MARKET_RESEARCH and COMPETITOR_ANALYSIS** (market and competitor research) (R32).
8. **Data sources and items (v0.9):** the 16 representative items are confirmed (2026-12-01); aT wholesale settlement data (정산정보) is the source for market size and growth (BS01); KOSIS online shopping is market background only; customs trade statistics are excluded (2026-12-02). Collector and responsibility tables are updated accordingly (D-005, R33). No member assignment changes.
9. **Repository ownership and PR approval (v0.10):** each repository has one repository owner who runs it and approves other members' pull requests: main 이선진, data 김민지, be 김한승, fe 지혜인 (§6). The main repository owner changes from 김한승 to 이선진; global context and document ownership are unchanged. The Repository Administrator role is replaced by repository owners (R4). Merge conditions are in `docs/conventions.md` §3 (D-007); in the main repository, Level 2 changes are approved by document owner (§5). Technical document placement by repository follows D-008.
10. **DA4 and simulation function ownership (v0.11):** 이선진 becomes accountable for the RAG document corpus and usage rights (DA4) and for the Introduction Simulation calculation function (SIM), at 이선진's request (issue #60). 김한승 reviews both and wires the simulation function into the API. The function stays a single backend implementation in `fresh-adventure-be` (I-50), merged by the be repository owner. 이선진 also becomes the DATA_FEASIBILITY document owner (DA3 source terms and DA4), at 이선진's request (issue #60); 김한승 reviews it. The v0.1 draft is data repository PR #23.
11. **No project lead role (v0.11, issue #104):** the Team Leader (이선진) and Project Manager (지혜인) are unchanged. Document approval (`APPROVED` status) is decided by team agreement, with the Team Leader deciding if agreement cannot be reached; each document owner approves changes to their own documents and records the results (§2.1, D-009). Past approval records are unchanged.
12. **First-presentation follow-up (v0.12, proposed 2026-12-21):** the 12/18 mentor feedback is assigned by domain, following §4 (domain owners calculate and interpret their indicators). Selling-price reference from KAMIS distributor retail prices (main issue #164): data 김민지, rules and simulation 이선진, API fields and API_SPEC §3.1 김한승 (main #169), screen 지혜인. Presentation EDA: 김민지 writes the common EDA and sourcing insights (BI01_FINDINGS v0.3, data issue #89); 이선진 reviews and interprets the price and volume insights from the BS01 and BS02 definitions; 지혜인 reviews the interest-start insight (MK02) and covers the weekly holiday effect, which BI01 does not read. One-item insight slide per domain owner. Goal-versus-current-scope table: 김한승. Final presentation material and delivery: 지혜인 (R2, R3). End-to-end integration coordination: 이선진, with 김민지 for the shared Compose (R22, decided 2026-12-21). AWS deployment (R21): deployment on AWS EC2 with Docker is required (capstone guide, TECHSTACK; MVP final acceptance); no single owner, each member deploys on their own (team decision, 2026-12-21), under the cost rules in §3.1. Running the app on each member's PC (2026-12-17) is the development setup. Dates are in ROADMAP v0.9 §3.1.

### 1.1 Evidence Inspected (2026-12-01)

| Item | Evidence | Status |
| --- | --- | --- |
| PTS v1.0 | `docs/planning/PTS.md` (merged in PR #5) | APPROVED 2026-12-01 |
| Proposal v4.1, planning drafts v0.1–v0.2 | `docs/proposal/` (merged in PR #4) | Proposed |
| Concept prototype (synthetic data, simulated AI) | `fresh-adventure-fe/prototype/` (merged in fe PR #2) | Completed; not a product implementation |
| RULES.md, DECISION_LOG.md | Main repository | PROPOSED |
| PERSONA.md, MARKET_RESEARCH.md | Main repository (drafts citing PTS v0.2 at v0.7; updated to PTS v1.0 on 2026-12-01) | Draft |
| Representative items and market data decisions | `docs/analytics/대표품목_16개_확정안.md` | Confirmed 2026-12-01; rules added 2026-12-02 (v0.9) |
| Proposal v4.4 | PR #10 (김민지) | Under review (v0.9) |
| DATA_FEASIBILITY, MVP, PRD, TECHSTACK, ANALYTICS | Not found | Not started |
| Application, analysis, BI, or backend code | Package skeletons only | Not started |

---

## 2. Team Organization

### 2.1 Organizational Responsibilities

| Member | Organizational responsibility |
| --- | --- |
| 김민지 | Proposal Owner; project idea originator; repository owner of `fresh-adventure-data` (§6) |
| 김한승 | Product Planning & Context Engineering Owner (global context); repository owner of `fresh-adventure-be` (§6) |
| 이선진 | Team Leader (final decision only when the team cannot reach agreement); repository owner of `fresh-adventure` (§6) |
| 지혜인 | Project Manager (Notion kanban, progress tracking, weekly execution log); repository owner of `fresh-adventure-fe` (§6) |
| Presenter | **TBD** (R2) |

Governance: major strategic decisions and scope changes require team agreement, with the Team Leader deciding only if agreement cannot be reached; **document ownership does not grant strategic approval authority**. PTS changes follow PTS §19.4. Repository ownership and pull request approval (conventions §3) cover repository operation and merges; they do not grant authority over strategy, shared policies, analytical methods, or shared contracts. Document approval (`APPROVED` status) is decided by team agreement, with the Team Leader deciding only if agreement cannot be reached. Each document owner approves changes to the documents they own (§5) and records approval results in those documents. Pull request merges follow conventions §3, and document approval is separate from pull request approval. There is no project lead role (D-009).

### 2.2 Role Structure (unchanged from v0.6)

| Member | Primary role | Secondary role | Additional responsibility |
| --- | --- | --- | --- |
| 김민지 | BI & Data Visualization Lead | Data Engineering & Data Modeling | Proposal Owner |
| 김한승 | Analytics & AI Lead | Product Planning & Backend Development | Context Engineering |
| 이선진 | Business Strategy Lead | Business Data Analyst | Team Leader |
| 지혜인 | Marketing & Product Experience Lead | Marketing Data Analytics & Frontend Development | Project Manager |

### 2.3 Ownership Types

| Type | Responsibility |
| --- | --- |
| Document Owner | Authorship, maintenance, completeness, and versioning |
| Domain Owner | Professional accuracy and feasibility in the domain |
| Implementation Owner | Delivery of the component |
| Reviewer | Review before acceptance |
| Approver | Team agreement (Team Leader decides if agreement cannot be reached); PTS changes follow PTS change control |
| Repository Owner | Operates one repository: issues, branches, pull request approval and merge, settings, quality, and security compliance (conventions §3). Not a decision authority over strategy, shared policies, methods, or contracts |

---

## 3. Responsibility Baseline

| Responsibility | Owner | Status (2026-12-01) | Remaining work |
| --- | --- | --- | --- |
| Execution framework, repositories, README | 김한승 | Completed | Maintenance |
| PTS | 김한승 | v1.0 approved | Maintenance under change control |
| Concept prototype (synthetic data) | 김한승 | Completed | Reference only; not reused as product code without review |
| Proposal | 김민지 | v4.3 proposed | Proposal Owner review and team agreement |
| TEAM_ROLES | 김한승 | v0.8 approved (this document) | Re-estimation (R27); open decisions R30, R31 |
| RULES.md, root CLAUDE/AGENTS, DECISION_LOG | 김한승 | Proposed | Approval; shared-context snapshots |
| DATA_FEASIBILITY | 이선진 (v0.11; 김한승 until v0.10) | Not started (items and market sources decided in [대표품목_16개_확정안](../analytics/대표품목_16개_확정안.md)) | Record the decided items and sources; source terms (DA3, incl. 정산정보), RAG rights (DA4), coverage |
| MVP, PRD | 김한승 | Not started | Screen and feature scope from proposal v4.1 |
| MARKET_RESEARCH | 지혜인 | Draft (PTS v1.0) | Complete against PTS v1.0 |
| COMPETITOR_ANALYSIS | 지혜인 | Draft (PTS v1.0) | Complete against PTS v1.0 |
| PERSONA | 이선진 | Draft v0.4 (PTS v1.0) | Complete against PTS v1.0 |
| USER_SCENARIO | 이선진 | Not started | Write against PTS v1.0 and PERSONA |
| Golden Time analytics (H03–H06), AV1–AV3, MA03, MA04, X01 | — | **Removed** (no basis in PTS v1.0) | — |
| BA02–BA04 | 이선진 | **Suspended** (PTS §19.2) | Decision in proposal/PRD |
| Wholesale settlement (정산정보) collection | Three members by period; 김민지 integration | **Completed** for 2021-01–2026-10, 16 items (2026-12-01 team decision) | Item code lists and outlier rule into BUSINESS_ANALYTICS (BS01); terms check (DA3) |
| ASOS weather collector | — | **Deferred** (not a source) | Re-add only if DATA_FEASIBILITY needs it |
| End-to-end integration coordination | 이선진 (decided 2026-12-21, v0.12); 김민지 for the shared Compose | Not started | R22 |
| AWS deployment | All members, each on their own (team decision, 2026-12-21; v0.12), under the cost rules in §3.1; cost management 이선진 (2026-12-21) | Not started | R21 |

### 3.1 AWS Cost Control (R21, D23)

Each member deploys on their own AWS account, so each member also carries that account's cost. The rules below build on the cost-control row in TECHSTACK.

- Each member is responsible for the cost of their own account.
- Set an AWS Budgets alert **before** the first deployment. An alert does not stop spending, so check the cost yourself.
- Stop the EC2 instance when it is not in use.
- After checking a deployment, delete not only the instance but also storage (EBS, S3), Elastic IP addresses, and databases (RDS).
- Choose **one** deployment for the 1/8 presentation. Clean up the other deployments once they have been checked.
- AWS cost management: 이선진 (2026-12-21). 이선진 drafts the per-member budget and the cost-payment proposal for the team to decide together, and after deployment is checked confirms that all four members have deleted their servers, storage, and other resources.
- Open: the budget amount per member and who pays the cost (decided by the team on 이선진's proposal).

---

## 4. Individual Responsibilities

Each member keeps a domain with reproducible analytical work and portfolio evidence. Domain owners calculate their indicators; the Sourcing Grade consumes them; the AI layer reads results and never recalculates them (PTS §7.4).

### 4.1 김민지 — BI & Data Visualization Lead, Proposal Owner

| ID | Analytical question | Methods | Data | Validation | Deliverables |
| --- | --- | --- | --- | --- | --- |
| DQ01 Data integration and evidence status | Is each candidate's evidence complete, current, and comparable? | Coverage per candidate and source, freshness, missing-value classification, evidence status (sufficient / partial / insufficient) | All integrated sources | V1; missing values never zero-filled; status rules documented | Evidence-status table, coverage report, data-source transparency data |
| BI01 Exploratory analysis and visual profiling | What distributions, anomalies, and coverage gaps exist across candidates? | Descriptive statistics, distributions, missing-value exploration, period comparison | Integrated marts | Reuses DQ01 outputs | Reproducible EDA notebook, findings, data-readiness notes |
| BI02 Candidate comparison model | How can users compare candidates across indicators and periods? | Multidimensional aggregation, comparison structures, semantic model | Marts and analytical result tables | No rankings across independently normalized indices; warnings for mismatched periods or units | Comparison semantic model, reusable queries |
| BI03 Evidence visualization | How are grades, indicators, and evidence shown so users can interpret them? | Indicator-to-chart mapping, evidence-trace views, uncertainty and N/A representation | Approved result tables | No causal claims; no redefinition of domain metrics | Visual specification, chart rationale |
| BI04 Metric and visualization validation | Do charts reproduce the result tables? | Reconciliation tests (values, aggregation, filters, units, labels, missing values) | Result tables vs. charts | Reproduction only; does not repeat domain validation | Reconciliation tests, accuracy report |

- **First-presentation follow-up (v0.12, proposed):** common EDA and sourcing insights for the presentation (BI01_FINDINGS v0.3 on the v4 marts, data issue #89: eight insights, outlier shares, charts); extracts and loads the KAMIS distributor retail price as the simulation selling-price reference (main issue #164; the mart change is Level 3).
- **Data engineering (secondary):** collector interface, DataLab and standard-code collectors, collector integration, common preprocessing, schema, data marts, source and mart contracts, shared Docker Compose.
- **Product screens (visual layer):** chart components for Product Intelligence, candidate comparison, evidence views, and the data-source transparency screen.
- **Contexts:** Proposal; TECHSTACK; ARCHITECTURE; DATA_SPEC; ERD; DATA_CONTRACT (source, mart); BI visualization section; `fresh-adventure-data` local context.
- **Credential:** sole DataLab key holder and caller.
- **Portfolio focus:** integrated commerce market data → data model → evidence status → candidate comparison → validated visual analytics.

### 4.2 김한승 — Analytics & AI Lead, Product Planning & Context Engineering Owner

| ID | Analytical or AI question | Methods | Data | Validation | Deliverables |
| --- | --- | --- | --- | --- | --- |
| SG01 Sourcing Grade | How are candidates prioritized for review, reproducibly and with evidence? | Indicator selection with domain owners, normalization, weighting, grade levels, N/A rules (PTS §8) | Result tables from DQ01, BS01–BS02, MK01–MK02 | V2 calculation correctness, V3 reproducibility, V4 sensitivity and consistency; optional V9 descriptive baseline comparison | Grade specification (ANALYTICS), reproducible grading module, sensitivity report |
| AI01 AI Sourcing Assistant | Can natural-language requests be turned into an attributed research workflow? | Intent understanding, Tool Calling over approved functions, controlled SQL/Python retrieval, RAG over permitted documents | Result tables; permitted documents (DA4) | V6 factual correctness, V7 retrieval relevance and grounding | AI_CONTEXT, tool definitions, retrieval pipeline |
| AI02 Evidence trace and sourcing report | Is every report statement traceable to a result, a source, or an MD-entered assumption? | Evidence linking, report generation with source attribution, insufficient-evidence handling | AI01 outputs, grade evidence, simulation inputs | V5 evidence traceability, V8 end-to-end task completion | Report generator, evidence-trace data, AI_EVALUATION |

- **Planning and context (existing):** PTS, MVP, PRD, RULES, root CLAUDE/AGENTS, shared context, README, TEAM_ROLES, DECISION_LOG.
- **Backend:** API_SPEC; analytical-output contracts; backend APIs, data access, runtime; review of the Introduction Simulation calculation function and its API wiring (v0.11).
- **First-presentation follow-up (v0.12, proposed):** goal-versus-current-scope table with the extension path for MDs, for the final presentation; implements the selling-price API fields and writes API_SPEC §3.1 for them (main issues #164, #169).
- **Validation coordination:** TEST_PLAN covering V1–V8 and PV1 with owners in §11.
- **Methodology review:** reviews indicator handoffs into SG01 (definitions, units, misuse risks). Domain owners validate their own indicators. Reviews DATA_FEASIBILITY (v0.11).

### 4.3 이선진 — Business Strategy Lead, Team Leader

| ID | Analytical question | Methods | Data | Validation | Deliverables |
| --- | --- | --- | --- | --- | --- |
| BS01 Market size and growth | How large is each candidate's wholesale market and how fast is it growing? | 12-month wholesale volume totals and period-over-period change; item-code scope (mid-category minus excluded codes; include list for garlic); outlier exclusion rule | aT wholesale settlement (정산정보); KOSIS online shopping as market background only; FIS (unverified) | Code lists and outlier rule documented; labeled as wholesale-market volume only; no inference of sales or consumption | Size and growth indicators, item-code lists, outlier rule, limitations |
| BS02 Market price trend and volatility | How have market prices moved and how volatile are they? | Price series, coefficient of variation, price data quality rules (formerly BA01 scope) | KAMIS; 한국소비자원 참가격 (unverified) | Market price ≠ purchase cost; survey gaps not zero-filled; processed and frozen coverage reported | Price indicators, price quality rules, coverage report |
| BS03 Introduction Simulation formula specification | Do revenue, margin, break-even, and reference initial-order formulas behave correctly? | Formula specification, rounding and fixed-cost rules, KAMIS reference-value unit conversion | MD-entered assumptions; KAMIS reference values | V2 tests on known inputs; outputs labeled as calculations under MD assumptions | Formula specification (BUSINESS_ANALYTICS section), test cases |
| BS05 Target user persona and user scenarios | Who is the primary MD user, what are their sourcing tasks, and how do they move through the product? | Persona synthesis from practitioner evidence (PTS §2.1, §6); task-based scenarios over the proposal user flow | Practitioner evidence; PTS v1.0; proposal §6 | Labeled as practitioner-based; not external validation (PTS §2.4) | PERSONA, USER_SCENARIO |

- **Collectors:** KOSIS online shopping (background), KAMIS; 정산정보 collected (5-year full data); FIS and 참가격 after DATA_FEASIBILITY confirms terms and coverage.
- **Suspended:** BA02–BA04 (PTS §19.2). BA01 cost-data quality rules carry over only as price data quality inside BS02.
- **Moved out:** BS04 competitor and benchmark analysis (COMPETITOR_ANALYSIS) moves to 지혜인 as MK06.
- **Implementation (v0.11):** Introduction Simulation calculation function (SIM) in `fresh-adventure-be` (`app/services/simulation.py`, unit tests), implementing the BS03 formulas; submitted by pull request and merged by the be repository owner. 김한승 reviews and wires it into the API.
- **RAG document corpus and usage rights (DA4, v0.11):** candidate documents, storage, AI-input, and citation conditions per document, and source attribution; recorded in DATA_FEASIBILITY (reviewed by 김한승).
- **DATA_FEASIBILITY (v0.11):** document owner; source inventory, DA3 source terms (incl. 정산정보, BUSINESS_ANALYTICS §3.2), and DA4. 김한승 reviews.
- **First-presentation follow-up (v0.12, proposed):** selling-price reference rules (unit, variety, grade) for the Introduction Simulation (main issue #164, BUSINESS_ANALYTICS §5): the margin is calculated from the selling price the MD enters, and the KAMIS distributor price is shown as a reference only; reviews and interprets the price and volume insights in data issue #89 (insights 1–3 and 5–7) from the BS01 and BS02 definitions, with no separate price and volume EDA; end-to-end integration coordination (R22, decided 2026-12-21), with 김민지 for the shared Compose.
- **Contexts:** PERSONA; USER_SCENARIO; BUSINESS_ANALYTICS (incl. simulation formulas); business metric definitions; DATA_FEASIBILITY.
- **Portfolio focus:** market growth and price analytics, and a verified decision-support calculation model.

### 4.4 지혜인 — Marketing & Product Experience Lead, Project Manager

| ID | Analytical question | Methods | Data | Validation | Deliverables |
| --- | --- | --- | --- | --- | --- |
| MK01 Consumer interest indicators | How is interest in each candidate changing? | Interest index, interest growth (vs. prior year), momentum (vs. prior period), related keywords | NAVER DataLab Search Trend and Shopping Insight (derived indicators only) | DA1 comparability; indices are never sales, purchases, conversion, or shares | Interest indicator tables, method notes |
| MK02 Seasonality and event interest | When does interest rise, and around which events? | Seasonal index vs. trend, event-relative alignment, multi-year comparison | DataLab; holiday information | Reference periods defined; no causal claims | Seasonal and event profiles, notebook |
| MK03 Customer segment interest (optional) | Do segments show distinct interest patterns? | Segment comparison (gender, age, device) | Shopping Insight | Comparability checked; no share interpretation | Segment outputs, limitations |
| MK04 Sourcing briefing signals | Which candidates should the briefing surface this week? | Signal rules (interest surge, upcoming season, growth with interest, evidence gap) over approved indicators | MK01, MK02, BS01, DQ01 | Labeled "review signal — not a purchase recommendation"; thresholds documented | Signal specification, signal result table |

- **Market and competitor research (MK05, MK06):** MARKET_RESEARCH — market and consumer trends that frame candidate categories; COMPETITOR_ANALYSIS — benchmark services and differentiation (formerly BS04). Only verified sources; benchmark statements labeled as team review; no business-outcome claims.
- **Product experience:** DESIGN (UX, design system, information architecture; based on PERSONA and USER_SCENARIO by 이선진), frontend application (pages, routing, global filters, AI sourcing and simulation input screens, runtime, hosting).
- **User testing (PV1):** USER_TEST plan, sessions with realistic sourcing tasks, feedback log, and documented changes (PTS §16.2).
- **Project management:** Notion kanban, weekly execution logs, ROADMAP.
- **Final presentation (v0.12):** final presentation material and delivery (R2, R3); other members supply their domain inputs (ROADMAP §3.1) and review at the rehearsal.
- **Consumer interest EDA (v0.12, proposed):** reviews data issue #89 insight 4 (interest start before shipping start, MK02) and covers insight 8 (the holiday effect needs weekly data): weekly interest around 설 and other holidays, spikes, and season-start outliers for MK01 and MK02, which BI01 does not cover (BI01 reads only MK01 derived values). Uses derived values (YoY %, multiples of the 3-year same-week baseline, surge flags, ISO weeks) prepared locally by 김민지 from the analyses 지혜인 specifies; DataLab raw values stay with the key holder and are not committed to any repository (DATA_SPEC §2, ARCHITECTURE §2).
- **Removed:** MA03 marketing timing rules and MA04 promotion scoring (no basis in PTS v1.0); PROMOTION_STRATEGY is no longer a planned document.
- **Contexts:** MARKET_RESEARCH; COMPETITOR_ANALYSIS; DESIGN; MARKETING_ANALYTICS (MK01–MK04); USER_TEST; ROADMAP; weekly logs; `fresh-adventure-fe` local context.
- **Portfolio focus:** consumer interest and seasonality analytics, briefing signal design, and user-tested product experience.

---

## 5. Context Ownership

| Member | Contexts owned |
| --- | --- |
| 김민지 | Proposal; TECHSTACK; ARCHITECTURE; DATA_SPEC; ERD; DATA_CONTRACT (source, mart); BI visualization section; `fresh-adventure-data` local context |
| 김한승 | PTS; MVP; PRD; RULES; root CLAUDE/AGENTS; global context; ANALYTICS (incl. Sourcing Grade specification); TEST_PLAN; API_SPEC; DATA_CONTRACT (analytical output, API, consolidation); AI_CONTEXT; AI_EVALUATION; README; TEAM_ROLES; DECISION_LOG; `fresh-adventure` and `fresh-adventure-be` local context |
| 이선진 | PERSONA; USER_SCENARIO; BUSINESS_ANALYTICS (incl. simulation formulas); business metric definitions; DATA_FEASIBILITY (v0.11) |
| 지혜인 | MARKET_RESEARCH; COMPETITOR_ANALYSIS; DESIGN; MARKETING_ANALYTICS (MK01–MK04); USER_TEST; ROADMAP; weekly logs; Notion kanban; `fresh-adventure-fe` local context |

### 5.1 Phase Matrix

| Phase | Deliverable | Owner | Status |
| --- | --- | --- | --- |
| 1 | PTS | 김한승 | v1.0 approved |
| 1 | Proposal | 김민지 | v4.3 proposed |
| 1 | DATA_FEASIBILITY | 이선진 | Draft v0.1 (data PR #23) |
| 1 | MARKET_RESEARCH | 지혜인 | Draft |
| 1 | COMPETITOR_ANALYSIS | 지혜인 | Draft |
| 2 | RULES, root CLAUDE/AGENTS, DECISION_LOG | 김한승 | Proposed |
| 3 | MVP, PRD | 김한승 | Not started |
| 3 | PERSONA | 이선진 | Draft |
| 3 | USER_SCENARIO | 이선진 | Not started |
| 3 | TECHSTACK | 김민지 | Not started |
| 4 | ARCHITECTURE, DATA_SPEC, ERD | 김민지 | Not started |
| 4 | DATA_CONTRACT | 김민지, 김한승 | Not started |
| 4 | ANALYTICS (Sourcing Grade, validation), API_SPEC, AI_CONTEXT, AI_EVALUATION, TEST_PLAN | 김한승 | Not started |
| 4 | BUSINESS_ANALYTICS (BS01–BS03) | 이선진 | Not started |
| 4 | MARKETING_ANALYTICS (MK01–MK04), DESIGN, USER_TEST | 지혜인 | Not started |
| 5 | ROADMAP, weekly logs | 지혜인 | Ongoing |

---

## 6. Repository-Specific Context Ownership

| Repository | Visibility | Repository owner | Local context owner | Global context owner | Contributors |
| --- | --- | --- | --- | --- | --- |
| `fresh-adventure` | Public | **이선진** | 김한승 (root `README.md`, CLAUDE/AGENTS) | 김한승 | All |
| `fresh-adventure-data` | Private | 김민지 | 김민지 | 김한승 | All (collectors, analyses) |
| `fresh-adventure-be` | Private | 김한승 | 김한승 | 김한승 | 김민지 (schema review), 이선진 (simulation formula review) |
| `fresh-adventure-fe` | Public | 지혜인 | 지혜인 | 김한승 | 김민지 (chart components) |

Shared rules live only in the main repository. Each code repository holds a versioned `docs/SHARED_CONTEXT.md` snapshot referenced by its `CLAUDE.md` (D-001); 김한승 updates snapshots by pull request and local owners review. Public snapshots exclude credentials, restricted data descriptions, and private repository internals. Repository owners review and merge SHARED_CONTEXT synchronization pull requests in their repositories (RULES §11.3); in the data, backend, and frontend repositories the repository owner is also the local context owner. Where RULES §9.5 refers to the repository administrator, read it as the owner of the affected repository.

The main repository is the project documentation hub. Under D-008 (approved 2026-12-07; amends D-002 placement), detailed technical documents created from now on are kept in the `docs/` folder of the repository that implements them; shared contracts (DATA_CONTRACT, API_SPEC), common ANALYTICS definitions, TECHSTACK, system-level ARCHITECTURE, and TEST_PLAN stay canonical in the main repository. Code repositories receive the approved content they need as a reference copy through `docs/SHARED_CONTEXT.md`, with its source commit; a reference copy is never canonical. Document location does not change document or domain ownership (§2.3, §5).

---

## 7. Analytical and Visualization Ownership

### 7.1 Analytical Ownership Matrix

| Workstream | Accountable owner | Collaborators | Status vs. v0.6 |
| --- | --- | --- | --- |
| DQ01 Data integration and evidence status | 김민지 | Domain owners | New (extends common data quality) |
| BI01–BI04 | 김민지 | Domain owners, 지혜인 | Retargeted to candidates and evidence |
| SG01 Sourcing Grade | 김한승 | 이선진, 지혜인, 김민지 | New |
| AI01 AI Sourcing Assistant | 김한승 | 이선진 (documents), 지혜인 (UX) | New (replaces grounded summary) |
| AI02 Evidence trace and sourcing report | 김한승 | 김민지 | New |
| Analytical methodology and validation standards | 김한승 | Domain owners | Existing |
| BS01 Market size and growth | 이선진 | 김민지 | Existing |
| BS02 Market price trend and volatility | 이선진 | 김민지 | Existing (price index) + volatility |
| BS03 Introduction Simulation formulas | 이선진 (R28 approved) | 김한승 (implementation) | Remapped from profitability and break-even |
| BS05 Target user persona and user scenarios | 이선진 | 지혜인 | **Moved** from 지혜인 |
| MK05 Market research | 지혜인 | 이선진 | **Moved** from 이선진 |
| MK06 Competitor and benchmark analysis | 지혜인 | 이선진 | **Moved** from 이선진 (formerly BS04) |
| MK01 Consumer interest indicators | 지혜인 | 김한승 (standards) | **Moved** from 김한승 (v0.6 consumer interest trends) |
| MK02 Seasonality and event interest | 지혜인 | 김한승 | Existing (MA02) |
| MK03 Customer segment interest (optional) | 지혜인 | 김민지 | Existing (MA01), optional |
| MK04 Sourcing briefing signals | 지혜인 | 김민지, 이선진 | New |
| Golden Time, Rising Point, Peak, Demand Lead Time, cost risk, AV1–AV3, MA03, MA04 | — | — | Removed |
| BA02–BA04 | 이선진 | — | Suspended (PTS §19.2) |

### 7.2 Handoffs and Duplication Prevention

| Boundary | Producer → consumer | Rule |
| --- | --- | --- |
| Indicator owners → SG01 | BS01, BS02, MK01, MK02, DQ01 result tables → grading module | Grading consumes indicators; it does not recalculate them. Indicator definitions stay with their owners |
| SG01 → AI01/AI02 | Grades and evidence → assistant and reports | The AI layer reads grades; it never creates, calculates, or modifies them |
| BS03 → backend | Formula specification → calculation function | One implementation in the backend; frontend displays results only; AI does not create simulation inputs |
| MK01, MK02, BS01, DQ01 → MK04 | Indicators and evidence status → briefing signals | Signals reuse indicators; they are review signals, not grades |
| Result tables → 김민지 | → BI02 comparison model, BI03 visuals, BI04 reconciliation | BI aggregates and displays; it never redefines domain metrics |
| 김민지 ↔ 지혜인 | Chart components → pages | One frontend application; 김민지 charts, 지혜인 UX, layouts, routing, integration, user testing |
| 김한승 ↔ 김민지 | Schema and marts → backend data access and APIs | Explicit producer–consumer contracts |
| DQ01 ↔ BS02 | Pipeline quality flags → price data quality rules | Shared flags reused; price-specific rules stay with 이선진 |
| BS05 → 지혜인 | PERSONA, USER_SCENARIO → DESIGN, PV1 test tasks | Design and user-test tasks follow the approved persona and scenarios; changes go back to 이선진 |
| MK05, MK06 → 이선진, 김한승 | Market and competitor findings → BS01 category mapping, SG01 indicator selection | Research informs; it does not change indicator definitions |

### 7.3 Visualization Ownership by Screen (subject to approved MVP scope)

Analytical owners are accountable for metric validity. 김민지 is accountable for accurate visual representation. 지혜인 is accountable for usability and page integration. Charts never recompute analytical metrics.

| Screen (proposal v4.1 §10) | Content owner | Visualization owner | Page integration |
| --- | --- | --- | --- |
| AI Sourcing and briefing | 김한승 (assistant), 지혜인 (signals) | 김민지 (evidence charts) | 지혜인 |
| Product exploration | Indicator owners | 김민지 | 지혜인 |
| Product Intelligence — business analysis | 이선진 | 김민지 | 지혜인 |
| Product Intelligence — marketing analysis | 지혜인 | 김민지 | 지혜인 |
| Product Intelligence — grade evidence, research history | 김한승 | 김민지 | 지혜인 |
| Introduction Simulation (tab) | 이선진 (formulas), 김한승 (calculation) | 김민지 | 지혜인 (input form) |
| Candidate comparison | 김민지 (comparison model) | 김민지 | 지혜인 |
| Sourcing report | 김한승 | 김민지 (evidence charts) | 지혜인 |
| Data sources | 김민지 | 김민지 | 지혜인 |

### 7.4 BI and Frontend Boundary

| Area | 김민지 (BI and visualization) | 지혜인 (frontend application) |
| --- | --- | --- |
| Metrics on screen | Chart selection, visual encoding, N/A and uncertainty display | Page placement and reading order |
| Components | Reusable chart components and their props contract | Page components, layouts, design system |
| Data | Visualization data models; display-only transformations | API calls and application state |
| Filters | Chart-level filters and interactions | Global filters, navigation, routing |
| Validation | Charts match result tables (BI04) | Usability, page integration, user testing (PV1) |
| Runtime | — | Frontend build, runtime, static hosting |

---

## 8. Implementation Ownership

### 8.1 Components

| Component | Accountable owner | Collaborators |
| --- | --- | --- |
| Collector interface, integration, scheduling, raw storage | 김민지 | Collector contributors |
| Common preprocessing, evidence status (DQ01) | 김민지 | Domain owners |
| Indicator calculations (BS01–BS02, MK01–MK02) | Each indicator owner | 김한승 (standards) |
| Database schema, data marts, BI data models | 김민지 | 김한승 |
| Grading module (SG01) | 김한승 | Indicator owners |
| Briefing signal module (MK04) | 지혜인 | 김한승 (review) |
| Simulation calculation function | 이선진 | 김한승 (review, API wiring) |
| AI Sourcing Assistant: tools, retrieval, report generation | 김한승 | 지혜인 |
| RAG document corpus and usage rights (DA4) | 이선진 | 김한승 (review) |
| Backend APIs, data access, runtime | 김한승 | 김민지 (schema) |
| Chart components and visualization validation | 김민지 | Analytical owners |
| Frontend pages, routing, global state, runtime, hosting | 지혜인 | 김민지 |
| Shared Docker Compose | 김민지 | Component owners |
| End-to-end integration coordination | 이선진 (decided 2026-12-21, v0.12; R22) | 김민지 (shared Compose), all component owners |
| AWS deployment | Each member, on their own (R21, v0.12; cost rules §3.1) | 이선진 (AWS cost management, 2026-12-21) |

### 8.2 Collector Distribution (proposed; sources decided in DATA_FEASIBILITY)

| Source (proposal v4.1 §7-2) | Collector owner | Integration | Status |
| --- | --- | --- | --- |
| NAVER DataLab (Search Trend, Shopping Insight) | 김민지 | 김민지 | Call-tested; credential restriction |
| KOSIS online shopping | 이선진 | 김민지 | Call-tested; market background only (no item-level growth) |
| aT wholesale settlement (정산정보, data.go.kr 15141809) | Three members by period (2026-12-01) | 김민지 | Collected 2021-01–2026-10, 16 items; terms check (DA3) pending |
| KAMIS wholesale and retail prices | 이선진 | 김민지 | Call-tested; processed and frozen coverage unverified |
| FIS food industry statistics | 이선진 | 김민지 | **Unverified** |
| 한국소비자원 참가격 | 이선진 | 김민지 | **Unverified** |
| 식품안전나라 documents (RAG) | 김한승 | — | **Unverified** (usage rights, DA4) |
| Standard codes | 김민지 | 김민지 | Low complexity |
| Holiday information | 지혜인 | 김민지 | Very low complexity |
| Customs trade statistics | — | — | **Excluded** (2026-12-02 team decision) |
| ASOS weather, KOSIS agricultural production | Deferred | — | Not a source |

If a contributor cannot deliver a collector by the W1–W2 milestone, 김민지 takes it back and an optional item is deferred.

### 8.3 Backend and Infrastructure

Unchanged from v0.6: backend APIs, data access, and runtime with 김한승; schema and availability with 김민지; frontend runtime and hosting with 지혜인; shared Docker Compose with 김민지 (each owner adds and tests their service). End-to-end integration coordination (R22) is with 이선진 (decided 2026-12-21, v0.12). AWS deployment (R21) has no single owner: each member deploys on their own (team decision, 2026-12-21), under the cost rules in §3.1.

---

## 9. RACI Matrix

R = Responsible, A = Accountable, C = Consulted, I = Informed.

| Task | 김민지 | 김한승 | 이선진 | 지혜인 |
| --- | --- | --- | --- | --- |
| Notion kanban, progress tracking, ROADMAP, weekly log | C | C | C | A/R |
| Final decision when agreement cannot be reached | C | C | A/R | C |
| README, TEAM_ROLES, DECISION_LOG | C | A/R | C | C |
| Repository operation and PR approval (conventions §3) | A/R (data) | A/R (be) | A/R (main) | A/R (fe) |
| Proposal | A/R | C | C | C |
| PTS maintenance, MVP, PRD | C | A/R | C | C |
| DATA_FEASIBILITY, incl. DA3 source terms and DA4 RAG corpus and usage rights | C | C | A/R | I |
| Global context engineering (RULES, root CLAUDE/AGENTS, snapshots) | C | A/R | I | C |
| Market research | I | C | C | A/R |
| Competitor analysis | I | C | C | A/R |
| Persona | I | C | A/R | C |
| User scenarios | I | C | A/R | C |
| TECHSTACK, ARCHITECTURE, DATA_SPEC, ERD | A/R | C | I | C |
| DATA_CONTRACT — source and mart | A/R | C | I | C |
| DATA_CONTRACT — analytical output, API | C | A/R | C | C |
| DataLab and standard-code collectors | A/R | I | I | I |
| KOSIS, KAMIS, FIS, 참가격 collectors | C | I | A/R | I |
| Holiday collector | C | I | I | A/R |
| Collector integration, preprocessing, DQ01 evidence status | A/R | C | C | C |
| Schema, marts, BI data models | A/R | C | C | I |
| BS01 market size and growth | C | C | A/R | I |
| BS02 market price trend and volatility | C | C | A/R | I |
| BS03 simulation formula specification (R28) | I | C | A/R | C |
| Simulation calculation function | I | C | A/R | C |
| MK01 consumer interest indicators | C | C | I | A/R |
| MK02 seasonality and event interest | I | C | I | A/R |
| MK03 segment interest (optional) | C | C | I | A/R |
| MK04 briefing signals | C | C | C | A/R |
| SG01 Sourcing Grade | C | A/R | C | C |
| AI01 AI Sourcing Assistant, retrieval | I | A/R | C | C |
| AI02 evidence trace and sourcing report | C | A/R | I | C |
| ANALYTICS, TEST_PLAN, API_SPEC, AI_CONTEXT, AI_EVALUATION | C | A/R | C | C |
| Backend APIs, data access, runtime | C | A/R | I | C |
| BI visualization section, chart components, BI01–BI04 | A/R | C | C | C |
| DESIGN, wireframes, frontend pages, routing, hosting | C | C | I | A/R |
| Integration of chart components into pages | R | I | I | A/R |
| Shared Docker Compose | A/R | R | I | R |
| User testing (PV1) and USER_TEST | C | C | C | A/R |
| Final presentation material and delivery (v0.12) | C | C | C | A/R |
| Presentation EDA and sourcing insights (v0.12, proposed; data issue #89) | A/R | C | R (price and volume review) | R (interest review, weekly holiday effect) |
| Selling-price reference for the simulation (main issues #164, #169; v0.12, proposed) | R | R | A/R | R |
| End-to-end integration coordination (v0.12, proposed) | R | C | A/R | C |
| AWS deployment, each member on their own (v0.12) | A/R | A/R | A/R | A/R |

---

## 10. Individual Deliverables (portfolio evidence)

Document ownership, AI-generated code, screenshots, or presentation materials alone do not count as analytical evidence. Each analytical deliverable needs reproducible code or notebooks on actual data, interpretation, validation, and documented limitations.

| Member | Analytical and technical evidence | Other deliverables |
| --- | --- | --- |
| 김민지 | DQ01 evidence-status model; BI01 EDA; BI02 candidate comparison model; chart components; BI03 evidence visualization; BI04 reconciliation tests | Proposal; TECHSTACK; ARCHITECTURE; DATA_SPEC; ERD; source/mart contracts; collectors and integration; shared Compose |
| 김한승 | SG01 grading module with sensitivity report; AI01 assistant with tool calling and retrieval; AI02 evidence trace and report generator; V5–V8 evaluation | PTS, MVP, PRD; context set; ANALYTICS; TEST_PLAN; API_SPEC; backend APIs; simulation API wiring and review |
| 이선진 | BS01 growth indicators; BS02 price trend, volatility, and price quality rules; BS03 simulation formula specification with test cases | PERSONA; USER_SCENARIO; BUSINESS_ANALYTICS; DATA_FEASIBILITY; simulation calculation function (SIM); KOSIS, KAMIS (and FIS, 참가격 if approved) collectors |
| 지혜인 | MK01 interest indicators; MK02 seasonal and event profiles; MK04 briefing signal module; MK03 if adopted | MARKET_RESEARCH; COMPETITOR_ANALYSIS; DESIGN; frontend application; USER_TEST and PV1 results; ROADMAP; Notion; weekly logs; holiday collector |

---

## 11. Acceptance Criteria and Validation Ownership

### 11.1 General

- Agreed repository and path, named owner, version.
- Sources, periods, and assumptions stated; unverified results labeled (PTS §2.3).
- Reviewed and merged per conventions §3.
- No credentials, restricted data, or private details in public repositories or Notion.
- No claims of time savings, revenue growth, inventory reduction, or other business outcomes (PTS §2.4).

### 11.2 Validation Ownership (PTS §16)

| ID | Validation | Accountable owner | Contributors |
| --- | --- | --- | --- |
| V1 | Data quality and source traceability | 김민지 | Collector owners |
| V2 | Calculation correctness (grades, indicators, simulation formulas) | 김한승 (grades), indicator owners (indicators), 이선진 (simulation test cases) | — |
| V3 | Reproducibility | 김한승 | Indicator owners |
| V4 | Grade sensitivity and consistency | 김한승 | — |
| V5 | Evidence traceability | 김한승 | 김민지 (evidence views) |
| V6 | LLM factual correctness | 김한승 | — |
| V7 | Retrieval relevance and grounding | 김한승 | 이선진 (document review) |
| V8 | End-to-end task completion | 김한승 (test design) | 이선진, integration coordination (R22) |
| PV1 | User testing with feedback incorporation | 지혜인 | All (sessions and fixes) |
| V9 (optional) | Descriptive baseline comparison | 김한승 | — |
| S1 (optional) | Practitioner review | 지혜인 (coordination) | 김한승 |

### 11.3 Specific

| Deliverable | Acceptance criteria |
| --- | --- |
| Collectors | Agreed interface; raw responses stored where permitted; failures logged; re-runnable; no credentials in code |
| DQ01 | Evidence-status rules documented; missing ≠ zero; coverage and freshness per candidate and source |
| BS01, BS02, MK01, MK02 | One implementation per indicator; definitions, periods, and units documented; interpretation limits stated (PTS §12.2) |
| BS03 and simulation function | Formulas match the specification on known inputs; required inputs enforced; outputs labeled as calculations under MD assumptions; no auto-fill from KAMIS |
| SG01 | Matches the approved specification; reproducible; N/A rules applied; sensitivity reported; simulation results not used as inputs |
| MK04 | Signal rules documented; each signal traces to indicators; labeled as review signals |
| AI01, AI02 | Approved tools only; no invented or recalculated numbers or grades; every statement attributed; insufficient evidence declared |
| Charts | Values reconcile with result tables (BI04); N/A and uncertainty shown; source cited |
| Frontend pages | Match approved wireframes; integrate chart components without modifying data logic; no secrets |
| Backend APIs | Match API_SPEC; tests pass; schema changes coordinated with 김민지 |
| PV1 | Tasks, participants (proxy users labeled), issues, and resulting changes recorded |
| Kanban and weekly logs | One log per week; kanban shows owner and status for every active task |
| Deployment | Reproducible steps; cost controls documented |

---

## 12. Responsibility Boundaries and Open Issues

### 12.1 Boundary Rules

| Boundary | Rule |
| --- | --- |
| Indicator vs. grade | Indicator owners define and calculate indicators; 김한승 combines them into grades |
| Grade vs. AI | The AI layer reads grades and results; it never creates or changes them (PTS §7.4) |
| Simulation formula vs. implementation | 이선진 specifies formulas and test cases; 김한승 implements one backend function; frontend displays |
| Briefing signals vs. grades | Signals are review prompts based on indicators; they are not grades or recommendations |
| Metric presentation vs. calculation | Analytical owners calculate; charts only display |
| Analytical validation vs. visualization accuracy | Analytical owners validate metrics; 김민지 validates that charts reproduce result tables |
| Proposal vs. product planning | 김민지 authors the proposal; 김한승 owns PTS, MVP, PRD |
| Component vs. system testing | Owners test their components; end-to-end coordination 이선진 (R22); TEST_PLAN by 김한승 |

### 12.2 Issues Carried from v0.6

| ID | Issue | Status in v0.7 |
| --- | --- | --- |
| I-04 / R9 | Promotion scoring owner | **Closed** — promotion scoring removed |
| I-13 / R17 | Stale proposal content | **Closed** — proposal v4.1 |
| I-16 / R8 | Final dates inconsistent | Open |
| I-17 / R12 | December 1 planning presentation | Open |
| I-18 / R18 | First demo omits Golden Time | **Closed** — Golden Time removed |
| I-21 | DataLab single point of failure | Open (early sample extract) |
| I-24 | 김한승 concentration | Open — Golden Time work removed, grade and AI work added; re-estimate (R27) |
| I-31, I-32, I-38 | End-to-end integration and AWS unassigned | AWS resolved: each member deploys (R21, v0.12; cost rules §3.1). Integration resolved: 이선진 (R22, decided 2026-12-21) |
| I-39–I-41, I-45 | MA02–MA04 handoffs and 지혜인 load | Superseded by I-48–I-53 |

### 12.3 New Issues in v0.7

| ID | Risk | Resolution | Owner | Remaining uncertainty |
| --- | --- | --- | --- | --- |
| I-48 | Indicators recalculated inside the grading module | SG01 consumes indicator result tables only | 김한승, indicator owners | Indicator output schema not yet defined |
| I-49 | Consumer interest moved from 김한승 to 지혜인 | MK01 owned by 지혜인; 김한승 sets standards and reviews | 지혜인, 김한승 | 지혜인 analytical capacity (R6) |
| I-50 | Simulation formulas implemented twice (backend and frontend) | One backend function; frontend displays | 김한승, 이선진 | Formula owner approval (R28) |
| I-51 | Briefing signals read as recommendations | Fixed label; signals trace to indicators | 지혜인 | Threshold rules not yet defined |
| I-52 | RAG documents without usage rights | DA4 check before indexing; documents without rights excluded | 이선진, 김한승 | 식품안전나라 terms unverified |
| I-53 | KAMIS reference value misread as purchase cost | Fixed notice; no auto-fill | 이선진, 지혜인 | Unit conversion rules |
| I-54 | Workload estimates missing for the new scope | Re-estimate before W2 | 김한승 (method), all | R6 capacity, R27 |

---

## 13. Collaboration and Handoff Rules

1. **Contracts before code.** DATA_CONTRACT sections, indicator output schemas, and the chart component interface are agreed before dependent implementation.
2. **Sample-first.** Analyses start on validated samples; charts and pages start on contract-conformant mock data.
3. **Result tables are the handoff.** Grading, backend, charts, and the AI layer consume result tables; nobody re-implements another owner's analysis.
4. **Single implementation** for each indicator, the grading module, and the simulation function.
5. **Pull requests:** follow conventions §3 (repository owner approval by risk level); 김민지 reviews chart components, 지혜인 page integration, 이선진 simulation formulas.
6. **Credentials:** DataLab calls only by 김민지; others submit requests.
7. **Decisions:** team agreement; Team Leader decides if agreement cannot be reached; recorded in DECISION_LOG.
8. **Weekly cycle:** update Notion before the weekly meeting; 지혜인 writes the weekly log; 김한승 updates context documents when shared rules change.
9. **AI-assisted work:** every AI-generated change has a human owner who reviews, tests, and explains it; generated analysis code is re-run on actual data before results are reported.

---

## 14. Work Plan and Workload

### 14.1 Status of the v0.6 Estimates

The v0.6 three-point estimates, AI productivity scenarios, and capacity tables were built on the Golden Time task list. They are withdrawn for task content and are not carried into this revision. The AI-assisted delivery principles remain: AI does not add hours, only the accelerable share of a task is reduced, and human accountability is unchanged.

Re-estimation for the PTS v1.0 task set is open (R27). Until it is done, no member load or feasibility statement in this document is quantified.

### 14.2 Task Set (hours pending R27)

| ID | Task | Owner | Weeks (proposed) | Priority |
| --- | --- | --- | --- | --- |
| P02 | DATA_FEASIBILITY (category, evaluation unit, DA1–DA4) | 이선진 | W1 | P0 |
| P03, P04 | MVP, PRD | 김한승 | W1–W3 | P0 |
| P06 | Context set and snapshots | 김한승 | W1 | P0 |
| SG01 | Sourcing Grade specification and module | 김한승 | W2–W4 | P0 |
| AI01 | AI Sourcing Assistant (tools, retrieval) | 김한승 | W3–W4 | P0 |
| AI02 | Evidence trace and sourcing report | 김한승 | W4 | P0 |
| H07, H08 | API_SPEC, backend APIs and data access | 김한승 | W2–W3 | P0 |
| SIM | Simulation calculation function | 이선진 | W4 | P1 |
| H12 | TEST_PLAN (V1–V8, PV1) | 김한승 | W3 | P0 |
| D02–D06 | TECHSTACK, DATA_SPEC, ERD, ARCHITECTURE | 김민지 | W1–W3 | P0 |
| D07, D09 | DataLab and standard-code collectors | 김민지 | W1 | P0 |
| D16–D18 | Collector integration, preprocessing, marts | 김민지 | W1–W2 | P0 |
| DQ01 | Evidence status and coverage | 김민지 | W2 | P0 |
| BI01–BI04 | EDA, comparison model, evidence visualization, reconciliation | 김민지 | W2–W5 | P0–P1 |
| V02–V04 | Chart interface and chart components | 김민지 | W1–W4 | P0 |
| B01, B02 | MARKET_RESEARCH, COMPETITOR_ANALYSIS | 지혜인 | W1–W3 | P0 |
| J01a, J01b | PERSONA, USER_SCENARIO | 이선진 | W1–W2 | P0 |
| D10, D11 | KOSIS, KAMIS collectors (FIS, 참가격 if approved) | 이선진 | W1–W2 | P0 |
| BS01, BS02 | Market growth; price trend and volatility | 이선진 | W2–W3 | P0 |
| BS03 | Simulation formula specification and test cases | 이선진 | W2–W3 | P1 |
| J07 | DESIGN | 지혜인 | W1–W2 | P0 |
| D13 | Holiday collector | 지혜인 | W1 | P0 |
| MK01, MK02 | Interest indicators; seasonality and events | 지혜인 | W2–W3 | P0 |
| MK04 | Briefing signals | 지혜인 | W3–W4 | P1 |
| MK03 | Segment interest | 지혜인 | W4 | P2 (optional) |
| J08b, J09b | Frontend pages incl. AI sourcing and simulation input | 지혜인 | W2–W4 | P0 |
| J10 | USER_TEST and PV1 sessions | 지혜인 | W5 | P0 |
| J11, J12 | PM, ROADMAP | 지혜인 | Recurring | P0 |
| D22 | End-to-end integration coordination | 이선진 (decided 2026-12-21) | W4 | P0 |
| D23 | AWS deployment, each member on their own, cost rules §3.1 (R21) | All | W5 | P0 |
| FB1 | Selling-price reference from KAMIS distributor retail prices (main issue #164) | 김민지 (data), 이선진 (rules, simulation), 김한승 (API fields, API_SPEC §3.1; main #169), 지혜인 (screen) | W4–W5 | P1 |
| FB2 | Presentation EDA: BI01_FINDINGS v0.3 and eight insights (data #89); price and volume review (BS01–BS02); interest review and weekly holiday effect (MK01–MK02) | 김민지, 이선진, 지혜인 | W5 | P0 |
| FB3 | One-item insight slide per domain | Each domain owner | W5 | P0 |
| FB4 | Goal-versus-current-scope table | 김한승 | W5 | P0 |
| FB5 | Final presentation material and delivery | 지혜인 | W5–W6 | P0 |

### 14.3 Milestones (working days, ROADMAP v0.11)

| Week | Milestone | Focus |
| --- | --- | --- |
| W1 11/30–12/4 | **12/4** data, contracts, interfaces | DATA_FEASIBILITY; collectors; DATA_SPEC; contracts; chart interface; PERSONA, DESIGN start |
| W2 12/7–12/11 | **12/11** result tables | Marts; DQ01; BS01–BS02; MK01–MK02; grade specification draft; APIs; pages on mock data |
| W3 12/14–12/18 | **12/18** first demo | Product exploration and Product Intelligence on real data; AI sourcing as prototype or limited real flow |
| W4 12/21–12/23 | **12/23 (Wed)** feature completion; 12/24 (Thu) team day off | SG01 v1; AI01–AI02; briefing signals; simulation (if adopted) |
| W5 12/28–12/31 | **12/31** freeze | V1–V8 results; PV1 user testing and fixes; deployment |
| W6 1/4–1/6 | Final (date R8) | Bug fixes; documentation consistency; rehearsal |

### 14.4 Reduction Order

Optional documentation → MK03 → V9 and S1 → nonessential charts → simulation reduced to a report section → advanced retrieval features. Preserve data quality, indicator validity, Sourcing Grade with evidence, attributed reports, V1–V8, PV1, and integration and deployment testing.

---

## 15. Capacity Assumptions

| Member | Weekly available hours | Skill constraints | Status |
| --- | --- | --- | --- |
| 김민지 | TBD | Unconfirmed | UNKNOWN (R6) |
| 김한승 | TBD | Planning and context evidenced; analytics, AI, backend unconfirmed | UNKNOWN (R6) |
| 이선진 | TBD | Unconfirmed | UNKNOWN (R6) |
| 지혜인 | TBD | Unconfirmed | UNKNOWN (R6) |

Calibration pilots (v0.6 §14.3) remain recommended, retargeted to the new tasks: one evidence-status table (김민지), one grade calculation on sample indicators (김한승), one KAMIS price indicator with a simulation test case (이선진), one interest indicator with a page showing it (지혜인).

---

## 16. Decision Register

| ID | Decision | Status | Notes |
| --- | --- | --- | --- |
| R1 | Project Manager | Decided: 지혜인 | — |
| R2 | Presenter | Decided for the final presentation: 지혜인 (PM, 2026-12-21) | v0.12 |
| R3 | Presentation material accountable owner | Decided for the final presentation: 지혜인 (PM, 2026-12-21) | v0.12; inputs from each domain owner (ROADMAP §3.1) |
| R4 | Repository Administrator | **Superseded** (v0.10) — replaced by repository owners (§6, D-007) | — |
| R5 | Product planning ownership | Decided: 김한승; 김민지 Proposal Owner | — |
| R6 | Weekly hours and skill constraints | **TBD** | Blocks R27 |
| R7 | Collector distribution | Proposed | §8.2; 정산정보 collection split by period (2026-12-01) |
| R8 | Final submission and competition dates | **TBD** | 1/6 vs. 1/7–1/8 |
| R9 | Promotion scoring owner | **Closed** | Removed with PTS v1.0 |
| R10, R11 | BA03 adoption and data-readiness gate | **Closed** | BA03 suspended |
| R12 | December 1 planning presentation | Unverified | — |
| R13 | Risk management owner | **TBD** | — |
| R14 | Relief options R-a to R-l | **Closed** | Based on v0.6 estimates; revisit after R27 |
| R15 | Document consolidation | Proposed | Follows D-002 document placement |
| R16 | Scope reduction if capacity is insufficient | Proposed | Reduction order in §14.4 |
| R17 | Proposal update | **Closed** | Proposal v4.1 |
| R18 | First-demo scope vs. Golden Time | **Closed** | Replaced by R30 |
| R19 | Retrospective coordinator | **TBD** | — |
| R20 | BI visualization specification location | Proposed: DESIGN.md section owned by 김민지 | — |
| R21 | AWS deployment owner | **Decided:** no single owner; each member deploys on their own (team decision, 2026-12-21) | v0.12. Deployment on AWS EC2 with Docker is required (TECHSTACK; MVP final acceptance); local runs are the development setup. Cost rules in §3.1. AWS cost management: 이선진 (2026-12-21), who drafts the budget proposal and confirms cleanup; budget amount and payer still open |
| R22 | End-to-end integration coordination owner | **Decided:** 이선진 (이선진, 2026-12-21) | v0.12. 김민지 supports the shared Compose |
| R23 | 김민지 role (BI & Data Visualization Lead) | Approved in v0.6 | Unchanged |
| R24 | Marketing and BI analytics | **Revised** | MK01–MK04 and BI01–BI04 for the sourcing product |
| R25 | AI productivity scenarios and pilots | Proposed | Pilots retargeted (§15) |
| R26 | Re-sequencing of MA03, MA04, BI01, BI03 | **Closed** | MA03, MA04 removed; schedule in §14.3 |
| R27 | Workload re-estimation for the PTS v1.0 task set | **Open** | Before W2 |
| R28 | Simulation formula owner (이선진) | **Approved** (v0.7) | Proposal v4.1 listed 이선진 as candidate |
| R29 | Consumer interest indicators moved to 지혜인 | **Approved** (v0.7) | Follows proposal v4.1 §12 |
| R30 | First-demo (12/18) scope | **Closed** | Grades shown with the "명세 승인 전 · 경계 미확정" label, agreed by all four members (main issue #157) |
| R31 | BA02–BA04 treatment | **TBD** | PTS §19.2 |
| R32 | Paired context ownership: PERSONA and USER_SCENARIO to 이선진; MARKET_RESEARCH and COMPETITOR_ANALYSIS to 지혜인 | **Approved** (v0.8) | Requested by the project lead on 2026-12-01; pairing clarified on 2026-12-02 |
| R33 | Representative items and market data sources | **Decided** (team, 2026-12-01/02) | 16 items; 정산정보 for BS01; KOSIS background only; customs excluded (D-005) |

---

## 17. Approval Requirements

| ID | Item |
| --- | --- |
| T1 | Strategy baseline change and removed workstreams (§1.0, §3) |
| T2 | Individual responsibilities and analytical workstreams (§4, §7) |
| T3 | Context ownership (§5, §6) |
| T4 | Implementation ownership and collectors (§8) |
| T5 | RACI, deliverables, acceptance criteria, validation ownership (§9–§11) |
| T6 | Boundaries and issues (§12), collaboration rules (§13) |
| T7 | Task set and milestones without hour estimates (§14) |
| T8 | Open decisions R27–R33 |
| T9 | Repository ownership and PR approval (§2, §6, §9, §11, §13; conventions §3, D-007) |
| T10 | DA4, DATA_FEASIBILITY, and simulation function ownership (§1.0 item 10, §3, §4.2, §4.3, §5, §5.1, §8.1, §9, §10, §12.3, §14.2; issue #60) |
| T11 | First-presentation follow-up owners, final presentation, integration coordination, AWS cost rules (§1.0 item 12, §3, §3.1, §4, §8.1, §8.3, §9, §14.2, §16 R2, R3, R21, R22, R30) |

| Member | Agreement | Date |
| --- | --- | --- |
| 김민지 | ☐ | |
| 김한승 | ☐ | |
| 이선진 | ☐ | |
| 지혜인 | ☐ | |

**Approval record**

| Version | Status | Approved by | Date | Note |
| --- | --- | --- | --- | --- |
| 0.13 | PROPOSED | — | — | Includes v0.12. §14.3 W4 dates aligned with ROADMAP (12/23 feature completion, 12/24 team day off) |
| 0.12 | PROPOSED → included in v0.13 | — | — | Includes v0.11. First-presentation follow-up owners; final presentation 지혜인 (R2, R3); integration coordination 이선진 (R22, decided); AWS deployment by each member with cost rules (R21) |
| 0.11 | PROPOSED → included in v0.12 | — | — | DA4, DATA_FEASIBILITY, and simulation function ownership to 이선진 (issue #60) |
| 0.10 | APPROVED | Project lead | 2026-12-07 | Current baseline. Includes v0.9; repository ownership and PR approval (D-007); document placement reference (D-008) |
| 0.9 | PROPOSED → included in v0.10 | — | — | Data sources and items (D-005, R33); no assignment changes |
| 0.8 | APPROVED → superseded by v0.10 | Project lead | 2026-12-02 | Includes v0.7 plus the paired context-ownership change (R32) |
| 0.7 | APPROVED → superseded by v0.8 | Project lead | 2026-12-02 | PTS v1.0 alignment (T1–T8) |
| 0.6 | APPROVED → `SUPERSEDED` | Project lead | 2026-11-26 | Golden Time scope |

Member agreement boxes above are kept for the team's own sign-off record; approval of the document follows team agreement (§2.1, D-009).

---

## 18. Change History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-11-26 | Initial proposal: removed all-members-PM structure; separated roles |
| 0.2 | 2026-11-26 | Business analytics BA01–BA04 for 이선진 |
| 0.3 | 2026-11-26 | PM 지혜인; Team Leader tie-break rule |
| 0.4 | 2026-11-26 | Context ownership; overlap audit I-01–I-24; three-point workload model; member-based schedule |
| 0.5 | 2026-11-26 | Baseline correction of planning ownership; 김민지 realigned to BI & Data Visualization Lead; BI/frontend boundary; AWS and integration recorded as TBD |
| 0.6 (approved) | 2026-11-26 | Domain analytics MA01–MA04 and BI01–BI04; AI-assisted workload model; approved by the project lead |
| 0.7 (approved) | 2026-12-01 | Aligned with PTS v1.0 and proposal v4.1: roles unchanged; Golden Time, cost-risk, AV1–AV3, MA03, MA04 removed; BA02–BA04 suspended; new workstreams DQ01, SG01, AI01, AI02, BS01–BS04, MK01–MK04; screen-based visualization ownership; validation ownership for V1–V8 and PV1; v0.6 hour estimates withdrawn pending re-estimation (R27); decision register updated (R9, R10, R11, R14, R17, R18, R26 closed; R27–R31 added). Approved by the project lead on 2026-12-02 |
| 0.8 (approved) | 2026-12-02 | Paired context ownership: PERSONA and USER_SCENARIO to 이선진 (BS05); MARKET_RESEARCH (MK05) and COMPETITOR_ANALYSIS (MK06, formerly BS04) to 지혜인; handoffs from BS05 to DESIGN and PV1 added; RACI, deliverables, and task set updated; R32 added. Metadata, proposal reference (v4.3), and document status updated; R28, R29, R32 approved; v0.6 `SUPERSEDED`. Approved by the project lead on 2026-12-02 |
| 0.9 | 2026-12-02 | Recorded the confirmed 16 representative items and market data sources: 정산정보 for BS01 (size and growth, collected 2021-01–2026-10), KOSIS online shopping as background only, customs trade statistics excluded; collector table, responsibility baseline, evidence, and R7 updated; R33 added; BS01 item-code scope wording corrected to match 대표품목_16개_확정안 §4 (2026-12-03). No member assignment changes. Status PROPOSED |
| 0.10 (approved) | 2026-12-07 | Repository ownership: each repository has one owner who operates it and approves other members' pull requests (main 이선진, data 김민지, be 김한승, fe 지혜인); the main repository owner changes from 김한승 to 이선진; Repository Administrator role replaced (R4 superseded); PR review rules in §11.1 and §13 point to conventions §3; repository ownership separated from global context and document ownership (D-007); main repository Level 2 approval by document owner (D-007); main repository as documentation hub and technical document placement by repository in §6 (D-008, proposed). Includes v0.9 changes. No changes to analytical roles or document ownership. Approved by the project lead on 2026-12-07 |
| 0.11 | 2026-12-08 | DA4 (RAG document corpus and usage rights) and the Introduction Simulation calculation function (SIM) move to 이선진 as accountable owner at 이선진's request (issue #60); 김한승 reviews both and wires the function into the API. The function stays one backend implementation in `fresh-adventure-be` (I-50). Revision 2 (issue #60): DATA_FEASIBILITY document ownership also moves to 이선진 (김한승 reviews; v0.1 draft in data PR #23); RACI adds a DATA_FEASIBILITY row with DA3 and DA4 (이선진 A/R) and renames the AI01 row to retrieval; §10 deliverables moved accordingly (including the simulation function missed in the first revision). Updated §1.0, §3, §4.2, §4.3, §5, §5.1, §8.1, §9, §10, §12.3 (I-52), §14.2 (P02, SIM), §17 (T10). Revision 3: §14.3 milestone dates aligned with ROADMAP v0.6 (working days); no assignment changes. Revision 4 (issue #104, D-009): §1.0 item 11, §2.1 governance (no project lead role; document approval by team agreement; document owners approve changes to their own documents), §17 note; past approval records unchanged. Status PROPOSED |
| 0.12 | 2026-12-21 | First-presentation (12/18) mentor feedback follow-up, proposed by the Project Manager. §1.0 item 12; §3 splits integration coordination (이선진) from AWS deployment (each member); §3.1 AWS cost control (main #166 review, 이선진), cost management owner 이선진 (2026-12-21); §12.2 I-31, I-32, I-38; §4.1–§4.4 follow-up bullets: selling-price reference from KAMIS distributor retail prices (main issue #164; 김민지 data, 이선진 rules and simulation, 김한승 API fields and API_SPEC §3.1 (main #169), 지혜인 screen), presentation EDA following data issue #89 (김민지 common EDA and eight sourcing insights, 이선진 review of the price and volume insights, 지혜인 review of the interest-start insight and the weekly holiday effect, which BI01 does not read), goal-versus-current-scope table (김한승), final presentation (지혜인); §8.1, §8.3 integration coordination; §9 RACI rows; §14.2 D22 and D23 split, FB1–FB5; §16 R2 and R3 decided for the final presentation (지혜인, PM, 2026-12-21), R22 decided (이선진, 2026-12-21), R21 decided (AWS EC2 deployment required; no single owner, each member deploys on their own, team decision 2026-12-21); §4.4 interest EDA from derived values only (DataLab raw values stay with the key holder); §4.3 margin from the MD-entered selling price, R30 closed (main issue #157); §17 T11 and approval record. Dates in ROADMAP v0.9 §3.1. Includes v0.11. Status PROPOSED |
| 0.13 | 2026-12-22 | §14.3 milestones aligned with ROADMAP v0.11: W4 is 12/21–12/23 with feature completion on **12/23 (Wed)**, and 12/24 (Thu) is a team-wide day off (ROADMAP v0.7 onward; 지혜인, fe issue #64). Heading reference ROADMAP v0.6 → v0.11. No change to owners or scope. Includes v0.12; status PROPOSED |
