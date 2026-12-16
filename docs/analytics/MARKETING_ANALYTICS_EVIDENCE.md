# fresh-adventure — Marketing Analytics Evidence: MK01 Interest Adjustment and MK04 Signal Criteria

| Item | Value |
| --- | --- |
| Document | MARKETING_ANALYTICS_EVIDENCE.md |
| Status | DRAFT |
| Version | 0.8 |
| Date | 2026-12-16 |
| Document owner | 지혜인 |
| Reviewer | 김한승 (indicator standards), 이선진 (BS01; MK04 growth-with-interest signal) |
| Approved by | — |
| Approval date | — |
| Parent | [MARKETING_ANALYTICS.md](MARKETING_ANALYTICS.md) v0.8 §2 (MK01), §3 (MK02), §5 (MK04) |
| Item labels | [MVP.md](../planning/MVP.md) §2.1 |

> This document collects the evidence behind the MK01 and MK04 decisions recorded in MARKETING_ANALYTICS v0.3. MARKETING_ANALYTICS remains the canonical source for indicator definitions; this document does not redefine them.
>
> - No NAVER DataLab index values are included. Figures below are **growth rates and correlations computed within a single DataLab request** (derived indicators). Ratios between index values (for example, between categories) are described in words only (§3.4).
> - The cause in §3 is a **hypothesis supported by several sources**. NAVER does not publish the exact click scope of Shopping Insight.
> - Decisions 3, 4, and 6 in §8 were decided with 이선진 (BS01 owner) on 2026-12-07.

---

## 1. Summary

- Computed with the MARKETING_ANALYTICS v0.2 §2 formula, **year-over-year interest growth is negative for all 16 items** (−15.2% to −50.4%; 2026-08–10 vs. 2025-08–10).
- Over the same period, online sales of agricultural, livestock, and fishery products grew **+12.4%** (KOSIS), and NAVER's own commerce transaction value grew **+6% to +15%** a year (NAVER IR). In DataLab category statistics, agricultural products did not fall more than other categories.
- The decline is therefore read as an effect of **NAVER Shopping's shift from search to app-based recommendation**, which reduces the clicks Shopping Insight records, rather than a fall in consumer interest.
- **Decision:** use **relative interest growth** (each item compared with the median of the 16 items). An **age-adjusted relative interest growth**, which removes differences in buyer age mix, is computed for validation only.

---

## 2. Problem: All 16 Items Negative

### 2.1 MK01 results (MARKETING_ANALYTICS v0.2 §2 formula)

| Item | YoY interest growth | Interest growth vs. previous 3 months |
|---|---|---|
| 양파 Onion | −15.2% | −10.6% |
| 고추 Dried red pepper | −22.3% | +305.7% |
| 단감 Sweet persimmon | −24.2% | +1136.2% |
| 마늘 Garlic | −25.5% | −38.6% |
| 배추 Cabbage | −31.7% | +164.9% |
| 미나리 Water dropwort | −33.1% | −10.1% |
| 무 Radish | −34.9% | +67.9% |
| 감자 Potato | −36.1% | −63.6% |
| 포도 Grape (+ Shine Muscat) | −37.7% | +41.4% |
| 감귤 Tangerine (+ 귤) | −41.1% | +218.3% |
| 사과 Apple | −45.9% | +38.7% |
| 복숭아 Peach | −47.0% | −26.6% |
| 대파 Korean leek | −48.3% | +1.1% |
| 참외 Korean melon | −49.4% | −79.6% |
| 수박 Watermelon | −49.9% | −67.1% |
| 딸기 Strawberry | −50.4% | +13.8% |

- Indicator names follow the 2026-12-07 decision (§8, decision 0): "YoY interest growth" (작년 대비 관심 증가율; v0.2 "interest growth") and "interest growth vs. previous 3 months" (직전 3개월 대비 관심 증가율; v0.2 "momentum").
- The previous-3-months indicator shows season starts and ends directly (persimmon, tangerine, Korean melon). This matches the issue #17 decision not to use it in the growth-with-interest signal.

### 2.2 Is it repeated every year? (median of 16 items, Aug–Oct YoY)

| | 2019 | 2020 | 2021 | 2022* | 2023* | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|
| Median | +3.7% | +81.1% | −2.5% | (+114.8%) | (−47.2%) | −9.3% | **−62.2%** | **−36.9%** |
| Items up | 8/16 | 16/16 | 7/16 | 12/16 | 5/16 | 7/16 | **0/16** | **0/16** |

\* 2022–2023 comparisons overlap the Shopping Insight anomaly window (2022-06-13 to 2023-03-31, [대표품목_16개_확정안](대표품목_16개_확정안.md) §4) and are shown for reference only.

---

## 3. Cause Check

### 3.1 Within DataLab

| Check | Result |
|---|---|
| Search Trend (same 16 items) | All 16 negative, median −26%. Reference keyword 양배추 −38% |
| Shopping vs. search | Shopping clicks (−37%) fell more than search (−26%) |
| Device (Shopping Insight) | For 12 of 16 items, mobile fell more than PC (e.g., tangerine mobile −63% / PC −9%) |

