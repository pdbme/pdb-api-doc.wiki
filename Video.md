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

| Output Parameter (resultList) | Description |
|------------|-------------|
| `siteId` | Id of the pornsite which released the video |
| `sitename` | Name of the pornsite which released the video  |
| `videoId` | Id of the video, used for future reference of the video (e.g. GetDetail) |
| `releaseDate` | scene release date |
| `releaseId` | scene release id |
| `releaseTitle` | Release title |
| `videoTitle` | Video title |
| `previewThumb` | Url to a thumbnail preview image |
| `pornstar1` | Id of pornstar 1 acting in video |
| `pornstar1Name` | Name of pornstar 1 acting in video|
| `pornstar2` | Id of pornstar 2 acting in video|
| `pornstar2Name` | Name of pornstar 2 acting in video|
| `gmlStudioId` | deprecated |
| `titleExtended` | More readable release title |
| `previewVideo` | Url to a preview video |
| `subscriptions.hasPornsiteSubscription` | Bool flag if user has a subscription to this pornsite |
| `subscriptions.hasPornstar1Subscription` | Bool flag if user has a subscription to pornstar 1 |
| `subscriptions.hasPornstar2Subscription` | Bool flag if user has a subscription to pornstar 2 |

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
            "releaseTitle": "21Naturals.20.06.12.Mia*******.Love.XXX.1080p.MP4-KTR",
            "videoTitle": "Mia Split Power Of Love",
            "previewThumb": "https://porn***.net/tube/13/33/133344_1.jpg",
            "pornstar1Name": null,
            "pornstar1": null,
            "pornstar2": null,
            "pornstar2Name": null,
            "gmlStudioId": null,
            "releaseDateLabel": "12-Jun",
            "titleExtended": "21Naturals 20.06.12 Mia ******* Love",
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
            "releaseTitle": "21Naturals.20.04.24.*******.XXX.1080p.MP4-KTR",
            "videoTitle": "Kinuski Happily Married",
            "previewThumb": "https://porn****.net/tube/92/80/92804_1.jpg",
            "pornstar1Name": null,
            "pornstar1": null,
            "pornstar2": null,
            "pornstar2Name": null,
            "gmlStudioId": null,
            "releaseDateLabel": "24-Apr",
            "titleExtended": "21Naturals 20.04.24 *******",
            "previewVideo": null,
            "subscriptions": {
                "hasPornsiteSubscription": false,
                "hasPornstar1Subscription": false,
                "hasPornstar2Subscription": false
            }
        }
]
```

## GetDetail

Get list of all releases of a specific video.

| URL |
|------------|
| `/api/Video/GetDetail` |

| Input Parameter | Description |
|------------|-------------|
| `VideoId` optional | VideoId to get details for |
| `ReleaseId` optional | ReleaseId of video to get details for |

| Output Parameter (resultList) | Description |
|------------|-------------|
| `compId` | computed Id of the release |
| `id` | Name of the pornsite which released the video  |
| `title` | Release title |
| `rType` | Release type |
| `siteId` | Id of the release site that provided the release |
| `downloadLink` | Download link to the release |
| `detailUrl` | Detail link to the release |
| `sitename` | Name of the site that provided the release |
| `siteUrl` | Url of the site that provided the release  |
| `description` | Release description |
| `videoId` | Id of the porn video |
| `links` | External links regarding this release |

Request
```json
{
    "ReleaseId": 67595,
    "VideoId": 0
}
```

Response
```json
{
    "message": null,
    "success": true,
    "page": 0,
    "take": 0,
    "resultTotal": 0,
    "totalPages": 0,
    "resultList": [
        {
            "compId": "t-10101",
            "id": 10101,
            "title": "DarkX.20.03.05.Athena.Faris.Interracial.Teen.Cutie.XXX.1080p.MP4-KTR",
            "rType": "nzb",
            "created": "2020-03-05T05:26:26",
            "siteId": 5,
            "downloadLink": "https://api.nzbgeek.info/api?t=get&id=******&apikey=*************",
            "detailUrl": "",
            "sitename": "nzbgeek.info",
            "siteUrl": "https://nzbgeek.info/",
            "sourceId": 5,
            "hasNzb": 1,
            "description": "",
            "videoId": 40701,
            "links": null
        },
        {
            "compId": "t-10117",
            "id": 10117,
            "title": "DarkX.20.03.05.Athena.Faris.Interracial.Teen.Cutie.XXX.XviD-iPT.Team",
            "rType": "nzb",
            "created": "2020-03-05T05:32:59",
            "siteId": 5,
            "downloadLink": "https://api.nzbgeek.info/api?t=get&id=********&apikey=***********",
            "detailUrl": "",
            "sitename": "nzbgeek.info",
            "siteUrl": "https://nzbgeek.info/",
            "sourceId": 5,
            "hasNzb": 1,
            "description": "",
            "videoId": 40701,
            "links": null
        }
]
```
