[<<- Back to REST API Home](REST-API)
## Index
* [Apps](#httpendpoints-apps)
* [Settings](#httpendpoints-settings)

## HTTPEndpoints Apps
### Description
Lists all of the Apps
### URL
`GET` `multiplug/httpendpoints/apps`
### JSON Response Example
```
[
    {
        "guid": "57309f13-0069-4232-bedb-adfb3ad700ad",
        "href": "/apps/",
        "isHidden": false,
        "isPartial": true,
        "name": "Overview",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.demo/example-file-upload/",
        "isHidden": false,
        "isPartial": true,
        "name": "Example File Upload",
        "type": 1
    }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `List: Apps`

## HTTPEndpoints Settings
### Description
Lists all of the Settings Apps
### URL
`GET` `multiplug/httpendpoints/settings`
### JSON Response Example
```
[
    {
        "guid": "50d282b1-6c45-4b2f-9f5b-ca886b44d278",
        "href": "/extensions/",
        "isHidden": false,
        "isPartial": true,
        "name": "Overview",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.ifttt/",
        "isHidden": false,
        "isPartial": true,
        "name": "If This Then That",
        "type": 2
    }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `List: Settings Apps`