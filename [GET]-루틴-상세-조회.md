## [GET] /api/{memberId}/family
```
ex) {base_url}/api/6/routines/22
```

### Response Body
```json
{
    "message": "루틴 조회 성공입니다.",
    "data": {
        "title": "아침밥 챙겨먹기",
        "subTitle": "밥은 꼭 챙겨먹고 다녀라",
        "startDate": "2021-08-08",
        "time": "23:59:59",
        "dayList": [],
        "familyList": {
            "memberList": [
                {
                    "id": 4,
                    "nickname": "엄마",
                    "image": "fjafefaj.png"
                },
                {
                    "id": 5,
                    "nickname": "아빠",
                    "image": "fjafefaj.png"
                },
                {
                    "id": 6,
                    "nickname": "나",
                    "image": "fjafefaj.png"
                }
            ]
        }
    }
}
```
