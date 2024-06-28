[<<- Back to REST API Home](REST-API)
## Index
* [Enable](#extensions-enable)
* [Disable](#extensions-disable)
* [Load](#extensions-load)
* [Unload](#extensions-unload)
* [Remove](#extensions-remove)

## Extensions Enable
### Description
Enables an Extension
### URL
`POST` `multiplug/extensions/enable`
### Data
`String` `extension`
### JSON Response Example
```
{
    "assemblyName": "MultiPlug.Ext.MPLib",
    "assemblyVersion": "1.0.9.0",
    "friendlyName": "MPLib",
    "enabled": true,
    "loaded": true,
    "status": "Started"
}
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
{
    "assemblyName": "MultiPlug.Ext.MPLib",
    "assemblyVersion": "1.0.9.0",
    "friendlyName": "MPLib",
    "enabled": false,
    "loaded": true,
    "status": "Started"
}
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
{
    "assemblyName": "MultiPlug.Ext.Network.HTTP",
    "assemblyVersion": "1.0.10.0",
    "friendlyName": "Network HTTP",
    "enabled": true,
    "loaded": true,
    "status": "Loaded"
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Load or Unload`

## Extensions Unload
### Description
Unloads an Extension
### URL
`POST` `multiplug/extensions/unload`
### Data
`String` `extension`
### JSON Response Example
```
{
    "assemblyName": "MultiPlug.Ext.Network.HTTP",
    "assemblyVersion": "1.0.10.0",
    "friendlyName": "",
    "enabled": true,
    "loaded": false,
    "status": "Unloaded"
}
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
{
    "assemblyName": "MultiPlug.Ext.Network.HTTP",
    "assemblyVersion": "1.0.10.0",
    "friendlyName": "",
    "enabled": true,
    "loaded": false,
    "status": "Unloaded"
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Remove`
