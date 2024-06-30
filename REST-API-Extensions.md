[<<- Back to REST API Home](REST-API)
## Index
* [List](#extensions-list)
* [Enable](#extensions-enable)
* [Disable](#extensions-disable)
* [Load](#extensions-load)
* [Unload](#extensions-unload)
* [Remove](#extensions-remove)

## Extensions List
### Description
Gets a List of the Extensions and their Events
### URL
`GET` `multiplug/extensions`
### JSON Response Example
```
[
  {
    "meta": {
      "assembly": "MultiPlug.Ext.FileIO",
      "company": "British Systems",
      "copyright": "MultiPlug Community 2023",
      "description": "Read and Write to Files",
      "fileVersion": "1.0.14.0",
      "guid": "0a92ca6f-f4fb-480d-ad93-2ea2af36db00",
      "name": "FileIO",
      "title": "MultiPlug File IO Extension",
      "version": ""
    },
    "events": [
      {
        "description": "",
        "guid": "db7921a6-6c86-4610-8133-51dc40dc9dd3",
        "id": "SMEMAFile",
        "group": "File Reader",
        "subjects": [
          "update"
        ]
      },
      {
        "description": "",
        "guid": "51201aa7-d364-4eb5-90e9-0aae8721ee9b",
        "id": "097a2bed-87ea-4112-9c65-690c4c430921",
        "group": "File Reader",
        "subjects": [
          "update"
        ]
      }
    ],
    "httpEndpoints": [ { } ]
  },
  {
    "meta": {
      "assembly": "MultiPlug.Ext.IFTTT",
      "company": "MultiPlug Community",
      "copyright": "MultiPlug Community",
      "description": "Collection of useful IFTTT-like components",
      "fileVersion": "1.0.19.0",
      "guid": "eb49a72a-1164-4c08-8855-2d54fdf27a56",
      "name": "If This Then That",
      "title": "MultiPlug.Ext.IFTTT",
      "version": ""
    },
    "events": [
      {
        "description": "Timer",
        "guid": "0aff36ab-a4a1-43e2-b844-5438c13c8abe",
        "id": "State1",
        "group": "Timer",
        "subjects": [
          "value",
          "interval",
          "time"
        ]
      },
      {
        "description": "Timer",
        "guid": "a91466e1-f2ad-4905-8f4f-23b173901dac",
        "id": "State2",
        "group": "Timer",
        "subjects": [
          "value",
          "interval",
          "time"
        ]
      }
    ],
    "httpEndpoints": [ { } ]
  },
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Extensions: Enable or Disable`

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
    "assemblyName": "MultiPlug.Ext.MPLib",
    "assemblyVersion": "1.0.9.0",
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
    "assemblyName": "MultiPlug.Ext.MPLib",
    "assemblyVersion": "1.0.9.0",
    "friendlyName": "",
    "enabled": false,
    "loaded": false,
    "status": "Unloaded. Pending Deletion"
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Extensions: Remove`
