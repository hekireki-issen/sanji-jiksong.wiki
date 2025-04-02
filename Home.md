Git Convention Wiki
이 문서는 팀 단위 프로젝트 진행 시 불필요한 커뮤니케이션을 줄이고, 코드 관리 및 협업 효율을 높이기 위한 Git 컨벤션을 정리한 것입니다.

# 1. Git Branch 전략
팀원들이 맡은 작업(Task)을 명확하게 분리하고, 병합 충돌을 최소화하기 위해 Git Flow 전략을 기본으로 사용합니다.

브랜치 종류
main: 제품을 출시하는 브랜치. 항상 안정적인 상태를 유지해야 합니다.

develop: 다음 출시 버전을 위해 기능이 통합되는 개발 브랜치.

feat/{기능명}: 새로운 기능을 개발할 때 생성하는 브랜치. 예: feat/login, feat/register

refactor/{기능명}: 기존 기능의 리팩터링 작업을 위한 브랜치.

hotfix: 출시 버전에서 발생한 버그를 신속하게 수정하기 위한 브랜치.

참고 자료
[Git Flow란, 깃 브랜치 전략](https://puleugo.tistory.com/107)

우아한 기술 블로그의 Git-flow 관련 글

# 2. Commit Convention
커밋 메시지는 코드 변경의 이유와 상세 내용을 명확하게 전달할 수 있도록 아래 규칙을 따릅니다.

커밋 메시지 기본 형식
php-template
복사
<type><is breakchange>: <subject>

<body>
타입(Type)

feat: 기능 추가

fix: 버그 수정

docs: 문서 작업

style: 코드 포맷팅(세미콜론 누락, 공백 등)

refactor: 리팩터링

test: 테스트 관련 변경

chore: 관리 작업(빌드 스크립트 수정, 기타 잡일)

브레이크 체인지(Breaking Change)

기존 방식에 중대한 변경이 있을 경우, 타입 뒤에 !를 추가하고, 본문에 변경 이유와 내용을 상세히 기술합니다.

예시:

feat!: 랭킹 점수 계산 공식 변경

feat: 로그인 기능 구현

제목(Subject) 작성 규칙

명령형(Imperative)으로 작성 (예: "추가한다", "수정한다")

현재 시제로 작성하며, 마지막에 마침표를 찍지 않습니다.

메시지 본문(Body)

커밋의 동기와 이전 코드와의 차이, 변경 사항에 대한 자세한 설명을 작성합니다.

브레이크 체인지인 경우에는 반드시 변경 내용의 근거와 이유를 포함합니다.

# 3. Issue 관리
프로젝트 이슈를 효과적으로 관리하기 위해 아래 사항을 준수합니다.

담당자 지정(Assignees): 각 이슈에는 책임자를 명시합니다.

Task List 활용: 체크박스 형태로 해야 할 작업을 구체적으로 작성합니다.

연동 관리: 기능 관련 이슈는 GitHub Projects 및 PR과 연동하여 진행 상황을 공유합니다.

# 4. Pull Request 작성
Pull Request(PR)는 코드 리뷰 및 병합 과정에서 명확한 정보를 제공해야 합니다.

제목 작성

[#[기능번호]] 변경 사항 형식으로 작성합니다.

예: [ #2 ] 로그인 기능 개선

이슈 연동

PR 작성 시 관련 이슈와 연결하여 작업 내역을 명확히 합니다.

# 5. Projects 관리
프로젝트 보드를 통해 작업의 진행 상황을 시각적으로 관리합니다.

컬럼 구성

Todo: 해야 할 작업

In Progress: 진행 중인 작업

Done: 완료된 작업

연동

기능 관련 Issue와 PR은 Projects와 연동해 실시간 진행 상황을 업데이트합니다.

# 6. 기타 팁 및 도구
Use Case 작성
기능 명세서를 Use Case 형태로 작성하여 요구 사항을 구체적으로 기록합니다.

[Use Case 예시](https://github.com/gyeongnam-gyeongmae/server/wiki/01.-Use-Case)

GitHub Wiki 활용
팀 내 공유 문서로 GitHub Wiki를 적극 활용하여, 컨벤션 및 개발 가이드라인을 지속적으로 업데이트합니다.

[Convention Wiki 예시](https://github.com/gyeongnam-gyeongmae/server/wiki/02.-Convention)

코딩 컨벤션 및 플러그인
Google Java Style Guide: 팀 내 컨벤션으로 사용하며, 자동 적용 플러그인을 설치해 코드 스타일을 통일합니다.

Convention Commit 플러그인: 커밋 메시지 작성 시 규칙을 쉽게 따를 수 있도록 도와줍니다.

참고 플러그인: [google-java-format](https://plugins.jetbrains.com/)

폴더 구조
팀 프로젝트에서는 DDD(도메인 주도 설계)를 고려한 폴더 구조를 사용합니다.

예시:

pgsql
복사
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── example
    │   │           └── demo
    │   │               ├── DemoApplication.java
    │   │               ├── coupon
    │   │               │   ├── controller
    │   │               │   ├── domain
    │   │               │   ├── exception
    │   │               │   ├── repository
    │   │               │   └── service
    │   │               ├── member
    │   │               │   ├── controller
    │   │               │   ├── domain
    │   │               │   ├── exception
    │   │               │   ├── repository
    │   │               │   └── service
    │   │               └── order
    │   │                   ├── controller
    │   │                   ├── domain
    │   │                   ├── exception
    │   │                   ├── repository
    │   │                   └── service
    │   └── resources
    │       └── application.properties


이 문서는 [푸르고 개발 블로그 - 깃 컨벤션 정리/모음](https://puleugo.tistory.com/165)을 기반으로 작성되었습니다.