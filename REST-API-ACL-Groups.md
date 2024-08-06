[<<- Back to REST API Home](REST-API)
## Index
* [List Groups](#groups-list)
* [Add a Group or User to Group](#groups-add)
* [Remove a Group or User from Group](#groups-remove)
* [Users in Groups](#groups-users)

## Groups List
### Description
List the Groups
### URL
`GET` `multiplug/users/acl/groups/list`
### JSON Response Example
```
[
    "Administrators",
    "Operators"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: Administrate Groups`

## Groups Add
### Description
* Adds a new group.
* Adds a new user to an existing group.
### URL
`POST` `multiplug/users/acl/groups/add`
### Data
* `String` `group`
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
    },
    {
        "name": "newgroup",
        "users": []
    }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Administrate Groups`

## Groups Remove
### Description
* Removes a user from an existing group.
* Removes a group.
### URL
`POST` `multiplug/users/acl/groups/remove`
### Data
* `String` `group`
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
* `Users: Administrate Groups`

## Groups Users
### Description
Lists the Users in the Groups
### URL
`GET` `multiplug/users/acl/groups/list`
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
### User Permissions Required
* `Users: Administrate Groups`