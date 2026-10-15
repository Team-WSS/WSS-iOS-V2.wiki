# Claude 서브 에이전트

> 🤖 `skill-archive` 워크플로가 레포 원본에서 자동 생성한 페이지예요. **위키에서 직접 고치면 다음 동기화 때 덮어써지니**, 수정은 원본 파일에서 PR로 해주세요.

레포의 `.claude/agents/`에 있는 팀 공용 서브 에이전트 3개예요. 주로 스킬이 리뷰·추출 단계에서 띄워요.

| 이름 | 설명 |
|---|---|
| [wss-feature-reviewer](Agent-wss-feature-reviewer) | WSS-iOS-V2의 Feature 모듈(화면) 변경분을 전문 리뷰한다. |
| [wss-pr-reviewer](Agent-wss-pr-reviewer) | WSS-iOS-V2의 PR 제출 전 변경분 전체를 레이어 가로질러 통합 리뷰한다. |
| [wss-v1-contract-extractor](Agent-wss-v1-contract-extractor) | WSS-iOS-V2에서 운영 중인 V1(Team-WSS/WSS-iOS, UIKit·RxSwift)의 한 화면을 읽어 **동작 계약(behavior contract)**을 추출하고, V2가 그 각각을 유지/개선/삭제했는지 초안 분류해 해당 Feature 모듈에 `V1_BEHAVIOR_C… |
