### General Server Behavior
* HTTP 200: OK
* HTTP 4xx: Some kind of error

# GET /restaurant/:name
#### Request
> Cookie: token=_API_KEY_

#### Response
> ````js
{
  "exists": Boolean
}
````

# GET /bundle
#### Request
> Cookie: token=_API_KEY_
````js
{
  "restaurantName": String
  "restaurantDescription": String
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