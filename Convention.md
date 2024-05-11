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