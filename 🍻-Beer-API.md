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

---

<details>
<summary><b>Beer 조회(필터/정렬/검색 포함) API</b></summary>

<!-- summary 아래 한칸 공백 두어야함 -->

**Input**

```json
{
  "query": "맥주", // String (검색어)
  "cursor": 0, // Long (null 시 맨처음 데이터 부터 limit 까지 가져옴)
  "limit": 20,  // Long
  "filter": {
    "beerTypes": [ // 맥주 종류 (Enum(String), 대/소문자 가능, nullable)
      "pale_ale", "pilsner" 
    ],
    "countryIds": [ // Long (복수 가능, 국가 id값, nullable)
      1, 2, 3     
    ]
  },
  "sortBy": [  // 정렬기준(복수가능, 소문자가능)
    "alcohol.asc", "createdAt.desc"
  ]
}
```

[Request 데이터](https://www.notion.so/db5229325b6c4e1a99799df6b11847d8)

```
**현재 지원 중인 BeerType 종류**
- LIGHT_ALE
- IPA
- PALE_ALE
- BROWN_ALE
- LARGER
- WEIZEN
- PILSNER
```

```
현재 지원 중인 **sortBy** 종류 (요청은 괄호() 안에 있는 값으로 수행)
- NAME_KOR_ASC("nameKor.asc")
- NAME_KOR_DESC("nameKor.desc")
- NAME_ENG_ASC("nameEng.asc")
- NAME_ENG_DESC("nameEng.desc")
- ALCOHOL_ASC("alcohol.asc")
- ALCOHOL_DESC("alcohol.desc")
- RECORD_ASC("record.asc")
- RECORD_DESC("record.desc")
- ID_ASC("createdAt.asc")
- ID_DESC("createdAt.desc")
- UPDATED_AT_ASC("updatedAt.asc")
- UPDATED_AT_DESC("updatedAt.desc")
```

<br>

**Output**

```json
{
	"success": true,
	"resultCount": 20,
	"contents": [
	    {
	        "id": 128,
	        "country": {
	            "id": 5,
	            "nameKor": "독일",
	            "nameEng": "germany",
	            "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/thumb/b/ba/Flag_of_Germany.svg/255px-Flag_of_Germany.svg.png",
	            "continent": {
	                "id": 2,
	                "name": "유럽"
	            }
	        },
	        "type": {
	            "nameEng": "WEIZEN",
	            "nameKor": "바이젠",
	            "description": "밝은색을 띄는, 상쾌한 독일식 밀맥주입니다. 높은 탄산과, 깔끔한 끝맺음(dry finish), 부드러운 마우스필과 독특한 바나나와 클로브 같은 효모 특성이 있습니다. 청량감과 빠른 숙성이 특징인 바이스 비어는 낮은 홉 함량과 banana-and-clove 효모의 특징을 가졌습니다. 바이스 비어는 맛이 잘 변하지 않지만 제조 후 얼마 되지 않은 신선한 상태일 때 가장 맛있습니다. “mit hefe(효모 함유)” 버전은 효모가 남아있는 채로 마시고, “크리스탈” 버전은 깨끗하게 거른 후 음용합니다. 크리스탈 바이젠은 보통 mit hefe 바이스 비어보다 더 프루티하며 약품 냄새가 덜 나는 것으로 알려져 있습니다. 미국에서는 헤페바이젠이라고도 불립니다.\n",
	            "imageUrl": "https://contents.lotteon.com/itemimage/_v183701/LO/16/85/27/12/04/_1/68/52/71/20/5/LO1685271204_1685271205_1.jpg/dims/resizef/720X720"
	        },
	        "nameKor": "슈나이더 운트 손",
	        "nameEng": "Schneider Weisse",
	        "imageUrl": "https://mblogthumb-phinf.pstatic.net/MjAxOTEwMDFfMTU1/MDAxNTY5OTE2ODc5OTkw.-RzvHO5FH5uv1kpHB-j54zY_6Ev7Q0xQ1-jd6ahIdycg.U6yAXdV16PBS-twN2ci2PaMTGd4Zf3_JqGO3DRRHFGMg.JPEG.velugabrewery/OG_G._Schneider__Sohn_Tap7_Original.jpeg?type=w800",
	        "content": "적당히 쌉싸름한 맛.",
	        "alcohol": 4.7,
	        "price": 4000,
	        "volume": 500,
	        "createdAt": "2022-05-22T18:04:05",
	        "updatedAt": "2022-05-22T18:04:05",
	        "feel": null,
	        "isLiked": false
	    },
			{
	        "id": 1,
	        "country": {
	            "id": 3,
	            "nameKor": "중국",
	            "nameEng": "china",
	            "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/thumb/6/6f/Proposal_4_for_the_PRC_flag.svg/250px-Proposal_4_for_the_PRC_flag.svg.png",
	            "continent": {
	                "id": 1,
	                "name": "아시아"
	            }
	        },
	        "type": {
	            "nameEng": "LARGER",
	            "nameKor": "라거",
	            "description": "에일이 가볍고 복잡한 향이 나며 탄산이 적은 것에 비해, 라거는 약간의 보리향과 첨가되는 홉의 향을 제외하면 거의 향이 없다. 대신 가벼운 바디감과 강한 탄산감으로 청량감이 매우 빼어나며, 이 시원하고 깔끔함이 현대인의 취향에 어울려 맥주 생산의 절대 대다수를 차지하게 되었다. 또한 이 직선적인 스타일과 아주 최근에 유행하게 되었다는 역사적인 특징으로 에일에 비해 하위 분류가 적은 편이다.",
	            "imageUrl": "https://cdn.imweb.me/thumbnail/20211024/d9e69607bbc0b.jpg"
	        },
	        "nameKor": "칭다오",
	        "nameEng": "TSINGTAO",
	        "imageUrl": "https://w.namu.la/s/78533ec31e7dfb35f3f9daa9b11a6c089e920cdf6eb64c063f63a917165504667a36f29e33b08d57f209aa2519ae79f5323cec56c9948cbb31d9c6bb4020c2df95b8c163bd1726aa3c461e946010c054b2a04fa4707d702a065aa6d54f75e1037e31319a679ca76aed8ceb6cbd3c8597",
	        "content": "적당히 쌉싸름한 맛.",
	        "alcohol": 4.7,
	        "price": 4000,
	        "volume": 500,
	        "createdAt": "2022-05-22T18:00:59",
	        "updatedAt": "2022-05-22T18:00:59",
	        "feel": null,
	        "isLiked": false
	    },
	    {
	        "id": 126,
	        "country": {
	            "id": 5,
	            "nameKor": "독일",
	            "nameEng": "germany",
	            "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/thumb/b/ba/Flag_of_Germany.svg/255px-Flag_of_Germany.svg.png",
	            "continent": {
	                "id": 2,
	                "name": "유럽"
	            }
	        },
	        "type": {
	            "nameEng": "WEIZEN",
	            "nameKor": "바이젠",
	            "description": "밝은색을 띄는, 상쾌한 독일식 밀맥주입니다. 높은 탄산과, 깔끔한 끝맺음(dry finish), 부드러운 마우스필과 독특한 바나나와 클로브 같은 효모 특성이 있습니다. 청량감과 빠른 숙성이 특징인 바이스 비어는 낮은 홉 함량과 banana-and-clove 효모의 특징을 가졌습니다. 바이스 비어는 맛이 잘 변하지 않지만 제조 후 얼마 되지 않은 신선한 상태일 때 가장 맛있습니다. “mit hefe(효모 함유)” 버전은 효모가 남아있는 채로 마시고, “크리스탈” 버전은 깨끗하게 거른 후 음용합니다. 크리스탈 바이젠은 보통 mit hefe 바이스 비어보다 더 프루티하며 약품 냄새가 덜 나는 것으로 알려져 있습니다. 미국에서는 헤페바이젠이라고도 불립니다.\n",
	            "imageUrl": "https://contents.lotteon.com/itemimage/_v183701/LO/16/85/27/12/04/_1/68/52/71/20/5/LO1685271204_1685271205_1.jpg/dims/resizef/720X720"
	        },
	        "nameKor": "슈나이더 운트 손",
	        "nameEng": "Schneider Weisse",
	        "imageUrl": "https://mblogthumb-phinf.pstatic.net/MjAxOTEwMDFfMTU1/MDAxNTY5OTE2ODc5OTkw.-RzvHO5FH5uv1kpHB-j54zY_6Ev7Q0xQ1-jd6ahIdycg.U6yAXdV16PBS-twN2ci2PaMTGd4Zf3_JqGO3DRRHFGMg.JPEG.velugabrewery/OG_G._Schneider__Sohn_Tap7_Original.jpeg?type=w800",
	        "content": "적당히 쌉싸름한 맛.",
	        "alcohol": 4.7,
	        "price": 4000,
	        "volume": 500,
	        "createdAt": "2022-05-22T18:04:05",
	        "updatedAt": "2022-05-22T18:04:05",
	        "feel": 3,
	        "isLiked": false
	    }
	],
	"hasNext": true,
	"nextCursor": 15,
	"error": null
}
```
</details>

---

<details>
<summary><b>Beer 검색결과 및 전체 데이터 수 조회 API</b></summary>

<!— summary 아래 한칸 공백 두어야함 —>

**Input**

```json
{
  "query": "",
  "cursor": 1,
  "limit": 1,
  "filter": {
    "beerTypes": [
    ],
    "countryIds": [
      1, 2, 3     
    ]
  },
  "sortBy": [
    "createdAt.asc"
  ]
}
```

<br>

**Output**

```json
{
    "success": true,
    "contents": {
        "searchResultCount": 20,
        "entireResultCount": 70
    },
    "error": null
}
```
</details>

---

<details>
<summary><b>Beer 전체 데이터 수 조회 API</b></summary>

<!— summary 아래 한칸 공백 두어야함 —>

</details

<details>
<summary><b>Beer 조회(필터/정렬/검색 포함) API</b></summary>

<!— summary 아래 한칸 공백 두어야함 —>
**Input**

```json
{
  "query": "",
  "cursor": 1,
  "limit": 1,
  "filter": {
    "beerTypes": [
    ],
    "countryIds": [
      1, 2, 3     
    ]
  },
  "sortBy": [
    "createdAt.asc"
  ]
}
```


**Output**

```json
{
    "success": true,
    "contents": {
        "totalCount": 70
    },
    "error": null
}
```
</details>


<details>
<summary><b>맥주 추천 API</b></summary>

<!— summary 아래 한칸 공백 두어야함 —>
`GET` `/api/v1/beers/recommend`

<br>

</details>

<details>
<summary><b>Beer 조회(필터/정렬/검색 포함) API</b></summary>

<!— summary 아래 한칸 공백 두어야함 —>

</details>
