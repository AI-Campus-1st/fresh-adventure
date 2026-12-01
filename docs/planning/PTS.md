# fresh-adventure — PTS Definition (Problem · Target · Solution)

| Item | Value |
| --- | --- |
| Document | PTS.md |
| Status | **APPROVED** |
| Version | 1.0 (approved baseline) |
| Date | 2026-12-01 |
| Approved by | Project lead |
| Approval date | 2026-12-01 |
| Document owner | 김한승 |
| Supersedes | PTS v0.2 (Golden Time Discovery, approved 2026-11-26) — `SUPERSEDED` 2026-12-01, retained in Git history |
| Source | Proposal v4.1 (`docs/proposal/proposal_v4.1.md`, proposed); document owner's eight years of firsthand commerce and merchandising experience; team review of benchmark services' public materials; PTS v0.2; approved draft `docs/planning/PTS_v0.3.md` (retained as the review record) |
| Scope | Strategic problem, target, solution, core value, scope boundaries, validation scope, and fallback principles. Detailed features, grading formulas, database schemas, API contracts, technical architecture, team assignments, and unverified data sources are out of scope. |

> This approved document is the product strategy baseline and the source of truth for Market & Competitor Research, DATA_FEASIBILITY, MVP, and PRD. It supersedes PTS v0.2 (Golden Time Discovery). Where a proposal or earlier planning document differs from this document, this document takes precedence.
>
> **Approval establishes product direction and validation scope.** It does not claim validated user problems, data feasibility, analytical performance, or business outcomes.
>
> **Reading convention.** Sections marked **[Strategic decision]** are approved strategic decisions. Content marked **[Proposed implementation direction — non-binding]** illustrates intent only and is decided in DATA_FEASIBILITY, MVP, PRD, or technical design documents.

---

## 1. Project Identity [Strategic decision]

| Item | Value |
| --- | --- |
| Project name | fresh-adventure |
| Product name | fresh-adventure |
| Team name | 땅굴탐험대 |
| Domain | Commerce Intelligence |
| Concept | AI-powered Product Sourcing & Workflow Automation |
| Core value | Intelligent Sourcing |
| Project type | Data-driven AI Decision Support Service |
| Initial category scope | Food-related categories (fresh and processed) prioritized for feasibility assessment; final MVP category decided after DATA_FEASIBILITY (Section 11) |
| Tagline | *Undecided* |

### Product Definition

fresh-adventure is a data-driven AI decision support service for commerce MDs who source and introduce new products. It automates repetitive sourcing research and analytical workflows, presents candidates with reproducible Sourcing Grades and transparent supporting evidence, and lets MDs calculate revenue, margin, and break-even figures from their own assumptions. Human users retain final decision authority.

Golden Time Discovery is not a core value of this revision.

---

## 2. Problem Basis and Evidence Classification

### 2.1 Basis of the Problem Definition

The problem definition is based on the document owner's **eight years of firsthand experience in commerce and merchandising**, including sourcing, initial purchase decisions, and accountability for sales outcomes. It is treated as **practitioner evidence**: the accepted basis for product direction, not an externally validated industry finding.

### 2.2 Benchmark Precedent

Commerce decision-support services such as **SellPartner, PandaRank, BlackKiwi, and ItemScout** provide data and analysis to support seller and MD decisions **without guaranteeing business outcomes**. Based on the team's review of their public materials, those materials do not establish whether additional external validation of user pain points or business outcomes was conducted. (This is the team's reading of public materials, not an audit of those services.)

fresh-adventure adopts the same standard: it is a **decision-support tool** and does not claim or guarantee business outcomes.

### 2.3 Evidence Classes

| Class | Meaning | Status in this project |
| --- | --- | --- |
| **Practitioner evidence** | Problem definition grounded in firsthand commerce and merchandising experience | Accepted as the basis for direction (2.1) |
| **Benchmark precedent** | How comparable decision-support services position their value | Team review of public materials (2.2) |
| **Expected benefit** | Outcome the service is designed to support (e.g., less manual research) | **Not measured and not claimed** |
| **Available analytical evidence** | What permitted external data can show | Determined in DATA_FEASIBILITY |
| **Validated product capability** | Capability proven by predefined technical tests or user testing | *None yet* (Section 16) |

