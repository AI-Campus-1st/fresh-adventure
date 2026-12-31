# fresh-adventure — Context Registry

| Item | Value |
| --- | --- |
| Document | CONTEXT_REGISTRY.md |
| Version | 0.62 |
| Status | Reference — snapshot, not an authority |
| Date | 2026-12-31 |
| As of | Main repository rows checked against the document headers at `origin/main` `9f003ed` (#109); data, be, and fe rows as recorded in the revision history |
| Document owner | 김한승 (global context owner, TEAM_ROLES §6) |
| Scope | Repository, path, owner, version, and status of the main context documents in the four repositories. Nothing else |
| Related | [Document Index](README.md) (main repository documents), [TEAM_ROLES.md](planning/TEAM_ROLES.md) §5–§6 (ownership), [DECISION_LOG.md](DECISION_LOG.md) D-002 as amended by D-008 (placement) |

> **Authority.** Each document's header is authoritative for its version and status. TEAM_ROLES §5–§6 is authoritative for ownership. If this registry disagrees with either, the source prevails. Open issues are tracked in each repository's issues or the Notion kanban, not here.

---

## 1. Existing Documents

| Repository | Document | Path | Owner | Version | Status |
| --- | --- | --- | --- | --- | --- |
| `fresh-adventure` | RULES | [RULES.md](../RULES.md) | 김한승 | 0.8 | PROPOSED (v0.7 APPROVED 2026-12-03 is the baseline) |
| `fresh-adventure` | CLAUDE.md, AGENTS.md (root) | [CLAUDE.md](../CLAUDE.md), [AGENTS.md](../AGENTS.md) | 김한승 | — | — (D-001) |
| `fresh-adventure` | README (root) | [README.md](../README.md) | 김한승 | — | — |
| `fresh-adventure` | conventions | [conventions.md](conventions.md) | 김한승 | 0.5 | PROPOSED (v0.4 APPROVED 2026-12-07 is the baseline) |
| `fresh-adventure` | DECISION_LOG | [DECISION_LOG.md](DECISION_LOG.md) | 김한승 | 0.10 | APPROVED (2026-12-07); D-009 PROPOSED |
| `fresh-adventure` | Document Index | [README.md](README.md) | 김한승 | — | — |
| `fresh-adventure` | Context Registry (this file) | [CONTEXT_REGISTRY.md](CONTEXT_REGISTRY.md) | 김한승 | 0.18 | Reference |
| `fresh-adventure` | TEAM_ROLES | [planning/TEAM_ROLES.md](planning/TEAM_ROLES.md) | 김한승 | 0.13 | PROPOSED (v0.10 APPROVED 2026-12-07 is the baseline) |
| `fresh-adventure` | PTS | [planning/PTS.md](planning/PTS.md) | 김한승 | 1.0 | APPROVED (2026-12-01) |
| `fresh-adventure` | PTS v0.3 (review record) | [planning/PTS_v0.3.md](planning/PTS_v0.3.md) | 김한승 | 0.3 | DRAFT (retained record) |
| `fresh-adventure` | Proposal | [proposal/README.md](proposal/README.md) | 김민지 | 5.5 | APPROVED (2026-12-16, #146) |
| `fresh-adventure` | PERSONA | [planning/PERSONA.md](planning/PERSONA.md) | 이선진 | 0.6 | APPROVED |
| `fresh-adventure` | MVP | [planning/MVP.md](planning/MVP.md) | 김한승 | 0.8 | DRAFT |
| `fresh-adventure` | USER_SCENARIO | [planning/USER_SCENARIO.md](planning/USER_SCENARIO.md) | 이선진 | 0.3 | APPROVED |
| `fresh-adventure` | MARKET_RESEARCH | [planning/MARKET_RESEARCH.md](planning/MARKET_RESEARCH.md) | 지혜인 | 0.12 | DRAFT |
| `fresh-adventure` | COMPETITOR_ANALYSIS | [planning/COMPETITOR_ANALYSIS.md](planning/COMPETITOR_ANALYSIS.md) | 지혜인 | 0.5 | DRAFT |
| `fresh-adventure` | COMPETITOR_ANALYSIS evidence | [planning/COMPETITOR_ANALYSIS_EVIDENCE.md](planning/COMPETITOR_ANALYSIS_EVIDENCE.md) | 지혜인 | 0.1 | DRAFT |
| `fresh-adventure` | BUSINESS_ANALYTICS | [analytics/BUSINESS_ANALYTICS.md](analytics/BUSINESS_ANALYTICS.md) | 이선진 | 0.8 | DRAFT |
| `fresh-adventure` | MARKETING_ANALYTICS | [analytics/MARKETING_ANALYTICS.md](analytics/MARKETING_ANALYTICS.md) | 지혜인 | 0.13 | DRAFT |
| `fresh-adventure` | MARKETING_ANALYTICS evidence | [analytics/MARKETING_ANALYTICS_EVIDENCE.md](analytics/MARKETING_ANALYTICS_EVIDENCE.md) | 지혜인 | 0.8 | DRAFT |
| `fresh-adventure` | 대표품목_16개_확정안 | [analytics/대표품목_16개_확정안.md](analytics/대표품목_16개_확정안.md) | Not assigned (author 지혜인) | — | Team decision record (D-005) |
| `fresh-adventure` | 대표품목_키워드_v2 | [analytics/대표품목_키워드_v2.md](analytics/대표품목_키워드_v2.md) | Not assigned (author 지혜인) | v2 (file name) | Team review pending |
| `fresh-adventure` | TECHSTACK | [architecture/TECHSTACK.md](architecture/TECHSTACK.md) | 김민지 | 0.9 | APPROVED (2026-12-31, main #205) |
| `fresh-adventure` | ARCHITECTURE (system level) | [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md) | 김민지 | 0.8 | APPROVED (2026-12-31, main #205) |
| `fresh-adventure` | ROADMAP | [management/ROADMAP.md](management/ROADMAP.md) | 지혜인 | 0.11 | DRAFT |
| `fresh-adventure` | Weekly logs | [weekly/](weekly/) | 지혜인 | — | Ongoing |
| `fresh-adventure-data` | CLAUDE.md, AGENTS.md, docs/README.md | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | 김민지 | — | — |
| `fresh-adventure-data` | SHARED_CONTEXT | `docs/SHARED_CONTEXT.md` | 김한승 (global context) | 0.4 | PROPOSED |
| `fresh-adventure-data` | DATA_SPEC (incl. data dictionary) | `docs/DATA_SPEC.md` | 김민지 | 0.8 | APPROVED (2026-12-31, main #205) |
| `fresh-adventure-data` | ERD | `docs/ERD.md` | 김민지 | 0.8 | APPROVED (2026-12-31, main #205) |
| `fresh-adventure-be` | CLAUDE.md, AGENTS.md, docs/README.md | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | 김한승 | — | — |
| `fresh-adventure-be` | SHARED_CONTEXT | `docs/SHARED_CONTEXT.md` | 김한승 (global context) | 0.4 | PROPOSED |
| `fresh-adventure-fe` | CLAUDE.md, AGENTS.md, docs/README.md | `CLAUDE.md`, `AGENTS.md`, `docs/README.md` | 지혜인 | — | — |
| `fresh-adventure-fe` | SHARED_CONTEXT | `docs/SHARED_CONTEXT.md` | 김한승 (global context) | 0.4 | PROPOSED |
| `fresh-adventure-fe` | DESIGN (incl. BI visualization section by 김민지) | `docs/DESIGN.md` | 지혜인 | 0.7.14 | DRAFT |
| `fresh-adventure-fe` | USER_TEST (PV1 plan) and USER_TEST_SCRIPT (session script) | `docs/USER_TEST.md`, `docs/USER_TEST_SCRIPT.md` | 지혜인 | 0.1 | DRAFT |
| `fresh-adventure` | PRD | [planning/PRD.md](planning/PRD.md) | 김한승 | 0.4 | DRAFT |
| `fresh-adventure` | DATA_CONTRACT | [contracts/DATA_CONTRACT.md](contracts/DATA_CONTRACT.md) | 김민지 (source, mart); 김한승 (analytical output, API, consolidation) | 0.7 | APPROVED (2026-12-31, main #205) |
| `fresh-adventure` | API_SPEC | [contracts/API_SPEC.md](contracts/API_SPEC.md) | 김한승 | 0.11 | DRAFT |
| `fresh-adventure` | ANALYTICS | [analytics/ANALYTICS.md](analytics/ANALYTICS.md) | 김한승 | 0.9 | DRAFT |
| `fresh-adventure` | TEST_PLAN | [testing/TEST_PLAN.md](testing/TEST_PLAN.md) | 김한승 | 0.5 | DRAFT |
| `fresh-adventure-data` | DATA_FEASIBILITY | `docs/DATA_FEASIBILITY.md` | 이선진 (TEAM_ROLES v0.11, PROPOSED; 김한승 under the approved v0.10) | 0.2 | DRAFT |
| `fresh-adventure-be` | AI_CONTEXT, AI_EVALUATION | `docs/AI_CONTEXT.md`, `docs/AI_EVALUATION.md` | 김한승 | AI_CONTEXT 0.4, AI_EVALUATION 0.4 | DRAFT |

---

## 2. Planned Documents (not yet created; location per D-002 as amended by D-008)

| Repository | Document | Path | Owner | Version | Status |
| --- | --- | --- | --- | --- | --- |
| `fresh-adventure` | Security guide | `docs/` (name open, D-002) | 김한승 | — | Planned |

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
| 0.8 | 2026-12-08 | Reference | PRD, ANALYTICS, DATA_CONTRACT, API_SPEC, TEST_PLAN (main), DATA_SPEC and DATA_FEASIBILITY (data), AI_CONTEXT and AI_EVALUATION (be) moved from Planned to Existing; ERD stays planned; this file's own row corrected. DATA_SPEC row from #68 kept once; DATA_FEASIBILITY owner per TEAM_ROLES v0.11 (data PR #23 merged) |
| 0.9 | 2026-12-09 | Reference | MVP 0.7, ANALYTICS 0.2, TEST_PLAN 0.2 (main), AI_EVALUATION 0.2 (be): schedule dates aligned with ROADMAP v0.6 (working days); ROADMAP 0.6 |
| 0.10 | 2026-12-09 | Reference | API_SPEC 0.2 (aligned with be #9, #10) |
| 0.11 | 2026-12-10 | Reference | 김민지 documents: proposal 5.4 APPROVED (2026-12-10; #87, record #97), TECHSTACK 0.5 APPROVED (2026-12-09), DATA_SPEC 0.2 APPROVED (2026-12-10; data #48, record data #53), DATA_CONTRACT 0.2 (#89); ARCHITECTURE 0.1 (main #88) and ERD 0.2 (data #42, #43) moved from Planned to Existing; this file's own row corrected |
| 0.12 | 2026-12-10 | Reference | DATA_CONTRACT 0.3 (units form agreed in #94; PR #101) |
| 0.13 | 2026-12-10 | Reference | 김민지 documents: ARCHITECTURE 0.2 (#100), DATA_CONTRACT 0.4 (§1.1 ten marts), DATA_SPEC 0.3 DRAFT (data #57; 0.2 stays APPROVED), TECHSTACK 0.6 APPROVED (2026-12-10; #103, record #111) |
| 0.14 | 2026-12-10 | Reference | 김한승 documents after D-009 (#104, PR #109): RULES 0.8 PROPOSED, conventions 0.5 PROPOSED (v0.7 and v0.4 APPROVED stay the baselines), DECISION_LOG 0.10 (D-009 PROPOSED), MVP 0.8. MARKETING_ANALYTICS 0.11 (#108). TECHSTACK 0.7 APPROVED (2026-12-10; data #58 team agreement, PR #114). This file's own row and As of corrected; main repository rows checked against document headers |
| 0.15 | 2026-12-10 | Reference | 김민지 documents: DATA_SPEC 0.3 APPROVED (2026-12-10; data #60 team agreement, record data #61) |
| 0.16 | 2026-12-10 | Reference | 김민지 documents after data PR #59 (MK02 and MK04 marts): DATA_CONTRACT 0.5, ARCHITECTURE 0.3, DATA_SPEC 0.4 DRAFT (0.3 stays APPROVED), ERD 0.3 |
| 0.17 | 2026-12-10 | Reference | 김민지 documents: DATA_SPEC 0.4 APPROVED (2026-12-10; data #67 team agreement, record data #68) |
| 0.18 | 2026-12-11 | Reference | 김민지 documents: DATA_SPEC 0.5 DRAFT (§7.3 SG01 link, data #69; 0.4 stays APPROVED), ERD 0.4 DRAFT (`mk_weekly_surge` CHECKs, data #71) |
| 0.19 | 2026-12-14 | Reference | 김민지 documents approved by team agreement (main issue #104) on 2026-12-14: ARCHITECTURE 0.3 and DATA_CONTRACT 0.5 (main #125), DATA_SPEC 0.5 (data #73), ERD 0.4 (data #74; first approval) |
| 0.20 | 2026-12-14 | Reference | 김민지 documents after data PR #72 (database users): ARCHITECTURE 0.4 DRAFT, ERD 0.5 DRAFT (0.3 and 0.4 stay APPROVED). DATA_SPEC 0.5 wording only (§7.3), stays APPROVED |
| 0.21 | 2026-12-15 | Reference | 김민지 documents: DATA_SPEC 0.6 DRAFT (§6 monthly volume mart to 2026-10, data PR #80; 0.5 stays APPROVED) |
| 0.23 | 2026-12-15 | Reference | 지혜인 documents: COMPETITOR_ANALYSIS 0.5 DRAFT (Agriticker, ChatGPT field test) |
| 0.22 | 2026-12-15 | Reference | 지혜인 documents: DESIGN moved from Planned to Existing — `fresh-adventure-fe` `docs/DESIGN.md` 0.7 DRAFT (fe #35, merged 2026-12-14) |
| 0.24 | 2026-12-16 | Reference | 김민지 documents approved by team agreement (main issue #104) on 2026-12-16: ARCHITECTURE 0.4 (main #129), DATA_SPEC 0.6 (data #83), ERD 0.5 (data #78) |
| 0.25 | 2026-12-16 | Reference | 김민지 documents: ERD 0.6 DRAFT (§3 `settlement_volume_monthly` 1117 rows, data PR #86; 0.5 stays APPROVED) |
| 0.26 | 2026-12-16 | Reference | 김민지 documents: TECHSTACK 0.8 APPROVED (2026-12-16; main #139 team agreement; §4.6 RAG documents, DA4) |
| 0.27 | 2026-12-16 | Reference | 지혜인 documents: MARKETING_ANALYTICS_EVIDENCE 0.8 DRAFT (relative interest values aligned with the MK01 mart) |
| 0.28 | 2026-12-16 | Reference | 김한승 documents: API_SPEC 0.4 DRAFT (0.3 `POST /v1/simulations` fields, main #149; 0.4 `/items/{item_id}/onset` and `/briefing` implemented, be #22 and #23); PRD 0.2 DRAFT (§3 briefing card names, main #147) |
| 0.29 | 2026-12-16 | Reference | 김민지 documents: ERD 0.6 APPROVED (2026-12-16; data #87 team agreement) |
| 0.30 | 2026-12-16 | Reference | 이선진 documents: PERSONA 0.6 APPROVED and USER_SCENARIO 0.3 APPROVED (2026-12-16; main issue #132 team agreement, recorded by 이선진). 김한승 documents: PRD 0.3 DRAFT (§3 summary line and evidence gap line wording, be #23) |
| 0.31 | 2026-12-16 | Reference | 지혜인 documents: MARKETING_ANALYTICS 0.12 DRAFT (growth-with-interest card name 거래 성장·관심 우위 and sentence, main #152) |
| 0.32 | 2026-12-16 | Reference | 김민지 documents: proposal 5.5 APPROVED (2026-12-16; GitHub Approve by 지혜인, 이선진, 김한승 on #146, team agreement main issue #104) |
| 0.33 | 2026-12-16 | Reference | 김한승 documents: PRD 0.4 DRAFT (§3 growth-with-interest card name 거래 성장·관심 우위 and summary sentence, main #152, #153; be #26) |
| 0.34 | 2026-12-16 | Reference | 김한승 documents: TEST_PLAN 0.3 DRAFT (scope MVP v0.8 and 기획안 v5.5; first-demonstration checklist) |
| 0.35 | 2026-12-16 | Reference | 김한승 documents: API_SPEC 0.5 DRAFT (§3.2 AI01 research contract, 12/18 scope, AI 해석 mode, and 메모 반영 from main issue #157; implemented in be #27 and #30). be: AI_CONTEXT 0.4 and AI_EVALUATION 0.4 DRAFT (be main `076999f`; AI01 research §5, exploratory runs) |
| 0.36 | 2026-12-16 | Reference | 김한승 documents: ANALYTICS 0.4 DRAFT (§2.6 grade levels S–D and N/A; three-level candidate not used; main #159). Row corrected from 0.2 (0.3 was not recorded) |
| 0.37 | 2026-12-17 | Reference | 김한승 documents: ANALYTICS 0.5 and TEST_PLAN 0.4 DRAFT (first-demonstration grade display with "명세 승인 전 · 경계 미확정", main issue #157) |
| 0.39 | 2026-12-21 | Reference | 김민지 documents: ARCHITECTURE 0.5 DRAFT (§4.1 `alembic_version` owner, main issue #129); 0.4 stays APPROVED. 0.38 is used by open PRs #162 and #165 |
| 0.40 | 2026-12-21 | Reference | 지혜인 documents: ROADMAP 0.9 DRAFT (first-presentation feedback follow-up; AWS cost rules, R22 decided); TEAM_ROLES 0.11 → 0.12 PROPOSED (main #166 merged). Takes 0.40 because 0.39 merged first; 0.38 stays with open PR #162 |
| 0.41 | 2026-12-21 | Reference | 김한승 documents: ANALYTICS 0.6 DRAFT (§2.6 tie rules agreed by all four members in main #159; S–D levels marked as the PTS §8.2 initial plan, D4 open). Opened on 2026-12-17 as 0.38; takes 0.41 because 0.39 and 0.40 merged first, so 0.38 is not used |
| 0.42 | 2026-12-21 | Reference | 김민지 documents: ARCHITECTURE 0.5 APPROVED (2026-12-21; main issue #168 team agreement). 0.41 is used by open PR #162 |
| 0.43 | 2026-12-21 | Reference | 지혜인 documents: MARKETING_ANALYTICS 0.13 DRAFT (§3 latest-26-weeks wording, data PR #94) |
| 0.44 | 2026-12-21 | Reference | 지혜인 documents: ROADMAP 0.10 DRAFT (data refresh schedule, main #171) |
| 0.45 | 2026-12-21 | Reference | 김한승 documents: ANALYTICS 0.7 DRAFT (§2.6 boundary value to the upper grade; §4 link to the V4 criteria agreed in main #159 on 2026-12-21) |
| 0.46 | 2026-12-22 | Reference | 지혜인 documents: USER_TEST moved from Planned to Existing — `fresh-adventure-fe` `docs/USER_TEST.md` and `docs/USER_TEST_SCRIPT.md` 0.1 DRAFT (fe #68, merged 2026-12-22); ROADMAP 0.11 DRAFT (PV1 session date) |
| 0.47 | 2026-12-22 | Reference | 김한승 documents: ANALYTICS 0.8 DRAFT (§2.7, §4 D8: percentiles also in the sourcing grade radar; fe issue #72, four members, 2026-12-22) |
| 0.48 | 2026-12-22 | Reference | 김한승 documents: API_SPEC 0.6 DRAFT (AI02 report storage: §3.3 `GET /v1/reports` contract, §3.2 database storage, §4 `research_not_found`; be #34) |
| 0.49 | 2026-12-22 | Reference | 김민지 documents: ARCHITECTURE 0.6 DRAFT (§3.2 backend start command `alembic upgrade head` then `uvicorn`, be PR #34; §4.1 `alembic_version` owner on old volumes, data PR #108; §7 item 1 done); 0.5 stays APPROVED. 0.47 and 0.48 are used by open PRs #181 and #182 |
| 0.50 | 2026-12-22 | Reference | 김한승 documents: TEAM_ROLES 0.13 PROPOSED (§14.3 W4 12/21–12/23, 12/23 feature completion, 12/24 team day off; fe issue #64). Takes 0.50 because 0.47, 0.48, and 0.49 are used by open PRs #181, #182, and #183 |
| 0.51 | 2026-12-22 | Reference | 김한승 documents: API_SPEC 0.7 DRAFT (AI02 report draft and report: §3.4 `mode` `draft`/`report`, 10 sections with `source`, `result.outline`/`result.report`; be #35, fe issue #64). 0.49 is used by open PR #183 |
| 0.52 | 2026-12-23 | Reference | 지혜인 documents: DESIGN 0.7.13 DRAFT (fe #79: 도입 검토 wording, 0.7.12; fe #78: AI02 draft flow, revision memos, conversation history, favorites, 0.7.13; both merged 2026-12-23). Patch versions 0.7.1–0.7.11 were not recorded here |
| 0.53 | 2026-12-23 | Reference | 김한승 documents: ANALYTICS 0.9 DRAFT (§4 V4 result in aggregate, option (b); main #159), API_SPEC 0.8 DRAFT (SG01 grade endpoints with `display`; be #37) |
| 0.54 | 2026-12-23 | Reference | 지혜인 documents: DESIGN 0.7.14 DRAFT (fe #81, merged 2026-12-23 with be #37: SG01 V4 result (b) per main #159 and #189, grade and composite score hidden via `cohort.display`, per-input percentiles and the radar kept as a change made after seeing the V4 result, agreed by all four on main #159; 4-1 title `소싱 지표` and report section title from the API `title` under `inputs_only`). Takes 0.54 because 0.53 is used by open PR #188 |
| 0.55 | 2026-12-23 | Reference | 김민지 documents after data PR #103 (KAMIS retail reference-price mart `kamis_retail_monthly`, thirteen marts, zip v5): DATA_CONTRACT 0.6 DRAFT (§1.1), DATA_SPEC 0.7 DRAFT (data PR #109), ERD 0.7 DRAFT (data PR #103); 0.5, 0.6, and 0.6 stay APPROVED. Takes 0.55 because 0.53 is used by open PR #188 |
| 0.56 | 2026-12-23 | Reference | 김민지 documents: TECHSTACK 0.9 DRAFT (§4.2 automatic data refresh: `run_refresh.py` and cron on one server, main issue #171; LLM provider and model OpenAI `gpt-6.2-sol`, main issue #157); 0.8 stays APPROVED. ARCHITECTURE 0.7 DRAFT (§2 refresh run and cron, other deployments load the mart CSV files, thirteen marts after data PR #103; §6 deployment by each member, R21); 0.5 stays APPROVED. Takes 0.56 because 0.53 is used by open PR #188 |
| 0.57 | 2026-12-29 | Reference | 김한승 documents: API_SPEC 0.9 DRAFT (§3.5 `/v1/reviews`; §3.1 cost inputs, target margin, 24-month wholesale comparison, and retail reference price; be #33, #39, #40, #41) |
| 0.58 | 2026-12-29 | Reference | 김민지 documents after data PR #112 (supplier list marts `supplier` and `supplier_offer`, fifteen marts, zip v7; main issues #194, #195): DATA_CONTRACT 0.7 DRAFT (§1.1), ARCHITECTURE 0.8 DRAFT (§1–§3), DATA_SPEC 0.8 DRAFT and ERD 0.8 DRAFT (data PR #112); 0.5, 0.5, 0.6, and 0.6 stay APPROVED. Takes 0.58 because 0.57 is used by open PR #199 |
| 0.59 | 2026-12-31 | Reference | 김민지 documents: ARCHITECTURE 0.8, TECHSTACK 0.9, DATA_CONTRACT 0.7, DATA_SPEC 0.8, and ERD 0.8 APPROVED (2026-12-31; main issue #205 team agreement) |
| 0.60 | 2026-12-31 | Reference | 김한승 documents: API_SPEC 0.10 DRAFT (§3.6 supplier list and e-mail endpoints with their §4 error codes, be #43; descriptions completed in §3 `/v1/grades`, §3.2 `trace`, and §4 `/reviews` field locations) |
| 0.61 | 2026-12-31 | Reference | 김한승 documents: TEST_PLAN 0.5 DRAFT (§3.2 V1 results on zip v7, main issue #172) |
| 0.62 | 2026-12-31 | Reference | 김한승 documents: API_SPEC 0.11 DRAFT (§3.7 target cost before a quote, §3.8 login, §3.5 and §3.6 before login, §4 error codes; be #44, #45, #46, #49) |
