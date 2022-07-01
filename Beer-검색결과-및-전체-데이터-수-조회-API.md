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