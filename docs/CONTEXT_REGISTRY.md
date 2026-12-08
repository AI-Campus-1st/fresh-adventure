# fresh-adventure — Context Registry

| Item | Value |
| --- | --- |
| Document | CONTEXT_REGISTRY.md |
| Version | 0.7 |
| Status | Reference — snapshot, not an authority |
| Date | 2026-12-08 |
| As of | Main repository `origin/main` at `3834923` plus MVP v0.6; data, be, fe SHARED_CONTEXT v0.4 merged |
| Document owner | 김한승 (global context owner, TEAM_ROLES §6) |
| Scope | Repository, path, owner, version, and status of the main context documents in the four repositories. Nothing else |
| Related | [Document Index](README.md) (main repository documents), [TEAM_ROLES.md](planning/TEAM_ROLES.md) §5–§6 (ownership), [DECISION_LOG.md](DECISION_LOG.md) D-002 as amended by D-008 (placement) |

> **Authority.** Each document's header is authoritative for its version and status. TEAM_ROLES §5–§6 is authoritative for ownership. If this registry disagrees with either, the source prevails. Open issues are tracked in each repository's issues or the Notion kanban, not here.

---

## 1. Existing Documents

| Repository | Document | Path | Owner | Version | Status |
| --- | --- | --- | --- | --- | --- |
| `fresh-adventure` | RULES | [RULES.md](../RULES.md) | 김한승 | 0.7 | APPROVED (2026-12-03) |
| `fresh-adventure` | CLAUDE.md, AGENTS.md (root) | [CLAUDE.md](../CLAUDE.md), [AGENTS.md](../AGENTS.md) | 김한승 | — | — (D-001) |
| `fresh-adventure` | README (root) | [README.md](../README.md) | 김한승 | — | — |
| `fresh-adventure` | conventions | [conventions.md](conventions.md) | 김한승 | 0.4 | APPROVED (2026-12-07) |
| `fresh-adventure` | DECISION_LOG | [DECISION_LOG.md](DECISION_LOG.md) | 김한승 | 0.9 | APPROVED (2026-12-07) |
| `fresh-adventure` | Document Index | [README.md](README.md) | 김한승 | — | — |
| `fresh-adventure` | Context Registry (this file) | [CONTEXT_REGISTRY.md](CONTEXT_REGISTRY.md) | 김한승 | 0.5 | Reference |
| `fresh-adventure` | TEAM_ROLES | [planning/TEAM_ROLES.md](planning/TEAM_ROLES.md) | 김한승 | 0.11 | PROPOSED (v0.10 APPROVED 2026-12-07 is the baseline) |
| `fresh-adventure` | PTS | [planning/PTS.md](planning/PTS.md) | 김한승 | 1.0 | APPROVED (2026-12-01) |
| `fresh-adventure` | PTS v0.3 (review record) | [planning/PTS_v0.3.md](planning/PTS_v0.3.md) | 김한승 | 0.3 | DRAFT (retained record) |
| `fresh-adventure` | Proposal | [proposal/README.md](proposal/README.md) | 김민지 | 5.2 | APPROVED (2026-12-03, D-006) |
| `fresh-adventure` | PERSONA | [planning/PERSONA.md](planning/PERSONA.md) | 이선진 | 0.5 | DRAFT |
| `fresh-adventure` | MVP | [planning/MVP.md](planning/MVP.md) | 김한승 | 0.6 | DRAFT |
| `fresh-adventure` | USER_SCENARIO | [planning/USER_SCENARIO.md](planning/USER_SCENARIO.md) | 이선진 | 0.1 | DRAFT |
| `fresh-adventure` | MARKET_RESEARCH | [planning/MARKET_RESEARCH.md](planning/MARKET_RESEARCH.md) | 지혜인 | 0.11 | DRAFT |
| `fresh-adventure` | COMPETITOR_ANALYSIS | [planning/COMPETITOR_ANALYSIS.md](planning/COMPETITOR_ANALYSIS.md) | 지혜인 | 0.3 | DRAFT |
| `fresh-adventure` | COMPETITOR_ANALYSIS evidence | [planning/COMPETITOR_ANALYSIS_EVIDENCE.md](planning/COMPETITOR_ANALYSIS_EVIDENCE.md) | 지혜인 | 0.1 | DRAFT |
| `fresh-adventure` | BUSINESS_ANALYTICS | [analytics/BUSINESS_ANALYTICS.md](analytics/BUSINESS_ANALYTICS.md) | 이선진 | 0.5 | DRAFT |
| `fresh-adventure` | MARKETING_ANALYTICS | [analytics/MARKETING_ANALYTICS.md](analytics/MARKETING_ANALYTICS.md) | 지혜인 | 0.4 | DRAFT |
| `fresh-adventure` | MARKETING_ANALYTICS evidence | [analytics/MARKETING_ANALYTICS_EVIDENCE.md](analytics/MARKETING_ANALYTICS_EVIDENCE.md) | 지혜인 | 0.4 | DRAFT |
| `fresh-adventure` | 대표품목_16개_확정안 | [analytics/대표품목_16개_확정안.md](analytics/대표품목_16개_확정안.md) | Not assigned (author 지혜인) | — | Team decision record (D-005) |
| `fresh-adventure` | 대표품목_키워드_v2 | [analytics/대표품목_키워드_v2.md](analytics/대표품목_키워드_v2.md) | Not assigned (author 지혜인) | v2 (file name) | Team review pending |
| `fresh-adventure` | TECHSTACK | [architecture/TECHSTACK.md](architecture/TECHSTACK.md) | 김민지 | 0.4 | APPROVED (2026-12-08) |
| `fresh-adventure` | ROADMAP | [management/ROADMAP.md](management/ROADMAP.md) | 지혜인 | 0.5 | DRAFT |
| `fresh-adventure` | Weekly logs | [weekly/](weekly/) | 지혜인 | — | Ongoing |
| `fresh-adventure-data` | CLAUDE.md, AGENTS.md, docs/README.md | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | 김민지 | — | — |
| `fresh-adventure-data` | SHARED_CONTEXT | `docs/SHARED_CONTEXT.md` | 김한승 (global context) | 0.4 | PROPOSED |
| `fresh-adventure-data` | DATA_SPEC (incl. data dictionary) | `docs/DATA_SPEC.md` | 김민지 | 0.1 | DRAFT |
| `fresh-adventure-be` | CLAUDE.md, AGENTS.md, docs/README.md | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | 김한승 | — | — |
| `fresh-adventure-be` | SHARED_CONTEXT | `docs/SHARED_CONTEXT.md` | 김한승 (global context) | 0.4 | PROPOSED |
| `fresh-adventure-fe` | CLAUDE.md, AGENTS.md, docs/README.md | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | 지혜인 | — | — |
| `fresh-adventure-fe` | SHARED_CONTEXT | `docs/SHARED_CONTEXT.md` | 김한승 (global context) | 0.4 | PROPOSED |

