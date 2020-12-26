## [POST] 게시물 업로드

|메서드|경로|짧은 설명|
|--|--|--|
|POST|/posts|게시물 업로드|

### 요청 헤더
```
Content-Type: multipart/form-data
```

### 요청
|key|설명|타입|비고|
|--|--|--|--|
|image|업로드할 게시물|File|유저 세션 필요|

### 응답
**게시물 업로드 후 Redirect -> Community.html**