### 2.4 Validation Scope [Strategic decision]

- **Out of scope:** external validation of the identified pain points, and measurement of actual business outcomes — including **time savings, revenue growth, and inventory reduction**.
- **In scope:** building a **reliable and useful** service, verified through the **technical validation and user testing required by the official project guide** (Section 16).

---

## 3. Background (practitioner evidence)

### 3.1 The Commerce MD Role

Depending on the organization, a commerce MD may be responsible for market research, new product sourcing, supplier discovery and communication, initial purchase order requests, and sales and inventory performance management. Purchase execution may be handled by a purchasing function, but the MD often remains **accountable for product selection and its sales outcome**.

### 3.2 Sourcing Decisions and Risk

Introducing a new product commits inventory, capital, and operational effort before demand is known. In **direct-purchase** businesses, where the retailer owns the inventory, weakly supported introduction decisions can contribute to unsold inventory, markdowns, and financial loss. fresh-adventure does not measure these outcomes (2.4).

---

## 4. Root Cause Structure

```text
CONTEXT (practitioner evidence)
  • MDs combine research, selection, and sales accountability
  • Market information is spread across many sources and formats
            │
            ▼
CORE USER PROBLEMS (practitioner-defined; external validation out of scope)
  • Repetitive, time-consuming sourcing research
  • Fragmented market information
  • Limited analytical capacity
  • Introduction decisions made with weak or undocumented evidence
  • No quick way to check margin and break-even before an initial order
            │
            ▼
POTENTIAL CONSEQUENCES (not measured by fresh-adventure)
  • Fewer candidates investigated per sourcing cycle
  • Inventory and financial risk, especially in direct-purchase businesses
            │
            ▼
SOLUTION DIRECTION (fresh-adventure)
  • Product Intelligence: quantitative market analysis, Sourcing Grades, introduction simulation
  • AI Sourcing Assistant: automated research workflow and evidence-based reports
```

fresh-adventure intervenes at the **core user problem** layer.

---

## 5. Problem [Strategic decision]

### 5.1 Problem Statement

MDs responsible for new product sourcing at small and medium-sized online commerce businesses repeatedly evaluate candidate products while remaining accountable for their outcomes. Relevant market information is fragmented across sources, collecting and comparing it is manual and time-consuming, and many MDs lack dedicated analytical support. Before an initial order, they also lack a quick, consistent way to check margin and break-even under their own assumptions.

As a result, MDs may make product introduction decisions under uncertainty with limited, inconsistent, or poorly documented evidence.

This problem definition is grounded in **practitioner evidence** (2.1). fresh-adventure does not claim to reduce inventory losses, increase sales, or save a measured amount of time.

### 5.2 Why the Problem Recurs

Sourcing is a recurring activity in commerce merchandising (seasonal assortment planning and continuous candidate review), based on practitioner experience.

### 5.3 Evidence Status

| Element | Basis | External validation |
| --- | --- | --- |
| MD role scope and accountability | Practitioner evidence | Out of scope |
| Sourcing research is repetitive and time-consuming | Practitioner evidence | Out of scope |
| Market information is fragmented | Practitioner evidence; partially observable during DATA_FEASIBILITY | Out of scope |
| Limited analytical capacity among target MDs | Practitioner evidence | Out of scope |
| Weakly supported decisions contribute to inventory risk | Practitioner evidence | Out of scope (not measurable with external data) |

---

## 6. Target [Strategic decision]

### 6.1 Primary Target

**MDs responsible for new product sourcing and introduction at small and medium-sized online commerce businesses**, with priority on MDs involved in **direct-purchase** introduction decisions.

### 6.2 Secondary Targets

| Segment | Relevance |
| --- | --- |
| Independent online sellers | Evaluate new products with even less analytical support |
| Product planners | Participate in candidate evaluation |
| Business operators evaluating new products | Owner-level introduction decisions in small businesses |

Secondary targets may use the product but do not drive scope decisions.

### 6.3 Out of Scope

| Segment | Reason |
| --- | --- |
| Large retailers with in-house analytics and internal sales data | Likely to have richer evidence than independent external data provides |
| Purchasing staff executing orders only | fresh-adventure supports evaluation, not order execution |

