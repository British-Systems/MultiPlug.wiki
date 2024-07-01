[<<- Back to REST API Home](REST-API)
## Index
* [List Users](#users-list)
* [List User Domains](#users-domains-list)
* [Edit Current User](#users-edit)
* [Add User](#users-add)
* [Delete User](#users-delete)
* [Edit Another User](#users-edit-another-user)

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
Edits the Current User
### URL
`POST` `multiplug/users/edit`
### Data
* `String` `passwordcurrent`
* `String` `passwordnew`
* `String` `usernamenew` Optional
### JSON Response Example
```
[
TODO
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Edit Current User`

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
### User Permissions Required
* `Users: Add, Edit or Delete All Users`

## Users Delete
### Description
Deletes a User
### URL
`POST` `multiplug/users/delete`
### Data
* `String` `username`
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

## Users Edit Another User
### Description
Edits another User, not the Current. For Super Users and Administrators
### URL
`POST` `multiplug/users/edit`
### Data
* `String` `username`
* `String` `passwordcurrent`
* `String` `passwordnew`
* `String` `usernamenew` Optional
### JSON Response Example
```
[
 TODO
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Users: Add, Edit or Delete All Users`