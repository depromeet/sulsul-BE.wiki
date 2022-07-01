`/api/v1/flavors/{beerId}`

![image](https://user-images.githubusercontent.com/53744363/176908028-90047c1a-cc45-41e9-82cd-2c199cd5a96e.png)

### Input

- beerId

![image](https://user-images.githubusercontent.com/53744363/176907981-81b1d81e-921c-4773-b63d-0be3888826c3.png)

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