### 6.4 Rationale (practitioner evidence)

- MDs without analytical support rely on manual research and experience; consolidated, attributed evidence adds the most value for them.
- Direct-purchase MDs bear inventory risk and have the strongest incentive for well-supported introduction decisions.

---

## 7. Solution [Strategic decision]

### 7.1 Solution Statement

fresh-adventure is a data-driven AI service that **automates repetitive sourcing research and analytical workflows**, provides **evidence-based sourcing prioritization**, and supports **assumption-based margin and break-even calculation**, to support human product introduction decisions.

### 7.2 Integrated Capabilities

fresh-adventure is **one integrated product**. The AI Sourcing Assistant is the primary way users execute sourcing research; Product Intelligence is the analytical foundation it relies on. It is not a conventional dashboard with an optional chatbot.

| Capability | Role | Scope (conceptual) |
| --- | --- | --- |
| **Product Intelligence** | Authoritative analytical engine | Market size and growth, market price trends and volatility, consumer interest and seasonality; product exploration and comparison; Sourcing Grades with supporting evidence |
| **Introduction Simulation** (part of Product Intelligence) | Deterministic what-if calculation | Revenue, margin rate, break-even quantity, and reference initial-order amount **from MD-entered assumptions** (selling price, purchase cost, expected quantity, fixed cost) |
| **AI Sourcing Assistant** | Workflow automation and evidence integration | Natural-language requests; data retrieval; execution of approved analytical tools; relevant document retrieval; evidence integration; sourcing report generation |

Expanding these into additional independent product modules requires approval.

### 7.3 Workflow Automation Boundaries

| In scope | Out of scope |
| --- | --- |
| Market research and product/category discovery | Supplier communication and negotiation |
| Information retrieval and analytical processing | Purchase orders |
| Product comparison | Inventory optimization |
| Evidence retrieval and integration | Advertising execution |
| Sourcing report generation | Sales, demand, or cost **forecasting** |
| Margin and break-even **calculation from MD-entered assumptions** | Optimal purchase quantity |
| | Final product introduction decisions |

**Human users retain final decision authority.**

### 7.4 Division of Responsibility

```text
Permitted data ──► Product Intelligence ──► Analytical results + Sourcing Grades + evidence
MD assumptions ──► Introduction Simulation ──► Assumption-based calculations (separate from grades)
                        ▲                                   │
                        │ executes approved tools           │
User request ──► AI Sourcing Assistant ◄────────────────────┘
                        ▲
Permitted documents ────┘
                        │
                        ▼
        Evidence-based sourcing report with source attribution
                        │
                        ▼
              MD decides (human decision)
```

- Product Intelligence is **authoritative** for all numerical calculations and Sourcing Grades.
- The AI Sourcing Assistant retrieves, interprets, and integrates verified results and permitted documents. It **does not invent, independently calculate, or modify** authoritative numbers or grades, and it **does not create simulation inputs** on the user's behalf.
- Every statement in a report must be traceable to an analytical result, a permitted source, or an MD-entered assumption. When evidence is insufficient, the assistant says so instead of inferring.
- Simulation results **never affect** Sourcing Grades.

---

## 8. Sourcing Grade [Strategic decision]

### 8.1 Definition

The **Sourcing Grade** represents a **relative sourcing research and review priority** for a candidate, based on available external market indicators and relative to other candidates evaluated under the same data conditions.

It does **not** represent actual sales probability, expected profitability, guaranteed product success, optimal purchase quantity, or a definitive business feasibility assessment.

### 8.2 Initial Presentation Scheme

| Grade | Meaning |
| --- | --- |
| S | Highest research and review priority |
| A | High priority |
| B | Standard priority |
| C | Cautious review required |
| D | Low priority |
| N/A | Insufficient evidence; no grade issued |

This is the **initial proposed presentation scheme**. The number of levels, indicators, normalization methods, weights, and thresholds are defined in an approved analytical specification after DATA_FEASIBILITY.

### 8.3 Grade Governance

