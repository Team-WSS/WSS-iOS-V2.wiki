# Claude 커스텀 스킬

> 🤖 `skill-archive` 워크플로가 레포 원본에서 자동 생성한 페이지예요. **위키에서 직접 고치면 다음 동기화 때 덮어써지니**, 수정은 원본 파일에서 PR로 해주세요.

레포의 `.claude/skills/`에 있는 팀 공용 Claude Code 스킬 16개예요. 작업 흐름 속 쓰임새는 [docs/WORKFLOW.md](https://github.com/Team-WSS/WSS-iOS-V2/blob/develop/docs/WORKFLOW.md)의 "스킬 체인" 절을 보세요.

## 🔁 작업 흐름

| 이름 | 설명 |
|---|---|
| [make-PR](Skill-make-PR) | 작업 마무리 — 통합 리뷰 수렴 → 문서 동기화 → 문서 커밋 → PR 본문 검토 → GitHub PR 생성 |
| [new-feature](Skill-new-feature) | 새 Feature 화면 구현 (모듈 생성 → 골격 → 동작 계약 확정·Figma UI → 리뷰·수정 수렴), 단계별 게이트 |
| [new-issue](Skill-new-issue) | GitHub 이슈 생성 + Type/#이슈 브랜치 분기·push + tuist generate |
| [ready-merge](Skill-ready-merge) | 작업 브랜치를 develop 위로 rebase + force-with-lease push로 PR을 머지 가능 상태로 (머지는 사람이) |
| [rebase](Skill-rebase) | 작업 브랜치를 사용자가 고른 base(기본 develop) 위로 rebase + 승인 시 force-with-lease push |

## 📰 커밋

| 이름 | 설명 |
|---|---|
| [commit-all](Skill-commit-all) | 전체 Git 변경을 WSS 양식으로 커밋(선택적 분할) |
| [commit-staged](Skill-commit-staged) | 이미 스테이징된 변경만 WSS 양식으로 커밋 |
| [commit](Skill-commit) | 이번 세션에 Claude가 수정한 파일만 WSS 양식으로 커밋 |

## 🚀 배포

| 이름 | 설명 |
|---|---|
| [archive-debug](Skill-archive-debug) | fastlane debug_beta로 Debug 스킴 아카이브 + TestFlight 업로드 |
| [archive-release](Skill-archive-release) | fastlane release_beta로 Release 스킴 아카이브 + TestFlight 업로드 |
| [make-release-PR](Skill-make-release-PR) | develop→main 릴리스 — 버전·릴리즈노트를 develop에 반영(준비 PR) 후 develop→main 승격 PR |

## 🛠️ 개발 보조

| 이름 | 설명 |
|---|---|
| [api-spec](Skill-api-spec) | 서버 OpenAPI 명세 조회 (Swagger UI 링크 대신 JSON 직접 열람) |
| [new-module](Skill-new-module) | 새 Tuist 모듈 생성 (레이어+모듈명, 의존성 자동 추론) |

## 🧪 테스트

| 이름 | 설명 |
|---|---|
| [rewrite-domain-tests](Skill-rewrite-domain-tests) | Domain 모듈 테스트를 기능 명세로 재작성 (목록 합의 → 재작성 → ArchLint → 본문 확인 → 뮤테이션), 단계별 게이트 |

## ⚙️ 환경·문서

| 이름 | 설명 |
|---|---|
| [learn](Skill-learn) | 작업 중 얻은 함정·교훈을 가장 가까운 CLAUDE.md 주의사항에 누적 |
| [setup](Skill-setup) | 클론 후 초기 개발환경 셋업 (도구·Tuist·git훅·Config·fastlane·MCP 점검·안내) |
