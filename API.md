### General Server Behavior
* HTTP 200: OK
* HTTP 4xx: Some kind of error

### Date representation
* RFC 3339 (e.g. 2016-05-20T13:02:01Z)

# GET /restaurant/:name
#### Request
> Cookie: token=_API_KEY_

#### Response
> ````js
{
  "exists": Boolean
}
````

# POST /bundle
#### Request
> Cookie: token=_API_KEY_
````js
{
  "restaurantName": String
  "bundleDescription": String
}
````

#### Response
> ````js
{
  "bundleId": Number
}
````

# POST /sample
#### Request
> Cookie: token=_API_KEY_
````js
{
  "bundleId": Number
  "timestamp": Date
  "WiFiList": []
}
````

#### Response
> ````js
{
}
````