1. Grades are generated by **quantitative and reproducible** analytical logic.
2. Grades use only **available, permitted, and comparable** data.
3. Every grade is accompanied by **supporting evidence** (contributing indicators, values, sources, data period).
4. When evidence is insufficient, the grade is **N/A**; missing inputs are not silently imputed.
5. The LLM **must not invent, independently calculate, or modify** grades.
6. Grades are interpreted only relative to the evaluated candidate set and data period.
7. Introduction Simulation results are **not inputs** to grades.

### 8.4 What Is Verified

| Concept | Meaning | Established by |
| --- | --- | --- |
| **Calculation correctness** | The grade is computed exactly as specified | Unit tests, reproducibility checks (V2, V3) |
| **Grade consistency** | The grade behaves stably under reasonable variations | Sensitivity and consistency analysis (V4) |
| **Usefulness to users** | Users can understand and use grades and evidence in sourcing tasks | User testing (PV1) |
| **Business validity** | The grade improves real business outcomes | **Not claimed; external validation out of scope (2.4)** |

Like the benchmark services (2.2), fresh-adventure presents grades as **decision support**, not as validated predictors of business results.

---

## 9. AI Strategy [Strategic decision on principles; techniques non-binding]

### 9.1 Principles

- AI-assisted sourcing research is a **core product capability**, not an add-on.
- The analytical engine is authoritative for numbers and grades; the AI layer retrieves, interprets, and integrates.
- AI outputs are grounded in verified analytical results, permitted documents, and MD-entered assumptions, with source attribution and explicit insufficient-evidence handling.
- Simulation calculations run only through an approved calculation function; the AI explains results as "calculations under the MD's assumptions".
- Model providers, vector databases, orchestration frameworks, and architecture are **not finalized** here.

### 9.2 Techniques to Evaluate [Proposed implementation direction — non-binding]

| Technique | Intended role |
| --- | --- |
| LLM-based intent understanding | Translate natural-language requests into structured tasks |
| Structured tool execution (Tool Calling) | Invoke approved analytical and calculation functions |
| SQL and Python-based retrieval | Retrieve and process data through controlled interfaces |
| RAG with embedding-based retrieval | Retrieve relevant permitted documents |
| Evidence-grounded report generation | Integrate results and documents into attributed reports |

---

## 10. Core Value Proposition

| Value | Type | How it is substantiated |
| --- | --- | --- |
| Intelligent Sourcing — evidence-based candidate prioritization | Primary product value | Technical validation (V2–V5) and user testing (PV1) |
| Automated sourcing research workflow | Primary product value | End-to-end task completion (V8) and user testing (PV1) |
| Transparent, attributed evidence | Primary product value | Evidence traceability (V5), LLM correctness and grounding (V6, V7) |
| Assumption-based margin and break-even calculation | Primary product value | Calculation correctness (V2, V3) and user testing (PV1) |
| Reduced research workload, revenue growth, inventory reduction | **Not claimed** | Out of scope (2.4) |

---

## 11. Category and Data Feasibility [Strategic decision on approach]

### 11.1 Initial Feasibility Priority

Food-related categories (fresh and processed) are assessed first. The MVP category scope and evaluation unit are finalized in DATA_FEASIBILITY.md.

### 11.2 Data Source Principles

- Previously verified sources (proposal v3.4 §5) are reused **only where relevant** to the sourcing objective.
- No dependency on unavailable enterprise data, real sales data, or unverified external APIs.
- **NAVER Search API data is not assumed to be storable, processable, redistributable, or usable for AI.** NAVER DataLab follows the terms review in proposal v3.4 §5-7.
- Provider-specific restrictions are verified before any source is approved (DA3); RAG documents require usage rights (DA4).
- Market price data (e.g., KAMIS) may be shown as **reference values** next to simulation inputs, but is never auto-filled and is always labeled "market price ≠ purchase cost".

### 11.3 Feasibility Criteria (assessed in DATA_FEASIBILITY.md)

Candidate categories, evaluation units, data availability, granularity, comparability, source coverage (including processed and frozen items for price data), legal usage conditions, and analytical suitability.

---

## 12. Scope and Limitations [Strategic decision]

### 12.1 Out of Scope

- Sales, demand, or cost forecasting; optimal purchase quantity
- Supplier communication, negotiation, or purchase orders
- Inventory optimization; advertising execution
- Final product introduction decisions
- External validation of user pain points
- Measurement or guarantee of business outcomes (time savings, revenue growth, inventory reduction)

