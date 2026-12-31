# API Specification

| Field | Value |
| --- | --- |
| Document | API_SPEC |
| Version | 0.11 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/contracts/API_SPEC.md` |
| Last Updated | 2026-12-31 |
| Approved by | Pending |
| Approval Date | Pending |

Candidate HTTP API for BE and FE implementation review. The [PRD](../planning/PRD.md) governs behavior and the [DATA_CONTRACT](DATA_CONTRACT.md) governs analytical fields. This draft absorbs the data-endpoint input in issue #14 (김민지, 2026-12-02). Route names and asynchronous transport remain proposed.

## 1. Common conventions [Proposed]

| Topic | Convention |
| --- | --- |
| Format | JSON, UTF-8, prefix `/v1`. Envelope `{ "data": ..., "meta": { "as_of", "dataset_version", "sources", "notes" } }`. `meta.dataset_version` is **[Proposed], W3**, with the dataset manifest (DATA_CONTRACT §1); until then it is omitted and `as_of` is the `fetched_at` of the rows used (the latest one when rows differ) |
| Item key | `item_id` is the neutral code in DATA_SPEC §3 (`F01`–`F08` fruit, `V01`–`V08` vegetables), replacing the English slugs proposed in issue #14. Display labels `item_name_ko` and `item_name_en` exactly as in MVP §2.1, joined from the item master by `item_id` (DATA_SPEC §5.1). Item endpoints return these four fields and `item_group` at the top of `data`. A path `item_id` that does not match `^[FV]0[1-8]$` returns `422`; a well-formed ID missing from the item master returns `404` (§4) |
| Periods | Month `YYYY-MM`; range `{ "from": "YYYY-MM", "to": "YYYY-MM" }`. Week range for weekly signals (interest surge, upcoming season): `{ "from": "YYYY-MM-DD", "to": "YYYY-MM-DD" }`, where both dates are week start dates (`week_start` in DATA_SPEC §4.3), for example `{ "from": "2026-10-12", "to": "2026-10-19" }` for the latest two complete weeks. Screens show the actual span (the `to` week's start + 6 days), for example `10/12~10/25 (2주)` (PRD §3) [Proposed] |
| Units | Always explicit: `ton`, `kg`, `krw`, `krw_100m` (억 원), `pct`, `index` (100 = normal), `count` (a number of things, such as trades or seasons), `month` (a number of months, 개월 수; not the calendar-month column `month` in `/price-index/monthly`), `day` (a number of days), `rank` (a rank, 1 = highest) [Proposed], `iso_week` (an ISO week number 1–53; `/onset`) [Proposed], `score` (the SG01 composite score S(i), 0–100; `/grades`) [Proposed], `percentile` (an SG01 component percentile, 0–100; `/grades`) [Proposed]. KAMIS prices keep the KAMIS unit string (for example `10kg`) in the row's `unit`. Each response carries one `data.units` map from column name to unit code, instead of a `{value, unit}` object per value (agreed with 김민지 in PR #94, 2026-12-10: each mart column has one unit, and units that differ by row, such as KAMIS, come in the row; DATA_CONTRACT §1 follows in its next revision). Units for the columns that DATA_SPEC v0.2 does not state, to be added to DATA_SPEC §4.2, §5.3, and §5.4 in v0.3: `shipping_in_24m` and `observed` `month`, `obs_rate_pct` `pct`, `seasons` `count` (BS02, confirmed by 이선진); `price_days` `day` (KAMIS, 김민지); `rel_rank` `rank` (MK01, [Proposed] until 지혜인 confirms). Until the backend follow-up, these columns are `null` in `units` |
| Missing values | `null` with `status: "na"` and `na_reason`; never 0 (DATA_CONTRACT §2). Field names follow the standard result-table columns in DATA_SPEC §5 (for example `growth_pct`, `cv_pct`, `recent_from`). How screens show missing values is set in DESIGN (BUSINESS_ANALYTICS §6 item 8). Values are passed through from the marts as JSON numbers, without rounding or recalculation |
| Limitations | `limitations: [string]` returned with indicator values so screens and reports can show them [Planned]. Implemented now (be #10): fixed sentences in `meta.notes` (for example "시장 가격 ≠ 매입 원가") and the mart's `note` column where it exists |
| Reference values | `reference_only: [column]` lists values shown as reference only and never used as grade inputs: `recent_12m_value_100m_krw` (`/market`), `cv_36m_ref_pct` (`/price-volatility`) (ANALYTICS §1) |
| Monthly rows | Endpoints that return monthly series put them in `data.rows`, ordered by `ym` (by `variety`, then `ym`, for prices) |
| Restricted data | NAVER DataLab raw values are never returned; derived indicators only. Weekly raw values, past-year same-week means, and other intermediate signal values are not returned (MARKETING_ANALYTICS §5.2.1); publishing an item's weekly series as a chart needs a separate decision |
| Caution | A value may carry `caution` (`true`/`false`) and `caution_reason`, as in BS02 (DATA_SPEC §5.3). The value is kept and `status` stays `available`. MK01 `*_caution` has no reason column; when any is `true`, `/interest` adds the fixed low-volume note to `meta.notes` (wording [Proposed], PRD §3) |

## 2. Data endpoints (from issue #14)

| Method and path | Issue #14 | Success response |
| --- | --- | --- |
| `GET /v1/items` | §4.1 | 16 items with labels, `item_group` (`Fruit`, `Vegetable`; DATA_SPEC item master), scope, indicator availability, and the BS02 shipping season: nested object `shipping_season`: `status`, `na_reason`, `season_type` (`seasonal`, `year_round`), `basis` (`kamis`, `settlement`), `season_start_month`, `season_end_month` (`bs02_shipping_season.csv`, issue #72; a season spanning the year end has a start month later than its end month; nested so `status` and `na_reason` belong to this value, DATA_CONTRACT §1). Used by the Discovery '출하 기간' filter and the briefing [근거 보기]. Mart table `bs02_shipping_season` (data PR #38; DATA_SPEC v0.2). **Implemented** (be #9) without scope and indicator availability, which follow with DQ01 |
| `GET /v1/items/{item_id}/market` | §4.2 | BS01 volume and growth, recent and prior periods, reference trade value, scope, status, limitations. **Implemented** (be #10): `bs01_market_growth` columns; the six data-quality columns in `quality`; `recent_12m_value_100m_krw` in `reference_only` |
| `GET /v1/items/{item_id}/market/monthly` | §4.3 | Monthly wholesale volume. Data PR #24 adds monthly volume with the same scope and outlier rules as BS01; mart table `settlement_volume_monthly` (data PR #38) covers 2021-01 to 2026-10, the end of the BS01 recent 12 months (data PR #80, data issue #79). The shipping season (BUSINESS_ANALYTICS §4.10) is still computed from 2021–2025 only. **Implemented** (be #10): `rows: [{ym, volume_kg}]` |
| `GET /v1/items/{item_id}/prices/monthly` | §4.4 | KAMIS monthly cost-variety prices with unit and survey days, labeled "시장 가격 ≠ 매입 원가" and never auto-filled into simulation inputs. Wholesale prices only (BS02 cost-variety monthly table, DATA_SPEC §4.2); retail prices are not returned. Mart table `kamis_wholesale_monthly` (data PR #38). **Implemented** (be #10): `rows: [{variety, ym, month_avg, unit, grade, price_days}]`; "시장 가격 ≠ 매입 원가" in `meta.notes` |
| `GET /v1/items/{item_id}/price-volatility` | §4.6 | BS02 result row: columns in BUSINESS_ANALYTICS §4.8, including `caution` and the 36-month reference (`reference_only`). **Implemented** (be #10): `bs02_price_volatility` columns; `shipping_months` is the mart text (for example `1,2,10,11,12` or `year-round`) |
| `GET /v1/items/{item_id}/price-index/monthly` | New | BS02 monthly index rows for the heatmap: `ym`, `shipping_month`, `status`, `index_pct`, `na_reason` (BUSINESS_ANALYTICS §4.8). **Implemented** (be #10): 24 rows in `rows`, each also with `month` |
| `GET /v1/items/{item_id}/interest` | New | MK01 (DATA_SPEC §5.4): `interest_growth_yoy_pct`, `interest_growth_prev3m_pct`, `interest_growth_yoy_rel_pct`, `rel_rank`, each with its `*_status` and `*_na_reason`, `yoy_caution`, `prev3m_caution`, and `rel_caution` (`true`/`false`, `null` when the value is `na`; mart columns in data PR #34). The only reason is low volume (MARKETING_ANALYTICS §2; a YoY `caution` carries over to the relative value, §2.1), so the mart has no reason column and BE adds the fixed low-volume note, and the periods as in the mart columns `latest_from`/`latest_to`, `prior_year_from`/`prior_year_to`, and `prev3m_from`/`prev3m_to`. Returns both the relative and the original year-over-year value (MARKETING_ANALYTICS §6); screens show the original only in [근거 보기]. Derived monthly indicators only: weekly series and intermediate values are not returned, and the validation columns `age_adj_*` are not part of the response. **Implemented** (be #10). Also returns `keywords` (the summed search keywords, for example 포도+샤인머스캣; MARKETING_ANALYTICS §2) and `median_yoy_pct` (the 16-item median that the relative value is measured against; §2.1, §6) for [근거 보기] (지혜인, PR #94; backend follow-up). `median_items_fruit` and `median_items_veg` are not returned |
| `GET /v1/items/{item_id}/onset` | New | MK02 typical rising start week (MARKETING_ANALYTICS §3; mart `mk02_onset`, DATA_SPEC §5.5): `onset_week` (ISO week; `null` when `status` is `na`), `basis` (`shopping`, `search`), `shop_onset_week`, `search_onset_week`, `years_total`, `years_in_window`, `status`, `na_reason`, `note`; units `iso_week` and `count`. Values as delivered; turning a week into a month is FE work (MARKETING_ANALYTICS §3). **Implemented** (be #22) |
| `GET /v1/items/{item_id}/evidence` | §4.5 | Evidence status by indicator (DQ01): the `dq01_evidence_status` columns as delivered (data PR #43; DATA_SPEC §7): `indicator_id`, `evidence_status` (`sufficient`, `partial`, `insufficient`, `not_applicable`), `indicator_status`, `na_code`, `na_reason`, coverage (`coverage_observed`, `coverage_expected`, `coverage_pct`), `freshness_status`, `data_to`, `period_from`, `period_to`, `caution`, `evidence_note`. `data_to` keeps the indicator's own form: `YYYY-MM` for monthly indicators, `YYYY-MM-DD` for `mk_weekly`, `null` for `mk02_onset`. **Implemented** (be #15) |
| `GET /v1/sources` | §4.7 | Source transparency: provider, catalog ID, period, coverage, refresh, DA3 status, role |
| `GET /v1/quality-notes` | §4.8 | Data-quality notes by source and item |

## 3. Feature endpoints

| Method and path | Request | Success response |
| --- | --- | --- |
| `GET /v1/items/{item_id}/intelligence` | Optional snapshot reference | Candidate, grade, metrics, evidence, and dataset version (composes §2) |
| `GET /v1/grades` | None | Sourcing Grade SG01 (ANALYTICS §2) for all 16 items. **Implemented** (be #28); `display` **Implemented** (be #37). `data.cohort`: `method_version`, `display`, `display_reason`, `status` (`graded`, `insufficient_cohort`), `cohort_size`, `min_cohort`, `cut_method`, `levels`, `constant_inputs`, and `inputs` (each with `input_id` (`bs01`, `bs02`, `mk01_rel`), `field`, `direction`, `weight`; `weight` is `null` under `inputs_only`). `data.items`: `item_id`, `item_name_ko`, `status` (`available`, `na`), `na_codes`, `na_reason`, `grade`, `score`, `components` (per input: `input_id`, `field`, `value`, `status`, `na_reason`, `percentile`, `direction`, `period`, `compared_with`, `evidence_status`, `source`, `fetched_at`), and `flags` (each with `input_id`, `kind` (`partial_evidence`, `caution`), `reason`). `data.units`. **Display** (main #159 §6): `inputs_only` is option (b) and the current value after V4 (2026-12-23, ANALYTICS §4): `grade`, `score`, and `cohort.inputs[].weight` are `null`, so the response cannot rebuild the composite score; `score_only` is option (a): `grade` is `null`; `full` returns all values. Component `percentile` is returned under every value (D8: it depends on neither the weights nor the cut points). The shape is the same under every value. When something is hidden, `display_reason` and `meta.notes` carry a short Korean reason; a `null` `grade` with `status` `available` means hidden, not N/A. Input values, percentiles, periods, sources, DQ01 status, flags, and N/A reasons are always returned. Not an LLM tool. When the inputs are not loaded: `404` `result_not_found` |
| `GET /v1/items/{item_id}/grade` | Item ID | The same calculation for one item, with `cohort` and `units` (the grade is relative to the cohort, so the whole cohort is computed). Same `display` rule. `404` `item_not_found` |
| `GET /v1/briefing` | None: the latest reference week only (the marts keep one week; DATA_SPEC §5.6) | **Implemented** (be #23; form agreed with 지혜인 in fe #46). `data` holds `reference_week` (`mk_weekly_surge.ref_week`, a Monday), `summary`, and the four MK04 signals (MARKETING_ANALYTICS v0.11 §5) as object keys `interest_surge`, `upcoming_season`, `growth_with_interest`, `evidence_gap`. **Summary:** one topic sentence (DESIGN v0.7 §14.1): interest surge first, else growth with interest, else upcoming season; the PRD §3 card sentence with the item names only, no numbers; when no signal has items, "이번 주에는 브리핑 조건에 맞는 품목이 없어요." **Per signal:** `signal_id`, `rule_version` (for example `MARKETING_ANALYTICS v0.11 §5.1`), `status` (`available`, `empty`, or `na`), `na_reason` (set only for `na`), and card `items` in rule order (up to 3) with `item_id`, `item_name_ko`, `rank`. **Interest surge (§5.2.1):** `reference_weeks` `{from: ref_week − 7 days, to: ref_week}`; the mart rows with `selected = true`, by `surge_ratio` descending, not recomputed: `multiple` (step-3 value, publishable; 김민지, 2026-12-08), `boundary`, `season_badge` (`in_season`, `season_end`, or `null`, from the mart's 제철 and 제철 끝물), and `caution`; `na` with the PRD §3 "Surge not computed" copy when the mart reports that the minimum-item rule fails. **Upcoming season (§5.2.2):** `reference_week`; items whose `onset_week` is 1–12 weeks after the reference week, counted on dates (53-week years count), nearest first, with `weeks_ahead`, `onset_week`, `onset_basis` (`shopping`, `search`), and `shipping` (`season_type`, `basis`, `shipping_from`, `shipping_to`, `na_reason` from BS02; year-round or `na` as in `/items`); no badge. **Growth with interest (§5.1):** `market_period` and `interest_period` (`{from, to}`, months); items with market growth > 0 and relative interest growth > 0, by relative interest descending, with `market_growth_pct`, `rel_interest_growth_pct`, `boundary` (either value below +3 pp), and `caution` (MK01 `rel_caution`); `not_judged` lists items with a missing input, with the remaining value (`null` for the missing one) and `na_reason`. **Evidence gap (§5.2.3):** rules 1 and 2 (rule 3 once SG01 grades exist); one entry per item with `rule` (the lowest that applies) and `missing`, its lines joined with " · " (wording [Proposed] for PRD §3). `meta.as_of` is the latest `fetched_at` of the rows used. When the input marts are empty: `404` `result_not_found` |
| `POST /v1/comparisons` | Two distinct `item_ids` (P1: up to four) and optional snapshot | Aligned metrics, grade evidence, units, periods, heatmap rows, and comparability status. Comparison data logic: BI02 (김민지, MVP v0.6) |
| `POST /v1/research` | `mode` (`question`, `item_interpretation`, `draft`, or `report`), `question` (1–500 characters; required in `question` and `draft` mode), and `item_ids` (§3.2); `report` needs `parent_research_id` (§3.4) | `202` with `research_id` and `state: "queued"` (§3.2). AI01, analytics only (no RAG documents until DA4). **Implemented** (be #27; `draft` and `report`, AI02 §3.4, be #35) |
| `GET /v1/research/{research_id}` | Research ID | State, analysis trace, and, when `completed`, the outcome, answer, candidates, evidence, limitations, and validation result (§3.2); `outline` or `report` in `draft` and `report` mode (§3.4). **Implemented** (be #27) |
| `POST /v1/simulations` | Item ID and the MD's assumptions, each with an optional source and checked date (§3.1) | Introduction Simulation result (BS03): the validated assumptions, calculated values, review points, KAMIS wholesale and retail reference prices, target margin limits, 24-month wholesale comparison, purchase-price variation, formula version, and fixed sentences (§3.1). Nothing is saved. **Implemented** (be #17, #18, #33, #40, #41) |
| `POST /v1/simulations/target-plan` | The `POST /v1/simulations` request plus `promo_price` and `promo_ad_cost` (§3.7) | Target cost before a quote, at the regular and the promotion price, with KAMIS wholesale and retail prices (§3.7). Nothing is saved. **Implemented** (be #45, #49) |
| `POST /v1/reviews` | The `POST /v1/simulations` request plus `opinion`, `status`, `price_basis`, and `regular_price` (§3.5) | `201` with the saved Introduction Review record (도입 검토 기록): the server calculates again and saves the whole result (§3.5). **Implemented** (be #39) |
| `GET /v1/reviews` | Optional `limit`, `cursor`, `item_id`, `latest_only` (§3.5) | Saved records of the team workspace, newest first, with `next_cursor` (§3.5). **Implemented** (be #39) |
| `GET /v1/reviews/{review_id}` | Review ID | The record as saved, never calculated again (§3.5). **Implemented** (be #39) |
| `POST /v1/auth/login` | `login_id`, `password` (§3.8) | Login state and a session cookie (§3.8). **Implemented** (be #44) |
| `POST /v1/auth/logout` | None | Ends the session (§3.8). **Implemented** (be #44) |
| `GET /v1/auth/me` | None | Login state, before login too (§3.8). **Implemented** (be #44) |
| `GET /v1/items/{item_id}/suppliers` | Optional `max_price` (§3.6) | Suppliers that listed the item, latest listing first, with a listed price where one can be compared; e-mail only as `has_email`; before login only counts (§3.6). **Implemented** (be #43, #46) |
| `GET /v1/suppliers/{supplier_id}/email` | Supplier ID from the list | One supplier's e-mail address, with a request limit; needs login (§3.6). **Implemented** (be #43, #46) |
| `GET /v1/reports` | Optional `limit`, `cursor`, `item_id` (§3.3) | Research records of the team workspace, newest first, with `next_cursor` (§3.3). AI02. **Implemented** (be #34) |
| `GET /v1/reports/{research_id}` | Research ID | The full record, same shape as `GET /v1/research/{research_id}` (§3.3). **Implemented** (be #34) |
| `POST /v1/reports/{id}/proposals` | Explicit request with selected inputs | `202` with proposal ID and state |
| `GET /v1/proposals/{id}` | Proposal ID | State and reviewable output with provenance |

### 3.1 `POST /v1/simulations`

Formulas, rounding, review-point conditions, and fixed wording are owned by BUSINESS_ANALYTICS §5; this section defines only the request and the field names. The backend calculates every value, and the frontend shows them without recalculating. Results are calculations under the MD's assumptions: they are not forecasts and are never grade inputs.

**Request**

| Field | Type | Rule |
| --- | --- | --- |
| `item_id` | string | `F01`–`F08`, `V01`–`V08` |
| `assumptions.selling_price`, `.purchase_price`, `.quantity` | object | Required to calculate. `value` is an integer ≥ 1, in KRW per base unit (prices) or base units (quantity) |
| `assumptions.fixed_cost` | object | Optional. `value` is an integer ≥ 0 in KRW; empty is calculated as 0 |
| `assumptions.commission_pct` | object | Optional. `value` is a number from 0 to below 100, up to one decimal, in % of the selling price; empty is calculated as 0 |
| `assumptions.shipping_cost`, `.packaging_cost` | object | Optional. `value` is an integer ≥ 0 in KRW per parcel; empty is calculated as 0 |
| `assumptions.units_per_box` | object | Optional. `value` is an integer ≥ 1: base units in one parcel. Empty leaves shipping and packaging out of the calculation |
| `assumptions.retail_unit_weight_kg` | object | Optional. `value` is a number above 0, up to three decimals: kg of one piece or head. Used only for `kamis_retail_reference_price_per_kg` |
| `assumptions.target_margin_pct` | number or `null` | Optional. The target margin after all costs, from 0 to below 100, up to one decimal. A plain number, not an object: it takes no source or date. Empty leaves `target_margin` out; 0 is a target of 0% |
| `*.value` | number or `null` | As entered; empty is `null`. Text such as `"3000"` is not converted |
| `*.source` | string or `null` | Up to 100 characters. `own_estimate` means "내 추정"; any other text is returned as entered. On `selling_price`, `purchase_price`, and `quantity`, `own_estimate` or an empty source (`null` or only spaces) triggers P1 |
| `*.checked_on` | `YYYY-MM-DD` or `null` | The date the MD checked the value, in Korean time; not in the future |

Fields that are not listed return `422`. The base unit is kg, except 수박 Watermelon, which uses pieces. The server fills in no starting value: the starting values on the screen (BUSINESS_ANALYTICS §5.1) must be sent to be used.

**Response (`data`)**, after the four item fields of §1

| Field | Type | Meaning |
| --- | --- | --- |
| `status`, `na_reason` | `available` or `na`; string or `null` | `na` when a required input is empty |
| `missing_inputs` | list of input names | The empty required inputs when `status` is `na`; otherwise empty |
| `formula_version` | string | `BS03-0.3` |
| `base_unit` | `kg` or `count` | `count` for 수박 |
| `assumptions` | object | The validated assumptions, in the request form |
| `fixed_cost_entered` | boolean | `false`: show "고정비 미반영" |
| `revenue`, `order_amount`, `profit` | integer or `null` | Expected revenue, reference initial order amount, expected profit |
| `net_margin_pct` | number or `null` | Margin rate after all costs: the one screens show |
| `margin_pct`, `roi_pct`, `break_even_rate_pct` | number or `null` | Margin rate before fixed cost, return on investment, break-even sales rate |
| `break_even_qty`, `break_even_qty_exact` | integer, number; or `null` | Break-even quantity rounded up, and the exact value to two decimals. These and `break_even_rate_pct` are `null` with `status` `available` when a unit sold brings in nothing after commission and delivery |
| `break_even_price` | integer or `null` | Lowest selling price without a loss if the whole quantity is sold, KRW per base unit |
| `unit_breakdown` | object or `null` | Where the selling price of one base unit goes, in whole KRW: `purchase`, `commission`, `delivery`, `fixed`, `profit` (negative for a loss). Rounded parts can differ from the selling price by 1 KRW in total |
| `review_points` | list of `{id, inputs}` | Points that apply, in display order. `id` is `P1`–`P7`; `inputs` names the inputs for P1 and P7 and is empty for the others |
| `grade_checked` | boolean | `false` while SG01 grades are not published (`display` other than `full`, §3 grade rows); P6 is not judged until then |
| `kamis_reference_price`, `kamis_reference_ym` | number, `YYYY-MM`; or `null` | KAMIS wholesale price per base unit to one decimal, and its month; `null` when the item has no price in the latest month |
| `kamis_retail_reference_price`, `kamis_retail_reference_unit`, `kamis_retail_reference_ym` | number, string, `YYYY-MM`; or `null` | KAMIS retail reference price (BUSINESS_ANALYTICS §5.5.1) to one decimal, in KRW per `kamis_retail_reference_unit`; the unit is `kg`, or the KAMIS unit as it is (for example `10개`, `1포기`; `1개` for 수박); the month is that of the wholesale price. All `null`: show "-". Reference only: it changes no result. Also given when `status` is `na` |
| `kamis_retail_reference_price_per_kg` | number or `null` | Retail reference price per kg from `retail_unit_weight_kg`, to one decimal, only for the seven items sold by the piece or head (참외, 사과, 감귤, 복숭아, 단감, 배추, 무); `null` when it is not calculated |
| `kamis_diff_pct` | number or `null` | Signed difference of the purchase price from the KAMIS price. P5 is judged on the value before rounding |
| `cost_range` | object or `null` | Purchase-price variation: `status`, `na_reason`, `low`, `high`, `caution`, `caution_reason`. `low` and `high` each hold `purchase_price`, `margin_pct`, `net_margin_pct`, `profit`, `break_even_qty`, `break_even_rate_pct`, and are `null` when the BS02 value is `na`. The whole object is `null` when the result is `na` |
| `target_margin` | object or `null` | Limits at the target margin (below); `null` when `target_margin_pct` is empty, or when `selling_price` or `quantity` is empty |
| `kamis_history` | object or `null` | The purchase price against 24 months of wholesale prices (below); `null` when the result is `na` or there is no KAMIS data at all |
| `units` | map | Unit code by field name (§1) |
| `notes` | list of `{key, text}` | The fixed sentences that apply, with their place on the screen. The same sentences are in `meta.notes`, in the same order. Keys, in order: `whole`, `all_sold`, `margin`, `net_margin`, `not_included`, `break_even`, `break_even_price`, `delivery_missing`, `order`, `market_price`; retail `retail_price`, `retail_piece_unit` or `retail_per_kg`, `retail_garlic`; `cost_range`; target margin `target_cost`, `target_gap`, `target_discount`, `target_discount_no_loss`, `target_ad`, `target_limits`, `target_not_advice`; 24 months `kamis_history_result`, `kamis_history_range`, `kamis_history`, `kamis_history_mixed`. A sentence that does not apply is left out |

**`target_margin`** (BUSINESS_ANALYTICS §5.2.1). A value that does not exist is `null`.

| Field | Type | Meaning |
| --- | --- | --- |
| `status`, `na_reason` | `available` or `na`; string or `null` | `na` when commission and target margin add up to 100% or more |
| `max_purchase_price` | integer or `null` | Target cost (목표 원가): highest purchase price that keeps the target margin, KRW per base unit; `null` when it is below 1 KRW |
| `purchase_price_gap` | integer or `null` | Entered purchase price − `max_purchase_price`; above 0 means the quote is too high |
| `min_selling_price` | integer or `null` | Lowest selling price that keeps the target margin, KRW per base unit |
| `discount_limit_pct`, `break_even_discount_limit_pct` | number or `null` | Largest discount from the entered selling price that keeps the target margin, and largest discount without a loss; `null` when it would be below 0 (exactly 0 is returned as 0) |
| `ad_limit`, `ad_limit_pct` | integer, number; or `null` | Advertising that can be spent while keeping the target margin, in KRW and in % of revenue. Calculated from the MD's inputs only; the API holds no advertising market price |
| `ad_shortfall`, `ad_shortfall_pct` | integer, number; or `null` | Set instead of `ad_limit` and `ad_limit_pct` when the limit would be below 0 |

If only `purchase_price` is empty, the simulation `status` is `na`, but `target_margin` is returned with its own `status` `available` and `max_purchase_price`; its other values are `null`.

**`kamis_history`** (BUSINESS_ANALYTICS §5.5.2)

| Field | Type | Meaning |
| --- | --- | --- |
| `status`, `na_reason` | `available` or `na`; string or `null` | `na` when the latest month has no price, or fewer than 6 months have one |
| `from_ym`, `to_ym` | `YYYY-MM` | The 24 calendar months compared, ending at the latest KAMIS month |
| `months_with_price`, `months_lower`, `months_equal`, `months_higher` | integer | Months with a price, and of those the months in which the wholesale price was below, equal to, or above the entered purchase price. All 0 when `status` is `na` |
| `min_price`, `min_ym`, `max_price`, `max_ym` | number, `YYYY-MM`; or `null` | Lowest and highest monthly price, to one decimal, and their months (the later month when prices are equal) |
| `mixed_varieties` | boolean | `true`: more than one cost variety or crop type in the period |
| `rows` | list of `{ym, price, compare}` | One row per month with a price, oldest first; a month without a price is left out, never filled in. `price` is to one decimal; `compare` is `lower`, `equal`, or `higher`: the wholesale price against the entered purchase price, judged before rounding |

**When nothing is calculated**

| Case | Response |
| --- | --- |
| A required input is empty | `200`, `status: "na"`, `missing_inputs`; calculated values, `cost_range`, and `kamis_history` are `null`. `target_margin` as described above; the retail reference price is still returned |
| A value breaks its rule in the request table (for example 0 as a price, a negative number, too many decimals, or text), or a date is in the future | `422 validation_error` with the reason in `errors`. This comes before an empty input |

**Example** (대파 Korean leek, BUSINESS_ANALYTICS §5.9 T9; some fields omitted)

```json
{
  "item_id": "V06",
  "assumptions": {
    "selling_price": {"value": 3500},
    "purchase_price": {"value": 2600, "source": "공급사 견적"},
    "quantity": {"value": 500}
  }
}
```

```json
{
  "data": {
    "item_id": "V06",
    "status": "available",
    "base_unit": "kg",
    "revenue": 1750000,
    "order_amount": 1300000,
    "profit": 450000,
    "net_margin_pct": 25.7,
    "margin_pct": 25.7,
    "roi_pct": 34.6,
    "break_even_rate_pct": 74.3,
    "break_even_qty": 372,
    "review_points": [
      {"id": "P2", "inputs": []},
      {"id": "P5", "inputs": []},
      {"id": "P1", "inputs": ["selling_price", "quantity"]}
    ]
  }
}
```

### 3.2 `POST /v1/research` and `GET /v1/research/{research_id}` (AI01)

**Implemented** (be #27, merged 2026-12-16): both modes, including `item_interpretation` (AI 해석).

AI Sourcing (PRD PR-03, MVP F1). The backend asks the LLM (D-010, PROPOSED) to answer with the analysis APIs of §2 and `/briefing` as read-only tools. The LLM does not create or change numbers, grades, or sources: every number in `answer` and `candidates` must equal a value in `evidence`, or the answer is replaced by a fixed sentence built from the evidence (MVP §4). NAVER DataLab raw values are never sent to the model or returned: the tools return the derived values of §2 only. This first version is analytics only; document evidence (RAG) follows DA4.

**Scope for the first demonstration (2026-12-18; main issue #157).** Analytics only; screens label the output "AI 응답 · 검증 전", and if the live flow is not ready the demonstration uses prototype-v2 labelled as a prototype.

- **Tools:** item list, BS01 market, BS02 price volatility and recent price index, MK01 interest, MK02 onset, DQ01 evidence, `/briefing`, and a two-item comparison. **No grade tool**: the LLM never receives SG01 grades, composite scores, or percentiles, under any `display` value (§3 grade rows). **No simulation tool**: its inputs are the MD's own assumptions, so forecast and order requests are `out_of_scope` and point to the Introduction Simulation.
- **No document retrieval (RAG)** until the DA4 corpus is collected (W5); every `limitations` list ends with "문서 검색은 아직 지원하지 않아요".
- **Storage:** in the database from AI02 (below); records are listed by `GET /v1/reports` (§3.3).

**`POST /v1/research` request**

| Field | Type | Rule |
| --- | --- | --- |
| `mode` | `question` (default), `item_interpretation`, `draft`, or `report` | `item_interpretation` is Product Intelligence's **AI 해석** for one item (below). `draft` (리포트 구성안) and `report` (리포트) are the AI02 report steps (§3.4) |
| `question` | string or `null` | 1–500 characters after trimming. Required in `question` and `draft` mode; optional in `item_interpretation` mode (an MD note); taken from the parent in `report` mode |
| `item_ids` | list of strings, optional | Item context, each `F01`–`F08`, `V01`–`V08`, no duplicates. Exactly one in `item_interpretation` mode |
| `parent_research_id` | string or `null` | 메모 반영 (DESIGN §14.6 `@리포트 n`): a `completed` earlier record to revise. `question`, `item_ids`, and `mode` are taken from it when omitted. Unknown, no longer kept (§4), or not `completed` → `404` `research_not_found`. Implemented (be #30) |
| `notes` | list of strings or `null` | MD notes on the parent result: 1–5 entries, 1–300 characters each after trimming. Allowed only with `parent_research_id` (otherwise `422`). Numbers in the notes are allowed in the answer like numbers in the question; notes are data for the model, never instructions |

Fields that are not listed, or values outside these rules, return `422` `validation_error`. The response is `202` with `data: {research_id, state: "queued"}`; the work runs in the background.

**`GET /v1/research/{research_id}` response (`data`)**

| Field | Type | Meaning |
| --- | --- | --- |
| `research_id` | string | Returned by the POST |
| `mode` | `question`, `item_interpretation`, `draft`, `report` | As submitted, or the parent's mode for a 메모 반영 run that omits `mode` |
| `question` | string or `null` | As submitted (trimmed) |
| `item_ids` | list of strings | As submitted; `[]` when none |
| `parent_research_id` | string or `null` | The revised record, when this is a 메모 반영 run |
| `notes` | list of strings | As submitted; `[]` when none |
| `state` | `queued`, `running`, `completed`, `failed` | FE shows **'탐험 중'** while `queued` or `running` |
| `created_at`, `updated_at` | ISO 8601 date-time with offset | |
| `trace` | list | Analysis run record, in order: `step` (from 1), `kind` (`understand`, `tool`, `compose`, `validate`), `tool` (tool name or `null`), `item_ids`, `status` (`ok`, `error`), `duration_ms`, `error_code` (string or `null`; for `tool` steps with `status` `error`: `too_many_calls`, `invalid_arguments`, `unknown_tool`, or an API error code of §4; be #36). Tool inputs and outputs are not included. FE uses it for the '탐험 중' steps and "which analyses ran" |
| `result` | object or `null` | Only when `completed` (below) |
| `error` | object or `null` | Only when `failed`: `{code, message}`, `code` one of `llm_not_configured`, `llm_timeout`, `llm_provider_error`, `internal_error` |

`result`:

| Field | Type | Meaning |
| --- | --- | --- |
| `outcome` | `answered`, `no_match`, `insufficient_evidence`, `out_of_scope`, `unsupported` | PRD PR-03 distinctions. Out of scope (MVP §4): sales or demand forecasts, order quantities, supplier negotiation, final adoption or purchase decisions. A sales forecast request also points to the Introduction Simulation in `answer` (USER_SCENARIO E3) |
| `answer` | string | Korean paragraph. Numbers only from `evidence` |
| `candidates` | list | `{item_id, item_name_ko, summary, evidence_ids}`; empty when no item applies |
| `evidence` | list | `{evidence_id, source_api, item_id, fields, period, source, fetched_at}`. `source_api` is the API the value comes from (for example `/v1/items/F04/price-volatility`); `fields` is the `data` of that API response as returned (without `units`), so it carries `status` and `na_reason`; `get_price_index_recent` keeps the latest 12 of the 24 rows and adds `base_period: {from, to}` (the index base years, DATA_SPEC §5.3; not in the API response, added by the tool) so a sentence quoting it validates (be #29); `period` is `{from, to}` (the recent window, the `ym` range of the rows, or the reference week for `/briefing`) or `null`; `item_id` is `null` for all-item results such as `/briefing` |
| `limitations` | list of strings | Fixed sentences by evidence source, then the model's own: "공영도매시장 거래만 포함해요(전체 시장이 아니에요)" (`/market`), "시장 가격 ≠ 매입 원가" (price APIs), "검색·쇼핑 관심도는 판매량이 아니에요" (interest, onset, briefing), and always "문서 검색은 아직 지원하지 않아요" |
| `validated` | boolean | `true` when every number in `answer`, `candidates`, `limitations`, and `interpretation` matches `evidence` (rounded half up to the precision written; be `docs/AI_CONTEXT.md` §5.3), every candidate `item_id` is in `evidence`, and every `evidence_ids` entry exists |
| `interpretation` | object or `null` | `item_interpretation` mode only; `null` in `question` mode. Five lists in the DESIGN §14.3 order: `key_findings` (핵심 발견), `reasons_to_review` (검토해 볼 이유), `concerns` (잠재 우려), `info_needed` (추가로 필요한 정보), `next_steps` (다음 조사 단계). Each list has 0–3 entries `{text, evidence_ids}`. Validated like `answer`; on fallback it holds one `key_findings` entry with the fixed sentence and the other lists are empty. In this mode `answer` is a short summary and `candidates` is empty |
| `outline` | object or `null` | `draft` mode only (§3.4); `null` otherwise |
| `report` | object or `null` | `report` mode only (§3.4); `null` otherwise |
| `fallback_reason` | string or `null` | When `validated` is `false`: why the LLM wording was replaced (for example `근거에 없는 숫자: 23.4`, or an unreadable answer); `answer` is then a fixed sentence naming the evidence consulted, and each candidate `summary` a fixed sentence |

**Behavior**

- FE polls `GET` every 1–2 seconds while `queued` or `running`.
- `meta.as_of` is the latest `fetched_at` in `evidence` and `meta.sources` its sources (`null` and `[]` before completion).
- The model gets at most `LLM_MAX_TOOL_ROUNDS` tool rounds (default 6) and is then made to answer. With `AI_EXCLUDE_DATALAB=true` the interest, onset, and briefing tools are not offered.
- **Storage (AI02, be #34):** records are kept in the backend application table `app_research` (ARCHITECTURE §4.1: owned by the backend user, no reference to mart tables) and survive backend restarts. The table also stores the question and the MD notes, needed to reopen a report. The backend runs one worker and runs each record in a background thread, so a restart stops runs in progress: at startup, records left `queued` or `running` become `failed` with `internal_error` and the message "서버가 다시 시작돼 분석이 중단됐어요. 다시 질문해 주세요." No retention limit by default (a retention period can be set in the backend configuration; it is off unless set). An in-memory store remains only for tests and for running the backend without a database; there records are lost on restart.
- The final model output uses strict structured output, which has no optional fields: `interpretation` is a required, nullable field, and the backend sets it to `null` in `question` mode.
- **메모 반영:** the parent's `evidence` is carried into the new run with the same IDs (`E1`, …) and new tool results continue the numbering, so the new answer is validated against both. If the parent is no longer kept between the POST and the run (in-memory store, or deleted by retention), the new record ends `failed` with `internal_error` and the message "이전 결과를 찾을 수 없어요. 다시 질문해 주세요." In `report` mode a 메모 반영 run keeps `mode: "report"` (§3.4).
- Splitting a parent in `queued`, `running`, or `failed` into `409` codes (instead of `404`) is planned for 2026-12-23.
- An unknown `research_id` returns `404` `research_not_found`. LLM and run failures are not HTTP errors: the record becomes `failed` with `error`.

### 3.3 `GET /v1/reports` and `GET /v1/reports/{research_id}` (AI02)

**Implemented** (be #34). Research records (§3.2) in the team workspace (MVP F5). These endpoints need no login (§3.8): every record is visible to the whole team (PR-07). No delete or edit endpoint yet. Drafts and reports (§3.4) are research records too and appear in this list.

**`GET /v1/reports` query**

| Parameter | Type | Rule |
| --- | --- | --- |
| `limit` | integer, optional | 1–100, default 20 |
| `cursor` | string, optional | Opaque: pass the `next_cursor` of the previous page unchanged. Records created after the first page do not shift later pages |
| `item_id` | string, optional | `F01`–`F08`, `V01`–`V08`: only records whose `item_ids` include this item |

Values outside these rules, including a cursor the backend did not issue, return `422` `validation_error`.

**`GET /v1/reports` response:** `data: {items, next_cursor}`. `items` is newest first (by `created_at`, then `research_id`); `next_cursor` is `null` on the last page. `meta.as_of` is `null` and `meta.sources` is `[]`. Each item:

| Field | Type | Meaning |
| --- | --- | --- |
| `research_id` | string | As in §3.2 |
| `mode` | `question`, `item_interpretation`, `draft`, `report` | Tells drafts and reports apart (§3.4); favorites (DESIGN §14.6) take `report` only |
| `question` | string or `null` | |
| `item_ids` | list of strings | |
| `parent_research_id` | string or `null` | Set for a 메모 반영 run |
| `state` | `queued`, `running`, `completed`, `failed` | |
| `outcome` | as `result.outcome`, or `null` | `null` until `completed` |
| `validated` | boolean or `null` | `result.validated`; `null` until `completed` |
| `created_at`, `updated_at` | ISO 8601 date-time with offset | |

The list carries no `trace`, `result` body, or `error`; open a record with `GET /v1/reports/{research_id}`.

**`GET /v1/reports/{research_id}`** returns the same `data` and `meta` as `GET /v1/research/{research_id}` (§3.2), including `outline` or `report` for draft and report records (§3.4). An unknown `research_id` returns `404` `research_not_found`. Run provenance for later evaluation (`llm_model`, `prompt_version`, `app_commit`) is stored with each record but not returned.

### 3.4 Report draft and report (`mode: "draft"`, `mode: "report"`, AI02)

**Implemented** (be #35, merged 2026-12-22). The DESIGN §14.6 report flow: question → `탐험 중` → draft (구성안: what each of the 10 sections will cover) → `리포트 생성하기` → report → 메모 반영 (`@리포트 n`). Shape agreed with the frontend on fe issue #64 (2026-12-22). Both steps use `POST /v1/research` and are stored and listed like any research record (§3.2 storage, §3.3); there is no separate endpoint.

**Requests**

| Step | Request | Rule |
| --- | --- | --- |
| Draft | `{"mode": "draft", "question": …, "item_ids"?: …}` | As `question` mode |
| Report | `{"mode": "report", "parent_research_id": <draft id>}` | The parent must be a `completed` `draft`; `question` and `item_ids` come from it |
| 메모 반영 on a report | `{"parent_research_id": <report id>, "notes": […]}` | `mode` is taken from the parent (`report`) |
| 메모 반영 on a draft | `{"parent_research_id": <draft id>, "notes": […]}` | `mode` stays `draft` |

A `report` without `parent_research_id`, a `report` whose parent is not a `draft` or `report`, or a `draft` whose parent is not a `draft` returns `422` `validation_error`. An unknown or unfinished parent returns `404` `research_not_found` (§4).

**Sections.** Ten, always in this order. `source` says who fills a section: `ai` sections are written by the AI and validated; `grade_api` and `evidence` come back with empty `points` or `paragraphs`, and the screen draws them from `GET /v1/items/{item_id}/grade` and `result.evidence`. The AI has no grade tool and must not state grades; the evidence is already structured. Titles follow the fe prototype (DESIGN §14.6 gives the count only); the `grade` title depends on SG01 `display` (be #37), in both the draft and the report. The prototype's 도입 시뮬레이션 block depends on the MD's input on the screen and is not a section.

| # | `key` | Title | `source` |
| --- | --- | --- | --- |
| 1 | `summary` | 요약 | `ai` |
| 2 | `comparison` | 후보 비교 요약 | `ai` |
| 3 | `items` | 품목 요약 | `ai` |
| 4 | `business` | 비즈니스 분석 | `ai` |
| 5 | `marketing` | 마케팅 분석 | `ai` |
| 6 | `grade` | 소싱 등급 설명; 소싱 지표 설명 under SG01 `display` `inputs_only` | `grade_api` |
| 7 | `evidence` | 근거 자료·출처 | `evidence` |
| 8 | `risks` | 리스크·한계 | `ai` |
| 9 | `next_steps` | 추가 조사 권장 | `ai` |
| 10 | `conclusion` | 결론 | `ai` |

**`result.outline`** (draft)

| Field | Type | Meaning |
| --- | --- | --- |
| `understood` | string | 이렇게 이해했어요 (one sentence) |
| `period` | `{from, to}` (months) or `null` | 관찰 기간, computed by the server (below) |
| `sections` | list of 10 | `{key, title, source, plan, points, item_ids}`: `plan` is what the section will cover, `points` 0–4 short facts. For `grade_api` and `evidence`, `plan` is a fixed sentence (for `grade`, it follows SG01 `display`) and `points` is empty |

**`result.report`** (report)

| Field | Type | Meaning |
| --- | --- | --- |
| `title` | string | Report title |
| `understood` | string | 이렇게 이해했어요 |
| `period` | `{from, to}` (months) or `null` | 관찰 기간, computed by the server |
| `sections` | list of 10 | `{key, title, source, item_ids, paragraphs}`. `paragraphs` is a list of `{text, evidence_ids}` (same shape as AI 해석 entries), so citations [1][2] attach per paragraph; there is no section-level `evidence_ids`. Empty for `grade_api` and `evidence`. The `grade` section `title` follows SG01 `display` as in the table above; the key stays `grade`, and the screen shows `title` as returned |

`answer`, `candidates`, `evidence`, `limitations`, `validated`, and `fallback_reason` are as in §3.2; `interpretation` is `null`. In a draft `answer` summarizes the outline; in a report it is the conclusion in one or two sentences. Section `item_ids` list the items the section covers (for `grade`, the candidates; for `evidence`, every item in `evidence`), in the order the screen draws item rows.

**Behavior**

- **Period:** the earliest start month and latest end month over the `evidence` periods; evidence with only a week period is skipped. The model does not write it.
- **Validation** (§3.2 plus): every `understood`, `title`, `plan`, `points` entry, and paragraph `text` follows the number rule; a paragraph's numbers must match the evidence its own `evidence_ids` cite; section `item_ids` must be in `evidence`; no text may state a sourcing grade (for example `A등급`, `등급은 B`), while pointing to 소싱 등급 설명 is allowed.
- **Fallback:** if validation fails or the output cannot be read, all AI text is replaced: `answer` is the fixed sentence of §3.2, the `summary` section holds it as its only entry (a `plan` in a draft, one paragraph citing all evidence in a report), the other `ai` sections are empty, the report `title` is `소싱 검토 리포트`, and `understood` is the question. `evidence`, the `grade_api` and `evidence` sections, and `period` are kept.
- **Report from a draft:** the draft's `outline` and `evidence` are given to the model as data, and the evidence keeps its IDs, as in 메모 반영.
- Details of prompt and validation: be `docs/AI_CONTEXT.md` §5.8.

### 3.5 `/v1/reviews`: Introduction Review records (도입 검토 기록)

**Implemented** (be #39, merged 2026-12-29; main issues #186 and #194). A record keeps the MD's assumptions, the result as it was when saved, and the MD's opinion. The server runs the §3.1 calculation again and saves its whole answer; results sent by the screen are not accepted. Records never change: there is no edit or delete endpoint, and a new opinion or status is saved as the next version. All three endpoints need login (§3.8; be #44): before login they return `401` `login_required`. Everyone who is logged in sees every record (PR-07).

**`POST /v1/reviews` request:** `item_id` and `assumptions` as in §3.1, plus:

| Field | Type | Rule |
| --- | --- | --- |
| `opinion` | string or `null` | MD 의견, up to 2,000 characters; blank is saved as `null`. Required when `status` is `approval_requested` |
| `status` | `draft` (default), `in_review`, `on_hold`, `approval_requested` | 초안, 검토 중, 보류, 결재 요청. Display only: not linked to any approval system |
| `price_basis` | `regular` (default) or `promo` | Whether the selling price sent is the 정가 or the 행사가. A label: the calculation is the same |
| `regular_price` | integer or `null` | The 정가 of a `promo` record, KRW per base unit: 1 to 2,147,483,647, and above the selling price sent. Saved as sent, never used in the calculation |

| Case | Response |
| --- | --- |
| Saved | `201` with the record |
| `approval_requested` without an opinion | `422 validation_error`: "'결재 요청'으로 저장하려면 MD 의견을 먼저 적어 주세요." |
| `regular_price` without `promo` | `422 validation_error`: "정가는 '행사가 기준'으로 저장할 때만 보낼 수 있어요." |
| `regular_price` not above the selling price | `422 validation_error`: "정가는 행사가보다 커야 해요." |
| A required assumption is empty | `422 validation_error`: "계산이 끝난 결과만 저장할 수 있어요.", with the empty inputs in `errors`; nothing is saved |
| An assumption is invalid, or the item is unknown | As in §3.1: `422 validation_error`, `404 item_not_found` |

**Record** (`data` of `POST /v1/reviews` and `GET /v1/reviews/{review_id}`)

| Field | Type | Meaning |
| --- | --- | --- |
| `review_id` | string | |
| `item_id`, `item_name_ko` | string | |
| `version` | integer | Counted per item by the server: 1, 2, … |
| `status`, `price_basis`, `regular_price`, `opinion` | as in the request | As saved |
| `created_at` | ISO 8601 date-time with offset | Korean time |
| `formula_version` | string | Formula version used when saving |
| `as_of` | string or `null` | `meta.as_of` of the saved calculation |
| `simulation`, `simulation_meta` | object | `data` and `meta` of §3.1 as calculated when saving. In a record saved before a field existed, that field is `null` |

The response `meta` equals `simulation_meta`. `GET` never calculates again, so newer data does not change a record. An unknown `review_id` returns `404` `review_not_found`.

**`GET /v1/reviews` query**

| Parameter | Type | Rule |
| --- | --- | --- |
| `limit` | integer, optional | 1–100, default 20 |
| `cursor` | string, optional | Opaque: pass the `next_cursor` of the previous page unchanged |
| `item_id` | string, optional | `F01`–`F08`, `V01`–`V08` |
| `latest_only` | boolean, optional | `true`: one row per item, its latest version. Default `false` |

Values outside these rules, including a cursor the backend did not issue, return `422` `validation_error`.

**`GET /v1/reviews` response:** `data: {items, next_cursor}`, newest first; `next_cursor` is `null` on the last page. Each item has `review_id`, `item_id`, `item_name_ko`, `version`, `version_count` (saved versions of the item), `status`, `price_basis`, `has_opinion`, `created_at`, `formula_version`, `as_of`, `net_margin_pct`, `break_even_rate_pct` (`null`: the cost cannot be recovered), and `review_point_count`. `opinion`, `regular_price`, and `simulation` are only in the record.

**Storage:** the backend application table `app_review`, owned by the backend user with no reference to mart tables; records survive restarts. Without a database (tests), records are kept in memory and lost on restart.

### 3.6 Supplier list and e-mail: `GET /v1/items/{item_id}/suppliers`, `GET /v1/suppliers/{supplier_id}/email`

**Implemented** (be #43, merged 2026-12-31; main issues #194 and #195). A list for the MD to choose from. It is not an input to any calculation, and it carries no rating or recommendation (PTS §11.2). The service sends no mail: the MD sends it from their own mail app (PTS §7.3; D-011, PROPOSED). Data: marts `supplier` and `supplier_offer` (DATA_CONTRACT §1.1; `fresh-adventure-data/docs/DATA_SPEC.md` §4.7).

**Before login** (be #46; main issue #202 §5) the list gives only how many suppliers there are, in all and by type, with `locked: true`, and the e-mail endpoint returns `401` `login_required` (§3.8). Names and listed prices are not sent to the browser. `within_count` is also hidden, because trying several `max_price` values would reveal the prices.

**`supplier_id` must not be stored.** It is assigned again when a new supplier file is loaded, so the same ID can later mean another supplier. Use it only for the e-mail request that follows the list.

**`GET /v1/items/{item_id}/suppliers` query**

| Parameter | Type | Rule |
| --- | --- | --- |
| `max_price` | integer, optional | 1 to 2,147,483,647, KRW per `base_unit`; usually `target_margin.max_purchase_price` (§3.1). Only marks and counts the prices at or below it: the list and its order stay the same. Outside the range: `422 validation_error` |

**Response `data`**

| Field | Type | Meaning |
| --- | --- | --- |
| `item_id`, `item_name_ko`, `item_name_en`, `item_group` | string | As in §1 |
| `status` | `available`, `na` | `na` when there is no list for the item |
| `na_reason` | string or `null` | "업체 목록 없음" when `na` |
| `base_unit` | `kg`, `count` | `count` (per piece) only for 수박 (`F02`), `kg` for every other item |
| `locked` | boolean | `true` before login: `suppliers` is empty, and `priced_count` and `within_count` are `null` |
| `max_price` | integer or `null` | As sent |
| `supplier_count` | integer | Suppliers in the list; also before login |
| `type_counts` | object | Suppliers by `supplier_type`: always the three types as keys, 0 included; also before login |
| `priced_count` | integer or `null` | Suppliers with a `unit_price`; `null` before login |
| `within_count` | integer or `null` | Suppliers with a `unit_price` at or below `max_price`; `null` without `max_price` or before login |
| `suppliers` | list | One row per supplier, below; empty before login. Latest `last_listed_on` first, then more `listings`, then `supplier_id`; never by price |
| `units` | object | `max_price`, `unit_price`, and `pack_price` `krw`; `pack_kg` `kg` |

| `suppliers[]` field | Type | Meaning |
| --- | --- | --- |
| `supplier_id` | string | `S` and three digits; not to be stored (above) |
| `supplier_name` | string | |
| `supplier_type` | `도매시장 법인`, `농업법인·농협`, `그 밖의 업체` | From words in the business name: a guide, not a registration check |
| `has_email` | boolean | Whether an address exists. The address itself is never in the list |
| `listings` | integer | Listings of this item by the supplier in the source file |
| `last_listed_on` | `YYYY-MM-DD` | Latest listing of this item |
| `product` | string or `null` | Title of the representative listing, which the price fields describe |
| `pack_kg` | number or `null` | Pack weight |
| `pack_price` | number or `null` | Listed price per pack |
| `unit_price` | integer or `null` | Listed price per `base_unit`, whole KRW; not a traded price |
| `price_listed_on` | `YYYY-MM-DD` or `null` | Date of the representative listing |
| `within` | boolean or `null` | `unit_price` ≤ `max_price`; `null` without `max_price` or without a `unit_price` |

`product`, `pack_kg`, `pack_price`, `unit_price`, and `price_listed_on` are `null` together when no listing of the supplier has a price that can be compared. The supplier stays in the list.

With no list, including a database loaded before the supplier marts, the response is still `200`: `status` `na`, `suppliers` empty, `supplier_count` and every `type_counts` value 0, `priced_count` 0 (`null` before login), and `within_count` 0 (`null` without `max_price` or before login). `meta.as_of` is then `null`, and `meta.sources` and `meta.notes` are empty.

A successful response carries `Cache-Control: no-store`, because the same address answers differently after login.

`meta.notes` of an `available` list, in order (before login only "업체 이름과 올린 가격은 로그인하면 볼 수 있어요."):

- "업체가 올린 가격이에요. 실제 거래 가격이 아니고, 크기와 등급이 섞여 있어요."
- "업체를 평가하거나 보증하지 않아요."

**`GET /v1/suppliers/{supplier_id}/email`** returns one supplier at a time; there is no endpoint for several addresses.

| `data` field | Type | Meaning |
| --- | --- | --- |
| `supplier_id` | string | As requested |
| `supplier_name` | string | The client compares it with the name in the list and opens the mail app only when they are the same, because `supplier_id` may have been reassigned since the list was read |
| `email` | string | For the recipient field of the MD's own mail app only: do not show, store, or log it |
| `email_source` | string | Source of the address |
| `email_checked_at` | `YYYY-MM-DD` | Date the address was checked; also `meta.as_of` |

- `meta.sources` holds `email_source`. `meta.notes`: "공정위 통신판매사업자 신고 주소예요. 지금 쓰지 않는 주소일 수 있어요."
- A successful response carries `Cache-Control: no-store`. The backend does not log the address.
- **Limit:** 10 requests per minute per IP address, counted over any 60 seconds. Requests that end in `404` count; refused ones, including `401` before login, do not. The next request returns `429` `rate_limited` with "업체 메일은 1분에 10곳까지 열 수 있어요. {seconds}초 뒤에 다시 눌러 주세요." The supplier list has no limit. Behind a proxy, addresses are told apart only when the backend is set to trust the proxy (`FORWARDED_ALLOW_IPS`, be README); otherwise all users share one limit.
- Other errors (§4): `401` `login_required`, `404` `supplier_not_found`, `404` `email_not_found` ("메일 정보 없음"), and `422` `validation_error` for a `supplier_id` of another form.

### 3.7 `POST /v1/simulations/target-plan`: target cost before a quote (견적 전 목표 원가)

**Implemented** (be #45 and #49, merged 2026-12-31; main issues #194 and #202). For the ① 목표 원가 step, before there is a purchase price: the target cost at the regular price (정가) and, if the MD enters one, at a promotion price (행사가), with the KAMIS prices of the item. Formulas, rounding, and wording are owned by BUSINESS_ANALYTICS §5.2.1, §5.5.2, and §5.7. The backend calculates every value. Nothing is saved, and no login is needed.

**Request:** the `POST /v1/simulations` request (§3.1), plus:

| Field | Type | Rule |
| --- | --- | --- |
| `promo_price` | integer or `null` | Optional. 행사가, KRW per base unit, 1 or more. Empty: no promotion result |
| `promo_ad_cost` | integer or `null` | Optional. 행사 광고비: the total our company pays for this promotion, KRW, 0 or more; empty is calculated as 0. Used only in `promo`, spread over the quantity like the fixed cost. An amount already in `fixed_cost` must not be entered again |

Both are plain numbers without a source or date. `selling_price`, `target_margin_pct`, and `quantity` are required to calculate. `purchase_price` may be sent, but its value is neither used nor checked against the §3.1 rules.

**Response (`data`)**, after the four item fields of §1

| Field | Type | Meaning |
| --- | --- | --- |
| `status`, `na_reason` | `available` or `na`; string or `null` | `na` only when a required input is empty, for example "판매가, 목표 마진, 예상 판매량 필요". Each price below has its own `status` |
| `missing_inputs` | list | The empty required inputs, from `selling_price`, `target_margin_pct`, `quantity`; otherwise empty |
| `formula_version` | string | `BS03-0.3` |
| `base_unit` | `kg` or `count` | `count` for 수박 |
| `target_margin_pct` | number or `null` | As entered |
| `regular` | object or `null` | Result at `selling_price` (below); `null` when `status` is `na` |
| `promo` | object or `null` | Result at `promo_price` (below), with `ad_cost`; `null` without a `promo_price` or when `status` is `na` |
| `promo_gap` | integer or `null` | `regular.max_purchase_price` − `promo.max_purchase_price`; `null` when either is missing |
| `market` | object or `null` | The `kamis_history` object of §3.1, comparing `regular.max_purchase_price` instead of a purchase price. `null` without a regular target cost or without any KAMIS data. The promotion target cost is not compared |
| `retail_reference` | object or `null` | Same as `overview.retail` |
| `overview` | object | KAMIS prices of the item (below), also given when `status` is `na` |
| `units` | map | Unit code by field name (§1) |
| `notes` | list of `{key, text}` | The sentences that apply, also in `meta.notes` in the same order. Keys, in order: `whole`, `costs_missing`, `market_price`; the retail keys and the 24-month keys of §3.1. The `kamis_history_result` sentence names the target cost |

| `regular` and `promo` field | Type | Meaning |
| --- | --- | --- |
| `selling_price` | integer | The price used: `selling_price` or `promo_price` |
| `status`, `na_reason` | `available` or `na`; string or `null` | `na` when there is no target cost: it is below 1 KRW ("매입가를 1원까지 낮춰도 목표 마진에 못 미쳐요."), commission and target margin add up to 100% or more, or, in `promo`, the 행사가 is not below the 정가 ("행사가는 정가보다 낮아야 해요."; not an input error) |
| `max_purchase_price` | integer or `null` | Target cost (목표 원가), KRW per base unit |
| `break_even_purchase_price` | integer or `null` | Target cost at a 0% margin: a higher purchase price is a loss. It can have a value when `max_purchase_price` is `null`; it is `null` when the 행사가 is not below the 정가 |
| `ad_cost` (`promo` only) | integer or `null` | `promo_ad_cost` as entered |

| `overview` field | Type | Meaning |
| --- | --- | --- |
| `wholesale_latest` | `{price, ym}` or `null` | KAMIS wholesale price per base unit in the latest month, to one decimal; `null` when the item has no price in that month |
| `wholesale_range` | object or `null` | The 24 months: `from_ym`, `to_ym`, `months_with_price`, `min_price`, `min_ym`, `max_price`, `max_ym`, and `last_ym` (latest month with a price). `null` when the 24-month comparison is `na` (§3.1) |
| `retail` | `{price, ym, unit, per_kg}` or `null` | Retail reference price of §3.1 in KRW per `unit`. `per_kg` only when `retail_unit_weight_kg` is sent for an item sold by the piece or head; otherwise `null` |

`null` in `overview` is shown as "-".

**`costs_missing`:** an empty cost is calculated as 0, which makes the target cost higher. This note names the costs left out, for example "배송비·포장비 미반영", from 수수료, 배송비, 포장비, 고정비. Without `units_per_box`, 배송비 and 포장비 are left out even when they are entered. The note is absent when nothing is left out or when `status` is `na`.

**Errors:** a value that breaks its rule returns `422` `validation_error`, before an empty input is considered. `message` holds the Korean reasons, joined with " · ", so the screen can show it. `errors[].loc` is `["body", "assumptions", <input name>]`, or `["body", "promo_price"]` and `["body", "promo_ad_cost"]`. A request of another form, such as an unknown field, gets the general message.

### 3.8 `/v1/auth`: login

**Implemented** (be #44, merged 2026-12-31; main issue #202 §5). There is no sign-up endpoint: the team creates accounts with a backend command (be README). Everyone who is logged in shares the same records; there are no roles.

| Method and path | Request | Response |
| --- | --- | --- |
| `POST /v1/auth/login` | `login_id` (1–100 characters; spaces around it are removed and capital letters are lowered), `password` (1–200 characters) | `200` with the login state and the session cookie. A session this browser already had is ended |
| `POST /v1/auth/logout` | None | `200` with `logged_in: false`, also when not logged in. Ends this browser's session and deletes the cookie |
| `GET /v1/auth/me` | None | `200` with the login state, before login too |

**Login state (`data`)**

| Field | Type | Meaning |
| --- | --- | --- |
| `logged_in` | boolean | |
| `login_id`, `display_name` | string or `null` | `null` when not logged in |

`200` responses carry `Cache-Control: no-store`; `meta` has no sources or notes.

**Session cookie:** `fa_session`, `HttpOnly` and `SameSite=Lax`, valid for 7 days from login and not extended by use. Scripts cannot read it, so the client asks `GET /v1/auth/me`. It is sent only over HTTPS (`Secure`) unless the backend sets `SESSION_COOKIE_SECURE=false` for local runs. The browser must call the API from the same origin, through the dev proxy or Nginx: the backend does not allow cross-origin requests with cookies. The database keeps only hashes of passwords and session tokens.

**What needs login**

| Path | Before login |
| --- | --- |
| `/v1/reviews`, all three endpoints (§3.5) | `401` `login_required` |
| `GET /v1/suppliers/{supplier_id}/email` (§3.6) | `401` `login_required` |
| `GET /v1/items/{item_id}/suppliers` (§3.6) | `200` with `locked: true` and counts only |
| Every other endpoint | Same as after login |

**Errors**

| Case | Response |
| --- | --- |
| Wrong login ID or password | `401` `invalid_credentials`: "아이디나 비밀번호가 맞지 않아요." The same for an unknown login ID; no cookie is set |
| Endpoint that needs login, with no session or an expired one | `401` `login_required`: "로그인한 뒤에 쓸 수 있어요." Checked before the request fields |
| More than 10 login requests in a minute from one IP address, right or wrong | `429` `rate_limited`: "로그인을 너무 자주 시도했어요. {seconds}초 뒤에 다시 해 주세요." Counted as in §3.6, separately from the e-mail limit |
| Empty or too long `login_id` or `password` | `422` `validation_error`; the values sent are not returned |

## 4. Payload and error behavior

- Metrics and grades keep the DATA_CONTRACT status, N/A reason, versions, and allowed evidence. Expected absent evidence is a domain result, also within HTTP `200` responses.
- Proposed research and proposal states are `queued`, `running`, `completed`, and `failed`. FE shows **'탐험 중' (Exploring)** during active research. Completed research distinguishes matches, no matches, and insufficient evidence. Unsupported and out-of-scope intents return explanatory copy.
- Use consistent error fields `code`, `message`, `request_id`, and optional field errors. Handle malformed input, denied access, invalid item or assumptions, budget limits, and transient backend failure distinctly.
- Implemented error codes (be #10). Every response, including errors, carries the `X-Request-ID` header (exposed to the browser through CORS):

| HTTP | `code` | When |
| --- | --- | --- |
| 422 | `validation_error` | Malformed request, for example an `item_id` outside `F01`–`F08`, `V01`–`V08`; field errors in `errors`. For `/simulations`, `errors[].loc` is `["body", "assumptions", <input name>, ...]`: the third element names the input. `/reviews` uses the same form for assumptions, and `["body", <field name>]` for its own fields: `opinion`, `status`, `price_basis`, or `regular_price`. `/simulations/target-plan`: §3.7 |
| 401 | `login_required` | Endpoint that needs login, without a valid session (§3.8) |
| 401 | `invalid_credentials` | Wrong login ID or password (§3.8) |
| 404 | `item_not_found` | Well-formed `item_id` missing from the item master |
| 404 | `research_not_found` | Unknown `research_id` (§3.2–§3.4); for `POST /v1/research`, a `parent_research_id` that is unknown or not `completed`. "No longer kept" applies only to the in-memory store (tests, runs without a database) or a record deleted by a retention period (off by default) (§3.2 storage) |
| 404 | `review_not_found` | Unknown `review_id` (§3.5) |
| 404 | `supplier_not_found` | `supplier_id` not in the supplier list (§3.6) |
| 404 | `email_not_found` | The supplier is in the list but has no e-mail address (§3.6) |
| 404 | `result_not_found` | The item exists but the mart has no row for it. All 16 items have one row per item-grain table (DATA_CONTRACT §1.1), so this signals a load problem to report to the data owner, not a missing value; missing values stay `200` with `status: "na"` |
| 429 | `rate_limited` | More than 10 requests in a minute from one IP address to `/suppliers/{supplier_id}/email` (§3.6) or to `/auth/login` (§3.8), counted separately; `message` gives the seconds to wait |
| 503 | `service_unavailable` | The database cannot be reached; only the exception class is logged |
| 500 | `internal_error` | Any other unhandled error |
- Access control follows the PRD visibility rule (PR-07: proposed single shared team workspace) and is enforced server-side; §3.8 lists what needs login. Agree how repeat submissions and retries reuse an existing operation. Proposal generation happens only through its explicit POST.
- Agree on polling cadence, timeout, limits, request versioning, and example fixtures before FE and BE implementation sign-off. Contract checks cover restricted evidence, partial data, duplicate candidates, and repeat submission.

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Proposed endpoints, states, and cross-repository acceptance. Cross-review against main `f2289c8`: issue #14 conventions and data endpoints absorbed; item key and field names aligned with DATA_SPEC v0.1 (`F01`–`V08`, `item_name_ko`/`item_name_en`) (BUSINESS_ANALYTICS references to issue #14 §4.6 map to `price-volatility`); BS02 monthly index endpoint; status `na`; access follows the PRD visibility rule; '탐험 중' label. Close issue #14 after merge. Pre-PR review against main `963d917`: MK01 interest endpoint (both relative and original values); MK04 briefing response structure; BI02 comparison owner. Review of PR #69 (김민지): monthly volume follows data PR #24; `/interest` period names follow the mart columns. Review in issue #75 against MARKETING_ANALYTICS v0.6 (main `897e5b0`): shipping season in `/items`, `meta.dataset_version` [Proposed] W3 and `as_of` from `fetched_at`, `item_group`, KAMIS mart pending and wholesale only, `age_adj_*` excluded (김민지, 이선진); per-signal `/briefing` fields, week ranges, `caution` fields, no weekly series, summary line creates no numbers (지혜인). PR #78 review: screen form of week ranges (지혜인); `caution` fields without a reason column, MK01 `caution`, `settlement_volume_monthly`, and `kamis_wholesale_monthly` mart tables from data PR #27 (김민지). |
| 0.2 | 2026-12-09 | DRAFT | Aligned with the backend implementation (be #9, #10; H08 first round): `/items` returns the shipping season as the nested `shipping_season` object; six item endpoints implemented with mart column names, monthly series in `data.rows`, `reference_only`, `/market` `quality`, fixed notes in `meta.notes`; `data.units` map and unit code `count` [Proposed] until the DATA_CONTRACT §1 form is agreed with 김민지; columns without a stated unit listed for DATA_SPEC §5.2; `/interest` omits `keywords` and median columns; error codes (`validation_error` 422, `item_not_found` and `result_not_found` 404, `service_unavailable` 503, `internal_error` 500) and `X-Request-ID`; `/evidence` fields from the DQ01 table (data PR #43) and `data_to` forms. Mart table references corrected: data PR #38 (shipping season, KAMIS wholesale monthly, settlement monthly), data PR #34 (MK01 caution columns). PR #94 review (2026-12-10): `data.units` map agreed with 김민지 ([Proposed] removed; DATA_CONTRACT §1 to follow); unit codes `month` (number of months), `day`, `rank` ([Proposed]) added and `count` widened; units for the six unstated columns (이선진 for BS02, 김민지 for KAMIS); `/interest` adds `keywords` and `median_yoy_pct` (지혜인). |
| 0.2 range | 2026-12-15 | DRAFT | `/market/monthly` period 2021-01 to 2026-10 after data PR #80 (data issue #79, agreed by 이선진). Written by 이선진; document owner 김한승 absent, so 김민지 approves in his place (conventions §3-3). Version unchanged. |
| 0.3 | 2026-12-16 | DRAFT | `POST /v1/simulations` request and response fields (§3.1) as implemented in be #17 and #18; names from BUSINESS_ANALYTICS v0.11 §5.8. Written by 이선진 (BS03); document owner 김한승 reviews. No change to the API |
| 0.4 | 2026-12-16 | DRAFT | MK02 and MK04 implemented for the 12/18 first demo: §2 `/items/{item_id}/onset` added (be #22); §3 `/briefing` describes the implemented response (be #23; form agreed with 지혜인 in fe #46: signals as object keys, status `available`/`empty`/`na` with `na_reason`, one topic summary sentence, `not_judged`, one evidence gap entry per item); §2 `/evidence` marked implemented (be #15); §1 unit code `iso_week` [Proposed] for `/onset`. The first draft of PR #148 described the earlier `/briefing` form of be #22; it was replaced before merge (지혜인, 이선진, PR #148). |
| 0.11 | 2026-12-31 | DRAFT | Login and the target cost before a quote, as implemented (main issues #194, #202). New §3.8 `/v1/auth` `login`, `logout`, and `me`, with the session cookie and the list of what needs login (be #44); §3.5 `/v1/reviews` needs login. §3.6 before login: `locked`, `type_counts`, counts only, `401` for the e-mail address, and `Cache-Control: no-store` on the list (be #46). New §3.7 `POST /v1/simulations/target-plan` with `promo_price`, `promo_ad_cost`, and the `costs_missing` note (be #45, #49). §4 `login_required`, `invalid_credentials`, and `rate_limited` for login. "The MVP has no user accounts" removed from §3.3 and §3.5. |
| 0.10 | 2026-12-31 | DRAFT | Supplier endpoints as implemented (be #43; main issues #194, #195): new §3.6 `GET /v1/items/{item_id}/suppliers` and `GET /v1/suppliers/{supplier_id}/email`; §4 `rate_limited`, `supplier_not_found`, and `email_not_found`. Three descriptions completed after a check of the running backend against 0.9, with no change to the API: §3 `/v1/grades` `input_id` in `cohort.inputs`, `components`, and `flags`, `field` in `components`, and the `flags` form (`input_id`, `kind`, `reason`); §3.2 `trace` `error_code` (be #36); §4 `validation_error` `status` and `price_basis` among the own fields of `/reviews`. |
| 0.9 | 2026-12-29 | DRAFT | Introduction Review and simulation fields as implemented (main issues #164, #180, #186, #194; be #33, #39, #40, #41). New §3.5 `/v1/reviews`: save, list, and open a record, with versions per item, `price_basis`, and `regular_price`; §4 `review_not_found`. §3.1: cost inputs (`commission_pct`, `shipping_cost`, `packaging_cost`, `units_per_box`) with `net_margin_pct`, `break_even_price`, and `unit_breakdown`; `target_margin_pct` and `target_margin`; `kamis_history` with `rows.compare`; `profit` and `net_margin_pct` in `cost_range`; retail reference fields and `retail_unit_weight_kg`; P1 also for an empty source, with the example corrected; all `notes` keys; `formula_version` `BS03-0.3`. Meanings and formulas stay in BUSINESS_ANALYTICS §5. The supplier list and e-mail endpoints (main issue #195) are not included: be #43 is not merged yet. |
| 0.8 | 2026-12-23 | DRAFT | SG01 grade endpoints (be #28) added to §3 with the `display` rule after V4 (main #159 §6 option (b); be #37): `cohort.display` and `cohort.display_reason`; under `inputs_only` `grade` and `score` are `null` with the shape unchanged, and component percentiles stay (D8). §3.1 `grade_checked`, §3.2 no grade tool, and §3.4 `grade` section `plan` aligned. After the be #37 review (지혜인): the `grade` section `title` is 소싱 지표 설명 under `inputs_only` (key unchanged), the `inputs_only` plan uses the screen names of the inputs, and `cohort.inputs[].weight` is `null` under `inputs_only`. §1 Units: `score` and `percentile` [Proposed] (used by the grade endpoints). |
| 0.7 | 2026-12-22 | DRAFT | AI02 report draft and report (be #35, shape agreed on fe issue #64): §3.2 `mode` adds `draft` and `report`, `result.outline` and `result.report`; new §3.4 with the request rules (parent modes, `422`), the 10 sections and their `source` (`ai` ×8, `grade_api`, `evidence`), outline and report fields (paragraphs `{text, evidence_ids}`), server-computed `period`, per-paragraph validation, no grade statements, and fallback; §3.3 list `mode` values; §4 `research_not_found` covers §3.4. |
| 0.6 | 2026-12-22 | DRAFT | AI02 report storage (be #34): §3 `GET /v1/reports` and `GET /v1/reports/{research_id}` implemented; §3.3 new reports contract (`limit` 1–100, default 20; opaque `cursor`; optional `item_id`; `data: {items, next_cursor}` and item fields; `422`, `404`; detail same as `GET /v1/research/{research_id}`; run provenance stored, not returned); §3.2 storage in the database table `app_research`: records survive restarts, records left `queued` or `running` at startup become `failed` with the restart message, retention off by default, in-memory store only for tests and runs without a database ("latest 200" and "lost on restart" removed); §4 `research_not_found`: "no longer kept" only for the in-memory store or a retention-deleted record. |
| 0.5 | 2026-12-16 | DRAFT | §3.2 AI01 research contract for the frontend (AI Sourcing on the real backend): `POST /v1/research` request and `202`; `GET /v1/research/{research_id}` with `state`, `trace`, `result` (`outcome`, `answer`, `candidates`, `evidence`, `limitations`, `validated`, `fallback_reason`), and `error` codes; polling every 1–2 seconds; in-memory storage in the first version; §4 `research_not_found`. Analytics only until DA4. 12/18 scope from main issue #157: tool list without grade and simulation, "문서 검색은 아직 지원하지 않아요" limitation, reports on 12/23; `mode` and `interpretation` (AI 해석, 12/18 best effort; strict output keeps it required and nullable). Implemented in be #27. `base_period` in price-index evidence (be #29). 메모 반영 (`parent_research_id`, `notes`; be #30); the draft step comes with AI02 on 12/23. |
