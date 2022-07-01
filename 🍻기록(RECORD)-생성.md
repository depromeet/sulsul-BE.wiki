## Input

```
POST /api/v1/records HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Content-Length: 206

{
    "beerId" : 1,
    "memberId" : 1,
    "content" : "맛이 좋아요(한줄평)",
    "feel" : 3,
		"imageUrl" : "https://www.notion.so/depromeet", 
    "isPublic" : true,
    "flavorIds" : [1,2,3]
}
```

## Output

```
{
    "success": true,
    "contents": {
        "id": 20,
        "content": "맛이 좋아요(한줄평)",
        "feel": 3,
        "imageUrl": "https://www.notion.so/depromeet",
        "memberRecordDto": null,
        "createdAt": "2022-05-31T19:57:37.2721933",
        "updatedAt": null,
        "startCountryKor": "seoul",
        "startCountryEng": "서울",
        "endCountryKor": "12",
        "endCountryEng": "12",
        "flavorDtos": [
            {
                "id": 1,
                "content": "탄 맛이나요"
            },
            {
                "id": 2,
                "content": "목넘김이 부드러워요"
            },
            {
                "id": 3,
                "content": "쓴 맛이 나요"
            }
        ],
        "beerResponseDto": {
            "id": null,
            "country": null,
            "type": null,
            "nameKor": "평양",
            "nameEng": "평양",
            "imageUrl": "https://www.naver.com",
            "content": "1",
            "alcohol": null,
            "price": 1,
            "volume": 1,
            "createdAt": null,
            "updatedAt": null,
            "feel": null,
            "isLiked": null
        },
        "recordCount": 13
    },
    "error": null
}
```

