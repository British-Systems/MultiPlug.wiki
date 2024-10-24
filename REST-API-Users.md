[<<- Back to REST API Home](REST-API)
## Index
* [List Users](#users-list)
* [List User Domains](#users-domains-list)
* [Edit User](#users-edit)
* [Add User](#users-add)
* [Delete User](#users-delete)

## Users List
### Description
List the Users
### URL
`GET` `multiplug/users/list`
### JSON Response Example
```
[
  "local\\david",
  "superuser\\admin"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: List`

## Users Domains List
### Description
List the User Domains
### URL
`GET` `multiplug/users/domains`
### JSON Response Example
```
[
  "Local",
  "Machine",
  "SuperUser"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: List Domains`

## Users Edit
### Description
Edits the a User
### URL
`POST` `multiplug/users/edit`
### Data
* `String` `username` with domain eg `domain\username`
* `String` `password`
* `String` `passwordnew`
* `String` `usernamenew` Optional
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Edit Current User`
* `Users: Add, Edit or Delete All Users`

## Users Add
### Description
Adds a New User
### URL
`POST` `multiplug/users/add`
### Data
* `String` `username`
* `String` `password`
* `String` `domain`
### JSON Response Example
```
[
  "local\\david",
  "superuser\\admin"
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Add, Edit or Delete All Users`

## Users Delete
### Description
Deletes a User
### URL
`POST` `multiplug/users/delete`
### Data
* `String` `username` with domain eg `domain\username`
### JSON Response Example
```
[
  "local\\david",
  "superuser\\admin"
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Add, Edit or Delete All Users`