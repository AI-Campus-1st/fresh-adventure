# fresh-adventure Product Requirements

| Field | Value |
| --- | --- |
| Document | PRD |
| Version | 0.1 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/planning/PRD.md` |
| Last Updated | 2026-12-08 |
| Approved by | Pending |
| Approval Date | Pending |

Upstream scope: [MVP](MVP.md) v0.6, PTS v1.0, Proposal v5.2, D-005 and D-006. Priorities and acceptance criteria follow MVP §3; this document specifies behavior and does not change a priority. Item names follow MVP §2.1. Interface drafts: [API_SPEC](../contracts/API_SPEC.md) and [DATA_CONTRACT](../contracts/DATA_CONTRACT.md).

## 1. User workflow

| ID | MVP ref | Priority | Behavior and acceptance |
| --- | --- | --- | --- |
| PR-01 Briefing | F7 | P0 core; P1 expanded | The top of the AI Sourcing screen shows one weekly AI summary line and three keyword buttons inside the question input box; each button opens its supporting analysis (destination decided in §4). The Briefing Details tab lists review signals (MK04). Each signal shows up to three card items that meet its rule, in the order MARKETING_ANALYTICS §5 specifies; when no item qualifies, the signal stays empty with a notice (§3). An item with a missing input is not a card candidate: its signal's [근거 보기] lists it as an item that cannot be judged, with the remaining value and the reason (for example 고추). A card item close to zero (below +3 pp) carries the boundary-item note in [근거 보기] only. Every card has [근거 보기] (indicators, sources, and periods), and the tab has the ⓘ notice that the list shows candidates for review, not purchase recommendations. Signals use only the 16 items in MVP §2.1 and only figures from approved analysis. **Signal scope:** growth with interest is specified (MARKETING_ANALYTICS §5.1); interest surge, upcoming season, and evidence gap are not yet specified (§5.2), so the signals shipped in the MVP are decided in §4. P1: additional keywords and the rest of the Briefing Details tab. |
| PR-02 Discovery | F2 | P0 | Browse and search all 16 items by their Korean and English labels (MVP §2.1). Selecting an item opens Product Intelligence (AC-01). An item stays discoverable when individual metrics are unavailable with a reason, for example dried red pepper market size (BUSINESS_ANALYTICS §3.6). Show an explicit empty result for unmatched searches. Initial filters and search aliases are confirmed before implementation (§4). |
| PR-03 AI Sourcing | F1 | P0 | Accept a supported sourcing question, show **'탐험 중' (Exploring)** while processing, and return candidates with evidence. Clarify ambiguous requests. Distinguish no matches, insufficient evidence, unsupported intent, and transient failure. For partial results, state the unsupported condition. Requests outside the MVP (purchase or order decisions, order quantities, sales or demand forecasts, supplier negotiation, advertising execution; MVP §4) receive an explanation instead of an analysis. For sales or demand forecast requests, explain that the service does not forecast and point to the Introduction Simulation, where the MD can enter a sales assumption (USER_SCENARIO E3). While DA4 is open, document-dependent requests are marked unavailable. |
| PR-04 Product Intelligence | F3 | P0 | Show available public wholesale volume and growth, consumer interest, price trend and volatility, and seasonality, with the BS02 monthly price-index heatmap for the selected item (one row; BUSINESS_ANALYTICS §4.8). Show the sourcing grade as a relative review priority, or N/A with a reason. Candidate details remain reachable with partial data. Evidence display follows PR-09. |
| PR-05 Compare | F8 | P0 two candidates; P1 up to four | Select two distinct items and align metrics by metric ID. Show each metric's period, unit, and N/A status, and flag incompatibility. Omit comparative ordering for incompatible rows. The heatmap shows one row per selected candidate (BUSINESS_ANALYTICS §4.8). P1: up to four candidates and advanced warnings. |
| PR-06 Simulate | F9 | P0 within Product Intelligence | Start from an item. Accept MD assumptions with labels and units, validate required fields, and display assumptions with results. Show KAMIS market prices only as labeled reference values ("시장 가격 ≠ 매입 원가"), never auto-filled. Changes to assumptions trigger recalculation and leave the grade unchanged. Formulas are specified in BUSINESS_ANALYTICS BS03. |
| PR-07 Reports | F5 | P0 | Reopen a completed research record with its saved question, candidate snapshot, analysis, references, and limitations. **[Proposed] Visibility rule for the MVP:** a single shared team workspace. All team members see all records; there are no per-user accounts or record ownership. Access to the deployed service is limited to the team by one shared access gate defined in ARCHITECTURE. Retention and export are decided before persistence is enabled (§4). |
| PR-08 Proposal | F6 | P0 | Generate from selected completed research only after an explicit user action. Show a reviewable output with provenance and limitations, carrying over N/A reasons. Cite simulation results only if the MD ran the scenario and included it. Provide a retry state for generation failure. |
| PR-09 Evidence and data quality | F4 | P0 | For each metric, show its source, actual observation period, unit, and status, even when the view shows a shared reference month. Show update information and coverage where available. Keep zero distinct from missing data; how missing values look on screen is set in DESIGN (BUSINESS_ANALYTICS §6 item 8). Show BS02 caution and seasonal labels (BUSINESS_ANALYTICS §4.6). State that public wholesale data covers only transactions through public wholesale markets. Keep per-metric periods in Reports and proposals. |

## 2. Cross-feature behavior

- A shared reference month is a navigation aid. Evidence always carries the actual analytical window.
- A candidate may be discoverable even when a metric or grade is N/A. Render missing reasons and actual zero values distinctly.
- The assistant routes simulation requests to the calculation workflow. The MD supplies every required assumption.
- Display records within the team workspace and permitted citations only. Keep credentials and restricted source evidence server-side.
- Demo mode carries an explicit prototype label where applicable. The final live flow includes DA4-approved retrieval and deployed validation.

## 3. Briefing copy

MARKETING_ANALYTICS §6 hands the final briefing wording to this document; layout stays in DESIGN. The tab header, ⓘ detail, and [근거 보기] link were accepted on 2026-12-02; the other rows are **[Proposed]**.

| Location | Copy | Visibility |
| --- | --- | --- |
| Briefing Details tab header | 데이터를 근거로 찾은 이번 주 후보예요. 지금까지의 흐름이라, 앞으로의 판매와는 다를 수 있어요. | Always in the tab |
| ⓘ detail | 검색 관심도와 도매 거래량은 판매량이 아니에요. 그래서 이 목록은 구매 추천이 아니라, 살펴볼 후보예요. | On request |
| Card: growth with interest | 거래와 관심이 함께 늘고 있어요 · 지난 1년 도매 거래량이 작년보다 늘었고, 최근 3개월 관심도도 다른 품목보다 높아요. | Per card |
| Card link | [근거 보기] — indicators, sources, and periods that triggered the signal | Per card |
| Empty signal [Proposed] | 이번 주에는 이 조건에 맞는 품목이 없어요. [근거 보기]에서 품목별 값을 확인할 수 있어요. | When no item qualifies |
| Item that cannot be judged [Proposed] | 판단할 수 없는 품목 · {na_reason} | In [근거 보기] |
| Boundary item | 경계 품목 · 값이 0에 가까워 다음 계산에서 바뀔 수 있어요 | In [근거 보기] |
| Original interest value [Proposed] | Shows the original year-over-year interest growth with a short note on why the relative value is used. Any figure in the note (for example the item average) comes from the MK01 result table, not from fixed copy. | In [근거 보기] |

Copy rules:

- **Periods.** Show periods in three-month units, for example `2026년 8~10월` [Proposed]. The evidence view states that market growth covers 12 months and interest growth the latest 3 months.
- **Relative interest.** Cards say interest is higher "다른 품목보다"; they do not say interest grew from the prior year.
- **Avoid:** 예측; 보장, 책임, 참고용일 뿐; 추천 품목, 유망, 지금 사야 할; 수요, 판매 증가; any growth figure without what grew and over which period.
- The same "review signal, not a purchase recommendation" principle applies to the AI summary line and the keyword buttons.

## 4. Decisions before implementation

| Decision | Needed for |
| --- | --- |
| Supported filters, search aliases, prompts, and visible progress or timeout copy | Discovery and AI Sourcing |
| DA4 corpus and document citation exposure | RAG and proposals |
| Approval of the shared-workspace visibility rule (PR-07), the shared access gate, retention, and export | Reports and proposals |
| Simulation entry point: MVP F9 places it in Product Intelligence; BUSINESS_ANALYTICS §5 places it in the Introduction Review Record. Align with 이선진 | Simulation |
| Approved grade and simulation rules | Product Intelligence and simulation |
| Latency, availability, and failure thresholds | Rehearsal and final acceptance |
| Briefing signals shipped in the MVP besides growth with interest (interest surge, upcoming season, evidence gap; MARKETING_ANALYTICS §5.2) | Briefing |
| Keyword button destinations and the Briefing Details tab layout (USER_SCENARIO §5) | Briefing and DESIGN |
| Approval of the [Proposed] copy in §3 | Briefing |
| P1 details and the post-demo Introduction Review Record decision | Optional delivery |

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial functional behavior and acceptance. Cross-review against main `f2289c8`: MVP priorities and F-references added; F7 briefing elements; F4 as PR-09; out-of-scope handling; '탐험 중' label; BS02 heatmap rows; shared-workspace visibility proposed; simulation placement question recorded. Pre-PR review against main `963d917`: MVP v0.6; PR-01 signal rules (up to three items per signal, items that cannot be judged, boundary note, signal scope); §3 briefing copy from MARKETING_ANALYTICS §6; forecast requests routed to simulation; new decisions. |
