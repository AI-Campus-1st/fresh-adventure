# fresh-adventure — Context Registry (Context Documents and Owners)

| Item | Value |
| --- | --- |
| Document | CONTEXT_REGISTRY.md |
| Version | 0.3 |
| Status | Reference — snapshot, not an authority |
| Date | 2026-12-07 |
| As of | Main repository `origin/main` after the D-008 proposal merge (base `eded9e5`) |
| Document owner | 김한승 (global context owner, TEAM_ROLES §6) |
| Ownership source | TEAM_ROLES v0.8 §5–§6 (APPROVED 2026-12-02); v0.9 (PROPOSED) does not change §5–§6; v0.10 (PROPOSED) adds repository owners in §6 and does not change §5 |
| Related | [Document Index](README.md) — per-document version and status |

> **Authority.** Each document's header is authoritative for its version and status. TEAM_ROLES §5–§6 is authoritative for ownership. If this registry disagrees with either, the source prevails.
>
> **Relation to the Document Index.** [docs/README.md](README.md) lists documents with version and status. This registry adds the owner view by member, repository context files, planned locations, and open context gaps. Update both when a document is created or changes status.

---

## 1. Owners by Member (TEAM_ROLES v0.8 §2, §5; repository owners per v0.10 §6, PROPOSED)

| Member | Roles | Contexts owned |
| --- | --- | --- |
| 김민지 | BI & Data Visualization Lead; Proposal Owner; repository owner of `fresh-adventure-data` (TEAM_ROLES v0.10 §6, PROPOSED) | Proposal; TECHSTACK; ARCHITECTURE; DATA_SPEC; ERD; DATA_CONTRACT (source, mart); BI visualization section; `fresh-adventure-data` local context |
| 김한승 | Analytics & AI Lead; Context Engineering; repository owner of `fresh-adventure-be` (TEAM_ROLES v0.10 §6, PROPOSED) | PTS; DATA_FEASIBILITY; MVP; PRD; RULES; root CLAUDE/AGENTS; global context; ANALYTICS (incl. Sourcing Grade specification); TEST_PLAN; API_SPEC; DATA_CONTRACT (analytical output, API, consolidation); AI_CONTEXT; AI_EVALUATION; README; TEAM_ROLES; DECISION_LOG; `fresh-adventure` and `fresh-adventure-be` local context |
| 이선진 | Business Strategy Lead; Team Leader (final decision only when the team cannot agree); repository owner of `fresh-adventure` (TEAM_ROLES v0.10 §6, PROPOSED) | PERSONA; USER_SCENARIO; BUSINESS_ANALYTICS (incl. simulation formulas); business metric definitions |
| 지혜인 | Marketing & Product Experience Lead; Project Manager; repository owner of `fresh-adventure-fe` (TEAM_ROLES v0.10 §6, PROPOSED) | MARKET_RESEARCH; COMPETITOR_ANALYSIS; DESIGN; MARKETING_ANALYTICS (MK01–MK04); USER_TEST; ROADMAP; weekly logs; Notion kanban; `fresh-adventure-fe` local context |

---

## 2. Existing Context Documents (main repository)

