`GET` `/api/v1/profile`

![image](https://user-images.githubusercontent.com/53744363/176914380-e33043b0-49a5-4a86-95cb-c5c489334ad2.png)

프로필에 해당하는 정보들을 가져옵니다.

내가 반한 맥주는 삭제되지 않은 맥주에 대해 가져옵니다.

요청한 맥주 현황은 reject된 내용도 포함(즉 모든 내용을 가져옵니다.)합니다.

순서대로

- 마신 맥주
    - beerCount
- 기록한 티켓
    - recordCount
- 여행한 나라
    - countryCount
- 내가 반한 맥주
    - memberBeerCount
- 요청한 맥주 현황
    - requestbeerCount
- 닉네임
    - nickname
- 이메일
    - email
- 다음 level까지 작성해야할 record의 개수
    - remainRecord
        - **이게 0 혹은 음수이면 다음 level이 없다는 것입니다!!**

### Input

없습니다.

### Output

```json
{
  "success": true,
  "contents": {
    "beerCount": 1,
    "recordCount": 29,
    "countryCount": 1,
    "memberBeerCount": 0,
    "requestBeerCount": 40,
    "nickname": "류찬",
    "email": "ccccc0203@hanmail.net",
    "remainRecord": -9
  },
  "error": null
}
```