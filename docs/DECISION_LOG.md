# fresh-adventure — Decision Log

| Field | Value |
| --- | --- |
| Document | DECISION_LOG.md |
| Version | 0.12 |
| Status | **APPROVED** |
| Last Updated | 2026-12-29 |
| Approved by | Project lead (김한승) |
| Approval Date | 2026-12-07 |
| Document Owner | 김한승 |
| Project | fresh-adventure |
| Team | 땅굴탐험대 |
| Scope | Project-wide product, analytical, technical, and governance decisions |

## 1. Purpose

This log records significant project decisions, their rationale, impact, and approval status.

- Each decision has a unique, permanent ID (`D-001`, `D-002`, ...). IDs are never reused.
- Decisions are not deleted. A replaced decision is marked `SUPERSEDED` and references its successor.
- Status values follow RULES.md: `DRAFT`, `PROPOSED`, `APPROVED`, `SUPERSEDED`.
- Detailed architecture decisions may be documented as ADRs in [`docs/adr/`](adr/) and referenced here.
- A decision becomes effective only after approval under the approved team governance structure ([TEAM_ROLES.md](planning/TEAM_ROLES.md)).

## 2. Decision Index

| ID | Title | Date | Status | Related Documents |
| --- | --- | --- | --- | --- |
| D-001 | AI Coding Tools and Agent Context Architecture | 2026-11-27 | APPROVED (2026-12-03) | [RULES.md](../RULES.md) §8, TEAM_ROLES.md v0.6 §6, §14 |
| D-002 | Repository and Documentation Architecture | 2026-11-27 | APPROVED (2026-12-03) | [RULES.md](../RULES.md) §7, §9, §11, TEAM_ROLES.md v0.6 §5.2, §6 |
| D-003 | Product Strategy Revision — PTS v1.0 (Intelligent Sourcing) | 2026-12-01 | APPROVED | [PTS.md](planning/PTS.md) v1.0, [proposal v4.1](proposal/proposal_v4.1.md) |
| D-004 | Team Roles Revision — TEAM_ROLES v0.8 | 2026-12-02 | APPROVED | [TEAM_ROLES.md](planning/TEAM_ROLES.md) v0.8, [PTS.md](planning/PTS.md) v1.0 |
| D-005 | Representative Items and Market Data Sources | 2026-12-02 | APPROVED (team decision) | [대표품목_16개_확정안](analytics/대표품목_16개_확정안.md), [PTS.md](planning/PTS.md) §11, TEAM_ROLES §8.2 |
| D-006 | Proposal v5.2 Approval and Detail Reference Status | 2026-12-03 | APPROVED | [proposal v5.2](proposal/proposal_v5.2.md), [proposal v4.5](proposal/proposal_v4.5.md), [PTS.md](planning/PTS.md) v1.0 |
| D-007 | Repository Ownership and Risk-Based Merge Approval | 2026-12-07 | APPROVED (2026-12-07) | [conventions.md](conventions.md) v0.4 §3, [TEAM_ROLES.md](planning/TEAM_ROLES.md) v0.10 §6, [RULES.md](../RULES.md) §4, §10, §11.3 |
| D-008 | Technical Document Placement by Repository | 2026-12-07 | APPROVED (2026-12-07) | D-002 (partial amendment), [TEAM_ROLES.md](planning/TEAM_ROLES.md) v0.10 §6, [RULES.md](../RULES.md) §7, §11 |
| D-009 | Role and Approval Wording — No Project Lead Role | 2026-12-10 | PROPOSED (team agreement in issue #104) | [RULES.md](../RULES.md) v0.8 §3, [conventions.md](conventions.md) v0.5 §3-5, [TEAM_ROLES.md](planning/TEAM_ROLES.md) v0.11 §2.1 |
| D-010 | LLM Provider — OpenAI API | 2026-12-10 | PROPOSED (team agreement in PR #121) | [TECHSTACK.md](architecture/TECHSTACK.md) v0.7 §3, §4.6, §6; D-001; AI_CONTEXT (`fresh-adventure-be/docs/AI_CONTEXT.md`) |
| D-011 | Quote Request E-mail within PTS §7.3 | 2026-12-29 | PROPOSED (team agreement in issue #195) | [PTS.md](planning/PTS.md) §7.3, §11.2; DATA_SPEC (`fresh-adventure-data/docs/DATA_SPEC.md`) §4.7 |

## 3. Decisions

### D-001 — AI Coding Tools and Agent Context Architecture

| Field | Value |
| --- | --- |
| Date | 2026-11-27 |
| Status | APPROVED |
| Proposed by | 김한승 |
| Approved by | Project lead (김한승) |
| Approval Date | 2026-12-03 |

#### Decision

- Claude Code is the designated AI-assisted development tool for fresh-adventure.
- Codex and other AI coding tools are not currently used. Introducing another AI coding tool requires an approved decision.
- Each repository maintains `CLAUDE.md` as its authoritative AI execution protocol.
- `AGENTS.md` is retained as a minimal compatibility document and does not authorize the use of additional AI coding tools.

#### Rationale

- Align the context architecture with the team's actual development workflow.
- Reduce duplicated instructions and maintenance overhead.
- Preserve future agent compatibility.
- Maintain consistent security and authorization safeguards.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Use Claude Code and Codex in parallel | Not adopted — requires maintaining two full instruction sets and increases the risk of conflicting agent behavior. |
| Remove `AGENTS.md` entirely | Not adopted — a minimal compatibility file preserves future agent compatibility at negligible maintenance cost. |

#### Impact

- Upon approval, this decision supersedes earlier AI coding tool assumptions concerning Codex in TEAM_ROLES v0.6.
- Workload estimates in TEAM_ROLES v0.6 assumed both tools. They are not invalidated by this decision, as AI productivity assumptions were not validated at approval.
- TEAM_ROLES v0.6 §6 states that `docs/SHARED_CONTEXT.md` is referenced by the local `AGENTS.md`. Under this decision, it is referenced by `CLAUDE.md`.
- All unrelated team responsibilities and approved decisions remain unchanged.

#### Follow-up

- [x] Migrate valid existing instructions from `AGENTS.md` into `CLAUDE.md` in all four repositories.
- [x] Reduce `AGENTS.md` to essential compatibility instructions.
- [x] Eliminate circular references between `CLAUDE.md` and `AGENTS.md`.
- [x] Reflect this decision in the next approved revision of TEAM_ROLES.md (v0.8 §6).


### D-002 — Repository and Documentation Architecture

| Field | Value |
| --- | --- |
| Date | 2026-11-27 |
| Status | APPROVED |
| Proposed by | 김한승 |
| Accepted for implementation | 김한승 (document owner), 2026-11-27 |
| Approved by | Project lead (김한승) |
| Approval Date | 2026-12-03 |

#### Decision

- Preserve the four independent sibling repositories. No submodules, monorepo, or parent repository.
- Place `RULES.md` at the main repository root, next to `README.md` and `CLAUDE.md`.
- Place cross-cutting governance documents at the `docs/` root: `conventions.md`, `DECISION_LOG.md`, and a security guide when established.
- Keep the existing domain folders in `docs/`. Do not create `docs/requirements/` or `docs/archive/`; `docs/planning/` already covers requirements, and `docs/proposal/` and Git history cover archival.
- Follow the document consolidations approved in TEAM_ROLES v0.6 §5.2 (FUNCTIONS and BUSINESS_METRICS in PRD, DATA_DICTIONARY in DATA_SPEC, VALIDATION in ANALYTICS).
- Create documents only when their phase begins. Do not create empty placeholder documents.
- Keep the existing code skeletons (`fresh-adventure-data/src/fresh_adventure_data/`, `fresh-adventure-be/app/`, `fresh-adventure-fe/src/`) as provisional until TECHSTACK is approved.
- Restrict Claude Code access to secret-bearing files with a committed `.claude/settings.json` in each repository.
- Create `docs/SHARED_CONTEXT.md` in the Data, Backend, and Frontend repositories after RULES.md is approved and committed, so that it can reference a real source commit.

#### Document Placement

| Folder | Documents |
| --- | --- |
| `docs/planning/` | PTS, TEAM_ROLES, MARKET_RESEARCH, COMPETITOR_ANALYSIS, DATA_FEASIBILITY, MVP, PRD, PERSONA / USER_SCENARIO |
| `docs/architecture/` | TECHSTACK, ARCHITECTURE, AI_CONTEXT |
| `docs/data/` | DATA_SPEC, ERD |
| `docs/analytics/` | ANALYTICS, BUSINESS_ANALYTICS, MARKETING_ANALYTICS, PROMOTION_STRATEGY |
| `docs/contracts/` | DATA_CONTRACT, API_SPEC |
| `docs/design/` | DESIGN (UX, design system, BI visualization section) |
| `docs/testing/` | TEST_PLAN, AI_EVALUATION (unless merged with AI_CONTEXT), USER_TEST |
| `docs/management/` | ROADMAP |
| `docs/adr/`, `docs/deployment/` | Kept; used only when needed |

Owners follow TEAM_ROLES v0.6 §5. Whether PERSONA and USER_SCENARIO, or AI_CONTEXT and AI_EVALUATION, become one file is decided by their owners when created.

#### Rationale

- The existing domain folders are already documented in the main README. A phase-based tree would conflict with the README definition of `docs/design/` (UI/UX).
- Moving uncommitted governance documents now has no history cost.
- Fewer files and no placeholders reduce maintenance for a four-person team.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Phase-based folders (`requirements/`, technical `design/`) | Not adopted — conflicts with existing folders and the README, and requires moving approved documents. |
| Rename code skeletons to `src/` in Backend and Frontend | Not adopted — renaming adds churn without benefit before TECHSTACK. |

#### Follow-up

- [ ] Project lead approval of RULES.md, D-001, and D-002.
- [ ] Create `docs/SHARED_CONTEXT.md` in the Data, Backend, and Frontend repositories after RULES.md is committed.
- [ ] Decide the name and location of the security guide (`docs/SECURITY.md` is shown by GitHub as the repository security policy).
- [ ] Review `fresh-adventure-be/app/` and `fresh-adventure-fe/src/` structures when TECHSTACK is approved.

### D-003 — Product Strategy Revision — PTS v1.0 (Intelligent Sourcing)

| Field | Value |
| --- | --- |
| Date | 2026-12-01 |
| Status | APPROVED |
| Proposed by | 김한승 |
| Approved by | Project lead |
| Approval Date | 2026-12-01 |

#### Decision

- PTS v1.0 (content of the v0.3 draft) replaces PTS v0.2 as the approved product strategy baseline in `docs/planning/PTS.md`. PTS v0.2 (Golden Time Discovery) is `SUPERSEDED` and retained in Git history.
- Domain: Commerce Intelligence. Concept: AI-powered Product Sourcing & Workflow Automation. Core value: Intelligent Sourcing.
- Product Intelligence (including assumption-based Introduction Simulation) and the AI Sourcing Assistant form one integrated product. Human users retain final decision authority.
- The problem definition is based on the document owner's eight years of practitioner experience. External validation of pain points and measurement of business outcomes (time savings, revenue growth, inventory reduction) are out of scope.
- Validation follows the official project guide: technical validation V1–V8 and user testing PV1. V9 and S1 are optional.
- PTS decisions D1–D12 are approved.

#### Rationale

- The MD's core decision is what to source and whether the evidence is sufficient; the Golden Time direction made this secondary.
- AI-assisted sourcing research gives the AI layer a core, verifiable role.
- Comparable decision-support services do not guarantee business outcomes; the project focuses on a reliable and useful service within the schedule.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Keep PTS v0.2 (Golden Time Discovery) | Not adopted — timing-centered value leaves the MD's sourcing decision secondary. |
| Keep business-outcome validation (interviews B1–B3, time comparison S2) | Not adopted — outside project scope; replaced by technical validation and user testing. |

#### Impact

- Proposal v4.1 is the planning document aligned with this baseline.
- TEAM_ROLES v0.6 assignments based on Golden Time (e.g., H03, MA03, MA04, BI03) need review in the next TEAM_ROLES revision.
- RULES.md §8 references PTS Section 8 for Golden Time; Section 8 now defines the Sourcing Grade.
- MARKET_RESEARCH and PERSONA drafts that cite PTS v0.2 as the baseline should be updated by their owners.

#### Follow-up

- [x] Revise TEAM_ROLES for the new product structure (D-004).
- [x] Update the RULES.md Golden Time reference (RULES v0.7, proposed).
- [ ] Start DATA_FEASIBILITY (category, evaluation unit, source terms).

### D-004 — Team Roles Revision — TEAM_ROLES v0.8

| Field | Value |
| --- | --- |
| Date | 2026-12-02 |
| Status | APPROVED |
| Proposed by | 김한승 |
| Approved by | Project lead |
| Approval Date | 2026-12-02 |

#### Decision

- TEAM_ROLES v0.7 (alignment with PTS v1.0) is approved, and v0.8 is approved as the current team-role baseline. TEAM_ROLES v0.6 (Golden Time scope) is `SUPERSEDED` and retained in Git history.
- Roles and organization are unchanged: primary roles, Team Leader, Project Manager, Proposal Owner, and Repository Administrator stay as in v0.6.
- Analytical workstreams follow the PTS v1.0 product: DQ01 and BI01–BI04 (김민지); SG01, AI01, AI02 (김한승); BS01–BS03 and BS05 (이선진); MK01–MK06 (지혜인).
- Golden Time workstreams, AV1–AV3, MA03, and MA04 are removed. BA02–BA04 remain suspended pending PTS §19.2.
- Context ownership is assigned in pairs: PERSONA and USER_SCENARIO to 이선진 (BS05); MARKET_RESEARCH (MK05) and COMPETITOR_ANALYSIS (MK06, formerly BS04) to 지혜인.
- Decisions R28 (simulation formula owner), R29 (consumer interest indicators to 지혜인), and R32 (context ownership) are approved.

#### Rationale

- The PTS v1.0 product structure (D-003) left the Golden Time assignments in v0.6 without a product basis.
- Context ownership follows who writes and maintains each document. Pairing keeps user definition (persona → scenarios) and market research (market → competitors) each with one owner.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Keep v0.6 until a full re-estimation | Not adopted — v0.6 workstreams have no basis in PTS v1.0. |
| Approve v0.7 only | Not adopted — the context-ownership change (v0.8) was requested at the same time. |

#### Impact

- Workload hours from v0.6 remain withdrawn; re-estimation is open (R27).
- Proposal v4.3 §12 states TEAM_ROLES v0.7 as proposed and v0.8 as under review; this is corrected in the next proposal revision, as earlier proposals are not modified.
- COMPETITOR_ANALYSIS.md and MARKET_RESEARCH.md already list 지혜인 as owner, consistent with v0.8.
- DESIGN and PV1 test tasks (지혜인) depend on PERSONA and USER_SCENARIO (이선진).

#### Follow-up

- [ ] Re-estimate the PTS v1.0 task set (R27).
- [ ] Decide R30 (first-demo scope) and R31 (BA02–BA04 treatment).
- [ ] Record the owner (이선진) in PERSONA.md metadata when it is next revised.

### D-005 — Representative Items and Market Data Sources

| Field | Value |
| --- | --- |
| Date | 2026-12-02 (decisions of 2026-11-30 to 2026-12-02) |
| Status | APPROVED (team decision) |
| Proposed by | 지혜인 (items), 이선진 (market size and growth), 김민지 (collection and rule testing) |
| Approved by | Team, as recorded in [대표품목_16개_확정안](analytics/대표품목_16개_확정안.md) |
| Approval Date | 2026-12-01 (items, sources, collection); 2026-12-02 (customs exclusion, outlier rule, garlic scope) |

#### Decision

- The 16 representative items (8 fruits, 8 vegetables) are the initial evaluation set: 딸기, 수박, 참외, 사과, 포도, 감귤, 복숭아, 단감, 배추, 미나리, 무, 감자, 양파, 대파, 마늘, 고추.
- Market size and growth (BS01) use aT nationwide wholesale settlement data (정산정보, data.go.kr 15141809): size is the latest 12-month volume total, growth is the change against the previous 12 months. Both are labeled as wholesale-market volume.
- 정산정보 is collected in full for five years (2021-01 to 2026-10), split by period across three members.
- KOSIS online shopping is used for market background only, because its finest product group (agricultural, livestock, and fishery products) cannot give item-level growth.
- Customs trade statistics are not used.
- Item scope uses fixed "include" code lists (for example, garlic 1209, including the 2026 codes 11, 60, and 62). At each collection, if unlisted domestic codes exceed 1% of an item's volume, the list is reviewed.
- Transactions whose price per kg is below 1/10 or above 10 times the item-subcategory-year median are excluded (k = 10). The median is taken over transactions (count-based), not volume-weighted.
- The code lists and outlier rule are confirmed by the BS01 owner (2026-12-02) and are to be written into the analytical specification.

#### Rationale

- The items meet the confirmed coverage criteria (KAMIS prices, a shopping peak item in every month).
- 정산정보 gives item-level volume; weekly sampling showed ±2–3 percentage-point errors and a sign change for garlic.
- Without the outlier rule, a repeated data-entry error reverses garlic's growth direction.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| KOSIS online shopping for item-level growth | Not adopted — the finest product group is a single category |
| Weekly one-day sampling or 24-month collection | Not adopted — sampling error and sign changes |
| k = 5 or k = 20 | Not adopted — k = 5 removes normal low-grade trades; k = 20 misses some errors |

#### Impact

- Within PTS §11.1 (food categories assessed first), the evaluation set is fresh produce. PTS §11.1 leaves the final MVP category to DATA_FEASIBILITY, which should record this set; processed foods are outside it unless DATA_FEASIBILITY adds them.
- TEAM_ROLES v0.9 updates the collector table and BS01 data sources (no assignment changes).
- DATA_FEASIBILITY should record these decisions and the 정산정보 terms check (DA3).
- Proposal v4.4 (PR #10) reflects the source change but predates the 2026-12-02 follow-up decisions (count-based median, new garlic codes included, garlic growth −6.5%); it should be updated before merge.

#### Follow-up

- [x] Decide the outlier-rule median basis — count-based (2026-12-02).
- [x] Decide whether new 2026 garlic codes (11, 60, 62) are included — included (2026-12-02).
- [ ] Confirm 정산정보 usage terms (storage, processing, publication, AI use) (DA3).
- [ ] Write the code lists, new-code check, and outlier rule into BUSINESS_ANALYTICS (BS01). In progress: BUSINESS_ANALYTICS v0.1 (PR #27, DRAFT).

#### Clarification (2026-12-03)

Two bullets in the Decision above summarize the BS01 rules incompletely. This clarification records the rules as the BS01 owner confirmed them on 2026-12-02 ([대표품목_16개_확정안](analytics/대표품목_16개_확정안.md) §4, issue #11). It does not change the decision.

- **Item scope.** Only garlic uses a fixed "include" code list (1209, including the 2026 codes 11, 60, and 62). Every other item uses the whole mid-category minus its excluded sub-codes. Sub-codes whose name contains "수입" (import) are excluded automatically for every item. The 1% new-code review applies to both cases: for garlic, whether to include the code; for other items, whether to exclude it.
- **Outlier rule grouping.** The k = 10 median is taken per item, sub-code, year, and package unit (`unit_qty`). If a package-unit group has fewer than 30 transactions, the item-subcategory-year median is used.
- **Related rules recorded later.** Negative transactions and zero-value transactions are also excluded before the k = 10 rule (issues #19 and #21). Dried red pepper (고추, 1207) market size and growth are not computed (확정안 §4).

### D-006 — Proposal v5.2 Approval and Detail Reference Status

| Field | Value |
| --- | --- |
| Date | 2026-12-03 |
| Status | APPROVED |
| Proposed by | 김한승 (restructuring, v5.0–v5.2); proposal owner 김민지 |
| Approved by | Project lead (김한승), with team confirmation |
| Approval Date | 2026-12-03 |

#### Decision

- [Proposal v5.2](proposal/proposal_v5.2.md) is the approved planning document under PTS v1.0 (approved 2026-12-03 by the project lead with team confirmation).
- It confirms the 2026-12-02 meeting decisions recorded in v5.2:
  - §4-2 AI Sourcing Briefing and its principles (keywords only from the 16 representative items; review signals, not purchase recommendations; the AI summary does not create numbers).
  - §4-4 proposals are generated only on the user's explicit request.
  - §4-5 the '탐험 중' status display during AI research.
  - §6-1 the 16 representative items, per D-005.
- [Proposal v4.5](proposal/proposal_v4.5.md) is a **non-binding reference**. Its decisions 1–33 and detailed rules become binding only when adopted in an approved context document (MVP, PRD, DATA_FEASIBILITY, ANALYTICS, BUSINESS_ANALYTICS, MARKETING_ANALYTICS, AI evaluation) or recorded in this log.

#### Rationale

- An approved document must not inherit unapproved content.
- Proposal v4.5 was never approved and mixes decided and open items.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Treat proposal v4.5 as binding detail until context documents exist | Not adopted — v4.5 is unapproved and mixes decided and open items. |
| Keep proposal v5.2 as a draft until the context documents exist | Not adopted — the team confirmed v5.2 as the planning baseline on 2026-12-03. |

#### Impact

- The v5.2 header and §10 wording that names v4.5 as the "detail reference" is interpreted by this decision; the next proposal revision aligns the wording.
- MARKETING_ANALYTICS cites proposal v4.5 §4-1 for the briefing screen layout. Its owner (지혜인) updates the citation to v5.2 §4-2 in the next revision.
- Code repository `docs/SHARED_CONTEXT.md` snapshots need a sync to this decision (RULES §11.3).

#### Follow-up

- [ ] Sync `docs/SHARED_CONTEXT.md` in the data, backend, and frontend repositories.
- [ ] DATA_FEASIBILITY records D-005 and the 정산정보 terms check (DA3).
- [ ] MARKETING_ANALYTICS reference update from proposal v4.5 §4-1 to v5.2 §4-2 (owner 지혜인).
- [ ] PERSONA scope (food, fresh and processed) checked against the MVP items (owner 이선진).

### D-007 — Repository Ownership and Risk-Based Merge Approval

| Field | Value |
| --- | --- |
| Date | 2026-12-07 (first proposed 2026-12-03) |
| Status | APPROVED |
| Proposed by | 김한승 |
| Approved by | Project lead (김한승) |
| Approval Date | 2026-12-07 |

#### Decision

- Each repository has one repository owner who operates it and approves other members' pull requests: `fresh-adventure` 이선진, `fresh-adventure-data` 김민지, `fresh-adventure-be` 김한승, `fresh-adventure-fe` 지혜인 (TEAM_ROLES §6). The main repository owner changes from 김한승 to 이선진. The Repository Administrator role is replaced.
- Global context, product planning, and document ownership are unchanged. 김한승 keeps the main repository root README.md, root CLAUDE.md and AGENTS.md, and the global context; he authors SHARED_CONTEXT synchronization pull requests, which repository owners review and merge (RULES §11.3).
- Merge conditions follow the risk levels of RULES §4 (conventions v0.4 §3):
  - Level 1: no merge approval; low-risk documentation may be pushed directly to `main` (RULES §10); other Level 1 changes use a pull request merged by the author.
  - Level 2: branch and pull request. In the data, backend, and frontend repositories, the owner self-merges in their own repository after self-review; in another owner's repository, that owner's verbal approval is recorded by the author. In the main repository, Level 2 approval follows document ownership (TEAM_ROLES §5): changes only to one's own documents are self-merged; a change to another member's document needs that document owner's verbal approval; a file without an owner needs the main repository owner's verbal approval; a pull request that changes several owners' documents needs each other owner's verbal approval. The author records verbal approvals.
  - Level 3: branch and pull request, plus the pre-execution approval of RULES §4. Formal GitHub Review → Approve by the repository owner; for the owner's own pull request, by one related member.
- The risk level is judged by the change, not by the document status (RULES §4). Low-risk corrections of approved documents are Level 1; substantive changes to approved documents and changes with a material effect on shared strategy, contracts, or approval criteria are Level 3.
- If the approver (repository owner or document owner) is absent, one related member other than the author and the approver approves in their place; otherwise the merge waits.
- Issues and pull requests are managed in the repository where the change occurs. Cross-repository work links to the issue in the primary repository; no duplicate issue is created in the main repository. Shared contract changes are handled by a pull request in the main repository. Public repositories do not expose private repository internals.
- Repository ownership and pull request approval do not grant authority over strategy, shared policies, analytical methods, or shared contracts, and do not change a document's approval status. Self-merge likewise does not confer `APPROVED` status or strategic approval.
- AI agents record a verbal approval only when the user explicitly confirms it was received. Self-merge permission applies to humans; AI Git operations still require explicit authorization (RULES §10).

#### Rationale

- Each member gains hands-on repository management experience for the portfolio.
- Responsibility and authority become explicit per repository.
- Approval waiting moves from one person to the owner of each repository; document-owner approval for main repository Level 2 keeps approval from concentrating on the main repository owner.
- Central context engineering is kept: common standards stay central; operation is distributed.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Keep conventions v0.3 (one reviewer for every PR) | Not adopted — waiting time on routine changes. |
| Central approver for all repositories (PR #39 first draft: 김한승, 이선진 for 김한승's PRs) | Not adopted — concentrates approval and repository work on one person; limits other members' repository experience. |
| Enforce rules with branch protection and CODEOWNERS | Not adopted — blocks Level 1 direct pushes and self-merge; protection unavailable for private repositories on the current plan. |

#### Impact

- conventions v0.4 replaces the `main` rule in §1 and §3; §2, §4, §5 unchanged.
- TEAM_ROLES v0.10: repository owners in §2 and §6; R4 superseded; §9, §11.1, §13 aligned. No analytical role or document ownership changes.
- conventions v0.4 §3-3 (main repository Level 2 by document owner) and §3-6 (issue and pull request location).
- Pull request templates in all four repositories gain `Level` and `Approval` fields.
- `docs/SHARED_CONTEXT.md` in code repositories is synchronized after approval.
- GitHub permissions are reviewed against repository ownership (owner admin on own repository; others write).
- Until approval, conventions v0.3 and TEAM_ROLES v0.8 remain in force.

#### Follow-up

- [x] Approve conventions v0.4, TEAM_ROLES v0.10, and D-007 (project lead, 2026-12-07).
- [ ] Update PR templates in all four repositories (each repository owner merges).
- [ ] Synchronize SHARED_CONTEXT in data, be, fe.
- [ ] Review GitHub permissions and branch protection per repository (separate authorization).
- [ ] Assign owners of main repository documents not listed in TEAM_ROLES §5 (representative-item documents; CONTEXT_REGISTRY G6). Until assigned, conventions §3-3 "file without an owner" applies to their Level 2 changes.

### D-008 — Technical Document Placement by Repository

| Field | Value |
| --- | --- |
| Date | 2026-12-07 |
| Status | APPROVED |
| Proposed by | 김한승 |
| Approved by | Project lead (김한승) |
| Approval Date | 2026-12-07 |
| Amends | D-002, Document Placement table (rows listed below only). D-002 remains in force until this decision is approved; its record is not modified |

#### Decision

- Documents already created are not moved.
- The main repository is the project documentation hub. Detailed technical documents created from now on are kept in the `docs/` folder of the repository that implements them:

| Repository | Detailed technical documents |
| --- | --- |
| `fresh-adventure-data` | DATA_FEASIBILITY, DATA_SPEC (incl. data dictionary), ERD, collection and preprocessing specifications, data quality validation, data pipeline, BI implementation specification |
| `fresh-adventure-be` | AI_CONTEXT, AI_EVALUATION, LLM and RAG design, Sourcing Grade implementation specification, backend architecture, backend testing, other backend and AI technical documents |
| `fresh-adventure-fe` | DESIGN (incl. BI visualization section), screen and UI specifications, frontend architecture, frontend testing, publishable USER_TEST materials, API integration guide |

- Canonical in the main repository (unchanged from D-002): existing planning and analysis documents, global context and shared policies, MVP, PRD, DATA_CONTRACT, API_SPEC, TECHSTACK, ARCHITECTURE (system level), ANALYTICS (common analytical definitions and validation criteria), TEST_PLAN (project-wide validation plan), and publishable project deliverables.
- Rows of the D-002 Document Placement table changed by this decision:

| Document | D-002 location (main) | D-008 location |
| --- | --- | --- |
| DATA_FEASIBILITY | `docs/planning/` | `fresh-adventure-data/docs/` |
| DATA_SPEC, ERD | `docs/data/` | `fresh-adventure-data/docs/` |
| AI_CONTEXT | `docs/architecture/` | `fresh-adventure-be/docs/` |
| AI_EVALUATION | `docs/testing/` | `fresh-adventure-be/docs/` |
| DESIGN | `docs/design/` | `fresh-adventure-fe/docs/` |
| USER_TEST | `docs/testing/` | `fresh-adventure-fe/docs/` (publishable materials) |

- Shared contracts and references: the canonical versions of shared contracts and common definitions stay in the main repository. Each code repository receives the approved content it needs as a reference copy through the existing `docs/SHARED_CONTEXT.md` synchronization, with the source version or commit. A reference copy is never maintained as an independent canonical version. When a shared contract changes, the global context owner synchronizes the affected repositories (RULES §11.3). No new automation or context management system is introduced.
- Implementation specifications in code repositories do not redefine common definitions (PTS §8, ANALYTICS, contracts) (RULES §7).
- For private repositories, only publishable summaries of detailed technical documents and validation results are kept in the main repository for the final portfolio. Publishable key decisions from DATA_FEASIBILITY are recorded in this log.
- Document location does not change Document Owner or Domain Owner (TEAM_ROLES §2.3, §5).

#### Rationale

- Prevents technical documents, issues, and approvals from concentrating in the main repository.
- Each repository owner manages the technical documents of their area, and agents in code repositories can read them locally.
- Detailed descriptions of restricted data and private implementation stay in private repositories.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Keep D-002 (all documents in the main repository) | Not adopted — concentrates documents and approvals in the main repository; code repository agents cannot read them. |
| Move existing documents as well | Not adopted — churn and broken references with no benefit. |
| Place API_SPEC in the backend repository | Not adopted — the frontend repository and its agent cannot read the private backend repository; contracts stay canonical in main. |
| Separate documentation repository or automated synchronization | Not adopted — adds management overhead. |

#### Impact

- On approval, the D-002 rows above are replaced; the rest of D-002 is unchanged.
- TEAM_ROLES v0.10 §6 records the main repository as documentation hub and the reference-copy rule; ownership is unchanged.
- CONTEXT_REGISTRY planned locations are updated after approval.
- `docs/SHARED_CONTEXT.md` in data, be, fe gains document-location and contract-reference lines in the next synchronization.
- Code repository `CLAUDE.md` pointers are maintained by local context owners when needed.

#### Follow-up

- [x] Approve D-008 together with conventions v0.4, TEAM_ROLES v0.10, and D-007 (project lead, 2026-12-07).
- [ ] Update CONTEXT_REGISTRY planned locations after approval.
- [ ] Add document-location and contract-reference lines to SHARED_CONTEXT in data, be, fe.
- [x] Update the main `CLAUDE.md` rule "Place documents according to D-002" to D-002 as amended by D-008.

---

### D-009 — Role and Approval Wording — No Project Lead Role

| Field | Value |
| --- | --- |
| Date | 2026-12-10 |
| Status | PROPOSED |
| Proposed by | 김한승 (issue #104) |
| Team agreement | 이선진, 지혜인, 김민지 agreed in issue #104 (2026-12-10) |
| Approved by | Pending |
| Approval Date | Pending |
| Amends | Current rule wording in RULES §3 and §9.5, conventions §3-5, TEAM_ROLES §2.1 and §17, MVP §10. Past approval records are not modified |

#### Decision

- **Roles:** the Team Leader is 이선진 and the Project Manager is 지혜인 (TEAM_ROLES §2.1). There is no project lead role. The label "Project lead (김한승)" was added while the documents were being organized; it was never a role defined by the team.
- **Decisions:** strategy, scope, and document approval (`APPROVED` status) decisions are made by team agreement. If the team cannot reach agreement, the Team Leader decides.
- **Change approval:** each document owner approves changes to the documents they own (TEAM_ROLES §5). 김한승 approves changes only to the context documents assigned to 김한승: PTS, MVP, PRD, RULES, conventions, TEAM_ROLES, DECISION_LOG, CONTEXT_REGISTRY, SHARED_CONTEXT, CLAUDE.md and AGENTS.md, ANALYTICS, API_SPEC, TEST_PLAN, AI_CONTEXT and AI_EVALUATION.
- **Records and merges:** each document owner records approval results in their own documents. Pull request merges follow conventions §3 (the repository owner merges; Level 3 in the main repository needs the GitHub Approve of the main repository owner, 이선진).
- **Past records:** documents already approved remain valid. Earlier records that say "project lead" (approval rows, document metadata, earlier proposals in `docs/proposal/`, and other documents not yet revised) are not modified. Read them under this decision; they do not create a project lead role or approval authority.

#### Rationale

- Removes confusion between the "project lead" label and the Team Leader and Project Manager roles.
- Matches the existing TEAM_ROLES §2.1 rule: team agreement first, Team Leader only when agreement cannot be reached.
- Keeping past records unchanged preserves who approved what (issue #104, 이선진).

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Rewrite past approval records as "Recorded by 김한승 (document owner)" | Not adopted — removes who approved each version (issue #104). |
| Keep the "project lead" wording | Not adopted — the role was never defined by the team and conflicts with the Team Leader and Project Manager roles. |

#### Impact

- RULES v0.8 §3 and §9.5, conventions v0.5 §3-5, TEAM_ROLES v0.11 §1.0, §2.1, §17, and MVP v0.8 §10 use the new wording.
- Documents owned by others are revised by their owners: TECHSTACK in v0.6 and DATA_SPEC in v0.3 (김민지). ROADMAP (지혜인) and PTS are not changed; their "project lead" records are read under this decision.
- No change to repository ownership, document ownership, or analytical roles.

#### Follow-up

- [x] Proposal v5.4 approver wording changed to team agreement (김민지, #105).
- [ ] TECHSTACK wording in v0.6 (김민지, #103).
- [ ] DATA_SPEC wording in v0.3 (김민지, data #57).
- [ ] CONTEXT_REGISTRY versions for RULES, conventions, DECISION_LOG, and MVP.

---

### D-010 — LLM Provider — OpenAI API

| Field | Value |
| --- | --- |
| Date | 2026-12-10 |
| Status | PROPOSED (team agreement in PR #121) |
| Proposed by | 김한승 |
| Approved by | Pending |
| Approval Date | Pending |
| Amends | Closes the TECHSTACK [Open] item "LLM provider" (TECHSTACK §3, §4.6, §6 item 3). The model stays [Open] |

#### Decision

- **Provider:** the product LLM is the **OpenAI API**, called only from the backend (`fresh-adventure-be`).
- **Model:** [Open]. Chosen by 김한승 before AI01 implementation, set by the `LLM_MODEL` environment variable, and recorded in TECHSTACK.
- **Data handling:** requests use the Responses API with `store=false` (abuse-monitoring retention as stated in Rationale). Keys are only in environment variables (`LLM_API_KEY`). NAVER DataLab raw values are never sent; only derived indicators are. Numbers come from the analysis APIs and are never generated by the model (TECHSTACK §4.6; AI_CONTEXT (`fresh-adventure-be/docs/AI_CONTEXT.md`)).
- **API keys:** each member issues their own OpenAI API key. For integrated runs, a member puts their key only in `LLM_API_KEY` in the data `.env`; keys are never committed or shared between members (team agreement in PR #121).
- **Scope:** D-001 (AI coding tools are Claude-only) is unaffected. D-001 covers development tools, not the product LLM.

#### Rationale

- Closes the [Open] LLM provider item before AI01 implementation, as TECHSTACK §3 and §6 item 3 require ("after the MVP scope, before AI work").
- Data-handling terms (TECHSTACK §4.6): per OpenAI's API data-usage documentation (checked 2026-12-10), API inputs and outputs are not used for model training unless the customer opts in; abuse-monitoring logs, which may contain prompts and responses, are kept for up to 30 days by default. `store=false` prevents application-state storage of responses but does not remove abuse-monitoring logs; excluding them requires OpenAI's prior approval, which this project does not assume. Only derived indicators and permitted documents are sent (DataLab raw values never).
- Structured output and tool calling: the API offers JSON-schema structured output and function calling; confirmed for the chosen model at model selection.
- Korean output quality and cost: not yet assessed. Korean quality is evaluated through the AI01 evaluation set (AI_EVALUATION v0.3, V6/V7); cost is estimated when the model is chosen. If either fails, the provider decision is revisited under PTS §17.

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Keep the provider [Open] | Not adopted — AI01 implementation needs a provider |
| Compare other providers | Not done — Korean output quality and cost are checked in the AI01 evaluation; if either fails, the provider is revisited under PTS §17 |

#### Impact

- The backend uses the OpenAI API for AI01 and later AI features; the existing TECHSTACK §4.6 rules (backend-only calls, keys in `LLM_API_KEY` and `LLM_MODEL`, derived indicators only, no arbitrary SQL or database writes by the LLM) stay unchanged.
- No change to D-001: Claude Code remains the only AI coding tool.

#### Follow-up

- [ ] TECHSTACK "LLM provider" row updated by its owner (김민지).
- [ ] Model chosen by 김한승 before AI01 implementation and recorded in TECHSTACK.
- [ ] DA4 and the RAG retrieval store stay [Open] (TECHSTACK §4.6).
- [ ] Each member sets a monthly budget or usage limit on their own OpenAI project; 이선진 tracks overall cost.

---

### D-011 — Quote Request E-mail within PTS §7.3

| Field | Value |
| --- | --- |
| Date | 2026-12-29 |
| Status | PROPOSED (team agreement in issue #195) |
| Proposed by | 이선진 (issue #195) |
| Team agreement | 지혜인, 김민지, 김한승 agreed in issue #195 (2026-12-29); 이선진 recorded the result there the same day |
| Approved by | Pending |
| Approval Date | Pending |
| Amends | None. Records how PTS §7.3 "Supplier communication and negotiation" (out of scope) applies to the quote request; PTS is not changed |

#### Decision

The supplier list and a quote request e-mail are added. This stays inside PTS §7.3 as long as all of these hold:

- **The MD sends it.** The service fills in the request and opens the MD's own mail app. It never sends mail itself.
- **Nothing is kept.** The service does not store what was sent or any reply.
- **Negotiation stays outside the service.**
- **No rating or recommendation.** Suppliers are listed by latest listing, never by price (PTS §11.2).
- **Addresses are protected.** The list shows only whether an address exists. Addresses are given one supplier at a time, with a request limit, and are not shown on screens or kept in logs, GitHub, or presentation material. Sole proprietors are not listed.

If the address conditions are not met on the screen by the feature freeze (2026-12-31), the e-mail part is left out and only the supplier list is added.

#### Rationale

- After the target cost is calculated, the MD can ask suppliers for a quote directly; before this, the list had no way to contact them (issue #195).
- PTS §7.3 excludes communication and negotiation carried out by the service. Here the MD decides whom to contact, checks the text, and sends it, so the decision stays with the MD.
- The backend has no login, so without limits anyone could collect the addresses (지혜인, issue #195).

#### Alternatives Considered

| Alternative | Outcome |
| --- | --- |
| Automatic sending, or managing replies | Not adopted — supplier communication by the service is out of scope (PTS §7.3) |
| Supplier list without e-mail | Kept as the fallback if the address conditions are not met by the freeze |
| Put the highest purchase price in the request | Not adopted — it would tell suppliers first what the MD can pay |

#### Impact

- Backend: supplier list and one-supplier e-mail endpoints (be #43). Data: `supplier` and `supplier_offer` marts (data #112, merged 2026-12-29). Frontend: supplier table and quote request screen.
- No change to calculations, review points, or sourcing grades: the supplier list is never an input.

#### Follow-up

- [ ] be #43 merged after the check with the supplier marts (김한승 review, 이선진 merge).
- [ ] API_SPEC: the two endpoints added after be #43 is merged (김한승).
- [ ] Supplier table and quote request screen before the freeze (지혜인).

---

## Revision History

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-11-27 | PROPOSED | Initial decision log with D-001 (AI coding tools and agent context architecture). |
| 0.2 | 2026-11-27 | PROPOSED | Moved to `docs/`, added the TEAM_ROLES §6 impact to D-001, and added D-002 (repository and documentation architecture). |
| 0.3 | 2026-12-01 | PROPOSED | Added D-003 (PTS v1.0 approved; supersedes PTS v0.2). |
| 0.4 | 2026-12-02 | PROPOSED | Added D-004 (TEAM_ROLES v0.7 and v0.8 approved; supersedes v0.6); closed D-003 follow-ups for TEAM_ROLES and RULES. |
| 0.5 | 2026-12-02 | PROPOSED | Added D-005 (representative items and market data sources, team decisions); closed completed D-001 follow-ups. |
| 0.6 | 2026-12-03 | PROPOSED | D-005: added a clarification of the item-scope and outlier-grouping rules as confirmed in 대표품목_16개_확정안 §4 (decision unchanged); noted BUSINESS_ANALYTICS progress. |
| 0.7 | 2026-12-03 | APPROVED | Added D-006 (proposal v5.2 approval; proposal v4.5 is a non-binding reference). Approved D-001, D-002, and this document by the project lead; no change to the content of D-001 or D-002. |
| 0.8 | 2026-12-07 | PROPOSED | Added D-007 (PROPOSED): repository ownership and risk-based merge approval (conventions v0.4 §3, TEAM_ROLES v0.10). Document header status unchanged; D-001–D-006 statuses unchanged. |
| 0.9 | 2026-12-07 | PROPOSED | D-007: main repository Level 2 approval by document owner, risk level by change rather than document status, issue and pull request location. Added D-008 (PROPOSED): technical document placement by repository, partially amending D-002. PR #42 review: follow-ups for unlisted document owners (D-007) and the main `CLAUDE.md` placement rule (D-008). Document header status unchanged; D-001–D-006 statuses unchanged. |
| 0.9 approval | 2026-12-07 | APPROVED | Approved D-007 and D-008 and this document by the project lead (PR #39 and PR #42 approved by the main repository owner, 이선진); no content change to the decisions. D-002 remains approved as amended by D-008. |
| 0.10 | 2026-12-10 | PROPOSED | Added D-009 (PROPOSED; team agreement in issue #104): no project lead role; strategy, scope, and document approval decisions by team agreement (Team Leader decides if the team cannot agree); document owners approve changes to their own documents; past records unchanged and read under D-009. Document header status unchanged; D-001–D-008 statuses unchanged. |
| 0.11 | 2026-12-10 | PROPOSED | Added D-010 (PROPOSED): the product LLM is the OpenAI API, called only from the backend; model [Open], set by `LLM_MODEL`; Responses API with `store=false`, keys in environment variables, DataLab raw values never sent, numbers from the analysis APIs only; D-001 unaffected. PR #121 review: team agreement recorded in the status; each member issues their own API key (Decision); per-key usage limits (Follow-up); other providers not compared (Alternatives). Document header status unchanged; D-001–D-009 statuses unchanged. |
| 0.12 | 2026-12-29 | PROPOSED | Added D-011 (PROPOSED; team agreement in issue #195): the quote request e-mail stays within PTS §7.3 because the MD sends it, nothing sent or received is stored, and negotiation stays outside the service; address conditions and the fallback without e-mail. PTS unchanged. Document header status unchanged; D-001–D-010 statuses unchanged. |