---

## 2. Planned Documents (not yet created; location per D-002 as amended by D-008)

| Repository | Document | Path | Owner | Version | Status |
| --- | --- | --- | --- | --- | --- |
| `fresh-adventure` | PRD | `docs/planning/` | 김한승 | — | Planned |
| `fresh-adventure` | ARCHITECTURE (system level) | `docs/architecture/` | 김민지 | — | Planned |
| `fresh-adventure` | DATA_CONTRACT | `docs/contracts/` | 김민지 (source, mart); 김한승 (analytical output, API, consolidation) | — | Planned |
| `fresh-adventure` | API_SPEC | `docs/contracts/` | 김한승 | — | Planned |
| `fresh-adventure` | ANALYTICS (common definitions, validation criteria) | `docs/analytics/` | 김한승 | — | Planned |
| `fresh-adventure` | TEST_PLAN (project-wide) | `docs/testing/` | 김한승 | — | Planned |
| `fresh-adventure` | Security guide | `docs/` (name open, D-002) | 김한승 | — | Planned |
| `fresh-adventure-data` | DATA_FEASIBILITY | `docs/` | 김한승 | — | Planned |
| `fresh-adventure-data` | ERD | `docs/` | 김민지 | — | Planned |
| `fresh-adventure-be` | AI_CONTEXT, AI_EVALUATION | `docs/` | 김한승 | — | Planned |
| `fresh-adventure-fe` | DESIGN (incl. BI visualization section by 김민지) | `docs/` | 지혜인 | — | Planned |
| `fresh-adventure-fe` | USER_TEST (publishable materials) | `docs/` | 지혜인 | — | Planned |

Other detailed technical documents (collection, preprocessing, pipeline, LLM and RAG design, screen specifications, repository architecture and testing) are created in the implementing repository when needed (D-008) and listed here when created.

---

## Revision History

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-12-03 | Reference | Initial registry: owners by member, existing and planned context documents, repository context files, open gaps |
| 0.2 | 2026-12-07 | Reference | Refreshed to current documents; repository owners (D-007, PROPOSED) |
| 0.3 | 2026-12-07 | Reference | DECISION_LOG 0.9 (D-008 PROPOSED); §3 notes the proposed placement without changing locations (D-002 in force) |
| 0.4 | 2026-12-07 | Reference | Limited to repository, path, owner, version, and status. Removed owners-by-member and open-gap sections (gaps tracked in DECISION_LOG follow-ups, repository issues, or the Notion kanban). Planned locations per D-008; conventions v0.4, TEAM_ROLES v0.10, D-007, D-008 approved (2026-12-07) |
| 0.5 | 2026-12-08 | Reference | TECHSTACK moved from Planned to Existing (v0.4 APPROVED, 2026-12-08). data, be, fe SHARED_CONTEXT 0.3 (#58) |
| 0.6 | 2026-12-08 | Reference | MVP 0.5, BUSINESS_ANALYTICS 0.4, MARKETING_ANALYTICS_EVIDENCE 0.4 (item labels aligned with MVP §2.1) |
| 0.7 | 2026-12-08 | Reference | MVP 0.6; data, be, fe SHARED_CONTEXT 0.4 (TECHSTACK v0.4 synced, #58) |
