# Video

## Get

Query all porn videos and use a filter to search for specific videos.

| URL |
|------------|
| `/api/Video/Get` |

| Input Parameter | Description |
|------------|-------------|
| `OnlySubscribedPornsites` optional | Filter title by a searchword |
| `SettingSearch.FilterSubscriptions.MyPornstars` optional | Filter by id |
| `SettingSearch.FilterSubscriptions.MyPornsites` optional | Filter by id |
| `SettingSearch.FilterSubscriptions.MyPlaylists` optional | Filter by id |
| - | - |
| `SettingSearch.FilterSource.Usenet` optional | Show only results with at least one Usenet source |
| `SettingSearch.FilterSource.Filehost` optional | Show only results with at least one FileHost source  |
| `SettingSearch.FilterSource.Torrent` optional | Show only results with at least one Torrent source  |
| `SettingSearch.FilterSource.Tube` optional | Show only results with at least one Tube source  |
| - | - |
| `SettingSearch.DisplaySettings.HideSource` optional | Show only sources from the filter source list |
| `SettingSearch.DisplaySettings.FavoriteSource` optional | Directly download from favorite source (possible values: Usenet, Torrent, Tube, FileHost) |
| - | - |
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

https://api.porndb.me/api/Video/Get