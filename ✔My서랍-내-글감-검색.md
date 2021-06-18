
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /main/searchMyTopic?topic=#{topic}| My서랍 내 글감 검색 |


<br>
<img width="250" height="500" alt="글감 -  검색" src="https://user-images.githubusercontent.com/58697091/99027751-4c088d00-25b1-11eb-8541-3ea58d4894ef.png">
<img width="250" height="500" alt="MY서랍 -  검색" src="https://user-images.githubusercontent.com/58697091/99027752-4d39ba00-25b1-11eb-9478-1c31a8fbdec4.png">

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJTQU5HTEUiLCJ1c2VySWR4IjoyLCJleHAiOjE2MDQxMjgyMzJ9.ZIyE8yKyMZyxdE1QBMPYGlllPvWjVyWNosX-r4H7iDo"
}
```

### ㅤ
## Request Params
```json
{
    "topic": "부"
}
```

#### ㅤ
## Response

### < Success >
- 해당 글감이 있을 때
```json
[
        {
            "postIdx": 22,
            "profileImg": "https://outsopt26.s3.ap-northeast-2.amazonaws.com/profile4.png",
            "nickName": "효원",
            "topic": "부모님",
            "postWrite": "parent",
            "date": "2020.10.24",
            "time": "AM 10:32",
            "day": "토",
            "liked": true,
            "likes": 24,
            "isBan": false
        }
]

```
* postIdx : 게시글 인덱스
* nickName : 사용자 닉네임
* profileImg : 사용자 프로필 이미지
* topic : 글감
* postWrite : 글 내용
* date : 작성날짜
* time : 작성시간
* day : 작성요일
* liked : 이미 좋아요 눌렀으면 true, 안 눌렀으면 false
* likes : 좋아요 개수
* isBan: 신고당해서 숨김 여부

### < Success >
- 해당 글감이 없을 때
```json

```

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

