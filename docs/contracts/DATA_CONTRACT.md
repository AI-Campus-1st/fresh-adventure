# Data Contract — Analytical Outputs and API Handoff

| Field | Value |
| --- | --- |
| Document | DATA_CONTRACT |
| Version | 0.7 |
| Status | APPROVED (v0.7) |
| Document Owner | 김민지 (source, mart); 김한승 (analytical output, API, consolidation) — TEAM_ROLES §5 |
| Repository | `fresh-adventure` |
| Path | `docs/contracts/DATA_CONTRACT.md` |
| Last Updated | 2026-12-31 |
| Approved by | v0.5: team agreement (main issue #104); agreed in main issue #125 by 지혜인, 김한승, 이선진, with 김한승 also approving the co-owned parts (§1 outside §1.1, §2, §3); recorded by 김민지 (document owner). First approval. The two [Proposed] items (Dataset manifest, snapshot activation) and the §3 open list are not part of the approval. v0.7 (with v0.6): team agreement (main issue #104); agreed in main issue #205 by 이선진, 지혜인, 김한승; recorded by 김민지 (document owner). The [Proposed] items and the §3 open list are not part of the approval |
| Approval Date | 2026-12-31 (v0.7, with v0.6); 2026-12-14 (v0.5) |

DATA publishes versioned analytical outputs. Table and column definitions live in DATA_SPEC (`fresh-adventure-data/docs/DATA_SPEC.md`) (v0.1 is the interim contract for the W2 result tables); this document adds the cross-repository handoff rules. BE validates them and serves them through [API_SPEC](API_SPEC.md). FE consumes API projections and uses the supplied units, time windows, and N/A reasons. Indicator definitions live in [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) and [MARKETING_ANALYTICS](../analytics/MARKETING_ANALYTICS.md); common rules and the grade live in [ANALYTICS](../analytics/ANALYTICS.md).

## 1. Handoff objects

**Handoff form (W2 interim).** DATA hands BE the mart tables in DATA_SPEC §5 (`fresh-adventure-data/sql/schema/001_marts.sql`): one wide table per indicator with one row per item (the BS02 monthly index has one row per item and month). Each row carries its own `source` and `fetched_at`; there is no `dataset_version`, `metric_id`, unit, or method-version column yet. The Metric and Metric series objects below describe the content that BE builds by reading the marts, with units from the DATA_SPEC unit tables. **Response form (agreed in main PR #94, 2026-12-10):** BE returns the mart columns under their own names and gives units once per response in a `units` map (column name → unit code, API_SPEC §1), not as a `{value, unit}` object per value; each mart column has one unit, and a unit that differs by row (KAMIS price units) comes in the row's `unit`. Monthly series come as rows, and `reference_only` lists the reference-only columns (API_SPEC v0.2 §1–§2). The Dataset manifest and `dataset_version` are **[Proposed]** for W3.

| Object and key | Required payload |
| --- | --- |
| Dataset manifest (`dataset_version`) **[Proposed], W3** | Schema and method versions, produced timestamp, source snapshot IDs, artifact references or checksums, record counts, reference month, and quality status. Until then, data timing comes from each row's `source` and `fetched_at`. |
| Item (`item_id`) | Neutral ID from DATA_SPEC §3 (`F01`–`F08`, `V01`–`V08`); `item_name_ko` and `item_name_en` exactly as in [MVP](../planning/MVP.md) §2.1; group; scope status. IDs stay stable across label changes. |
| Metric (`item_id`, `metric_id`; `dataset_version` from W3) — content of the API response built by BE | Value or `null`, unit (in the response `units` map), `status`, `na_reason`, observation window, comparison window when applicable, coverage when known, `scope` (codes or variety, when it differs by indicator), `caution` and `caution_reason`, `display_note` (for example "시즌 한정 계산"), `reference_only` (true for values that are not grade inputs), sources, and method version. |
| Metric series (`item_id`, `metric_id`, `period`; `dataset_version` from W3) — content of the API response built by BE (rows in `data.rows`) | Monthly value or `null`, `status`, `na_reason`, and flags such as `shipping_month`. First use: the BS02 monthly price index for the heatmap (BUSINESS_ANALYTICS §4.8). |
| Briefing signal (`dataset_version`, `signal_id`) | Rule version, status, card items in rule order with ranks, `boundary` flags, items that cannot be judged with `na_reason`, and references to the input metrics with their periods (MARKETING_ANALYTICS §5.1). Signals reuse metric values and never recalculate them. |
| Grade (`dataset_version`, `item_id`, `grade_method_version`) | Grade or `null`, `status`, contributing metric references, cohort ID, explanation fields, and N/A reasons. |
| Evidence (`evidence_id`) | Source ID, analytical or document reference, actual period where applicable, disclosure class, and display-safe citation fields. |

### 1.1 Source and mart (김민지)

Source files and mart tables are defined in DATA_SPEC §4–§5; the table diagram, keys, and row counts are in the data repository ERD (`fresh-adventure-data/docs/ERD.md`); the run order is in [ARCHITECTURE](../architecture/ARCHITECTURE.md) §2–§3. This section fixes what crosses the boundary from DATA to BE and how it changes.

**Sources.** Source files stay in the data repository (`data/raw/`, `data/processed/`, outside Git). BE never reads them; it reads only the mart tables.

| Source (DATA_SPEC §4) | Reaches BE as | Restriction |
| --- | --- | --- |
| 정산정보 (§4.1) | `bs01_market_growth`, `settlement_volume_monthly`, `bs02_shipping_season` (settlement basis) | Aggregated values only |
| KAMIS (§4.2) | `bs02_price_volatility`, `bs02_price_index_monthly`, `kamis_wholesale_monthly`, `bs02_shipping_season` (KAMIS basis), `kamis_retail_monthly` (large-retailer reference price, data PR #103) | `kamis_retail_monthly` is a reference shown next to the selling price only: never an input, no indicator reads it, not in DQ01 (BUSINESS_ANALYTICS §5.5.1) |
| NAVER DataLab (§4.3) | `mk01_interest`, `mk02_onset`, `mk_weekly_surge` (MK02 and MK04, data PR #59) | **Derived indicators only.** Raw values never leave the data repository |
| KOSIS (§4.4) | Not a mart table; market background only (D-005) | — |
| Standard codes (§4.5) | `item` (code columns) | — |
| Supplier list (§4.7): aT 온라인도매시장 listings, 공정위 mail-order business records | `supplier`, `supplier_offer` (data PR #112) | A list for the MD to choose from: never an input, no indicator reads it, not in DQ01. Corporations only; business registration numbers are never stored. `supplier.email` is served for one supplier at a time, never in a list response, and is not written to logs, GitHub, or slides (main issue #195) |

**Mart handoff rules.**

| Rule | Contract |
| --- | --- |
| Schema of record | `fresh-adventure-data/sql/schema/001_marts.sql` (indicator and master tables), `002_dq01.sql` (DQ01 evidence status), `003_mk.sql` (MK02 and MK04), `004_kamis_retail.sql` (KAMIS retail reference price), and `005_supplier.sql` (supplier list). Column names and meanings follow DATA_SPEC §5–§7 |
| Snapshot | The fifteen mart tables (eight in `001_marts.sql`, `dq01_evidence_status` and `dq01_source_coverage` in `002_dq01.sql`, `mk02_onset` and `mk_weekly_surge` in `003_mk.sql`, `kamis_retail_monthly` in `004_kamis_retail.sql`, `supplier` and `supplier_offer` in `005_supplier.sql`; DATA_SPEC §6–§7) are delivered and loaded together as one snapshot. Every indicator row carries `fetched_at` and `source` (`source` is empty on `na` rows of `bs02_shipping_season`); `item` carries neither; `dq01_source_coverage` carries `fetched_at` only. Tables keep their own observation periods; `mk_weekly_surge` holds the latest reference week only. The supplier tables come from one yearly file: a refresh run copies them unchanged. `supplier_id` can be reassigned when a new file is loaded, so BE does not store it in saved records |
| Coverage | Item-grain tables have exactly one row for each of the 16 items, including items whose indicator is `na`; the BS02 monthly index has 16 × 24 rows; `dq01_evidence_status` has 112 rows (16 items × 7 indicators) and `dq01_source_coverage` 48 rows (16 items × 3 sources); `mk02_onset` and `mk_weekly_surge` have 16 rows each (one reference week). Monthly price and volume tables have a row only for months with a survey price or included trades; `kamis_retail_monthly` has a row only for an item, cost variety, and month that has a wholesale row and a large-retailer price (its 마늘 variety differs from the wholesale one, so it pairs with wholesale on `item_id` and `ym`). `supplier` has one row per supplier (333 for the 2026-12-28 file) and no `item_id`; `supplier_offer` has one row per item and supplier (772), covering all 16 items |
| Missing values | `status = na` (in `mk01_interest`, each indicator's `*_status`) with a `na_reason` and an empty value; never 0. A month without data has no row. In `supplier_offer`, the price columns are all empty when no listed price can be compared; an empty `supplier.email` means no address was found. MK01 and MK04 low-volume flags (`*_caution`, `caution`) are empty exactly when their indicator is `na` |
| Loading and activation | DATA loads with `load_marts.py`: schema, then `TRUNCATE` and `COPY` of all fifteen tables, then row-count and item checks, in one transaction. If both supplier CSV files are missing (zip v6 or earlier), the other thirteen are loaded and the two supplier tables stay empty; if only one is missing, the load stops. **[Proposed]** for the open snapshot-activation item (§3 item 2): a committed load is the active snapshot; a failed load rolls back and the previous snapshot stays |
| Reading | BE reads mart tables and does not write to them. Columns named `*_validation` are for validation only and are not shown on screens. BE application tables do not reference mart tables with foreign keys (a reference would block the reload) and do not include mart tables in Alembic autogenerate (TECHSTACK v0.5 §4.5). Since be PR #34, Alembic sees only `app_` tables and `alembic_version`; the first application table is `app_research`, and the backend runs `alembic upgrade head` at startup (ARCHITECTURE v0.6 §3.2) |
| Distribution | `data/mart/*.csv` is outside Git. For a run, rebuild it with `build_marts.py` or use the dated zip on the team drive (data issue #41; fifteen tables from zip v7, announced in main issue #171); the Compose `mart-load` step loads it (ARCHITECTURE §3.3) |
| Changes | Any change to `sql/schema/` is Level 3 and needs 김한승's GitHub Approve. Adding an optional column is additive (§3 item 4); renaming, removing, or changing the meaning of a column is breaking and needs a new contract version and a BE migration agreement. A non-additive change needs a new database volume |

**`na_code` mapping.** Fixed in DATA_SPEC v0.2 §7.2.3 (data PR #27 agreed with 김한승, implemented in data PR #43): every current `na_reason` maps to one of the five codes in §2, for example `출하 기간 아님` → `not_applicable`, `조사 가격 없음` → `missing_source`, `예년 비교값 부족` → `insufficient_coverage`. The code is in `dq01_evidence_status.na_code`; the indicator tables keep `na_reason` only. A new `na_reason` stops the DQ01 build until its code is agreed.

## 2. Semantics

- Use ISO dates, inclusive observation bounds, and a documented timezone for timestamps. Months are `YYYY-MM`. A snapshot reference month can differ from a metric's actual observation period.
- `status` is `available` or `na`, matching the delivered result tables (BUSINESS_ANALYTICS §2 rule 1, §3.8, §4.8). An `na` value is `null` with a `na_reason` display sentence, for example "관측 5개월 (6개월 미만)". Never fill a missing value with 0 or an estimate. Preserve zero when the evidence supports it.
- A machine-readable `na_code` goes with `na_reason` where the producer provides it: `missing_source`, `insufficient_coverage`, `incompatible_unit`, `not_applicable`, `restricted`. The five codes and the `na_reason` → `na_code` mapping are fixed in DATA_SPEC v0.2 §7.2.3 (`fresh-adventure-data/docs/DATA_SPEC.md`; agreed by 김민지 and 김한승 in data PR #27, implemented in DQ01 `dq01_evidence_status`, data PR #43). `na_reason` stays required.
- Give each metric a specific unit, using the unit identifiers in API_SPEC §1 (for example `ton`, `pct`, `index`, `count`, `month` as a number of months, `day`, `rank`); BE returns them in the response `units` map (§1). Canonicalize numeric precision before schema freeze.
- Evidence references resolve within the applicable manifest or an approved registry. Public API projections contain display-safe fields only. Strip restricted raw data (for example NAVER DataLab raw values) and private storage locations.

## 3. Producer and consumer acceptance

1. The producer validates schema, unique keys, referential integrity, null and status consistency, period order, and item coverage. The snapshot contains a row for each of the 16 items, including items with `na` metrics.
2. DATA loads the validated mart tables into PostgreSQL (data repository; DATA_SPEC §6; TECHSTACK §3, §4.3). BE validates compatibility when it reads them. How a new snapshot becomes active, and how a rejected one keeps the prior valid snapshot, is not yet decided.
3. FE and BE verify a shared fixture with two periods, an actual zero, the dried red pepper market-size `na` (BUSINESS_ANALYTICS §3.6), a BS02 `caution` value, and an incompatible comparison. Saved records keep the snapshot versions needed to explain the original output.
4. Additive optional fields need a compatibility review. Breaking field or semantic changes need a new contract version and a producer and consumer migration agreement.

Open: transfer and storage format, approved audience classes, retention, snapshot activation, and contract-test ownership.

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial DATA–BE contract and API projection semantics. Cross-review against main `f2289c8`: status aligned to `available` / `na` with `na_reason`; caution, display note, reference-only, per-indicator scope, and metric series added; item labels from MVP §2.1; item ID and table definitions linked to DATA_SPEC v0.1; dried red pepper fixture. Pre-PR review against main `963d917`: briefing signal object (MK04). Review of PR #69 (김민지): W2 handoff is the DATA_SPEC §5 mart tables; Metric objects are the BE-built API shape; manifest and `dataset_version` [Proposed] for W3; §1.1 source and mart placeholder (김민지, W3); mart loading by DATA, compatibility check by BE, snapshot activation open. |
| 0.2 | 2026-12-09 | DRAFT | §1.1 source and mart written (김민지): sources and what reaches BE, DataLab derived only; mart handoff rules (schema of record, snapshot of eight tables, coverage, missing values, one-transaction load as snapshot activation [Proposed], BE read-only with no foreign keys to marts, distribution outside Git, change levels); `na_code` mapping [Proposed] from the DQ01 design (data PR #27). Links to ARCHITECTURE v0.1 and the data ERD v0.1. Other sections unchanged. |
| 0.3 | 2026-12-10 | DRAFT | Response form for units (김한승; agreed with 김민지 in main PR #94): mart column names with one `units` map per response instead of a `{value, unit}` object per value; row-level units (KAMIS) in the row; monthly series as rows and `reference_only` as a column list (API_SPEC v0.2). §1 Metric row and §2 unit rule updated. §1.1 unchanged. PR #101 review (김민지): Metric series row aligned; `rank` in the unit examples; §2 `na_code` no longer [Proposed] (five codes fixed in DATA_SPEC v0.2 §7.2.3) and removed from the §3 open list. |
| 0.4 | 2026-12-10 | DRAFT | §1.1 (김민지): ten mart tables with the two DQ01 tables (`002_dq01.sql`; schema, snapshot, coverage, loading), `na_code` mapping fixed (DATA_SPEC v0.2 §7.2.3, data PR #27, #43; [Proposed] removed), MK02 and MK04 tables noted for data PR #59. Follow-up from main PR #89 review (이선진) and #101 |
| 0.5 | 2026-12-10 | DRAFT | §1.1 (김민지): twelve mart tables after data PR #59 — `mk02_onset` and `mk_weekly_surge` in `003_mk.sql` (sources, schema of record, snapshot, coverage, MK04 `caution`, loading). Shared zip v3 (data issue #41) |
| 0.5 approval | 2026-12-14 | APPROVED | First approval, by team agreement (main issue #104): agreed in main issue #125 by 지혜인, 김한승, and 이선진, at main `d080335` (DATA_CONTRACT unchanged through `fe1e569`); 김한승 also approved the co-owned parts (§1 outside §1.1, §2, §3). The two [Proposed] items (Dataset manifest and `dataset_version`; snapshot activation) and the §3 open list stay open. No content change. |
| 0.6 | 2026-12-23 | DRAFT | §1.1 (김민지): thirteen mart tables after data PR #103 — `kamis_retail_monthly` in `004_kamis_retail.sql` (KAMIS large-retailer reference price, BUSINESS_ANALYTICS §5.5.1, main issue #164): sources (reference only, not in DQ01), schema of record, snapshot, coverage (rows only where a wholesale row and a retailer price exist; 마늘 pairs on `item_id` and `ym`), loading, distribution (zip v5); reading: Alembic scope and first application table after be PR #34. Other sections unchanged |
| 0.7 | 2026-12-29 | DRAFT | §1.1 (김민지): fifteen mart tables after data PR #112 — `supplier` and `supplier_offer` in `005_supplier.sql` (main issues #194, #195): sources (list for the MD only, not in DQ01; e-mail one supplier at a time), schema of record, snapshot (yearly file, `supplier_id` not stored in records), coverage, missing values, loading without the supplier files, distribution (zip v7). Other sections unchanged |
| 0.7 approval | 2026-12-31 | APPROVED | Approved by team agreement (main issue #104): agreed in main issue #205 by 이선진, 지혜인 (2026-12-29), and 김한승 (2026-12-31), at main `1846990`; covers v0.6 and v0.7 (§1.1). [Open] and [Proposed] items stay open. No content change. |
