# fresh-adventure MVP

| Field | Value |
| --- | --- |
| Document | MVP |
| Version | 0.8 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/planning/MVP.md` |
| Last Updated | 2026-12-10 |
| Approved by | Pending |
| Approval Date | Pending |

The scope follows PTS v1.0, DECISION_LOG D-005 and D-006, and the official English Proposal v5.2. BUSINESS_ANALYTICS (DRAFT) and MARKETING_ANALYTICS (DRAFT) are the current references for analytical coverage; MVP §2.1 fixes the canonical English item labels; DATA_SPEC will add the canonical item IDs and use those labels unchanged. ROADMAP v0.6 (DRAFT) is the reference for demonstration milestones. None of these drafts is a governing source for this document. The source reconciliation in §10 records the findings from the review of main at `8c3276d`.

## 1. Objective and users

fresh-adventure helps merchandising professionals answer **“What should I review first, and what evidence supports that judgment?”**

The primary users are merchandising professionals (MDs) at small and midsize online merchants who evaluate new products, with priority given to MDs involved in direct-purchase adoption decisions. Independent sellers, product planners, and small-business owners evaluating new products are secondary users.

An MD can start with a briefing signal, a natural-language question, or an item search. They can inspect and compare candidate evidence, run an introduction scenario with their own assumptions, revisit the research in Reports, and explicitly request a proposal. The MD makes the final sourcing decision.

## 2. Item scope

D-005 defines the initial scope as 16 representative items evaluated at item level.

### 2.1 Canonical item labels

**This table is the single source for item names in the project.** Documents, data files, code, prompts, evaluation fixtures, and screens link to this section and do not define their own labels (CLAUDE.md, Essential Rule 7). DATA_SPEC adds item IDs and code identifiers and uses these labels unchanged. A label changes only through an MVP revision.

| Group | Korean | English label | Not to be confused with |
| --- | --- | --- | --- |
| Fruit | 딸기 | Strawberry | |
| Fruit | 수박 | Watermelon | |
| Fruit | 참외 | Korean melon | |
| Fruit | 사과 | Apple | |
| Fruit | 포도 | Grape | |
| Fruit | 감귤 | Tangerine | |
| Fruit | 복숭아 | Peach | |
| Fruit | 단감 | Sweet persimmon | |
| Vegetable | 배추 | Cabbage | 양배추 (not in scope) |
| Vegetable | 미나리 | Water dropwort | |
| Vegetable | 무 | Radish | |
| Vegetable | 감자 | Potato | |
| Vegetable | 양파 | Onion | |
| Vegetable | 대파 | Korean leek | 부추, 쪽파 (not in scope) |
| Vegetable | 마늘 | Garlic | |
| Vegetable | 고추 | Dried red pepper | Fresh green or red pepper (not in scope) |

Usage rules:

1. **First mention.** Write the Korean name with the English label, for example 배추 (Cabbage) or 배추 Cabbage in tables. Later mentions may use either name alone.
2. **Spelling.** Use the English label exactly as written. Capitalize the first word in table cells and at the start of a sentence; elsewhere use lowercase, keeping *Korean* capitalized (for example "cabbage", "Korean leek").
3. **Retired labels.** Do not use *Napa cabbage*, *Chinese cabbage*, *Green onion*, *Welsh onion*, *Oriental melon*, *Mandarin*, *Chili pepper*, *Water parsley*, or *Minari* for these items. Historical documents that use them (for example `docs/proposal/`) are not edited; read them through this table.
4. **Scope boundary.** Item scope (which sub-products belong to an item) is defined in BUSINESS_ANALYTICS and DATA_SPEC, not by the English label.

Additional items, processed foods, and SKU-level evaluation require separately approved feasibility and scope.

## 3. Functional scope and acceptance criteria

P0 features are required for the final MVP. P1 extensions are optional. The owner column references TEAM_ROLES v0.10 §7.1 (analytical workstreams) and §8.1 (components). Items marked "confirmed at PRD handoff" are not yet assigned.

| Feature | Priority | Acceptance criteria | Owner reference (TEAM_ROLES §7.1, §8.1) |
| --- | --- | --- | --- |
| F1 · AI Sourcing Assistant | P0 | A supported question returns a source-linked shortlist, a supported no-match result, or an explicit insufficient-evidence response. The interface shows **'탐험 중' (Exploring)** while research runs (Proposal v5.2 §4-5). Unsupported or document-dependent requests receive a clear explanation when their evidence is unavailable. Material claims cite approved analysis or permitted retrieved documents. | 김한승 (AI01; tools, retrieval, report generation); 지혜인 (UX) |
| F2 · Product Discovery | P0 | **AC-01.** All 16 approved items are discoverable and open in Product Intelligence. An item passes this criterion even when individual metrics are unavailable with a reason (the sourcing grade N/A of F3 is separate; the display of unavailable metrics is set in DESIGN). For example, some dried red pepper indicators may be unavailable because dried red peppers rarely pass through the covered public wholesale markets. | 지혜인 (frontend pages); 김민지 (chart components); filter logic confirmed at PRD handoff |
| F3 · Product Intelligence and Sourcing Grade | P0 | Display available public wholesale volume and growth, consumer interest, price trend and volatility, and seasonality. Price trend and volatility include the BS02 monthly price index heatmap for the selected item (one row, latest 24 months; [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) §4.8). Show the sourcing grade as a relative review priority. Return N/A with a reason when grading evidence is insufficient, and apply any alternative grading criteria in accordance with PTS §17. Identical versioned inputs produce the same metrics and grade. | Indicators: 이선진 (BS01, BS02), 지혜인 (MK01, MK02); grade: 김한승 (SG01); charts: 김민지 |
| F4 · Evidence and data quality | P0 | Show the source and actual observation period **for each metric**, even when the item view displays a shared reference month. Preserve per-metric periods in Reports and proposals wherever those metrics appear. Show update information and coverage where available. Keep zero distinct from missing data. Explain that public wholesale data covers transactions through public wholesale markets. | 김민지 (DQ01 evidence status); 김한승 (AI02 evidence trace) |
| F5 · Reports | P0 | A user can reopen a completed research record with its original question, candidates, analysis, evidence, and limitations. Access follows the visibility rule approved in the PRD; the simplest approved rule (for example, a single shared team workspace) satisfies this criterion. | 김한승 (AI02, backend APIs); 지혜인 (frontend) |
| F6 · Proposal generation | P0 | Generate a reviewable proposal only on explicit user action. Trace material claims to saved analysis, permitted documents, or attributed MD inputs. Carry over evidence limitations and N/A reasons. Include simulation results only after the MD has run the scenario. | 김한승 (AI02, report generation) |
| F7 · Weekly AI Summary and Sourcing Briefing | P0 core including the briefing signal list, P1 expanded detail | The top of the AI Sourcing screen shows one weekly AI summary line, and three keyword buttons appear inside the question input box (Proposal v5.2 §4-2). Selecting a keyword opens its supporting analysis screen. The briefing signal list is P0: signal cards, [근거 보기] evidence, and the ⓘ notice that the list shows candidates for review, not purchase recommendations (MARKETING_ANALYTICS §5–§6). The briefing uses only the 16 approved items, describes signals for further review rather than purchase recommendations, and uses only figures from approved analysis. Additional keywords and the rest of the Briefing Details tab are P1. | 지혜인 (MK04 briefing signals, frontend pages); 김한승 (AI01 weekly AI summary generation; review) |
| F8 · Candidate Comparison | P0 two-candidate view, P1 expanded comparison | The user can view two candidates’ metrics, grades, and evidence side by side. Show the units, observation periods, and N/A status. Exclude incompatible values from any comparative ordering. Price trend and volatility are compared with the BS02 monthly price index heatmap, one row per selected candidate (BUSINESS_ANALYTICS §4.8). Support for up to four candidates and advanced warnings is P1. | 지혜인 (frontend pages); 김민지 (comparison data logic, BI02 candidate comparison model per TEAM_ROLES §4.1; chart components) |
| F9 · Introduction Simulation | P0 within Product Intelligence | The MD enters commercial assumptions and receives calculated scenario outputs. Test results match the approved formulas. The interface attributes assumptions to the MD, requests missing required inputs, and distinguishes market reference prices from purchase costs. Changing assumptions leaves the sourcing grade unchanged. | Formulas and test cases: 이선진 (BS03); calculation function: 김한승; input screen: 지혜인 |

The Introduction Review Record is an additional feature whose adoption will be decided **after the December 18 first demonstration**. LLM-generated reference notes and historical version comparisons remain P2.

End-to-end integration coordination (R22) and AWS deployment (R21) remain unassigned in TEAM_ROLES and must be assigned before the final MVP rehearsal.

## 4. Exclusions and AI boundaries

The MVP excludes final adoption and purchase decisions, supplier negotiations, order execution, optimal order quantities, inventory optimization, and advertising execution. It also excludes sales, demand, and revenue forecasting, collection of actual merchant sales records, organizational approval workflows, external problem validation, and measurement of realized business outcomes such as sales growth or time savings.

Product Intelligence supplies authoritative metrics and grades. The assistant interprets supported questions, calls approved analytical tools, retrieves permitted documents, and explains the resulting evidence. It must preserve source attribution and missing-data status. Generated prose may not invent or alter numbers, grades, sources, or MD assumptions. When generated wording fails validation, show the verified evidence through a deterministic fallback. Distinguish no matching candidates, insufficient evidence, and service failure.

Simulation outputs are calculations under MD-entered assumptions. Sourcing grades express relative review priority and remain independent of simulation outputs and review-record status.

## 5. Data dependencies and blockers

| Dependency | Scope and acceptance implication |
| --- | --- |
| BS01 · aT public wholesale market settlement data | Dataset `15141809`. The current BUSINESS_ANALYTICS draft reports collection across all 32 public wholesale markets from January 2021 through October 2026. Preserve the approved item-code scope, garlic allowlist, and treatment of zero-amount and negative-correction transactions. Show the actual analytical window for each derived metric, which can be narrower than the collected range. |
| BS02 · KAMIS price data | The current BUSINESS_ANALYTICS draft reports coverage from January 2021 through November 2026. Show the price indicator’s own period and units. Verify item mappings, gaps, and conversion rules before comparing values. |
| NAVER DataLab and approved historical series | Use verified keyword mappings and permitted coverage for consumer-interest signals. Define seasonality series and windows in ANALYTICS. External LLM inputs may include permitted DataLab derived indicators only. |
| KOSIS online shopping statistics | Market background only (D-005, Proposal v5.2 §6-2). Not a P0 Product Intelligence metric or grade input; may appear as labeled context text. |
| MD-entered assumptions | Required for simulation. Record provenance for each input and define its permitted retention and visibility before persistence. |
| DA3 · Source-use conditions | Verify each source’s permitted collection, storage, transformation, disclosure, and AI use. Exclude unavailable or prohibited evidence and show the resulting limitation. BS01 settlement data was checked on 2026-12-07: storage, processing, publication of results, and AI use are permitted (BUSINESS_ANALYTICS §3.2). |
| DA4 · Permitted RAG corpus | **Blocks final MVP acceptance.** Approve the documents and their retrieval and citation conditions in time to implement and evaluate RAG. The proposed decision date is **2026-12-14**, ahead of W5 implementation. If DA4 is unresolved for the first demonstration, F1 can use approved analysis and cite it directly. In this mode, explicitly mark document-dependent requests as unavailable. The analytics-only path cannot satisfy the final V7 or capstone RAG requirement. |

This draft proposes keeping absolute supplier amounts and unrestricted commercial free text out of external LLM inputs. These additional limits take effect upon MVP approval.

## 6. Nonfunctional and capstone requirements

| Area | Requirement |
| --- | --- |
| Deployment | Deploy the final capstone build with Docker on AWS EC2 under PTS §18. Verify the core flow from the deployed interface. Identify and rehearse the environment used for the first demonstration. |
| Response time and availability | Set measurable AI response-time and timeout targets before rehearsal. Show research progress and provide a clear fallback or failure state when a request cannot finish. Verify the demonstrated workflow in its target environment. |
| Secrets | Keep provider credentials and other secrets server-side. Verify that the public FE repository, browser bundle, and browser responses contain no secret values. |
| LLM cost | Set an enforceable spending limit before live use. Verify that reaching the limit produces an intelligible fallback or availability message. |
| Identity and record visibility | Decide in the PRD whether persistent Reports need individual sign-in or a single shared team workspace. Test that the chosen visibility rule is enforced. |

## 7. Validation and release acceptance

| ID | Validation | Status |
| --- | --- | --- |
| V1 | Data quality and provenance | Required |
| V2 | Accuracy of approved calculations, including simulation | Required |
| V3 | Reproducibility from versioned inputs | Required |
| V4 | Sourcing-grade sensitivity and stability | Required |
| V5 | Evidence traceability | Required |
| V6 | LLM answer accuracy and handling of unsupported claims | Required |
| V7 | Retrieval grounding against the DA4-approved corpus | Required |
| V8 | End-to-end task completion | Required |
| PV1 | User testing and documented feedback | Required |
| V9 | Technical comparison of sourcing-grade ordering against a simple baseline | Optional under PTS §16.3 |
| S1 | Practitioner review | Optional under PTS §16.3 |
| Proposal v5.2 §8-2 | Comparison against a general-purpose LLM | Optional. Record whether it was performed in the final validation summary and presentation. Report findings only if the comparison was run. |

Set test cases and acceptance thresholds before evaluation. Cover supported questions, no matches, missing data, incompatible periods, model failure, and unavailable retrieval. The end-to-end test covers research, evidence review, comparison, simulation, reopening a saved record, and proposal generation. PV1 checks whether users can distinguish a sourcing grade from a commercial forecast, public wholesale evidence from total market evidence, and authoritative analysis from AI explanations and MD assumptions. Document limitations if participants in similar roles substitute for target MDs.

Final acceptance requires passing all P0 criteria, documenting V1–V8 and PV1, and verifying the core workflow on Docker and AWS EC2. Verify source permissions, the RAG corpus, Reports visibility, secret handling, and LLM cost limits. The first demonstration is a separate milestone.

## 8. Demonstration and final MVP

| First demonstration · 2026-12-18 | Final MVP · 2027-01-08 competition |
| --- | --- |
| Show real-data Product Discovery and Product Intelligence. Demonstrate AI Sourcing through a prototype or limited live flow. Use the analytics-only path if DA4 is still open and label prototype output. Show the briefing layout. ROADMAP v0.6 schedules sourcing grade v1, simulation, and candidate comparison for December 24. Keep the Introduction Review Record outside the first demonstration. | Demonstrate the accepted P0 workflow, including the working briefing, sourcing grades, two-candidate comparison, simulation, Reports, and user-triggered proposal generation. Complete deployment, RAG evaluation, and documented user testing before MVP acceptance. The competition date is confirmed. The final submission date remains open. |

## 9. Implementation dependencies

| Specification | Required handoff |
| --- | --- |
| DATA_FEASIBILITY, DATA_SPEC, ERD, DATA_CONTRACT | Permissions, item IDs (labels from §2.1), source mappings, coverage, persistence, and the data-to-backend contract |
| ANALYTICS, API_SPEC | Indicator windows, units, grade rules and PTS §17 criteria, simulation formulas, provenance, and N/A behavior |
| PRD, DESIGN | Supported sourcing intents, discovery filters, briefing behavior, comparison, progress states, Reports visibility, and proposal interactions |
| AI_CONTEXT, AI_EVALUATION | Approved tool calls, corpus and citation rules, output validation, fallback behavior, and evaluation fixtures |
| TECHSTACK, ARCHITECTURE, TEST_PLAN, USER_TEST | Deployment architecture, environment checks, V1–V8, and PV1 evidence |

Document locations follow D-002 as amended by D-008.

## 10. Source reconciliation and approval follow-up

- **Proposal v5.2.** The official English version, Korean review version, and submission Master agree on the core scope. The Master gives candidate comparison and introduction simulation dedicated sections, identifies the post-December 18 decision point for the Introduction Review Record, and presents general-purpose LLM comparison as planned work. The MVP retains that comparison as optional, following the official English version’s proposed status. The final presentation must make the actual execution status clear.
- **Item labels.** §2.1 is the canonical source. Proposal v5.2 uses *napa cabbage*, *water parsley*, *green onion*, and *chili pepper*; read those through §2.1 and align them in a future proposal revision. BUSINESS_ANALYTICS and MARKETING_ANALYTICS_EVIDENCE were aligned to §2.1 with MVP v0.5.
- **Data coverage.** The current BUSINESS_ANALYTICS draft reports the BS01 and BS02 source ranges in §5. Use per-metric observation periods in product and evaluation outputs. Keep dried red pepper discoverable when individual indicators are unavailable.
- **ROADMAP follow-up.** Include this action in the MVP approval PR body: “After MVP approval, 지혜인 will update the ROADMAP priority column to reflect P0 for Introduction Simulation, the core Weekly AI Summary and Sourcing Briefing, and two-candidate comparison. The ROADMAP v0.6 demonstration milestones remain in effect.”
- **Approval.** The MVP fixes product scope, which requires team agreement (TEAM_ROLES §2.1). The team approves it by agreement (D-009). On approval, record the scope decision in DECISION_LOG.

## 11. Open decisions

| Decision | Resolve in |
| --- | --- |
| Confirm the proposed December 14 DA4 decision date, approve the corpus, and confirm the evaluation set. | DATA_FEASIBILITY, AI_EVALUATION |
| Agree on indicator definitions, grade thresholds and fallback applicability, simulation formulas, and source mappings. | ANALYTICS, DATA_SPEC |
| Confirm initial discovery filters, record selection, the Reports-to-proposal workflow, export, retention, record visibility, and sharing. | PRD, DATA_SPEC |
| Set measurable latency, availability, spend, and validation thresholds. Confirm the provider and deployment configuration. | PRD, AI_CONTEXT, ARCHITECTURE, TEST_PLAN |
| Decide on the Introduction Review Record after the first demonstration and confirm other P1 extensions as capacity allows. | Product planning review |
| Confirm the remaining implementation assignments (filter logic, R21 AWS deployment, R22 integration) and the final submission date when established. | Product planning review, TEAM_ROLES, ROADMAP |

## 12. Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-07 | DRAFT | Initial scope, exclusions, acceptance criteria, data dependencies, and open decisions. |
| 0.2 | 2026-12-07 | DRAFT | Aligned P0 scope and validation with the approved baseline. Incorporated the main `8c3276d` review of Proposal v5.2 variants, bilingual labels, source coverage, and demo milestones. Added the DA4 release blocker, capstone deployment and evaluation requirements, and ROADMAP approval follow-up. |
| 0.3 | 2026-12-07 | DRAFT | Referenced BUSINESS_ANALYTICS and ROADMAP as drafts rather than governing sources; filled owner references from TEAM_ROLES v0.10 §7.1 and §8.1; allowed the simplest approved visibility rule for Reports; recorded KOSIS as market background only; used '탐험 중' (Exploring); added the team-review and DECISION_LOG approval step. |
| 0.4 | 2026-12-07 | DRAFT | Review of PR #51 (이선진, 지혜인): F7 briefing signal list (cards, evidence, and the not-a-purchase-recommendation notice) moved to P0, keyword buttons placed in the question input box at the top of the AI Sourcing screen and linked to analysis screens, AI01 weekly summary owner added; unavailable metrics distinguished from grade N/A in F2 AC-01; 참외 and 고추 English labels aligned with BUSINESS_ANALYTICS; DA3 records the confirmed BS01 terms; MARKETING_ANALYTICS added as an analytical-coverage reference. |
| 0.5 | 2026-12-08 | DRAFT | §2.1 canonical item labels added as the single source for item names: 배추 Cabbage, 대파 Korean leek, 참외 Korean melon, 고추 Dried red pepper, 감귤 Tangerine, 미나리 Water dropwort (other ten unchanged); usage rules and retired labels; DATA_SPEC now adds IDs and uses these labels. §10 item-label note updated. |
| 0.6 | 2026-12-08 | DRAFT | F8 comparison data logic owner confirmed as 김민지 (BI02, TEAM_ROLES §4.1) and removed from §11 open decisions (issue #54). BS02 monthly price index heatmap added as the display of price trend and volatility: F3 selected item, F8 one row per selected candidate (BUSINESS_ANALYTICS §4.8; issue #63, proposal unchanged). |
| 0.7 | 2026-12-09 | DRAFT | Schedule dates aligned with ROADMAP v0.6 (working days); no scope change. |
| 0.8 | 2026-12-10 | DRAFT | §10 approval note: approval by team agreement instead of the project lead (issue #104, D-009); no scope change. |
