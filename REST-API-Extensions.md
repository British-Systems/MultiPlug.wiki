[<<- Back to REST API Home](REST-API)
* [Extensions Enable](#extensions-enable)
* [Extensions Disable](#extensions-disable)
* [Extensions Load](#extensions-load)
* [Extensions UnLoad](#extensions-unload)
* [Extensions Remove](#extensions-remove)

## Extensions Enable
### Description
Enables an Extension
### URL
`POST` `multiplug/extensions/enable`
### Data
`String` `extension`
### JSON Response Example
```
[
 "code": 200,
 "message: "OK"
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Enable or Disable`

## Extensions Disable
### Description
Disables an Extension
### URL
`POST` `multiplug/extensions/disable`
### Data
`String` `extension`
### JSON Response Example
```
[
 "code": 200,
 "message: "OK"
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Enable or Disable`

## Extensions Load
### Description
Loads an Extension
### URL
`POST` `multiplug/extensions/load`
### Data
`String` `extension`
### JSON Response Example
```
[
 TODO TODO TODO
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Load or Unload`

## Extensions UnLoad
### Description
Unloads an Extension
### URL
`POST` `multiplug/extensions/unload`
### Data
`String` `extension`
### JSON Response Example
```
[
 TODO TODO TODO
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Load or Unload`

## Extensions Remove
### Description
Removes (Deletes) an Extension on next system restart
### URL
`POST` `multiplug/extensions/remove`
### Data
`String` `extension`
### JSON Response Example
```
[
 TODO TODO TODO
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Remove`
