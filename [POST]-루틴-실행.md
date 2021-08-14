## [POST] /api/{memberId}/routines/{routineId}/complete
```
ex) /api/6/routines/23/complete
```

### Request Body
```json
{
    "image": "test.png",
    "comment": "사실 힘들었다"
}
```

### Response Body
```json
{
    "message": "루틴 실행 성공입니다.",
    "data": null
}
```
