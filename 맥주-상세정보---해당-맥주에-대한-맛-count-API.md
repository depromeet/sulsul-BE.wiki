맥주 상세정보

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/10417bda-f1fc-4449-8509-0ccbe178cef0/Untitled.png)

### Input

- beerId

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9113a606-454e-4963-a56b-a23e52ccfd9f/Untitled.png)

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