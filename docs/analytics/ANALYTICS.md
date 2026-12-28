# Analytics and Sourcing Grade

| Field | Value |
| --- | --- |
| Document | ANALYTICS |
| Version | 0.9 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/analytics/ANALYTICS.md` |
| Last Updated | 2026-12-23 |
| Approved by | Pending |
| Approval Date | Pending |

Baseline: PTS v1.0 §8 and §17, D-005, and [MVP](../planning/MVP.md) v0.6; [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) v0.8. This document holds the common analytical rules shared across workstreams and the Sourcing Grade specification (SG01). Indicator definitions stay with their owners and are linked, not redefined (CLAUDE.md Essential Rule 7, D-008). Approve the grade specification before generating production grades.

## 1. Indicator registry

| Indicator | Defined in | Owner | Status | Grade input |
| --- | --- | --- | --- | --- |
| Public wholesale volume and growth (BS01) | [BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md) §3 | 이선진 | Result table fixed 2026-12-02; dried red pepper `na` (§3.6) | [TBD] |
| Price trend and volatility (BS02) | [BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md) §4 | 이선진 | Result table fixed 2026-12-02; `caution` flag (§4.6); the monthly index is a display of BS02, not a separate indicator (§4.8) | [TBD] |
| Shipping season (BS02) | [BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md) §4.10; rules decided in issue #72 | 이선진 | `bs02_shipping_season.csv` created 2026-12-08 (seven items with a season, 고추 `na`); used by the briefing badges, the briefing [근거 보기] shipping months, and the Discovery '출하 기간' filter | Not a grade input (display only) |
| Consumer interest (MK01) | [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §2 | 지혜인 | Specified; relative interest growth decided 2026-12-07 (§2.1); low-volume `caution` rule decided 2026-12-08 (§2) | [TBD] |
| Seasonality and event interest (MK02) | [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §3 | 지혜인 | Rising start week and typical start week decided 2026-12-08 (§3); seasonal index still open | [TBD] |
| Briefing signals (MK04) | [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §5 | 지혜인 | All four signals specified 2026-12-08 (§5.1–§5.2); evidence gap applies only rule 2 until DQ01 and SG01 are available | Not a grade input |
| Evidence status (DQ01) | DATA_SPEC v0.3 (`fresh-adventure-data/docs/DATA_SPEC.md`) §7 | 김민지 | Draft due 2026-12-11; status `sufficient`, `partial`, or `insufficient` per candidate and indicator; off-season KAMIS gaps are normal missing values | Not a grade input; used to judge the evidence threshold (§2.5). Input to SG01 and MK04 (TEAM_ROLES) |

Common rules for every delivered indicator value:

- As an API value, it carries the item ID (labels from MVP §2.1), value or `null`, unit, status (`available` or `na`) with `na_reason`, the actual observation window and comparison window, coverage where known, source references, and method version (field names in [DATA_CONTRACT](../contracts/DATA_CONTRACT.md) §1). The W2 mart tables carry no unit or method-version column: BE adds units from the DATA_SPEC §5.2 unit table, and the method version comes with the dataset manifest ([Proposed], W3).
- Where item scope differs by indicator, the value carries its scope (for example garlic, BUSINESS_ANALYTICS §3.9).
- Reference-only values are not grade inputs: BS01 trade value (KRW) and the BS02 36-month CV.
- Consumers use delivered values as they are and do not recalculate them (BUSINESS_ANALYTICS §1).

## 2. Sourcing Grade specification (SG01 v0.1, DRAFT)

### 2.1 Definition and scope
SG01 is a **relative sourcing review priority index** for the evaluated candidates within one data snapshot ([PTS](../planning/PTS.md) §8.1). It orders candidates for further review. It is not a purchase recommendation, a profitability or margin prediction, a sales or demand forecast, or a measure of business success. Grades are comparable only within the same cohort and snapshot (PTS §8.3 item 6). No predictive validity is claimed; business outcomes are out of scope (PTS §2.4).

### 2.2 Grade inputs
| Input | Field | What it captures | What it does not capture | Direction |
| --- | --- | --- | --- | --- |
| BS01 public wholesale volume growth | `bs01_market_growth.growth_pct` ([BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md) §3) | Change in public wholesale market volume, recent 12 months vs the previous 12 months | Total market size, online sales, retail demand; item scope follows BUSINESS_ANALYTICS (for example garlic, §3.9) | Higher is preferred |
| BS02 price volatility | `bs02_price_volatility.cv_pct` ([BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md) §4) | Variability of the monthly KAMIS wholesale price index over its window | Price level, purchase cost, margin. A lower CV means the purchase price is easier to anticipate; it does not mean the item is cheaper or more profitable | Lower is preferred (D1) |
| MK01 relative interest growth | `mk01_interest.interest_growth_yoy_rel_pct` ([MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §2.1) | Year-over-year search-interest change relative to the other items (derived indicator) | Sales, conversion, demand volume; NAVER DataLab raw values are never used. Screen label: `지속 관심 (3개월)` (DESIGN (`fresh-adventure-fe/docs/DESIGN.md`) §14.4) | Higher is preferred (D2) |

Not grade inputs: BS01 trade value and BS02 36-month CV (reference only, §1), shipping season, MK02, MK04, DQ01 (eligibility only, §2.5), simulation results, MD assumptions, LLM output (PTS §8.3). No positive-growth or other mandatory threshold is applied to any input in v0.1: low growth alone does not exclude a candidate.

### 2.3 Eligible cohort and normalization
1. **Eligible cohort E:** items of the 16-item set whose three inputs are all available (`status` / `rel_status` = `available`) and pass the DQ01 check in §2.5. Items outside E receive N/A (§2.5) and are not ranked.
2. **Minimum cohort:** if |E| < 5 [Proposed], no grades are issued for the snapshot; every item shows N/A with reason "insufficient cohort".
3. **Percentile rank:** for each input k, order E from least to most preferred (ascending values for BS01 and MK01; descending values for BS02). Let r_k(i) be the average rank of item i in that order (1 = least preferred; tied values share the mean of their ranks). Then
   P_k(i) = 100 × (r_k(i) − 1) / (|E| − 1).
4. **Constant input:** if all values of input k in E are equal, set P_k(i) = 50 for every item and flag the snapshot; the input then does not change the ordering.
5. **Precision:** compute ranks, percentiles, and composite scores exactly (rational arithmetic, or decimal with at least 12 significant digits). Ties and band membership are decided on unrounded values. Round only for display (one decimal place).
6. **Preservation:** every output keeps the original input values, units, periods, and sources next to the percentiles.

### 2.4 Composite score
S(i) = w_1 × P_BS01(i) + w_2 × P_BS02(i) + w_3 × P_MK01(i), with w_1 + w_2 + w_3 = 1.
Baseline weights are equal (1/3 each). This is a neutral starting point, not an empirically validated optimum. Weights are not tuned to produce preferred item rankings; any change follows V4 (§4) and team agreement.

### 2.5 N/A, DQ01 eligibility, and flags
- DQ01 is checked only for the rows that correspond to the three inputs: `bs01`, `bs02`, `mk01_rel` (DATA_SPEC v0.3 (`fresh-adventure-data/docs/DATA_SPEC.md`) §7.1).
- An item receives **N/A with a reason** if any input is `na`; if any of those three DQ01 rows is `insufficient` or `not_applicable`; or if a DQ01 row is missing or its status is unknown. No imputation and no reweighting over the remaining inputs (PTS §8.3 item 4).
- `partial` evidence on an input: the grade is issued with a **partial-evidence flag** naming the input (D7).
- BS02 `caution` and MK01 `rel_caution`: the value is used and a **caution flag** names the input.
- **One flag per input.** DQ01 raises an owner `caution` to `partial` (DATA_SPEC (`fresh-adventure-data/docs/DATA_SPEC.md`) §7.3), so when an input has both DQ01 `partial` and BS02 `caution` / MK01 `rel_caution`, only the partial-evidence flag is shown. Its reason text is the DQ01 `evidence_note`, which also covers inputs whose `partial` has another cause.
- Flags are reported separately and never change S(i).

### 2.6 Grade classification
- **Levels:** S, A, B, C, D, and N/A for items without a grade is the initial plan of PTS §8.2. The backend grade API and the first demonstration (§2.8) use it. The final levels are not decided: they are set with D4 after V4 and the stability criteria in main #159 (김한승, 2026-12-17). The three-level candidate (high, medium, low) of v0.3 is not in the current API.
- **Cutting method, compared in V4:** (a) cohort quantiles of S cut by relative position within E (the average-rank percentile of S(i) in E, with the formula of §2.3 item 3), so they roughly fix the number of items per grade (ties can change the counts); (b) fixed score boundaries on S do not fix counts. Because S averages three percentiles, it clusters around 50 (§2.8: 28.6–64.3), so fixed boundaries can leave S and A empty.
- **Ties** (main #159: proposed by 이선진; agreed by all four members on 2026-12-17: 김한승, 지혜인, 김민지):
  - Ties within one input: average-rank percentile (§2.3 item 3).
  - Ties in the composite score: items with identical S(i) receive the same grade, also at a boundary. Under (a) they share one average-rank percentile, so they fall on the same side of every cut.
  - Ties are decided on unrounded values, never on display-rounded values (§2.3 item 5).
  - The number of items per grade is never forced: ties may make a grade larger or smaller than its share.
- Exact cut points stay [Open] until sensitivity validation (D5). The 80/60/40/20 points in the backend configuration are placeholders.
- A boundary value belongs to the upper grade (80 → S; `x >= bound`, as implemented in be `grade.py`). With |E| = 15 no quantile position falls exactly on a bound (100 × (r − 1) ÷ 14); with 16 items some do (main #159).

### 2.7 Output
Per item: grade or N/A with reason; S(i) and the three percentiles; original values with units, periods, and sources; flags; method version `sg01-v0.1`; snapshot identifier (`fetched_at` of the inputs). Per snapshot: cohort size |E| and, for each input, its direction (`higher_is_preferred` or `lower_is_preferred`). Percentiles are positions within E, not across all 16 items. Reports keep the grade version originally used.

Items with the same S(i) can have different profiles, so screens show the component percentiles in the sourcing grade tab (DESIGN (`fresh-adventure-fe/docs/DESIGN.md`) §14.3, Product Intelligence 4-1) next to the original values, with the input direction, and in the sourcing grade radar (DESIGN §8.6) on that tab and on Candidate Comparison. The radar uses the percentiles only, never the grade or S(i). The component percentiles depend on neither the weights (D3) nor the cut points (D4, D5), so V4 does not affect them. The component percentiles and the radar stay at stage (b), because they show the relative strengths of the individual inputs, not a composite grade (proposed by 김한승; agreed by all four members on 2026-12-23 in main #159, [last agreement](https://github.com/AI-Campus-1st/fresh-adventure/issues/159#issuecomment-7978836046)). **Changed on 2026-12-23 after seeing the V4 result:** in the table agreed on 2026-12-21 (main #159 §6), the component percentiles appeared only under option (a). This replaces the hiding at stage (b) from fe #72 recorded in ANALYTICS 0.8; the screen rule is DESIGN v0.7.14 §2.5 and §8.6 (fe #81) and CHART_INTERFACE v0.11 C6. The candidate comparison table and chips show only the grade badge (D8, changed in fe issue #72 on 2026-12-22), and no badge at option (b) (fe #81).

**Display after V4** (2026-12-23, §4; main #159 §6 option (b)). The backend publishes the input metrics only, and the input metrics of option (b) include the component percentiles (D8): the grade and S(i) are returned as `null` with a short reason, the percentiles stay, and the response shape is unchanged (API_SPEC §3, `display` `inputs_only`). The grade badge, the composite score, and any composite rank are not shown, and nothing on the screens is ordered by S(i). The component percentiles in 4-1 and the Candidate Comparison radar stay, as agreed above. The calculation itself is kept for review.

### 2.8 Dry run (2026-12-10, for method review only)
A dry run on the loaded marts (15 eligible items; dried red pepper N/A because BS01 is `na`) gave composite scores from 28.6 to 64.3, with identical scores at several points. Two items with different profiles reached the same score: one led by wholesale growth, the other by price stability and relative interest despite verified negative growth (garlic, −6.5% in the BS01 result table). This is expected behavior of an additive index, not by itself a method error. Item-level dry-run scores and grades are not published until the specification is approved.

**First-demonstration exception** (2026-12-18; agreed by 이선진, 김민지, and 김한승 in main issue #157 on 2026-12-17 and by 지혜인 in fe #54, where she proposed the display; replaces the pending notice of R30). The demonstration screens and the demonstration recording show the grades, composite scores, and component percentiles returned by the backend grade API (`GET /v1/grades`, `GET /v1/items/{item_id}/grade`; method `sg01-v0.1`, equal weights, cohort quantiles with the placeholder cut points 80/60/40/20 of the backend configuration), checked against an independent calculation by 이선진 (main #159). Conditions:
- The label "명세 승인 전 · 경계 미확정" is always visible with them: beside the grade in Product Intelligence, and once on the sourcing grade row label in Candidate Comparison. Lists that only pick items (for example, adding a candidate) do not show grades.
- The presentation states that the criteria are still being validated and that a grade is not a purchase recommendation.
- The exception covers the screens and the recording only. Item-level scores, percentiles, and grades are still not written in documents, issues, or pull requests.
- Weights (D3), cutting method (D4), and cut points (D5) are still decided from the V4 results after the stability criteria in main #159 are agreed; this exception does not approve the specification.
- After V4 (2026-12-23, §4) the grade API returns no grades or composite scores, so this exception has no grade or score left to show; the component percentiles stay under §2.7.

## 3. Simulation handoff

- **Formulas:** revenue, margin, break-even sales rate, and the reference initial order amount (참고 초도 발주 금액, proposal v5.2), with rounding, fixed-cost treatment, and KAMIS reference-unit conversion, are specified in BUSINESS_ANALYTICS BS03 (이선진; after 2026-12-18).
- **Review-point thresholds** are also set in BS03: break-even sales rate 70%, KAMIS difference ±30%, and checked date within 30 days (이선진, issue #75).
- **Calculation function (SIM):** 이선진 implements it as the single backend implementation in `fresh-adventure-be`; 김한승 reviews it and wires it into the API (TEAM_ROLES v0.11, PROPOSED; under the approved v0.10 the function owner is 김한승).
- **Constraints shared with the grade:** MD-entered inputs only; KAMIS values shown as reference and never auto-filled (PTS §11.2); results are not grade inputs (PTS §8.3 item 7); deterministic, and tested independently of the UI and the LLM (V2).

## 4. Validation and open decisions

- V2: independent worked calculations and missing-data cases. V3: identical inputs and method version reproduce outputs. V4: vary admissible parameters and compare rank and grade movement against stability thresholds agreed before testing.
- V9 (optional, PTS §16.3): a descriptive comparison of grade ordering with a simple frozen baseline. It is not evidence of business outcomes, and the baseline must not reuse grade inputs as ground truth (no circular validation).

V4 sensitivity for SG01 reports, for each scenario versus the baseline: Spearman rank correlation of the item order, rank changes per item, top-3 and top-5 retention, and grade changes under each candidate scheme.
- Input relationships: Spearman rank correlation between the three inputs (exploratory; n ≈ 15).
- Weights: equal (1/3 each); growth-oriented (0.50/0.25/0.25); stability-oriented (0.25/0.50/0.25); interest-oriented (0.25/0.25/0.50).
- Leave-one-input-out: each pair of inputs with equal weights.
- Alternative normalization: min-max scaling within E.
- Caution exclusion: treat cautioned values as N/A.
- Grade boundaries: quantile versus fixed boundaries for the S–D levels; shift each boundary by a small amount. Stability criteria are agreed before the run in main #159.
- The V4 criteria and the outcome rules were agreed by all four members on 2026-12-21 in [main #159](https://github.com/AI-Campus-1st/fresh-adventure/issues/159) ([summary comment](https://github.com/AI-Campus-1st/fresh-adventure/issues/159#issuecomment-7903677176)); the issue body §4–§6 is the record.
- Cohort: exclude items with partial evidence. Report the number of items removed and the rank changes in aggregate only (§2.8; few observations can understate CV), and the fruit/vegetable mix of the remaining items.
- Leave-one-input-out results report the rank changes without MK01 separately.
- The thresholds for a large rank change are agreed before the runs; an item beyond them is discussed by the team before any rule change.

**V4 result** (official run, 2026-12-23; [main #159 comment](https://github.com/AI-Campus-1st/fresh-adventure/issues/159#issuecomment-7976012699)). Aggregates only (§2.8).
- Run: SG01 v0.1 calculation (arithmetic mean of the input percentiles), mart zip v4 (input `fetched_at` 2026-12-02 for BS01 and BS02, 2026-12-07 for MK01), cohort of 15 items.
- Rank criteria (D3): all three weight scenarios fail. Spearman ρ 0.827, 0.785, and 0.722 (growth, stability, interest); items with a large rank change (|Δrank| > 3): 2, 3, and 6 (criterion 0). Top-3 and top-5 retention meet the criteria in all three.
- Grade criteria (D4, 20-point candidate cut points): `quantile` fails in all three scenarios; `fixed` fails in the interest scenario and leaves two of the five levels empty at the baseline.
- Outcome under the agreed rule of main #159 §6: **option (b)**, no grade and no composite score; the input metrics only. The input metrics include the component percentiles (D8): they depend on neither the weights nor the cut points, so V4 does not affect them; the Candidate Comparison radar stays, a change made after seeing the result and agreed by all four members (§2.7) ([follow-up comment](https://github.com/AI-Campus-1st/fresh-adventure/issues/159#issuecomment-7976167426)). The rank and grade criteria were applied as agreed and not changed after the results. Any review of the criteria is a later specification change and does not apply retroactively.
- Alternative aggregations (geometric, harmonic, arithmetic with a floor) were run as exploration only and also fail the rank criteria; they are not part of the decision.

Small-sample results are exploratory. No predictive validity is claimed without business outcome data.

| # | Decision | Status | Confirm with |
| --- | --- | --- | --- |
| D1 | BS02 direction (lower CV preferred) | Agreed (#119, 2026-12-11) | 이선진 |
| D2 | MK01 relative interest as a grade input | Agreed (#119, 2026-12-11) | 지혜인 |
| D3 | Weights | Equal baseline kept for the calculation; V4 rank criteria failed (2026-12-23), so no composite score is published (option (b)) | Team |
| D4 | Number of levels and cutting method | None adopted: neither quantile nor fixed passed V4 (2026-12-23); S–D and N/A stays the PTS §8.2 initial plan, and no grades are published (option (b)) | Team |
| D5 | Exact cut points | Not adopted: the 20-point candidates were not used after V4 (2026-12-23) | Team |
| D6 | Minimum cohort size (5) | Proposed | 김한승 |
| D7 | Include partial-evidence items in E | Agreed: included with one flag per input; compared in V4 (#119, 2026-12-11) | 김민지 |
| D8 | Show component percentiles with the grade | Agreed: sourcing grade tab (4-1) and the candidate comparison radar; comparison table and chips show the badge (#119, 2026-12-11; radar added in fe #72 by all four members, 2026-12-22) | 지혜인 |

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial grade and simulation handoff draft. Cross-review against main `f2289c8`: indicator registry links BUSINESS_ANALYTICS and MARKETING_ANALYTICS instead of redefining; per-indicator scope and reference-only values; BS03 and SIM owners per TEAM_ROLES v0.11; V9 conditions. Pre-PR review against main `963d917`: MVP v0.6; MK01, MK02, MK04 status corrected. Review in issue #75 (main `897e5b0`): DQ01 row and its link to the evidence threshold; common rules follow the DATA_CONTRACT §1 API value (김민지); BS02 shipping-season row; reference initial order amount and BS03 review-point thresholds (이선진); MK01, MK02, MK04 status per MARKETING_ANALYTICS v0.6. PR #78 review: shipping season linked to BUSINESS_ANALYTICS §4.10 (#79); MARKETING_ANALYTICS v0.8. |
| 0.2 | 2026-12-09 | DRAFT | Schedule dates aligned with ROADMAP v0.6 (working days); no scope change. |
| 0.3 | 2026-12-10 | DRAFT | SG01 specification draft v0.1: definition and limits, three inputs and directions, eligible cohort, exact percentile formula, constant-input and minimum-cohort handling, precision, equal-weight baseline, N/A and flag rules limited to the three DQ01 rows, grade schemes compared without forced counts, output, dry-run summary without item-level results, V4 additions, open decisions D1–D8. PR #119 review (2026-12-11): D1, D2, D7, D8 agreed; BS02 meaning clarified; MK01 screen label; one flag per input; quantile boundaries and counts clarified; |E| and input direction in output; percentiles in the evidence tab; V4 reporting for grape, sweet persimmon, and MK01. |
| 0.4 | 2026-12-16 | DRAFT | §2.6 grade levels fixed to S, A, B, C, D and N/A (PTS §8.2); the three-level candidate (high, medium, low) is not used (김한승; main #159). D4 narrowed to the cutting method (quantile or fixed). §4 V4 grade-boundary scenario and partial-evidence cohort reported in aggregate only (§2.8); stability criteria in main #159. |
| 0.5 | 2026-12-17 | DRAFT | §2.8 first-demonstration exception: the 12/18 screens and recording show API grades, composite scores, and percentiles with "명세 승인 전 · 경계 미확정" (beside the grade in Product Intelligence, once on the grade row in Candidate Comparison; no grades in item-pick lists). Agreed in main #157 (이선진, 김민지, 김한승) and fe #54 (지혜인); replaces R30's pending notice. Item-level results stay out of documents; D3–D5 still decided after V4. PR #161 review (이선진): label placement, scope, and agreement record. |
| 0.6 | 2026-12-17 | DRAFT | §2.6 tie rules from main #159 (이선진 proposal; agreed by all four members 2026-12-17): input ties by average-rank percentile, identical composite scores get the same grade, ties decided on unrounded values, counts per grade not forced; quantile position of S(i) uses the §2.3 average-rank percentile. Levels: S–D and N/A is the PTS §8.2 initial plan used by the API and the demo, not a final decision (corrects v0.4 "Levels decided"); D4 open for levels and cutting method. |
| 0.7 | 2026-12-21 | DRAFT | §2.6 a boundary value belongs to the upper grade (80 → S; `x >= bound` in be `grade.py`), as agreed in main #159. §4 links the V4 criteria and outcome rules agreed by all four members on 2026-12-21 (main #159 summary comment). No change to inputs, weights, cut points, or levels; D3–D5 still decided after V4. |
| 0.8 | 2026-12-22 | DRAFT | §2.7 and §4 D8: component percentiles also appear in the sourcing grade radar on Product Intelligence 4-1 and Candidate Comparison (DESIGN v0.7.9 §8.6); the radar uses percentiles only, never the grade or S(i), and is hidden at stage (b) of DESIGN §2.5; the comparison table and chips still show only the grade badge. D8 changed in fe issue #72, agreed by all four members on 2026-12-22. No change to inputs, weights, cut points, or levels. |
| 0.9 | 2026-12-23 | DRAFT | §4 V4 result in aggregate (main #159): rank criteria failed in all three weight scenarios, grade criteria failed for both schemes; option (b) under the agreed §6 rule; criteria applied as agreed and not changed afterwards; D3–D5 status. §2.7 display after V4: input metrics including the component percentiles (D8), no grade or composite score; component percentiles and the radar kept at stage (b), changed on 2026-12-23 after seeing the V4 result (the 2026-12-21 table of main #159 §6 had the percentiles only under option (a)), agreed by all four members on main #159 (DESIGN v0.7.14 §2.5 and §8.6); no grade badge in the comparison table and chips at option (b) (API_SPEC 0.8). §2.8 the first-demonstration exception has no grade or score left to show. |
