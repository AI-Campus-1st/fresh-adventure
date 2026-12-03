# fresh-adventure — Marketing Analytics (MK01–MK04)

| Item | Value |
| --- | --- |
| Document | MARKETING_ANALYTICS.md |
| Status | **DRAFT** |
| Version | 0.2 |
| Date | 2026-12-03 |
| Approved by | — |
| Approval date | — |
| Document owner | 지혜인 |
| Reviewer | 김한승 (indicator standards) |
| Scope | Consumer interest indicators (MK01), seasonality and event interest (MK02), customer segment interest (MK03, optional), and sourcing briefing signals (MK04), as assigned in [TEAM_ROLES §4.4](../planning/TEAM_ROLES.md) |

> This draft records decisions made so far (issues #17 and #23) and marks open items as **TBD**. Thresholds marked TBD are set after the MK01 result table for the 16 representative items is available (W2, 12/7–12/13).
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

## 2. MK01 Consumer Interest Indicators

| Indicator | Definition | Period basis |
| --- | --- | --- |
| Interest growth (관심 증가율) | (mean index, latest 3 months) / (mean index, same 3 months one year earlier) − 1 | Prior-year comparison |
| Momentum (모멘텀) | (mean index, latest 3 months) / (mean index, preceding 3 months) − 1 | Prior-period comparison |

**Data and period** (decided 2026-12-03, issue #23):

| Item | Rule |
| --- | --- |
| Source | **Shopping Insight is primary** (one request per item; keywords and categories per [대표품목_키워드_v2.md](대표품목_키워드_v2.md), including the corrections in [대표품목_16개_확정안.md](대표품목_16개_확정안.md) §4). Search Trend bundles (with the reference keyword 양배추) are reference only |
| Latest 3 months | 2026-08 to 2026-10. The end month matches BS01's latest 12 months (2025-11 to 2026-10), so both inputs of the growth-with-interest signal (§5.1) end at the same month |
| Comparison periods | Interest growth: 2025-08 to 2025-10. Momentum: 2026-05 to 2026-07 |
| Unit | Existing weekly series aggregated to months. A week that spans two months belongs to the **month of its start date** (for example, the week of 10/26–11/1 is October). The monthly value is the mean of its weekly values |
| Two-keyword items | Items with two Shopping Insight keywords in one request (포도: 포도 + 샤인머스캣; 감귤: 감귤 + 귤) are **summed per week** before monthly aggregation, as in [대표품목_키워드_v2.md](대표품목_키워드_v2.md) §2. Both keywords share one scale because they come from the same request. 샤인머스캣 is also kept as a separate reference trend. 고추 uses 건고추 only |
| Data handling | Weekly data collected 2026-11-26 (2017-07-31 to 2026-10-26 weeks), delivered by 김민지 on 2026-12-03 without new calls. Raw values are kept locally, not in any repository; only the calculation script and derived indicators are shared |

**Why interest growth uses the prior year.** A prior-period comparison rises whenever a season starts (for example, strawberry search in December is always higher than in September–November). Comparing with the same months one year earlier removes this seasonal effect.

**Comparability (DA1).** DataLab scales each request to its own maximum. Both periods of a ratio must come from the same request so that they share one scale.

**Low-volume rule (TBD).** When the prior-year baseline index is very small, the ratio swings widely (for example, 2 → 6 is +200%). Candidate rule: below a baseline threshold, treat interest growth as missing (`-`) or flag `caution`. The threshold is set after reviewing the MK01 result table.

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
| Interest growth | Latest 3 months vs. same 3 months one year earlier (MK01, §2) | 지혜인 |

- **Momentum is not used** in this signal. It includes seasonal effects.
- **A 3-month market growth is not used.** Off-season months of seasonal items have near-zero settlement volume, short periods are more exposed to erroneous trades, and it would conflict with the confirmed BS01 value.
- The signal reads the BS01 and MK01 result tables as published. If BS01 is recalculated, the signal follows the updated table.
- Briefing signals and the Product Intelligence screen use the same indicator values.
- **Missing inputs** are written as `-` with a reason (§1), never filled with 0. Example: 고추 market growth is `-`, with the reason "건고추는 도매시장 경유 거래가 적어(연 약 540톤) 시장 규모를 나타내지 못함". A proposal to drop items with a missing input from this signal was rejected (issue #17, 2026-12-02).

**Open items (TBD, decide with 이선진 after the MK01 result table):**

1. Selection threshold: what counts as "both in the upper range" (for example, both positive, both in the top *n* of 16, or both above a fixed percentage).
2. How an item with missing (`-`) market growth is judged by this signal.
3. Low-volume rule for interest growth (§2).

### 5.2 Other signals

The briefing detail tab lists four signals ([proposal v4.5 §4-1](../proposal/proposal_v4.5.md)). Their indicator composition was not fixed at the 2026-12-02 meeting, so only growth with interest (§5.1) is specified here.

| Signal | Selection basis (example, proposal v4.5) | Indicators | Status |
| --- | --- | --- | --- |
| Interest surge (관심 급상승) | Top momentum over the latest 3 months | MK01 momentum | Not yet specified. Showing about 3 items is under discussion |
| Upcoming season (다가오는 시즌) | Top seasonal index for the next 3 months | MK02 | Not yet specified |
| Growth with interest (성장·관심 동반 상승) | Market growth and interest growth both in the upper range | BS01, MK01 | §5.1 |
| Evidence gap (근거 보강 필요) | No grade (N/A) or partly missing evidence | DQ01 | Not yet specified. Reason for four signals and display criteria to be rechecked |

## 6. Briefing Copy (input to PRD and DESIGN)

Screen layout follows [proposal v4.5 §4-1](../proposal/proposal_v4.5.md) [회의 결정]: the top of the AI Sourcing screen shows a one-line "이번 주 AI 요약" and three keyword buttons inside the question box, **without a separate "소싱 브리핑" guidance line**. Signals are listed in the **briefing detail tab** below. Final wording is decided in PRD and layout in DESIGN; this section records the copy and principles that MK04 hands over.

The tab header, ⓘ detail, and [근거 보기] link were accepted by 김한승 (2026-12-02) as meeting the TEAM_ROLES "review signal — not a purchase recommendation" requirement. The signal card text is a proposal.

| Location | Copy | Visibility |
| --- | --- | --- |
| Briefing detail tab header | 데이터를 근거로 찾은 이번 주 후보예요. 지금까지의 흐름이라, 앞으로의 판매와는 다를 수 있어요. | Always shown in the tab |
| ⓘ detail | 검색 관심도와 도매 거래량은 판매량이 아니에요. 그래서 이 목록은 구매 추천이 아니라, 살펴볼 후보예요. | On request |
| Signal card (growth with interest) | 거래와 관심이 함께 늘고 있어요 · 지난 1년 도매 거래량이 작년보다 늘었고, 최근 3개월 검색 관심도도 작년 같은 때보다 높아요. | Per card |
| Signal card link | [근거 보기] — shows the indicators, sources, and periods that triggered the signal | Per card |

- **Same principle for the top area.** "검토 신호 — 구매 추천 아님" also applies to the AI summary line and the keyword buttons (proposal v4.5 §4-1). The AI summary only restates signal and indicator results and does not create numbers.
- **Periods.** The evidence view states that the two indicators cover **different periods** (market growth 12 months; interest growth latest 3 months). Screen dates are shown in 3-month units (meeting action item); the format is decided in PRD.
- **Avoid:** 예측 (signals are past trends); 보장, 책임, 참고용일 뿐 (disclaimer tone); 추천 품목, 유망, 지금 사야 할 (reads as a purchase recommendation); 수요, 판매 증가 (indices and wholesale volume are not sales); a growth figure without what grew and over which period.

---

## Revision History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-02 | 지혜인 | Initial draft: interpretation limits; MK01 interest growth and momentum definitions; MK04 growth-with-interest signal (issue #17); N/A display; briefing screen copy (header and ⓘ accepted by 김한승, card text proposed); open items marked TBD |
| 0.2 | 2026-12-03 | 지혜인 | §2 data and period (issue #23): Shopping Insight primary and Search Trend reference; latest 3 months 2026-08 to 2026-10 aligned with BS01; weekly-to-monthly rule by week start date; two-keyword items summed per week (포도, 감귤); data handling. Missing-value notation changed from N/A to `-` to match BUSINESS_ANALYTICS (§1, §2, §5.1); screen and API display left to DESIGN and API_SPEC. Aligned with proposal v4.5 §4-1: §5.2 lists the four briefing signals; §6 moves the header copy to the briefing detail tab, applies the review-signal principle to the AI summary and keyword buttons, and leaves final wording to PRD and layout to DESIGN |
