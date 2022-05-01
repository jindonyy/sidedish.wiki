## 팀 규칙
- Projects 탭에 있는 sidedish를 활용한다.
- 10:00 ~ 10:30 스크럼 + 회의 시간
  - 스크럼: 스크럼 시간엔 각자의 컨디션과 오늘 진행할 작업을 공유한다.
- 정규시간 내에는 함께 모각코를 하고 필요에 따라 추가적으로 진행한다.(항상 응답 가능 상태로 있기)
- PR 받은 이후에는 꼭 재점검을 한다.

## 브랜치 전략
- 기본 브랜치는 2개 구성한다.
  - team-09: 배포용 브랜치
  - dev: 개발용 브랜치   
  - feature_#{ISSUE_NUMBER}: 개발용 브랜치
```
예시) dev - feature_#7(이슈 단위 브랜치) - 커밋
```
- 로컬에서 기능 단위로 브랜치를 생성한다.
- 작업이 끝나면 dev브랜치와 merge한다.
- merge된 dev브랜치를 origin에 push한다.

![캡처](https://user-images.githubusercontent.com/47478821/166131277-0208e198-8f0c-452a-b6ef-00c783c3ba31.PNG)

(참고: http://dogfeet.github.io/articles/2011/a-successful-git-branching-model.html)

## 커밋 컨벤션
```
📄 title

contents

이슈가 있는 경우 (예시: Closed #4)
```

[https://gitmoji.dev/](https://gitmoji.dev/)

## Projects
- 각자 진행 상황과 해야할 일 이슈를 만들어 관리 및 공유한다.

## Wiki
- 회의록 작성
- 중간 변경 사항 및 이슈 기록