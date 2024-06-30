[<<- Back to REST API Home](REST-API)
## Index
* [List System Logs](#diagnostics-system-list)
* [View System Log](#diagnostics-system-view)
* [View Extension System Log](#diagnostics-extension-system-view)
* [List Extension Logs](#diagnostics-extension-list-logs)
* [View Extension Log](#diagnostics-extension-view-log)

## Diagnostics System List
### Description
List the System logs names
### URL
`GET` `/multiplug/diagnostics/logs/system/list`
### JSON Response Example
```
[
  "MultiPlug.Core-27062024.log",
  "MultiPlug.Core-28062024.log",
  "MultiPlug.Core-29062024.log",
  "MultiPlug.Core-30062024.log",
  "MultiPlug.Core.EN.def"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Diagnostics`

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
List the Extension defined log names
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
* `400` `Bad Request`
### User Permissions Required
* `Diagnostics`

## Diagnostics Extension View Log
### Description
Returns the contents of the Extension defined log
### URL
* `GET` `multiplug/diagnostics/logs/extensions/{extension-name}/view/{file-name}`
* `GET` `multiplug/diagnostics/logs/extensions/{extension-name}/view/{index-of-listed-log}`
### Data
* `{extension-name}` Replace for the Extension Assembly Name
* `{file-name}` Replace for the Extension Assembly Name
* `{index-of-listed-log}` Replace for a index value eg 0,1 or 2.., of the listed log files ([See Above](#Diagnostics-extension-list-logs))
### JSON Response Example
```
[
  "17/10/2021 11:32:18 0 ? ? MultiPlug.Ext.Hermes.EN.def",
  "11/06/2024 18:14:17 32 INFO XMLDeserialiser XML Deserialiser Disconnected",
  "11/06/2024 18:15:17 31 INFO XMLDeserialiser XML Deserialiser Connected",
  "12/06/2024 00:28:25 117 INFO Supervisory Status Alarm",
  "12/06/2024 00:29:36 115 INFO Supervisory Status Good",
  "12/06/2024 00:32:47 117 INFO Supervisory Status Alarm",
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Diagnostics`