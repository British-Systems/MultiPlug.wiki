[<<- Back to REST API Home](REST-API)
## Index
* [List the API Permissions](#apis-list)
* [Users in Groups](#apis-users-and-groups)
* [Add a Group or User to API Permission](#apis-add)
* [Remove a Group or User a API Permission](#apis-remove)

## APIs List
### Description
List the API Permissions numbers and their associated friendly names for all possible user permissions.
### URL
`GET` `multiplug/users/acl/api/list`
### JSON Response Example
```
[
  {
    "permission": 0,
    "frendlyName": "Unrestricted"
  },
  {
    "permission": 1,
    "frendlyName": "List: Apps"
  },
  {
    "permission": 2,
    "frendlyName": "List: Settings Apps"
  },
  {
    "permission": 3,
    "frendlyName": "Environment"
  },
  {
    "permission": 4,
    "frendlyName": "Configuration"
  },
  {
    "permission": 5,
    "frendlyName": "Localisation"
  },
  {
    "permission": 6,
    "frendlyName": "License"
  },
  {
    "permission": 7,
    "frendlyName": "Sideload Software Updates"
  },
  {
    "permission": 8,
    "frendlyName": "System Status"
  },
  {
    "permission": 9,
    "frendlyName": "Update MultiPlug Core Software"
  },
  {
    "permission": 10,
    "frendlyName": "Extensions: List and Events"
  },
  {
    "permission": 11,
    "frendlyName": "Extensions: Enable or Disable"
  },
  {
    "permission": 12,
    "frendlyName": "Extensions: Load or UnLoad"
  },
  {
    "permission": 13,
    "frendlyName": "Extensions: Remove"
  },
  {
    "permission": 14,
    "frendlyName": "Extensions: List Permissions"
  },
  {
    "permission": 15,
    "frendlyName": "Extensions: Add or Remove Permissions"
  },
  {
    "permission": 16,
    "frendlyName": "Users: List"
  },
  {
    "permission": 17,
    "frendlyName": "Users: List Domains"
  },
  {
    "permission": 18,
    "frendlyName": "Users: List Groups"
  },
  {
    "permission": 19,
    "frendlyName": "Users: Edit Current User"
  },
  {
    "permission": 20,
    "frendlyName": "Users: Add, Edit or Delete All Users"
  },
  {
    "permission": 21,
    "frendlyName": "Users: Administrate Groups"
  },
  {
    "permission": 22,
    "frendlyName": "Users: Administrate Page URL Routes"
  },
  {
    "permission": 23,
    "frendlyName": "Users: Administrate REST API"
  },
  {
    "permission": 24,
    "frendlyName": "Users: List Authentication Providers"
  },
  {
    "permission": 25,
    "frendlyName": "Users: Administrate Authentication Providers"
  },
  {
    "permission": 26,
    "frendlyName": "Actions: Deploy"
  },
  {
    "permission": 27,
    "frendlyName": "Diagnostics: List or View Logs"
  },
  {
    "permission": 28,
    "frendlyName": "Housekeeping: List or View Files"
  },
  {
    "permission": 29,
    "frendlyName": "Housekeeping: Delete Files"
  }
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: Administrate REST API`

## APIs Users and Groups
### Description
Lists the Users and Groups in the API Permission collection
### URL
`GET` `multiplug/users/acl/api`
### JSON Response Example
```
[
    {
        "permission": 1,
        "friendlyName": "List: Apps",
        "users": [],
        "groups": []
    },
    {
        "permission": 2,
        "friendlyName": "Extensions: List and Events",
        "users": [],
        "groups": []
    },
    {
        "permission": 5,
        "friendlyName": "Update MultiPlug Core Software",
        "users": [],
        "groups": [
            "Administrators"
        ]
    }
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: Administrate REST API`

## APIs Add
### Description
* Adds a new API Permission.
* Adds a new user to an existing API Permission.
* Adds a new group to an existing API Permission.
### URL
`POST` `multiplug/users/acl/api/add`
### Data
* `Int` `permission`
* `String` `group` Optional
* `String` `user` Optional
### JSON Response Example
```
[
    {
        "permission": 1,
        "friendlyName": "List: Apps",
        "users": [],
        "groups": []
    },
    {
        "permission": 2,
        "friendlyName": "Extensions: List and Events",
        "users": [],
        "groups": []
    },
    {
        "permission": 5,
        "friendlyName": "Update MultiPlug Core Software",
        "users": [],
        "groups": [
            "Administrators"
        ]
    }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Administrate REST API`

## APIs Remove
### Description
* Removes a user from an existing API Permission.
* Removes a group from an existing API Permission.
* Removes a permission.
### URL
`POST` `multiplug/users/acl/api/remove`
### Data
* `Int` `permission`
* `String` `group` Optional
* `String` `user` Optional
### JSON Response Example
```
[
    {
        "name": "Administrators",
        "users": [
            "local\\david"
        ]
    },
    {
        "name": "Operators",
        "users": [
            "local\\fred"
        ]
    }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Administrate REST API`
