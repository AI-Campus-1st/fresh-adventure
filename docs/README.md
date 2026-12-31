# Document Index

Index of project documents. Each document's own header is authoritative for version and status; TEAM_ROLES §5 is authoritative for ownership.

## Documents

| Document | Path | Owner (per TEAM_ROLES §5) | Version | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| RULES | [RULES.md](../RULES.md) | 김한승 | 0.8 | PROPOSED (v0.7 APPROVED 2026-12-03 is the baseline) | Project-wide governance and quality standards |
| CLAUDE.md | [CLAUDE.md](../CLAUDE.md) | 김한승 (root CLAUDE/AGENTS) | — | — | AI execution protocol (D-001); no version field |
| AGENTS.md | [AGENTS.md](../AGENTS.md) | 김한승 (root CLAUDE/AGENTS) | — | — | Minimal compatibility file (D-001); no version field |
| README | [README.md](../README.md) | 김한승 | — | — | Repository overview (Korean); no version field |
| Conventions | [conventions.md](conventions.md) | Not listed in §5 (header owner: 김한승) | 0.5 | PROPOSED (v0.4 APPROVED 2026-12-07 is the baseline) | Branch, commit, PR, secret, and data-file rules; repository ownership and risk-based merge approval; main Level 2 by document owner (D-007) |
| DECISION_LOG | [DECISION_LOG.md](DECISION_LOG.md) | 김한승 | 0.12 | APPROVED (2026-12-07) | D-001–D-008; D-009–D-011 PROPOSED |
| PTS | [planning/PTS.md](planning/PTS.md) | 김한승 | 1.0 | APPROVED (2026-12-01) | Product strategy baseline (D-003) |
| PTS v0.3 | [planning/PTS_v0.3.md](planning/PTS_v0.3.md) | 김한승 | 0.3 | DRAFT (header) | Review record of the draft approved as PTS v1.0; not a baseline |
| TEAM_ROLES | [planning/TEAM_ROLES.md](planning/TEAM_ROLES.md) | 김한승 | 0.13 | PROPOSED (v0.10 APPROVED 2026-12-07 is the baseline) | v0.11: DA4 and simulation function ownership (#60); v0.12: first-presentation follow-up, final presentation, R22 |
| PERSONA | [planning/PERSONA.md](planning/PERSONA.md) | 이선진 | 0.6 | APPROVED | |
| MVP | [planning/MVP.md](planning/MVP.md) | 김한승 | 0.8 | DRAFT | MVP scope and acceptance criteria |
| USER_SCENARIO | [planning/USER_SCENARIO.md](planning/USER_SCENARIO.md) | 이선진 | 0.3 | APPROVED | |
| MARKET_RESEARCH | [planning/MARKET_RESEARCH.md](planning/MARKET_RESEARCH.md) | 지혜인 | 0.12 | DRAFT | |
| COMPETITOR_ANALYSIS | [planning/COMPETITOR_ANALYSIS.md](planning/COMPETITOR_ANALYSIS.md) | 지혜인 | 0.5 | DRAFT | |
| COMPETITOR_ANALYSIS evidence | [planning/COMPETITOR_ANALYSIS_EVIDENCE.md](planning/COMPETITOR_ANALYSIS_EVIDENCE.md) | 지혜인 (COMPETITOR_ANALYSIS) | 0.1 | DRAFT | Source records for COMPETITOR_ANALYSIS |
| BUSINESS_ANALYTICS | [analytics/BUSINESS_ANALYTICS.md](analytics/BUSINESS_ANALYTICS.md) | 이선진 | 0.18 | DRAFT | BS01–BS03 |
| MARKETING_ANALYTICS | [analytics/MARKETING_ANALYTICS.md](analytics/MARKETING_ANALYTICS.md) | 지혜인 | 0.13 | DRAFT | MK01–MK04 |
| MARKETING_ANALYTICS evidence | [analytics/MARKETING_ANALYTICS_EVIDENCE.md](analytics/MARKETING_ANALYTICS_EVIDENCE.md) | 지혜인 (MARKETING_ANALYTICS) | 0.8 | DRAFT | Evidence for MK01 relative interest growth and MK04 briefing-signal criteria |
| 대표품목_16개_확정안 | [analytics/대표품목_16개_확정안.md](analytics/대표품목_16개_확정안.md) | Not listed in §5 (author: 지혜인) | — | 확정 (team decision, 2026-12-01) | Decision record for D-005 |
| 대표품목_키워드_v2 | [analytics/대표품목_키워드_v2.md](analytics/대표품목_키워드_v2.md) | Not listed in §5 (author: 지혜인) | v2 (file name) | 팀 검토 전 | Keyword and category list for DataLab requests |
| Proposal | [proposal/README.md](proposal/README.md) | 김민지 | 5.5 (current) | APPROVED (2026-12-16, #146) | D-006. Earlier versions are records; v4.5 is a non-binding reference. Versions listed in the folder README |
| ROADMAP | [management/ROADMAP.md](management/ROADMAP.md) | 지혜인 | 0.11 | DRAFT | Project schedule |
| TECHSTACK | [architecture/TECHSTACK.md](architecture/TECHSTACK.md) | 김민지 | 0.9 | DRAFT (0.8 APPROVED) | Common technology stack; [Open] items after MVP (#44) |
| ARCHITECTURE | [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md) | 김민지 | 0.8 | DRAFT (0.5 APPROVED) | System level: repositories, data flow and ETL order, shared Compose, database |
| Context Registry | [CONTEXT_REGISTRY.md](CONTEXT_REGISTRY.md) | 김한승 | 0.8 | Reference | Repository, path, owner, version, and status of context documents in all four repositories |
| PRD | [planning/PRD.md](planning/PRD.md) | 김한승 | 0.4 | DRAFT | Functional behavior, acceptance, and briefing copy by MVP feature |
| ANALYTICS | [analytics/ANALYTICS.md](analytics/ANALYTICS.md) | 김한승 | 0.9 | DRAFT | Common analytical rules and Sourcing Grade (SG01); links indicator owners |
| DATA_CONTRACT | [contracts/DATA_CONTRACT.md](contracts/DATA_CONTRACT.md) | 김민지 (source, mart); 김한승 (analytical output, API, consolidation) | 0.7 | DRAFT (0.5 APPROVED) | DATA–BE handoff objects and semantics |
| API_SPEC | [contracts/API_SPEC.md](contracts/API_SPEC.md) | 김한승 | 0.10 | DRAFT | Proposed HTTP API; absorbs issue #14 |
| TEST_PLAN | [testing/TEST_PLAN.md](testing/TEST_PLAN.md) | 김한승 | 0.4 | DRAFT | V1–V9, PV1, S1, MVP acceptance mapping, release evidence |

## Planned documents (not yet created)

Locations follow D-002 as amended by D-008; detailed technical documents go to the implementing repository. See [CONTEXT_REGISTRY](CONTEXT_REGISTRY.md) §2 for the planned repository and path.

| Document | Owner (per TEAM_ROLES §5) |
| --- | --- |
| DESIGN | 지혜인 |

Documents in the data, backend, and frontend repositories (for example DATA_SPEC, DATA_FEASIBILITY, AI_CONTEXT, AI_EVALUATION) are listed in [CONTEXT_REGISTRY](CONTEXT_REGISTRY.md) §1. As of commit `963d917` with the context drafts v0.1 (PRD, ANALYTICS, DATA_CONTRACT, API_SPEC, TEST_PLAN), 2026-12-08. Update this index in the same PR whenever a document's version or status changes.
