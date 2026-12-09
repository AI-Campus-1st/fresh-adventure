# API Specification

| Field | Value |
| --- | --- |
| Document | API_SPEC |
| Version | 0.1 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/contracts/API_SPEC.md` |
| Last Updated | 2026-12-08 |
| Approved by | Pending |
| Approval Date | Pending |

Candidate HTTP API for BE and FE implementation review. The [PRD](../planning/PRD.md) governs behavior and the [DATA_CONTRACT](DATA_CONTRACT.md) governs analytical fields. This draft absorbs the data-endpoint input in issue #14 (김민지, 2026-12-02). Route names and asynchronous transport remain proposed.

## 1. Common conventions [Proposed]

| Topic | Convention |
| --- | --- |
| Format | JSON, UTF-8, prefix `/v1`. Envelope `{ "data": ..., "meta": { "as_of", "dataset_version", "sources", "notes" } }`. `meta.dataset_version` is **[Proposed], W3**, with the dataset manifest (DATA_CONTRACT §1); until then it is omitted and `as_of` is the `fetched_at` of the rows used (the latest one when rows differ) |
| Item key | `item_id` is the neutral code in DATA_SPEC §3 (`F01`–`F08` fruit, `V01`–`V08` vegetables), replacing the English slugs proposed in issue #14. Display labels `item_name_ko` and `item_name_en` exactly as in MVP §2.1, joined from the item master by `item_id` (DATA_SPEC §5.1) |
| Periods | Month `YYYY-MM`; range `{ "from": "YYYY-MM", "to": "YYYY-MM" }`. Week range for weekly signals (interest surge, upcoming season): `{ "from": "YYYY-MM-DD", "to": "YYYY-MM-DD" }`, where both dates are week start dates (`week_start` in DATA_SPEC §4.3), for example `{ "from": "2026-10-12", "to": "2026-10-19" }` for the latest two complete weeks. Screens show the actual span (the `to` week's start + 6 days), for example `10/12~10/25 (2주)` (PRD §3) [Proposed] |
| Units | Always explicit: `ton`, `kg`, `krw`, `krw_100m` (억 원), `pct`, `index` (100 = normal). KAMIS prices keep the KAMIS unit string (for example `10kg`) |
| Missing values | `null` with `status: "na"` and `na_reason`; never 0 (DATA_CONTRACT §2). Field names follow the standard result-table columns in DATA_SPEC §5 (for example `growth_pct`, `cv_pct`, `recent_from`). How screens show missing values is set in DESIGN (BUSINESS_ANALYTICS §6 item 8) |
| Limitations | `limitations: [string]` returned with indicator values so screens and reports can show them |
| Restricted data | NAVER DataLab raw values are never returned; derived indicators only. Weekly raw values, past-year same-week means, and other intermediate signal values are not returned (MARKETING_ANALYTICS §5.2.1); publishing an item's weekly series as a chart needs a separate decision |
| Caution | A value may carry `caution` (`true`/`false`) and `caution_reason`, as in BS02 (DATA_SPEC §5.3). The value is kept and `status` stays `available` |

## 2. Data endpoints (from issue #14)

| Method and path | Issue #14 | Success response |
| --- | --- | --- |
| `GET /v1/items` | §4.1 | 16 items with labels, `item_group` (`Fruit`, `Vegetable`; DATA_SPEC item master), scope, indicator availability, and the BS02 shipping season: `season_type` (`seasonal`, `year_round`), `basis` (`kamis`, `settlement`), `season_start_month`, `season_end_month`, `status`, `na_reason` (`bs02_shipping_season.csv`, issue #72; a season spanning the year end has a start month later than its end month). Used by the Discovery '출하 기간' filter and the briefing [근거 보기]. Mart table `bs02_shipping_season` (data PR #27; DATA_SPEC v0.2) |
| `GET /v1/items/{item_id}/market` | §4.2 | BS01 volume and growth, recent and prior periods, reference trade value, scope, status, limitations |
| `GET /v1/items/{item_id}/market/monthly` | §4.3 | Monthly wholesale volume. Data PR #24 adds monthly volume with the same scope and outlier rules as BS01 (2021-01 to 2025-12); mart table `settlement_volume_monthly` (data PR #27) |
| `GET /v1/items/{item_id}/prices/monthly` | §4.4 | KAMIS monthly cost-variety prices with unit and survey days, labeled "시장 가격 ≠ 매입 원가" and never auto-filled into simulation inputs. Wholesale prices only (BS02 cost-variety monthly table, DATA_SPEC §4.2); retail prices are not returned. Mart table `kamis_wholesale_monthly` (data PR #27) |
| `GET /v1/items/{item_id}/price-volatility` | §4.6 | BS02 result row: columns in BUSINESS_ANALYTICS §4.8, including `caution` and the 36-month reference (`reference_only`) |
| `GET /v1/items/{item_id}/price-index/monthly` | New | BS02 monthly index rows for the heatmap: `ym`, `shipping_month`, `status`, `index_pct`, `na_reason` (BUSINESS_ANALYTICS §4.8) |
| `GET /v1/items/{item_id}/interest` | New | MK01 (DATA_SPEC §5.4): `interest_growth_yoy_pct`, `interest_growth_prev3m_pct`, `interest_growth_yoy_rel_pct`, `rel_rank`, each with its `*_status` and `*_na_reason`, `yoy_caution`, `prev3m_caution`, and `rel_caution` (`true`/`false`, `null` when the value is `na`; mart columns in data PR #27). The only reason is low volume (MARKETING_ANALYTICS §2; a YoY `caution` carries over to the relative value, §2.1), so the mart has no reason column and BE adds the fixed low-volume note, and the periods as in the mart columns `latest_from`/`latest_to`, `prior_year_from`/`prior_year_to`, and `prev3m_from`/`prev3m_to`. Returns both the relative and the original year-over-year value (MARKETING_ANALYTICS §6); screens show the original only in [근거 보기]. Derived monthly indicators only: weekly series and intermediate values are not returned, and the validation columns `age_adj_*` are not part of the response |
| `GET /v1/items/{item_id}/evidence` | §4.5 | Evidence status by indicator (DQ01). [TBD] DQ01 rules |
| `GET /v1/sources` | §4.7 | Source transparency: provider, catalog ID, period, coverage, refresh, DA3 status, role |
| `GET /v1/quality-notes` | §4.8 | Data-quality notes by source and item |

## 3. Feature endpoints

| Method and path | Request | Success response |
| --- | --- | --- |
| `GET /v1/items/{item_id}/intelligence` | Optional snapshot reference | Candidate, grade, metrics, evidence, and dataset version (composes §2) |
| `GET /v1/briefing` | Optional reference week | One weekly summary line and the four MK04 signals (MARKETING_ANALYTICS §5). The summary line only restates signal and indicator results and creates no new numbers. Per signal: signal ID, rule version, status, reference period, and card items in rule order. **Growth with interest:** indicator values and their periods (market 12 months, interest 3 months), `boundary`, and items that cannot be judged with `na_reason` (§5.1). **Interest surge:** reference week range, `multiple` (step-3 value, publishable; 김민지, 2026-12-08), `season_badge` (`in_season`, `season_end`, or `null`), and `boundary` (step-3 value from 1.6 to below 1.7) (§5.2.1). **Upcoming season:** `weeks_ahead`, the typical rising start week, and the shipping months `shipping_from`/`shipping_to` (or year-round or `na` with `na_reason`) (§5.2.2). **Evidence gap:** every qualifying item with its `rule` (1–3) and one line on what is missing (§5.2.3). Rules that cannot be applied yet (evidence gap rules 1 and 3, until DQ01 and SG01 are available) are omitted |
| `POST /v1/comparisons` | Two distinct `item_ids` (P1: up to four) and optional snapshot | Aligned metrics, grade evidence, units, periods, heatmap rows, and comparability status. Comparison data logic: BI02 (김민지, MVP v0.6) |
| `POST /v1/research` | Question and optional item context | `202` with research ID and state |
| `GET /v1/research/{id}` | Research ID | State and, when complete, candidates, citations, and limitations |
| `POST /v1/simulations` | Item ID and labeled MD assumptions | Validated assumptions, computed outputs, formula version, and limitations |
| `GET /v1/reports` / `GET /v1/reports/{id}` | Cursor or record ID | Research records in the team workspace and saved evidence references |
| `POST /v1/reports/{id}/proposals` | Explicit request with selected inputs | `202` with proposal ID and state |
| `GET /v1/proposals/{id}` | Proposal ID | State and reviewable output with provenance |

## 4. Payload and error behavior

- Metrics and grades keep the DATA_CONTRACT status, N/A reason, versions, and allowed evidence. Expected absent evidence is a domain result, also within HTTP `200` responses.
- Proposed research and proposal states are `queued`, `running`, `completed`, and `failed`. FE shows **'탐험 중' (Exploring)** during active research. Completed research distinguishes matches, no matches, and insufficient evidence. Unsupported and out-of-scope intents return explanatory copy.
- Use consistent error fields `code`, `message`, `request_id`, and optional field errors. Handle malformed input, denied access, invalid item or assumptions, budget limits, and transient backend failure distinctly.
- Access control follows the PRD visibility rule (PR-07: proposed single shared team workspace) and is enforced server-side. Agree how repeat submissions and retries reuse an existing operation. Proposal generation happens only through its explicit POST.
- Agree on polling cadence, timeout, limits, request versioning, and example fixtures before FE and BE implementation sign-off. Contract checks cover restricted evidence, partial data, duplicate candidates, and repeat submission.

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Proposed endpoints, states, and cross-repository acceptance. Cross-review against main `f2289c8`: issue #14 conventions and data endpoints absorbed; item key and field names aligned with DATA_SPEC v0.1 (`F01`–`V08`, `item_name_ko`/`item_name_en`) (BUSINESS_ANALYTICS references to issue #14 §4.6 map to `price-volatility`); BS02 monthly index endpoint; status `na`; access follows the PRD visibility rule; '탐험 중' label. Close issue #14 after merge. Pre-PR review against main `963d917`: MK01 interest endpoint (both relative and original values); MK04 briefing response structure; BI02 comparison owner. Review of PR #69 (김민지): monthly volume follows data PR #24; `/interest` period names follow the mart columns. Review in issue #75 against MARKETING_ANALYTICS v0.6 (main `897e5b0`): shipping season in `/items`, `meta.dataset_version` [Proposed] W3 and `as_of` from `fetched_at`, `item_group`, KAMIS mart pending and wholesale only, `age_adj_*` excluded (김민지, 이선진); per-signal `/briefing` fields, week ranges, `caution` fields, no weekly series, summary line creates no numbers (지혜인). PR #78 review: screen form of week ranges (지혜인); `caution` fields without a reason column, MK01 `caution`, `settlement_volume_monthly`, and `kamis_wholesale_monthly` mart tables from data PR #27 (김민지). |
