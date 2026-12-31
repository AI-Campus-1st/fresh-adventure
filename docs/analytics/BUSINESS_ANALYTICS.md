# fresh-adventure — Business Analytics Specification (BS01–BS03)

| Item | Value |
| --- | --- |
| Document | BUSINESS_ANALYTICS.md |
| Status | **DRAFT** |
| Version | 0.22 |
| Date | 2026-12-31 |
| Approved by | - |
| Approval date | - |
| Document owner | 이선진 (Business Strategy Lead) |
| Reviewers | 김한승 (grade consumer, simulation function review), 김민지 (data pipeline), 지혜인 (screen wording) |
| Source | [PTS.md](../planning/PTS.md) v1.0; [TEAM_ROLES.md](../planning/TEAM_ROLES.md) §4.3; D-005 in [DECISION_LOG.md](../DECISION_LOG.md); [대표품목_16개_확정안](대표품목_16개_확정안.md) §4; issues #11, #16, #17, #19, #21, #63, #72, #75, #76, #82, #98, #164, #194; be issue #53; data repository PRs #2, #5, #10, #24, #30, and #38 |
| Scope | Definitions, data rules, result tables, output contracts, and interpretation limits for BS01 (market size and growth), BS02 (market price trend and volatility, and the shipping season used by badges and Product Intelligence, §4.10), and BS03 (Introduction Simulation formulas and test cases, §5). |

> This is a draft analytical specification. It records rules the team has agreed in issues and in 대표품목_16개_확정안 §4; it does not make them approved by itself. Where this document and 대표품목_16개_확정안 differ, report the difference to the document owner.
>
> Grade definitions, levels, and N/A grade governance belong to [PTS §8](../planning/PTS.md). This document defines the **indicators** that the grading module consumes; it does not define how they are weighted or graded.

---

## 1. Purpose and Scope

| ID | Question | Status |
| --- | --- | --- |
| BS01 | How large is each item's wholesale market, and is it growing? | Result table fixed (2026-12-02) |
| BS02 | How have market prices moved, and how volatile are they? | Result table fixed (2026-12-02) |
| BS03 | Do the Introduction Simulation formulas (revenue, margin, break-even, profit, ROI, reference initial order) behave correctly on known inputs? | Formulas and test cases written (§5, 2026-12-10); calculation function due 2026-12-23 |

- **Items:** the 16 representative items in 대표품목_16개_확정안 §1 (fruit 8, vegetables 8).
- **Consumers:** BS01 and BS02 result tables feed the Sourcing Grade (SG01, 김한승) and briefing signals (MK04, 지혜인). Consumers use the values as delivered; they do not recalculate them (TEAM_ROLES handoffs).
- **Implementation:** one script per indicator in `fresh-adventure-data` (§3.8, §4.8). Result files stay out of Git.

## 2. Common Rules

1. **Missing is not zero.** A value that cannot be computed is stored as null (empty) with `status: na` and a reason. It is never filled with 0 or an estimate (PTS §8.3 item 4).
2. **Display of missing values in documents.** Documents show **`-`**, with a one-line reason next to it. Example: "`-` · 건고추는 도매시장 경유 거래가 적어(연 약 540톤) 시장 규모를 나타내지 못함". This matches MARKETING_ANALYTICS. How screens and API responses display missing values is decided in DESIGN and API_SPEC (§6).
3. **Interpretation limits** from PTS §12.2 apply. In particular, market-level prices are not a retailer's purchase cost or margin, and wholesale-market volume is not total market demand.
4. **Data period on every value.** Each indicator is shown with its source and period, because one-year comparisons depend on that year's harvest. BS01 runs to 2026-10 and BS02 to 2026-11, so a briefing that shows both labels each period.
5. **Same rule for all items.** Item-specific handling is allowed only where written in this document (garlic scope, dried pepper not computed for BS01 and the shipping season, cabbage and radish variety weighting).

---

## 3. BS01 Market Size and Growth

### 3.1 Definition

| Item | Definition |
| --- | --- |
| Market size | Total traded volume (tonnes) over the **recent 12 months** |
| Growth | (recent 12 months ÷ previous 12 months − 1) × 100 |
| Recent 12 months | 2025-11 to 2026-10 |
| Previous 12 months | 2024-11 to 2025-10 |
| Screen label | "공영도매시장 경유 물량" / "도매 거래 물량 증감률" (wholesale-market volume, not total demand) |
| Reference only | Recent 12-month trade value (KRW) is shown as a reference. It mixes price movement, so it is not used for growth |

**Why volume, not value:** trade value moves with price, which BS02 already measures. Using volume keeps the two indicators separate (대표품목_16개_확정안 §4, 2026-12-01).

