# fresh-adventure Product Requirements

| Field | Value |
| --- | --- |
| Document | PRD |
| Version | 0.4 |
| Status | DRAFT |
| Document Owner | 김한승 |
| Repository | `fresh-adventure` |
| Path | `docs/planning/PRD.md` |
| Last Updated | 2026-12-16 |
| Approved by | Pending |
| Approval Date | Pending |

Upstream scope: [MVP](MVP.md) v0.6, [MARKETING_ANALYTICS](../analytics/MARKETING_ANALYTICS.md) v0.8, PTS v1.0, Proposal v5.2, D-005 and D-006. Priorities and acceptance criteria follow MVP §3; this document specifies behavior and does not change a priority. Item names follow MVP §2.1. Interface drafts: [API_SPEC](../contracts/API_SPEC.md) and [DATA_CONTRACT](../contracts/DATA_CONTRACT.md).

## 1. User workflow

| ID | MVP ref | Priority | Behavior and acceptance |
| --- | --- | --- | --- |
| PR-01 Briefing | F7 | P0 core; P1 expanded | The top of the AI Sourcing screen shows one weekly AI summary line; there are no keyword buttons in the question input box (removed 2026-12-08, issue #65; MARKETING_ANALYTICS §6; proposal v5.3 requested in issue #73). The summary line only restates signal and indicator results and does not create numbers. The Briefing Details tab lists the four review signals (MK04; MARKETING_ANALYTICS §5): interest surge, upcoming season, growth with interest, and evidence gap. Selecting the item name on a signal card opens that item's Product Intelligence. Each signal shows up to three card items that meet its rule, in the order MARKETING_ANALYTICS §5 specifies; evidence gap lists every qualifying item with one line on what is missing. When no item qualifies, the signal stays empty with a notice (§3). An item with a missing input is not a card candidate: its signal's [근거 보기] lists it as an item that cannot be judged, with the remaining value and the reason (for example 고추). A card item near its signal's threshold carries the boundary-item note in [근거 보기] only: below +3 pp for growth with interest (§5.1), a step-3 value from 1.6 to below 1.7 for interest surge (§5.2.1). Every card has [근거 보기] (indicators, sources, and periods), and the tab has the ⓘ notice that the list shows candidates for review, not purchase recommendations. Signals use only the 16 items in MVP §2.1 and only figures from approved analysis. **Signal scope:** all four signals are specified (MARKETING_ANALYTICS §5.1–§5.2, decided 2026-12-08). Until DQ01 and SG01 are available, evidence gap applies only its rule 2 (items that cannot be judged in another signal; §5.2.3). **Shipping-season badge:** only interest-surge cards carry '제철' (within the BS02 shipping season) or '제철 끝물' (its last month); upcoming-season cards carry no badge and show the shipping months in [근거 보기]. Badges do not change selection (§5.2.1–§5.2.2). The badges, the [근거 보기] shipping months, and the Discovery '출하 기간' filter (PR-02) use the same BS02 shipping-season values (`bs02_shipping_season.csv`, issue #72). P1: the rest of the Briefing Details tab. |
| PR-02 Discovery | F2 | P0 | Browse and search all 16 items by their Korean and English labels (MVP §2.1). Selecting an item opens Product Intelligence (AC-01). An item stays discoverable when individual metrics are unavailable with a reason, for example dried red pepper market size (BUSINESS_ANALYTICS §3.6). Show an explicit empty result for unmatched searches. The '출하 기간' (shipping period) filter uses the BS02 shipping season, the same values as the briefing badges and [근거 보기] (PR-01; issue #72); year-round items are labeled "연중 출하". Other initial filters and search aliases are confirmed before implementation (§4). |
| PR-03 AI Sourcing | F1 | P0 | Accept a supported sourcing question, show **'탐험 중' (Exploring)** while processing, and return candidates with evidence. Clarify ambiguous requests. Distinguish no matches, insufficient evidence, unsupported intent, and transient failure. For partial results, state the unsupported condition. Requests outside the MVP (purchase or order decisions, order quantities, sales or demand forecasts, supplier negotiation, advertising execution; MVP §4) receive an explanation instead of an analysis. For sales or demand forecast requests, explain that the service does not forecast and point to the Introduction Simulation, where the MD can enter a sales assumption (USER_SCENARIO E3). While DA4 is open, document-dependent requests are marked unavailable. |
| PR-04 Product Intelligence | F3 | P0 | Show available public wholesale volume and growth, consumer interest, price trend and volatility, and seasonality, with the BS02 monthly price-index heatmap for the selected item (one row; BUSINESS_ANALYTICS §4.8). Consumer interest uses the same values as the briefing: relative interest growth, stated against other items ("다른 품목보다"); the original year-over-year value appears only in the evidence view (MARKETING_ANALYTICS §6, decided 2026-12-07). A low-volume `caution` value is kept as is and carries a notice only (MARKETING_ANALYTICS §2). Show the sourcing grade as a relative review priority, or N/A with a reason. Candidate details remain reachable with partial data. Evidence display follows PR-09. |
| PR-05 Compare | F8 | P0 two candidates; P1 up to four | Select two distinct items and align metrics by metric ID. Show each metric's period, unit, and N/A status, and flag incompatibility. Omit comparative ordering for incompatible rows. The heatmap shows one row per selected candidate (BUSINESS_ANALYTICS §4.8). P1: up to four candidates and advanced warnings. |
| PR-06 Simulate | F9 | P0 within Product Intelligence | Start from an item. **[Proposed] Entry point:** "내 가정으로 계산하기" in Product Intelligence opens the calculation; calculation and saving happen inside the Introduction Review Record (proposal v5.2 §4-6 and the fe prototype v2; 이선진, issue #75). Accept MD assumptions with labels and units, validate required fields, and display assumptions with results. Show KAMIS market prices only as labeled reference values ("시장 가격 ≠ 매입 원가"), never auto-filled. KAMIS reference values are wholesale prices only (BS02 cost-variety monthly prices); retail prices are not shown as reference values. Changes to assumptions trigger recalculation and leave the grade unchanged. Formulas are specified in BUSINESS_ANALYTICS BS03. |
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

MARKETING_ANALYTICS §6 hands the final briefing wording to this document; layout stays in DESIGN. The tab header, ⓘ detail, and [근거 보기] link were accepted on 2026-12-02; the other rows are **[Proposed]**. DESIGN v0.7 (fe `docs/DESIGN.md` §6, §14.1; fe #35) shows each card with a short card name and up to three items only, so the card sentences below are used as the briefing summary sentence and, after the `·`, as the basis in the expanded detail; the tab header moved into the ⓘ next to the briefing title with the wording unchanged (issue #136).

| Location | Copy | Visibility |
| --- | --- | --- |
| Briefing Details tab header | 데이터를 근거로 찾은 이번 주 후보예요. 지금까지의 흐름이라, 앞으로의 판매와는 다를 수 있어요. | On request (ⓘ next to the briefing title `이번 주 브리핑`, together with the ⓘ detail; DESIGN v0.7 §14.1) |
| ⓘ detail | 검색 관심도와 도매 거래량은 판매량이 아니에요. 그래서 이 목록은 구매 추천이 아니라, 살펴볼 후보예요. | On request |
| Card: interest surge [Proposed] | Card name: **관심 급상승**. Summary sentence · basis: 관심이 갑자기 늘었어요 · 최근 2주 관심도가 직전 12주보다 다른 품목에 비해 크게 늘었어요 ({multiple}배) | Card name per card; sentence in the summary line and the expanded detail |
| Card: upcoming season [Proposed] | Card name: **곧 찾는 시기**. Summary sentence · basis: 곧 찾는 사람이 늘어나는 시기예요 · 지금 준비 (4주 이내) / {n}주 뒤 시작 | Card name per card; sentence in the summary line and the expanded detail |
| Card: growth with interest | Card name: **거래 성장·관심 우위**. Summary sentence · basis: 거래가 늘고, 관심도 다른 품목보다 높아요 · 지난 1년 도매 거래량이 작년보다 늘었고, 최근 3개월 관심도도 다른 품목보다 높아요. | Card name per card; sentence in the summary line and the expanded detail |
| Evidence gap [Proposed] | Tab name: **확인 사항**. List: {item} · {무엇이 비었는지 한 줄}. The line names the signal and the indicator: rule 2 `{card name}: {indicator} 값이 없어 판단할 수 없어요`; rule 1 `{card name}: {indicator} 근거가 일부예요` or `근거가 부족해요`, with `(저검색량)` when the DQ01 value carries the low-volume `caution`. Indicators: 시장 성장률, 관심도, 주간 관심도, 예년 상승 시작 주. One line per item; several lines of one item are joined with ` · ` (MARKETING_ANALYTICS §5.2.3; 지혜인, be #23 review) | List in the fourth tab of the expanded detail |
| Badge '제철' explanation [Proposed] | 지금이 이 품목이 많이 출하되는 시기예요. 도매시장 출하 기록으로 정했고, 관심도와는 따로 봐요. | On request (ⓘ or tooltip; layout in DESIGN) |
| Badge '제철 끝물' explanation [Proposed] | 이번 달이 출하 시기의 마지막 달이에요. 다음 달부터 출하가 크게 줄어요. | On request (ⓘ or tooltip; layout in DESIGN) |
| Shipping months [Proposed] | 출하 시기: {from}–{to}월 (source: KAMIS shipping months or settlement monthly volume); year-round items: 연중 출하; `na` items: {na_reason} | In [근거 보기] |
| Card link | [근거 보기] — indicators, sources, and periods that triggered the signal | Per card |
| Summary line [Proposed] | One topic sentence `{items}은/는 {sentence}.` from the first signal that has items, in this order: 관심 급상승 `관심이 갑자기 늘었어요`, 거래 성장·관심 우위 `거래가 늘고, 관심도 다른 품목보다 높아요`, 곧 찾는 시기 `곧 찾는 사람이 늘어나는 시기예요`. Items are joined with `·` (for example `양파·미나리·무는 거래가 늘고, 관심도 다른 품목보다 높아요.`); no numbers. When no signal has items: 이번 주에는 브리핑 조건에 맞는 품목이 없어요. (DESIGN v0.7 §14.1; 지혜인, be #23 review) | Briefing headline |
| Empty signal [Proposed] | 이번 주에는 이 조건에 맞는 품목이 없어요. [근거 보기]에서 품목별 값을 확인할 수 있어요. One wording for every signal; MARKETING_ANALYTICS follows this row | When no item qualifies |
| Surge not computed [Proposed] | 비교할 품목이 부족해 이번 주는 계산하지 않았어요 | Interest surge, when the week fails the minimum-item rule (MARKETING_ANALYTICS §5.2.1) |
| Item that cannot be judged [Proposed] | 판단할 수 없는 품목 · {na_reason} | In [근거 보기] |
| Boundary item | 경계 품목 · 값이 0에 가까워 다음 계산에서 바뀔 수 있어요 | In [근거 보기] |
| Boundary item, interest surge [Proposed] | 경계 품목 · 기준(1.6배)에 가까워 다음 주 계산에서 빠질 수 있어요 | In [근거 보기] |
| Low volume [Proposed] | 관심도가 평소보다 낮은 시기와 비교해서 값이 크게 흔들릴 수 있어요 | In [근거 보기], for `caution` values (MARKETING_ANALYTICS §2) |
| Original interest value [Proposed] | 16개 품목 모두 작년보다 클릭이 줄었어요(평균 {avg}%). 네이버 쇼핑 이용 방식이 바뀐 영향으로 보여, 다른 품목과 비교한 값으로 판단해요. `{avg}` and any other figure come from the MK01 result table, not from fixed copy | In [근거 보기] |

Copy rules:

- **Periods.** Show monthly periods in three-month units, for example `2026년 8~10월` (agreed by 지혜인, issue #75). Weekly signals (interest surge, upcoming season) show the actual date span, from the first week's start to the last week's end, for example `10/12~10/25 (2주)`; comparison periods in [근거 보기] follow the same form, for example `직전 12주(7/20~10/11)`. The API keeps week start dates (API_SPEC §1) [Proposed]. The evidence view states that market growth covers 12 months and interest growth the latest 3 months.
- **Relative interest.** Cards say interest is higher "다른 품목보다"; they do not say interest grew from the prior year.
- **Multiples.** Do not say "평년의 n배": the step-1 values of all items are below 1. A multiple appears only with "다른 품목보다" (MARKETING_ANALYTICS §5.2.1).
- **Interest vs. shipping.** Card names and card copy do not use '제철'. '제철' and '끝물' appear only in the shipping-season badges and the shipping months in [근거 보기] (for example, "곧 제철이 시작돼요" ✕ → "곧 찾는 사람이 늘어나는 시기예요").
- **Avoid:** 예측; 보장, 책임, 참고용일 뿐; 추천 품목, 유망, 지금 사야 할; 수요, 판매 증가; any growth figure without what grew and over which period.
- The same "review signal, not a purchase recommendation" principle applies to the AI summary line.

## 4. Decisions before implementation

| Decision | Needed for |
| --- | --- |
| Supported filters, search aliases, prompts, and visible progress or timeout copy | Discovery and AI Sourcing |
| DA4 corpus and document citation exposure | RAG and proposals |
| Approval of the shared-workspace visibility rule (PR-07), the shared access gate, retention, and export | Reports and proposals |
| Approval of the simulation entry point proposed in PR-06 (entry from Product Intelligence, calculation and saving in the Introduction Review Record), aligned with MVP F9 | Simulation |
| Approved grade and simulation rules | Product Intelligence and simulation |
| Latency, availability, and failure thresholds | Rehearsal and final acceptance |
| Briefing Details tab layout (USER_SCENARIO §5) | Briefing and DESIGN |
| Approval of the [Proposed] copy in §3 | Briefing |
| P1 details and the post-demo Introduction Review Record decision | Optional delivery |

## Revision history

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-08 | DRAFT | Initial functional behavior and acceptance. Cross-review against main `f2289c8`: MVP priorities and F-references added; F7 briefing elements; F4 as PR-09; out-of-scope handling; '탐험 중' label; BS02 heatmap rows; shared-workspace visibility proposed; simulation placement question recorded. Pre-PR review against main `963d917`: MVP v0.6; PR-01 signal rules (up to three items per signal, items that cannot be judged, boundary note, signal scope); §3 briefing copy from MARKETING_ANALYTICS §6; forecast requests routed to simulation; new decisions. Review in issue #75 against MARKETING_ANALYTICS v0.6 (main `897e5b0`): keyword buttons removed, card item name opens Product Intelligence; four signals and evidence-gap rule 2; shipping-season badges and the shared BS02 values for badges, [근거 보기], and the '출하 기간' filter (지혜인, 이선진); relative interest display and low-volume notice in PR-04; simulation entry point proposed; KAMIS wholesale only (이선진); new signal copy, unified empty-signal copy, copy rules, three-month period agreed and weekly period proposed (지혜인). PR #78 review (지혜인): weekly periods shown as the actual date span; boundary-item rule for both signals; MARKETING_ANALYTICS v0.8. |
| 0.2 | 2026-12-16 | DRAFT | §3 briefing copy aligned with DESIGN v0.7 (fe #35; 지혜인, issue #136): card names 관심 급상승, 곧 찾는 시기, 거래·관심 동시 성장 (no '제철'); the card sentences are kept as the summary sentence and the expanded-detail basis; evidence-gap tab name 확인 사항; tab header shown on request in the ⓘ next to the briefing title, wording unchanged from the 2026-12-02 agreement. |
| 0.3 | 2026-12-16 | DRAFT | §3: summary line row (one topic sentence by signal priority, empty-briefing sentence) and the evidence gap line forms, as implemented in be #23 and agreed by 지혜인 in its review; matches API_SPEC v0.4 §3 `/briefing`. |
| 0.4 | 2026-12-16 | DRAFT | §3 growth-with-interest copy (main #152; 이선진 comment, agreed by 김한승, decided by 지혜인): card name 거래·관심 동시 성장 → **거래 성장·관심 우위**, card and summary sentence 거래와 관심이 함께 늘고 있어요 → 거래가 늘고, 관심도 다른 품목보다 높아요. Interest is relative to other items (MARKETING_ANALYTICS §2.1). Matches MARKETING_ANALYTICS v0.12 §5 (main #153) and be #26. |
