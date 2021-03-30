# Branch & Commit Rule
- 1.branch 
- 2.issue
- 3.commit 
- 4.pr
- 5.eslint & code format 

### 1. Branch 

issue를 먼저 작성하고 이에 맞는 브랜치를 생성한다.
브랜치 타입은 `기능구현`, `문서`, `버그` 로 정의한다.

- 기능 구현시 : issue 의 feature 레이블을 사용하고 이슈키가 1인 경우에는 브랜치 명은 `feature/issue-1`
- 문서 업데이트시 : issue 의 docs 레이블을 사용하고 이슈키가 2인 경우에는 브랜치 명은 `docs/issue-2`
- 버그해결시 : issue 의 fix 레이블을 사용하고 이슈키가 3인 경우에는 브랜치 명은 `fix/issue-3`

### 2. Issue

모든 기능 구현 및 공통 이슈를 등록한다.

- 모든 이슈 레이블 필수
- 공통 이슈는 assignees 필수 
- 코드리뷰가 필요한 경우 assignees 필수 
- 구현이 완료 되거나 또는 코드리뷰가 끝났을 경우 클로징 처리한다.

### 3. Commit 

커밋 타입은 `feat`, `docs`, `fix`, `chore`, `upload`, `test`
커밋 예시 `feat: 내용`

### 4. Pull Request

모든 이슈를 클로징하고 dev 브랜치에 PR 을 요청한다.
요청시에 assignees 필수 
