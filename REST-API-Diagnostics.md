[<<- Back to REST API Home](REST-API)
## Index
* [View System Log](#diagnostics-system-view)
* [View Extension System Log](#diagnostics-extension-system-view)
* [List Extension Logs](#Diagnostics-extension-list-logs)

## Diagnostics System View
### Description
Returns the contents of the Multiplug System Log
### URL
`GET` `multiplug/diagnostics/logs/system/view`
### JSON Response Example
```
[
  "30/06/2024 13:53:50 429 INFO Preflight MultiPlug.Preflight.dll Version: 1.0.6.0",
  "30/06/2024 13:53:50 442 INFO Preflight MultiPlug.Prerequisites.dll Version: 1.0.0.0",
  "30/06/2024 13:53:50 403 INFO Preflight MultiPlug.Base.dll Version: 1.0.71.0",
  "30/06/2024 13:53:50 405 INFO Preflight MultiPlug.Core.dll Version: 2.2.81.0",
  "30/06/2024 13:53:50 444 INFO Preflight MultiPlug.Shared.dll Version: 1.0.7.0",
  "30/06/2024 13:53:50 440 INFO Preflight MultiPlug.Core.Domain.dll Version: 1.0.7.0",
  "30/06/2024 13:53:50 407 INFO Preflight MultiPlug.Defaults.dll Version: 1.0.8.0"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Diagnostics`

## Diagnostics Extension System View
### Description
Returns the contents of the Multiplug Extension System Log
### URL
`GET` `multiplug/diagnostics/logs/system/extensions/{extension-name}/view`
### Data
`{extension-name}` Replace for the Extension Assembly Name
### JSON Response Example
```
[
  "12/06/2024 01:10:45 0 ? ? Extension.Domain.MultiPlug.Ext.Hermes.EN.def"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Diagnostics`

## Diagnostics Extension List Logs
### Description
Returns the contents of the Multiplug Extension System Log
### URL
`GET` `multiplug/diagnostics/logs/extensions/{extension-name}/list`
### Data
`{extension-name}` Replace for the Extension Assembly Name
### JSON Response Example
```
[
  "Extension.Domain.MultiPlug.Ext.Hermes.log",
  "Global.log",
  "lan1.log"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Diagnostics`