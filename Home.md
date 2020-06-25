# porndb.me API Documentation

## Getting started

### Introduction
The porndb API can be reached via:

`https://api.porndb.me/api`

### Request types

All request must be HTTP POST-requests. Results are returned in JSON. Request parameters are submitted in JSON (body part).

### Authorization

API requires the users API key to be supplied all API requests in order for it to work. The API key is randomly generated and is static unless the user decides to change the key. Also keep your API key a secret, never post it in public. The user can see their API key in the [profile](https://app.porndb.me/profile) section. Please register an account at [porndb.me](http://app.porndb.me) to use our API.

API requests must be authorized by an valid API key that is submitted by HTTP-Header:

`X-PORNDB-APIKEY`

### HTTP Headers

```http
Content-Type:    application/json
X-PORNDB-APIKEY: ee16851b3df8265eb2ec17ac77455d90
```

### Paging

All major query functions in the API have paging limits that should be submitted with the JSON body. The attributes `page` and `take` are for paging.  Here is an example where we are requesting the first result page with a maximum of 50 result entries that contain a searchword poolparty in the title:

```json
{
    "Searchword": "poolparty",
    "Take": 50,
    "Page": 1
}
```

## API functions overview

| Function | Description |
|----------|-------------|
| [Pornsite/GetByFilter](https://github.com/pdbme/pdb-api-doc/wiki/Pornsite#getbyfilter) | Search list of pornsites and get there name and id |