**Why 12 months, not 3 months (issue #17, 2026-12-02):** the briefing signal "growth with interest" uses this 12-month growth for the market side and a 3-month comparison only for the interest side (MARKETING_ANALYTICS). A 3-month market comparison is not used because (a) seasonal items have almost no off-season volume, so short-window growth swings or cannot be computed, (b) single erroneous trades move short windows more, and (c) it would conflict with the fixed 12-month values.

### 3.2 Data Source

| Item | Value |
| --- | --- |
| Source | aT nationwide wholesale settlement data (정산정보), data.go.kr 15141809 |
| Coverage | 32 public wholesale markets, full census (not a sample), collected 2021-01 to 2026-10 |
| Trades used | Units `unit_cd` 12 and 72 (both "kg" in the standard code list); volume = `unit_tot_qty` |
| Collection | Split by period across three members, integrated by 김민지 (TEAM_ROLES §8.2) |
| Terms | Checked 2026-12-07 (DA3): storage, processing, publication of results, and AI use are permitted. data.go.kr 15141809 states "이용허락범위 제한 없음" and free of charge, with no further conditions on the page; the portal terms (in force 2023-06-08) prohibit only infringing third-party rights and service-disrupting use; 공공데이터법 §3④ bars providers from restricting use, including commercial use, and §3⑤ requires users to respect public interest, third-party rights, and usage conditions. Stored fields contain no personal or business-party data (market, item codes, settlement date, unit, volume, amount). Attribution is not required but is shown: "자료: 한국농수산식품유통공사, 전국 공영도매시장 정산정보(공공데이터포털)". Not checked: the API specification attachment; the daily call limit is not shown on the page (collector self-limits to 9,500 calls a day). Raw data stays out of Git under the team rule |

### 3.3 Item Scope (code lists)

Item names follow the canonical labels in [MVP.md](../planning/MVP.md) §2.1.

General rule: **mid-category code minus excluded sub-codes**, except garlic, which uses an **include list**. Any sub-code whose name contains "수입" (import) is **excluded automatically for every item**.

| Item | Mid-category | Excluded sub-codes (besides automatic import exclusion) |
| --- | --- | --- |
| 딸기 Strawberry | 0804 | 산딸기 09 |
| 수박 Watermelon | 0801 | - |
| 참외 Korean melon | 0802 | - |
| 사과 Apple | 0601 | - |
| 포도 Grape | 0603 | - |
| 감귤 Tangerine | 0614 | - |
| 복숭아 Peach | 0604 | - |
| 단감 Sweet persimmon | 0605 | - |
| 배추 Cabbage | 1001 | 쌈배추 08, 절임배추 11 |
| 미나리 Water dropwort | 1009 | - |
| 무 Radish | 1101 | 다발무 06 (세척무 18 is **kept**: washed fresh radish) |
| 감자 Potato | 0501 | - |
| 양파 Onion | 1201 | 깐양파 04 |
| 대파 Korean leek | 1202 | 깐대파 02 |
| 마늘 Garlic | 1209 | Include list only (below) |
| 고추 Dried red pepper | 1207 (건고추) | Market size and growth not computed, shown as `-` (§3.6) |

**Garlic include list** (2026-12-02):

| Group | Sub-codes |
| --- | --- |
| Domestic peeled garlic | 41 한지, 42 대서, 43 남도 |
| Whole garlic | 03 · 22 · 23 (new-season), 01 · 02 · 32 · 33 (storage), 11 · 60 · 62 (new codes in 2026, moved from existing whole-garlic codes) |
| Not included | Imports (16, 18, 98), garlic scapes (07, 17), green garlic (05), ground garlic (19), other (99), unnamed codes (00, 04, 06, 08, …) |

Garlic uses an include list because code 1209 mixes imports, processed products, green garlic, and scapes (about 20% of recent 12-month volume), and new codes appear each year.

**Exclusion lists in the script** also name some import codes explicitly (for example 포도 97·98, 배추·양파·대파 98). These are caught by the automatic import rule as well; the result is the same.

### 3.4 Outlier and Correction Rules

Applied in this order to each trade inside the item scope:

| Step | Rule |
| --- | --- |
| 1 | **Negative trades** (volume < 0 or value < 0, i.e. corrections) are all excluded. Counts and tonnes over 24 months are reported per item. They cannot be reliably matched to the original trade |
| 2 | **Zero-value trades** (volume > 0, value = 0) are treated as outliers and excluded |
| 3 | **k = 10 price rule:** a trade is excluded if its price per kg is below 1/10 or above 10 times the median price per kg of the same **item · sub-code · year · package unit (`unit_qty`)** |
| 3a | The median is a **trade-count median** (not volume-weighted, which large erroneous trades pull) computed from normal trades only (volume > 0 and value > 0) |
| 3b | If a package-unit group has **fewer than 30 trades**, the item · sub-code · year median is used instead |

- **Why package unit:** in 배추 기타(99), small packs (high price per kg) and 10–12 kg net trades are mixed. Without the package unit, normal net trades were removed (4.15% of 24-month cabbage volume).
- **Why k = 10:** k = 20 catches only the garlic error; k = 5 also removes normal low-grade trades (apple +16.2% → +13.3%).
- **Effect:** steps 1–2 change recent 12-month volume by at most about ±100 tonnes per item and leave every growth rate unchanged to one decimal place (issue #19). Zero-value trades are ≤ 0.1% of item volume; negative trades are ≤ 0.11% of trade counts.
- **Package-unit check:** if any trade lacks `unit_qty`, the script prints the share and writes it to the result. Current data: 0 rows missing.

**Data quality note — Ulsan peeled garlic (대서 42):** 110 trades at 50 KRW/kg from 2024-12-19 (normal median at the same market: 7,470 KRW/kg), 5,054 tonnes in the recent 12 months. All are removed by the k = 10 rule. Without the rule, garlic growth would be +7.8% (calculated before the 2026 new codes were added) instead of −6.5%: the erroneous trades reverse the direction. The rule is applied on every collection because such trades may recur.

### 3.5 New-Code Check

- The recent 12-month national sub-code list is saved as the **baseline** (`bs01_code_baseline_2025-11_2026-10.csv`, 626 codes, each with status included / excluded / excluded (import)).
- On each new collection, a domestic sub-code **not in the baseline** whose volume share exceeds **1%** of its item is reviewed: for garlic, whether to include it; for other items, whether to exclude it (for example a processed product).
- Status: the baseline file exists; the automatic 1% check is a follow-up (§6).

### 3.6 Dried Red Pepper (고추) — Not Computed

- Market size and growth are **not computed** and are shown as `-`. They are not used in grading.
- Reason: dried red pepper (1207) shows only **536 tonnes** in the recent 12 months (about 540 tonnes a year), under 1% of total pepper volume. Most dried pepper does not pass through wholesale markets; 2021–2024 shows the same pattern.
- Screen text: "건고추는 도매시장 경유 거래가 적어(연 약 540톤) 시장 규모를 나타내지 못함".
- The 정산정보 volumes (recent and previous 12 months) stay in the mart and the API as reference values; screens show `-` with the reason for both market size and growth (이선진, 2026-12-14).
- Price (KAMIS 화건), interest, and seasonality for pepper are still used. Green pepper (1205) and red pepper (1208) are different products and are not included.

### 3.7 Results (fixed 2026-12-02)

Recent 12 months 2025-11 to 2026-10 vs previous 12 months 2024-11 to 2025-10, after §3.3–§3.4.

| Rank | Item | Recent 12-month volume (t) | Previous 12-month volume (t) | Growth (%) |
| --- | --- | ---: | ---: | ---: |
| 1 | 감귤 Tangerine | 199,624 | 161,030 | +24.0 |
| 2 | 수박 Watermelon | 235,025 | 198,319 | +18.5 |
| 3 | 사과 Apple | 338,404 | 291,902 | +15.9 |
| 4 | 복숭아 Peach | 97,624 | 86,185 | +13.3 |
| 5 | 양파 Onion | 515,995 | 471,346 | +9.5 |
| 6 | 딸기 Strawberry | 67,114 | 62,634 | +7.2 |
| 7 | 참외 Korean melon | 90,791 | 84,714 | +7.2 |
| 8 | 미나리 Water dropwort | 24,775 | 23,928 | +3.5 |
| 9 | 무 Radish | 390,540 | 381,030 | +2.5 |
| 10 | 대파 Korean leek | 210,685 | 209,402 | +0.6 |
| 11 | 감자 Potato | 201,279 | 201,409 | −0.1 |
| 12 | 배추 Cabbage | 293,575 | 296,278 | −0.9 |
| 13 | 마늘 Garlic | 29,981 | 32,057 | −6.5 |
| 14 | 포도 Grape | 105,737 | 116,091 | −8.9 |
| 15 | 단감 Sweet persimmon | 51,441 | 57,202 | −10.1 |
| - | 고추 Dried red pepper | 536 | - | - |

- **Garlic reference:** peeled only −3.9% (22,729 t), whole only −13.9%. Both move in the same direction as the combined value; show both with the garlic result.
- Volumes are from the merged script in data PR #5 (issues #19 and #21); growth rates are identical to the values fixed in issue #11. Dried red pepper shows `-` for rank, previous 12-month volume, and growth (§3.6).

### 3.8 Output Contract and Reproduction

| Item | Value |
| --- | --- |
| Script | `fresh-adventure-data/scripts/settlement/make_bs01_k10.py` (requires complete collection; stops if any query unit is incomplete) |
| Output | `data/processed/settlement/bs01_market_growth_k10.csv` (not in Git) |
| Key columns | item, `status` (`available` \| `na`), `na_reason`, scope (codes), recent and previous 12-month tonnes, growth % (empty when `status` is `na`, §2 rule 1; pepper since data repository PR #10), reference trade value, outlier share (24 months), zero-value and negative trade counts and tonnes, package-unit missing share, note |
| Baseline | `data/processed/settlement/bs01_code_baseline_2025-11_2026-10.csv` |
| API | Follows the API_SPEC draft conventions (issue #14): `status: available | na`, `na_reason`, null instead of 0 |

### 3.9 Interpretation Limits

- **Wholesale-market volume only.** Direct trade, online channels, and contract farming are not included. Items that bypass wholesale markets (dried pepper) are not computed and shown as `-`.
- **One-year comparison.** Growth reflects that year's harvest and weather. Always show the period.
- **Scope differs by indicator for garlic.** Market size uses peeled + whole garlic; price and volatility use 깐마늘 대서 (03, 04); interest uses all garlic. Show the scope on screen.

---

## 4. BS02 Market Price Trend and Volatility

### 4.1 Definition

| Item | Definition |
| --- | --- |
| Price index | Monthly KAMIS wholesale average price of the cost variety ÷ mean of the **same variety, same calendar month, 2021–2025** × 100 |
| Volatility | Coefficient of variation (CV) of the price index = sample standard deviation ÷ mean × 100 |
| Window | Recent 24 months, 2024-12 to 2026-11 |

**Why an index against the same month:** the index removes normal seasonal movement, so the CV measures unusual price swings, not seasonality (seasonality is a separate indicator owned by 지혜인). It also avoids false jumps when the cost variety changes between months (apple 후지 ↔ 홍로, garlic 03 ↔ 04).

### 4.2 Data Source and Cost Varieties

| Item | Value |
| --- | --- |
| Source | KAMIS daily wholesale (중도매) prices, monthly averages, 2021-01 to 2026-11 |
| Input file | `bs02_kamis_wholesale_monthly_cost_variety_2021-01_2026-11.csv` (김민지, 2026-12-02) |
| Cost varieties | Defined in 대표품목_16개_확정안 §4 (for example apple 후지 05 / 홍로 07 in Aug–Oct, garlic 깐마늘 대서 03 / 햇깐마늘 대서 04 in July, pepper 화건 00, peach 백도 01, grape 캠벨얼리 01) |
| Survey gaps | Months without survey data are not filled; they reduce the observation count |

### 4.3 Shipping Months and Seasons

- **Shipping month:** a calendar month in which the cost variety has a price in **at least 3 of the 5 years 2021–2025**. Only shipping months are used. This is computed from the data, so it is reproducible.
- **Season:** one continuous run of shipping months (runs that cross the year end, such as 단감, 감귤, 딸기, count as one). A season at the edge of the 24-month window counts only if **at least half** of its shipping months fall inside the window. Observed months in a partial season are still used in the CV.
- Year-round items count one season per 12 months.

### 4.4 Computation Conditions

The CV is computed only if **all** of the following hold in the 24-month window; otherwise the result is `na` with the failed conditions as the reason.

| Condition | Threshold |
| --- | --- |
| Observed months | ≥ 6 |
| Seasons | ≥ 2 |
| Observation rate (observed ÷ shipping months in the window) | ≥ 80% |

The earlier threshold (≥ 10 observed months) was set around 단감 and made short-season items (peach, grape) never computable. Counting seasons instead of months fixes this.

### 4.5 Months with Two Varieties (cabbage, radish)

When two cost varieties are surveyed in the same month (for example spring and winter cabbage in May), each gets an index against its own normal, and the month's index is the **average weighted by survey days** (`price_days`).

Volume weighting by crop type (from 정산정보) was tested as a reference: cabbage 29.8% vs 28.5%, radish 37.3% vs 36.1% (+1.2–1.3 %p). It slightly exceeds the 1 %p threshold set in advance, but the ranking is the same, and volume weighting is unstable in months where crop type is unknown for much of the volume (monthly median known share: cabbage 64%, radish 44%; radish July 0%). Survey-day weighting is kept because it is reproducible from KAMIS alone.

### 4.6 Display Labels

| Condition | Label |
| --- | --- |
| Seasonal item (not year-round) and computed | "시즌 한정 계산 (관측 n개월, n시즌)" |
| Computed with fewer than 10 observed months | `caution: true`, "관측이 적어 해석 주의 (관측 n개월, n시즌); 참고: 36개월 기준 x%" |
| Not computed | `status: na`, `cv_pct` empty, reason in `na_reason`; the 36-month reference is also empty |

The 36-month reference (2023-12 to 2026-11, same rules) is for interpretation only and is not used in grading.

### 4.7 Results (fixed 2026-12-02)

| Rank | Item | Shipping months | Observed | Obs. rate | Seasons | CV (%) | Label |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | 무 Radish | Year-round | 24 | 100% | 2 | **36.1** | Volume-weighted reference 37.3 |
| 2 | 배추 Cabbage | Year-round | 24 | 100% | 2 | **28.5** | Volume-weighted reference 29.8 |
| 3 | 양파 Onion | Year-round | 24 | 100% | 2 | 18.2 | |
| 4 | 감자 Potato | Year-round | 24 | 100% | 2 | 17.2 | |
| 5 | 대파 Korean leek | Year-round | 24 | 100% | 2 | 17.0 | |
| 6 | 복숭아 Peach | Jul–Sep | 6 | 100% | 2 | 15.5 | Seasonal; caution (36 months 12.8) |
| 7 | 사과 Apple | Year-round | 24 | 100% | 2 | 13.7 | |
| 8 | 감귤 Tangerine | Oct–Feb | 10 | 100% | 2 | 12.9 | Seasonal |
| 9 | 미나리 Water dropwort | Year-round | 24 | 100% | 2 | 12.5 | |
| 10 | 단감 Sweet persimmon | Oct–Feb | 8 | 80% | 2 | 10.4 | Seasonal; caution (36 months 17.3) |
| 11 | 수박 Watermelon | Year-round | 24 | 100% | 2 | 10.3 | |
| 12 | 참외 Korean melon | Mar–Aug | 12 | 100% | 2 | 9.8 | Seasonal |
| 13 | 포도 Grape | Jul–Oct | 8 | 100% | 2 | 8.2 | Seasonal; caution (36 months 17.4) |
| 14 | 마늘 Garlic | Year-round | 24 | 100% | 2 | 7.1 | |
| 15 | 딸기 Strawberry | Dec–May | 10 | 83% | 2 | 5.6 | Seasonal |
| 16 | 고추 Dried red pepper | Year-round | 24 | 100% | 2 | 2.1 | |

All 16 items are `available`. Input file SHA-256 prefix: `a430fec26cbd`.

### 4.8 Output Contract and Reproduction

| Item | Value |
| --- | --- |
| Script | `fresh-adventure-data/scripts/kamis/make_bs02_volatility.py` |
| Output | `data/processed/kamis/bs02_price_volatility_2024-12_2026-11.csv` (not in Git) |
| Columns | `item, status, cv_pct, na_reason, caution, caution_reason, shipping_months, shipping_in_24m, observed, obs_rate_pct, seasons, idx_min, idx_max, cv_36m_ref_pct, note` |
| Null rules | `cv_pct`, `idx_min`, `idx_max`, and `cv_36m_ref_pct` are empty when not computable or when `status` is `na` |
| Monthly index output (heatmap) | `data/processed/kamis/bs02_price_index_monthly_2024-12_2026-11.csv` (not in Git), written by the same script: one row per item and window month (16 × 24). `index_pct` is the same monthly index used for the CV (100 = normal) |
| Monthly index columns | `item, ym, month, shipping_month, status, index_pct, na_reason` |
| Monthly index null rules | `index_pct` is empty with `status: na` when the month is outside the shipping months (`출하 기간 아님`), has no survey price (`조사 가격 없음`), or has no 2021–2025 normal for its variety (`평년(2021~2025) 기준 없음`). Screens show these cells as `-` or grey, never as 100 or 0 |
| Heatmap use | Item × month price index heatmap: columns are the 24 months, colour around 100. Rows are only the items the user selected: **Product Intelligence** shows one row for the selected item; **Candidate Comparison** shows one row per selected candidate, up to four (MVP F8: two candidates P0, up to four P1). The output file keeps all 16 items; screens select rows by item. It shows when each item was above or below its normal and how much it swung; it is a display of BS02, not a new indicator, and it is not a grade input |
| API | API_SPEC draft endpoint 4.6 (issue #14) |
| Tests run | Monthly index output (2026-12-07, test data): the volatility table is byte-identical to the previous script; each item's monthly `index_pct` range equals its `idx_min`–`idx_max`; a missing shipping month gives `조사 가격 없음`. Real data (2026-12-07, 김민지, data repository PR #11): volatility table byte-identical before and after the change and to the 12/2 result; 384 rows (294 with values; 86 `출하 기간 아님`, matching `shipping_month=false`; 4 `조사 가격 없음`: 단감 2026-01·02, 딸기 2025-05·2026-05; 0 `평년(2021~2025) 기준 없음`); no row where `status`, `index_pct`, and `na_reason` disagree; per-item min/max equal `idx_min`/`idx_max` and shipping and observed month counts equal `shipping_in_24m`/`observed` for all 16 items; index range 57.6–189.2. Volatility table: real data reproduces the table; peach without 2025-08 → `na` ("관측 5개월 (6개월 미만)"); grape with the recent 24 months removed → `na` with two reasons and empty index and reference fields |

### 4.9 Interpretation Limits

- **Market price ≠ purchase cost.** The CV describes KAMIS wholesale price swings, not a retailer's purchase price risk.
- **Seasonal items compare two seasons**, so the value depends on those years' harvests. Grape doubles to 17.4% over 36 months because 2024 (a low-price year) enters the window.
- **Strawberry November excluded.** 2026-11 had 10 survey days, but November had prices in only 2 of 5 years, so it is not a shipping month. If the season keeps starting earlier, the value may change at the next update.
- **Dried pepper is lowest (2.1%)** because the 화건 30 kg price stayed at about 650,000–680,000 KRW over the 24 months (checked in the data).
- **Normal period overlaps the window.** 2025 is part of both the 2021–2025 normal and the 24-month window.
- **Months with few survey days** (for example peach 2026-09, 3 days) are kept and only flagged in this version.

### 4.10 Shipping Season (Supply Calendar)

The months in which each item is mainly shipped to public wholesale markets, and its last month. Rules decided in issue #72 (2026-12-08).

| Item | Value |
| --- | --- |
| Used by | Briefing badges **"제철"** (current month within the season) and **"제철 끝물"** (current month = last month), [MARKETING_ANALYTICS](MARKETING_ANALYTICS.md) §5.2.1; shipping months in [근거 보기] of the interest-surge and upcoming-season cards; the **shipping period in Product Intelligence** (issue #82; the product-search screen and its shipping-period filter were removed). All read the same file, so they show the same months |
| Product Intelligence display | Season months plus the badge judgement for the current month: for example "출하 시기: 7–9월 · 지금 제철", or "지금 제철 끝물" in the last month; outside the season, the months only. Year-round items: "연중 출하". 고추 (`na`): "-". "지금 제철" and "지금 제철 끝물" follow the same rule as the briefing badges |
| Not | A grade input, or a demand season. The interest (demand) season is MARKETING_ANALYTICS §3; screens keep the two apart |

**Rules**

| Items | Basis (`basis`) | Rule |
| --- | --- | --- |
| Six fruits whose KAMIS shipping months are not year-round: 딸기, 참외, 포도, 감귤, 복숭아, 단감 | `kamis` | The KAMIS shipping-month run of §4.3 and §4.7. Start = first month, last month = end |
| KAMIS year-round items except 고추: 수박, 사과, 배추, 미나리, 무, 감자, 양파, 대파, 마늘 | `settlement` | 정산정보 monthly volume, mean per calendar month over 2021–2025 (a month without trade counts as 0). **Seasonal** if the lowest month is below **10%** of the peak month; otherwise **year-round**. Season months are the months at or above **50%** of the peak; if they are not contiguous, the longest contiguous run (across the year end) is the season. If two runs are equally long, the one that starts in the earlier calendar month is used (no current item is affected) |
| 고추 Dried red pepper | - | `status: na`: dried and stored, with few public wholesale trades (the same reason as §3.6) |

**Why two bases.** KAMIS has a survey price in every month for items grown under cover or stored (수박, 사과, and the vegetables), so KAMIS months cannot show when most of the volume is shipped. Wholesale volume can. For the six fruits, KAMIS months already show a clear season and match §4.7.

**Results** (settlement input: data repository PR #24 monthly volume, BS01 rules applied)

| Item | Type | Basis | Season | Last month (끝물) | Lowest ÷ peak month (%) |
| --- | --- | --- | --- | --- | ---: |
| 딸기 Strawberry | Seasonal | kamis | Dec–May | May | - |
| 수박 Watermelon | Seasonal | settlement | May–Jul | Jul | 1.5 |
| 참외 Korean melon | Seasonal | kamis | Mar–Aug | Aug | - |
| 포도 Grape | Seasonal | kamis | Jul–Oct | Oct | - |
| 감귤 Tangerine | Seasonal | kamis | Oct–Feb | Feb | - |
| 복숭아 Peach | Seasonal | kamis | Jul–Sep | Sep | - |
| 단감 Sweet persimmon | Seasonal | kamis | Oct–Feb | Feb | - |
| 사과 Apple | Year-round | settlement | - | - | 27.4 |
| 배추 Cabbage | Year-round | settlement | - | - | 25.6 |
| 미나리 Water dropwort | Year-round | settlement | - | - | 32.6 |
| 무 Radish | Year-round | settlement | - | - | 65.6 |
| 감자 Potato | Year-round | settlement | - | - | 37.1 |
| 양파 Onion | Year-round | settlement | - | - | 45.1 |
| 대파 Korean leek | Year-round | settlement | - | - | 81.4 |
| 마늘 Garlic | Year-round | settlement | - | - | 24.3 |
| 고추 Dried red pepper | `na` | - | - | - | - |

`-` · year-round items have no season (not applicable); `kamis`-basis fruits do not use the volume ratio (not applicable); 고추 is not computed (`na`, same reason as §3.6).

- Seven items can carry a badge: the six fruits and 수박. 수박 months against the June peak: May 57%, July 90%, August 37%, so the season is May–July and July is its last month.
- The 10% threshold is far from every result: 수박 1.5% against the lowest year-round item, 마늘 24.3%. A first run on settlement totals before the BS01 rules (2026-12-08) gave the same seasons and types (수박 1.6%).

**Output contract**

| Item | Value |
| --- | --- |
| Script | `fresh-adventure-data/scripts/settlement/make_bs02_shipping_season.py` (`--settlement <file> --input-note <text>`; standard library only) |
| Input | `settlement_monthly_volume_2021-01_2025-12.csv` (김민지, data repository PR #24; columns `item, ym, volume_kg`); KAMIS months from §4.7 |
| Output | `data/processed/kamis/bs02_shipping_season.csv` (not in Git), 16 rows |
| Columns | `item_id, item, season_type, basis, season_start_month, season_end_month, min_to_peak_pct, status, na_reason, input_note, fetched_at` |
| Null rules | Year-round: start and end months empty. `kamis` basis: `min_to_peak_pct` empty. `na`: all season fields empty, reason in `na_reason`. Screens show "연중 출하" for year-round items and "-" for `na`, with `na_reason` where the evidence is shown; never 0 |
| Year-end seasons | Start month later than end month (딸기 12–5, 감귤 and 단감 10–2) |
| `fetched_at` | 2026-12-02, the fetch date of the KAMIS and 정산정보 source data |
| Mart and API | Mart table `bs02_shipping_season` (김민지, data repository PR #38): `kamis`-basis months are checked against `shipping_months` in the BS02 volatility output. API: `GET /v1/items` (API_SPEC §2) |

**Heatmap vs. badge (issue #76, 2026-12-09).** The heatmap's `shipping_month` (§4.8) stays on the KAMIS basis: it marks the months that have a comparable price. The badge uses this section: it marks the months with most of the volume. So 수박 shows a price in all 24 heatmap months but a badge only in May–July. This is expected. Moving the heatmap to settlement months would hide 수박 prices from August to April and change its CV in §4.7. Screens label the two: heatmap legend "회색 = 가격 조사 없음 (KAMIS)"; badge [근거 보기] "도매시장 출하 물량 기준".

**Interpretation limits**

- **Public wholesale markets only.** Direct trade and online sales are not in 정산정보.
- **Average of five years, by month.** A given year can start or end earlier. "제철 끝물" means the last month of the usual season, not a forecast of when supply ends.
- **Thresholds are team choices** (10% and 50%, issue #72). They are recorded here so that a change is visible; the current results do not depend on them closely (see above).
- **Update.** Rerun when a new full year of 정산정보 volume is added or a threshold changes. The fruit months change only if §4.7 changes.

---

## 5. BS03 Introduction Simulation Formulas

The MD enters assumptions and the service calculates the result. Results are calculations under the MD's assumptions, not forecasts or recommendations (PTS §12.2), and are never grade inputs (PTS §8.3 item 7). Additions beyond the proposal (profit, ROI, purchase-price variation) and the role split were agreed by the team in issue #98 (2026-12-10).

### 5.1 Inputs

| Symbol | Input | Unit | Required | Validation |
| --- | --- | --- | --- | --- |
| P | Selling price | KRW per base unit | Yes | Integer ≥ 1 |
| C | Purchase price | KRW per base unit | Yes | Integer ≥ 1 |
| Q | Expected sales quantity (= reference initial order quantity) | Base unit | Yes | Integer ≥ 1 |
| F | Fixed cost (for example detail page, photography, listing fee) | KRW | No | Integer ≥ 0 |
| r | Sales commission, % of the selling price | % | No | 0 ≤ r < 100, up to one decimal |
| S | Shipping cost | KRW per parcel | No | Integer ≥ 0 |
| G | Packaging cost | KRW per parcel | No | Integer ≥ 0 |
| B | Units per box (한 상자 양): base units in one parcel | Base unit | No | Integer ≥ 1 |
| m | Target margin rate (목표 마진) **[Proposed]**, on the same basis as `net_margin_pct` (§5.2.1) | % of the selling price | No | 0 ≤ m < 100, up to one decimal |

- **Base unit:** kg for every item except 수박 Watermelon, which uses **pieces (개)** because KAMIS surveys it per piece.
- **Empty fixed cost** is calculated as 0 and shown as "고정비 미반영". An entered 0 does not show this label.
- **Starting values of r, S, G, and B** (issues #164 and #194, fe issue #61): the screen starts with r = 10%, S = 5,700 (수박 4,700), G = 1,700, and B = 10 (수박 1). They are starting points the MD changes, **not confirmed costs**. The server never fills them in: an input that is not sent counts as empty.
  - r: average effective commission of online malls, 10.0% (공정거래위원회, published 2025, 2024 transactions, all products). It includes part of the logistics cost, so it can overlap with S.
  - S: Korea Post counter price for ordinary parcels (창구접수 일반소포), [official price list](https://parcel.epost.go.kr/parcel/use_guide/charge_1.jsp), checked 2026-12-29. 5,700 KRW is the band over 10 kg up to 15 kg, because 10 kg of produce plus the box is over 10 kg. 수박 uses 4,700 KRW, the band over 7 kg up to 10 kg, for one fruit with its box; if it is over 10 kg, the price is 5,700. Both bands are in the size group whose three sides add up to over 100 cm and at most 120 cm; the No. 4 box below is 100 cm, so weight sets the price. Korea Post charges by weight or size, whichever is larger.
  - Limits of S: ordinary parcels have no tracking and no compensation for loss, and arrive in about three days (D+3). Registered parcels (등기소포, next day) cost 7,000 KRW in the same band (수박 6,000). A company's contract price can be lower than the counter price.
  - G: one Korea Post No. 4 box (410 × 310 × 280 mm), 1,700 KRW. The price list above does not give box prices, so two reports are used: the price since 2022-04-15 ([News1, 2022-04-24](https://news.nate.com/view/20220424n01028)) and the same price in a table on the government news site ([korea.kr, 2025-08-30](https://www.korea.kr/news/reporterView.do?newsId=148948357)). **The current price has not been confirmed with Korea Post.** Padding, tape, and ice packs are not included, and whether 10 kg of each item fits in this box was not checked.
  - With B = 10, S and G come to 740 KRW per kg (before 0.19: 400); for 수박, 6,400 KRW per piece (before: 4,000). For reference, the KREI 2022 survey averages were 5,305 KRW for shipping and 3,226 KRW for packaging.
  - B: set by the team, with a warning on the screen until the MD changes it, because the result depends strongly on it.
- **Empty r, S, or G** is calculated as 0. **Empty B:** S and G are left out of the calculation (D = 0). Each case is shown as "미반영" for the cost concerned.
- **VAT** is not an input: unprocessed farm products are exempt. The screen may show the field empty.
- **Empty required input:** nothing is calculated; the result is `na` with the missing inputs named. One exception **[Proposed]**: if only C is empty and m is entered, the target cost is still given (§5.2.1).
- **Invalid input:** negative, decimal, or non-numeric values, and 0 for P, C, Q, or B, give `invalid`. Of these inputs, only r and m may have a decimal (one place). If one input is empty and another is invalid, `invalid` comes first.
- Each input also takes a **source** (for example competitor survey, supplier quote, "내 추정") and a **checked date**. P1 uses the source of P, C, and Q; P7 uses the checked date of P, C, Q, and F (§5.4). For r, S, G, and B they are recorded but not used by P1 or P7, because the values begin as starting values. Dates follow Korean time; a future date is invalid.
- KAMIS values (K in §5.5 and the retail reference price in §5.5.1) are never auto-filled into inputs (TEAM_ROLES I-53).
- **Weight of one piece or head** (§5.5.1) is a separate optional input. It is used only to show the retail reference price per kg and never enters the formulas in §5.2.
- **Target margin m [Proposed]** is a goal the MD sets, not a fact to check: it takes no source or checked date, and P1 and P7 do not use it. Empty m: the results of §5.2.1 are left out and everything else stays the same. An entered 0 is a target of 0% (no loss), not empty. The screen does not fill it in.

### 5.2 Formulas

r is entered in percent. In the formulas, r means the entered value ÷ 100 (10.0 → 0.10).

| Output | Formula | Meaning |
| --- | --- | --- |
| Reference initial order amount A (참고 초도 발주 금액) | Q × C | Cost of buying the assumed quantity; not a confirmed order |
| Expected revenue R (예상 매출) | Q × P | If the **whole** assumed quantity is sold |
| Delivery cost per base unit D (1kg당 배송·포장비) | (S + G) ÷ B; 0 if B is empty | Parcels are not rounded up: a last box that is not full costs a little more in practice |
| Net receipt per base unit U (1kg 팔고 받는 돈) | P × (1 − r) − D | What is left of the selling price after commission and delivery |
| Expected profit V (예상 이익) | Q × U − A − F | What remains if the **whole** assumed quantity is sold |
| Margin rate (마진율), `net_margin_pct` | V ÷ R | The margin rate shown on screens. Based on the **selling price**, after **all** costs including fixed cost, so that R × margin rate = V |
| Margin rate before fixed cost (고정비 빼기 전 마진율), `margin_pct` | (U − C) ÷ P | Shown only in the explanation of the margin rate. The name keeps its meaning since v0.8 (fixed cost not deducted); commission and delivery are now deducted |
| Break-even selling price (손해 안 보는 판매가) | ⌈(C + D + F ÷ Q) ÷ (1 − r)⌉ | Lowest whole-KRW price without a loss if the whole quantity is sold |
| Break-even quantity (손익분기 판매량) | ⌈(A + F) ÷ U⌉; none if U ≤ 0 | Smallest quantity whose net receipts recover the order amount and fixed cost |
| Break-even sales rate (손익분기 판매율) | (A + F) ÷ (Q × U); none if U ≤ 0 | Share of the order that must be sold to recover the cost. Uses the exact value, not the rounded-up quantity |
| Return on investment (투자 수익률) | V ÷ (A + F) | Profit relative to the money spent |

- **Break-even basis (direct purchase):** the order amount is already spent when the order is placed. Break-even is therefore the point where net receipts recover **order amount + fixed cost**, not the usual F ÷ (P − C). Screens state this basis.
- **Not included:** advertising, disposal and return losses, and VAT. Actual profit can be lower.
- **Checks (unit tests):** if U > 0, (1) ROI = 1 ÷ break-even sales rate − 1; (2) V ≥ 0 exactly when the break-even sales rate ≤ 100%. Always: (3) C + P × r + D + F ÷ Q + V ÷ Q = P; (4) V ≥ 0 at the break-even selling price and V < 0 at 1 KRW less. (5) With r, S, G, and F at 0, break-even sales rate = C ÷ P = 1 − margin rate, and the two margin rates are equal. All hold before rounding.

### 5.2.1 Target Margin and Limits [Proposed]

Proposed by 김한승 (main issue #194, 2026-12-29). With a target margin rate m, the service works back from the §5.2 formulas: how far a quote can go, how low the selling price can go, and how much is left for advertising. m is entered in percent; in the formulas it means the entered value ÷ 100.

| Output | Formula | Held fixed |
| --- | --- | --- |
| Target cost (목표 원가): highest purchase price for the target margin | ⌊P × (1 − r − m) − D − F ÷ Q⌋; none if below 1 | P, Q, and costs |
| Gap to the target cost | C − target cost; none if there is no target cost or C is empty | As above |
| Lowest selling price (판매가 하한) | ⌈(C + D + F ÷ Q) ÷ (1 − r − m)⌉ | C, Q, and costs |
| Discount limit, target margin (할인 한도, 목표 마진) | 1 − (C + D + F ÷ Q) ÷ ((1 − r − m) × P) | C, Q, and costs; no advertising |
| Discount limit, no loss (할인 한도, 손익분기) | 1 − (C + D + F ÷ Q) ÷ ((1 − r) × P) | As above |
| Advertising limit (광고비 한도) | Amount: V − m × R. Rate: V ÷ R − m | P (no discount), C, Q, and costs |

- **With m = 0** these are the no-loss values: the lowest selling price equals the break-even selling price, the two discount limits are equal, and the advertising limit equals V.
- **The discount limit and the advertising limit cannot be added.** Each assumes the other is not used: at the full discount nothing is left for advertising, and the reverse. The screen says so (§5.7).
- **Target cost without a quote:** the formula does not use C. If only C is empty, the simulation stays `na` with C named as missing, and the target cost is still given; the other results of this section need C and are left out. C does not have to be guessed to see how far a quote can go.
- **Discount limit:** Q, D, and F stay the same, and the commission is taken from the lowered selling price. A supplier's share of promotion costs is not included. The limit is counted from the regular price: if a promotion price is entered as P, it would be a further cut from that price, so the screen hides it (지혜인, issue #194).
- **Limits, not advice:** they do not say how much to discount or advertise, and they do not forecast sales. The screen says so (§5.7).
- **Not used in** the basic result (§5.2), review points, the purchase-price variation (§5.6), and the sourcing grade.

| Case | Result |
| --- | --- |
| m empty | No target-margin results |
| Only C is empty | Target cost only |
| P or Q is empty | The whole simulation is `na` (§5.1), so there are no target-margin results |
| r + m ≥ 100% | All target-margin results are `na`, with the reason |
| Target cost below 1 | No value; the reason is shown |
| Discount limit (target margin) < 0 | No value; the lowest selling price is still shown |
| Discount limit (no loss) < 0 | No value; the reason is shown |
| Advertising limit < 0 | No value; the shortfall is shown as a positive amount and rate |
| A limit is exactly 0 | Shown as 0 |

**Checks (unit tests), before rounding:** (1) C ≤ target cost, discount limit (target margin) ≥ 0, and advertising limit ≥ 0 are all true or all false. (2) At the target cost in whole KRW the margin rate is at least m; at 1 KRW more it is below m.

**Before a quote: target cost at the regular and the promotion price.** Proposed by 김한승 and agreed by 이선진 (main issue #194, 2026-12-31). The target-cost screen (`POST /v1/simulations/target-plan`) shows how far a quote can go before there is one, at the regular price and, if the MD enters one, at a promotion price. It uses the inputs of §5.1 without C, and two optional ones:

| Symbol | Input | Unit | Validation |
| --- | --- | --- | --- |
| P′ | Promotion price (행사가) | KRW per base unit | Integer ≥ 1. P′ ≥ P is not an input error (422): only the promotion values are left out (see the cases below) |
| E | Promotion advertising cost (행사 광고비): the total our company pays for this promotion | KRW | Integer ≥ 0 |

| Output | Formula |
| --- | --- |
| Target cost, regular price | ⌊P × (1 − r − m) − D − F ÷ Q⌋, as above |
| Break-even purchase price (손익분기 매입가), regular price | ⌊P × (1 − r) − D − F ÷ Q⌋: the target cost at m = 0 |
| Target cost, promotion price (행사 목표 원가) | ⌊P′ × (1 − r − m) − D − (F + E) ÷ Q⌋ |
| Break-even purchase price, promotion price | ⌊P′ × (1 − r) − D − (F + E) ÷ Q⌋ |
| Gap between the two target costs | Regular − promotion, from the whole-KRW values |

- **E is spread over Q like fixed cost.** Q is the same reference initial order quantity as in §5.1: the promotion values assume that the **whole** quantity is sold at P′. If only part of it is sold in the promotion, the real advertising cost per unit is higher.
- **Do not count a cost twice:** an advertising cost already included in F is not entered again as E. A part paid by the supplier or the channel is not included in E.
- **E belongs to the promotion price only.** It never changes a regular-price value. An empty E is calculated as 0. Without P′ there are no promotion values and E is not used.
- **After a quote, E counts at the promotion price too** (since 0.21). When `POST /v1/simulations` calculates with P′ as the selling price, F + E takes the place of F in every formula of §5.2, §5.2.1, and §5.6. The promotion target cost, the gap to it, and the margin rate are then the same before and after a quote. Until 0.20, E was used only before a quote, so a quote above the promotion target cost could still be shown as reaching the target margin. The advertising limit is then what can be spent **on top of** E. E is shown apart from the fixed cost, and an empty F is still "고정비 미반영".
- **Not the two limits:** the discount and advertising limits above each assume the other is not used. Here the lowered price and the advertising cost are both taken into account.

| Case | Result |
| --- | --- |
| P, m, or Q is empty | `na` with the missing inputs named; C is never named |
| P′ ≥ P | Promotion values and the gap: none, with the reason. The regular values are still given |
| r + m ≥ 100%, or a target cost below 1 | That target cost has no value, with the reason; the break-even purchase price is still given if it is 1 or more. The gap needs both target costs |

**Checks (unit tests):** (1) with E = 0, the promotion values equal the regular ones calculated with P′ as the selling price; (2) E and F are interchangeable: moving an amount from E to F gives the same promotion values; (3) before rounding, at the promotion target cost the margin rate after E is at least m, and at 1 KRW more it is below m; (4) for the same inputs, `simulations` with P′ and E gives the same promotion target cost as `target-plan`.

### 5.3 Rounding

| Value | Rule |
| --- | --- |
| A, R | Always whole KRW because the inputs are integers; no rounding |
| V and amounts per base unit (D, U, commission, fixed cost, promotion advertising cost, profit) | Calculated without rounding; shown in whole KRW, **half up**. Rounded parts can differ from the total by 1 KRW |
| Break-even selling price | Rounded **up** to whole KRW: rounding down would give a price that makes a loss |
| Target cost, break-even purchase price, lowest selling price (§5.2.1) **[Proposed]** | Target cost and break-even purchase price rounded **down**, selling price rounded **up**, to whole KRW: the other way would miss the target |
| Discount and advertising limits (§5.2.1) **[Proposed]** | Calculated without rounding, then rounded **down**: rates to one decimal, amounts to whole KRW. A shortfall is rounded **up**. A limit is never shown larger than it is |
| Break-even quantity | Rounded **up** to a whole base unit (TEST_PLAN F9). The exact value is also returned to two decimals |
| Both margin rates, ROI, break-even sales rate | Calculated without rounding; shown in % to one decimal, **half up** (ROUND_HALF_UP) |
| Comparison with thresholds (0%, 70%, 100%, ±30%) | Uses values before rounding |

- Round once, at the end. A rounded value is never used in another calculation.
- Use `Decimal`, not float or Python's `round()`: `round()` turns 12.25% into 12.2%, while half up gives 12.3% (T8). Negative values round by absolute value (−16.67% → −16.7%). A value that rounds to 0 is shown without a sign: 0.0%, not −0.0% (C8).

### 5.4 Review Points

Review points tell the MD what to check again. They do not affect the result or the grade. Display order: P4, P3, P6, P2, P5, P1, P7.

| ID | Condition | Note |
| --- | --- | --- |
| P1 | The source of P, C, or Q is "내 추정" or empty | Empty means `null` or only spaces. Each input is judged separately. r, S, G, and B are not judged by P1 or P7 |
| P2 | 70% ≤ break-even sales rate ≤ 100% | |
| P3 | U ≤ C (a loss on every unit, even before fixed cost) | The calculation still runs |
| P4 | Break-even sales rate > 100%, or U ≤ 0 | The cost is not recovered even if everything is sold |
| P5 | \|C − K\| ÷ K ≥ 30% | K = KAMIS wholesale price per base unit (§5.5) |
| P6 | The item's sourcing grade is N/A | |
| P7 | An input was checked **30 or more days** ago | 29 days: not shown; 30 days: shown. An empty fixed cost and an input without a date are skipped |

### 5.5 KAMIS Reference Price K

K = monthly average ÷ KAMIS unit (kg), from the wholesale prices of the cost varieties (§4.2).

- **Month:** the latest month in the KAMIS data (now 2026-11). If the item has no survey price in that month (off-season), K and P5 are shown as "-". An older price is not used, because comparing it with today's quote would mislead. Only the market card of the target cost screen can show another month (§5.5.3).
- **Two varieties in that month** (배추, 무): average weighted by survey days, as in §4.5.
- K is for reference: "시장 가격 ≠ 매입 원가".

| KAMIS unit | Items |
| --- | --- |
| 1kg | 대파 |
| 2kg | 딸기 |
| 3kg | 포도 |
| 4kg | 복숭아 |
| 5kg | 감귤 |
| 8kg | 미나리 |
| 10kg | 참외, 사과, 단감, 배추 (net of three heads) |
| 15kg | 양파 |
| 20kg | 무, 감자, 마늘 |
| 30kg | 고추 |
| 1 piece | 수박 (no conversion; KRW per piece) |

A unit that is not in this table is not converted; K and P5 are shown as "-".

### 5.5.1 KAMIS Retail Reference Price (selling price)

The retail reference price is shown **next to the selling price P**, as K is shown next to the purchase price C (issue #164). It tells the MD what large retailers charge for the item. It is never an input and changes no result.

| Item | Rule |
| --- | --- |
| Source | KAMIS daily retail (소매) prices, business type **유통업체** (large retailers such as hypermarkets), all regions. These are the rows whose market name is "A-유통" to "L-유통" in the raw data. For 2026-11 they matched the KAMIS website for all 16 items (김민지, 2026-12-21, issue #164) |
| Monthly value | Mean of the retailers for each day, then the mean of those daily values over the month |
| Variety | The cost varieties of §4.2. Two varieties in the month (배추, 무): average weighted by survey days, as for K |
| Garlic | Retail prices are not split by variety, so "깐마늘(국산)" is used (대표품목_16개_확정안 §4) |
| Grade | 상품. Items without this grade use the grade set in issue #164: 감귤 M과, 포도 L과 |
| Month | The **same month as K**. On the market card, the month of the card (§5.5.3) |
| Missing | Shown as "-" when K is "-", or when no 유통업체 price was surveyed that month. An older price is not used |

**Unit**

| KAMIS retail unit | Items | Shown as | Comparable with P |
| --- | --- | --- | --- |
| g or kg | 딸기 (500g), 미나리 and 감자 (100g), 고추 (600g), 포도, 양파, 대파, and 마늘 (1kg) | Converted to **KRW per kg** | Yes |
| 1 piece | 수박 | KRW per piece, the same base unit as P | Yes |
| Pieces or heads | 사과, 감귤, 참외, and 복숭아 (10개), 단감 (5개), 무 (1개), 배추 (1포기) | **KAMIS unit as it is**, for example "1포기 2,057원". Also per kg if the MD enters the weight (below) | Only per kg |

- KAMIS gives no official weight for pieces and heads, so the team sets no weight for them: an estimated weight would give a wrong price. They are converted to kg only with a weight the MD enters.

**Price per kg from the MD's weight** (fe issue #61; fields agreed by 김한승 and 지혜인, 2026-12-21)

| Item | Rule |
| --- | --- |
| Items | The seven items sold by the piece or head: 사과, 감귤, 참외, 복숭아, 단감, 무, 배추 |
| Input w | Weight of **one** piece or head in **kg**, above 0, up to three decimals. Optional and empty at first; no starting value. For example 사과 0.3, 배추 2.5 |
| Formula | Retail reference price ÷ (pieces in the KAMIS unit × w). Pieces: 10 for "10개", 5 for "5개", 1 for "1개" and "1포기" |
| Rounding | Once at the end, half up to one decimal. The monthly price before rounding is used |
| Not calculated (`null`) | w is empty, the retail reference price is "-", or the item is not one of the seven. A valid w sent for another item is ignored |
| Invalid | 0, a negative or non-numeric value, or more than three decimals: `invalid`, as in §5.1 |
| Source and checked date | Recorded like the other inputs, but not used by P1 or P7 |

- 김민지 checked the units against the raw data for 2021–2026: they do not change over the period (PR #169, 2026-12-21). 참외 and 복숭아 had no 유통업체 price in 2026-11, so that month is shown as "-". A unit that is not weight, piece, or head is shown as "-".
- **Not used in:** the calculation (§5.2), review points (§5.4), the purchase-price variation (§5.6), and the sourcing grade. There is no alert when P differs from this price.
- **Limit:** these are store prices, not online prices, and retail and wholesale grades and packing differ. The gap between this price and K is not a margin.

### 5.5.2 KAMIS Wholesale Price over 24 Months (reference) [Proposed]

Rules drafted by 김민지 (main issue #194, 2026-12-28). It tells the MD where the entered purchase price C sits against the KAMIS wholesale prices of the last 24 months. It is never an input and changes no result.

| Item | Rule |
| --- | --- |
| Window | The 24 calendar months ending at the latest month in the KAMIS data, the month of K (now 2024-12 to 2026-11). The same window as BS02 (§4.1) |
| Monthly value K_m | The same method as K (§5.5): cost varieties (§4.2), two varieties in a month weighted by survey days, divided by the KAMIS unit to give KRW per base unit. A month in which a row's unit is not in the §5.5 table has no K_m (as K is "-"); it is left out like a month without a price |
| Months without a price | Not filled and not carried over. The number of months with a price, n, is shown |
| Comparison | Each K_m against C **before rounding**: months lower, equal, and higher. An equal month is not counted as lower |
| Range | Lowest and highest K_m with their months, half up to whole KRW on the screen. If two months share the value, the later month |
| Not shown (`na`) | (1) K is "-" (no price in the latest month), or (2) n < 6, the minimum observed months of BS02 (§4.4). The reason is shown instead. No 0 or estimate. If C is empty or invalid, §5.1 applies |
| Several varieties | If the months with a price contain more than one cost variety or crop type (now 사과, 마늘, 배추, 무), the fixed wording says so |
| Prices | Nominal; no inflation adjustment |
| Not used in | The result (§5.2), review points (§5.4; P5 uses K only), the purchase-price variation (§5.6), and the sourcing grade |

- **Limit:** the first months of a season are often the most expensive (딸기: the highest month is 2026-11), so a quote received early in the season looks cheap. 배추 and 무 mix different crops.
- **Before a quote** (§5.2.1; agreed by 김한승, 이선진, and 김민지 in issue #194, 2026-12-31): there is no C, so each K_m is compared with the **regular-price target cost** in whole KRW. Every other rule is the same. The promotion target cost is not compared. Without a regular target cost the comparison is not shown; the range of the 24 months can still be shown, because it does not depend on the price compared. A month below the target cost does not mean the MD can buy at that price, so the "always" sentence of §5.7 stays with the result.

### 5.5.3 Reference Month of the Market Card [Proposed]

Requested by 지혜인; the issue records that 이선진 and 김한승 agreed verbally on 2026-12-31 (be issue #53). The market card (시세 참고) of the target cost screen (§5.2.1) shows the wholesale price, the range of the 24 months, and the retail reference price. With the latest month only, every value of an item without a price in that month was "-" (참외, 포도, and 복숭아 for 2026-11), although KAMIS has prices for earlier months.

| Item | Rule |
| --- | --- |
| Months to choose from | The months of the 24-month window (§5.5.2) that have a wholesale price K_m |
| Starting month | The most recent of them. For an item with a price in the latest month this is the latest month, as before |
| Wholesale price | K_m of the card's month, calculated as K (§5.5) |
| Retail reference price | §5.5.1 for the card's month, also the price per kg from the MD's weight. "-" if no 유통업체 price was surveyed that month |
| Range of the 24 months | Always the window ending at the latest month in the KAMIS data; it does not move with the card's month. It is shown even if the latest month has no price. With n < 6 it is not shown, as in §5.5.2 |
| No month to choose from | Every value is "-" |
| Month sent that is not one of them | `invalid`, as in §5.1 |
| Shown with the card | The **year and month** of the values. If it is not the latest month in the KAMIS data, the fixed wording of §5.7 |

- **Only for this card.** The target cost (§5.2.1), K and P5 (§5.4, §5.5), the comparison over 24 months (§5.5.2), the purchase-price variation (§5.6), and the sourcing grade do not change with the chosen month. They use the latest month in the KAMIS data, and an older price is still not compared with a quote or with the target cost.
- **Why the wording does not say "out of season":** a month can also be without a price inside the shipping season, because KAMIS did not survey it.
- **Limit:** an older month is not today's price. For seasonal items the most recent price is from the end of the last season, and the next season can start at a very different price (포도: 11,009 KRW per kg in 2025-07, 6,121 in 2026-10).

### 5.6 Purchase-Price Variation (reference)

A reference table showing how the result changes if the MD's purchase price moved as much as the KAMIS wholesale price did. It needs no extra input and uses BS02 `idx_min` and `idx_max` (§4.8).

| Item | Rule |
| --- | --- |
| Low purchase price | C × `idx_min` ÷ 100, rounded half up to whole KRW |
| High purchase price | C × `idx_max` ÷ 100, rounded half up to whole KRW |
| Calculation | The new price replaces C in §5.2; every other input stays the same |
| Values shown | Purchase price, margin rate (after all costs), expected profit V **[Proposed]**, break-even quantity, break-even sales rate. The margin rate before fixed cost is also returned |
| Assumption | The entered purchase price is treated as the **usual price (index 100)** |
| BS02 `na` | The table is **not shown**; the reason is shown instead. No 0 or estimate |
| BS02 `caution` (now 복숭아, 단감, 포도) | The BS02 caution text is shown with the table |
| Not used in | The basic result (§5.2), review points, and the sourcing grade |

Example with made-up index values 88 and 118 (P 5,000, C 3,000, Q 1,000, F 500,000):

| Purchase price | KRW/kg | Margin rate | Expected profit | Break-even quantity | Break-even sales rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| Low (index 88) | 2,640 | 37.2% | 1,860,000 | 628 kg | 62.8% |
| **Entered** | **3,000** | **30.0%** | **1,500,000** | **700 kg** | **70.0%** |
| High (index 118) | 3,540 | 19.2% | 960,000 | 808 kg | 80.8% |

**Limit:** if the quote was received when market prices were already high, the "high" row is larger than it would really be. The fixed wording in §5.7 says so. The table differs from the removed "cost risk" topic: it does not rate or screen items.

### 5.7 Fixed Wording

Screens, saved records, and reports that show the result also show these sentences. Display position is set with the screen.

**Who holds the sentence:** sentences about a result come from the server in `notes` (keys in §5.8). The server does not send the sentences beside the inputs, marked "screen text" below; they are screen text recorded in DESIGN §14.5 (지혜인, planned), because only the screen knows whether the MD changed a starting value.

| Where | Wording |
| --- | --- |
| Whole result | "MD가 입력한 가정에 따른 계산이에요. 예측이나 추천이 아니에요." |
| Expected revenue, profit, ROI | "가정한 수량을 모두 판매할 때" |
| Margin rate (§5.2, §5.6) | "고정비까지 뺀 값" (next to the label) |
| Margin rate before fixed cost | "고정비 반영 전" (next to the label) |
| Expected profit, ROI | "광고비·폐기 손실·반품 손실·부가세는 반영하지 않은 계산이에요." The name of each cost left out of the calculation comes first: 수수료, 배송비, or 포장비 if that input is empty, and both 배송비 and 포장비 if only units per box is empty. Examples: "수수료·광고비·…", "배송비·포장비·광고비·…" |
| Break-even | "매입 금액과 고정비를, 수수료와 배송·포장비를 빼고 받는 돈으로 회수하는 기준이에요." |
| With a promotion advertising cost E above 0 (§5.2.1), in place of the sentences above **[Proposed]** | `net_margin`: "고정비와 행사 광고비까지 뺀 값". `margin`: "고정비·행사 광고비 반영 전". `not_included`: "행사 광고비 외의 광고비·폐기 손실·반품 손실·부가세는 반영하지 않은 계산이에요." `break_even`: "매입 금액과 고정비, 행사 광고비를, 수수료와 배송·포장비를 빼고 받는 돈으로 회수하는 기준이에요." |
| Break-even selling price | "모두 팔렸을 때 기준이에요." |
| Cost inputs (screen text) | "시작값이에요. 우리 회사 값으로 바꿔요." |
| Cost inputs: explanation (screen text) | "수수료 평균에는 물류비가 일부 들어 있어 배송비와 겹칠 수 있어요." |
| Shipping cost: explanation (screen text) | "우체국 창구 요금이라 회사 계약 요금보다 비쌀 수 있어요." |
| Target cost **[Proposed]** | "목표 마진 {margin}%를 남기려면 {unit}에 {price}원까지 살 수 있어요." |
| Target margin: gap to the target cost (`target_gap`) **[Proposed]** | Above 0: "견적이 목표 원가보다 {gap}원 높아요." 0 or below: "견적이 목표 원가 안에 있어요." Left out if there is no target cost or C is empty |
| Units per box, until the MD changes it (screen text) | "상자 크기에 따라 배송·포장비가 크게 달라져요. 실제 상자 양으로 바꿔 주세요." |
| Units per box empty: result card (`delivery_missing`), and beside the input (screen text) | "배송비·포장비 미반영" |
| Reference initial order | "확정 발주량이 아니에요." |
| KAMIS reference price | "시장 가격 ≠ 매입 원가" |
| KAMIS retail reference price: label | "대형마트 등 유통업체 판매가 (KAMIS, 2026년 11월)", with the month of the value |
| KAMIS retail reference price: always | "매장 판매가예요. 온라인 판매가와 다를 수 있어요." |
| KAMIS retail reference price: 사과, 감귤, 단감, 참외, 복숭아, 배추, 무, with the weight empty | "개·포기 단위 가격이라 1kg 판매가와 바로 비교할 수 없어요." |
| KAMIS retail reference price: the same items, with a weight | "내가 넣은 무게로 계산한 1kg 가격이에요." |
| KAMIS retail reference price: 마늘 | "대형마트 판매가는 품종을 나누지 않아요." |
| Market card (§5.5.3): the month is not the latest month in the KAMIS data (screen text) **[Proposed]** | "{year}년 {month}월 기준 · {latest_month}월은 KAMIS 도매 조사 가격이 없어요." If the MD chose an older month although the latest month has a price: "{year}년 {month}월 기준이에요. 가장 최근 달은 {latest_year}년 {latest_month}월이에요." |
| Market card (§5.5.3): always with the choice of a month (screen text) **[Proposed]** | "기준 달은 시세 참고에만 써요. 목표 원가와 견적 비교는 바뀌지 않아요." |
| Purchase-price variation | "입력한 매입가를 평소 가격으로 보고, 최근 24개월 도매가 변동 폭을 적용한 참고 계산이에요. 매입가를 예측한 값이 아니에요. 시세가 이미 높을 때 받은 견적이면 '높을 때' 값이 실제보다 크게 나올 수 있어요." |
| Target margin (§5.2.1): both limits (`target_limits`) **[Proposed]** | "할인 한도는 광고비를 쓰지 않을 때, 광고비 한도는 할인하지 않을 때예요. 둘을 더해서 쓸 수 없어요." |
| Target margin: any discount or advertising limit shown (`target_not_advice`) **[Proposed]** | "쓸 수 있는 한도예요. 이만큼 할인하거나 광고하라는 뜻은 아니에요." |
| Target margin: r + m ≥ 100% **[Proposed]** | "수수료와 목표 마진을 더하면 100% 이상이라 어떤 판매가로도 맞출 수 없어요." |
| Target margin: no target cost **[Proposed]** | "매입가를 1원까지 낮춰도 목표 마진에 못 미쳐요." |
| Target cost at a promotion price: P′ ≥ P **[Proposed]** | "행사가는 정가보다 낮아야 해요." |
| Target margin: discount limit (target margin) < 0 **[Proposed]** | "지금 판매가로도 목표 마진에 못 미쳐요. 목표 마진을 맞추려면 판매가가 {price}원 이상이어야 해요." |
| Target margin: discount limit (no loss) < 0 **[Proposed]** | "지금 판매가로도 손해예요." |
| Target margin: advertising limit < 0 **[Proposed]** | "광고비 여유가 없어요. 목표 마진까지 매출의 {rate}%p({amount}원)가 모자라요." |
| 24 months: result **[Proposed]** | "최근 24개월({from}~{to}) 중 KAMIS 도매가가 있는 {n}개월 가운데 {lower}개월은 도매가가 입력한 매입가보다 낮았어요." With equal months: "({equal}개월은 같았어요)" |
| 24 months: result before a quote (§5.5.2) **[Proposed]** | "최근 24개월({from}~{to}) 중 KAMIS 도매가가 있는 {n}개월 가운데 {lower}개월은 도매가가 목표 원가 {price}원보다 낮았어요." With equal months, as above |
| 24 months: range **[Proposed]** | "이 기간 도매가 {min}~{max}원/{unit} (최저 {min_ym}, 최고 {max_ym})" |
| 24 months: always, together with either result **[Proposed]** | "KAMIS 도매가 월평균이에요. 실제 매입 원가와 다르고, 물가 상승은 반영하지 않았어요." |
| 24 months: several varieties **[Proposed]** | "이 기간에는 품종(작형)이 다른 달이 섞여 있어요." |
| 24 months: not shown **[Proposed]** | (1) "최근 달({to}) KAMIS 도매가가 없어 24개월 비교를 보여 주지 않아요." (2) "KAMIS 도매가가 있는 달이 6개월 미만이라 24개월 비교를 보여 주지 않아요." |

### 5.8 Output Contract

One backend function calculates everything (`app/services/simulation.py`, `POST /v1/simulations`); the frontend only shows the values. The names below were agreed with 김한승 (2026-12-16, main PR #149); the names for commission, shipping, and packaging on 2026-12-21 (issue #164). The full request and response fields are in [API_SPEC §3.1](../contracts/API_SPEC.md#31-post-v1simulations); if the two differ, API_SPEC governs field names and types, and this section governs what the values mean. They follow the API_SPEC §1 conventions: values under their own names, units in `data.units`, fixed sentences in `meta.notes`. The same sentences are also in `data.notes` with a key for their place on the screen (지혜인, be PR #17).

| Name | Value | Unit |
| --- | --- | --- |
| `status`, `na_reason` | `available`, or `na` with the reason. Invalid input returns HTTP 422 `validation_error` | - |
| `formula_version` | `BS03-0.4` with E in the results at the promotion price **[Proposed]**; `BS03-0.3` with §5.2.1, §5.5.2, and `profit` in `cost_range` (in be since PR #41). Without E both give the same results | - |
| `revenue`, `order_amount`, `profit` | R, A, V | `krw` |
| `margin_pct`, `roi_pct`, `break_even_rate_pct` | Margin rate **before fixed cost** (meaning of the name unchanged), ROI, break-even sales rate | `pct` |
| `net_margin_pct` | Margin rate after all costs: the one screens show | `pct` |
| `break_even_qty`, `break_even_qty_exact` | Rounded-up and exact break-even quantity; these and `break_even_rate_pct` are `null` if U ≤ 0 | `kg`; 수박 `count` |
| `commission_pct`, `shipping_cost`, `packaging_cost`, `units_per_box` | Inputs r, S, G, and B, sent and returned as `{value, source, checked_on}` like the other assumptions. Only `commission_pct` may have a decimal (one place) | `pct`; `krw` per parcel; base unit |
| `break_even_price` | Break-even selling price | `krw` per base unit |
| `unit_breakdown` | Per base unit: `purchase`, `commission`, `delivery`, `fixed`, `promo_ad` (E ÷ Q, not in `fixed`; 0 without E) **[Proposed]**, `profit` (negative for a loss) | `krw` per base unit |
| `review_points` | Points that apply, in display order: `{id, inputs}`. `inputs` names the inputs P1 (own estimate or empty source) and P7 (checked 30 or more days ago) are about; empty for the other points | - |
| `missing_inputs` | Required inputs that are empty when `status` is `na` because of them | - |
| `kamis_reference_price`, `kamis_reference_ym` | K (§5.5) to one decimal, and its month; `null` when there is no price that month | `krw` per base unit |
| `kamis_diff_pct` | (C − K) ÷ K, signed, one decimal half up: the value shown with P5 (§5.9 T9 "+32.5%"). P5 is judged on the exact value | `pct` |
| `kamis_retail_reference_price`, `kamis_retail_reference_unit`, `kamis_retail_reference_ym` | Retail reference price (§5.5.1) to one decimal, its unit (`kg`, or the KAMIS unit such as `1포기`), and its month; all `null` when it is shown as "-". Names proposed by 김민지 (issue #164) and agreed with 김한승 (PR #169, 2026-12-21) | `krw` per `kamis_retail_reference_unit` |
| `retail_unit_weight_kg` | Input w (§5.5.1), sent and returned as `{value, source, checked_on}`. Agreed by 김한승 and 지혜인 (fe issue #61, 2026-12-21) | `kg` per piece or head |
| `kamis_retail_reference_price_per_kg` | Retail reference price per kg from w (§5.5.1) to one decimal; `null` when it is not calculated. The number of pieces is not returned | `krw` per kg |
| `cost_range` | Low and high rows of §5.6, calculated with the same costs and including `net_margin_pct` and `profit` **[Proposed]**, or `status: na` with `na_reason` | As above |
| `promo_ad_cost` **[Proposed]** | Input E, beside `assumptions` as in `target-plan`, a plain number; returned as entered. The screen sends it only when P′ is sent as the selling price. `POST /v1/reviews` accepts it only with `price_basis` `promo` | `krw` |
| `target_margin_pct` **[Proposed]** | Input m (§5.1), a plain number without source or date | `pct` |
| `target_margin` **[Proposed]** | Results of §5.2.1: `status`, `na_reason`, `max_purchase_price`, `purchase_price_gap`, `min_selling_price`, `discount_limit_pct`, `break_even_discount_limit_pct`, `ad_limit`, `ad_limit_pct`, `ad_shortfall`, `ad_shortfall_pct`. A value that does not exist is `null`. Left out when m is empty. If only C is empty, `max_purchase_price` (the target cost) is given with `status` `available` here, while the simulation `status` is `na`; every other value here is `null`. 김한승 sets the final names in API_SPEC §3.1 | `krw`; `krw` per base unit; `pct` |
| `kamis_history` **[Proposed]** | §5.5.2: `status`, `na_reason`, `from_ym`, `to_ym`, `months_with_price`, `months_lower`, `months_equal`, `months_higher`, `min_price`, `min_ym`, `max_price`, `max_ym`, `mixed_varieties`, and `rows` of `{ym, price, compare}` for the chart. `compare` is `lower`, `equal`, or `higher`: K_m against C before rounding. `min_price`, `max_price`, and `price` are given to one decimal, half up, like K; the screen shows whole KRW (§5.5.2). `null` when the simulation is `na` or there is no KAMIS data at all; API_SPEC governs the names | `krw` per base unit; months |
| `notes` | §5.7 sentences that apply, as `{key, text}`; keys `whole`, `all_sold`, `margin` (before fixed cost), `net_margin`, `not_included`, `break_even`, `break_even_price`, `delivery_missing` (only when B is empty), `order`, `market_price`, `cost_range`. Sentences for values that are not shown are left out. Keys for the KAMIS retail reference price are added with its be implementation | - |

**Before a quote** (`POST /v1/simulations/target-plan`, §5.2.1) **[Proposed]**: the request adds `promo_price` (P′) and `promo_ad_cost` (E). `regular` and `promo` each give `max_purchase_price` (target cost) and `break_even_purchase_price`; `promo_gap` is the gap; `market` is the §5.5.2 comparison with the regular target cost. The names follow be PR #45; API_SPEC governs them once 김한승 adds the endpoint.

**Month of the market card** (§5.5.3; be issue #53) **[Proposed]**: the request adds `ym` (`YYYY-MM`, optional; empty gives the starting month). `overview` adds `ym` (the month used), `latest_ym` (the latest month in the KAMIS data), and `months` (the months to choose from). `overview.wholesale_latest` and `overview.retail`, also its `per_kg`, are the values of `ym`. Every field outside `overview` is the same for any `ym`. The names are a proposal by 지혜인; 김한승 decides them in API_SPEC.

BS02 and KAMIS values are read through the existing read-only queries (`app/repositories/marts.py`).

| Work | Owner (issue #98) |
| --- | --- |
| Formulas, test cases, calculation function, unit tests, API wiring | 이선진 (be pull requests #13, #17, #18). 김한승 reviewed #13. 김한승 was absent before #17 and #18 were merged, so 지혜인 approved them in his place (conventions §3-3, 2026-12-15); 김한승 then checked API_SPEC §3.1 against the merged code when approving main PR #149 (2026-12-16) |
| Screen composition and wording | 이선진 |
| React implementation | 지혜인 |

Screen placement [Proposed]: "내 가정으로 계산하기" in Product Intelligence opens the calculation; calculation and saving happen inside the 도입 검토 기록 record (PRD PR-06; to be confirmed with MVP F9).

### 5.9 Test Cases (V2, TEST_PLAN F9)

KRW and kg (수박: pieces). "Points" lists only P2–P5, which depend on the numbers, in the display order of §5.4. In every case the sourcing grade must stay the same. In T1–T14 and V1–V4, r, S, G, and B are empty. "Margin" is `margin_pct` (before fixed cost) and "Net margin" is `net_margin_pct` (after all costs).

| # | Checks | P | C | Q | F | A | R | Margin | Net margin | V | ROI | BEQ | BE rate | Points |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| T1 | Basic | 5,000 | 3,000 | 1,000 | 200,000 | 3,000,000 | 5,000,000 | 40.0% | 36.0% | 1,800,000 | 56.3% | 640 | 64.0% | - |
| T2 | Empty fixed cost = 0 | 5,000 | 3,000 | 1,000 | empty | 3,000,000 | 5,000,000 | 40.0% | 40.0% | 2,000,000 | 66.7% | 600 | 60.0% | - ("고정비 미반영") |
| T3 | Exactly 70% | 5,000 | 3,000 | 1,000 | 500,000 | 3,000,000 | 5,000,000 | 40.0% | 30.0% | 1,500,000 | 42.9% | 700 | 70.0% | P2 |
| T4 | P = C | 3,000 | 3,000 | 1,000 | 0 | 3,000,000 | 3,000,000 | 0.0% | 0.0% | 0 | 0.0% | 1,000 | 100.0% | P3, P2 |
| T5 | P < C | 2,500 | 3,000 | 1,000 | empty | 3,000,000 | 2,500,000 | −20.0% | −20.0% | −500,000 | −16.7% | 1,200 | 120.0% | P4, P3 |
| T6 | Exactly 100% | 5,000 | 4,000 | 1,000 | 1,000,000 | 4,000,000 | 5,000,000 | 20.0% | 0.0% | 0 | 0.0% | 1,000 | 100.0% | P2 (not P4) |
| T7 | BEQ rounded up; rate uses the exact value | 7,000 | 4,000 | 10 | 6,370 | 40,000 | 70,000 | 42.9% | 33.8% | 23,630 | 51.0% | 7 (6.62 exact) | 66.2% | - |
| T8 | Half-up rounding | 20,000 | 17,550 | 100 | empty | 1,755,000 | 2,000,000 | 12.3% (12.25) | 12.3% | 245,000 | 14.0% | 88 | 87.8% | P2 |
| T9 | KAMIS difference ≥ 30% (대파, K 1,963 KRW/kg) | 3,500 | 2,600 | 500 | empty | 1,300,000 | 1,750,000 | 25.7% | 25.7% | 450,000 | 34.6% | 372 | 74.3% | P2, P5 (+32.5%) |
| T10 | KAMIS conversion (사과 10kg 53,812 → K 5,381.2 KRW/kg) | 8,000 | 5,000 | 300 | empty | 1,500,000 | 2,400,000 | 37.5% | 37.5% | 900,000 | 60.0% | 188 | 62.5% | - (−7.1%) |
| T11 | 수박 (pieces) | 15,000 | 12,000 | 200 | 300,000 | 2,400,000 | 3,000,000 | 20.0% | 10.0% | 300,000 | 11.1% | 180 | 90.0% | P2 |
| T12 | Required input empty | 5,000 | empty | 1,000 | - | - | - | - | - | - | - | - | - | `na`, purchase price missing |
| T13 | Invalid input | 0 | 3,000 | 1,000 | - | - | - | - | - | - | - | - | - | `invalid` |
| T14 | Shows 70.0% but below the threshold | 5,000 | 3,000 | 1,000 | 499,999 | 3,000,000 | 5,000,000 | 40.0% | 30.0% | 1,500,001 | 42.9% | 700 | 70.0% (69.99998) | - (not P2) |

**Commission, shipping, and packaging**

"BEP" is the break-even selling price.

| # | Checks | P | C | Q | F | r | S + G | B | V | Net margin | Margin | ROI | BEP | BEQ | BE rate | Points |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| C1 | Basic | 2,500 | 1,300 | 1,000 | 300,000 | 10% | 3,000 + 1,000 | 10 | 250,000 | 10.0% | 22.0% | 15.6% | 2,223 | 865 | 86.5% | P2 |
| C2 | Units per box empty: D = 0 ("배송비·포장비 미반영") | 2,500 | 1,300 | 1,000 | 300,000 | 10% | 3,000 + 1,000 | - | 650,000 | 26.0% | 38.0% | 40.6% | 1,778 | 712 | 71.1% | P2 |
| C3 | Loss | 1,835 | 1,300 | 1,000 | 300,000 | 10% | 3,000 + 1,000 | 10 | −348,500 | −19.0% | −2.6% | −21.8% | 2,223 | 1,279 | 127.8% | P4, P3 |
| C4 | Example in issue #164 | 5,000 | 3,000 | 1,000 | 0 | 10% | 3,000 + 1,000 | 10 | 1,100,000 | 22.0% | 22.0% | 36.7% | 3,778 | 732 | 73.2% | P2 |
| C5 | 수박 (pieces), one per box | 20,000 | 12,000 | 200 | 300,000 | 10% | 3,000 + 1,000 | 1 | 100,000 | 2.5% | 10.0% | 3.7% | 19,445 | 193 | 96.4% | P2 |
| C6 | U ≤ 0: no break-even quantity or rate | 400 | 300 | 100 | 0 | 10% | 3,000 + 1,000 | 10 | −34,000 | −85.0% | −85.0% | −113.3% | 778 | none | none | P4, P3 |
| C7 | P = break-even selling price | 2,223 | 1,300 | 1,000 | 300,000 | 10% | 3,000 + 1,000 | 10 | 700 | 0.0% | 13.5% | 0.0% | 2,223 | 1,000 | 100.0% | P2 |
| C8 | 1 KRW below it | 2,222 | 1,300 | 1,000 | 300,000 | 10% | 3,000 + 1,000 | 10 | −200 | 0.0% | 13.5% | 0.0% | 2,223 | 1,001 | 100.0% | P4 |
| C9 | One-decimal commission; profit rounded half up | 3,990 | 2,110 | 333 | 50,000 | 10.5% | 3,000 + 1,000 | 7 | 246,244 | 18.5% | 22.3% | 32.7% | 3,164 | 251 | 75.3% | P2 |

Invalid (422): r = 100, −1, or 10.55; S or G = −1; B = 0; or a decimal in S, G, or B. r = 99.9 is valid.

**Purchase-price variation**

| # | Checks | P / C / Q / F | Index | New C | Margin | Net margin | BEQ | BE rate |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| V1 | Low | 5,000 / 3,000 / 1,000 / 500,000 | 88 | 2,640 | 47.2% | 37.2% | 628 | 62.8% |
| V2 | High | 5,000 / 3,000 / 1,000 / 500,000 | 118 | 3,540 | 29.2% | 19.2% | 808 | 80.8% |
| V3 | Half up to whole KRW | 4,000 / 2,777 / 333 / 123,456 | 92.3 | 2,563 (2,563.171) | 35.9% | 26.7% | 245 | 73.3% |
| V4 | BS02 `na` | Any | - | - | - | - | - | - (no table, reason shown) |
| V5 | Low, with the C1 costs (r 10%, S 3,000, G 1,000, B 10) | 2,500 / 1,300 / 1,000 / 300,000 | 88 | 1,144 | 28.2% | 16.2% | 781 | 78.1% |
| V6 | High, with the C1 costs | 2,500 / 1,300 / 1,000 / 300,000 | 118 | 1,534 | 12.6% | 0.6% | 992 | 99.1% |

**Target margin (§5.2.1) [Proposed]**

M1–M7 and M9 use r 10%; S + G is 4,000. B is 1 in M1 and 10 in the others. "Discount" is target margin / no loss.

| # | Checks | P | C | Q | F | m | Target cost (gap) | Lowest P | Discount | Advertising limit |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: | --- | --- |
| M1 | Example in issue #194, rounded down (2.26%, 23.98%, 1.58%) | 38,000 | 22,000 | 200 | 0 | 20% | 22,600 (−600) | 37,143 | 2.2% / 23.9% | 120,000 (1.5%) |
| M2 | m = 0 with the C1 inputs: lowest P = break-even selling price, advertising limit = V | 2,500 | 1,300 | 1,000 | 300,000 | 0% | 1,550 (−250) | 2,223 | 11.1% / 11.1% | 250,000 (10.0%) |
| M3 | Exactly at the target: limits are 0 | 2,500 | 1,300 | 1,000 | 300,000 | 10% | 1,300 (0) | 2,500 | 0.0% / 11.1% | 0 (0.0%) |
| M4 | Below the target, no loss | 2,500 | 1,300 | 1,000 | 300,000 | 20% | 1,050 (+250) | 2,858 | none / 11.1% | none; short 250,000 (10.0%) |
| M5 | Loss (C3 inputs) | 1,835 | 1,300 | 1,000 | 300,000 | 10% | 768 (+532) | 2,500 | none / none | none; short 532,000 (29.0%) |
| M6 | r + m = 100% | 2,500 | 1,300 | 1,000 | 300,000 | 90% | `na` | `na` | `na` | `na` |
| M7 | No target cost (−40) | 400 | 300 | 100 | 0 | 0% | none (none) | 778 | none / none | none; short 34,000 (85.0%) |
| M8 | One-decimal r 10.5% and m; S + G 4,000, B 7 (C9 inputs) | 3,990 | 2,110 | 333 | 50,000 | 12.5% | 2,350 (−240) | 3,678 | 7.8% / 20.7% | 80,160 (6.0%) |
| M9 | A quote above the no-loss price (양파) | 1,743 | 1,450 | 1,000 | 0 | 0% | 1,168 (+282) | 2,056 | none / none | none; short 281,300 (16.2%) |
| M10 | m empty | Any | - | - | - | empty | - | - | - | No `target_margin`; every other value unchanged |
| M11 | C empty: the simulation is `na` with C missing, the target cost is still given | 2,500 | empty | 1,000 | 300,000 | 10% | 1,300 | - | - | - |
| M12 | C and Q empty | 2,500 | empty | empty | 300,000 | 10% | - | - | - | - |

Invalid (422): m = 100, −1, or 10.55. m = 99.9 is valid.

**Target cost at the regular and the promotion price (§5.2.1) [Proposed]**

r is 10% and S + G is 4,000 with B = 10, except A5 (r 10.5%, B 7). "Target" is the target cost and "BE" the break-even purchase price.

| # | Checks | P | P′ | E | Q | F | m | Regular target / BE | Promotion target / BE | Gap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | ---: |
| A1 | No advertising cost (E empty or 0) | 2,500 | 2,300 | 0 | 1,000 | 300,000 | 10% | 1,300 / 1,550 | 1,140 / 1,370 | 160 |
| A2 | With advertising cost: 100 KRW per kg lower than A1 | 2,500 | 2,300 | 100,000 | 1,000 | 300,000 | 10% | 1,300 / 1,550 | 1,040 / 1,270 | 260 |
| A3 | The A2 total (400,000) all in E: same promotion values, regular values without fixed cost | 2,500 | 2,300 | 400,000 | 1,000 | 0 | 10% | 1,600 / 1,850 | 1,040 / 1,270 | 560 |
| A4 | Promotion target cost exactly 0: none, break-even still given | 2,500 | 2,300 | 1,140,000 | 1,000 | 300,000 | 10% | 1,300 / 1,550 | none / 230 | none |
| A5 | Rounded down; one-decimal r and m | 3,990 | 3,490 | 99,999 | 333 | 50,000 | 12.5% | 2,350 / 2,849 | 1,665 / 2,101 | 685 |
| A6 | r + m = 100%: only the break-even values | 2,500 | 2,300 | 100,000 | 1,000 | 300,000 | 90% | none / 1,550 | none / 1,270 | none |
| A7 | P′ = P | 2,500 | 2,500 | 100,000 | 1,000 | 300,000 | 10% | 1,300 / 1,550 | `na` | none |
| A8 | E without P′: not used | 2,500 | empty | 100,000 | 1,000 | 300,000 | 10% | 1,300 / 1,550 | - | - |

Invalid (422): P′ = 0, −1, or 2,300.5; E = −1 or 0.5.

**Results with the promotion advertising cost (§5.2.1) [Proposed]**

The selling price is P′ = 4,500, with Q 500, F empty, r 10%, S + G 7,400, B 10, and m 20%.

| # | Checks | C | E | Net margin | V | BEQ | BE rate | Target cost (gap) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| AD1 | E empty | 2,200 | empty | 24.7% | 555,000 | 333 | 66.5% | 2,410 (−210) |
| AD2 | Same quote with E: the target is missed | 2,200 | 300,000 | 11.3% | 255,000 | 423 | 84.6% | 1,810 (+390) |
| AD3 | C at the promotion target cost: exactly the target | 1,810 | 300,000 | 20.0% | 450,000 | 365 | 72.8% | 1,810 (0) |
| AD4 | 1 KRW more: shows 20.0% but is below the target | 1,811 | 300,000 | 20.0% (19.98) | 449,500 | 365 | 72.8% | 1,810 (+1) |

Invalid (422): E = −1 or 0.5; E in a saved record with `price_basis` `regular`.

**Expected profit in the purchase-price variation (§5.6) [Proposed]:** V1 1,860,000; V2 960,000; V3 355,065; V5 406,000; V6 16,000.

**24 months of wholesale prices (§5.5.2) [Proposed].** From `kamis_wholesale_monthly` to 2026-11 (김민지; mart zip v5 and v6); H1–H7 were reproduced separately on 2026-12-28. When a new month is loaded, the window and these values change, so automated tests use fixed rows, not the live mart.

| # | Input | Expected |
| --- | --- | --- |
| H1 | 양파, C 1,450 | n 24; 20 lower, 0 equal, 4 higher; lowest 692 (2026-05), highest 1,843 (2025-03) |
| H2 | 대파, C 2,645 | n 24; 23 lower, 1 equal, 0 higher; lowest 1,387 (2025-05), highest 2,645 (2024-12) |
| H3 | 감귤, C 3,500 | n 11; 7 lower, 0 equal, 4 higher; lowest 2,707 (2025-10), highest 5,118 (2025-02) |
| H4 | 배추, C 1,000 | n 24; 7 lower, 0 equal, 17 higher; lowest 678 (2026-06), highest 2,069 (2025-09); several varieties |
| H5 | 사과, C 6,000 | n 24; 2 lower, 0 equal, 22 higher; lowest 4,356 (2026-10), highest 9,756 (2026-02); several varieties |
| H6 | 딸기, C 15,000 | n 11; 5 lower, 0 equal, 6 higher; lowest 8,509 (2026-04), highest 27,395 (2026-11) |
| H7 | 참외, any C | Not shown, reason (1) |
| H8 | 양파, C empty or invalid | §5.1 applies; no comparison |
| H9 | 양파, before a quote, regular target cost 1,450 | The same months and range as H1, with the target-cost wording |
| H10 | 양파, before a quote, no regular target cost | No comparison; the range is still given |

**Boundaries**

| # | Condition | Expected |
| --- | --- | --- |
| B1 | Input checked 29 days ago | No P7 |
| B2 | Input checked 30 days ago | P7 |
| B3 | C 1,300, K 1,000 (exactly +30%) | P5 |
| B4 | No KAMIS price in the latest month | P5 not judged ("-") |
| B5 | C 1,299, K 1,000 (+29.9%) | No P5 |
| B6 | Two varieties in the month: 1,000 KRW/kg for 10 days and 1,300 KRW/kg for 20 days | K = 1,200 KRW/kg |
| B7 | Source of P empty (`null`); sources of C and Q entered, not "내 추정" | P1, `inputs`: P |
| B8 | Source of P empty, C "내 추정", Q entered | P1, `inputs`: P, C |
| B9 | Sources of P, C, and Q entered, none "내 추정"; sources of F, r, S, G, and B empty | No P1 |

K in T9, T10, and B3–B6 is an example. Tests pass a fixed K.

**KAMIS retail reference price (§5.5.1)**

| # | Condition | Expected |
| --- | --- | --- |
| R1 | 감자, 331.5 KRW per 100g | 3,315.0 KRW per kg |
| R2 | 무, two varieties: 1,643 KRW for 21 days and 1,383 KRW for 10 days, per piece | 1,559.1 KRW per piece (1개); not converted to kg |
| R3 | 배추, 2,057 KRW per head | 2,057.0 KRW per head (1포기); not converted to kg |
| R4 | 수박, 19,263 KRW per piece | 19,263.0 KRW per piece (1개) |
| R5 | Retail price exists, K is "-" | "-" |
| R6 | K exists, no 유통업체 price that month | "-"; K is still shown |
| R7 | P is far from the retail reference price | Results and review points do not change |
| R8 | 사과, 16,893 KRW per 10개, w = 0.3 | 5,631.0 KRW per kg |
| R9 | 배추, 2,057 KRW per 1포기, w = 2.5 | 822.8 KRW per kg |
| R10 | 무 of R2, w = 0.5 | 3,118.3 KRW per kg; dividing the rounded 1,559.1 would give 3,118.2 |
| R11 | 사과 of R8, w empty | `null`; "10개 16,893원" is still shown |
| R12 | 복숭아 in a month without a 유통업체 price, w = 0.3 | `null` |
| R13 | 감자 or 수박, w = 0.3 | `null`; the price of R1 or R4 does not change |
| R14 | w = 0, −1, or 0.1234 | `invalid` |
| R15 | R8 with and without w | Results and review points do not change |

**Reference month of the market card (§5.5.3)** **[Proposed]**

Calculated from the KAMIS marts with data to 2026-11. Prices before rounding are compared; the table shows one decimal.

| # | Condition | Expected |
| --- | --- | --- |
| RM1 | 참외, no month sent | 2026-08: wholesale 4,305.9 KRW per kg, retail 17,993.1 KRW per 10개; range 2,886.0 (2026-07) to 8,946.3 (2025-04), n 12 |
| RM2 | 포도, no month sent | 2026-10: wholesale 6,121.3 KRW per kg, retail 7,939.6 KRW per kg; range 6,121.3 (2026-10) to 11,009.3 (2025-07), n 8 |
| RM3 | 복숭아, no month sent | 2026-09: wholesale 5,112.5 KRW per kg, retail 18,928.5 KRW per 10개; range 5,112.5 (2026-09) to 7,197.3 (2025-07), n 6 (the minimum) |
| RM4 | 양파, no month sent | 2026-11, the latest month: 1,326.4 KRW per kg, as before 0.22 |
| RM5 | 참외 of RM1, w = 0.35 | 5,140.9 KRW per kg |
| RM6 | 감자, month 2025-05 (no 유통업체 price) | Wholesale price shown, retail "-" |
| RM7 | 참외, month 2026-11, or any item with a month outside the window | `invalid` |
| RM8 | 사과 with a target cost, month 2026-02 and then 2026-11 | Only the card changes. Target cost, K, P5, and the comparison over 24 months are the same |
| RM9 | 참외 with a target cost, no month sent | The comparison over 24 months is still not shown, reason (1) of §5.5.2 (H7) |

Prices in R1–R4 are examples. Tests pass fixed prices.

## 6. Open Items

| # | Item | Owner | Due |
| --- | --- | --- | --- |
| 1 | ~~Confirm 정산정보 terms of use (storage, processing, publication, AI use) (DA3)~~ **Done**: permitted, see §3.2. Record in DATA_FEASIBILITY when it is created (D-005) | 이선진 | Done 2026-12-07 |
| 2 | Automate the new-code 1% check (§3.5) | 김민지 | Before the next collection |
| 3 | Apply the k = 10 rule to the five-year trend (`aggregate()`) as required by 대표품목_16개_확정안 §4 | 김민지 | Follow-up |
| 4 | Price data quality rules for BS02 beyond survey gaps (processed and frozen coverage, carried over from BA01) | 이선진 | W3 |
| 5 | ~~BS03 formula specification and test cases~~ **Done**: §5 | 이선진 | Done 2026-12-10 |
| 6 | Grade handling when one of several inputs is N/A | 김한승 (analysis specification) | About 2026-12-11 (ANALYTICS) |
| 7 | ~~Change `make_bs01_k10.py` to write pepper growth as empty with `status: na` and `na_reason` (§2 rule 1) instead of the string `N/A`~~ **Done** in data repository PR #10 (`b7b8f6b`); 김민지 verified on the full cache that only the pepper cells changed | 이선진 | Done 2026-12-07 |
| 8 | Decide how screens and API responses display missing values (DESIGN, API_SPEC); if `-` becomes a team-wide rule, record it in DECISION_LOG and align 대표품목_16개_확정안 §4 and proposal v4.5 | 이선진 with 지혜인 and 김한승 | Before screen design |
| 9 | BS02 monthly index heatmap: real-data run done (data repository PR #11, 김민지 2026-12-07); screen placement set (2026-12-08, 이선진): Product Intelligence (selected item) and Candidate Comparison (up to four selected items), proposal update requested (issue #63); next, screen design (DESIGN) and chart component | 김민지 (run, chart), 지혜인 (DESIGN) | Before 2026-12-18 if used in the presentation |
| 10 | ~~Commit `make_bs02_shipping_season.py` (§4.10) to the data repository so the mart can rebuild the shipping season from Git~~ **Done**: script in data repository PR #30, mart table in PR #38 | 이선진 | Done 2026-12-09 |
| 11 | ~~BS03 calculation function, unit tests from §5.9, and `POST /v1/simulations` (be pull request); API_SPEC entry for §5.8 names~~ **Done**: be PRs #13, #17, #18; API_SPEC §3.1 (main PR #149) | 이선진, 김한승 (review, API_SPEC) | Done 2026-12-16 |
| 12 | Simulation screen composition and wording (§5.7), then React implementation | 이선진, 지혜인 (React) | 2026-12-23 |
| 13 | KAMIS retail reference price (§5.5.1): mart table and load (김민지), API fields and API_SPEC §3.1 (김한승, after the mart is merged), screen (이선진, 지혜인) | As listed | To be agreed in issue #164 |
| 14 | Commission, shipping, and packaging (§5.1–§5.9): names agreed 2026-12-21 (issue #164); calculation function and unit tests in be, API_SPEC §3.1, then the screen | 이선진 (function), 김한승 (API), 지혜인 (React) | 2026-12-31 |
| 15 | Retail reference price per kg from the MD's weight (§5.5.1): API fields after item 13 (김한승), then the screen (지혜인). The server part is merged. The input is in fe PR #98 (이선진), to be reviewed by 지혜인; without it only the KAMIS unit is shown | 이선진, 지혜인 | At the latest 2027-01-04 18:00 |
| 16 | P1 for an empty source (§5.4): condition, unit tests B7–B9, and API_SPEC §3.1 (김한승), then the P1 sentence on the screen, "출처가 내 추정이거나 비어 있어요" (지혜인) | 김한승, 지혜인 | 2026-12-31 |
| 17 | Target margin and target cost (§5.2.1), 24 months of wholesale prices (§5.5.2), and expected profit in §5.6 (issue #194): agreement on this version, function and API_SPEC §3.1, then the screen | 이선진 (formulas, function), 김한승 (review, API_SPEC), 지혜인 (React) | 2026-12-31 |
| 18 | Target cost before a quote (§5.2.1, §5.5.2; issue #194): advertising cost E in `target-plan` with unit tests A1–A8 and API_SPEC (김한승, be PR #45), then the screen (지혜인, fe PR #94) | 김한승, 지혜인 | 2026-12-31, at the latest 2027-01-04 18:00 (issue #194) |
| 19 | Promotion advertising cost in the results at the promotion price (§5.2.1): `promo_ad_cost` in `POST /v1/simulations` with unit tests AD1–AD4, API_SPEC §3.1, then the screen (③ comparison and the detail view send it with P′) | 이선진 (function), 김한승 (review, API_SPEC), 지혜인 (React) | At the latest 2027-01-04 18:00 (issue #194) |
| 20 | Reference month of the market card (§5.5.3): `ym` in `target-plan` with unit tests RM1–RM9 and API_SPEC (김한승, be issue #53), then the screen (지혜인) and the month for the weight input of fe PR #98 (이선진). If it is not ready, the card stays on the latest month and shows the reason beside "-" | 김한승, 지혜인, 이선진 | At the latest 2027-01-04 18:00 |

---

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-02 | 이선진 | Initial draft: BS01 and BS02 definitions, data rules, result tables, output contracts, and interpretation limits; BS03 scope |
| 0.2 | 2026-12-07 | 이선진 | §3.8 BS01 key columns: `status` and `na_reason` added, pepper growth empty (data repository PR #10); §6 item 7 marked done; source list updated |
| 0.3 | 2026-12-07 | 이선진 | §3.2 정산정보 terms checked (DA3): storage, processing, publication, and AI use permitted; attribution wording; §6 item 1 marked done; §4.8 BS02 monthly index output for a heatmap (columns, null rules, use) and §6 item 9 |
| 0.4 | 2026-12-08 | 김한승 | Item labels aligned with MVP v0.5 §2.1 (Cabbage, Korean leek, Korean melon, Tangerine) and §3.3 links to it; no rule or value changed |
| 0.5 | 2026-12-08 | 이선진 | §4.8 heatmap use: rows are the selected items only (Product Intelligence one item, Candidate Comparison up to four); §6 item 9 screen placement and proposal request (issue #63) |
| 0.6 | 2026-12-09 | 이선진 | §4.10 shipping season added (issue #72): KAMIS months for six fruits, 정산정보 monthly volume for KAMIS year-round items (10% seasonal and 50% season-month thresholds), 고추 `na`; results with data repository PR #24 volume (seven badge items; 수박 May–Jul); output contract and mart (data repository PR #27); heatmap stays on the KAMIS basis while badges use §4.10 (issue #76); §2 rule 5 exception list includes the shipping season for 고추; §6 item 10; §5 BS03 scope aligned with ANALYTICS and PRD (reference initial order amount, review-point thresholds, F9 boundary cases, SIM owner, entry point; issue #75) |
| 0.7 | 2026-12-10 | 이선진 | §4.10 shipping season: the product-search filter is replaced by the shipping period in Product Intelligence with its display rule (issue #82); tie rule for equally long runs; `na` shown as "-"; mart and API references updated (data repository PR #38, `GET /v1/items`). §6 item 10 done; item 6 date aligned with ANALYTICS (issue #91). No result changed |
| 0.8 | 2026-12-10 | 이선진 | §5 BS03 written: inputs and validation, formulas, rounding, review points P1–P7, KAMIS unit conversion, fixed wording, output contract, and test cases. Expected profit, ROI, and the purchase-price variation table added by team agreement (issue #98), with the conditions from 김한승 (usual-price wording, no table when BS02 is `na`, API_SPEC v0.2 format); role split recorded. §1 status, §6 item 5 done, items 11–12 added. BS01 and BS02 unchanged |
| 0.9 | 2026-12-10 | 이선진 | §5.7 fixed wording: "고정비 반영 전" added next to the margin rate, because a high fixed cost can give a loss at the same margin rate. No formula or result changed |
| 0.10 | 2026-12-14 | 이선진 | §3.6 dried red pepper: the recent and previous 12-month volumes stay in the mart and API as reference values, and screens show `-` with the reason for both market size and growth (found in the BS01 mart check: `previous_12m_tonnes` 499 in the mart, `-` in §3.7). No formula or result changed |
| 0.11 | 2026-12-15 | 이선진 | §5.8 output contract after be PR #17 and the screen requests from 지혜인: `review_points` as `{id, inputs}` (inputs for P1 and P7), `missing_inputs`, `kamis_reference_price` and `kamis_reference_ym`, `kamis_diff_pct` (signed, shown with P5), keyed `notes` alongside `meta.notes`. Owner table: be #17 approved by 지혜인 in 김한승's absence (conventions §3-3), his review after the merge. Formulas and test cases unchanged. |
| 0.12 | 2026-12-16 | 이선진 | §5.8 field names are no longer [Proposed]: agreed with 김한승 in API_SPEC v0.3 §3.1 (main PR #149), which §5.8 now links to. Owner table and §6 item 11 updated. Formulas, rounding, wording, and test cases unchanged. |
| 0.13 | 2026-12-21 | 이선진 | §5.5.1 KAMIS retail reference price (selling price) added: 유통업체 prices, with rules for variety, grade, unit, month, and missing values (issue #164). Fixed wording (§5.7), field names agreed with 김한승 (§5.8), test cases R1–R7 (§5.9), and §6 items 13–14 added. Formulas, review points, and existing test cases unchanged. |
| 0.14 | 2026-12-21 | 이선진 | BS03 costs (issue #164, fe issue #61): commission r, shipping S, packaging G, and units per box B added to §5.1 with starting values the MD can change. §5.2 net receipt per unit, break-even selling price, and `net_margin_pct`, the margin rate after all costs, which screens show; `margin_pct` stays before fixed cost (김한승, issue #164). §5.3 rounding, §5.4 P3 and P4, §5.6, §5.7 wording and which sentences the server sends (지혜인, PR #173), §5.8 fields and `notes` keys, §5.9 C1–C9, V5, V6, and the net margin column, and §6 item 14 updated. With r, S, G, and B empty, all T1–T14 and V1–V4 results are unchanged. |
| 0.15 | 2026-12-21 | 이선진 | §5.5.1 price per kg for the seven items sold by the piece or head, from a weight the MD enters (fe issue #61; fields agreed by 김한승 and 지혜인): input `retail_unit_weight_kg`, output `kamis_retail_reference_price_per_kg` (§5.8), wording (§5.7), test cases R8–R15 (§5.9), and §6 item 15. Without a weight nothing changes. Formulas, review points, and existing test cases unchanged. |
| 0.16 | 2026-12-22 | 이선진 | §5.4 P1 also applies when the source of P, C, or Q is empty (agreed by 지혜인 and 김한승 in fe PR #67): without it, leaving the source empty gave fewer warnings than choosing "내 추정". §5.8 `review_points` description, §5.9 B7–B9, and §6 item 16 added to match. Formulas, field names, display order, and existing test cases unchanged. |
| 0.17 | 2026-12-29 | 이선진 | **[Proposed]** (issue #194) §5.2.1 target margin: target cost (highest purchase price), lowest selling price, discount limits, and advertising limit (김한승), with input m (§5.1), rounding (§5.3), wording (§5.7), fields (§5.8), and test cases M1–M12. The target cost is given even when C is empty. §5.5.2 the entered purchase price against 24 months of wholesale prices (김민지), with test cases H1–H8. §5.6 expected profit in the low and high rows (지혜인). §6 item 17. Without m, no existing result, review point, field, or test case changes. The starting values of S and G stay as they are and are decided separately. |
| 0.18 | 2026-12-29 | 이선진 | Review comments on 0.17 (김민지 in PR #196; 지혜인 in issue #194; 김한승 in be PR #41). §5.7 wording: why the two limits cannot be added, limits are not advice, and the gap to the target cost. §5.2.1 the discount limit is counted from the regular price. §5.5.2 a month with a unit outside the §5.5 table is left out as a whole, and no 0 or estimate. §5.8 `rows.compare` replaces `rows.lower`, and price rounding. §5.9 H1–H6 state the data month, equal months, and the lowest month of H2. Formulas and expected values unchanged. |
| 0.19 | 2026-12-29 | 이선진 | §5.1 starting values of S and G now have a source (issue #194; agreed by 김민지 and 지혜인): S 3,000 → 5,700 KRW (수박 4,700) and G 1,000 → 1,700 KRW, with the weight band, size, check date, and limits. §5.7 one screen text about the counter price (김민지). Formulas, fields, and test cases unchanged: the 3,000 and 1,000 KRW in §5.9 are made-up inputs, not starting values. |
| 0.20 | 2026-12-31 | 이선진 | **[Proposed]** (issue #194) §5.2.1 target cost before a quote at the regular and the promotion price, with the promotion advertising cost E spread over Q like fixed cost (김한승; agreed by 이선진), rounding (§5.3), output names (§5.8), test cases A1–A8 and H9–H10 (§5.9), and §6 item 18. §5.5.2 and §5.7 before a quote the 24 months are compared with the regular target cost (김한승; agreed by 이선진 and 김민지). §5.8 "not implemented yet" removed for fields that are now in be. Existing formulas, results, and test cases unchanged. |
| 0.21 | 2026-12-31 | 이선진 | **[Proposed]** (issue #194) §5.2.1 the promotion advertising cost E also counts in the results at the promotion price, so the target cost before a quote and the margin rate after it agree; until 0.20 it was used only before a quote. Rounding (§5.3), wording (§5.7), `promo_ad_cost`, `unit_breakdown.promo_ad`, and formula version `BS03-0.4` (§5.8), test cases AD1–AD4 (§5.9), and §6 item 19. Without E no result, wording, or test case changes. |
| 0.22 | 2026-12-31 | 이선진 | **[Proposed]** (be issue #53) New §5.5.3: the MD can choose the month of the market card on the target cost screen; it starts at the most recent month with a wholesale price, so 참외, 포도, and 복숭아 no longer show only "-" out of season. The chosen month is used for the card only. Wording (§5.7), `ym`, `latest_ym`, and `months` (§5.8), test cases RM1–RM9 (§5.9), and §6 items 15 and 20. No formula, result, review point, or existing test case changes. |
