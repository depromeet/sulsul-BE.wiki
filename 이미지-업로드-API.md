`POST` `/api/v1/records/image`

**Input**

<img width="1432" alt="Untitled (1)" src="https://user-images.githubusercontent.com/59888684/176919234-c4c01263-e770-43fd-9ce8-ade7a1e9065b.png">

`multipartfile` 을 request로 받음. (`Content-Type: multipart/form-data`)

**Output**

```json
{
    "data": {
        "imageUrl": "https://sulsul-media-bucket.s3.ap-northeast-2.amazonaws.com/RECORD/ff3fac91-6b24-4972-88bb-8d2aea8d1bb5.jpeg"
    }
}
```