
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT    | /users/updateToken| 로그인 할 때마다 device_token 업데이트 |

<br>

## Request Header

```json
{
    "Content-Type": "application/json"
}
```


### ㅤ
## Request Body

```json
{
   "device_token" : "dv1CVSEGUJjsQyc8h3O6E:WEG91bHuauRSsTqICW-nga7VKauRJzbXsg0_tD018GJln2GR5AsDDerq3C4vOrYj5xN7z1KXFf2BWREwere0BCzhAsdAsLWEs1ATRJSYTzMLtz6vQBoPDEQ9dki8K5eratniDHYoI-SIzZnL"
}
```

* device_token : 해당 기기의 토큰값

## Response

### < Success >
```json
{
    "data": null
}
```

#### ㅤ
### < Fail >

- 데이터 누락 (400)
```json
{
    "data": null
}
```

- 권한이 없는 경우 (401)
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


## ㅤ
### ㅤ

