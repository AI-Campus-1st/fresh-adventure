# fresh-adventure Proposal v5.0

| Item | Details |
| --- | --- |
| Status | DRAFT · Before team review |
| Date | 2026-12-03 |
| Proposal owner | 김민지 |
| Product strategy baseline | PTS v1.0 · Approved 2026-12-01 |
| Korean review version | [proposal_v5.0_ko.md](proposal_v5.0_ko.md) |
| Attachment | [Detail migration table](proposal_v5.0_context_mapping_ko.md) |

> **[Confirmed]** marks approved documents or team decisions. **[Meeting Decision]** marks items agreed at the December 2 meeting; detailed requirements are defined in the MVP and PRD. **[Proposed]** marks items under consideration for adoption, and **[Open]** marks items that need further discussion.

## 1. Project Overview

**fresh-adventure is a service that uses data analysis and AI to automate the new-product sourcing work of online commerce MDs and to support their decisions.**

It provides sourcing candidates, recommendation grades, and supporting evidence based on external market data, and uses AI to support the work from repetitive research and analysis to preparing sourcing review materials and proposals.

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

When an MD enters a sourcing goal in natural language, the service provides sourcing candidates, recommendation grades, and supporting evidence based on related market information and analysis results.

This reduces the burden of repetitive research and analysis and helps MDs focus on the decisions needed for product sourcing and introduction.

## 3. Project Purpose and Scope

### 3-1. Project Purpose

Use data and AI to automate the repetitive research and analysis needed for new-product sourcing, and support data-driven decisions.

### 3-2. Key Question

**Which products should be reviewed for sourcing first, and what is the evidence for that judgment?**

The service helps users compare the market environment and recommendation grade of each sourcing candidate, and review the related evidence and items to check further.

### 3-3. Service Scope

The service supports the market research, candidate search, product analysis, and review-material preparation that occur in new-product sourcing.

Final decisions on product introduction, negotiation of supply terms, and order requests and execution remain the judgment and work of the user and their organization.

Actual sales volume and revenue forecasting, optimal order quantity calculation, advertising execution, automatic ordering, and inventory optimization are out of scope.

## 4. Service Composition

### 4-1. Core Features

| Feature | Description |
| --- | --- |
| **AI Sourcing Assistant** | Interprets the user's sourcing goal and provides sourcing candidates and review evidence using related data and document evidence. |
| **Product Intelligence** | Analyzes market size and growth, consumer interest, seasonality, and price trends by item, and provides a sourcing recommendation grade with its basis. |

The two features use shared data and analysis results and connect into a single product-sourcing workflow.

### 4-2. AI Sourcing Briefing [Meeting Decision]

The AI Sourcing screen lets users quickly check key market changes and sourcing-related information and use the AI sourcing feature based on it.

- Show this week's AI summary in one line at the top of the screen.
- Show three key keywords as buttons.
- Place the keywords together with the AI question input area.
- Selecting a keyword opens its detailed analysis screen.
- Provide additional keywords and the detailed briefing in a separate tab.
- Provide suggested questions below the AI question area.

### 4-3. Product Search and Candidate Comparison

The service lets users check market analysis results and sourcing recommendation grades by item, and compare key indicators and decision evidence across sourcing candidates.

How product search and AI questions connect in detail will be reviewed further.

### 4-4. Sourcing Report and Proposal [Meeting Decision]

The sourcing report is a space for checking and managing the user's AI questions and analysis results.

When the user requests a proposal, the service generates it from the existing sourcing review records and analysis evidence.

Proposals are not generated automatically; they are generated only at the user's explicit request.

### 4-5. AI Research User Experience [Meeting Decision]

While AI research is in progress, the service shows the text '탐험 중' (Exploring) and animated graphics to tell the user the work status.

Screens and user experience are built around AI sourcing, the core feature of the service.

### 4-6. Additional Feature Candidates [Proposed]

| Feature | Description |
| --- | --- |
| Introduction Simulation | Calculates expected revenue and margin and indicators related to recovering the initial investment, based on assumptions the user enters such as selling price, purchase price, and sales volume. |
| Introduction Review Record | Combines the analysis evidence, user-entered conditions, and review comments for each sourcing candidate to support product introduction review. |

Whether to adopt the additional features will be decided after reviewing MVP scope and feasibility.

## 5. User Flow

### AS-IS

Market research → Product search → Product analysis → Supplier research and contact → Initial order review and request

The MD researches information from multiple sources separately, collects the analysis results, and reviews whether to introduce the product.

### TO-BE

