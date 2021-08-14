## [POST] /api/{memberId}/routines
```
ex) /api/6/routines
```

### Request Body
```json
{
	"title": "모닝 스트레칭",
	"subTitle": "8시 아침 스트레칭하자",
	"startDate": "2021-08-15",
	"time": "08:10:00",
	"memberList": [4],
	"dayList": [1, 3, 5]
}
```
- memberList: 추가할 멤버 id 리스트(자기 자신은 제외)
- dayList: 일요일(1), 월요일(2), 화요일(3), 수요일(4), 목요일(5), 금요일(6), 토요일(7)

### Response Body
```json
{
    "message": "루틴 등록 성공입니다.",
    "data": null
}
```