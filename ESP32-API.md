## esp

#### 목차

- `/esp/`
- `/esp/{pk}/size/`

### /esp/

### `POST`

#### Request Format (x-www-form-urlencoded)

| KEY      | VALUE(Data Type) |
| -------- | ---------------- |
| ip       | string           |
| size     | string           |
| isEnd    | int              |

(size 임시로 s,m,l)

#### Response Format - Success

물고기 크기 업데이트에 성공하면 다음의 데이터 리턴 `status 200`

```json
{
    "message": "크기 업데이트 성공"
}
```

#### Response Format - Fail

회원 등록에 실패하면 다음의 데이터 리턴 `status 400`

```json
{
    "message": "error ocurred"
}
```

잘못된 카메라 ip 주소가 입력 되었을 때 `status 400`

```json
{
     "message": "유효한 카메라가 아닙니다."
}
```



### /esp/{pk}/size/

pk - nursery_id

### `POST`

#### Response Format - Success

크기 측정 시작에 성공하면 다음의 데이터 리턴 `status 200`

```json
{
    "message": "크기 측정 시작"
}
```

#### Response Format - Fail

크기 측정 시작에 실패하면 다음의 데이터 리턴 `status 400`

```json
{
    "error": "error ocurred"
}
```