Corporate partnerships, private enterprise data, and real sales data are **not required** for the product or for project completion.

### 12.2 Interpretation Limits

- Search and shopping interest are relative indices, not sales, purchases, conversion, or market share.
- Market-level prices are not a retailer's procurement cost or margin.
- Single-platform data may not represent the whole market.
- Grades are relative to the evaluated candidate set and period.
- Introduction Simulation results depend entirely on MD-entered assumptions and are not forecasts or recommendations.

---

## 13. PTS Alignment

| Link | Assessment | Remaining gap |
| --- | --- | --- |
| Problem ↔ Target | Strong (practitioner evidence) — sourcing accountability and research burden fall on the target MD | External validation out of scope by decision |
| Target ↔ Solution | Strong (practitioner evidence) — automated, attributed research suits MDs without analytical support | Usefulness checked through user testing (PV1) |
| Problem ↔ Solution | **Conditional** — depends on independent data that describes candidates comparably | DA1–DA4 |

---

## 14. Positioning and Alternative Direction

### 14.1 Positioning against Benchmarks

| Benchmark pattern (SellPartner, PandaRank, BlackKiwi, ItemScout) | fresh-adventure |
| --- | --- |
| Keyword, product, and market data presented for the user to interpret | Natural-language request → automated research workflow |
| Separate screens per indicator | Market, consumer, price, and document evidence integrated per candidate |
| Scores or rankings with limited explanation | Every grade shows indicators, sources, periods, limitations, and missing evidence; N/A when evidence is insufficient |
| Decision support without outcome guarantees | Same standard: decision support without outcome guarantees |

Detailed feature comparison is documented in COMPETITOR_ANALYSIS (owner: 이선진) and uses only verified information.

### 14.2 Alternative Direction Comparison

| Option | Description | Strengths | Weaknesses | Recommendation |
| --- | --- | --- | --- | --- |
| A. Golden Time (PTS v0.2) | Timing-centered fresh food marketing intelligence | Data sources call-tested | MD's core sourcing decision is secondary | Superseded 2026-12-01 |
| **B. Intelligent Sourcing (this document)** | AI-automated sourcing research with Sourcing Grades and assumption-based simulation | Grounded in eight years of practitioner experience; AI has a core role; reuses relevant verified data | Data feasibility for new objective unconfirmed; planning documents must be revised | **Selected (approved 2026-12-01)** |

---

## 15. Assumptions and Feasibility Dependencies

| ID | Assumption | Basis | Treatment |
| --- | --- | --- | --- |
| A1 | Target MDs spend significant, repetitive effort on sourcing research | Practitioner evidence | Accepted; external validation out of scope |
| A2 | Prioritization relies mainly on experience and ad hoc research | Practitioner evidence | Accepted; external validation out of scope |
| A3 | Independent data can describe food candidates comparably at a useful unit | None for the new objective | DA1, DA2 |
| A4 | Usage terms permit required storage, processing, and AI use | Reviewed for some previous sources | DA3 |
| A5 | Rights exist for the intended RAG documents | None | DA4 |
| A6 | AI-generated reports are factually correct and grounded | None | V6, V7 |
| A7 | Users can complete sourcing research tasks end to end | None | V8, PV1 |
| A8 | Participants can be recruited for user testing | Team network | PV1 (proxy users allowed, limitations stated) |

---

## 16. Validation Strategy [Strategic decision]

Validation follows the **technical validation and user testing required by the official project guide**. Evaluation sets, metrics, and acceptance criteria are **defined before testing**, and results are reported as observed, including negative results.

### 16.1 Technical Validation (mandatory)

| ID | Validation | Principle |
| --- | --- | --- |
| V1 | Data quality and source traceability | Schema, completeness, and freshness checks; every value traceable to source and collection date |
| V2 | Calculation correctness | Grades, indicators, and simulation formulas match the approved specification (tests on known inputs) |
| V3 | Reproducibility | Same inputs and parameters produce the same outputs |
| V4 | Grade sensitivity and consistency | Report grade changes under reasonable parameter and data variations |
| V5 | Evidence traceability | Every grade and report statement links to its evidence or to an MD-entered assumption |
| V6 | LLM factual correctness | Numbers and facts in AI outputs match analytical results and sources |
| V7 | Retrieval relevance and grounding | Retrieved documents are relevant; answers are attributed; insufficient evidence is declared |
| V8 | End-to-end task completion | Predefined sourcing tasks complete from request to attributed report |

