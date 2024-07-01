[<<- Back to REST API Home](REST-API)
## Index
* [List Users](#users-list)
* [List User Domains](#users-domains-list)

## Users List
### Description
List the Users
### URL
`GET` `multiplug/users`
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