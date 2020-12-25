## [DELETE] 좋아요 삭제

|메서드|경로|짧은 설명|
|--|--|--|
|GET|/posts/board|게시글 불러오기|

### 요청 헤더
```
Content-Type: application/json
```

### 요청쿼리
|key|설명|타입|비고|
|--|--|--|--|
|standardOfSort|sort 방식|String|

### 응답 바디
|key|설명|타입|비고|
|--|--|--|--|
|posts|모든 게시물에 대한 정보|Array|
|currentUserId|현재 로그인되어 있는 유저|String|세션에서 가져옴|
|likedArr|현재 유저가 좋아요한 게시물|Array|유저정보 세션에서 가져옴|