Check AI sourcing and briefing → Enter sourcing goal → AI research and analysis → Check sourcing candidates, recommendation grades, and evidence → Compare and review candidates → Generate a proposal if needed → MD's final decision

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
| Market size and growth | Trade size and growth trends based on nationwide public wholesale market settlement data |
| Market background | Industry and market environment based on public statistics such as KOSIS |
| Consumer interest | Changes in search and shopping interest |
| Market price | Price trends and volatility based on KAMIS |
| Seasonality | Seasonal market changes by item and related external conditions |
| AI research | Search of market materials and related documents permitted for use |

The service does not depend on company partnerships or companies' internal data; it is built on data the team can obtain and use on its own.

Detailed data sources and analysis criteria are managed in the data and analysis context documents.

### 6-3. Sourcing Recommendation Grade

Based on each item's market analysis results, the service provides sourcing review priority as a grade.

Users can check market analysis results and decision evidence together with the recommendation grade. When data is insufficient, the grade is shown as not assessable (N/A).

The sourcing recommendation grade does not represent the probability of actual sales success or profitability; it is a relative evaluation indicator used to support the final product introduction decision.

## 7. AI Use and Service Differentiation

### 7-1. AI Use Direction

The LLM interprets the user's sourcing goal and complex requirements, and connects the analysis results and related document evidence that the request needs.

RAG searches sourcing-related market materials and documents to support evidence-based AI answers.

Quantitative analysis and sourcing recommendation grades are provided from the team's own data analysis results, and AI explains and integrates those results and their evidence.

### 7-2. Product Search vs. AI Sourcing

| Aspect | General product search | AI sourcing |
| --- | --- | --- |
| User input | Predefined search and filter conditions | Sourcing goals and requirements in natural language |
| Analysis method | Data lookup by selected conditions | Analysis and evidence search fitted to the user's goal |
| Output | List of items that meet the conditions | Sourcing candidates, recommendation grades, decision evidence, and items to review further |

The core value of AI sourcing is handling complex sourcing requests that are hard to express with structured filters alone.

### 7-3. Differentiation Direction

- **MD expertise:** AI support that reflects the work goals and sourcing context of online commerce MDs
- **User-specific analysis:** Analysis criteria and evidence suited to the user's sourcing goal
- **Own data mart:** Consistent market information based on data and analysis results the team builds itself
- **AI work automation:** Support for the research, analysis, and proposal writing needed for product sourcing

### 7-4. Benchmarking

| Service | Main reference area |
| --- | --- |
| 셀파트너 (Sellpartner) | AI-based product sourcing and work automation |
| 아이템스카우트 (Itemscout) | Data-based product discovery and analysis |
| 판다랭크 (Pandarank) | Product and market analysis |
| 블랙키위 (Blackkiwi) | Trend analysis and information visualization |

The service refers to the main features of existing commerce analysis and product sourcing services, but aims to be specialized for the sourcing workflow of online commerce MDs who review direct-purchase products.

The differentiation direction is a planning hypothesis and does not guarantee better performance than existing services.

## 8. Expected Effects and Validation Scope

### 8-1. Expected Effects

- Reduced burden of repetitive market research and analysis
- Reduced time cost of product sourcing
- Support for data-driven sourcing decisions
- Better understanding of decision evidence and market risks by item
- More efficient organization and sharing of sourcing review results

### 8-2. Validation Scope

The project validates data quality, accuracy of analysis results, validity of the sourcing recommendation grade calculation, result quality of the LLM and RAG, and service usability.

It compares the processing and results of general LLM use with those of the AI sourcing feature to confirm the role and value of AI in the service.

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

Detailed roles and scope of work follow TEAM_ROLES v0.8.

### 9-2. Key Schedule

| Date | Milestone |
| --- | --- |
| 2026-11-24 | Project kickoff |
| 2026-12-01 | Proposal presentation |
| 2026-12-18 | First presentation and demo of key features [Proposed] |
| 2027-01-07 | Final project deadline |
| 2027-01-08 | Project competition |

The scope of the actual data and AI feature demo at the first presentation will be decided based on implementation progress.

Detailed development schedules and completion criteria by feature are managed in the MVP and project schedule documents.

## 10. Remaining Key Decisions [Open]

| Area | Main items to review |
| --- | --- |
| Service scope | Adoption of additional features and final MVP scope |
| AI sourcing | How the briefing, product search, and AI questions connect |
| Briefing | Final indicators provided and how keywords are selected |
| Sourcing report and proposal | Main information provided and how users use it |
| Presentation and demo | Demo scope for the first presentation and confirmation of the internal presentation schedule |

Detailed feature requirements, analysis criteria, AI implementation methods, and the decision history of open items are managed in the related context documents.

---

### References

- PTS v1.0
- TEAM_ROLES v0.8
- Representative items and market data source decision (D-005)
- Proposal v4.4 and v4.5
- Minutes of the 2026-12-02 meeting on AI sourcing and the sourcing briefing
- [Detail migration table](proposal_v5.0_context_mapping_ko.md)