### 16.2 User Testing (mandatory)

| ID | Evaluation | Principle |
| --- | --- | --- |
| PV1 | User testing on realistic sourcing tasks | Task success, usability issues, and perceived usefulness are recorded; feedback is incorporated and the changes are documented. Proxy users (similar roles) are allowed with limitations stated |

### 16.3 Optional (when time allows)

| ID | Evaluation | Note |
| --- | --- | --- |
| V9 | Descriptive comparison of grade-based ordering with simple baselines | Analytical check only; **not** evidence of business outcomes. Circular validation prohibited |
| S1 | Practitioner review of grades, evidence, and reports | Qualitative feedback |

### 16.4 Out of Scope

| Item | Reason |
| --- | --- |
| Discovery interviews to validate pain points (former B1–B3) | Problem definition rests on practitioner evidence (2.1, 2.4) |
| Workflow time comparison (former S2) | Time savings are not claimed or measured |
| Revenue, sales, or inventory outcome measurement | Not measurable with external data; not claimed |

### 16.5 Data Feasibility Requirements

| ID | Requirement |
| --- | --- |
| DA1 | Independent sources usable without partnerships |
| DA2 | Coverage, granularity, history, and comparability per candidate category and evaluation unit |
| DA3 | Provider terms for collection, storage, processing, redistribution, and AI use |
| DA4 | Usage rights for RAG documents |

---

## 17. Fallback and No-Go Criteria [Strategic decision]

Thresholds are agreed before testing. A failed test triggers simplification, claim restriction, or solution review; it does not automatically invalidate the product.

| Condition | Response |
| --- | --- |
| DA1–DA2 fail for all food categories | Assess other categories; if none is feasible in schedule, **No-Go** for Sourcing Grades and solution review |
| DA3 prohibits storage or AI use for a source | Exclude the source from affected functions; use permitted derived indicators only |
| V4: grades are unstable | Reduce grade levels or present indicator comparisons without grades |
| Data supports fewer meaningful distinctions | Reduce the number of grade levels |
| V6–V7 fail | Restrict the assistant to retrieval with citations; remove failing report components |
| V8 fails | Narrow automated workflows to tasks that pass |
| PV1 reveals usability or usefulness problems | Revise screens and workflows; narrow scope to features users can complete |
| Grade or simulation misread as forecast or recommendation | Strengthen wording; always show evidence, assumptions, and N/A |

---

## 18. Project Constraints

| Constraint | Basis |
| --- | --- |
| Independent data only; no mandatory partnerships, enterprise data, or real sales data | Section 12.1 |
| Technical validation and user testing | Official project guide |
| Reproducible pipeline with raw and processed data separation | Capstone guide (to be confirmed against the official text) |
| Data analysis integrated with AI, including RAG evaluation and source attribution | Capstone guide (to be confirmed) |
| Docker and AWS EC2 deployment | Capstone guide (to be confirmed) |
| GitHub Issue and PR-based collaboration | `docs/conventions.md` |
| Meaningful analytical and implementation contribution from all four members | Team agreement; assignments in TEAM_ROLES |
| Claude Code as the AI coding tool; AGENTS.md as a minimal compatibility document | RULES.md, D-001 |
| Schedule: 2026-11-24 to 2027-01-07; final competition 2027-01-08 | Project schedule |

---

## 19. Decisions, Approval, and Change Control

### 19.1 Approved Strategic Decisions

Decisions D1–D12 were approved by the project lead on 2026-12-01 as the product strategy baseline. They define direction and validation scope; they are not validated findings.

