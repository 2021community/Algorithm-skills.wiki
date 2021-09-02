## 아래의 PullRequest Template에 맞춰 내용을 작성한다.
``` 
### **간략한 작업 요약**
어떤 작업을 했는지 간단하게 작업 내용을 요약해서 서술한다.

ex) '알고리즘'-'기초'에 블록들을 추가했습니다.

### **상세한 작업 내용**
어떤 작업을 했는지 상세하게 서술한다.

ex)
* 이진탐색
* 순차탐색
블록을 추가했습니다.

***
### **스크린샷**
리뷰어들이 작업 내용을 확인할 수 있도록 작업내용에 대해 스크린샷을 찍어 첨부한다.
(없을 경우 삭제한다.)

***
### **리뷰어들이 꼭 체크해야 하는 것**
리뷰어들이 꼭 체크해야하는 체크리스트로 이 체크리스트가 모두 체크된 경우에만 approve를 한다.

- [ ] 내용 중 오타가 있는지 확인했나요?
- [ ] 알맞은 이슈와 연결되어 있나요?
- [ ] 이슈의 기능이 구현되었나요?/버그가 해결되었나요?
- [ ] 커밋메세지가 바르게 올라왔나요?
- [ ] `feature/#47-{이름}`브랜치가 base 브랜치인 `feature/#47`로 병합되도록 해놨나요?(#47번 이슈에 대한 풀리퀘스트에만 추가)
```
## 오른쪽 사이드의 정보 명시
체계적으로 구분된 작업과 효율적인 협업을 위해 오른쪽의 정보들을 꼭 지정한다.
- Assignees<br>
풀리퀘스트를 보내는 본인으로 지정한다.
- Labels<br>
작업내용에 해당되는 Label을 지정한다.<br>

|Label|내용|
|:---:|:---:|
|block|블록 추가/삭제/수정|
|[bugfix](https://img.shields.io/badge/bugfix-FBCA04?style=flat)|버그 수정|
|documentation|문서|
|enhancement|새로운 기능|
|help wanted|도움이 필요함|
|hotfix|빠른 버그 수정|
|question|질문 요청|
|refactoring|리팩토링|
|wontfix|기능의 문제나 오타 발생|

### Labels
* ! - 버그 수정 
* ![wonfix](https://img.shields.io/badge/wonfix-ffffff?style=flat) - 기능의 문제나 오타 발생
* ![block](https://img.shields.io/badge/block-5319E7?style=flat) - 블록 추가/삭제/수정
* ![documentation](https://img.shields.io/badge/documentation-0075ca?style=flat) - 문서
* ![enhancement](https://img.shields.io/badge/bugfix-000000?enhancement=flat) - 새로운 기능
* ![help wanted](https://img.shields.io/badge/helpwanted-008672?style=flat) - 도움이 필요함
* ![hotfix](https://img.shields.io/badge/hotfix-B60205?style=flat) - 빠른 버그 수정
* ![question](https://img.shields.io/badge/question-0E8A16?style=flat) - 질문 요청
* ![refactoring](https://img.shields.io/badge/refactoring-C5DEF5?style=flat) - 리팩토링

- Projects<br>
현재 진행중인 프로젝트인 **2021년 커뮤니티 프로젝트**로 지정한다.
- Milestone<br>
**알고리즘 스킬스**로 지정한다.
- Linked issues<br>
풀리퀘스트를 생성하고 난 뒤 연관된 이슈를 지정한다.


