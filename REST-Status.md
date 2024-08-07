[<<- Back to REST API Home](REST-API)
## Index
* [Status](#current-status)
* [Software Update Status](#software-update-status)
* [Software Update Refresh](#software-update-refresh)


## Current Status
### Description
Returns the MultiPlug Status
### URL
`GET` `multiplug/status`
### JSON Response Example
```
{
  "state": "running",
  "startuptime": "01/01/2022 12:00:00.000",
  "webSocketConnections": "1",
  "orphanWebSocketConnections": "0"
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Update MultiPlug Core Software`

## Software Update Status
### Description
Gets the Status of Software Updates via a Internet Connection
### URL
`GET` `multiplug/status/update`
### JSON Response Example
```
[
  {
    "assemblyName": "MultiPlug.Ext.Recipe.File",
    "name": "Simple File Configurator",
    "versionCurrent": "1.0.14.0",
    "versionLatest": "1.0.14",
    "update": false
  },
  {
    "assemblyName": "MultiPlug.Ext.SerialPort",
    "name": "Serial Port",
    "versionCurrent": "1.0.6.0",
    "versionLatest": "1.0.7",
    "update": true
  },
  {
    "assemblyName": "MultiPlug.Ext.Thm.Default2016",
    "name": "Default2016",
    "versionCurrent": "1.0.28.0",
    "versionLatest": "1.0.28",
    "update": false
  }
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Update MultiPlug Core Software`

## Software Update Refresh
### Description
Refreshed the Status of Software Updates via a Internet Connection
### URL
`POST` `multiplug/status/update`

### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Update MultiPlug Core Software`