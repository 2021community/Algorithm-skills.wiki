### Branch Convention

* PR을 merge하기 위한 최소 approve 갯수 = 2개
* approve 이후에 new commit이 있으면 기존의 approve는 취소된다.
* 지정된 코드 오너의 리뷰는 꼭 받아야 한다.
* 팀장인 김지혜만 main 브랜치에 접근 가능

```
main
develop
feature
hotfix
bugfix/#{number}
```

`feature` -> `develop` -> `main`

### Commit Convention

```bash
[#{issue-number}] - 자기가 한 내용
```