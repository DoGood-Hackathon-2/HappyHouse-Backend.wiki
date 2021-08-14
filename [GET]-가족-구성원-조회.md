## [GET] /api/{memberId}/family
```
ex) {base_url}/api/6/family
```

### Response Body
```json
{
    "message": "구성원 조회 성공입니다.",
    "data": {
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
```
