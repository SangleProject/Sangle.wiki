
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /posts/myPost| 내가 작성한 글 목록(최신순) |
| GET    | /posts/myPost?filter="popular"| 내가 작성한 글 목록(인기순) |

<br>
<img width="250" height="500" alt="MY서랍 -  스크롤" src="https://user-images.githubusercontent.com/58697091/95020180-a0f8df80-06a4-11eb-8320-b978a2a9564e.png">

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

* /posts/myPost 일 때, 최신순
### < Success >
```json
{
    "data": [
        {
            "postIdx": 17,
            "topic": "가족",
            "postWrite": "패밀리",
            "date": "2020.10.09",
            "time": "PM 05:33",
            "day": "금",
            "likes": 0,
            "modified": "false"
        },
        {
            "postIdx": 16,
            "topic": "과거",
            "postWrite": "과거에 나는",
            "date": "2020.10.09",
            "time": "PM 04:33",
            "day": "금",
            "likes": 0,
            "modified": "false"
        },
        {
            "postIdx": 15,
            "topic": "해",
            "postWrite": "해",
            "date": "2020.10.04",
            "time": "PM 08:34",
            "day": "일",
            "likes": 1,
            "modified": "false"
        },
        {
            "postIdx": 1,
            "topic": "미래",
            "postWrite": "미래미래",
            "date": "2020.10.03",
            "time": "PM 03:00",
            "day": "토",
            "likes": 10,
            "modified": "false"
        }
    ]
}
```

* /posts/myPost?filter="popular" 일 때, 인기순
### < Success >
```json
{
    "data": [
        {
            "postIdx": 24,
            "topic": "물",
            "postWrite": "water",
            "date": "2020.10.25",
            "time": "PM 08:09",
            "day": "일",
            "likes": 40,
            "modified": "false"
        },
        {
            "postIdx": 17,
            "topic": "가족",
            "postWrite": "패밀리",
            "date": "2020.10.24",
            "time": "PM 05:33",
            "day": "토",
            "likes": 24,
            "modified": "false"
        },
        {
            "postIdx": 22,
            "topic": "부모님",
            "postWrite": "parent",
            "date": "2020.10.24",
            "time": "AM 10:32",
            "day": "토",
            "likes": 24,
            "modified": "false"
        },
        {
            "postIdx": 26,
            "topic": "날씨",
            "postWrite": "춥당",
            "date": "2020.10.27",
            "time": "AM 09:20",
            "day": "화",
            "likes": 21,
            "modified": "false"
        },
        {
            "postIdx": 16,
            "topic": "과거",
            "postWrite": "과거에 나는",
            "date": "2020.10.24",
            "time": "PM 04:33",
            "day": "토",
            "likes": 10,
            "modified": "false"
        }
    ]
}
```
* postIdx: 글 인덱스
* topic: 글감
* postWrite: 글 내용
* date: 작성 년도월일
* time: 작성 시간
* day: 작성 요일
* likes: 좋아요 개수
* modified: 수정여부 (true/false)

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