| Area | Document | Path | Owner | Version | Status |
| --- | --- | --- | --- | --- | --- |
| Governance | RULES | [RULES.md](../RULES.md) | 김한승 | 0.7 | APPROVED (2026-12-03) |
| Governance | CLAUDE.md / AGENTS.md (root) | [CLAUDE.md](../CLAUDE.md), [AGENTS.md](../AGENTS.md) | 김한승 | — | — (D-001) |
| Governance | README | [README.md](../README.md) | 김한승 | — | — |
| Governance | conventions | [conventions.md](conventions.md) | 김한승 (header) | 0.4 | PROPOSED (v0.3 APPROVED 2026-12-03 in force) |
| Governance | DECISION_LOG | [DECISION_LOG.md](DECISION_LOG.md) | 김한승 | 0.9 | APPROVED (v0.7, 2026-12-03); D-001–D-006 approved; D-007, D-008 PROPOSED |
| Governance | Document Index | [README.md](README.md) | 김한승 | — | — |
| Governance | Context Registry (this file) | [CONTEXT_REGISTRY.md](CONTEXT_REGISTRY.md) | 김한승 | 0.3 | Reference |
| Team | TEAM_ROLES | [planning/TEAM_ROLES.md](planning/TEAM_ROLES.md) | 김한승 | 0.10 | PROPOSED (includes v0.9; v0.8 APPROVED baseline) |
| Strategy | PTS | [planning/PTS.md](planning/PTS.md) | 김한승 | 1.0 | APPROVED (2026-12-01) |
| Strategy | PTS v0.3 (review record) | [planning/PTS_v0.3.md](planning/PTS_v0.3.md) | 김한승 | 0.3 | DRAFT (retained record) |
| Planning | Proposal | [proposal/README.md](proposal/README.md) (current: v5.2) | 김민지 | 5.2 | APPROVED (2026-12-03, D-006); v4.5 non-binding reference; v5.2 Master (submission version) added 2026-12-03 |
| Planning | PERSONA | [planning/PERSONA.md](planning/PERSONA.md) | 이선진 | 0.5 | DRAFT |
| Planning | USER_SCENARIO | [planning/USER_SCENARIO.md](planning/USER_SCENARIO.md) | 이선진 | 0.1 | DRAFT |
| Planning | MARKET_RESEARCH | [planning/MARKET_RESEARCH.md](planning/MARKET_RESEARCH.md) | 지혜인 | 0.11 | DRAFT |
| Planning | COMPETITOR_ANALYSIS (+ evidence) | [planning/COMPETITOR_ANALYSIS.md](planning/COMPETITOR_ANALYSIS.md), [evidence](planning/COMPETITOR_ANALYSIS_EVIDENCE.md) | 지혜인 | 0.3 / 0.1 | DRAFT |
| Analytics | BUSINESS_ANALYTICS | [analytics/BUSINESS_ANALYTICS.md](analytics/BUSINESS_ANALYTICS.md) | 이선진 | 0.2 | DRAFT |
| Analytics | MARKETING_ANALYTICS | [analytics/MARKETING_ANALYTICS.md](analytics/MARKETING_ANALYTICS.md) | 지혜인 | 0.2 | DRAFT |
| Analytics | 대표품목_16개_확정안 | [analytics/대표품목_16개_확정안.md](analytics/대표품목_16개_확정안.md) | Not listed in §5 (author 지혜인; BS01 §4 by 이선진) | — | Team decision record (D-005) |
| Analytics | 대표품목_키워드_v2 | [analytics/대표품목_키워드_v2.md](analytics/대표품목_키워드_v2.md) | Not listed in §5 (author 지혜인) | v2 (file name) | Team review pending |
| Management | ROADMAP | [management/ROADMAP.md](management/ROADMAP.md) | 지혜인 | 0.5 | DRAFT |
| Management | Weekly logs | [weekly/](weekly/) | 지혜인 | — | Ongoing |

---

## 3. Planned Context Documents (not yet created)

Locations follow D-002, which remains in force. D-008 (PROPOSED) would place DATA_FEASIBILITY, DATA_SPEC, ERD, AI_CONTEXT, AI_EVALUATION, DESIGN, and USER_TEST in the code repositories; this table is updated only after D-008 is approved.

