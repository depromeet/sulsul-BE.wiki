<details>
<summary><b>Beer 상세정보 조회 API</b></summary>

<!-- summary 아래 한칸 공백 두어야함 -->

**Input**

<img width="1427" alt="Untitled" src="https://user-images.githubusercontent.com/59888684/176911170-0eed6de6-7283-4d4e-88a3-9b039fe28f21.png">

**Output**

```json
{
    "success": true,
    "contents": {
        "id": 8,
        "country": {
            "id": 3,
            "nameKor": "중국",
            "nameEng": "china",
            "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/thumb/6/6f/Proposal_4_for_the_PRC_flag.svg/250px-Proposal_4_for_the_PRC_flag.svg.png",
            "backgroundImageUrl" : "https://drive.google.com/file/d/1rBkH2z8kE0cYzaRPdvUJjJx0z6aPuprQ/view?usp=sharing",
            "continent": {
                "id": 1,
                "name": "아시아"
            }
        },
        "type": {
            "nameEng": "BROWN_ALE",
            "nameKor": "브라운 에일",
            "description": "짙은 호박색부터 갈색까지 다양하다. 캐러멜과 초콜릿 맛이 뚜렷하다. 영국 북동부의 갈색 에일은 강하고, 종종 견과류가 많은 경향이 있는 반면, 영국 남부의 에일은 대개 더 진하고, 달콤하고, 알코올 함량이 낮습니다. 북미산 갈색 에일은 보통 영국산 에일보다 건조하며, 미국식 홉 품종으로 인해 감귤류 악센트와 아로마, 쓴맛, 중간 정도의 몸매를 가지고 있다. 에스터에서 나오는 과일은 가라앉는다. 차가운 온도로 차가워지면 약간의 흐릿함이 나타날 수 있습니다.",
            "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Oak_Creek_Nut_Brown_Ale_%2827911122885%29.jpg/1599px-Oak_Creek_Nut_Brown_Ale_%2827911122885%29.jpg?20180406183442"
        },
        "nameKor": "칭다오",
        "nameEng": "TSINGTAO",
        "startCountry": {
            "nameKor": "한국",
            "nameEng": "korea"
        },
        "endCountry": {
            "nameKor": "중국",
            "nameEng": "china"
        },
        "imageUrl": "https://w.namu.la/s/78533ec31e7dfb35f3f9daa9b11a6c089e920cdf6eb64c063f63a917165504667a36f29e33b08d57f209aa2519ae79f5323cec56c9948cbb31d9c6bb4020c2df95b8c163bd1726aa3c461e946010c054b2a04fa4707d702a065aa6d54f75e1037e31319a679ca76aed8ceb6cbd3c8597",
        "content": "적당히 쌉싸름한 맛.",
        "alcohol": 4.7,
        "price": 4000,
        "volume": 500,
        "createdAt": "2022-05-22T18:01:11",
        "updatedAt": "2022-05-22T18:01:11",
        "isLiked": false
    },
    "error": null
}
```

출발지(전에 마신 맥주 원산지) → 도착지(현재 마신 맥주 원산지)
</details>

