## 팀 규칙
- Projects 탭에 있는 sidedish를 활용한다.
- 10:00 ~ 10:30 스크럼 + 회의 시간
  - 스크럼: 스크럼 시간엔 각자의 컨디션과 오늘 진행할 작업을 공유한다.
- 정규시간 내에는 함께 모각코를 하고 필요에 따라 추가적으로 진행한다.(항상 응답 가능 상태로 있기)
- PR 받은 이후에는 꼭 재점검을 한다.

## 협업 전략
- 기본 브랜치는 2개 구성한다.
  - team-09: 배포용 브랜치
  - dev: 개발용 브랜치   
  - feature_#{ISSUE_NUMBER}: 개발용 브랜치
```
예시) dev - sidedish(기능별 브랜치) - 커밋(기능별)
```
- 로컬에서 기능별로 브랜치를 만들어서 PR을 보냄.
- 작업 한 후 fetch와 merge로 커밋 기록을 남긴다.

(참고: http://dogfeet.github.io/articles/2011/a-successful-git-branching-model.html)

## 커밋 컨벤션
[이모지 컨벤션](https://gitmoji.dev/)

```
📄 title

contents

이슈가 있는 경우 (예시: Closed #4)
```

## Projects
- 각자 진행 상황과 해야할 일 이슈를 만들어 관리 및 공유한다.

## Wiki
- 회의록 작성
- 중간 변경 사항 및 이슈 기록