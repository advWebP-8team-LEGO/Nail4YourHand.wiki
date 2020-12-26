## [POST]  좋아요 생성

|메서드|경로|짧은 설명|
|--|--|--|
|POST|/posts/:postId/like|좋아요 생성|

### 요청 헤더
```
Content-Type: application/json
```

### 요청 파라미터
|key|설명|타입|비고|
|--|--|--|--|
|PostId|posting 아이디|String|유저 세션 필요|

### 응답 바디
|key|설명|타입|비고|
|--|--|--|--|
|like|"좋아요"한 유저와 Post 아이디|json||
