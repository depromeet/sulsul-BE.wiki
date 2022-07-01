## Input

```
POST /api/v1/records HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Content-Length: 206

{
    "beerId" : 1,
    "memberId" : 1,
    "content" : "맛이 좋아요(한줄평)",
    "feel" : 3,
		"imageUrl" : "https://www.notion.so/depromeet", 
    "isPublic" : true,
    "flavorIds" : [1,2,3]
}
```

