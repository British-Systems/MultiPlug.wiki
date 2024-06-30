[<<- Back to REST API Home](REST-API)
## Index
* [List](#diagnostics-system-view)
* [Enable](#extensions-enable)
* [Disable](#extensions-disable)
* [Load](#extensions-load)
* [Unload](#extensions-unload)
* [Remove](#extensions-remove)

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