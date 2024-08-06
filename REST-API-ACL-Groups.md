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