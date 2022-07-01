`POST` `/api/v2/beers/liked`

<br>

```
{
  "success": true,
  "resultCount": 20,
  "contents": [
    {
      "id": 2,
      "country": {
        "id": 3,
        "nameKor": "string",
        "nameEng": "string",
        "imageUrl": "string",
        "continent": {
          "id": 1,
          "name": "아시아"                },

      },
      "type": {
        "nameEng": "BROWN_ALE",
        "nameKor": "브라운 에일",
        "description": "string",
        "imageUrl": "string"
      },
      "nameKor": "string",
      "nameEng": "string",
      "imageUrl": "string",
      "content": "string",
      "alcohol": 4.7 ,
      "price": 2500,
      "volume": 500,
      "deletedAt": null,
      "createdAt": "2022-05-22T18:01:05",
      "updatedAt": "2022-05-22T18:01:05",
      "feel": 4,
      "isLiked": true
    }
  ],
  "hasNext": true,
  "nextCursor": 4,
  "error": null
}
```