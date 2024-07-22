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
`POST` `multiplug/authentication/logout`
### HTTP Response Codes
* `302` `Redirect`
### User Permissions Required
* None