[<<- Back to REST API Home](REST-API)
## Index
* [Users and Groups assigned to Routes](#routes-users-and-groups)
* [Add a new Route](#routes-add)
* [Delete a Route](#routes-remove)

## Routes Users and Groups
### Description
Lists the Users and Groups assigned to Routes
### URL
`GET` `multiplug/users/acl/routes`
### JSON Response Example
```
[
    {
        "route": "/apps/*",
        "users": [],
        "groups": [
            "Administrators",
            "Operators"
        ]
    },
    {
        "route": "/extensions/*",
        "users": [],
        "groups": [
            "Administrators"
        ]
    },
    {
        "route": "/settings/*",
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
* `Users: Administrate Page URL Routes`

## Routes Add
### Description
* Adds a new route.
* Adds a new user to an existing route.
* Adds a new group to an existing route.
### URL
`POST` `multiplug/users/acl/routes/add`
### Data
* `String` `route`
* `String` `user` Optional
* `String` `group` Optional
### JSON Response Example
```
[
    {
        "route": "/apps/*",
        "users": [],
        "groups": [
            "Administrators",
            "Operators"
        ]
    },
    {
        "route": "/extensions/*",
        "users": [],
        "groups": [
            "Administrators"
        ]
    }[
    {
        "route": "/apps/*",
        "users": [],
        "groups": [
            "Administrators",
            "Operators"
        ]
    },
    {
        "route": "/extensions/*",
        "users": [],
        "groups": [
            "Administrators"
        ]
    },
    {
        "route": "/newroute/",
        "users": [
            "local\\david"
        ],
        "groups": []
    }
]
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Administrate Page URL Routes`

## Routes Remove
### Description
* Deletes a route.
* Removes a user to an existing route.
* Removes a group to an existing route.
### URL
`POST` `multiplug/users/acl/route/remove`
### Data
* `String` `route`
* `String` `user` Optional
* `String` `group` Optional
### JSON Response Example
```
[
    {
        "route": "/apps/*",
        "users": [],
        "groups": [
            "Administrators",
            "Operators"
        ]
    },
    {
        "route": "/extensions/*",
        "users": [],
        "groups": [
            "Administrators"
        ]
    },
    {
        "route": "/settings/*",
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
* `Users: Administrate Page URL Routes`