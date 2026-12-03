# fresh-adventure

AI-Campus-1st 캡스톤 프로젝트 fresh-adventure의 메인 레포입니다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | fresh-adventure |
| 제품명 | fresh-adventure |
| 팀명 | 땅굴탐험대 |
| 도메인 | Commerce Intelligence |
| 컨셉 | AI-powered Product Sourcing & Workflow Automation |
| 핵심 가치 | Intelligent Sourcing (근거 기반 소싱 후보 우선순위화) |

> **기획 방향 상태:** 제품 전략 기준은 [PTS v1.0](docs/planning/PTS.md)(Intelligent Sourcing, 2026-12-01 승인)입니다.
> 기획안은 [v5.2](docs/proposal/proposal_v5.2.md)(2026-12-03 승인, D-006)를 따릅니다. 기획안 v4.5 이하는 참고 기록이며 구속력이 없습니다. 이전 기준 PTS v0.2(Golden Time Discovery)는 대체되었습니다.

## 프로젝트 개요

fresh-adventure는 신규 상품을 소싱하는 커머스 MD를 위한 **AI 기반 소싱 리서치 자동화·의사결정 지원 서비스**입니다(개발 예정).
MD가 자연어로 소싱 조건을 요청하면, 공개 시장 데이터와 문서를 분석해 검토할 후보, 재현 가능한 소싱 등급(S~D, 근거 부족 시 N/A),
정량 근거, 관련 문서를 정리한 리서치 결과와 리포트를 제공합니다. MD가 판매가·매입가·판매량 가정을 넣으면 그 가정대로
매출·마진율·손익분기를 계산해 줍니다(도입 시뮬레이션). **최종 도입 결정은 MD가 합니다.**

| 항목 | 내용 |
| --- | --- |
| 주 사용자 | 중소형 온라인 커머스에서 신규 상품 소싱·도입을 담당하는 MD (직매입 우선) |
| 초기 카테고리 | 식품(신선·가공) 우선 검토, 최종 범위는 데이터 타당성 검토 후 결정 |
| 핵심 기능 | AI 소싱(소싱 브리핑 포함), 상품 탐색, 상품 인텔리전스(시장·소비자·가격 분석, 등급 근거), 후보 비교, 소싱 리포트, 도입 시뮬레이션, 도입 검토 기록(제안) |
| 후보 데이터 | 네이버 데이터랩, KOSIS, KAMIS, FIS 식품산업통계정보, 한국소비자원 참가격, 식품안전나라, 관세청 (일부 미검증, 데이터 타당성 검토에서 확정) |
| 하지 않는 것 | 실제 판매량·매출 예측, 최적 매입 수량, 공급사 협상, 발주 실행, 최종 도입 결정 |

