
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /users/profile| 프로필 수정하기 전 유저의 정보 or My서랍에서 내 정보|


<br>
<img width="250" height="500" alt="home_sidebar_profile edit" src="https://user-images.githubusercontent.com/58697091/94664370-c2c13200-0345-11eb-88ca-9677eef510a9.png">
<img width="250" height="500" alt="MY서랍 -  내가 쓴 글" src="https://user-images.githubusercontent.com/58697091/97512805-c8a24580-19cd-11eb-9b65-ea0a1bfe345a.png">

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJTQU5HTEUiLCJ1c2VySWR4IjoyLCJleHAiOjE2MDQxMjgyMzJ9.ZIyE8yKyMZyxdE1QBMPYGlllPvWjVyWNosX-r4H7iDo"
}
```

#### ㅤ
## Response

### < Success >
```json
{
    "profileImg": "https://sangle.s3.ap-northeast-2.amazonaws.com/profile/profile7.png",
    "imgIndex": 7,
    "nickName": "ha",
    "info": "한줄소개입니다~"
}
```
* nickName : 사용자 닉네임 -> [닉네임 중복검사](https://github.com/SangleProject/Sangle_Server/wiki/%E2%9C%94%ED%94%84%EB%A1%9C%ED%95%84-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0-%EC%A0%84-%EC%A0%95%EB%B3%B4)
* imgIndex : 이미지 인덱스
* info : 사용자 한줄소개 (""로 오면 아직 한줄소개 안 적은 것)
* profileImg : 사용자 프로필 이미지

#### ㅤ
### < Fail >

- 토큰값이 없을 때 (400)
```json
{
    "data": null
}
```

- 권한 에러 (401)
```json
{
    "data": null
}
```

- 데이터베이스 에러 (600)
```json
{
    "data": null
}
```

- 서버 내부 에러 (500)
```json
{
    "data": null
}
```

- 메소드 에러 (405)
- 경로 에러 (404 or 400)

### ㅤ
### ㅤ

