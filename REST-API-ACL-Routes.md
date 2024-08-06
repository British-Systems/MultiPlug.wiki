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