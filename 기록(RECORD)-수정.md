`PATCH` `/api/v1/records`

## Input

```json
{
    "content" : "맛이 좋았어요",
    "feel" : 3,
		"imageUrl" : "https://www.notion.so/depromeet", 
    "isPublic" : true,
    "flavorIds" : [1,2,3],
    "recordId": 1
}
```

### Validation 규칙( 기록(RECORD) 생성과 동일 )

![image](https://user-images.githubusercontent.com/53744363/176913337-98d44ee6-e592-4081-9f35-d333dd36ddd4.png)

- `content` : 256자 이하여야 합니다.
- `flavorIds` : 최소 한개를 포함해야 하며, 3개를 초과할 수 없습니다.
- `feel` : `**NotNull**` 이며 최소 1, 최대 5 값을 가집니다.

### Output

```json
{
  "success": true,
  "contents": {
    "id": 1,
    "content": "맛이 좋아요(한줄평)",
    "feel": 3,
    "imageUrl": "https://www.notion.so/depromeet",
    "memberRecordDto": null,
    "createdAt": "2022-06-05T17:38:21.674036",
    "updatedAt": null,
    "startCountryKor": "한국",
    "startCountryEng": "KOR",
    "endCountryKor": "독일",
    "endCountryEng": "GER",
    "flavorDtos": [
      {
        "id": 1,
        "content": "목넘김이 부드러워요"
      },
      {
        "id": 2,
        "content": "톡 쏘는 맛이 강해요"
      },
      {
        "id": 3,
        "content": "깔끔한 맛이에요"
      }
    ],
    "beerResponseDto": {
      "id": null,
      "country": null,
      "type": null,
      "nameKor": "하이네켄",
      "nameEng": "Hineken",
      "imageUrl": "sample url image",
      "content": "1",
      "alcohol": 99.1,
      "price": 22222,
      "volume": 500,
      "createdAt": null,
      "updatedAt": null,
      "feel": null,
      "isLiked": null
    },
    "recordCount": 26
  },
  "error": null
}
```