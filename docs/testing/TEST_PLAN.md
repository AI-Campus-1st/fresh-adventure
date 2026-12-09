# MVP Test Plan

| Field | Value |
| --- | --- |
| Document | TEST_PLAN |
| Version | 0.2 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/testing/TEST_PLAN.md` |
| Last Updated | 2026-12-09 |
| Approved by | Pending |
| Approval Date | Pending |

Scope follows [MVP](../planning/MVP.md) v0.6 §3 and §7 and PTS v1.0 §16–§17. Item names follow MVP §2.1. Freeze thresholds and fixtures before evaluation, and keep planned, executed, and passed checks distinct. Report negative results as observed.

## 1. Validation matrix

| ID | Scenario and evidence | Status |
| --- | --- | --- |
| V1 | Verify the source inventory, provenance, collection date and freshness, per-item and per-period coverage, correct units, actual zeros, and unavailable dried red pepper indicators. The quality report is the DQ01 evidence-status table and coverage report (김민지; DATA_SPEC). Existing evidence: `build_marts.py` checks, database CHECK constraints, loaded row counts, and monthly volume reconciled with BS01 (data PR #24). | Required |
| V2 | Compare BS01, BS02, grade components, and simulation results (BS03 test cases) against independently worked cases. Record expected and actual values, rounding, and boundary handling. | Required |
| BI04 | Check that charts reproduce the result tables: values, aggregation, filters, units, labels, and missing values (TEAM_ROLES BI04, 김민지). Reproduction only; domain validation stays in V2. Example: the BS02 heatmap has 384 cells matching the mart, and its 90 `na` cells are blank. | Required |
| V3 | Rerun the same versioned inputs and compare outputs from a fresh run. Record input hashes, method version, and differences. | Required |
| V4 | Vary approved parameters or eligible inputs within predefined ranges. Record rank and grade movement and review it against agreed stability bounds. | Required |
| V5 | Trace sampled material claims and metrics to approved evidence or MD-entered assumptions. Verify that actual periods stay visible in the UI, Reports, and generated proposals. | Required |
| V6 | Evaluate intent, candidate results, numeric accuracy, and abstentions with AI_EVALUATION fixtures and kept results. | Required |
| V7 | Evaluate citation support and correct retrieval or abstention with a DA4-approved corpus. Keep question labels and retrieved evidence references. | Required |
| V8 | In the deployed build, run the briefing, discovery, sourcing, two-item comparison, simulation, saved Reports, and explicit proposal generation. Verify progress, access, and failure states. | Required |
| PV1 | Observe target MDs or documented proxies on realistic sourcing tasks. Check whether participants distinguish a grade from a forecast, public wholesale evidence from total market evidence, and AI explanations from MD assumptions. For the briefing, also check whether they read the list as purchase recommendations, read the '제철' badge as an interest result (it is based on shipping), or read relative interest growth ("다른 품목보다") as growth from the prior year. Record findings, incorporate feedback, document the resulting changes, and state proxy limitations. | Required |
| V9 | Descriptive comparison of grade ordering with a simple baseline. Not evidence of business outcomes; no circular validation (PTS §16.3). | Optional |
| S1 | Practitioner review of grades, evidence, and reports. | Optional |

## 2. MVP acceptance mapping

| MVP feature | Acceptance check | Evidence |
| --- | --- | --- |
| F1 AI Sourcing | Shortlist, no-match, and insufficient-evidence results; '탐험 중' (Exploring) shown; out-of-scope and document-dependent requests explained | V6, V7 (final), V8 |
| F2 Discovery (AC-01) | All 16 items open in Product Intelligence, including items with `na` metrics such as dried red pepper market size; the '출하 기간' filter uses the BS02 shipping season | V8, UI check |
| F3 Intelligence and grade | Grade or N/A with reason; BS02 heatmap row for the selected item (latest 24 months); identical versioned inputs give the same metrics and grade; alternative grading per PTS §17 | V2, V3, V4 |
| F4 Evidence and data quality | Per-metric source and period in Product Intelligence, Reports, and proposals; zero distinct from missing; off-season gaps are normal missing values (DQ01) | V1, V5 |
| F5 Reports | Saved record reopens with question, candidates, evidence, and limitations; the PRD visibility rule is enforced | V8 |
| F6 Proposal | Generated only on explicit action; claims traced; simulation included only if run | V5, V8 |
| F7 Briefing | Summary line without keyword buttons; the card item name opens Product Intelligence; up to three card items per signal; '제철' and '제철 끝물' badges on interest-surge cards only; boundary-item notes per signal and items that cannot be judged in [근거 보기]; ⓘ notice; 16 items only; approved figures only; copy per PRD §3. The shipping months in [근거 보기] and the F2 '출하 기간' filter return the same BS02 values for the same item | V5, V6, BI04, UI check |
| F8 Comparison | Two candidates with units, periods, and N/A; one heatmap row per candidate; incompatible values excluded from ordering | V2, V8 |
| F9 Simulation | Results match BS03 test cases (이선진), including boundary cases: selling price ≤ purchase price, break-even sales rate above 100%, empty fixed cost treated as 0, and break-even rounded up; missing inputs requested; KAMIS values not auto-filled; grade unchanged after assumption changes | V2, V8 |

## 3. Execution and release evidence

- Each case records the environment, fixture or task version, expected and actual result, evidence location, pass status, reviewer, and defect or retest reference.
- **2026-12-18 first demonstration:** real-data discovery and Product Intelligence, the briefing layout, and prototype or limited AI. Identify and rehearse the demo environment (MVP §6). Label synthetic and analytics-only outputs.
- **2026-12-24 feature completion** (ROADMAP v0.6): sourcing grade v1, AI sourcing and Reports, briefing signals, simulation. **W5 (12/28–12/31):** V1–V8, PV1, and RAG evaluation. **2027-01-08:** competition. The final submission date is still open (ROADMAP R8).
- **Final acceptance:** all P0 criteria; V1–V8 and PV1 evidence; the core flow verified on Docker and AWS EC2 (TECHSTACK v0.4); DA3 records and the DA4 corpus; the PRD visibility rule enforced; secret handling and public-output limits; configured LLM spend limits; progress and timeout behavior in the target environment.
- **Release blockers to track:** DA4 corpus (proposed decision 2026-12-14); AWS deployment owner (R21) and integration owner (R22) unassigned.
- **Task sets:** PV1 and V8 tasks come from USER_SCENARIO §4 (T1–T3). P0 comparison tasks use two candidates; tasks with three or more candidates (for example SC2 and T2) need the P1 comparison and run only after it is built.
- Agree on sample sizes, tolerated deviations, performance and budget thresholds, participant recruitment, and release reviewers. The optional general-purpose LLM comparison is tracked separately from V9 and V6/V7, and the final summary records whether it ran.

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial validation matrix and deployment acceptance checks. Cross-review against main `f2289c8`: MVP acceptance mapping; V1 freshness; PV1 feedback and misreading checks; V9 conditions; schedule and release blockers; dried red pepper label. Pre-PR review against main `963d917`: MVP v0.6; heatmap checks for F3 and F8; F7 signal rules; two-candidate P0 task note. Review in issue #75 (main `897e5b0`): BI04 row; V1 quality report linked to DQ01 and existing checks; F4 off-season gaps (김민지); F9 boundary cases; shipping months matched between F7 and F2 (이선진); F7 without keyword buttons, badges, and boundary notes; three briefing checks in PV1 (지혜인, 김민지). |
| 0.2 | 2026-12-09 | DRAFT | Schedule dates aligned with ROADMAP v0.6 (working days); no scope change. |
