[<<- Back to REST API Home](REST-API)
## Index
* [List Groups](#groups-list)
* [Add Group](#groups-add)
* [Remove Group](#groups-remove)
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
Adds a new group, and optionally added a user to it.
### URL
`POST` `multiplug/users/acl/groups/add`
### Data
* `String` `group`
* `String` `user` Optional
### JSON Response Example
```
{
    "groups": [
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
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Administrate Groups`