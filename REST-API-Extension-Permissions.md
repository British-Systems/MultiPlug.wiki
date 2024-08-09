[<<- Back to REST API Home](REST-API)
## Index
* [List Extension Permissions Options](#extension-permissions-list)
* [Extension Permissions](#extension-permissions)
* [Add Extension Permissions](#extension-permissions-add)
* [Remove Extension Permissions](#extension-permissions-remove)

## Extension Permissions List
### Description
List the Permissions
### URL
`GET` `multiplug/permissions/list`
### JSON Response Example
```
[
  {
    "permission": "Shutdown",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "Restart",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "InstallExtensions",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "SaveRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "LoadRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  }
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Extensions: List Permissions`

## Extension Permissions
### Description
List the Permissions and the Extensions assigned to them
### URL
`GET` `multiplug/permissions`
### JSON Response Example
```
[
  {
    "permission": "Shutdown",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "Restart",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "InstallExtensions",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "SaveRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "LoadRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  }
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Extensions: List Permissions`

## Extension Permissions Add
### Description
Adds a Extension to a Permission
### URL
`POST` `multiplug/permissions/add`
### Data
* `String` `id` The Permission
* `String` `extension` The Extension Assembly Name

### JSON Response Example
```
[
  {
    "permission": "Shutdown",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "Restart",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "InstallExtensions",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "SaveRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "LoadRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Extensions: Add or Remove Permissions`

## Extension Permissions Remove
### Description
Removes a Extension to a Permission
### URL
`POST` `multiplug/permissions/remove`
### Data
* `String` `id` The Permission
* `String` `extension` The Extension Assembly Name

### JSON Response Example
```
[
  {
    "permission": "Shutdown",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "Restart",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "InstallExtensions",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "SaveRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  },
  {
    "permission": "LoadRecipes",
    "extensions": [
      {
        "assembly": "MultiPlug.Ext.Recipe.File",
        "version": ""
      }
    ],
    "users": []
  }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Extensions: Add or Remove Permissions`