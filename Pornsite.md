# Pornsite

## GetByFilter

Query all pornsites and use a filter to search for specific sites.

| URL |
|------------|
| `/api/Pornsite/GetByFilter` |

| Input Parameter | Description |
|------------|-------------|
| `Searchword` optional | Filter title by a searchword |
| `Id` optional | Filter by id |
| `Take` | Paging: take a maximum number of result entries |
| `Page` | Paging: start with a specific result page |

| Output Parameter | Description |
|------------|-------------|
| `id` | Id |
| `sitename` | Name |
| `videoCount` | How many videos has this pornsite |
| `url` | Url |

Request
```json
{
    "Searchword": "21",
    "Take": 50,
    "Page": 1
}
```

Response
```json
[
    {
        "id": 183,
        "sitename": "21Naturals",
        "videoCount": 41,
        "url": ""
    },
    {
        "id": 235,
        "sitename": "21FootArt",
        "videoCount": 21,
        "url": ""
    }
]
```

##