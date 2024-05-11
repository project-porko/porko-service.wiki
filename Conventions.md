## Commit Convention
| type name | description                      |
| --------- | -------------------------------- |
| feat      | 새로운 기능에 대한 커밋                    |
| fix       | 버그 수정에 대한 커밋                     |
| refactor  | 코드 리팩토링에 대한 커밋                   |
| docs      | 문서에 대한 커밋                     |
| build     | 빌드 관련 파일 혹은 모듈 설치 또는 삭제에 대한 커밋 |
| ci        | ci 관련 설정에 대한 커밋               |
| config    | 프로젝트 환경 설정에 대한 커밋          |
| test      | 테스트 코드에 대한 커밋                 |
| chore     | 자잘한 수정에 대한 커밋                |
| style     | 코드 스타일 혹은 포맷 등에 관한 커밋            |
| perf      | 성능 개선에 대한 커밋                     |

- [Project Issue Tasks](https://github.com/project-porko/porko-service/issues/labels)
- [참조 : AngularJS Git Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)
---
## Git flow
![323867165-f26e870e-f8e3-467b-9c22-6ded05c413fa](https://github.com/project-porko/porko-service/assets/14158670/236e9321-3e9d-43f1-be0f-13008ae70b8b)

### Main Branch
- master : 운영환경에 배포되는 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
  - project init 당시 master를 기준으로 분기되며, feautre, release가 분기되고 병합되는 브랜치

### Sub Branch
- feature : 추가 기능을 개발하는 브랜치
  - 기능이 완료되면 develop에 병합
- release : 기능 개발이 완료되어 다음 출시 버전을 준비하는 브랜치
  - develop에서 분기되고 master/develop에 병합되는 브랜치
  - 주로 주석 정리, 작업간 불필요하게 발생한 파일의 .gitignore 등록, release 내용을 작성하는 release-note 작성
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치
  - master에서 분기 되고 master/develop에 병합되는 브랜치

### Feature Branch
💡 feature/{#task number}-{task-content}
EX) feature/#1-sign-up-api

---
## Package Structure
> 프로젝트를 운영 하다보면 소스코드 분류 역할을 담당하는 package가 중복되거나 작업자 변경 등의 단순한 이유로 분리 되어 package명 자체가 가지는 의미가 퇴색되는 경우가 종종 있다. 사전에 인식한 이러한 문제를 방지하고 명확한 기준과 가독성, 코드 응집력을 가진 도메인 중심의 package 구조를 설계한다.

```tree
└── src
    ├── main
    │   ├── java
    │   │   ├── BoardApplication.java
    │   │   ├── domain
    │   │   │   ├── board
    │   │   │   │   ├── controller
    │   │   │   │   │   └── BoardController.java
    │   │   │   │   ├── exception
    │   │   │   │   │   └── BoardNotFoundException.java
    │   │   │   │   ├── model
    │   │   │   │   │   ├── dto
    │   │   │   │   │   │   ├── request
    │   │   │   │   │   │   │   └── CreateBoardReqeust.java
    │   │   │   │   │   │   └── response
    │   │   │   │   │   │       └── CreateBoardResponse.java
    │   │   │   │   │   └── entity
    │   │   │   │   │       ├── Board.java
    │   │   │   │   │       └── BoardStatus.java
    │   │   │   │   ├── repository
    │   │   │   │   │   ├── BoardQueryRepository.java
    │   │   │   │   │   ├── BoardQueryRepositoryImpl.java
    │   │   │   │   │   └── BoardRepository.java
    │   │   │   │   └── service
    │   │   │   │       └── BoardService.java
    │   │   │   └── user
    │   │   │       ├── controller
    │   │   │       ├── exception
    │   │   │       ├── model
    │   │   │       │   ├── dto
    │   │   │       │   └── entity
    │   │   │       ├── repository
    │   │   │       └── service
    │   │   ├── global
    │   │   │   ├── common
    │   │   │   │   ├── Auditor.java
    │   │   │   │   ├── AuditorAwareImpl.java
    │   │   │   │   ├── AuthenticationRequest.java
    │   │   │   │   ├── EnumType.java
    │   │   │   │   ├── PageRequest.java
    │   │   │   │   └── PageResponse.java
    │   │   │   ├── config
    │   │   │   │   ├── application
    │   │   │   │   │   └── ApplicationConfig.java
    │   │   │   │   ├── jpa
    │   │   │   │   │   └── DataJpaAuditorConfig.java
    │   │   │   │   └── security
    │   │   │   │       ├── AuthenticationEndpointByRoles.java
    │   │   │   │       └── SecurityConfig.java
    │   │   │   ├── error
    │   │   │   │   ├── ErrorCode.java
    │   │   │   │   ├── ErrorDetail.java
    │   │   │   │   └── ErrorResponse.java
    │   │   │   ├── utils
    │   │   │   │   └── LocalDateTimeUtils.java
    │   │   │   └── validator
    │   │   │       ├── EmailDuplicationValidator.java
    │   │   │       └── EmailUnique.java
    │   │   └── infra
    │   │       ├── email
    │   │       │   └── EmailResponse.java
    │   │       └── s3
    │   │           └── S3Client.java
    │   └── resources
    └── test
        ├── java
        └── resources
```

### First Depth Layer
- domain : 서비스 도메인 관련 비지니스 로직을 다루는 중심 모듈 계층
- global : 전체 프로젝트에서 참조 가능한 모듈 계층
    - 공통 성격을 지닌 코드 혹은 설정 부
- infra : 외부 Infrastructure와 연동을 담당하는 모듈 계층
    - email, aws, sms 발송 등 외부 시스템과 연동을 담당 부

### Second Depth Layer
#### Domain package의 하위 depth package
- controller : Controller
  - model : 요청/응답 객체
- service : 비지니스 로직 처리 부
- repo : 데이터 접근 계층
- domain : 데이터 포장 객체 (JPA Entity)
- excpetion : 도메인이 발생시키는 예외 처리를 위한 비지니즈 Exception 클래스

#### Global package의 하위 depth package
- common : 전체 프로젝트에서 공통으로 사용될 수 있는 객체
  - e.g. 페이징 처리를 위한 Request, 공통 응답을 위한 Response
- config : Application 구동에 필요한 설정
- error : 예외 핸들링을 담당하는 클래스, 공통 오류 응답을 위한 객체 등
- util : 유틸성 클래스

---

