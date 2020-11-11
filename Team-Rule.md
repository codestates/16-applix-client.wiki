# Team Rules
[모각코]
- [미팅룸 링크](https://meet.google.com/gfa-whrq-ddj)

[배포주소]
- S3 : http://applix-client.s3-website.ap-northeast-2.amazonaws.com
- EC2 : http://3.35.208.49:5000
- Test
```
id : 1
email : aaa@naver.com
password: 1111
nickName : JK
```

## branch 이름 형식

#을 쓰면 branch 삭제/수정이 안 됩니다. 사용x

- 새로 기능구현 : feat번호/기능

```js
$ git checkout -b "feat11/login"
```

- 재수정 : feat번호/edit/

```js
$ git checkout -b "feat11/edit"
```
- [참고자료](https://hyeran-story.tistory.com/99)

## PR 형식 - upsteam 에 보내는 거

- [Server] / (feature) #번호 : 기능 / 작성자 ex) [Server] / (feature) #1 : EC2 셋업 / 박미진
- [Client] / (feature) #번호 : 기능 / 작성자 ex) [Client] / (feature) #1 : S3 셋업 / 정현택

## Commit message 형식 - :zap:gitmoji:fire:

```js
$ git commit -m "Completed : #13 togglebutton" // 13 토글기능 기능을 완료했습니다.
```
- Completed : #피쳐번호 기능  : 완료
- Doing : #피쳐번호 기능 : 하는 중(미완료) - 어떤 기능 구현 중
- Modify : #피쳐번호 기능  : 기존 수정 전 -> 수정 후
- Edit 횟수 : #피쳐번호 기능  : 기능 재수정 

- 안에 내용 기재할 시, 기능 구현에 대한 디테일은 자유롭게 작성

- [참고 자료](https://gitmoji.carloscuesta.me/)

## Issue 형식
- [title] / body
- issue Card

```
### ISSUE
- Group:  `client`, `server`, `sr`
- Type: `bug`, `feature`, `delete`
- Detail: fix actions from client redux

### TODO
1. [ ] Job1
2. [ ] Job2
3. [ ] Job3

### Estimated time
> Pick one
### `0.5h`
### `1h`
### `1.5h`
### `2h`
### `2.5h`
### `3h`

### Labels
- Estimated time: `E: 1h`
- Group : `client`, `server`
- Sprint: `Sprint__NUMBER__`
- Urgency: `High`, `Middle`, `Low`
```

### 변수 이름 - Camel-case
- clientLogin

### 파일 & 생성자 이름 - Pascal-case
- ClientSide
ex) Home.js / MovieList.js

### node & npm 버전 통일
- Node v 12.18.3
- NPM v 6.14.8


### Basic Rule
- 아침/저녁 진행사항 브리핑

- 회의 지각 금지(1분당 100만원)
  - 아침 : 10시~10시 30분  Standup meeting
  - 오후 : 5시~6시 Code Review & 진행사항 파악

- 기본 수면 시간 지키기
- 에러핸들링
  - 시간 지연(30분 초과) 시, 상황 보고를 통한 팀 내 협업 진행
  - 구글링,Stackoverflow
