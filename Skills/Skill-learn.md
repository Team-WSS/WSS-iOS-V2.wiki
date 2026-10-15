# /learn

> 🤖 `skill-archive` 워크플로가 레포 원본에서 자동 생성한 페이지예요. **위키에서 직접 고치면 다음 동기화 때 덮어써지니**, 수정은 원본 파일에서 PR로 해주세요.

**작업 중 얻은 함정·교훈을 가장 가까운 CLAUDE.md 주의사항에 누적**

## 언제 쓰나
WSS-iOS-V2 프로젝트에서, 작업 중 발견한 함정·교훈·주의사항을 가장 가까운 CLAUDE.md의 "주의사항" 절에 누적해 문서를 살아있게 유지할 때 사용한다. "방금 배운 거 기록해줘", "이건 함정이었어", "이 주의사항 문서에 남겨줘", 또는 "/learn" 같은 요청에 트리거. 코드만 봐선 모르는 것(숨은 의존·함정·예외·왜)만 기록한다.

- 원본: [.claude/skills/learn/SKILL.md](https://github.com/Team-WSS/WSS-iOS-V2/blob/develop/.claude/skills/learn/SKILL.md)
- 추가 이유·변경 이력: [아카이브 이슈](https://github.com/Team-WSS/WSS-iOS-V2/issues?q=label%3Askill-archive+%22%5BSkill%5D+learn%22+in%3Atitle) (Discord 스레드 링크도 거기 있어요)
- 호출: Claude Code에서 `/learn` 또는 설명의 트리거 문구로 요청

---

# Learn — 문서에 교훈 누적 (WSS-iOS-V2)

방금 작업에서 얻은 교훈/함정을 문서에 누적한다. 목적은 **문서를 살아있게** 유지하는 것.

기록할 내용: 스킬 인자로 전달된 설명이 있으면 그것을 쓴다(없으면 아래 1번 절차로 후보를 제시해 확인받는다).

## 절차

1. **무엇을 배웠는지 한 줄로 정리.** 코드만 봐도 아는 사실은 적지 말 것 — "코드만 봐선 모르는 것"(숨은 의존, 함정, 예외, 왜)만.
   - 전달된 설명이 비어 있으면, 직전 대화/작업에서 막혔거나 의외였던 지점을 후보로 제시하고 확인받아라.

2. **어디에 적을지 결정** (가장 좁은 범위 우선):
   - 특정 모듈 한정 → `Projects/<Layer>/<Module>/CLAUDE.md`
   - 레이어 전반 → `Projects/<Layer>/CLAUDE.md`
   - 교차 관심사 → 해당 전용 문서 (`docs/TESTING.md`, `docs/CONVENTIONS.md`, `docs/GLOSSARY.md`, `docs/WORKFLOW.md`)
   - 프로젝트 전역 규칙 → 루트 `CLAUDE.md`

3. **해당 문서의 "주의사항 (작업 중 발견 시 누적)" 절에 한 줄 추가.** 절이 없으면 만든다. 중복이면 기존 항목을 보강한다.

4. 무엇을 어디에 적었는지 한 줄로 보고. (커밋은 사용자가 지시할 때만)

## 원칙

- 간결하게. 한 항목 = 한 교훈.
- 코드가 진실. 문서가 코드와 어긋나 있었다면 그 줄도 함께 고친다.
