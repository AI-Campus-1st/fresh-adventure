# fresh-adventure — Marketing Analytics (MK01–MK04)

| Item | Value |
| --- | --- |
| Document | MARKETING_ANALYTICS.md |
| Status | **DRAFT** |
| Version | 0.13 |
| Date | 2026-12-21 |
| Approved by | — |
| Approval date | — |
| Document owner | 지혜인 |
| Reviewer | 김한승 (indicator standards), 이선진 (§5.1, BS01 input) |
| Evidence | [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) (MK01 adjustment and MK04 criteria) |
| Scope | Consumer interest indicators (MK01), seasonality and event interest (MK02), customer segment interest (MK03, optional), and sourcing briefing signals (MK04), as assigned in [TEAM_ROLES §4.4](../planning/TEAM_ROLES.md) |

> This draft records decisions made so far (issues #17 and #23; MK01 result review, 2026-12-07) and marks open items as **TBD**. v0.3 adds relative interest growth (§2.1) after the MK01 result table showed negative YoY growth for all 16 items; the evidence is in [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md). v0.4 records the §5.1 selection criteria, missing-input handling, and boundary-item label as decided with 이선진. v0.6 records the MK04a decisions in issue #65 (2026-12-08): the low-volume rule (§2), the rising start week and upcoming season (§3), the remaining three briefing signals (§5.2), and the removal of the top keyword buttons (§6).
>
> Market growth (BS01) and price volatility (BS02) are defined in BUSINESS_ANALYTICS (owner 이선진). This document only references them.

---

## 1. Interpretation Limits

These apply to every indicator and signal in this document ([PTS §12.2](../planning/PTS.md)).

- Search and shopping interest are **relative indices**. They are not sales, purchases, conversion, or market share.
- Wholesale settlement volume (BS01) describes the market as a whole. It is not the volume a retailer can sell.
- Indicators and signals describe **past trends**. They are not forecasts.
- In this document, missing values are written as **`-`** with a reason, as in BUSINESS_ANALYTICS (이선진). They are never filled with 0 ([PTS §8.3](../planning/PTS.md)). How missing values appear on screens and in API responses is decided in DESIGN and API_SPEC.
- Raw NAVER DataLab index values are not stored in this repository. Only derived indicators are published.
- The index reflects the interest of **online (NAVER) users**. Interest of consumers who buy directly at markets or supermarkets is not captured.
- Changes in how NAVER Shopping is used (from search to app-based recommendation) are reflected in the index. Since 2024, online agricultural sales (KOSIS) and NAVER commerce transaction value (NAVER IR) have grown while Shopping Insight clicks have fallen ([evidence §3](MARKETING_ANALYTICS_EVIDENCE.md)). This is why MK01 uses relative interest growth (§2.1).
- Clicks fell more among younger users, so items with younger buyers may appear to have lower interest than they do ([evidence §6](MARKETING_ANALYTICS_EVIDENCE.md)).

## 2. MK01 Consumer Interest Indicators

| Indicator | Definition | Period basis |
| --- | --- | --- |
| YoY interest growth (작년 대비 관심 증가율; v0.2 "interest growth") | (mean index, latest 3 months) / (mean index, same 3 months one year earlier) − 1 | Prior-year comparison |
| Interest growth vs. previous 3 months (직전 3개월 대비 관심 증가율; v0.2 "momentum") | (mean index, latest 3 months) / (mean index, preceding 3 months) − 1 | Prior-period comparison |
| **YoY relative interest growth** (작년 대비 상대 관심 증가율) | (1 + item's YoY interest growth) / (1 + median YoY interest growth of the items) − 1. See §2.1 | Prior-year comparison, against the item median |

Indicator names were changed on 2026-12-07 so that each name states its comparison period.

**Data and period** (decided 2026-12-03, issue #23):

| Item | Rule |
| --- | --- |
| Source | **Shopping Insight is primary** (one request per item; keywords and categories per [대표품목_키워드_v2.md](대표품목_키워드_v2.md), including the corrections in [대표품목_16개_확정안.md](대표품목_16개_확정안.md) §4). Search Trend bundles (with the reference keyword 양배추) are reference only |
| Latest 3 months | 2026-08 to 2026-10. The end month matches BS01's latest 12 months (2025-11 to 2026-10), so both inputs of the growth-with-interest signal (§5.1) end at the same month |
| Comparison periods | YoY interest growth: 2025-08 to 2025-10. Interest growth vs. previous 3 months: 2026-05 to 2026-07 |
| Unit | Existing weekly series aggregated to months. A week that spans two months belongs to the **month of its start date** (for example, the week of 10/26–11/1 is October). The monthly value is the mean of its weekly values |
| Two-keyword items | Items with two Shopping Insight keywords in one request (포도: 포도 + 샤인머스캣; 감귤: 감귤 + 귤) are **summed per week** before monthly aggregation, as in [대표품목_키워드_v2.md](대표품목_키워드_v2.md) §2. Both keywords share one scale because they come from the same request. 샤인머스캣 is also kept as a separate reference trend. 고추 uses 건고추 only |
| Data handling | Weekly data collected 2026-12-07 by the data repository collector (data PR #14; 2017-07-31 to 2026-10-26 weeks). The MK01 values are identical to the earlier 2026-11-26 collection (delivered by 김민지 on 2026-12-03), checked on 2026-12-08 (data PR #23). Raw values are kept locally, not in any repository; only the calculation script and derived indicators are shared |

**Why interest growth uses the prior year.** A prior-period comparison rises whenever a season starts (for example, strawberry search in December is always higher than in September–November). Comparing with the same months one year earlier removes this seasonal effect.

**Comparability (DA1).** DataLab scales each request to its own maximum. Both periods of a ratio must come from the same request so that they share one scale.

**Low-volume rule** (decided 2026-12-08, issue #65; 지혜인, confirmed by 이선진). When the comparison base is very small, a growth ratio swings widely (for example, 2 → 6 is +200%).

| Item | Rule |
| --- | --- |
| Condition | The mean index of a growth indicator's **base period** (3 months) is below **25% of the same item's mean over the 12 months before the base period** (the 12 months do not include the base period). Checked separately for each indicator. For 2026-08–10: YoY base 2025-08–10 against 2024-08–2025-07; vs. previous 3 months base 2026-05–07 against 2025-05–2026-04 |
| Effect | The value gets `caution` (low volume). The value is **kept**, and selection in §5.1 does not change. A YoY `caution` carries over to the item's relative interest growth (§2.1). The interest surge signal applies the same rule to its own base period (§5.2.1) |
| Display | Only in [근거 보기], for example: 관심도가 평소보다 낮은 시기와 비교해서 값이 크게 흔들릴 수 있어요 (wording in PRD) |
| Why relative to the item | DataLab sets each item's highest week to 100, so current values of all items are small. An absolute threshold would drop close to half of the 16 items |

2026-08–10 result: YoY — 미나리, 사과, 참외; vs. previous 3 months — 단감, 감귤. Issue #65 reported 참외 only for YoY because that calculation used the 12 months including the base period; the rule above was confirmed in the PR #74 review (2026-12-08). Results at 20% and 30% are in [evidence §11.5](MARKETING_ANALYTICS_EVIDENCE.md). Ratios between index values are not published (§1); only the rule and the flagged items are recorded.

### 2.1 Relative interest growth

Decided 2026-12-07 (지혜인) after the MK01 result table. Evidence: [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) §2–§6.

**Why.** YoY interest growth was negative for all 16 items in 2026-08–10 (−15.2% to −50.4%; median −36.9%), and no item had risen in 2025 or 2026. Over the same period online agricultural sales and NAVER commerce transaction value grew, and DataLab category statistics show the decline across categories. The shared decline is read as a platform effect (§1), not a fall in consumer interest. Relative growth uses that shared decline as the baseline.

| Item | Rule |
| --- | --- |
| Formula | (1 + item's YoY interest growth) / (1 + median YoY interest growth of the items) − 1 |
| Median | Uses items with a YoY value |
| Minimum items | Computed only when **at least three quarters of fruit items and three quarters of vegetable items** have a value (currently 6 of 8 each). Fruit and vegetables declined differently (medians −46.4% and −32.4%), so the rule also limits one-sided bias. Otherwise all relative values are `-` with the reason "not enough items to compare" |
| Low volume | If an item's YoY interest growth has `caution` (§2), its relative interest growth has `caution` too (for example, 2026-08–10: 미나리, 사과, 참외). `caution` items **stay in the median**: the median moves little when one value swings, while dropping items moves it (evidence §4.1) |
| Original value | YoY interest growth is still computed and kept. On screens it appears only in [근거 보기] (§6) |
| Validation | An **age-adjusted relative growth** (relative growth per age group, 20s–60s, weighted by the item's age mix) is computed for validation only. If an item whose two ranks differ widely becomes a signal candidate, it is flagged. Not shown on screens |

2026-08–10 results and the age-adjusted comparison are in the evidence document (§4, §6.2). Interest growth vs. previous 3 months is not adjusted; it is revisited when the interest surge signal (§5.2) is specified.

## 3. MK02 Seasonality and Event Interest

The seasonal index and holiday (event) alignment are not yet specified. The alignment method is decided after the first demonstration (12/18); its input, the special-day date table with the 21 days before 설날 and 추석 (`dim_date.csv`), is in the data repository (`scripts/kasi/`, DATA_SPEC §4.6; data PR #54, issue #49). This section records the **rising start week**, which the upcoming-season signal (§5.2) and the Product Intelligence timing display share.

| Item | Rule |
| --- | --- |
| Definition | A week in which the weekly seasonal index exceeds 100 and stays above 100 for **two consecutive weeks** ([대표품목_키워드_v2.md](대표품목_키워드_v2.md) §6, decided 2026-12-01), after a quiet period: the previous week is at or below 100, and at least 4 of the previous 6 weeks are at or below 100. Weekly seasonal index = weekly Shopping Insight clicks (search volume for search-basis items) ÷ the 53-week mean centered on that week × 100 |
| Basis | **Earlier signal first, where supported** (decided 2026-12-09 by 지혜인). The signal is a review candidate, so a missed preparation window costs more than an early check. Shopping Insight by default; **search** for items where search rises earlier under the [대표품목_키워드_v2.md](대표품목_키워드_v2.md) §6 conditions (leads 1–4 weeks, correlation ≥ 0.6, +0.05 over same week): **단감** (search, about 2 weeks earlier); **마늘** (§6 boundary item; backtest 2024–2025 ±2 weeks: search 2/2, Shopping 2/2, so the earlier basis is used); **고추** ('햇고춧가루' season signal; Shopping until that series is collected). Search is not used for all items: for the others search does not lead (same-week correlation is highest) and adds search-term noise, which would make start weeks less stable. Every item also shows its search start week as a reference in [근거 보기] (§6 step 4). Evidence: [evidence §11.6](MARKETING_ANALYTICS_EVIDENCE.md) |
| Exclusions | Shopping: anomaly periods and issue weeks; search: issue weeks (including 양파 search-term noise) and 미나리 2021. All were decided on 2026-12-01 ([대표품목_16개_확정안.md](대표품목_16개_확정안.md) §4) and are applied as fixed lists of weeks |
| Latest 26 weeks | The centered 53-week mean cannot be computed for the latest 26 weeks, so a rising start enters the count **about 26 weeks after it happens**, not only once its year has ended (currently 9 years with an index). A newer weekly collection can therefore add this year's start and change the number of years in the main-season window, and sometimes the typical start week (for example, 마늘 and 복숭아 from the 2026-12-07 to the 2026-12-15 collection; start weeks unchanged; data PR #94). `mk02_onset.csv` is rebuilt with every data refresh (main #171) |
| Main season | Some items have several rising starts in a year. The main season is the ±3-week window (continuing across the year end) that contains a rising start in the **most years**. Each year counts once, with its first start in the window. If windows tie, the window whose median start is closest to its center is used, then the earliest (for example, 미나리: windows centered on weeks 3 and 4 both have 6 years; week 4 is centered on its starts) |
| Typical start week | **Median** of the rising start weeks in the main-season window, as an integer ISO week. If the median falls between two weeks (even number of years), the **earlier** week is used (for example, 수박 17–18 → 17): the upcoming-season signal gives preparation time, so it errs early (decided 2026-12-09 by 지혜인, data PR #27) |
| Items without a stable start | If fewer than half of the years have a rising start in the main-season window, the item has no typical start week and is excluded from the upcoming-season signal. Currently 무 and 양파 (4 of 9 years each). 대파 (5 of 9 years) was excluded in issue #65 and is included under this rule (PR #74 review, 2026-12-08) |
| Same value | The Product Intelligence seasonality calendar uses the same typical start week (fe DESIGN §8.5). Screens show it as a month and week, for example `10월 넷째 주`, taken from the Thursday of that ISO week (display only; the value stays the ISO week) |

Current typical start weeks are in [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) §11.3. Output: `mk02_onset.csv` from the data repository script `make_mk02_onset.py` (data PR #31; columns in data DATA_SPEC §5.5).

**Interest season vs. shipping season.** The rising start week is a **demand-side** value (when consumers start looking for the item). The shipping season and its last month (the "제철" and "제철 끝물" badges, §5.2.1) are **supply-side** values from BS02 (`bs02_shipping_season.csv`, [BUSINESS_ANALYTICS §4.10](BUSINESS_ANALYTICS.md); owner 이선진). The two are kept separate on screens (§6).

**Seasonality on screens in the first demonstration (decided 2026-12-10 by 지혜인, fe issue #19).** The API returns no interest time series, weekly or monthly (API_SPEC §1 Restricted data), and the seasonal index above is not yet specified. So the first demonstration (12/18) shows no interest trend line, no monthly seasonal index chart, and no sparklines. Seasonality is shown as a **seasonality calendar** in Product Intelligence (fe DESIGN §8.5): the typical start week (this section), the BS02 shipping months, and the latest 12 months of the BS02 monthly price index, all values that already exist. **Whether a monthly interest curve (seasonal index) may be published is decided after the first demonstration**, with the holiday alignment above: it needs an exception to §1 (ratios between index values are not published) and a check of the NAVER DataLab terms.

## 4. MK03 Customer Segment Interest (optional)

Not yet specified. Adopted only if schedule allows (TEAM_ROLES P2).

## 5. MK04 Sourcing Briefing Signals

Signals reuse approved indicators from MK01, MK02, BS01, and DQ01. They do not recalculate those indicators and are **not grades** (Sourcing Grade is defined in [PTS §8](../planning/PTS.md) and ANALYTICS).

### 5.1 Growth with interest (거래 성장·관심 우위)

Decided 2026-12-02 in issue #17 (proposal by 지혜인; agreed by 이선진 and 김민지; summarized by 김한승).

| Input | Definition | Owner |
| --- | --- | --- |
| Market growth | Settlement volume, latest 12 months vs. prior 12 months (BS01; issue #11) | 이선진 |
| Interest | **YoY relative interest growth** (MK01, §2.1); v0.2 used YoY interest growth | 지혜인 |

- **Interest growth vs. previous 3 months is not used** in this signal. It includes seasonal effects.
- **A 3-month market growth is not used.** Off-season months of seasonal items have near-zero settlement volume, short periods are more exposed to erroneous trades, and it would conflict with the confirmed BS01 value.
- The signal reads the BS01 and MK01 result tables as published. If BS01 is recalculated, the signal follows the updated table.
- Briefing signals and the Product Intelligence screen use the same indicator values.
- **Missing inputs** are written as `-` with a reason (§1), never filled with 0. Example: 고추 market growth is `-`, with the reason "건고추는 도매시장 경유 거래가 적어(연 약 540톤) 시장 규모를 나타내지 못함". A proposal to drop items with a missing input from this signal was rejected (issue #17, 2026-12-02).

**Selection rules** (decided 2026-12-07 by 지혜인 and 이선진; evidence [§7](MARKETING_ANALYTICS_EVIDENCE.md)):

| Rule | Content |
| --- | --- |
| Condition | Market growth > 0 **and** YoY relative interest growth > 0. Because market growth is an absolute value, candidates fall away in years when markets shrink |
| Display | Up to 3 qualifying items, ordered by relative interest growth. If none qualify, the signal is empty with the empty-signal notice ([PRD](../planning/PRD.md) §3) |
| Missing input | An item with a `-` input is not a card candidate. It is listed in the signal's [근거 보기] as an "item that cannot be judged", with the remaining value and the reason (for example, 고추). This keeps the item visible as required by issue #17 and reads `status` and `na_reason` from the BS01 file (BUSINESS_ANALYTICS v0.2 and later) |
| Boundary item | If a card item's market growth or relative interest growth is **below +3 pp**, [근거 보기] adds a "boundary item" note (for example: 경계 품목 · 값이 0에 가까워 다음 계산에서 바뀔 수 있어요; wording in PRD). The label does not change the selection and is not shown on the card face. The 3 pp threshold reflects observed variation: the item median moves 1–2 pp on average (up to 2.5 pp with 14 items) when items are missing, and BS01 values moved 1–4 pp when scope rules changed in issue #11 |

2026-08–10 result: 양파, 미나리, 무 (same with age-adjusted interest); 무 carries the boundary-item note (market +2.5%); 미나리 carries the low-volume note (§2); 고추 is listed as an item that cannot be judged.

### 5.2 Other signals

The briefing detail tab lists four signals ([proposal v5.2 §4-2](../proposal/proposal_v5.2.md)). The other three were decided on 2026-12-08 in issue #65 (proposal by 지혜인; confirmed by 이선진; DQ01 handling and publication of derived figures confirmed by 김민지). Evidence: [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) §11.

| Signal | Indicators | Section |
| --- | --- | --- |
| Interest surge (관심 급상승) | Weekly interest vs. usual years, relative to the 16 items (MK01 data) | §5.2.1 |
| Upcoming season (다가오는 시즌) | Typical rising start week (MK02, §3) | §5.2.2 |
| Growth with interest (거래 성장·관심 우위) | BS01, MK01 (§2.1) | §5.1 |
| Evidence gap (근거 보강 필요) | DQ01, other signals, Sourcing Grade | §5.2.3 |

The proposal examples (top interest growth vs. previous 3 months; top seasonal index for the next 3 months; all items with missing evidence) are not used. Each picks up yearly repeated season starts, items already in season, or the same items every week ([evidence §11.1](MARKETING_ANALYTICS_EVIDENCE.md)).

#### 5.2.1 Interest surge (관심 급상승)

| Step | Rule |
| --- | --- |
| Reference week | The latest **complete** week (`partial_week = 0`). A partly collected week is not used in weekly signals. Signals are computed once after each week ends, as early as the collection schedule allows (with 김민지). Monthly MK01 aggregation (§2) still keeps a partial week in its month |
| 1. Against usual years | Each item's weekly interest ÷ its mean in the **same ISO week ±1 week of the past 3 years** (up to 9 weeks). The ±1 week continues across the year end (week 1 uses the last week of the previous year); week 53 is matched to week 52 in years without week 53. Anomaly periods and issue weeks are excluded ([대표품목_키워드_v2.md](대표품목_키워드_v2.md) §6). With **fewer than 4** remaining weeks, the step-1 value is `-` ("예년 비교값 부족"): the item is not a candidate that week, and the week is left out of its 12-week mean in step 3 |
| 2. Against other items | Step 1 ÷ the **median of the 16 items** for that week. All items are below their usual years because of the platform effect (§1). The median follows the §2.1 minimum-item rule (at least three quarters of fruit and of vegetables). If the reference week fails it, no surge is computed that week, with the "surge not computed" notice ([PRD](../planning/PRD.md) §3); a failing week in the preceding 12 weeks is left out of the mean. 2025-02 to 2026-10: no week failed (at least 7 of 8 in each group) |
| 3. Sudden change | **Mean of the latest 2 weeks ÷ mean of the preceding 12 weeks ≥ 1.6** |
| Low volume | `caution` when the mean index of the **preceding 12 weeks** is below 25% of the item's mean over the 52 weeks before them (§2 rule applied to this signal's base period). `caution` items are excluded |
| Display | Up to 3 items, highest step-3 value first. If none qualify, the empty-signal notice ([PRD](../planning/PRD.md) §3; one wording for every signal) |
| Output | `mk_weekly_surge_<reference week>.csv` from the data repository script `make_mk_weekly_surge.py` (data PR #35; columns in data DATA_SPEC §5.6) |
| Shipping-season badge | Each card gets a badge from the BS02 shipping season (`bs02_shipping_season.csv`) for the current month: **"제철"** within the shipping season, **"제철 끝물"** in its last month. Items outside their season and year-round items get no badge; no "season ended" label is shown (agreed verbally by 이선진, 2026-12-08). Badges do not change selection, except that if more than 3 items qualify, items without "제철 끝물" are filled first. Shipping seasons are defined in [BUSINESS_ANALYTICS §4.10](BUSINESS_ANALYTICS.md) (BS02; rules decided in issue #72 on 2026-12-08: KAMIS shipping months for the six seasonal fruits; settlement monthly volume for year-round KAMIS items, currently giving 수박 only). `bs02_shipping_season.csv` (이선진, 2026-12-08, issue #72): **seven items** can carry a badge, the six seasonal fruits and 수박 (5–7월); 고추 is `na` and gets no badge. A season that spans the year end has a start month later than its end month (딸기 12–5월; 감귤, 단감 10–2월). Settlement-based values are confirmed with the official monthly volume (data PR #24, BS01 rules applied); the result is unchanged from the earlier totals (이선진, 2026-12-08) |

- Step 3 is needed because step 2 alone keeps picking items that **declined less** (for example, 무 and 마늘) for months, which overlaps with growth with interest.
- Screens must not say "n times usual years": the step-1 values of all items are below 1. Copy states the relative basis (for example, 다른 품목보다 갑자기 늘었어요).
- The threshold 1.6 and each item's step-3 multiple (for example, 1.9배) are derived indicators and may be published (김민지, 2026-12-08). Weekly raw values, past-year same-week means, and other intermediate values are not published in documents, screens, or logs. Publishing an item's weekly series as a chart needs a separate decision.
- Result for the latest complete week (2026-10-19; the week of 10/26 is partial): 미나리, 수박, 양파. No badge applies (수박 is outside its shipping season). The year-end continuation in step 1 adds a few 대파 weeks that the local calculation left out; the signal script rechecks §11.2 of the evidence.
- **Boundary item** (decided 2026-12-08 by 지혜인 and 이선진). Selection uses 1.6 as is. A card item with a step-3 value **from 1.6 to below 1.7** gets a "boundary item" note in [근거 보기] only, as in §5.1 (for example: 경계 품목 · 기준(1.6배)에 가까워 다음 주 계산에서 빠질 수 있어요; wording in PRD). Results are computed once per week and fixed for that week, so an item can only enter or leave at the weekly update. Many weeks fall in this band (weeks with a signal drop from 51% at 1.6 to 32% at 1.7; [evidence §11.2](MARKETING_ANALYTICS_EVIDENCE.md)).
- **Recheck:** how often items enter and leave week to week has not been measured. When the signal script is written in the data repository, count these changes over the evaluation weeks. If they are frequent, reconsider separate entry and exit thresholds (for example, enter at 1.6 and stay until below 1.4).

#### 5.2.2 Upcoming season (다가오는 시즌)

| Item | Rule |
| --- | --- |
| Condition | The item's typical rising start week (§3) is **1–12 weeks ahead** of the current week |
| Display | Up to 3 items, nearest first. Within 4 weeks: "지금 준비"; later: "n주 뒤 시작" (wording in PRD) |
| Excluded | Items without a stable start week (§3; currently 무, 양파) |
| [근거 보기] | The typical rising start week and the **shipping months** (shipping start–end, BS02 `bs02_shipping_season.csv`). This shows the preparation time between interest and shipping. Year-round items (`season_type = year_round`) show "연중 출하" instead of months; `na` items show their `na_reason`. The Product Intelligence shipping months use the same BS02 values (the product-search "shipping period" filter was dropped with the Discovery screen, main #82) |

- The card is based on **interest**, not shipping (이선진, 2026-12-08): interest rising before shipping gives the MD time to prepare.
- **No shipping-season badge** on this card (decided 2026-12-08 by 지혜인 and 이선진). Most items are before their shipping season, and a "제철" badge on an item whose interest has not yet risen would conflict with the card copy. Shipping information appears only as the shipping months in [근거 보기].
- The 12-week range matches [대표품목_키워드_v2.md](대표품목_키워드_v2.md) §6, where leads longer than 4 weeks are left to this signal.
- Result as of 2026-12-08: 미나리 (about 6 weeks ahead; shipping: 연중 출하), 참외 (about 11 weeks ahead; shipping: 3–8월).

#### 5.2.3 Evidence gap (근거 보강 필요)

An item is listed if any of the following apply. Each item shows one line saying what is missing.

1. The item is in another signal this week, and the DQ01 status of an indicator that signal uses is `partial` or `insufficient`.
2. Another signal lists the item as an **item that cannot be judged** (for example, 고추 in growth with interest: market growth is `-`).
3. The item's Sourcing Grade is N/A ([PTS §8](../planning/PTS.md)).

- Shown in the briefing detail tab only. No limit on the number of items.
- Off-season KAMIS gaps of seasonal fruit are **normal missing values** (`not_applicable`) and do not lower the evidence status (김민지; DATA_SPEC v0.2 §7, `not_applicable`). This follows BS02, which separates "출하 기간 아님" from "조사 가격 없음" and "평년 기준 없음".
- Rule 1 applies from DQ01 (data PR #43 merged 2026-12-10; DATA_SPEC v0.2 §7, `dq01_evidence_status`) and rule 3 once SG01 grades are available; until then rules 1 and 2 apply. Current result (DQ01 `--as-of 2026-12-09`, cards in §5.1–§5.2.2): 고추 (rule 2: growth with interest, market growth `-`) and 미나리 (rule 1: growth with interest, `mk01_rel` `partial` from the low-volume rule). No other card item has a `partial` or `insufficient` indicator that its signal uses (interest surge `mk_weekly`, upcoming season `mk02_onset`: all `sufficient`).

## 6. Briefing Copy (input to PRD and DESIGN)

Screen layout follows [proposal v5.2 §4-2](../proposal/proposal_v5.2.md) [회의 결정]: the top of the AI Sourcing screen shows a one-line "이번 주 AI 요약", **without a separate "소싱 브리핑" guidance line**. Signals are listed in the **briefing detail tab** below. Final wording is decided in PRD and layout in DESIGN; this section records the copy and principles that MK04 hands over.

**Top keyword buttons removed** (decided 2026-12-08, issue #65; agreed by 김민지, 김한승, 이선진). The three keyword buttons in the question box are not shown. The item name on each signal card opens its detailed analysis screen, so the same item no longer appears three times (buttons, cards, detail tab), and the card shows why the item was selected. This differs from approved proposal v5.2 §4-2 ("Show three key keywords as buttons"); a new proposal version (v5.3) and the master version are requested from the proposal owner (김민지) in issue #73.

The tab header, ⓘ detail, and [근거 보기] link were accepted by 김한승 (2026-12-02) as meeting the TEAM_ROLES "review signal — not a purchase recommendation" requirement. The signal card text is a proposal.

| Location | Copy | Visibility |
| --- | --- | --- |
| Briefing detail tab header | 데이터를 근거로 찾은 이번 주 후보예요. 지금까지의 흐름이라, 앞으로의 판매와는 다를 수 있어요. | Always shown in the tab |
| ⓘ detail | 검색 관심도와 도매 거래량은 판매량이 아니에요. 그래서 이 목록은 구매 추천이 아니라, 살펴볼 후보예요. | On request |
| Signal card (growth with interest) | Card name **거래 성장·관심 우위**. 거래가 늘고, 관심도 다른 품목보다 높아요 · 지난 1년 도매 거래량이 작년보다 늘었고, 최근 3개월 관심도도 다른 품목보다 높아요. | Per card |
| Signal card link | [근거 보기] — shows the indicators, sources, and periods that triggered the signal | Per card |
| [근거 보기] note on interest (proposal) | Shows the original YoY interest growth with a short note, for example: 16개 품목 모두 작년보다 클릭이 줄었어요(평균 −36.9%). 네이버 쇼핑 이용 방식이 바뀐 영향으로 보여, 다른 품목과 비교한 값으로 판단해요. | In [근거 보기] |

- **Relative interest on screens (decided 2026-12-07).** Cards and briefings use relative interest growth and state the comparison basis ("다른 품목보다"); they do not say interest "grew" from the prior year. The original YoY value appears only in [근거 보기]. The API returns both values (API_SPEC, issue #14). The card copy above changed from v0.2 ("작년 같은 때보다 높아요") for this reason.

- **Interest names on screens (decided 2026-12-10 by 지혜인).** The two interest values are named by the question each answers, with the period in the name: **지속 관심 (3개월)** = MK01 relative interest growth (§2.1; footnote "작년 이맘때보다 · 다른 품목 대비") and **급상승 관심 (2주)** = the MK04 interest-surge multiple (§5.2.1; shown as `직전 12주의 n배` at 1.6 or more, `급상승 아님` below, `저검색량` when `caution`; footnote "직전 12주보다 · 다른 품목 대비"). Used in Product Intelligence, Candidate Comparison, and reports (fe DESIGN §14.3–§14.4, fe PR #26). Screens do not show NAVER DataLab index values (§1), and the change against the previous 3 months (`interest_growth_prev3m_pct`) is not used in screen judgments, because it rises whenever a season starts (§2); it appears only in the evidence trace.

- **Same principle for the top area.** "검토 신호 — 구매 추천 아님" also applies to the AI summary line (proposal v5.2 §4-2). The AI summary only restates signal and indicator results and does not create numbers.
- **Interest vs. shipping words (decided 2026-12-08, issue #65).** Signal cards (interest surge, upcoming season) are based on interest (demand). "제철" and "끝물" refer only to the BS02 shipping season (supply) and appear only as the shipping-season badges (§5.2.1) and the shipping months in [근거 보기]. Card copy does not use "제철"; for example, "곧 제철이 시작돼요" becomes "곧 찾는 사람이 늘어나는 시기예요" (final wording in PRD).
- **Badge explanation (proposal).** Each badge explains itself on request (ⓘ or tooltip; layout in DESIGN, final wording in PRD), so the badge is not read as an interest result:

| Badge | Explanation (proposal) | Shown when |
| --- | --- | --- |
| 제철 | 지금이 이 품목이 많이 출하되는 시기예요. 도매시장 출하 기록으로 정했고, 관심도와는 따로 봐요. | The current month is within the item's shipping season |
| 제철 끝물 | 이번 달이 출하 시기의 마지막 달이에요. 다음 달부터 출하가 크게 줄어요. | The current month is the last month of the shipping season |

The [근거 보기] of a badged card shows the shipping months (for example, 출하 시기: 5–7월 for 수박) and the source (KAMIS shipping months, or settlement monthly volume for year-round KAMIS items).

| Screen wording | Indicator | Data | Meaning |
| --- | --- | --- | --- |
| Upcoming season card ("n주 뒤 시작") | Typical rising start week (MK02, §3) | NAVER Shopping clicks | When consumers start looking for the item |
| Interest surge card | Interest vs. usual years (§5.2.1) | NAVER Shopping clicks | Consumer interest rose suddenly |
| "제철" and "제철 끝물" badges; shipping months in [근거 보기] | Shipping season (BS02) | KAMIS shipping months and settlement monthly volume | When the item is shipped, and its last month |

- **Periods.** The evidence view states that the two indicators cover **different periods** (market growth 12 months; interest growth latest 3 months). Screen dates are shown in 3-month units (meeting action item); the format is decided in PRD.
- **Avoid:** 예측 (signals are past trends); 보장, 책임, 참고용일 뿐 (disclaimer tone); 추천 품목, 유망, 지금 사야 할 (reads as a purchase recommendation); 수요, 판매 증가 (indices and wholesale volume are not sales); a growth figure without what grew and over which period.

---

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-02 | 지혜인 | Initial draft: interpretation limits; MK01 interest growth and momentum definitions; MK04 growth-with-interest signal (issue #17); N/A display; briefing screen copy (header and ⓘ accepted by 김한승, card text proposed); open items marked TBD |
| 0.2 | 2026-12-03 | 지혜인 | §2 data and period (issue #23): Shopping Insight primary and Search Trend reference; latest 3 months 2026-08 to 2026-10 aligned with BS01; weekly-to-monthly rule by week start date; two-keyword items summed per week (포도, 감귤); data handling. Missing-value notation changed from N/A to `-` to match BUSINESS_ANALYTICS (§1, §2, §5.1); screen and API display left to DESIGN and API_SPEC. Aligned with proposal v4.5 §4-1: §5.2 lists the four briefing signals; §6 moves the header copy to the briefing detail tab, applies the review-signal principle to the AI summary and keyword buttons, and leaves final wording to PRD and layout to DESIGN |
| 0.3 | 2026-12-07 | 지혜인 | After the MK01 result table (all 16 items negative YoY): indicator names state their comparison period (§2); §2.1 adds YoY relative interest growth, the minimum-item rule (three quarters of fruit and of vegetables), and age-adjusted relative growth for validation; §1 adds three interpretation limits (online users only, NAVER usage shift, younger users); §5.1 uses relative interest and records proposals for open items 1 and 2 (to be confirmed with 이선진 on 2026-12-09); §5.2 and §6 follow the new names; §6 card copy says "다른 품목보다" and the original value moves to [근거 보기]. Evidence in new [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) |
| 0.4 | 2026-12-07 | 지혜인 | §5.1 open items 1 and 2 decided with 이선진 (selection condition, display limit, missing-input handling) and recorded as a rules table; boundary-item label added (below +3 pp, shown only in [근거 보기]; suggested in the #49 review); §5.2 status updated. Low-volume rule remains open |
| 0.5 | 2026-12-08 | 지혜인 | §2 data handling: weekly DataLab collection date set to 2026-12-07 (data repository collector); MK01 values checked identical to the 2026-11-26 collection (data PR #23 review, 김민지). No rule or value changed |
| 0.6 | 2026-12-08 | 지혜인 | MK04a decisions (issue #65; confirmed by 이선진, 김민지; keyword-button removal agreed by 김민지, 김한승, 이선진): §2 low-volume rule (`caution` below 25% of the item's prior 12-month mean; value kept); §3 rising start week and typical start week (MK02 seasonal index still open); §5.2 interest surge (1.6×; "제철" and "제철 끝물" badges from the BS02 shipping season, no badge after the season, agreed verbally with 이선진), upcoming season (1–12 weeks), evidence gap (three rules; off-season KAMIS gaps are normal missing values); §5.1 open item closed; §5.2.1 boundary-item note (1.6 to below 1.7) and recheck of week-to-week changes; §5.2.2 no badge on upcoming-season cards; §6 top keyword buttons removed (proposal v5.3 requested in issue #73) and interest vs. shipping wording; proposal references updated from v4.5 to v5.2. Evidence in [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) §11. PR #74 review (김한승): low-volume reference stated as the 12 months before the base period (YoY result now 미나리, 사과, 참외); YoY `caution` carries to relative growth, items stay in the median (§2.1); §3 quiet-period condition, past years only, main-season window, 대파 included; §5.2.1 reference week = latest complete week, step-1 range (±1 week across the year end, at least 4 weeks), step-2 minimum items, surge low-volume rule on the preceding 12 weeks; latest result 미나리, 수박, 양파 (week of 10/19). BS02 shipping season applied (`bs02_shipping_season.csv`, issue #72): badges for seven items (six seasonal fruits and 수박), seasons spanning the year end, "연중 출하" and `na_reason` in [근거 보기]; settlement values confirmed with the official monthly volume (data PR #24, BS01 rules applied; result unchanged) |
| 0.7 | 2026-12-09 | 지혜인 | §3 typical start week: integer ISO week; the earlier week when the median falls between two weeks (data PR #27, `mk02_onset.csv` format). No other rule changed |
| 0.8 | 2026-12-09 | 지혜인 | §3 basis: earlier signal first where supported; search basis for 단감, 마늘 (backtest), and 고추 ('햇고춧가루', after collection); search start week as a reference for every item; exclusions applied as fixed lists of decided weeks; tie rule for the main-season window. Typical start weeks: 단감 39 → 37, 마늘 20 → 18; others unchanged. Evidence §11.3 and §11.6 |
| 0.9 | 2026-12-09 | 지혜인 | Follow-ups from issue #75 and main #82: empty-signal and surge-not-computed notices follow PRD §3 (§5.1, §5.2.1); §5.2.3 rule 1 starts with DQ01 and rule 3 with SG01; links to BUSINESS_ANALYTICS §4.10 (§3, §5.2.1); output files `mk02_onset.csv` (data PR #31) and `mk_weekly_surge_<reference week>.csv` (data PR #35) with data DATA_SPEC §5.5–§5.6; §5.2.2 shipping months shown in Product Intelligence instead of a product-search filter (main #82). No rule or value changed |
| 0.10 | 2026-12-10 | 지혜인 | Dates after the schedule change (main #91): §5.2.3 rule 1 now applies with DQ01 (data PR #43, DATA_SPEC v0.2 §7); current result 고추 (rule 2) and 미나리 (rule 1), checked against `dq01_evidence_status`. §3: holiday alignment decided after the first demonstration; input in data `scripts/kasi/` (data PR #54). No rule changed |
| 0.11 | 2026-12-10 | 지혜인 | Screen decisions (fe issues #19, #21; fe PRs #26, #27): §3 seasonality in the first demonstration is the seasonality calendar (typical start week, BS02 shipping months, latest 12 months of the price index); no interest trend, seasonal index chart, or sparklines; publishing a monthly interest curve is decided after the first demonstration (§1 exception, DataLab terms); typical start week shown as month and week from the ISO week's Thursday. §6 screen names 지속 관심 (3개월) and 급상승 관심 (2주); no DataLab index values on screens; previous-3-month change only in the evidence trace. No rule or value changed |
| 0.12 | 2026-12-16 | 지혜인 | Growth-with-interest wording (main #152; 이선진 comment, agreed by 김한승 and 지혜인): card name 거래·관심 동시 성장 → **거래 성장·관심 우위** (§5.1, §5 table), card and summary sentence 거래와 관심이 함께 늘고 있어요 → 거래가 늘고, 관심도 다른 품목보다 높아요 (§5 copy). The old wording read as interest growing from last year, against the §2.1 rule (2026-12-07): interest is relative to other items. No rule or value changed |
| 0.13 | 2026-12-21 | 지혜인 | §3 "Past years only" row corrected and renamed "Latest 26 weeks": a rising start counts about 26 weeks after it happens, not only after its year ends, so a newer collection can change the years in the main-season window (마늘, 복숭아 from the 12/07 to the 12/15 collection; data PR #94); `mk02_onset.csv` is rebuilt with every refresh (main #171). Matches the data script description (data PR #98). No rule or value changed |
