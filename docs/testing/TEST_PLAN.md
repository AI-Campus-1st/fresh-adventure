# MVP Test Plan

| Field | Value |
| --- | --- |
| Document | TEST_PLAN |
| Version | 0.5 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/testing/TEST_PLAN.md` |
| Last Updated | 2026-12-31 |
| Approved by | Pending |
| Approval Date | Pending |

Scope follows [MVP](../planning/MVP.md) v0.8 §3 and §7, [기획안 v5.5](../proposal/fresh-adventure_기획안_v5.5.md) §4 (the product search screen removed, #82; no keyword buttons), and PTS v1.0 §16–§17. Item names follow MVP §2.1. Freeze thresholds and fixtures before evaluation, and keep planned, executed, and passed checks distinct. Report negative results as observed.

## 1. Validation matrix

| ID | Scenario and evidence | Status |
| --- | --- | --- |
| V1 | Verify the source inventory, provenance, collection date and freshness, per-item and per-period coverage, correct units, actual zeros, and unavailable dried red pepper indicators. The quality report is the DQ01 evidence-status table and coverage report (김민지; DATA_SPEC). Existing evidence: `build_marts.py` checks, database CHECK constraints, loaded row counts, and monthly volume reconciled with BS01 (data PR #24). Results: §3.2. | Required |
| V2 | Compare BS01, BS02, grade components, and simulation results (BS03 test cases) against independently worked cases. Record expected and actual values, rounding, and boundary handling. | Required |
| BI04 | Check that charts reproduce the result tables: values, aggregation, filters, units, labels, and missing values (TEAM_ROLES BI04, 김민지). Reproduction only; domain validation stays in V2. Example: the BS02 heatmap has 384 cells matching the mart, and its 90 `na` cells are blank. | Required |
| V3 | Rerun the same versioned inputs and compare outputs from a fresh run. Record input hashes, method version, and differences. | Required |
| V4 | Vary approved parameters or eligible inputs within predefined ranges. Record rank and grade movement and review it against agreed stability bounds. | Required |
| V5 | Trace sampled material claims and metrics to approved evidence or MD-entered assumptions. Verify that actual periods stay visible in the UI, Reports, and generated proposals. | Required |
| V6 | Evaluate intent, candidate results, numeric accuracy, and abstentions with AI_EVALUATION fixtures and kept results. The question set is the 20 AI01 questions in AI_EVALUATION v0.3 (`fresh-adventure-be/docs/AI_EVALUATION.md`), each marked Ready, Pending API, or Pending DA4; a question runs only when it is Ready. | Required |
| V7 | Evaluate citation support and correct retrieval or abstention with a DA4-approved corpus. Keep question labels and retrieved evidence references. Uses the Pending DA4 questions of the same AI01 set once DA4 is final (§3 blockers). | Required |
| V8 | In the deployed build, run the briefing, sourcing, Product Intelligence, two-item comparison, simulation, saved Reports, and explicit proposal generation. Verify progress, access, and failure states. | Required |
| PV1 | Observe target MDs or documented proxies on realistic sourcing tasks. Check whether participants distinguish a grade from a forecast, public wholesale evidence from total market evidence, and AI explanations from MD assumptions. For the briefing, also check whether they read the list as purchase recommendations, read the '제철' badge as an interest result (it is based on shipping), or read relative interest growth ("다른 품목보다") as growth from the prior year. Record findings, incorporate feedback, document the resulting changes, and state proxy limitations. | Required |
| V9 | Descriptive comparison of grade ordering with a simple baseline. Not evidence of business outcomes; no circular validation (PTS §16.3). | Optional |
| S1 | Practitioner review of grades, evidence, and reports. | Optional |

## 2. MVP acceptance mapping

| MVP feature | Acceptance check | Evidence |
| --- | --- | --- |
| F1 AI Sourcing | Shortlist, no-match, and insufficient-evidence results; '탐험 중' (Exploring) shown; out-of-scope and document-dependent requests explained | V6, V7 (final), V8 |
| F2 Discovery (AC-01) | The product search screen was removed (#82). All 16 items can be opened in Product Intelligence and Candidate Comparison (the items they open, 기획안 v5.5 §4.4, §4.5), including items with `na` metrics such as dried red pepper market size | V8, UI check |
| F3 Intelligence and grade | Grade or N/A with reason; BS02 heatmap row for the selected item (latest 24 months); identical versioned inputs give the same metrics and grade; alternative grading per PTS §17. First demonstration: the sourcing grade section shows the API grade with "명세 승인 전 · 경계 미확정" ([ANALYTICS](../analytics/ANALYTICS.md) v0.5 §2.8 exception; main issue #157 and fe #54, 2026-12-17, replacing R30's pending notice); SG01 v1 comes on 2026-12-23 with the V4 results. SG01 v1 is checked by V2–V4 as in ANALYTICS §2 (specification) and §4 (validation); D3 (weights) and D4 (levels and cutting method) are decided from the V4 results | V2, V3, V4 |
| F4 Evidence and data quality | Per-metric source and period in Product Intelligence, Reports, and proposals; zero distinct from missing; off-season gaps are normal missing values (DQ01) | V1, V5 |
| F5 Reports | Saved record reopens with question, candidates, evidence, and limitations; the PRD visibility rule is enforced | V8 |
| F6 Proposal | Generated only on explicit action; claims traced; simulation included only if run | V5, V8 |
| F7 Briefing | Summary line without keyword buttons; the card item name opens Product Intelligence; up to three card items per signal; '제철' and '제철 끝물' badges on interest-surge cards only; boundary-item notes per signal and items that cannot be judged in [근거 보기]; ⓘ notice; 16 items only; approved figures only; copy per PRD §3, including the empty-signal and surge-not-computed copy. The summary line is a rule-based topic sentence without numbers until AI01 (be #23); after AI01 it is generated by the LLM, and the rule sentence is the fallback output. The current week of the upcoming season is the briefing reference week (`ref_week` of the interest-surge mart). The shipping months in [근거 보기] are the same BS02 values as `shipping_season` in `/items` for the same item | V5, V6, BI04, UI check |
| F8 Comparison | Two candidates with units, periods, and N/A; one heatmap row per candidate; incompatible values excluded from ordering | V2, V8 |
| F9 Simulation | Results match the BS03 test cases in [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) §5.9 (이선진) with the output fields of §5.8: T1–T14 for revenue, margin, expected profit (`profit`), return on investment (`roi_pct`), break-even quantity, and break-even sales rate (`break_even_rate_pct`); V1–V4 for the purchase-price variation reference (`cost_range`, BS02; an item without a BS02 range shows the reason instead of values, and the reference is not used for review points or the grade, 기획안 v5.5 §4.6); including boundary cases: selling price ≤ purchase price, break-even sales rate above 100%, empty fixed cost treated as 0, and break-even rounded up; missing inputs requested; KAMIS values not auto-filled; grade unchanged after assumption changes | V2, V8 |

## 3. Execution and release evidence

- Each case records the environment, fixture or task version, expected and actual result, evidence location, pass status, reviewer, and defect or retest reference.
- **2026-12-18 first demonstration:** real-data Product Intelligence and Candidate Comparison (ROADMAP v0.8 §2), the briefing on the MK04 API, and AI Sourcing as a **limited real flow** (main issue #157): `/v1/research` analytics only, no document retrieval (RAG), no grade tool, output labelled "AI 응답 · 검증 전"; if it is not ready just before the demonstration, prototype-v2 is shown with a prototype label. The recording PC needs its own `LLM_API_KEY` in the data `.env` (D-010; the value is never shared). Checklist in §3.1. Identify and rehearse the demo environment (MVP §6). Label synthetic and analytics-only outputs.
- **Schedule** ([ROADMAP](../management/ROADMAP.md) v0.8, working days): **12/23 feature completion** (sourcing grade v1, AI sourcing and Reports, briefing signals, simulation); 12/24 team day off; 12/25 holiday; **W5 (12/28–12/31):** V1–V8, PV1, and RAG evaluation; **12/31 feature freeze**; **2027-01-08:** competition. The final submission date is still open (ROADMAP R8).
- **Final acceptance:** all P0 criteria; V1–V8 and PV1 evidence; the core flow verified on Docker and AWS EC2 (TECHSTACK v0.4); DA3 records and the DA4 corpus; the PRD visibility rule enforced; secret handling and public-output limits; configured LLM spend limits; progress and timeout behavior in the target environment.
- **Release blockers to track:** DA4 corpus: decided on 2026-12-14, waiting for 김한승's review (data #75; `fresh-adventure-data/docs/DATA_FEASIBILITY.md` v0.3 §4). D-010 (OpenAI API) PROPOSED, model not chosen. R21 AWS deployment owner and R22 end-to-end integration owner: still open decisions in ROADMAP v0.8 §6 (needed in W5 and W3–W4).
- **Task sets:** PV1 and V8 tasks come from USER_SCENARIO §4 (T1–T3). P0 comparison tasks use two candidates; tasks with three or more candidates (for example SC2 and T2) need the P1 comparison and run only after it is built.
- Agree on sample sizes, tolerated deviations, performance and budget thresholds, participant recruitment, and release reviewers. The optional general-purpose LLM comparison is tracked separately from V9 and V6/V7, and the final summary records whether it ran.

### 3.1 First demonstration (2026-12-18) checklist

Expected results are the responses of the shared Compose on 2026-12-16 14:36 KST (zip v4, backend user `fresh_backend`, be main `3d96551`, fe main `f0b91c3`). They are not targets: if the marts or the backend change before 12/18, record the new response in *Actual* and the reason. Item examples use 미나리 (V02).

| Item | How to check | Expected result | Actual result | Checked by |
| --- | --- | --- | --- | --- |
| Compose services | `docker compose ps -a` (data repository) | `db` healthy; `mart-load` Exited (0); `backend` healthy | | |
| Backend database user | `docker inspect` of the backend container, `DB_USER` | `fresh_backend` (read-only on the marts, data #52) | | |
| Backend image | `docker compose up -d --build --force-recreate backend`, then the creation time in `docker compose ps` | Created after the latest be main merge (a plain `up -d --build` kept an older container on 2026-12-16) | | |
| Marts | `docker compose logs mart-load` | zip v4 (2026-12-15): 12 tables; `settlement_volume_monthly` 1117 rows; `dq01_evidence_status` 112, `mk_weekly_surge` 16 | | |
| `GET /v1/health/db` | curl | `{"status":"ok","item_count":16}` | | |
| `GET /v1/items` | curl | 200, 16 items | | |
| Item indicators (V02) | `/market`, `/market/monthly`, `/prices/monthly`, `/price-volatility`, `/price-index/monthly`, `/interest` | All 200. `growth_pct` 3.5; 70 monthly volume rows; 71 price rows; `cv_pct` 12.5; 24 index rows; `interest_growth_yoy_rel_pct` 6.1 | | |
| `GET /v1/items/V02/evidence` | curl | 200, 7 indicator rows; `meta.as_of` 2026-12-15 | | |
| `GET /v1/items/{id}/onset` | V02, V03, V05 | V02 `available`, `onset_week` 4, `basis` `shopping`; V03 (무) and V05 (양파) `na`, `onset_week` `null`, `na_reason` 예년 시작 주가 일정하지 않음 | | |
| `GET /v1/briefing`: header | curl | `reference_week` 2026-12-07; `meta.as_of` 2026-12-15; summary `양파·미나리·무는 거래가 늘고, 관심도 다른 품목보다 높아요.` (be #26; card name 거래 성장·관심 우위 and sentence per MARKETING_ANALYTICS 0.12, main #153) | | |
| `/briefing`: interest surge | `interest_surge` | `empty`; `reference_weeks` 2026-11-30 to 2026-12-07 | | |
| `/briefing`: upcoming season | `upcoming_season` | 미나리 7 weeks (`onset_week` 4; year-round shipping), 참외 12 weeks (`onset_week` 9; shipping months 3–8, KAMIS) | | |
| `/briefing`: growth with interest | `growth_with_interest` | 양파 (market +9.5%, relative interest +34.5%), 미나리 (+3.5%, +6.1%, `caution`), 무 (+2.5%, +3.3%, `boundary`); `not_judged` 고추 (market growth `null`, relative interest +23.2%) | | |
| `/briefing`: evidence gap | `evidence_gap` | 고추 (rule 2, market growth missing), 미나리 (rule 1, interest evidence partial, low volume) | | |
| `POST /v1/simulations` | BUSINESS_ANALYTICS §5.9 T1 inputs on V02 (P 5,000, C 3,000, Q 1,000, F 200,000) | `formula_version` BS03-0.1; revenue 5,000,000; order 3,000,000; profit 1,800,000; margin 40.0%; ROI 56.3%; break-even 640 (64.0%), as in T1. Also review point P5: the 미나리 KAMIS reference (8,629 KRW/kg, 2026-11) differs by −65.2%; T1 lists no points because it has no item | | |
| LLM key on the recording PC | data `.env` presence check only (do not print the value) | `LLM_API_KEY` and `LLM_MODEL` set with the recorder's own key (D-010); after a change, rebuild the backend | | |
| `POST /v1/research` | curl, body `{"question": "지금 사과 소싱을 검토 중인데, 평년 대비 도매가격이 높은 편이야?"}` (AI01 Q02) | `202`, `data.state` `queued`, a `research_id` | | |
| `GET /v1/research/{id}`: polling | every 1–2 seconds until `completed` or `failed` | `queued` or `running` with growing `trace`, then `completed` | | |
| `/research`: result (Q02) | `result` | `outcome` `answered`; `validated` `true`; `fallback_reason` `null`; tool `get_price_index_recent`; the answer cites the 2026-11 index 91.0 against 100; `limitations` ends with "문서 검색은 아직 지원하지 않아요"; about 5 seconds (4.7 s in exploratory run 3, be #27) | | |
| `/research`: failed state | a separate backend container with an empty `LLM_API_KEY`, never the recording one | `failed`, `error.code` `llm_not_configured`; GET still `200` | | |
| `/research`: AI 해석 (best effort) | `{"mode": "item_interpretation", "item_ids": ["F04"]}` | `completed`, `validated` `true`, all five `interpretation` lists filled; about 15 seconds (14.9 s in run 3). If not stable by 12/18, it moves to 12/23 | | |
| Screen: AI Sourcing (`#/`) | fe main, browser | Briefing from `/v1/briefing` (the recorded example with the `예시 데이터` tag appears only when the API returns 404); empty signal shows the PRD §3 copy; questions go to `/v1/research` when the fe connection lands; until then question sending stays disabled (`AI 소싱 질문은 연결 준비 중이에요.`) and the demonstration uses prototype-v2 with a label | | |
| Screen: Product Intelligence (`#/intel/{id}`) | fe main, browser | KPIs and business charts including the price-index heatmap; seasonality calendar with the MK02 start week (fe #50); evidence table. The sourcing grade section shows the grade from `GET /v1/items/{item_id}/grade` (S–D, or N/A with its reason for 고추) with "명세 승인 전 · 경계 미확정" beside it; the table in the sourcing grade section shows the composite score, the three percentiles, and original values (ANALYTICS §2.7, D8); the screen computes nothing (fe #54) | | |
| Screen: Introduction Simulation | fe main | **미구현** in the React app (`src`); a prototype exists in `prototype-v2` (label it) | | |
| Screen: Candidate Comparison (two items) | fe main, `#/compare` | With fe #54 merged: grade badges only (D8), with "명세 승인 전 · 경계 미확정" once on the sourcing grade row label; the add-candidate list shows no grades. Without it: **미구현** in the React app (`비교 화면을 준비 중이에요.`); a prototype exists in `prototype-v2` (label it) | | |
| Labels | Presentation and screens | Prototype and analytics-only outputs carry a label. Grades carry "명세 승인 전 · 경계 미확정", and the presentation says the grade criteria are still being validated and a grade is not a purchase recommendation (ANALYTICS §2.8). AI Sourcing output carries "AI 응답 · 검증 전"; prototype-v2, if used, carries a prototype label. The summary line is not written by an LLM, so the presentation does not call it AI-generated. Week counts on screen are the API values (7 and 12 weeks as of reference week 2026-12-07), not the document examples (about 6 and 11 weeks) | | |
| Known issues | — | be `/briefing` follow-up (be #25): interest-surge `na` decision, 404 for missing item-level marts, and `meta` sources. No effect on the demo result above | | |

### 3.2 V1 results (2026-12-30 and 2026-12-31)

All 13 checks passed on zip v7. Criteria, full results, and discussion: main issue #172. Seven checks (2, 3, 5, 6, 7, 9, 11) are run again on the final data after the 2027-01-04 refresh (김민지); those results are not in this table yet.

| Item | Value |
| --- | --- |
| Data snapshot | Mart zip v7 (2026-12-29; 15 tables, 4,759 rows), DQ01 `--as-of 2026-12-30` |
| Data checks (김민지) | 2026-12-30 09:13 KST, local, Python 3.13.7, PostgreSQL 17.12; data `9ae3980`, main `801d2d0`, be `4f4ce25`, fe `2aee91f` |
| API and Product Intelligence checks, 10 and 13 (김한승) | 2026-12-31, local, zip v7; API be `ba4360e`; screen fe `2aee91f` on a local backend built before be #43 |
| Candidate Comparison screen check, 10 (김민지) | 2026-12-31, zip v7; be `ba4360e`, fe `2fa161b` |

| # | Check | Pass criterion | Actual result | Result |
| --- | --- | --- | --- | --- |
| 1 | Source inventory | A source file is recorded for all 15 tables; no source missing from the documents | 15/15 tables; 0 undocumented sources | Pass |
| 2 | Collection complete | All 48 `dq01_source_coverage` rows complete; no row-count mismatch in 4,608 정산정보 units and 96 KAMIS units | 48/48 rows; 4,608/4,608 and 96/96 units; 0 mismatches | Pass |
| 3 | Source and collection date | No empty `fetched_at`; `source` empty only in rows with `status = na` | 0 empty `fetched_at` in the 14 tables that have the column (`item` has none); `source` empty in 1 row, the dried red pepper shipping season (`na`) | Pass |
| 4 | Values traced to raw files | 16 sampled values, one per item, match the raw row and its collection date | 16/16 values and 16/16 dates, from 10 tables. The collection dates of two supplier samples (수박, 마늘) and the strawberry shipping season were not traced to the original record | Pass |
| 5 | Freshness | All 112 `dq01_evidence_status` rows `current` | 112/112 | Pass |
| 6 | Coverage | Every row below 100% has the reason `missing_source` | 2 rows below 100%, both `missing_source`; 0 unexplained gaps. MK02 of 무 and 양파 is `not_applicable` (0 expected months) and counted separately | Pass |
| 7 | Row counts | Rows built = rows loaded for all 15 tables | 15/15 | Pass |
| 8 | Units | Only API_SPEC §1 unit codes (`supplier_offer.base_unit` also `개`, the same as `count`); one unit per item and variety | 0 other units; 0 items or varieties with more than one unit | Pass |
| 9 | Zeros and missing values | `na` rows have no indicator value and have `na_reason` and `na_code`; every zero is also zero in the raw data | 0 wrong `na` rows; no zero in prices, volumes, or indicators; the 18 zeros in the BS01 trade-check columns match the raw data | Pass |
| 10 | Dried red pepper | BS01 `na` with `insufficient_coverage`; DQ01 `insufficient`; the screens show `-` or N/A with the reason, not 0 | Mart and `/market` `na` with the reason, growth empty. Product Intelligence: volume and growth `-` with the reason. Candidate Comparison: `-` with the reason in the table, N/A with the reason in the growth bar chart | Pass |
| 11 | Reconciliation | 12-month volume (2025-12 to 2026-11) equals BS01 for all 16 items before rounding, tolerance 0 (floating-point differences below 0.001 kg count as 0) | 16/16, recalculated from 7,555,246 raw rows | Pass |
| 12 | Database constraints | Four kinds of deliberately wrong rows are refused | 4/4 refused | Pass |
| 13 | Disclosure limits | No raw DataLab values in marts, notebook outputs, repositories, or API responses | Marts and the text files of the four repositories (500 of 540 files): 0 raw DataLab values. Repository files: 0 supplier e-mails or business registration numbers (the `supplier` mart holds the e-mails on purpose; it is not committed). 165 API responses: 0 raw DataLab columns, e-mails, or registration numbers; 20 saved reports: 0 supplier e-mails (no result was recorded for DataLab columns or registration numbers in the reports) | Pass |

- **Criteria changed after a trial run:** checks 3, 9, and 11 were reworded on 2026-12-29, before this run, after a trial on zip v4 (2026-12-22) showed that the first wording did not fit the database schema (3 and 9) or needed a rule for floating-point differences (11). The data were not changed.
- **Criteria changed after this run:** the screen wording of check 10 was "N/A with the reason" and became "`-` or N/A with the reason" on 2026-12-31, proposed by 김한승 and agreed by 김민지, because BUSINESS_ANALYTICS §3.6 specifies `-` with the reason. The other criteria did not change after 2026-12-29.
- **Not searched in check 13:** 40 non-text files such as images, Git history, and issue and PR comments. `GET /v1/suppliers/{supplier_id}/email` was left out because it returns one supplier's address on purpose.

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial validation matrix and deployment acceptance checks. Cross-review against main `f2289c8`: MVP acceptance mapping; V1 freshness; PV1 feedback and misreading checks; V9 conditions; schedule and release blockers; dried red pepper label. Pre-PR review against main `963d917`: MVP v0.6; heatmap checks for F3 and F8; F7 signal rules; two-candidate P0 task note. Review in issue #75 (main `897e5b0`): BI04 row; V1 quality report linked to DQ01 and existing checks; F4 off-season gaps (김민지); F9 boundary cases; shipping months matched between F7 and F2 (이선진); F7 without keyword buttons, badges, and boundary notes; three briefing checks in PV1 (지혜인, 김민지). |
| 0.2 | 2026-12-09 | DRAFT | Schedule dates aligned with ROADMAP v0.6 (working days); no scope change. |
| 0.3 | 2026-12-16 | DRAFT | Scope basis MVP v0.8 and 기획안 v5.5 (approved 2026-12-16, #146). F9: the v5.5 simulation outputs (expected profit, return on investment, break-even sales rate, purchase-price variation reference) checked against BUSINESS_ANALYTICS §5.8 and §5.9 T1–T14 and V1–V4. F2: product search screen removed (#82), AC-01 through Product Intelligence and Candidate Comparison, '출하 기간' filter removed. F3: first-demo grade display pending R30; SG01 v1 checks per ANALYTICS v0.3. F7: shipping months matched with `/items` `shipping_season`; rule-based summary line until AI01; upcoming-season current week is the briefing reference week. §3.1 first-demonstration checklist with expected results from the shared Compose on 2026-12-16 (zip v4, be #22, #23, #26). V8 and the first-demo line without the removed discovery screen. Schedule and blockers per ROADMAP v0.8, DA4 (data #75), D-010. V6 and V7 use the AI01 question set in AI_EVALUATION v0.3. Main issue #157: first-demo grade shows a pending notice (R30); AI Sourcing is a limited real flow (analytics only, no RAG, no grade tool, "AI 응답 · 검증 전", prototype-v2 as fallback), replacing "LLM responses are not demonstrated"; recording PC needs its own `LLM_API_KEY`; §3.1 research rows with expected results from exploratory run 3 (be #27). |
| 0.4 | 2026-12-17 | DRAFT | First-demonstration grade display (main issue #157 and fe #54, 2026-12-17; replaces R30's pending notice): F3 and the §3.1 Product Intelligence row expect the API grade with "명세 승인 전 · 경계 미확정" (ANALYTICS v0.5 §2.8); Candidate Comparison row expects grade badges with the label once on the grade row if fe #54 is merged, and no grades in the add-candidate list; Labels row adds the grade label and presentation wording. PR #161 review (이선진): label placement, the grade-section table instead of a tab, agreement in #157 and fe #54. |
| 0.5 | 2026-12-31 | DRAFT | §3.2 V1 results added (main issue #172): 13 of 13 checks passed on zip v7, with the versions used, the criteria reworded after the trial run and after this run, and what was not checked. Seven checks are run again after the 2027-01-04 refresh. |