| ID | Decision | Section | Replaces (v0.2) |
| --- | --- | --- | --- |
| D1 | Product identity (domain, concept, core value, project type) | 1 | Core value Golden Time Discovery |
| D2 | Problem basis: practitioner evidence and benchmark precedent | 2.1–2.3 | — |
| D3 | Validation scope: external validation of pain points and business outcomes out of scope | 2.4, 16 | D6 (in part) |
| D4 | Problem definition | 5 | Problem |
| D5 | Primary target with direct-purchase priority; secondary targets | 6 | D1 |
| D6 | Integrated capabilities, including assumption-based Introduction Simulation, and automation boundaries | 7 | D2, D3 |
| D7 | Sourcing Grade definition, scheme, and governance | 8 | D4, D5 |
| D8 | AI strategy principles | 9.1 | — |
| D9 | Category and data feasibility approach | 11 | — |
| D10 | Scope exclusions and interpretation limits | 12 | — |
| D11 | Validation strategy (technical validation + user testing) | 16 | D6 |
| D12 | Fallback and No-Go criteria | 17 | D7 |

### 19.2 Deferred Decisions

| Item | Decided in |
| --- | --- |
| MVP category scope and evaluation unit | DATA_FEASIBILITY |
| Approved data sources and RAG corpus | DATA_FEASIBILITY |
| Grade levels, indicators, normalization, weights, thresholds; simulation formulas | Analytical specification |
| AI techniques, model provider, vector database, orchestration | TECHSTACK / ARCHITECTURE |
| Features, screens, workflows (see proposal v4.1) | MVP / PRD |
| Treatment of proposal v3.4 profitability analyses (BA01–BA04) | Proposal / PRD |
| Team assignments | TEAM_ROLES revision |
| Tagline | Branding decision |

### 19.3 Approval Record

| Approver | Scope | Decision | Date |
| --- | --- | --- | --- |
| Project lead | PTS v1.0 (content of v0.3), decisions D1–D12 | Approved | 2026-12-01 |
| Project lead | PTS v0.2, decisions D1–D7 | Approved; superseded 2026-12-01 | 2026-11-26 |

Individual approvals by other team members are not recorded in this document.

### 19.4 Baseline and Change Control

This approved PTS (v1.0) is the baseline for Market & Competitor Research, DATA_FEASIBILITY, MVP, and PRD. PTS v0.2 is `SUPERSEDED` and retained in Git history; the change is recorded as D-003 in [DECISION_LOG](../DECISION_LOG.md).

Documents written against PTS v0.2 (for example TEAM_ROLES v0.6 analytical assignments and RULES.md references to Golden Time) are revised separately through their own approval process.

Any material change to this PTS (problem, target, solution, value areas, terminology, validation scope, or No-Go conditions) must be documented, justified, and explicitly approved. Approved changes are recorded as a new version in the change log (Section 20).

---

## 20. Change Log

| Version | Date | Status at Revision | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-11-26 | PROPOSED | Initial PTS (perishability-centered, Golden Time) |
| 0.2 | 2026-11-26 | APPROVED | Golden Time baseline; decisions D1–D7 |
| 0.3 (draft, rev. 1–2) | 2026-11-30 | DRAFT | Strategic revision to Commerce Intelligence and Intelligent Sourcing; integrated Product Intelligence and AI Sourcing Assistant; Sourcing Grade governance; validation and fallback criteria |
| 0.3 (draft, rev. 3) | 2026-11-30 | DRAFT | Aligned with proposal v4.0: Introduction Simulation (assumption-based margin and break-even) and market price analysis added to Product Intelligence; problem basis defined as eight years of practitioner experience with benchmark precedent (SellPartner, PandaRank, BlackKiwi, ItemScout); external validation of pain points and business outcomes (time savings, revenue, inventory) moved out of scope; validation reduced to technical validation (V1–V8) and user testing (PV1) per the official guide, with V9 and S1 optional; fallback for PV1 changed from No-Go to revision |
| 0.3 | 2026-11-30 | DRAFT | Saved as PTS v0.3 (`PTS_v0.3.md`); references updated to proposal v4.1, which applies this validation scope |
| 1.0 (approved) | 2026-12-01 | APPROVED | Approved by the project lead as the product strategy baseline; decisions D1–D12 accepted; replaces PTS v0.2 in `PTS.md` (v0.2 marked SUPERSEDED). No change to strategy content from v0.3. Approval does not constitute empirical validation. |
