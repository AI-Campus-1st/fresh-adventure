# fresh-adventure — Marketing Analytics (MK01–MK04)

| Item | Value |
| --- | --- |
| Document | MARKETING_ANALYTICS.md |
| Status | **DRAFT** |
| Version | 0.5 |
| Date | 2026-12-08 |
| Approved by | — |
| Approval date | — |
| Document owner | 지혜인 |
| Reviewer | 김한승 (indicator standards), 이선진 (§5.1, BS01 input) |
| Evidence | [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) (MK01 adjustment and MK04 criteria) |
| Scope | Consumer interest indicators (MK01), seasonality and event interest (MK02), customer segment interest (MK03, optional), and sourcing briefing signals (MK04), as assigned in [TEAM_ROLES §4.4](../planning/TEAM_ROLES.md) |

> This draft records decisions made so far (issues #17 and #23; MK01 result review, 2026-12-07) and marks open items as **TBD**. v0.3 adds relative interest growth (§2.1) after the MK01 result table showed negative YoY growth for all 16 items; the evidence is in [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md). v0.4 records the §5.1 selection criteria, missing-input handling, and boundary-item label as decided with 이선진.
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

**Low-volume rule (TBD).** When the prior-year baseline index is very small, the ratio swings widely (for example, 2 → 6 is +200%). Candidate rule: below a baseline threshold, treat interest growth as missing (`-`) or flag `caution`. In the 2026-08–10 result table no item showed such swings (3-month means), so the threshold remains open.

### 2.1 Relative interest growth

Decided 2026-12-07 (지혜인) after the MK01 result table. Evidence: [MARKETING_ANALYTICS_EVIDENCE.md](MARKETING_ANALYTICS_EVIDENCE.md) §2–§6.

**Why.** YoY interest growth was negative for all 16 items in 2026-08–10 (−15.2% to −50.4%; median −36.9%), and no item had risen in 2025 or 2026. Over the same period online agricultural sales and NAVER commerce transaction value grew, and DataLab category statistics show the decline across categories. The shared decline is read as a platform effect (§1), not a fall in consumer interest. Relative growth uses that shared decline as the baseline.

| Item | Rule |
| --- | --- |
| Formula | (1 + item's YoY interest growth) / (1 + median YoY interest growth of the items) − 1 |
| Median | Uses items with a YoY value |
| Minimum items | Computed only when **at least three quarters of fruit items and three quarters of vegetable items** have a value (currently 6 of 8 each). Fruit and vegetables declined differently (medians −46.4% and −32.4%), so the rule also limits one-sided bias. Otherwise all relative values are `-` with the reason "not enough items to compare" |
| Original value | YoY interest growth is still computed and kept. On screens it appears only in [근거 보기] (§6) |
| Validation | An **age-adjusted relative growth** (relative growth per age group, 20s–60s, weighted by the item's age mix) is computed for validation only. If an item whose two ranks differ widely becomes a signal candidate, it is flagged. Not shown on screens |

2026-08–10 results and the age-adjusted comparison are in the evidence document (§4, §6.2). Interest growth vs. previous 3 months is not adjusted; it is revisited when the interest surge signal (§5.2) is specified.

## 3. MK02 Seasonality and Event Interest

Not yet specified (W2).

## 4. MK03 Customer Segment Interest (optional)

Not yet specified. Adopted only if schedule allows (TEAM_ROLES P2).

## 5. MK04 Sourcing Briefing Signals

Signals reuse approved indicators from MK01, MK02, BS01, and DQ01. They do not recalculate those indicators and are **not grades** (Sourcing Grade is defined in [PTS §8](../planning/PTS.md) and ANALYTICS).

### 5.1 Growth with interest (성장·관심 동반 상승)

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
| Display | Up to 3 qualifying items, ordered by relative interest growth. If none qualify, the signal is empty with a notice (wording in PRD) |
| Missing input | An item with a `-` input is not a card candidate. It is listed in the signal's [근거 보기] as an "item that cannot be judged", with the remaining value and the reason (for example, 고추). This keeps the item visible as required by issue #17 and reads `status` and `na_reason` from the BS01 file (BUSINESS_ANALYTICS v0.2 and later) |
| Boundary item | If a card item's market growth or relative interest growth is **below +3 pp**, [근거 보기] adds a "boundary item" note (for example: 경계 품목 · 값이 0에 가까워 다음 계산에서 바뀔 수 있어요; wording in PRD). The label does not change the selection and is not shown on the card face. The 3 pp threshold reflects observed variation: the item median moves 1–2 pp on average (up to 2.5 pp with 14 items) when items are missing, and BS01 values moved 1–4 pp when scope rules changed in issue #11 |

2026-08–10 result: 양파, 미나리, 무 (same with age-adjusted interest); 무 carries the boundary-item note (market +2.5%); 고추 is listed as an item that cannot be judged.

**Open item:** low-volume rule for interest growth (§2).

### 5.2 Other signals

The briefing detail tab lists four signals ([proposal v4.5 §4-1](../proposal/proposal_v4.5.md)). Their indicator composition was not fixed at the 2026-12-02 meeting, so only growth with interest (§5.1) is specified here.

| Signal | Selection basis (example, proposal v4.5) | Indicators | Status |
| --- | --- | --- | --- |
| Interest surge (관심 급상승) | Top interest growth vs. previous 3 months | MK01 (previous 3 months) | Not yet specified. Showing about 3 items is under discussion |
| Upcoming season (다가오는 시즌) | Top seasonal index for the next 3 months | MK02 | Not yet specified |
| Growth with interest (성장·관심 동반 상승) | Market growth > 0 and relative interest growth > 0 | BS01, MK01 (§2.1) | Specified (§5.1) |
| Evidence gap (근거 보강 필요) | No grade (N/A) or partly missing evidence | DQ01 | Not yet specified. Reason for four signals and display criteria to be rechecked |

## 6. Briefing Copy (input to PRD and DESIGN)

Screen layout follows [proposal v4.5 §4-1](../proposal/proposal_v4.5.md) [회의 결정]: the top of the AI Sourcing screen shows a one-line "이번 주 AI 요약" and three keyword buttons inside the question box, **without a separate "소싱 브리핑" guidance line**. Signals are listed in the **briefing detail tab** below. Final wording is decided in PRD and layout in DESIGN; this section records the copy and principles that MK04 hands over.

The tab header, ⓘ detail, and [근거 보기] link were accepted by 김한승 (2026-12-02) as meeting the TEAM_ROLES "review signal — not a purchase recommendation" requirement. The signal card text is a proposal.

| Location | Copy | Visibility |
| --- | --- | --- |
| Briefing detail tab header | 데이터를 근거로 찾은 이번 주 후보예요. 지금까지의 흐름이라, 앞으로의 판매와는 다를 수 있어요. | Always shown in the tab |
| ⓘ detail | 검색 관심도와 도매 거래량은 판매량이 아니에요. 그래서 이 목록은 구매 추천이 아니라, 살펴볼 후보예요. | On request |
| Signal card (growth with interest) | 거래와 관심이 함께 늘고 있어요 · 지난 1년 도매 거래량이 작년보다 늘었고, 최근 3개월 관심도도 다른 품목보다 높아요. | Per card |
| Signal card link | [근거 보기] — shows the indicators, sources, and periods that triggered the signal | Per card |
| [근거 보기] note on interest (proposal) | Shows the original YoY interest growth with a short note, for example: 16개 품목 모두 작년보다 클릭이 줄었어요(평균 −36.9%). 네이버 쇼핑 이용 방식이 바뀐 영향으로 보여, 다른 품목과 비교한 값으로 판단해요. | In [근거 보기] |

- **Relative interest on screens (decided 2026-12-07).** Cards and briefings use relative interest growth and state the comparison basis ("다른 품목보다"); they do not say interest "grew" from the prior year. The original YoY value appears only in [근거 보기]. The API returns both values (API_SPEC, issue #14). The card copy above changed from v0.2 ("작년 같은 때보다 높아요") for this reason.

- **Same principle for the top area.** "검토 신호 — 구매 추천 아님" also applies to the AI summary line and the keyword buttons (proposal v4.5 §4-1). The AI summary only restates signal and indicator results and does not create numbers.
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
