## [GET] /api/{memberId}/routines
```
ex) {base_url}/api/6/routines
```
### Request Body
```json
{
    "title": "아침밥 챙겨먹기"
}
```

### Response Body
```json
{
    "message": "루틴 조회 성공입니다.",
    "data": [
        {
            "nickname": "엄마",
            "memberImage": "fjafefaj.png",
            "routineImage": null,
            "comment": "테스트",
            "date": "2021-08-06T20:25:08"
        },
        {
            "nickname": "아빠",
            "memberImage": "fjafefaj.png",
            "routineImage": null,
            "comment": "테스트다",
            "date": "2021-08-06T20:25:08"
        },
        {
            "nickname": "아들1",
            "memberImage": "fjafefaj.png",
            "routineImage": "fjafefaj.png",
            "comment": "테스트 후기다",
            "date": "2021-08-06T20:25:08"
        },
        {
            "nickname": "아들1",
            "memberImage": "fjafefaj.png",
            "routineImage": null,
            "comment": "테스트 후기다 222",
            "date": "2021-08-06T20:25:08"
        }
    ]
}
```
