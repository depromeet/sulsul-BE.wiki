`GET`
`/api/v1/flavors/{beerId}`

맥주 상세정보

![image](https://user-images.githubusercontent.com/53744363/176911588-10e1bf11-f170-4b4b-b25e-ffc0dbe6ccf3.png)

### Input

- beerId

![image](https://user-images.githubusercontent.com/53744363/176911600-c40e6d57-d255-4c3f-8e6c-bd15d286ef77.png)

### Output

```json
{
  "success": true,
  "contents": [
    {
      "content": "쓴 맛이 나요",
      "count": 5
    },
    {
      "content": "목넘김이 부드러워요",
      "count": 2
    },
    {
      "content": "탄 맛이 나요",
      "count": 2
    }
  ],
  "error": null
}
```

해당 beerId에 있는 record에 적용된 content와 그 숫자를

높은 숫자부터 내림차순 + id순서로 정렬해서 보여줍니다.