### 3.2 KOSIS online shopping transaction value (agricultural, livestock, and fishery products; Aug–Oct YoY)

Sources: KOSIS 「온라인쇼핑몰 판매매체별/상품군별거래액」 (DT_1KE10071, collected by 이선진 on 2026-12-03) and 「취급상품범위별」 / 「운영형태별/상품군별거래액」 (2019-01 to 2026-10, downloaded 2026-12-07).

| Year | Total | Mobile | General malls | Specialty malls | Online-only | Online and offline | Shopping Insight clicks (16-item median) |
|---|---|---|---|---|---|---|---|
| 2024 | +10.7% | +13.5% | +11.0% | +8.4% | +11.7% | +4.4% | −9.3% |
| 2025 | +14.5% | +18.3% | +15.6% | +6.1% | +15.5% | +7.5% | **−62.2%** |
| 2026 | +12.4% | +17.3% | +15.0% | −10.2% | +18.5% | −36.3% | **−36.9%** |

- In 2020 (COVID-19), transaction value (+83.1%) and clicks (+81.1%) moved together. **From 2024 they move in opposite directions.**
- Growth came from **general and online-only malls** (91.8% and 93.7% of 2026 Aug–Oct value). Purchases did not move to specialty or online-and-offline (retailer) malls, which fell in 2026.
- Limits: values are nominal (price increases of 2–5% a year cannot explain the gap); the group includes livestock and fishery products; the survey covers about 1,100 online shopping operators, not NAVER alone.

### 3.3 NAVER IR commerce transaction value (YoY)

| Quarter | 2024 Q3 | 2024 Q4 | 2025 Q2 | 2025 Q3 | 2025 full year | 2026 Q2 | 2026 Q3 |
|---|---|---|---|---|---|---|---|
| Growth | +10.0% | +11.0% | +9.0% | +12.3% | +10% | +15.5% | +6.4% |
| Measure | On-Platform | On-Platform | On-Platform | Smart Store | Smart Store | Smart Store | Smart Store |

- NAVER launched **Plus Store** inside the NAVER app in 2024-10 and as a **separate app** in 2025-03. The 2025 Q4 release describes a "structural shift to discovery and exploration (recommendation)".
- People did not stop buying on NAVER (transaction value grew). The largest click drop (2025) coincides with the app launch.
- Limits: all product categories (agricultural products cannot be separated); the measure name changed from 2025 Q3, so the series is not fully comparable.

### 3.4 DataLab category statistics (web)

The Shopping Insight web page allows **at most one year per query**, so each year was queried separately and index values are not compared across years. Instead, the **relative position of categories within the same query** was compared for Aug–Oct of 2024, 2025, and 2026 (all devices; one query contains 식품 > 농산물, 식품, and 생활/건강).

- In each year, agricultural products **did not fall relative to** food or living and health. Since the 16 items fell sharply, the other categories must have fallen by a similar amount → the decline is not specific to agricultural products.
- Limit: the monthly agricultural index has low resolution, so rounding error is large. Read only as "did not fall more".
- Figures are not published here because they are derived directly from DataLab index values (redistribution is prohibited). They are kept locally with the raw responses.

### 3.5 Assessment

| Possibility | Evidence | Assessment |
|---|---|---|
| Consumer interest actually fell | Online agricultural sales and NAVER transaction value both grew | Unlikely |
| Purchases moved to specialty or retailer malls | Those mall types fell in 2026 | Unlikely |
| Purchases moved to other general malls (e.g., Coupang) | NAVER transaction value also grew | Unlikely as the main cause |
| **Within NAVER, search clicks moved to app recommendation paths that Shopping Insight records less** | Timing (2025), larger mobile decline, NAVER IR structural shift, decline shared across categories | **Most likely (hypothesis)** |

Official descriptions limit the Shopping Insight scope to "search clicks in the shopping area of NAVER integrated search and in NAVER Shopping" and do not state whether Plus Store app clicks are included.

---

## 4. Decision: Relative Interest Growth

