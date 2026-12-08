# Data Contract — Analytical Outputs and API Handoff

| Field | Value |
| --- | --- |
| Document | DATA_CONTRACT |
| Version | 0.1 |
| Status | DRAFT |
| Document Owner | 김민지 (source, mart); 김한승 (analytical output, API, consolidation) — TEAM_ROLES §5 |
| Repository | `fresh-adventure` |
| Path | `docs/contracts/DATA_CONTRACT.md` |
| Last Updated | 2026-12-08 |
| Approved by | Pending |
| Approval Date | Pending |

DATA publishes versioned analytical outputs. Table and column definitions live in DATA_SPEC (`fresh-adventure-data/docs/DATA_SPEC.md`) (v0.1 is the interim contract for the W2 result tables); this document adds the cross-repository handoff rules. BE validates them and serves them through [API_SPEC](API_SPEC.md). FE consumes API projections and uses the supplied units, time windows, and N/A reasons. Indicator definitions live in [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) and [MARKETING_ANALYTICS](../analytics/MARKETING_ANALYTICS.md); common rules and the grade live in [ANALYTICS](../analytics/ANALYTICS.md).

## 1. Handoff objects

| Object and key | Required payload |
| --- | --- |
| Dataset manifest (`dataset_version`) | Schema and method versions, produced timestamp, source snapshot IDs, artifact references or checksums, record counts, reference month, and quality status. |
| Item (`item_id`) | Neutral ID from DATA_SPEC §3 (`F01`–`F08`, `V01`–`V08`); `item_name_ko` and `item_name_en` exactly as in [MVP](../planning/MVP.md) §2.1; group; scope status. IDs stay stable across label changes. |
| Metric (`dataset_version`, `item_id`, `metric_id`) | Value or `null`, unit, `status`, `na_reason`, observation window, comparison window when applicable, coverage when known, `scope` (codes or variety, when it differs by indicator), `caution` and `caution_reason`, `display_note` (for example "시즌 한정 계산"), `reference_only` (true for values that are not grade inputs), sources, and method version. |
| Metric series (`dataset_version`, `item_id`, `metric_id`, `period`) | Monthly value or `null`, `status`, `na_reason`, and flags such as `shipping_month`. First use: the BS02 monthly price index for the heatmap (BUSINESS_ANALYTICS §4.8). |
| Briefing signal (`dataset_version`, `signal_id`) | Rule version, status, card items in rule order with ranks, `boundary` flags, items that cannot be judged with `na_reason`, and references to the input metrics with their periods (MARKETING_ANALYTICS §5.1). Signals reuse metric values and never recalculate them. |
| Grade (`dataset_version`, `item_id`, `grade_method_version`) | Grade or `null`, `status`, contributing metric references, cohort ID, explanation fields, and N/A reasons. |
| Evidence (`evidence_id`) | Source ID, analytical or document reference, actual period where applicable, disclosure class, and display-safe citation fields. |

## 2. Semantics

- Use ISO dates, inclusive observation bounds, and a documented timezone for timestamps. Months are `YYYY-MM`. A snapshot reference month can differ from a metric's actual observation period.
- `status` is `available` or `na`, matching the delivered result tables (BUSINESS_ANALYTICS §2 rule 1, §3.8, §4.8). An `na` value is `null` with a `na_reason` display sentence, for example "관측 5개월 (6개월 미만)". Never fill a missing value with 0 or an estimate. Preserve zero when the evidence supports it.
- **[Proposed]** An optional machine-readable `na_code` (`missing_source`, `insufficient_coverage`, `incompatible_unit`, `not_applicable`, `restricted`) may be added after producer and consumer agreement. `na_reason` stays required. The fixed code list is DATA_SPEC open item 3 (김민지 with 김한승, W3).
- Give each metric a specific unit, using the unit identifiers in API_SPEC §1 (for example `ton`, `pct`, `index`). Canonicalize numeric precision before schema freeze.
- Evidence references resolve within the applicable manifest or an approved registry. Public API projections contain display-safe fields only. Strip restricted raw data (for example NAVER DataLab raw values) and private storage locations.

## 3. Producer and consumer acceptance

1. The producer validates schema, unique keys, referential integrity, null and status consistency, period order, and item coverage. The snapshot contains a row for each of the 16 items, including items with `na` metrics.
2. BE validates compatibility and loads a complete snapshot before switching active data. A rejected version keeps the prior valid snapshot available and produces diagnostics.
3. FE and BE verify a shared fixture with two periods, an actual zero, the dried red pepper market-size `na` (BUSINESS_ANALYTICS §3.6), a BS02 `caution` value, and an incompatible comparison. Saved records keep the snapshot versions needed to explain the original output.
4. Additive optional fields need a compatibility review. Breaking field or semantic changes need a new contract version and a producer and consumer migration agreement.

Open: transfer and storage format, `na_code` adoption, approved audience classes, retention, snapshot activation, and contract-test ownership.

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial DATA–BE contract and API projection semantics. Cross-review against main `f2289c8`: status aligned to `available` / `na` with `na_reason`; caution, display note, reference-only, per-indicator scope, and metric series added; item labels from MVP §2.1; item ID and table definitions linked to DATA_SPEC v0.1; dried red pepper fixture. Pre-PR review against main `963d917`: briefing signal object (MK04). |
