`GET` `/api/v1/records/tickets/{recordId}`

![image](https://user-images.githubusercontent.com/53744363/176914775-9b267f46-ad59-4c31-9ae3-6410d8913db9.png)

해당 유저의 record정보에 입력된 맥주들을 리스트업하는 메소드

### INPUT

swagger 상에서는 requeired로 되어 있지만, 실제로는 값을 넣지 않아도 괜찮습니다.

해당 유저의 모든 맥주 관련 정보가 출력되며 파라미터인
’recordId’의 경우는

페이징용으로 사용된다고 생각해주시면 될 것 같아요

default는 값을 보내지 않으면 됩니다!

페이징은 9개를 기준으로 진행됩니다.

![image](https://user-images.githubusercontent.com/53744363/176914819-00f1a2b5-d1b8-4d0f-b805-5bc971ddd8f5.png)

### OUTPUT

```json
{
  "success": true,
  "resultCount": 29,
  "contents": [
    {
      "id": 33,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T08:15:28",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 31,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:35",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 30,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:35",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 29,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:35",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 28,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:35",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 27,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:34",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 26,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:34",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 25,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:34",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    },
    {
      "id": 24,
      "feel": 3,
      "startCountryEng": "Korea",
      "endCountryEng": "Korea",
      "startCountryKor": "한국",
      "endCountryKor": "한국",
      "imageUrl": "https://www.notion.so/depromeet",
      "createdAt": "2022-06-11T03:10:34",
      "beerResponseDto": {
        "id": null,
        "country": null,
        "type": null,
        "nameKor": "빅슬라이스 IPA",
        "nameEng": "Big Slice Ipa",
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/BEER/big_slice_ipa.png",
        "content": "열대 과일향과 몰트의 고소함",
        "alcohol": 5.4,
        "price": 3500,
        "volume": 500,
        "createdAt": null,
        "updatedAt": null,
        "feel": null,
        "isLiked": null
      }
    }
  ],
  "hasNext": true,
  "nextCursor": 23,
  "error": null
}
```