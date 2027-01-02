# fresh-adventure Proposal v5.6

| Item | Details |
| --- | --- |
| Version | 5.6 |
| Status | **DRAFT** |
| Approved by | Not yet approved |
| Date | 2026-12-29 |
| Proposal owner | 김민지 |
| Restructuring | Restructured by 김한승 (v5.0–v5.2); v5.3–v5.6 revised by the proposal owner (issues #63, #73, #82, #130, #200) |
| Product strategy baseline | PTS v1.0 · Approved 2026-12-01 |
| Korean review copy | [proposal_v5.6_ko.md](proposal_v5.6_ko.md) — Korean copy is for review only; the English file is authoritative. |
| Detail reference | [Proposal v4.5](proposal_v4.5.md) |
| Previous version | [Proposal v5.5](proposal_v5.5.md) (approved 2026-12-16) |

> **[Confirmed]** marks approved documents or team decisions. **[Meeting Decision]** marks items agreed at the December 2 meeting; detailed requirements are defined in the MVP and PRD. **[Proposed]** marks items under consideration for adoption, and **[Open]** marks items that need further discussion. **[Planned]** marks features that were agreed in a meeting or decided by the owner but are not built yet. At the feature freeze (target 2026-12-31, no later than 2027-01-04 18:00), the mark is removed from features that are built, and features that are not built are removed from the text.
>
> Where this proposal differs from PTS v1.0, PTS v1.0 prevails.
>
> Detailed requirements, decisions 1–33, analysis rules, evaluation sets, LLM transmission scope, and cost control remain in [proposal v4.5](proposal_v4.5.md) until the corresponding context documents (MVP, PRD, DATA_FEASIBILITY, ANALYTICS, AI evaluation) are approved.

### Changes from v5.5

Changes from v5.4 to v5.5 are listed in [proposal v5.5](proposal_v5.5.md).

1. **Target cost (4-7), supplier search (4-8), and quote request (4-9):** added (issues #194, #195; BUSINESS_ANALYTICS v0.19 §5.2.1, §5.5.2).
2. **Introduction Simulation (4-1):** sales commission, shipping, and packaging costs are now included in the calculation (issue #164; BUSINESS_ANALYTICS §5.2).
3. **Introduction Review Record (4-6):** changed from an additional feature candidate to an adopted feature (issue #186).
4. **Menu and screens:** menu structure (4-1), opening screens by question (4-2), and a shorter comparison table (4-3) added. **[Planned] features:** introduction review record (4-6), the supplier section in Product Intelligence (4-8), and login (4-10) (issues #200, #202).
5. **Scope, flow, and data:** sending supplier e-mail, connecting to mailboxes, and collecting replies automatically added to the out-of-scope list (3-3), supplier search and quote request added to TO-BE (section 5), two data sources added (6-2), and the document search status updated (6-2, 7-1).
6. **Sourcing Grade (6-3):** the current display after the V4 result added (issue #159).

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

Actual sales volume and revenue forecasting, optimal order quantity calculation, advertising execution, automatic ordering, inventory optimization, sending e-mail to suppliers, connecting to mailboxes, and collecting replies automatically are out of scope.

## 4. Service Composition

### 4-1. Core Features

| Feature | Description |
| --- | --- |
| **AI Sourcing Assistant** | Interprets the user's sourcing goal and provides sourcing candidates and review evidence using related data and document evidence. |
| **Product Intelligence** | Analyzes market size and growth, consumer interest, seasonality, and price trends by item, with a monthly price-index heatmap for the selected item (latest 24 months; 100 = usual price), and provides a Sourcing Grade with its evidence. It also shows each item's shipping season (for example, "출하 시기: 7–9월 · 지금 제철"; year-round items show "연중 출하"), the same value as the briefing season badge (BUSINESS_ANALYTICS §4.10). It includes **Introduction Simulation** [Confirmed] (PTS v1.0 §7.2): a deterministic what-if calculation of revenue, margin rate, break-even quantity and break-even sales rate, expected profit, return on investment, and reference initial-order amount from MD-entered assumptions (selling price, purchase cost, expected quantity, fixed cost, sales commission, shipping cost, packaging cost, units per box), with a purchase-price variation reference calculation. |

The two features use shared data and analysis results and connect into a single product-sourcing workflow.

Product Intelligence provides detailed analysis for the items that appear in the last seven days of AI sourcing reports (including ★ favorites) and for this week's briefing signal-card items. For any other item, the user starts the analysis with an AI sourcing question.

Introduction Simulation results are calculations under the MD's assumptions, not forecasts or recommendations. They are kept separate from grades and never affect Sourcing Grades. KAMIS market prices may appear next to the inputs as reference values only; they are never auto-filled and are labeled "market price ≠ purchase cost" (PTS v1.0 §7.4, §11.2, §12.2). Break-even is the point where net receipts (revenue − commission − shipping and packaging costs) recover the order amount and fixed cost. Expected revenue, profit, and return on investment assume the whole assumed quantity is sold. They include the entered sales commission, shipping, and packaging costs, and do not include advertising other than the promotion advertising cost, disposal and return losses, or VAT. The purchase-price variation treats the entered purchase price as the usual price (index 100) and applies the latest 24-month wholesale price range (BS02); it is a reference calculation, not a forecast of the purchase price. If BS02 is not available, the reason is shown instead of a value, and the calculation is not used in review points or grades. Formulas, rounding, and fixed wording are in BUSINESS_ANALYTICS §5.

**Menu structure**

| Menu | Contents |
| --- | --- |
| AI 소싱 (AI Sourcing) | Briefing, asking questions |
| 새 상품 찾기 (Find New Products) | Product Intelligence, Candidate Comparison |
| 소싱 진행 (Sourcing in Progress) | Introduction Review (target cost, supplier search, quote request), received quotes |
| 즐겨찾기 (Favorites) | Favorite reports and introduction review records |
| 기록 (History) | Questions answered by AI and introduction review records |

### 4-2. AI Sourcing Briefing [Meeting Decision]

The AI Sourcing screen lets users quickly check key market changes and sourcing-related information and use the AI sourcing feature based on it.

- Show this week's AI summary in one line at the top of the screen.
- Selecting an item on a signal card opens its detailed analysis screen.
- Provide the briefing signals (signal cards) in a separate tab.
- Provide suggested questions below the AI question area (for example, "지금 출하 중인 품목 중 소싱 후보는?" — "Which items in season now are sourcing candidates?"). Finding items, such as items in season now, is done through AI sourcing questions.

**Opening screens by question**

The service opens the screen that fits the question. Items and topics are found by fixed rules, without AI. Product Intelligence and Candidate Comparison open directly only for items that are already open (items in the last seven days of AI sourcing reports and this week's briefing signal-card items). Before the question is sent, the user sees which screen it will open.

| Example question | Screen opened |
| --- | --- |
| 딸기 보여 줘 (Show me strawberries) | Product Intelligence |
| 미나리·참외 비교해 줘 (Compare water parsley and Korean melon) | Candidate Comparison (2–4 items) |
| 딸기 가격은 어때? (How is the strawberry price?) | The matching section of Product Intelligence |
| 딸기 마진 얼마나 남아? (What margin do strawberries leave?) | Introduction Simulation, with only the item filled in and other values left empty |
| 다음 달에 뭐 팔까? (What should I sell next month?) | AI sourcing report |
| A question with an item that is not open | AI sourcing report. The item opens when the report is finished |

Briefing principles:

- Briefing signals select items only from the 16 representative items.
- The briefing and AI summary are review signals, not purchase recommendations.
- The AI summary restates analysis results only and does not create numbers.

### 4-3. Candidate Comparison

The service lets users compare key indicators, Sourcing Grades, and decision evidence across sourcing candidates. Candidates are chosen from the same items that Product Intelligence opens: the items in the last seven days of AI sourcing reports (including ★ favorites) and this week's briefing signal-card items. Candidates are compared side by side with their monthly price-index heatmaps: two items by default, up to four.

The comparison table leaves out the trade volume and price volatility rows. Price volatility is shown as '가격 안정성' (price stability) in the sourcing indicator radar. The monthly price-index heatmap stays as it is.

### 4-4. Sourcing Report and Proposal [Meeting Decision]

The sourcing report is a space for checking and managing the user's AI questions and analysis results.

When the user requests a proposal, the service generates it from the existing sourcing review records and analysis evidence.

Proposals are not generated automatically; they are generated only at the user's explicit request.

### 4-5. AI Research User Experience [Meeting Decision]

While AI research is in progress, the service shows the text '탐험 중' (Exploring) and animated graphics to tell the user the work status.

Screens and user experience are built around AI sourcing, the core feature of the service.

### 4-6. Introduction Review Record [Planned]

The service saves the analysis evidence, user-entered conditions, and review comments together to keep a record of the introduction review. The team decided to add it before the feature freeze (target 2026-12-31, no later than 2027-01-04 18:00) (issues #186, #194).

- Saved content: inputs (with sources and checked dates), server calculation results, points to check, the MD's comments, and a status (초안 draft, 검토 중 in review, 보류 on hold, 결재 요청 approval requested)
- When a record is saved, the server recalculates and stores its own result.
- A saved record does not change. When it is reopened, it shows the results as they were when saved. To change the content, the MD saves a new version.
- It is not connected to an approval system and does not include AI reference opinions.

### 4-7. Setting the Target Cost

Before requesting a quote, the MD first decides how much they can pay. The target cost is the highest purchase price that still keeps the target margin, and it becomes the baseline when the MD looks at suppliers' listed prices.

**Workflow**

| Step | Details |
| --- | --- |
| Input | The MD enters the selling price, initial order quantity, and target margin. The purchase price can be left empty |
| Check the result | The MD checks the target cost. If a promotion price is entered, the MD can switch between the regular and promotion prices |
| Next step | The MD views the supplier list against the target cost (4-8) |
| After receiving a quote | The MD enters the quoted price as the purchase price, checks the margin and limits, and saves an introduction review record |

**User inputs**

| Input | Description |
| --- | --- |
| Selling price, initial order quantity | The same values as in Introduction Simulation (4-1). The initial order quantity is how much the MD plans to buy first, and it is used as the expected sales quantity in Introduction Simulation |
| Target margin (optional) | % of the selling price. A goal the MD sets; the service does not fill it in |
| Promotion price (optional) | The selling price during a promotion, entered directly in KRW |
| Promotion advertising cost (optional) | The total advertising cost for the promotion. It is used only in the calculations at the promotion price, when a promotion price is entered |
| Costs | Sales commission, shipping cost, packaging cost, units per box, and fixed cost. All except the fixed cost have starting values that the MD can change |

**Results**

| Result | Description |
| --- | --- |
| Target cost | Selling price × (1 − commission rate − target margin rate) − shipping and packaging cost per unit − fixed cost ÷ sales quantity, rounded down to whole KRW. With a target margin of 0%, it is the highest purchase price without a loss |
| Gap to the quote | How far the entered purchase price is above the target cost, or whether it is within the target cost |
| Lowest selling price | The lowest selling price that meets the target margin. Shown when a purchase price is entered |
| Discount limit | How far the selling price can be lowered when nothing is spent on advertising, on a target-margin basis and a break-even basis. It is counted from the regular price, so it is hidden when the promotion price is viewed |
| Advertising limit | How much can be spent on advertising while keeping the target margin when there is no discount |

Example (양파 onion, 1 kg): selling price 1,743 KRW, commission 10%, target margin 0%, shipping 5,700 KRW and packaging 1,700 KRW (one 10 kg box), fixed cost 0 KRW
→ target cost 828 KRW

**Reference information**

| Item | Details |
| --- | --- |
| 24-month wholesale price comparison | When a purchase price is entered, the service shows how many of the latest 24 months had a KAMIS wholesale price below, equal to, or above it, with the lowest and highest prices. It is hidden, with the reason, for items that have no price in the latest month or have prices in fewer than six months |

**Target cost principles**

- The server does the calculation.
- Market prices are shown for reference only and are never auto-filled into inputs (PTS §11.2).
- The screen also states that wholesale prices differ from actual purchase costs.
- If the commission rate and target margin rate add up to 100% or more, nothing is calculated and the reason is shown.
- The discount limit and the advertising limit cannot be added together, and they are not advice to discount or advertise.
- Detailed formulas, rounding, and fixed wording are defined in BUSINESS_ANALYTICS §5.

### 4-8. Supplier Search

The MD looks up suppliers that have listed the item in public data and chooses whom to ask for a quote.

**Information provided**

| Item | Description |
| --- | --- |
| Supplier name and type | Wholesale market corporation, agricultural corporation or cooperative, or other (classified by name) |
| Latest listing date | The most recent date the supplier listed the item |
| Representative listed price | The median of the supplier's listed prices in its latest month, shown in KRW per kg (수박 watermelon: KRW per piece) with the product name and package weight. Prices that cannot be compared are shown as '-' |
| Within the target cost | The number of suppliers whose representative listed price is at or below the target cost. Example: for 양파 (onion), 31 of 81 suppliers are at or below 828 KRW |
| E-mail | Shows only whether an address exists |
| Source and date | Listing dates in the aT online wholesale market product data, and the date the Fair Trade Commission data was checked |

**[Planned]** Product Intelligence also has a supplier section that shows the same list.

Supplier names and listed prices are visible after login. Before login, only the number of suppliers and the number by type are shown, and the server does not send names or listed prices (4-10).

**Data basis**

- Suppliers and listed prices: aT online wholesale market product data (Public Data Portal, listings from 2025-07-31 to 2026-07-31)
- E-mail: Fair Trade Commission mail-order business data (checked 2026-12-29)
- **333 corporations** that listed the 16 items, 772 item–supplier pairs (648 with a representative listed price), 213 suppliers with an e-mail address
- Sole proprietors are left out of the list. Business registration numbers are used only during processing and are not stored
- The source file is published once a year. It is downloaded once and not updated automatically

**Supplier search principles**

- The list is ordered by **latest listing**. Sorting by price, ranking, and recommendations are not provided.
- Suppliers above the target cost stay in the list, and their order does not change.
- A listed price is what the supplier posted, not a transaction price. The screen says so, and the price is never auto-filled as the purchase price.
- E-mail addresses are not left on screens or in server logs, GitHub, or presentation materials.
- Supplier information does not affect the Sourcing Grade, analysis indicators, or Introduction Simulation results.

### 4-9. Quote Request

The service fills in a quote request for each supplier the MD chooses and opens the MD's mail app. **The MD sends it.**

**Workflow**

| Step | Details |
| --- | --- |
| Choose suppliers | The MD selects up to four suppliers to compare from the list. E-mail can be sent only to suppliers with an e-mail address |
| Check the request | The request includes the initial order quantity that the MD entered when setting the target cost (4-7). The service does not calculate or fill in the quantity. The MD checks the quantity and the questions before sending |
| Open the mail app | The MD opens a separate message for each supplier. The address is fetched one supplier at a time at this point and placed only in the recipient field |
| Send | The MD sends the message from their own mail app |
| After receiving a quote | The MD enters the quote. If the MD pastes the reply text, fixed rules fill in the fields, and the quote is saved only after the MD checks it. Quotes are collected in the received quotes screen (받은 견적함), and the MD reviews the margin at the quoted price (4-7) |

**Quote request items**

| Category | Details |
| --- | --- |
| Product | Variety, grade, and size; origin |
| Price | Unit price and unit (box weight); whether shipping is included; whether VAT is included |
| Terms | Minimum order quantity, harvest and shipping dates, shelf life, packing unit, quote validity period |
| Promotion | Whether the supplier can share promotion costs (when a promotion price is entered) |

**Quote request principles**

- **The target cost and the promotion price are not included in the request**, because they would tell the supplier in advance what the MD can pay.
- The service does not send e-mail. Request marks and received quotes are not stored on the server and stay only in the MD's browser. However, when the MD saves an introduction review record, the chosen supplier's name and unit price stay in that record. Negotiation and the final decision are made by the MD outside the service (PTS §7.3).
- E-mail address lookups are limited to 10 per minute per IP address.
- Opening the mail app is available after login (4-10).
- The screen notes that these are the addresses reported to the Fair Trade Commission and may no longer be in use.

### 4-10. Login [Planned]

Records and favorites are kept by account so that they do not mix when several people use the service. Features for trying the service stay open; features that save data or connect to suppliers require login.

| Access | Features |
| --- | --- |
| Without login | Briefing, Product Intelligence, Candidate Comparison, AI questions and reports |
| After login | Supplier names and listed prices, opening quote request e-mail, favorites, saving introduction reviews |

- There is no sign-up screen. The team creates the accounts.
- Before login, AI question history stays only in the browser for the current visit.
- If the backend and frontend for login are not merged by 12:00 on 2026-12-31, the service is deployed without login. In that case, supplier names and listed prices are visible to everyone, and e-mail addresses are still given one supplier at a time (issues #195, #202).

## 5. User Flow

### AS-IS

Market research → Product search → Product analysis → Supplier research and contact → Initial order review and request

The MD researches information from multiple sources separately, collects the analysis results, and reviews whether to introduce the product.

### TO-BE

Check AI sourcing and briefing → Enter sourcing goal → AI research and analysis → Check sourcing candidates, Sourcing Grades, and evidence → Compare and review candidates, with Introduction Simulation under the MD's assumptions → Search suppliers and request quotes → Generate a proposal if needed → MD's final decision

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
| Suppliers | Sellers and listed prices by item based on aT online wholesale market product data; reported e-mail addresses of corporate suppliers based on Fair Trade Commission mail-order business data |
| Seasonality | Seasonality based on monthly interest, trade, and price patterns by item |
| AI research | Search of market materials and related documents permitted for use. The document scope and status are in 7-1 (PTS DA4) |

The service does not depend on company partnerships or companies' internal data; it is built on data the team can obtain and use on its own.

Detailed data sources and analysis criteria are managed in the data and analysis context documents.

### 6-3. Sourcing Grade

The Sourcing Grade is a **relative sourcing research and review priority** among candidates evaluated under the same data conditions (PTS v1.0 §8.1).

It does not represent sales probability, profitability, guaranteed success, optimal order quantity, or a definitive feasibility assessment.

When evidence is insufficient, the grade is N/A. Every grade is shown with its indicators, sources, periods, and limitations.

Following the validation (V4) result, the current screens do not show the grade or the composite score; they show only the input indicators and percentiles (ANALYTICS §2.7; issue #159).

## 7. AI Use and Service Differentiation

### 7-1. AI Use Direction

The LLM interprets the user's sourcing goal and complex requirements, and connects the analysis results and related document evidence that the request needs.

RAG searches sourcing-related market materials and documents to support evidence-based AI answers. Document search (RAG) finds and cites only 14 documents permitted for use (4 laws and public notices, 8 press releases from the Ministry of Agriculture, Food and Rural Affairs, and 2 team documents that explain the indicators), and the evidence table shows each document's title, link to the original, and source. **It is under evaluation and off by default.** The official validation (V7) run did not meet the pass criteria. After grading, the team decides whether to provide search and citation only or keep it off.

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

Detailed roles and scope of work follow TEAM_ROLES v0.10 (approved 2026-12-07; v0.13 PROPOSED).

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
| Service scope | Whether each remaining [Planned] feature is included at the feature freeze (no later than 1/4 18:00) (issues #194, #200, #202) |
| AI sourcing | How the briefing and AI questions connect; how the detailed briefing tab is shown after a question is entered |
| Briefing | Final copy and display of the four briefing signals (owners 지혜인 and 이선진); signal rules are in [MARKETING_ANALYTICS](../analytics/MARKETING_ANALYTICS.md) §5 (DRAFT) and copy in the PRD |
| Sourcing report and proposal | Main information provided and how users use it |
| Presentation and demo | Demo scope for the first presentation and confirmation of the internal presentation schedule |

Detailed feature requirements, analysis criteria, AI implementation methods, and the decision history of open items are managed in the related context documents. Until those documents are approved, [proposal v4.5](proposal_v4.5.md) (section 15, decisions 1–33) is the detail reference.

---

### References

- PTS v1.0
- TEAM_ROLES v0.10 (v0.13 PROPOSED, under review)
- Representative items and market data source decision (D-005)
- Proposal v4.4, v4.5, v5.0, v5.1, v5.2, v5.3, v5.4, and v5.5
- [BUSINESS_ANALYTICS](../analytics/BUSINESS_ANALYTICS.md) (BS01–BS03, §4.10 shipping season, §5 Introduction Simulation and target cost formulas, DRAFT)
- [MARKETING_ANALYTICS](../analytics/MARKETING_ANALYTICS.md) (MK01–MK04, DRAFT)
- [Proposal v4.5](proposal_v4.5.md) — detail reference until the context documents are approved
- Minutes of the 2026-12-02 meeting on AI sourcing and the sourcing briefing
- Issue #65 (briefing signal decisions; item 5 removes the keyword buttons) and issue #73 (proposal update request)
- Issue #63 (monthly price-index heatmap in Product Intelligence and Candidate Comparison)
- Issue #82 (items opened in Product Intelligence and Candidate Comparison; product search screen removed) and issue #85 (scope of proposal v5.4)
- Issue #98 (Introduction Simulation additions) and issue #130 (scope of proposal v5.5)
- Issue #186 (Introduction Review Record), issues #194 and #195 (target cost, supplier search, quote request), and issues #200 and #202 (scope of proposal v5.6)
