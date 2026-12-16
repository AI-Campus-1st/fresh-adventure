# fresh-adventure Proposal v5.5

| Item | Details |
| --- | --- |
| Version | 5.5 |
| Status | DRAFT |
| Approved by | Pending (team agreement, main issue #104: GitHub Approve by 김한승, 이선진, 지혜인) |
| Approval date | — |
| Date | 2026-12-16 |
| Proposal owner | 김민지 |
| Restructuring | Restructured by 김한승 (v5.0–v5.2); v5.3–v5.5 revised by the proposal owner (issues #63, #73, #82, #130) |
| Product strategy baseline | PTS v1.0 · Approved 2026-12-01 |
| Korean review copy | [proposal_v5.5_ko.md](proposal_v5.5_ko.md) — Korean copy is for review only; the English file is authoritative. |
| Detail reference | [Proposal v4.5](proposal_v4.5.md) |
| Approved baseline | [Proposal v5.4](proposal_v5.4.md) (approved 2026-12-10) remains the approved baseline until v5.5 is approved |

> **[Confirmed]** marks approved documents or team decisions. **[Meeting Decision]** marks items agreed at the December 2 meeting; detailed requirements are defined in the MVP and PRD. **[Proposed]** marks items under consideration for adoption, and **[Open]** marks items that need further discussion.
>
> Where this proposal differs from PTS v1.0, PTS v1.0 prevails.
>
> Detailed requirements, decisions 1–33, analysis rules, evaluation sets, LLM transmission scope, and cost control remain in [proposal v4.5](proposal_v4.5.md) until the corresponding context documents (MVP, PRD, DATA_FEASIBILITY, ANALYTICS, AI evaluation) are approved.

### Changes from v5.4

Changes from v5.3 to v5.4 are listed in [proposal v5.4](proposal_v5.4.md).

1. **Introduction Simulation (4-1):** results add expected profit (revenue − order amount − fixed cost), return on investment (expected profit ÷ (order amount + fixed cost)), and the break-even sales rate ((order amount + fixed cost) ÷ revenue). Break-even is stated on its basis: sales recover the order amount and fixed cost. Expected revenue, profit, and return on investment assume the whole assumed quantity is sold and exclude sales commission, shipping, and disposal losses (BUSINESS_ANALYTICS §5.2, §5.7; issues #98, #130).
2. **Purchase-price variation (4-1):** a reference calculation that treats the entered purchase price as the usual price (index 100) and applies the latest 24-month wholesale price range (BS02). If BS02 is not available, the reason is shown instead. It is not used in review points or the Sourcing Grade, and how it is displayed is decided with the screen (BUSINESS_ANALYTICS §5.6; issues #98, #130).
3. **References:** proposal v5.4, BUSINESS_ANALYTICS §5 (BS03), and issues #98 and #130 added.

## 1. Project Overview

**fresh-adventure is a service that uses data analysis and AI to automate the new-product sourcing work of online commerce MDs and to support their decisions.**

It provides sourcing candidates, Sourcing Grades, and supporting evidence based on external market data, and uses AI to support the work from repetitive research and analysis to preparing sourcing review materials and proposals.

| Item | Details |
| --- | --- |
| Project name | fresh-adventure |
| Team name | 땅굴탐험대 |
| Domain | Commerce Intelligence |
| Core concept | AI-powered Product Sourcing & Workflow Automation |
| Core value | **Intelligent Sourcing** · Efficient product sourcing with data and AI |
| Primary users | MDs at small and medium online commerce companies who source and introduce new products |
| Secondary users | Online sellers, merchandise planners, and business staff who review new product introductions |
| Main deliverable | A web service centered on AI sourcing and product intelligence |

## 2. Background

### 2-1. The Role of a Commerce MD

Online commerce MDs handle a wide range of work: market research, new-product sourcing, finding and negotiating with suppliers, reviewing and requesting initial orders, and managing sales and inventory.

Depending on the organization, the purchasing team may place the actual orders, but the MD who pushed for a product's introduction can bear responsibility for its later sales performance and inventory.

In direct-purchase commerce in particular, the inventory and cost risks of introducing a product must be considered, so securing enough market research and decision evidence before introducing a new product is important.

### 2-2. Problem Definition

MDs must run and manage existing products while also sourcing new ones, so they can find it hard to do enough market research and analysis.

Market information needed for product introduction is also scattered across many sources, so repetitive research and analysis take considerable time and effort.

Introducing a new product without enough decision evidence can lead to unsold inventory and cost losses, which can become a burden of responsibility for the MD in charge.

**Key Pain Points**

- Broad scope of work and burden of responsibility
- Repetitive market research and product sourcing work
- Scattered market information and lack of decision evidence
- Inventory and cost risks from introducing new products

This problem definition is based on 김한승's eight years of practical experience in commerce and as an MD, and it does not assume that it applies equally to every company and MD.

### 2-3. Planning Direction

The service combines market analysis based on public and open data with research automation using LLMs and RAG.

When an MD enters a sourcing goal in natural language, the service provides sourcing candidates, Sourcing Grades, and supporting evidence based on related market information and analysis results.

This reduces the burden of repetitive research and analysis and helps MDs focus on the decisions needed for product sourcing and introduction.

## 3. Project Purpose and Scope

### 3-1. Project Purpose

Use data and AI to automate the repetitive research and analysis needed for new-product sourcing, and support data-driven decisions.

### 3-2. Key Question

**Which products should be reviewed for sourcing first, and what is the evidence for that judgment?**

The service helps users compare the market environment and Sourcing Grade of each sourcing candidate, and review the related evidence and items to check further.

### 3-3. Service Scope

The service supports the market research, candidate search, product analysis, and review-material preparation that occur in new-product sourcing.

Final decisions on product introduction, negotiation of supply terms, and order requests and execution remain the judgment and work of the user and their organization.

Actual sales volume and revenue forecasting, optimal order quantity calculation, advertising execution, automatic ordering, and inventory optimization are out of scope.

## 4. Service Composition

### 4-1. Core Features

| Feature | Description |
| --- | --- |
| **AI Sourcing Assistant** | Interprets the user's sourcing goal and provides sourcing candidates and review evidence using related data and document evidence. |
| **Product Intelligence** | Analyzes market size and growth, consumer interest, seasonality, and price trends by item, with a monthly price-index heatmap for the selected item (latest 24 months; 100 = usual price), and provides a Sourcing Grade with its evidence. It also shows each item's shipping season (for example, "출하 시기: 7–9월 · 지금 제철"; year-round items show "연중 출하"), the same value as the briefing season badge (BUSINESS_ANALYTICS §4.10). It includes **Introduction Simulation** [Confirmed] (PTS v1.0 §7.2): a deterministic what-if calculation of revenue, margin rate, break-even quantity and break-even sales rate, expected profit, return on investment, and reference initial-order amount from MD-entered assumptions (selling price, purchase cost, expected quantity, fixed cost), with a purchase-price variation reference calculation. |

The two features use shared data and analysis results and connect into a single product-sourcing workflow.

Product Intelligence provides detailed analysis for the items that appear in the last seven days of AI sourcing reports (including ★ favorites) and for this week's briefing signal-card items. For any other item, the user starts the analysis with an AI sourcing question.

Introduction Simulation results are calculations under the MD's assumptions, not forecasts or recommendations. They are kept separate from grades and never affect Sourcing Grades. KAMIS market prices may appear next to the inputs as reference values only; they are never auto-filled and are labeled "market price ≠ purchase cost" (PTS v1.0 §7.4, §11.2, §12.2). Break-even is the point where sales recover the order amount and fixed cost. Expected revenue, profit, and return on investment assume the whole assumed quantity is sold and do not include sales commission, shipping, or disposal losses. The purchase-price variation treats the entered purchase price as the usual price (index 100) and applies the latest 24-month wholesale price range (BS02); it is a reference calculation, not a forecast of the purchase price. If BS02 is not available, the reason is shown instead of a value, and the calculation is not used in review points or grades. Formulas, rounding, and fixed wording are in BUSINESS_ANALYTICS §5.

### 4-2. AI Sourcing Briefing [Meeting Decision]

The AI Sourcing screen lets users quickly check key market changes and sourcing-related information and use the AI sourcing feature based on it.

- Show this week's AI summary in one line at the top of the screen.
- Selecting an item on a signal card opens its detailed analysis screen.
- Provide the briefing signals (signal cards) in a separate tab.
- Provide suggested questions below the AI question area (for example, "지금 출하 중인 품목 중 소싱 후보는?" — "Which items in season now are sourcing candidates?"). Finding items, such as items in season now, is done through AI sourcing questions.

Briefing principles:

- Briefing signals select items only from the 16 representative items.
- The briefing and AI summary are review signals, not purchase recommendations.
- The AI summary restates analysis results only and does not create numbers.

### 4-3. Candidate Comparison

The service lets users compare key indicators, Sourcing Grades, and decision evidence across sourcing candidates. Candidates are chosen from the same items that Product Intelligence opens: the items in the last seven days of AI sourcing reports (including ★ favorites) and this week's briefing signal-card items. Candidates are compared side by side with their monthly price-index heatmaps: two items by default, up to four.

### 4-4. Sourcing Report and Proposal [Meeting Decision]

The sourcing report is a space for checking and managing the user's AI questions and analysis results.

When the user requests a proposal, the service generates it from the existing sourcing review records and analysis evidence.

Proposals are not generated automatically; they are generated only at the user's explicit request.

### 4-5. AI Research User Experience [Meeting Decision]

While AI research is in progress, the service shows the text '탐험 중' (Exploring) and animated graphics to tell the user the work status.

Screens and user experience are built around AI sourcing, the core feature of the service.

### 4-6. Additional Feature Candidate [Proposed]

| Feature | Description |
| --- | --- |
| Introduction Review Record | Combines the analysis evidence, user-entered conditions, and review comments for each sourcing candidate to support product introduction review. |

Within the record, the MD can run Introduction Simulation with their own assumptions ("내 가정으로 계산하기"). Screen placement is decided in the MVP and PRD.

Whether to adopt the additional feature will be decided after reviewing MVP scope and feasibility.

## 5. User Flow

### AS-IS

Market research → Product search → Product analysis → Supplier research and contact → Initial order review and request

The MD researches information from multiple sources separately, collects the analysis results, and reviews whether to introduce the product.

### TO-BE

Check AI sourcing and briefing → Enter sourcing goal → AI research and analysis → Check sourcing candidates, Sourcing Grades, and evidence → Compare and review candidates, with Introduction Simulation under the MD's assumptions → Generate a proposal if needed → MD's final decision

AI supports repetitive market research and analysis, and the MD decides on product introduction and follow-up work based on the evidence provided.

## 6. Data and Analysis Scope

### 6-1. Analysis Targets [Confirmed]

The service analyzes 16 representative items in fresh produce: 8 fruits and 8 vegetables.

| Category | Items |
| --- | --- |
| Fruits | 딸기 (strawberry), 수박 (watermelon), 참외 (Korean melon), 사과 (apple), 포도 (grape), 감귤 (tangerine), 복숭아 (peach), 단감 (sweet persimmon) |
| Vegetables | 배추 (napa cabbage), 미나리 (water parsley), 무 (radish), 감자 (potato), 양파 (onion), 대파 (green onion), 마늘 (garlic), 고추 (chili pepper) |

The unit of analysis is the representative item, not the individual product for sale (SKU).

### 6-2. Main Data and Analysis Areas

| Analysis area | Main data and purpose |
| --- | --- |
| Market size and growth | Wholesale-market trade volume over the latest 12 months and its change against the previous 12 months, based on nationwide public wholesale market settlement data |
| Market background | Industry and market environment based on public statistics such as KOSIS |
| Consumer interest | Changes in search and shopping interest based on NAVER DataLab; a relative interest index, not sales volume (PTS 12.2) |
| Market price | Price trends and volatility based on KAMIS (market prices, not purchase costs) |
| Seasonality | Seasonality based on monthly interest, trade, and price patterns by item |
| AI research | Search of market materials and related documents permitted for use. [Open] RAG document sources and usage rights are not yet confirmed (PTS DA4) |

The service does not depend on company partnerships or companies' internal data; it is built on data the team can obtain and use on its own.

Detailed data sources and analysis criteria are managed in the data and analysis context documents.

### 6-3. Sourcing Grade

The Sourcing Grade is a **relative sourcing research and review priority** among candidates evaluated under the same data conditions (PTS v1.0 §8.1).

It does not represent sales probability, profitability, guaranteed success, optimal order quantity, or a definitive feasibility assessment.

When evidence is insufficient, the grade is N/A. Every grade is shown with its indicators, sources, periods, and limitations.

## 7. AI Use and Service Differentiation

### 7-1. AI Use Direction

The LLM interprets the user's sourcing goal and complex requirements, and connects the analysis results and related document evidence that the request needs.

RAG searches sourcing-related market materials and documents to support evidence-based AI answers.

Quantitative analysis and Sourcing Grades are provided from the team's own data analysis results, and AI explains and integrates those results and their evidence.

- Product Intelligence is authoritative. The LLM does not invent, calculate, or modify Sourcing Grades or numerical results (PTS v1.0 §7.4, §9.1).
- AI does not create simulation inputs on the user's behalf. It explains simulation results as calculations under the MD's assumptions (PTS v1.0 §7.4, §9.1).

### 7-2. Product Search vs. AI Sourcing

| Aspect | General product search | AI sourcing |
| --- | --- | --- |
| User input | Predefined search and filter conditions | Sourcing goals and requirements in natural language |
| Analysis method | Data lookup by selected conditions | Analysis and evidence search fitted to the user's goal |
| Output | List of items that meet the conditions | Sourcing candidates, Sourcing Grades, decision evidence, and items to review further |

The core value of AI sourcing is handling complex sourcing requests that are hard to express with structured filters alone.

### 7-3. Differentiation Direction

- **MD expertise:** AI support that reflects the work goals and sourcing context of online commerce MDs
- **User-specific analysis:** Analysis criteria and evidence suited to the user's sourcing goal
- **Own data mart:** Consistent market information based on data and analysis results the team builds itself
- **AI work automation:** Support for the research, analysis, and proposal writing needed for product sourcing

### 7-4. Benchmarking

| Service | Main reference area |
| --- | --- |
| 셀러파트너 (SellPartner) | AI-based product sourcing and work automation |
| 아이템스카우트 (ItemScout) | Data-based product discovery and analysis |
| 판다랭크 (PandaRank) | Product and market analysis |
| 블랙키위 (BlackKiwi) | Trend analysis and information visualization |

The service refers to the main features of existing commerce analysis and product sourcing services, but aims to be specialized for the sourcing workflow of online commerce MDs who review direct-purchase products.

The differentiation direction is a planning hypothesis and does not guarantee better performance than existing services.

## 8. Expected Effects and Validation Scope

### 8-1. Expected Effects

The service is designed to support:

- Less repetitive market research and analysis work
- Data-driven sourcing decisions
- Better understanding of decision evidence and market risks by item
- More efficient organization and sharing of sourcing review results

Time savings, revenue growth, and inventory reduction are not measured or claimed (PTS 2.4).

### 8-2. Validation Scope

The project validates data quality, accuracy of analysis results, correctness, reproducibility, and consistency of the Sourcing Grade calculation (PTS V2–V4), result quality of the LLM and RAG, and service usability.

[Proposed] It compares the processing and results of general LLM use with those of the AI sourcing feature to confirm the role and value of AI in the service. The comparison criteria will be defined in the AI evaluation document.

The project performs the technical validation and user testing required by the official project guide. Detailed validation methods and criteria are defined in the related context documents.

Separate external empirical research on the problem definition, and measurement of business outcomes such as actual time savings, revenue increase, and inventory reduction, are excluded from the required validation scope.

## 9. Team and Key Schedule

### 9-1. Team [Confirmed]

| Member | Main areas |
| --- | --- |
| 김한승 | Data analysis, AI·LLM·RAG, and product planning |
| 김민지 | Data engineering, BI and data visualization, and proposal management |
| 이선진 | Business strategy and market analysis, team leader |
| 지혜인 | Marketing analysis and product experience, project management |

Detailed roles and scope of work follow TEAM_ROLES v0.10 (approved 2026-12-07; v0.11 PROPOSED).

### 9-2. Key Schedule

| Date | Milestone |
| --- | --- |
| 2026-11-24 | Project kickoff |
| 2026-11-27 | Proposal presentation |
| 2026-12-18 | First presentation and demo of key features [Proposed] |
| 2027-01-07 | Final project deadline [Open] (TEAM_ROLES R8) |
| 2027-01-08 | Project competition [Open] (TEAM_ROLES R8) |

The scope of the actual data and AI feature demo at the first presentation will be decided based on implementation progress.

Detailed development schedules and completion criteria by feature are managed in the MVP and project schedule documents.

## 10. Remaining Key Decisions [Open]

| Area | Main items to review |
| --- | --- |
| Service scope | Adoption of additional features and final MVP scope |
| AI sourcing | How the briefing and AI questions connect; how the detailed briefing tab is shown after a question is entered |
| Briefing | Final copy and display of the four briefing signals (owners 지혜인 and 이선진); signal rules are in [MARKETING_ANALYTICS](../analytics/MARKETING_ANALYTICS.md) §5 (DRAFT) and copy in the PRD |
| Sourcing report and proposal | Main information provided and how users use it |
| Presentation and demo | Demo scope for the first presentation and confirmation of the internal presentation schedule |

Detailed feature requirements, analysis criteria, AI implementation methods, and the decision history of open items are managed in the related context documents. Until those documents are approved, [proposal v4.5](proposal_v4.5.md) (section 15, decisions 1–33) is the detail reference.

---

### References

- PTS v1.0
- TEAM_ROLES v0.10 (v0.11 PROPOSED, under review)
- Representative items and market data source decision (D-005)
- Proposal v4.4, v4.5, v5.0, v5.1, v5.2, v5.3, and v5.4
- [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) (BS01–BS03, §4.10 shipping season, §5 Introduction Simulation formulas, DRAFT)
- [MARKETING_ANALYTICS](../analytics/MARKETING_ANALYTICS.md) (MK01–MK04, DRAFT)
- [Proposal v4.5](proposal_v4.5.md) — detail reference until the context documents are approved
- Minutes of the 2026-12-02 meeting on AI sourcing and the sourcing briefing
- Issue #65 (briefing signal decisions; item 5 removes the keyword buttons) and issue #73 (proposal update request)
- Issue #63 (monthly price-index heatmap in Product Intelligence and Candidate Comparison)
- Issue #82 (items opened in Product Intelligence and Candidate Comparison; product search screen removed) and issue #85 (scope of proposal v5.4)
- Issue #98 (Introduction Simulation additions) and issue #130 (scope of proposal v5.5)