| Document | Owner | Phase (TEAM_ROLES §5.1) | Location (D-002) |
| --- | --- | --- | --- |
| DATA_FEASIBILITY | 김한승 | 1 | `docs/planning/` |
| MVP | 김한승 | 3 | `docs/planning/` |
| PRD | 김한승 | 3 | `docs/planning/` |
| TECHSTACK | 김민지 | 3 | `docs/architecture/` |
| ARCHITECTURE | 김민지 | 4 | `docs/architecture/` |
| DATA_SPEC (incl. data dictionary) | 김민지 | 4 | `docs/data/` |
| ERD | 김민지 | 4 | `docs/data/` |
| DATA_CONTRACT | 김민지 (source, mart); 김한승 (analytical output, API, consolidation) | 4 | `docs/contracts/` |
| ANALYTICS (Sourcing Grade, validation) | 김한승 | 4 | `docs/analytics/` |
| API_SPEC | 김한승 | 4 | `docs/contracts/` |
| AI_CONTEXT, AI_EVALUATION | 김한승 | 4 | `docs/architecture/`, `docs/testing/` |
| TEST_PLAN | 김한승 | 4 | `docs/testing/` |
| DESIGN (incl. BI visualization section by 김민지) | 지혜인 | 4 | `docs/design/` |
| USER_TEST | 지혜인 | 4 | `docs/testing/` |
| Security guide | 김한승 (RULES owner) | — | `docs/` (name open, D-002) |

---

## 4. Repository Context Files

Global context owner: 김한승 — updates `SHARED_CONTEXT.md` by pull request; local owners review (TEAM_ROLES §6). Under TEAM_ROLES v0.10 (PROPOSED), repository owners review and merge. In the main repository the repository owner (이선진) and the local context owner (김한승) differ.

| Repository | Visibility | Repository owner (v0.10, PROPOSED) | Local context owner | Context files | SHARED_CONTEXT |
| --- | --- | --- | --- | --- | --- |
| `fresh-adventure` | Public | 이선진 | 김한승 (root `README.md`, CLAUDE/AGENTS) | `CLAUDE.md`, `AGENTS.md`, `RULES.md` | — (source of shared context) |
| `fresh-adventure-data` | Private | 김민지 | 김민지 | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | v0.2 PROPOSED; source commit `4f9134b` (2026-12-03) |
| `fresh-adventure-be` | Private | 김한승 | 김한승 | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | v0.2 PROPOSED; source commit `4f9134b` (2026-12-03) |
| `fresh-adventure-fe` | Public | 지혜인 | 지혜인 | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | v0.2 PROPOSED; source commit `4f9134b` (2026-12-03) |

---

## 5. Open Context Gaps

| ID | Gap | Owner | Suggested action |
| --- | --- | --- | --- |
| G1 | "Project lead" approves PTS, TEAM_ROLES, and proposals, but TEAM_ROLES §2 does not define the role | 김한승 | **Resolved** in TEAM_ROLES v0.10 §2.1 (pending approval) |
| G2 | TEAM_ROLES §5.1 phase status is outdated (e.g., proposal "v4.3 proposed"; BUSINESS_ANALYTICS and MARKETING_ANALYTICS "Not started" although drafts exist) | 김한승 | Replace the status column with a reference to the Document Index |
| G3 | DATA_FEASIBILITY not created although required by PTS §11 and D-005 | 김한승 | Start |
| G4 | MARKETING_ANALYTICS cites proposal v4.5 §4-1 for the briefing layout | 지혜인 | Cite proposal v5.2 §4-2 |
| G5 | PERSONA scope "식품(신선·가공)" is wider than the MVP items (16 fresh produce items, D-005) | 이선진 | **Resolved** in PERSONA v0.5 (2026-12-03): scope narrowed to the 16 representative items |
| G6 | Representative-item documents have no metadata header and are not listed in TEAM_ROLES §5 | 지혜인 / 김한승 | Add headers; assign ownership in TEAM_ROLES |
| G7 | SHARED_CONTEXT v0.2 is PROPOSED in all three code repositories | 김한승 | Approve or confirm as snapshot |

---

## Revision History

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-03 | Reference | Initial registry: owners by member, existing and planned context documents, repository context files, open gaps |
| 0.2 | 2026-12-07 | Reference | Refreshed to current documents; repository owners (D-007, PROPOSED) |
| 0.3 | 2026-12-07 | Reference | DECISION_LOG 0.9 (D-008 PROPOSED); §3 notes the proposed placement without changing locations (D-002 in force) |
