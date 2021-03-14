### 첫화면
![1 첫화면](https://user-images.githubusercontent.com/62881243/111034005-1092a800-8457-11eb-93d6-63ff4119ab3c.png)
|HTTP methods|API name|설명|엔드포인트|
---- |---- | ---- | ----
| POST |Login| 유저 로그인 |/users/login
| POST |Logout| 유저 로그아웃 |/users/logout
| POST |Auth| 유저가 가입을 안했다면 oAuth로 가입할수 있게 핸들링 |/users/auth
| POST |oAuth Email| 해당 유저가 가입했는지 email로 확인 |/users/isemail

***

### 일기쓰기
![2 일기쓰기](https://user-images.githubusercontent.com/62881243/111034009-125c6b80-8457-11eb-92f1-589c66794bcd.png)
|HTTP methods|API name|설명|엔드포인트|
---- |---- | ---- | ----
| POST |Create Content(paint/diary)| 그림일기 작성 |/contents/ccontent
| POST |Upload Image| 그림을 S3 버켓에 저장 |/image

***

### 일기보기
![3 일기보기](https://user-images.githubusercontent.com/62881243/111034018-17211f80-8457-11eb-9fc8-259d75926c6e.png)
|HTTP methods|API name|설명|엔드포인트|
---- |---- | ---- | ----
| GET |Contents| 그림 목록 불러오기 |/contents/contents
| GET |Content| 그림 목록에서 클릭한 해당 그림 불러오기 |/contents/content
| PATCH |UpdateContent| 컨텐츠 수정 |/contents/ucontent
| DELETE |DeleteContent| 컨텐츠 삭제 |/contents/dcontent

***

### 훔쳐보기
![4 훔쳐보기](https://user-images.githubusercontent.com/62881243/111034020-18524c80-8457-11eb-9462-b14113f21e85.png)
|HTTP methods|API name|설명|엔드포인트|
---- |---- | ---- | ----
| GET |PublicContents| 공유 허용한 그림만 가져오기 |/contents/publiccontents
| POST |AddComment| 코멘트 추가 |/contents/comment
| PATCH |UpdateComment| 코멘츠 수정 |/contents/ucomment
| DELETE |DeleteComment| 코멘트 삭제 |/contents/dcomment

***

### 나의정보
![5 나의정보](https://user-images.githubusercontent.com/62881243/111034022-19837980-8457-11eb-8a6d-fc424834c2fc.png)
|HTTP methods|API name|설명|엔드포인트|
---- |---- | ---- | ----
| GET |Mypage| 등록한 유저 정보 확인 및 작성한 그림일기들 모두 확인 |/users/mypage
| GET |Calendar| 해당 날짜에 생성한 일기 가져오기 |/users/calendar
| GET |CalendarMonth| 특정 달에 생성한 일기 가져오기 |/users/mcalendar
| DELETE |DeleteUser| 회원 탈퇴 |/users/mypage
| GET |RecentComments| 자신의 일기에 달린 댓글을 최근 순으로 가져오기 |/contents/rcomment

***

### 회원가입
![6 회원가입](https://user-images.githubusercontent.com/62881243/111034024-1ab4a680-8457-11eb-8098-cc556ccbe18c.png)
|HTTP methods|API name|설명|엔드포인트|
---- |---- | ---- | ----
| POST |Signup| 회원가입 |/users/signup
| POST |matchinfo| 회원가입시 해당 정보가 데이터베이스에 존재여부 확인 |/users/matchinfo