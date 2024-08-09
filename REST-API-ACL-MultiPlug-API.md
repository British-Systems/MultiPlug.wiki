[<<- Back to REST API Home](REST-API)
## Index
* [List the API Permissions](#apis-list)
* [Users in Groups](#apis-users-and-groups)
* [Add a Group or User to API Permission](#apis-add)
* [Remove a Group or User a API Permission](#apis-remove)

## APIs List
### Description
List the API Permissions and their codes
### URL
`GET` `multiplug/users/acl/api/list`
### JSON Response Example
```
[
    {
        "code": 0,
        "frendlyName": "Unrestricted"
    },
    {
        "code": 1,
        "frendlyName": "List: Apps"
    },
    {
        "code": 6,
        "frendlyName": "List: Settings Apps"
    },
    {
        "code": 12,
        "frendlyName": "Environment"
    },
    {
        "code": 10,
        "frendlyName": "Configuration"
    },
    {
        "code": 11,
        "frendlyName": "Localisation"
    },
    {
        "code": 29,
        "frendlyName": "License"
    },
    {
        "code": 3,
        "frendlyName": "Sideload Software Updates"
    },
    {
        "code": 4,
        "frendlyName": "System Status"
    },
    {
        "code": 5,
        "frendlyName": "Update MultiPlug Core Software"
    },
    {
        "code": 2,
        "frendlyName": "Extensions: List and Events"
    },
    {
        "code": 7,
        "frendlyName": "Extensions: Enable or Disable"
    },
    {
        "code": 8,
        "frendlyName": "Extensions: Load or UnLoad"
    },
    {
        "code": 9,
        "frendlyName": "Extensions: Remove"
    },
    {
        "code": 16,
        "frendlyName": "Extensions: List Permissions"
    },
    {
        "code": 17,
        "frendlyName": "Extensions: Add or Remove Permissions"
    },
    {
        "code": 18,
        "frendlyName": "Users: List"
    },
    {
        "code": 19,
        "frendlyName": "Users: List Domains"
    },
    {
        "code": 25,
        "frendlyName": "Users: List Groups"
    },
    {
        "code": 21,
        "frendlyName": "Users: Edit Current User"
    },
    {
        "code": 20,
        "frendlyName": "Users: Add, Edit or Delete All Users"
    },
    {
        "code": 22,
        "frendlyName": "Users: Administrate Groups"
    },
    {
        "code": 23,
        "frendlyName": "Users: Administrate Page URL Routes"
    },
    {
        "code": 24,
        "frendlyName": "Users: Administrate REST API"
    },
    {
        "code": 27,
        "frendlyName": "Users: List Authentication Providers"
    },
    {
        "code": 26,
        "frendlyName": "Users: Administrate Authentication Providers"
    },
    {
        "code": 28,
        "frendlyName": "Actions: Deploy"
    },
    {
        "code": 13,
        "frendlyName": "Diagnostics: List or View Logs"
    },
    {
        "code": 14,
        "frendlyName": "Housekeeping: List or View Files"
    },
    {
        "code": 15,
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
