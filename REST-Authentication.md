[<<- Back to REST API Home](REST-API)
## Index
* [Authentication](#authentication-authentication)
* [Logout](#authentication-logout)
* [Providers](#authentication-providers)
* [List Providers](#authentication-list-providers)
* [Add Provider](#authentication-add-provider)
* [Delete Provider](#authentication-delete-provider)
* [Enable Provider](#authentication-enable-provider)

## Authentication
### Description
Logs a User into the system via forms
### URL
`POST` `multiplug/authentication`
### Data
From Body
* `String` `username`
* `String` `password`
* `String` `domain`
* `String` `action` Optional `logout`
### HTTP Response Codes
* `302` `Redirect`
### User Permissions Required
* None

## Authentication Logout
### Description
Logs a User out of the system 
### URL
`GET` `multiplug/authentication/logout`
### HTTP Response Codes
* `302` `Redirect`
### User Permissions Required
* None

## Authentication Providers
### Description
List of Authentication Providers
### URL
`GET` `multiplug/authentication/providers`
### JSON Response Example
```
[
TODO
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: Administrate Authentication Providers`

## Authentication List Providers
### Description
List of Authentication Providers
### URL
`GET` `multiplug/authentication/providers/list`
### JSON Response Example
```
[
TODO
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: List Authentication Providers`