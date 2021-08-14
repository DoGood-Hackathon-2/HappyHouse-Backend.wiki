## [GET] /api/{memberId}/mypage
```
ex) {base_url}/api/6/mypage
```

### Response Body
```json
{
    "message": "마이페이지 조회 성공입니다.",
    "data": {
        "familyName": "큐트하우스",
        "nickname": "나",
        "routineRate": 9,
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
                "nickname": "아들1",
                "image": "fjafefaj.png"
            }
        ],
        "routine": {
            "repeatList": [
                {
                    "id": 16,
                    "title": "3분 산책",
                    "subTitle": "산책하자 엄마",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-07-03",
                    "dayList": [
                        2,
                        3
                    ],
                    "time": "23:59:59",
                    "memberList": [
                        null,
                        "fjafefaj.png"
                    ]
                },
                {
                    "id": 17,
                    "title": "3분 산책",
                    "subTitle": "산책하자 엄마",
                    "requesterImage": null,
                    "date": "2021-07-03",
                    "dayList": [
                        2,
                        3
                    ],
                    "time": "23:59:59",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                },
                {
                    "id": 19,
                    "title": "3분 산책",
                    "subTitle": "산책하자 엄마",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-08-08",
                    "dayList": [
                        2,
                        3
                    ],
                    "time": "23:59:59",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                },
                {
                    "id": 20,
                    "title": "3분 산책",
                    "subTitle": "산책하자 엄마",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-08-03",
                    "dayList": [
                        2
                    ],
                    "time": "23:59:59",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                },
                {
                    "id": 25,
                    "title": "모닝 스트레칭",
                    "subTitle": "8시 아침 스트레칭하자",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-08-15",
                    "dayList": [
                        1,
                        3,
                        5
                    ],
                    "time": "08:10:00",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                }
            ],
            "notRepeatList": [
                {
                    "id": 21,
                    "title": "3분 산책",
                    "subTitle": "산책하자 엄마",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-08-08",
                    "dayList": null,
                    "time": "23:59:59",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                },
                {
                    "id": 22,
                    "title": "아침밥 챙겨먹기",
                    "subTitle": "밥은 꼭 챙겨먹고 다녀라",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-08-08",
                    "dayList": null,
                    "time": "23:59:59",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                },
                {
                    "id": 23,
                    "title": "달이 간식주기",
                    "subTitle": "간식 주고 1시간 후에 산책 잊지마",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-08-08",
                    "dayList": null,
                    "time": "23:59:59",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                },
                {
                    "id": 24,
                    "title": "3분 산책",
                    "subTitle": "산책하자 엄마",
                    "requesterImage": "fjafefaj.png",
                    "date": "2021-08-08",
                    "dayList": null,
                    "time": "23:59:59",
                    "memberList": [
                        "fjafefaj.png",
                        "fjafefaj.png",
                        "fjafefaj.png"
                    ]
                }
            ]
        }
    }
}
```
