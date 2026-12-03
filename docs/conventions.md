# 협업 규칙

| Field | Value |
| --- | --- |
| Document | conventions.md |
| Version | 0.3 |
| Status | **APPROVED** |
| Last Updated | 2026-12-03 |
| Approved by | Project lead (김한승) |
| Approval Date | 2026-12-03 |
| Document Owner | 김한승 |
| Scope | 4개 레포(메인·data·fe·be) 공통 Git·협업·비밀값·데이터 파일 규칙 |

4개 레포(메인·data·fe·be)에 공통으로 적용합니다.

## 1. 브랜치

| 브랜치 | 용도 |
| --- | --- |
| `main` | 항상 동작하는 상태. 직접 push 금지, PR로만 병합 |
| `feat/<작업>` | 기능 개발 (예: `feat/kamis-collector`) |
| `fix/<작업>` | 버그 수정 |
| `docs/<작업>` | 문서 작업 (예: `docs/weekly-01`) |

- 작업 단위는 작게 나누고, 이슈 번호가 있으면 브랜치명에 붙입니다 (예: `feat/12-kamis-collector`).
- 메인 레포의 주간일지처럼 가벼운 문서는 `main`에 바로 커밋해도 됩니다.

## 2. 커밋 메시지

`<타입>: <요약>` 형식, 요약은 한국어로 씁니다.

| 타입 | 의미 |
| --- | --- |
| `feat` | 새 기능 |
| `fix` | 버그 수정 |
| `docs` | 문서 |
| `refactor` | 동작 변화 없는 구조 개선 |
| `test` | 테스트 추가·수정 |
| `chore` | 설정, 빌드, 의존성 등 |

예: `feat: KAMIS 일별 소매가 수집기 추가`

## 3. Pull Request

- PR 템플릿을 채우고, 팀원 1명 이상 리뷰 후 병합합니다.
- 병합 방식은 Squash merge를 기본으로 합니다.

## 4. API 키·비밀값 관리 (데이터랩 약관 검토: 기획안 v3.4 5-7)

- 데이터랩 Client ID는 **TEAM_ROLES에서 지정한 키 보유자 1명(현재 김민지)만** 관리하고, 서버 환경변수로만 둡니다. 팀원 공유·GitHub 업로드 금지 (NAVER API HUB 약관 7.2②).
- 팀원별 키로 나눠 호출해 한도를 늘리지 않습니다 (약관 7.3⑤).
- 공공데이터포털·KOSIS·LLM 키, DB 접속 정보도 같은 방식으로 관리합니다.
- 각 레포에는 `.env.example`(키 이름만)을 두고, 실제 값은 `.env`에 넣습니다. `.env`는 `.gitignore`로 제외합니다.
- **Public 레포(메인·fe)** 에는 어떤 비밀값도 두지 않습니다. 실수로 올렸다면 커밋을 지우는 것만으로는 부족하니 **즉시 키를 재발급**하세요.

## 5. 데이터 파일

- 원본·정제 데이터의 저장 위치는 TECHSTACK·ARCHITECTURE 승인 후 정합니다. 레포에는 CSV·Parquet 등 데이터 파일을 올리지 않습니다.
- 데이터랩 수집값은 재제공 금지(약관 7.3⑥)이므로 Public 레포·노트북 출력에 원본 수치를 남기지 않습니다.
- 정산정보(aT 공영도매시장 정산정보) 원본 파일도 레포에 올리지 않습니다. 이용 조건(저장·가공·공개·AI 활용) 확인 전에는 원본 거래 단위 값을 Public 레포에 대량으로 옮기지 않습니다 (D-005).

---

## Revision History

| Version | Date | Status at Revision | Description |
| --- | --- | --- | --- |
| 0.1 | 2026-11-26 | (상태 표기 없음) | 초기 협업 규칙 (Phase 01 레포 구조 초기화 시 작성). |
| 0.2 | 2026-11-27 | PROPOSED | 문서 메타데이터 추가, DataLab 키 보유자를 TEAM_ROLES 기준으로 수정, 승인 전 기술 결정(S3·RDS) 문구 제거. |
| 0.3 | 2026-12-02 | PROPOSED | §4 근거 표기를 기획안 v3.4 5-7로 명확히 하고, §5에 정산정보 원본 파일 규칙 추가 (D-005). |
| 0.3 approval | 2026-12-03 | APPROVED | Approved by the project lead; no content change. |
