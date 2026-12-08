# Analytics and Sourcing Grade

| Field | Value |
| --- | --- |
| Document | ANALYTICS |
| Version | 0.1 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/analytics/ANALYTICS.md` |
| Last Updated | 2026-12-08 |
| Approved by | Pending |
| Approval Date | Pending |

Baseline: PTS v1.0 §8 and §17, D-005, and [MVP](../planning/MVP.md) v0.6. This document holds the common analytical rules shared across workstreams and the Sourcing Grade specification (SG01). Indicator definitions stay with their owners and are linked, not redefined (CLAUDE.md Essential Rule 7, D-008). Approve the grade specification before generating production grades.

## 1. Indicator registry

| Indicator | Defined in | Owner | Status | Grade input |
| --- | --- | --- | --- | --- |
| Public wholesale volume and growth (BS01) | [BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md) §3 | 이선진 | Result table fixed 2026-12-02; dried red pepper `na` (§3.6) | [TBD] |
| Price trend and volatility (BS02) | [BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md) §4 | 이선진 | Result table fixed 2026-12-02; `caution` flag (§4.6); the monthly index is a display of BS02, not a separate indicator (§4.8) | [TBD] |
| Consumer interest (MK01) | [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §2 | 지혜인 | Specified; relative interest growth decided 2026-12-07 (§2.1); low-volume rule TBD | [TBD] |
| Seasonality and event interest (MK02) | [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §3 | 지혜인 | Not yet specified (W2) | [TBD] |
| Briefing signals (MK04) | [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §5 | 지혜인 | Growth with interest specified (§5.1); other signals not yet specified (§5.2) | Not a grade input |

Common rules for every delivered indicator value:

- It carries the item ID (labels from MVP §2.1), value or `null`, unit, status (`available` or `na`) with `na_reason`, the actual observation window and comparison window, coverage where known, source references, and method version (field names in [DATA_CONTRACT](../contracts/DATA_CONTRACT.md)).
- Where item scope differs by indicator, the value carries its scope (for example garlic, BUSINESS_ANALYTICS §3.9).
- Reference-only values are not grade inputs: BS01 trade value (KRW) and the BS02 36-month CV.
- Consumers use delivered values as they are and do not recalculate them (BUSINESS_ANALYTICS §1).

## 2. Grade method for review

1. Freeze the item set, indicator versions, and reference period. Decide which indicators are grade inputs and which evidence is eligible and comparable.
2. Apply an approved directional transformation and aggregation. Agree on normalization, mandatory indicators, weights, treatment of partially available inputs, and minimum coverage before use. Grade handling when one of several inputs is N/A is due about 2026-12-13 (BUSINESS_ANALYTICS §6 item 6, 김한승).
3. Map the reproducible relative position to approved grade bands. Fix tie handling and version the grade method. A candidate below the evidence threshold receives N/A with a reason. Alternative grading follows PTS §17.
4. Return the components used, omitted evidence, cohort, version, and traceable source references. Reports keep the grade version originally used.

The grade expresses review priority within the evaluated candidate set and data period (PTS §8.3). Simulation results, review status, LLM wording, and MD assumptions are never grade inputs.

## 3. Simulation handoff

- **Formulas:** revenue, margin, break-even, and reference initial order quantity, with rounding, fixed-cost treatment, and KAMIS reference-unit conversion, are specified in BUSINESS_ANALYTICS BS03 (이선진; after 2026-12-18).
- **Calculation function (SIM):** 이선진 implements it as the single backend implementation in `fresh-adventure-be`; 김한승 reviews it and wires it into the API (TEAM_ROLES v0.11, PROPOSED; under the approved v0.10 the function owner is 김한승).
- **Constraints shared with the grade:** MD-entered inputs only; KAMIS values shown as reference and never auto-filled (PTS §11.2); results are not grade inputs (PTS §8.3 item 7); deterministic, and tested independently of the UI and the LLM (V2).

## 4. Validation and open decisions

- V2: independent worked calculations and missing-data cases. V3: identical inputs and method version reproduce outputs. V4: vary admissible parameters and compare rank and grade movement against stability thresholds agreed before testing.
- V9 (optional, PTS §16.3): a descriptive comparison of grade ordering with a simple frozen baseline. It is not evidence of business outcomes, and the baseline must not reuse grade inputs as ground truth (no circular validation).
- Before grade v1 acceptance, close the grade inputs, coverage thresholds, weights, band edges, tie policy, and permissible fallback.

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial grade and simulation handoff draft. Cross-review against main `f2289c8`: indicator registry links BUSINESS_ANALYTICS and MARKETING_ANALYTICS instead of redefining; per-indicator scope and reference-only values; BS03 and SIM owners per TEAM_ROLES v0.11; V9 conditions. Pre-PR review against main `963d917`: MVP v0.6; MK01, MK02, MK04 status corrected. |
