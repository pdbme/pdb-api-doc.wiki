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
    "Page":1,
    "Take":20,
    "Searchword":"",
    "OnlySubscribedPornsite": true,
    "SettingSearch": {
        "FilterSubscriptions": {
            "MyPornstars": true,
            "MyPornsites": true,
            "MyPlaylists": false
        },
        "FilterSource": {
            "Usenet": false,
            "Filehost": false,
            "Torrent": false,
            "Tube": false
        },
        "DisplaySettings": {
            "HideSource": false,
            "FavoriteSource": "Usenet"
        }
    }
}
```

Response
```json
{
    "message": null,
    "success": true,
    "page": 1,
    "take": 20,
    "resultTotal": 34,
    "totalPages": 2,
    "resultList": [
        {
            "siteId": 183,
            "siteName": "21Naturals",
            "created": "2020-06-12T08:23:18",
            "videoId": 49794,
            "releaseDate": "2020-06-12T00:00:00",
            "releaseId": 82630,
            "releaseTitle": "21Naturals.20.06.12.Mia.Split.Power.Of.Love.XXX.1080p.MP4-KTR",
            "videoTitle": "Mia Split Power Of Love",
            "previewThumb": "https://porndb.b-cdn.net/tube/13/33/133344_1.jpg",
            "pornstar1Name": null,
            "pornstar1": null,
            "pornstar2": null,
            "pornstar2Name": null,
            "gmlStudioId": null,
            "releaseDateLabel": "12-Jun",
            "titleExtended": "21Naturals 20.06.12 Mia Split Power Of Love",
            "previewVideo": null,
            "subscriptions": {
                "hasPornsiteSubscription": false,
                "hasPornstar1Subscription": false,
                "hasPornstar2Subscription": false
            }
        },
        {
            "siteId": 183,
            "siteName": "21Naturals",
            "created": "2020-04-24T06:17:54",
            "videoId": 44920,
            "releaseDate": "2020-04-24T00:00:00",
            "releaseId": 74917,
            "releaseTitle": "21Naturals.20.04.24.Kinuski.Happily.Married.XXX.1080p.MP4-KTR",
            "videoTitle": "Kinuski Happily Married",
            "previewThumb": "https://porndb.b-cdn.net/tube/92/80/92804_1.jpg",
            "pornstar1Name": null,
            "pornstar1": null,
            "pornstar2": null,
            "pornstar2Name": null,
            "gmlStudioId": null,
            "releaseDateLabel": "24-Apr",
            "titleExtended": "21Naturals 20.04.24 Kinuski Happily Married",
            "previewVideo": null,
            "subscriptions": {
                "hasPornsiteSubscription": false,
                "hasPornstar1Subscription": false,
                "hasPornstar2Subscription": false
            }
        }
]
```