**YoY relative interest growth** = (1 + item's YoY interest growth) ÷ (1 + median YoY interest growth of the items) − 1

- The decline shared by all items (platform effect) becomes the baseline; each item is read as above or below it.
- The original YoY interest growth is still computed and kept.
- Calculation rules: ① the median uses **items with a value**; ② relative growth is computed only when **at least three quarters of fruit items and three quarters of vegetable items have a value** (currently 6 of 8 each, §4.1).

Alternatives considered:

| Option | Content | Reason not adopted |
|---|---|---|
| Keep as is | v0.2 formula only | No growth-with-interest candidates; no item can be described as gaining interest |
| Rank only | v0.2 formula, select by rank among 16 | Same order as relative growth, but all values stay negative, so copy becomes "fell less than others" |

**2026-08–10 results (median −36.9%)**

| Item | YoY | Relative |
|---|---|---|
| 양파 | −15.2% | +34.5% |
| 고추 | −22.3% | +23.2% |
| 단감 | −24.2% | +20.1% |
| 마늘 | −25.5% | +18.2% |
| 배추 | −31.7% | +8.3% |
| 미나리 | −33.1% | +6.1% |
| 무 | −34.9% | +3.3% |
| 감자 | −36.1% | +1.2% |
| 포도 | −37.7% | −1.2% |
| 감귤 | −41.1% | −6.6% |
| 사과 | −45.9% | −14.1% |
| 복숭아 | −47.0% | −15.9% |
| 대파 | −48.3% | −18.0% |
| 참외 | −49.4% | −19.8% |
| 수박 | −49.9% | −20.5% |
| 딸기 | −50.4% | −21.3% |

### 4.1 Minimum number of items (rule ②)

**Rule:** compute relative growth only when at least **three quarters of fruit items and three quarters of vegetable items** have a YoY value. With the current 16 items (8 fruit, 8 vegetable), this is **at least 6 of 8 in each group**, i.e., up to two missing per group. If the item set changes, the same ratio applies.

**Why it is needed:** an item whose YoY value is `-` (for example, a month without data in the period) drops out of the median (rule ①). If too many drop out, the baseline shifts and **every item's relative value moves**. In 2026-08–10 all 16 items have values.

**Evidence 1 — median shift when items are missing** (all subsets of the 2026-08–10 values; full median −36.9%)

| Items remaining | Median shift (mean) | Max | Share shifting > 2 pp | Share where 무's sign flips |
|---|---|---|---|---|
| 15 | 0.8 pp | 0.8 pp | 0% | 0% |
| 14 | 1.1 pp | 2.5 pp | 23% | 0% |
| 12 | 1.9 pp | 6.6 pp | 40% | 9% |
| 10 | 2.6 pp | 9.5 pp | 52% | 17% |
| 8 | 3.3 pp | 10.7 pp | 62% | 23% |
| 4 | 5.1 pp | 13.7 pp | 78% | 34% |

"무's sign flips" checks whether the boundary item 무 (relative +3.3%) turns from positive to negative (subsets containing 무).

**Evidence 2 — fruit and vegetables declined differently.** The fruit-only median is **−46.4%** and the vegetable-only median **−32.4%**. If missing items cluster in one group, the baseline is biased.

| Rule | Qualifying subsets | Median shift (mean) | Max | Share shifting > 2 pp |
|---|---|---|---|---|
| At least 12 in total (any mix) | 2,517 | 1.7 pp | 6.6 pp | 37% |
| **At least 6 fruit and 6 vegetables** | 1,369 | **1.3 pp** | 6.6 pp | **25%** |

The maximum shift is the same (when items near the median drop out). The group condition reduces the **typical shift and one-sided bias**.

Alternatives considered: at least 8 of 16 (shift up to 10 pp; the boundary item flips in about one case in four), at least 12 of 16 (passes even when four fruit items are missing together), at least 14 of 16 (three missing items remove all relative values and empty the briefing).

**When the rule is not met**

- All relative values are `-`, with the reason "not enough items to compare (fruit n / vegetables n)".
- The growth-with-interest signal shows all items as "items that cannot be judged" and no cards (§7.7). The original YoY value is still shown in [근거 보기] (§8, decision 2).
- If computed with some items missing, [근거 보기] states "median of n items".
- The same rule applies to the age-adjusted relative growth (§6).

---

## 5. Issues With Relative Growth and Responses

| Issue | Severity | Response |
|---|---|---|
| 1. Platform effects may differ by item (items with younger buyers look lower) | Medium (confirmed in §6) | Compute age-adjusted relative growth for validation; add an interpretation limit |
| 2. With a median baseline, about half the items are positive in any year | Medium | Copy says "higher than other items"; the growth-with-interest signal also requires market growth (an absolute value) (§7.4) |
| 3. Market growth (BS01) is absolute and interest is relative, so the signal mixes meanings | Medium | Card copy and [근거 보기] state each basis |
| 4. Values depend on the 16-item set | Low | Rules ① and ② (§4, §4.1) |
| 5. One more concept to explain | Low | This document serves as the explanation |
| 6. The previous-3-months indicator is not adjusted | Low | Decide together with the signal that uses it (interest surge) |
| 7. The last week of the latest period (week of 2026-10-26) has only 6 days of data (collection ends 2026-10-31) | Low | Kept in October by its start date (MARKETING_ANALYTICS §2) and marked `partial_week = 1` in the collected data. All 16 items share the same week, so the effect on relative growth is expected to be small. Whether DataLab reports lower values for weeks shorter than 7 days is not yet checked |

---

## 6. Age Mix Check and Age-Adjusted Relative Growth (validation only)

Item-level app clicks are not published. Shopping Insight age data (2024-11 to 2026-10, monthly) were used instead to check whether the platform effect differs by item.

### 6.1 Decline by age group (16-item median, Aug–Oct YoY)

| 10s | 20s | 30s | 40s | 50s | 60s |
|---|---|---|---|---|---|
| −75.9% | −62.2% | −50.8% | −42.6% | −35.4% | −21.4% |

- The younger the group, the larger the decline, consistent with younger users moving away from search clicks.
- By item, **the larger the 30s–40s share of buyers, the larger the YoY decline** (correlation r = −0.73, 16 items). The relationship with PC share (r = 0.22) and female share (r = 0.31) is weak.
- Example: strawberry is −50.4% overall (16th), but −30.8% among people in their 50s, a smaller decline than the 50s median (−35.4%).

### 6.2 Age-adjusted relative growth

Relative growth is computed for each age group (20s–60s) and weighted by the item's age mix in the comparison period (2025-08–10).

| Item | Relative | Rank | Age-adjusted | Rank | Change |
|---|---|---|---|---|---|
| 양파 | +34.5% | 1 | +26.0% | 1 | – |
| 고추 | +23.2% | 2 | +19.7% | 2 | – |
| 단감 | +20.1% | 3 | +13.1% | 3 | – |
| 마늘 | +18.2% | 4 | +11.8% | 4 | – |
| 미나리 | +6.1% | 6 | +7.0% | 5 | ↑1 |
| 무 | +3.3% | 7 | +5.9% | 6 | ↑1 |
| 배추 | +8.3% | 5 | +4.2% | 7 | ↓2 |
| 포도 | −1.2% | 9 | +2.0% | 8 | ↑1 |
| 감자 | +1.2% | 8 | +0.8% | 9 | ↓1 |
| 수박 | −20.5% | 15 | −6.6% | 10 | ↑5 |
| 복숭아 | −15.9% | 12 | −7.8% | 11 | ↑1 |
| 딸기 | −21.3% | 16 | −10.0% | 12 | ↑4 |
| 참외 | −19.8% | 14 | −15.8% | 13 | ↑1 |
| 사과 | −14.1% | 11 | −18.7% | 14 | ↓3 |
| 감귤 | −6.6% | 10 | −20.5% | 15 | ↓5 |
| 대파 | −18.0% | 13 | −22.4% | 16 | ↓3 |

- The top four are unchanged. Lower ranks move (fruit with younger buyers such as watermelon and strawberry rise; tangerine, which fell evenly across ages, drops).
- **Decision:** screens and briefings use relative growth. The age-adjusted value is computed for validation only; **if an item whose two ranks differ widely becomes a signal candidate, it is flagged** (none in 2026-08–10).
- Limits: age-data keywords differ slightly from MK01 (grape is '포도' only, tangerine '감귤' only, pepper '건고추'). Age reflects app migration only indirectly. With 16 items, ranks move easily.

---

## 7. MK04 Growth with Interest: Selection Criteria

> Proposed by 지혜인 and reviewed by 이선진 (BS01 owner) in PR #49; **decided 2026-12-07** together with the boundary-item label (§7.8). Recorded in MARKETING_ANALYTICS v0.4 §5.1.

### 7.1 Criteria

| Item | Content |
|---|---|
| Condition | **Market growth (BS01) > 0 and YoY relative interest growth (MK01) > 0** |
| Display | Up to **3** qualifying items, **ordered by relative interest growth** |
| No candidates | The signal is left empty with a notice (wording in PRD) |
| An input is `-` | Not a card candidate; listed in the signal's [근거 보기] as an **"item that cannot be judged"** with values and the reason (§7.7) |
| Boundary item | A card item with market growth or relative interest growth **below +3 pp** gets a "boundary item" note in [근거 보기] only (§7.8) |

### 7.2 Inputs

| Input | Definition | Nature | Owner |
|---|---|---|---|
| Market growth | Wholesale settlement volume, latest 12 months (2025-11 to 2026-10) vs. prior 12 months (BS01, [BUSINESS_ANALYTICS](BUSINESS_ANALYTICS.md)) | **Absolute**: did it actually grow | 이선진 |
| Relative interest growth | YoY interest growth compared with the item median (§4) | **Relative**: is it higher than other items | 지혜인 |

Both inputs end in 2026-10 (MARKETING_ANALYTICS §2). Period lengths differ (market 12 months, interest latest 3 months).

### 7.3 2026-08–10 results

Market growth values are the 2026-12-02 final values in issue #11 (PR #43 only changes how the pepper cell is written in the data file).

| Item | Market growth | Relative interest | Condition | Age-adjusted interest |
|---|---|---|---|---|
| 감귤 | +24.0% | −6.6% | Interest ✗ | −20.5% |
| 수박 | +18.5% | −20.5% | Interest ✗ | −6.6% |
| 사과 | +15.9% | −14.1% | Interest ✗ | −18.7% |
| 복숭아 | +13.3% | −15.9% | Interest ✗ | −7.8% |
| **양파** | **+9.5%** | **+34.5%** | **✓ (1st)** | +26.0% |
| 딸기 | +7.2% | −21.3% | Interest ✗ | −10.0% |
| 참외 | +7.2% | −19.8% | Interest ✗ | −15.8% |
| **미나리** | **+3.5%** | **+6.1%** | **✓ (2nd)** | +7.0% |
| **무** | **+2.5%** | **+3.3%** | **✓ (3rd)** | +5.9% |
| 대파 | +0.6% | −18.0% | Interest ✗ | −22.4% |
| 감자 | −0.1% | +1.2% | Market ✗ | +0.8% |
| 배추 | −0.9% | +8.3% | Market ✗ | +4.2% |
| 마늘 | −6.5% | +18.2% | Market ✗ | +11.8% |
| 포도 | −8.9% | −1.2% | Both ✗ | +2.0% |
| 단감 | −10.1% | +20.1% | Market ✗ | +13.1% |
| 고추 | `-` | +23.2% | Cannot be judged (§7.7) | +19.7% |

- Result: **onion, water dropwort, radish** (3 items, equal to the display limit).
- Items with growing markets (fruit) and items with high interest (kimchi vegetables) mostly differ.

### 7.4 Why these criteria

1. **Easy to explain.** The card can say "wholesale volume grew over the past year, and recent interest is higher than other items".
2. **It offsets issue 2 (half positive every year).** Market growth is absolute, so in a year when markets actually shrink, candidates fall away on their own even though interest is relative.
3. **Age-adjusted interest gives the same result** (onion, water dropwort, radish). No item triggers the §6.2 flag.
4. **The display limit** keeps cards from overflowing in years with many candidates. Ordering by interest fits an MK04 (marketing) signal; market growth is shown in the card evidence.

### 7.5 Alternatives considered

| Option | Criteria | 2026-08–10 result | Reason not adopted |
|---|---|---|---|
| Both in top n | Top 8 of 16 for each | Onion, water dropwort | Weak basis for n; in a year when all markets shrink, shrinking items still count as "top" |
| Both above a minimum | Both ≥ +5% | Onion | No basis for 5%; too few candidates |
| Interest only (reference) | Top 3 relative interest | Onion, pepper, persimmon | Loses the meaning of "growth with interest"; pepper and persimmon have `-` or negative market growth |

### 7.6 Notes

- **Boundary items:** radish (+2.5% / +3.3%) is close to zero on both and carries the boundary-item note (§7.8). On the other side, potato (−0.1% / +1.2%) and cabbage (−0.9% / +8.3%) miss by the market condition; non-card items get no note.
- **Why tangerine is excluded:** its market grew the most (+24.0%), but interest is lower than other items (−6.6%; age-adjusted −20.5%). It declined evenly across age groups (§6).
- **If BS01 is recalculated**, the signal follows the updated table (MARKETING_ANALYTICS §5.1).
- Card and no-candidate wording go to PRD; the number of cards shown goes to DESIGN.

### 7.7 Items with a missing input (MARKETING_ANALYTICS §5.1 open item 2)

> Proposed by 지혜인; decided 2026-12-07 with 이선진 together with §7.1.

**Rule:** an item whose market growth or relative interest growth is `-` **is not a card candidate**. It is listed in the signal's [근거 보기] as an **"item that cannot be judged"**, with the remaining value and the reason for the missing value. The rule applies to any item with a `-` input, not only pepper.

**2026-08–10 case:** 고추 (dried red pepper)

| Item | Value |
|---|---|
| Market growth | `-` — dried pepper rarely passes through wholesale markets (about 540 t a year), so wholesale volume does not represent its market size (BUSINESS_ANALYTICS, issue #11) |
| Relative interest growth | +23.2% (2nd of 16) |
| Handling | Not a card candidate. [근거 보기]: "Item that cannot be judged: 고추 · market growth `-` (reason) · interest higher than other items (+23.2%)" (wording in PRD) |

**Reasons**

1. **Consistent with issue #17.** A proposal to drop items with a missing input from this signal was rejected on 2026-12-02 (이선진, 김한승); missing values are shown as `-` with a reason ([PTS §8.3](../planning/PTS.md)). This rule keeps the item visible in [근거 보기].
2. **Keeps the card wording true.** "Volume and interest are growing together" requires both values. Showing pepper by interest alone would make the card inaccurate.
3. **Matches the BS01 data format.** Since BUSINESS_ANALYTICS v0.2 (PR #43; unchanged in v0.3), the BS01 file writes missing growth as empty with `status: na` and `na_reason`. MK04 reads these two columns.

**Alternatives considered:** judging by interest alone when market growth is missing (pepper would appear 2nd, but "growing together" would be untrue); substituting another market indicator such as KAMIS prices (pepper alone would use a different basis and a new indicator would be needed).

**Note:** the "evidence gap" (근거 보강 필요, DQ01) signal is not yet specified. When it is, consider listing **items with no market value but high interest** (currently pepper) there.

### 7.8 Boundary-item label

> Suggested by 이선진 in the PR #49 review; decided 2026-12-07 (지혜인, 이선진).

**Rule:** if a **card item's** market growth or relative interest growth is **below +3 pp**, its [근거 보기] adds a note such as "경계 품목 · 값이 0에 가까워 다음 계산에서 바뀔 수 있어요" (wording in PRD). The label **does not change the selection** and is **not shown on the card face**. Items that are not on a card get no label.

**Why 3 pp:** the threshold reflects how much each input moves without any real change.

| Input | Observed variation | Source |
|---|---|---|
| Relative interest growth | When items are missing, the item median moves 1–2 pp on average and up to 2.5 pp with 14 items | §4.1 Evidence 1 |
| Market growth (BS01) | When scope rules changed in issue #11, values moved 1–4 pp (for example, radish +4.0% → +2.5%, grape −12.9% → −8.9%) | Issue #11, [대표품목_16개_확정안](대표품목_16개_확정안.md) §4 |

A value within about 3 pp of zero can change sign from these effects alone.

**2026-08–10:** radish (market +2.5%) carries the label; onion and water dropwort do not.

| Card item | Market growth | Relative interest | Label |
|---|---|---|---|
| 양파 | +9.5% | +34.5% | – |
| 미나리 | +3.5% | +6.1% | – |
| 무 | +2.5% | +3.3% | Boundary item (market below +3 pp) |

**Difference from the rejected "both ≥ +5%" rule (§7.5):** that rule changed the selection and had no basis for 5%. This label only adds information, and its threshold comes from the observed variation above.

**Alternative considered:** no label (users read the numbers in [근거 보기]). Not adopted because it leaves the "is a small rise really growth?" question unanswered on screen.

---

## 8. Decision Summary

| # | Decision | Status | Section |
|---|---|---|---|
| 0 | Indicator names: YoY interest growth / interest growth vs. previous 3 months (v0.2: interest growth / momentum) | Decided (지혜인, 2026-12-07) | §2.1 |
| 1 | Use relative interest growth; age-adjusted relative growth for validation only | Decided (지혜인, 2026-12-07) | §4, §6 |
| 2 | Show the original YoY value **only in [근거 보기]** (below) | Decided (지혜인, 2026-12-07) | §8 |
| 3 | Growth with interest: market > 0 and relative interest > 0; up to 3, ordered by interest | Decided (지혜인, 이선진, 2026-12-07) | §7.1–7.6 |
| 4 | Items with a `-` input: not card candidates; "item that cannot be judged" in [근거 보기] | Decided (지혜인, 이선진, 2026-12-07) | §7.7 |
| 5 | Minimum items: at least three quarters of fruit and of vegetables (currently 6 of 8 each) | Decided (지혜인, 2026-12-07) | §4.1 |
| 6 | Boundary-item label: card items with an input below +3 pp get a note in [근거 보기] only | Decided (지혜인, 이선진, 2026-12-07) | §7.8 |

**Decision 2 detail:** briefings and signal cards use relative growth only and state the comparison basis ("than other items"). [근거 보기] shows the original value with a short note: "Clicks fell for all 16 items (median), likely because of a change in how NAVER Shopping is used, so values are judged against other items." The age-adjusted value is not shown on screens. The API returns both the original and the relative value (API_SPEC, issue #14). Wording is decided in PRD and layout in DESIGN.

The added formulas (decisions 1 and 5) are reviewed by 김한승 (indicator standards).

## 9. Interpretation Limits Added to MARKETING_ANALYTICS §1

- The index reflects **interest of online (NAVER) users**. Interest of consumers who buy directly at markets or supermarkets is not captured.
- Changes in how NAVER Shopping is used (from search to app recommendation) are reflected in the index. Since 2024, online agricultural sales (KOSIS) and NAVER commerce transaction value (IR) have grown while Shopping Insight clicks have fallen.
- Clicks fell more among younger users, so items with younger buyers may appear to have lower interest than they do.

## 10. Reproduction

- Calculation script: data repository `scripts/datalab/make_mk01_interest.py` (data PR #15: YoY, previous-3-months, relative, and age-adjusted growth).
- Inputs: DataLab Shopping Insight weekly data (collected 2026-12-07 by the data repository collector; MK01 values identical to the 2026-11-26 collection, checked 2026-12-08, data PR #23), age responses (collected by 김민지 on 2026-11-26; the age-adjusted validation values in §6 come from these), and category statistics (web, 2026-12-07). **Raw responses are kept locally and are not committed to any repository.**
- From the next collection, the script reads `data/processed/datalab/shop_weekly.csv` written by the data repository collector `scripts/datalab/fetch_datalab.py` (data PR #14). The collector also writes `data/processed/datalab/age_monthly.csv` (monthly age-group share per Shopping Insight keyword, latest 24 months; data PR #14). Until the script reads it (follow-up to data PR #15), age-adjusted growth uses the age responses via `--age-dir`.
- KOSIS and NAVER IR are public sources.

## 11. MK04 Other Briefing Signals and the Low-Volume Rule (issue #65)

Decided 2026-12-08 (proposal by 지혜인; confirmed by 이선진 and 김민지). Rules are in MARKETING_ANALYTICS v0.6 §2, §3, and §5.2. Figures below are growth rates, multiples of derived values, and counts of weeks; no index values or ratios between index values are included.

### 11.1 Why the proposal examples are not used

| Signal | Proposal example | Problem |
| --- | --- | --- |
| Interest surge | Top interest growth vs. previous 3 months | The top three in 2026-08–10 were 단감 (+1136%), 고추 (+306%), and 감귤 (+218%): all are yearly season starts, and 단감 and 감귤 rose **less** than in usual years. J07a decision 2-2 (2026-12-07) already set the direction of removing the seasonal effect |
| Upcoming season | Top seasonal index for the next 3 months | Picks items already in season. As of October it selects 단감 and 감귤, which are at their peak |
| Evidence gap | All items with missing evidence | KAMIS prices of the six seasonal fruits exist only in season, and 고추 never has a market value, so the same list repeats every week |

The low-volume rule (MARKETING_ANALYTICS §2) addresses the same problem for interest growth vs. previous 3 months: off-season base periods make the ratio swing. YoY growth compares the same season, so it is flagged less often (2026-08–10: 미나리, 사과, 참외; §11.5).

### 11.2 Interest surge threshold (2025-02 to 2026-10, 90 weeks)

| Threshold | Weeks with a signal | Longest empty run | Weeks with 4 or more items |
| --- | --- | --- | --- |
| 1.5 | 67% | 7 weeks | 3 |
| **1.6** | **51%** | **11 weeks** | **0** |
| 1.7 | 32% | 14 weeks | 0 |
| 2.0 | 11% | 32 weeks | 0 |

- 2.0 is too rare: the top card could stay empty for more than half a year. 1.5 fires in two thirds of weeks, which weakens "surge".
- Counts use the low-volume rule of MARKETING_ANALYTICS §5.2.1 (preceding 12 weeks against the 52 weeks before them; PR #74 review). It excludes 단감 in 2025-07-21 to 08-11 (off-season base). The earlier per-week rule gave the same rows except 1.5 (66%, 2 weeks with 4 or more items).
- At 1.6 no week has more than 3 items, so the "fill items not at the end of season first" rule (이선진, 2026-12-08) rarely applies.
- Without step 3 (latest 2 weeks vs. preceding 12 weeks), items that declined less than others (무, 마늘) stay selected for months and overlap with growth with interest.

### 11.3 Typical rising start weeks (ISO week, median of past years)

| Item | Week | Item | Week |
| --- | --- | --- | --- |
| 미나리 | about 4 | 포도, 고추 | 31 |
| 참외 | 9 | 배추 | 32 |
| 감자 | 11 | 사과 | 35 |
| 수박 | 17–18 (→ 17) | 단감 | 39 → **37** (search) |
| 마늘 | 20 → **18** (search) | 감귤 | 40 |
| 복숭아 | 22 | 딸기 | 43 |

Rule: rising starts after a quiet period; for each item, the ±3-week window with a start in the most years (each year once) is the main season, and the typical week is the median of the starts in it (MARKETING_ANALYTICS §3). 무 and 양파 have a start in the main window in only 4 of 9 years and have no typical week. 대파 has 5 of 9 years (typical week 41); it was excluded in issue #65, where the main-window rule was not written down, and is included from v0.6. Under this rule all other typical weeks match issue #65. These values are from a local calculation on 2026-12-08. The data repository script `make_mk02_onset.py` (2026-12-09) reproduces all of them on Shopping; with the search basis (§11.6), 단감 moves to week 37 and 마늘 to week 18. 미나리 is week 4 under the tie rule in MARKETING_ANALYTICS §3.

### 11.4 Evidence gap scope

The three rules limit the list to items that matter for this week's signals or for grading. Rule 2 keeps items such as 고추 visible, as required in issue #17. Off-season KAMIS gaps are normal missing values (`not_applicable`, DATA_CONTRACT `na_code` candidate), so the six seasonal fruits are not listed every week (김민지, 2026-12-08; BS02 heatmap: 86 of 384 cells are "출하 기간 아님", 4 are "조사 가격 없음").

### 11.5 Low-volume threshold sensitivity (2026-08–10)

Items flagged `caution` at each threshold (base period against the 12 months before it). Item names only; no ratios are published.

| Indicator | 20% | **25%** | 30% |
| --- | --- | --- | --- |
| YoY interest growth | none | **미나리, 사과, 참외** | 감귤, 미나리, 사과, 참외 |
| Interest growth vs. previous 3 months | 감귤, 단감 | **감귤, 단감** | 감귤, 단감, 사과 |

- Previous 3 months: 감귤 and 단감 (season starts) are flagged at every threshold. Above 25% the rule also starts to flag 사과.
- YoY: nothing is flagged at 20%, so the rule would not act. 25% flags the items whose base period is clearly off-season.
- Issue #65 used the 12 months including the base period and reported 참외 only for YoY. The rule was set to the 12 months before the base period in the PR #74 review (2026-12-08), in line with the interest surge rule.

### 11.6 Search basis for the rising start week (2026-12-09)

MARKETING_ANALYTICS §3 uses search where search rises earlier and the [대표품목_키워드_v2.md](대표품목_키워드_v2.md) §6 conditions hold. 단감 met the conditions on 2026-12-01. 마늘 was a boundary item (+0.04 over the same-week correlation) to be judged by a backtest.

**Backtest** (§6: typical week from 2017–2023 starts; hit if the 2024 and 2025 starts fall within ±2 weeks). A leave-one-year-out check over all years is added for reference, because the test has only two years.

| Item | Basis | Typical week (2017–2023) | 2024 / 2025 hits | Leave-one-year-out | Typical week (all years) |
| --- | --- | --- | --- | --- | --- |
| 단감 | Shopping | 39 | 2 / 2 | 7 / 7 | 39 |
| 단감 | **Search** | 37 | 2 / 2 | 8 / 8 | **37** |
| 마늘 | Shopping | 20 | 2 / 2 | 6 / 7 | 20 |
| 마늘 | **Search** | 18 | 2 / 2 | 6 / 8 | **18** |

- Both bases hit both test years for both items. Under the speed-first rule (MARKETING_ANALYTICS §3), the earlier basis is used when reliability is similar: both items move 2 weeks earlier.
- 고추 uses the '햇고춧가루' season signal (§6). The 2026-11-26 data does not include it; the item stays on Shopping (week 31) until the 2026-12-10 collection.
- Other items are not moved to search. Their search start weeks are within ±2 weeks of Shopping, except 무 and 대파, where search-term noise dominates. 포도 search starts 2 weeks earlier, but its same-week correlation is the highest (2026-11-26 cross-correlation), so the §6 conditions are not met; it can be rechecked with the §6 conditions if needed. These values are shown only as the reference line in [근거 보기].

## Sources

- Statistics Korea (국가데이터처) online shopping survey press releases: [2026-10-01](https://mods.go.kr/boardDownload.es?bid=241&list_no=447300&seq=1), [2026-01-02](https://mods.go.kr/boardDownload.es?bid=241&list_no=442890&seq=1)
- [Online shopping survey statistical description (k-stat)](https://www.k-stat.go.kr/metasvc/msea100/statsdcdta-popup?statsConfmNo=101056)
- NAVER quarterly earnings releases (2024 Q3 to 2026 Q3), IR library at navercorp.com
- [Shopping Insight introduction (NAVER Help)](https://help.naver.com/service/17528/contents/17069), [Shopping Insight API overview (NAVER Developers)](https://developers.naver.com/docs/serviceapi/datalab/shopping/shopping.md)
- [앱으로 독립한 '네이버플러스 스토어', 무엇이 달라졌나 (Byline Network, 2025-03)](https://byline.network/2025/03/12_3812763/)
- [“쿠팡 아니어도 된다”…네이버 쇼핑, 1년 새 판 흔들었다 (Digital Daily, 2026-04)](https://www.ddaily.co.kr/page/view/2026041821194230904)

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-07 | 지혜인 | Initial draft: all-negative YoY problem; cause check (KOSIS, NAVER IR, DataLab category statistics); relative interest growth decision and minimum-item rule; issues and responses; age-adjusted validation; MK04 growth-with-interest criteria and missing-input rule (proposals); decision summary. PR #49 review (이선진): §3.4 category ratios and index resolution figures removed (DataLab redistribution); BUSINESS_ANALYTICS v0.3 noted |
| 0.2 | 2026-12-07 | 지혜인 | §7 and §7.7 decided with 이선진 (no longer proposals); §7.8 boundary-item label added (below +3 pp, [근거 보기] only) with the basis for 3 pp; §8 decision 6 added |
| 0.3 | 2026-12-07 | 지혜인 | §5 issue 7 added: the last week of the latest period has 6 days of data (data PR #15 review, 김민지). §10 updated: script scope and collector output as input (data PR #14, #15); age output `age_monthly.csv` noted (PR #53 review, 김민지) |
| 0.4 | 2026-12-08 | 김한승 | Item labels aligned with MVP v0.5 §2.1 (Cabbage, Water dropwort, Tangerine, Korean leek) and linked in the header; no rule or value changed |
| 0.5 | 2026-12-08 | 지혜인 | §10 inputs: weekly DataLab collection date set to 2026-12-07 with MK01 values checked identical to the 2026-11-26 collection; age responses stay 2026-11-26 (source of the §6 validation values) (data PR #23 review, 김민지). No rule or value changed |
| 0.6 | 2026-12-08 | 지혜인 | §11 added: evidence for the MK04 interest surge, upcoming season, and evidence gap signals and the low-volume rule (issue #65): why the proposal examples are not used, threshold comparison for 1.6, typical rising start weeks, evidence-gap scope. PR #74 review (김한승): §11.2 counts under the surge low-volume rule (1.5 row changed); §11.3 main-season rule and 대파 included; §11.5 threshold sensitivity; low-volume reference is the 12 months before the base period (YoY adds 미나리, 사과) |
| 0.7 | 2026-12-09 | 지혜인 | §11.3 updated for the data repository script and the search basis (단감 37, 마늘 18; 수박 17; 미나리 4 under the tie rule); §11.6 added: search-basis backtest for 단감 and 마늘 |
| 0.8 | 2026-12-16 | 지혜인 | Relative interest values in §4, §6.2, §7.3, §7.6–7.8 aligned with the MK01 mart (`mk01_interest.interest_growth_yoy_rel_pct`, zip v3 and v4 identical). The earlier values were computed from the rounded median (−36.9%) and differed by 0.1–0.2 pp; signs, ranks, selections, boundary labels and conclusions are unchanged. §4.1 subset statistics were not recomputed (fe #46 review, 이선진) |