- 기획안: [docs/proposal/](docs/proposal/) (현재 v5.2 승인, 버전 목록은 폴더 README 참고)
- 승인된 PTS 기준: [docs/planning/PTS.md](docs/planning/PTS.md) (v1.0, 2026-12-01 승인)
- 프로젝트 규칙: [RULES.md](RULES.md) (v0.7, 2026-12-03 승인)
- 문서 색인: [docs/README.md](docs/README.md) (문서별 버전·상태·담당)
- 컨셉 프로토타입(합성 데이터): [fresh-adventure-fe/prototype](https://github.com/AI-Campus-1st/fresh-adventure-fe/tree/main/prototype) (PR 병합 후 경로 유효)

여기에 적힌 기능은 모두 **계획 단계**입니다. 프로토타입의 수치·후보·문서는 실제 분석 결과가 아닙니다.
기획안 v3.1은 이전 가칭 "FreshLens"를, v3.1~v3.4는 이전 방향(Fresh Food Marketing Intelligence · Golden Time Discovery)을 사용합니다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트 기간 | 2026-11-24 ~ 2027-01-07 |
| 최종 경연 | 2027-01-08 |
| 팀 인원 | 4명 |

## 레포 목록

| 레포 | 공개 | 역할 |
| --- | --- | --- |
| [fresh-adventure](https://github.com/AI-Campus-1st/fresh-adventure) | Public | 프로젝트 문서, 관리, 공유 계약(데이터·API), 산출물 |
| [fresh-adventure-data](https://github.com/AI-Campus-1st/fresh-adventure-data) | Private | 데이터 수집, 전처리, 분석, 검증, 적재 |
| [fresh-adventure-fe](https://github.com/AI-Campus-1st/fresh-adventure-fe) | Public | 사용자 화면, 데이터 시각화, 컨셉 프로토타입 |
| [fresh-adventure-be](https://github.com/AI-Campus-1st/fresh-adventure-be) | Private | API 서비스, DB 조회, 비즈니스 로직, AI·LLM 연동 |

Private 레포는 팀원만 접근할 수 있습니다.

## 레포별 책임 범위

- **fresh-adventure (이 레포):** 승인된 문서, 프로젝트 관리, 공유 아키텍처 명세, 공유 데이터·API 계약, 주간일지, 아키텍처 결정 기록(ADR), 공개 산출물을 관리합니다.
  운영 코드, 인증 정보, 제한된 데이터는 두지 않습니다.
- **fresh-adventure-data:** 데이터를 수집·처리하고 분석 결과 테이블을 만듭니다. 원본 데이터는 Git에 올리지 않습니다.
- **fresh-adventure-be:** 분석 결과를 API로 제공하고 AI·LLM 기능을 연결합니다. 분석 계산을 다시 구현하지 않습니다.
- **fresh-adventure-fe:** 사용자 화면과 시각화를 보여 줍니다. 비밀값을 두지 않고, 외부 서비스는 백엔드를 거쳐서만 호출합니다.

## 문서 안내

| 경로 | 내용 |
| --- | --- |
| [RULES.md](RULES.md) | 프로젝트 공통 규칙 (거버넌스·분석·보안·협업) |
| [docs/README.md](docs/README.md) | 문서 색인 (문서별 버전·상태·담당) |
| [docs/DECISION_LOG.md](docs/DECISION_LOG.md) | 주요 결정 기록 |
| [docs/proposal/](docs/proposal/) | 버전별 기획안 (현재: v5.2 승인) |
| [docs/planning/](docs/planning/) | PTS, 팀 역할, 시장조사, MVP·PRD 등 기획·요구사항 |
| [docs/architecture/](docs/architecture/) | 시스템 아키텍처 명세 |
| [docs/data/](docs/data/) | 데이터 출처, 스키마, 데이터 사전 |
| [docs/analytics/](docs/analytics/) | 분석 방법론과 지표 정의 |
| [docs/contracts/](docs/contracts/) | 레포 간 공유 데이터·API 계약 |
| [docs/design/](docs/design/) | UI/UX 디자인과 와이어프레임 |
| [docs/management/](docs/management/) | 로드맵, 회의록, 프로젝트 관리 |
| [docs/weekly/](docs/weekly/) | 주간일지 |
| [docs/adr/](docs/adr/) | 상세 아키텍처 결정 기록 (결정 목록은 DECISION_LOG) |
| [docs/testing/](docs/testing/) | 테스트 전략과 검증 보고서 |
| [docs/deployment/](docs/deployment/) | 배포·운영 가이드 |
| [docs/conventions.md](docs/conventions.md) | 브랜치·커밋·PR·비밀값 관리 규칙 |
| [assets/](assets/) | 다이어그램, 스크린샷, 브랜딩 자료 |
| [deliverables/](deliverables/) | 발표 자료, 보고서, 회고 |

## 현재 상태

현재 기준:

- 제품 전략: PTS v1.0(Intelligent Sourcing) 승인 (2026-12-01). PTS v0.2는 대체됨
- 기획안: v5.2 승인 (2026-12-03, D-006)
- 평가 대상: 대표 품목 16개 (D-005)
- 컨셉 프로토타입(합성 데이터, 시뮬레이션 AI): `fresh-adventure-fe/prototype/`

경과:

- Phase 01(PTS 정의): PTS v0.2 승인 (2026-11-26) → PTS v1.0으로 제품 방향 전환 (2026-12-01)
- 4개 레포 초기 구조 구성 완료.
- 애플리케이션 기능, 데이터 파이프라인, 분석 결과는 아직 구현되지 않았습니다.
- 프런트엔드·백엔드 기술 스택은 팀 승인 대기 중입니다.

## 보안

이 레포는 **Public**입니다. API 키, `.env` 파일, 인증 정보, 원본 데이터, 네이버 데이터랩 수집값은 절대 올리지 마세요.
