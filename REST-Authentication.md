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
  {
    "assembly": "MultiPlug.Auth.Local",
    "version": "",
    "enabled": true
  },
  {
    "assembly": "MultiPlug.Auth.Machine",
    "version": "",
    "enabled": true
  },
  {
    "assembly": "MultiPlug.Auth.Bearer",
    "version": "",
    "enabled": true
  }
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
  "MultiPlug.Auth.Local",
  "MultiPlug.Auth.Machine",
  "MultiPlug.Auth.Bearer"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Users: List Authentication Providers`

## Authentication Add Provider
### Description
Add a Authentication Provider
### URL
`POST` `multiplug/authentication/providers/add`
### Data
* `String` `assembly`
* `Bool` `enable` Optional
* `Bool` `version` Optional
### JSON Response Example
```
[
  {
    "assembly": "MultiPlug.Auth.Local",
    "version": "",
    "enabled": true
  },
  {
    "assembly": "MultiPlug.Auth.Machine",
    "version": "",
    "enabled": true
  },
  {
    "assembly": "MultiPlug.Auth.Bearer",
    "version": "",
    "enabled": true
  }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Users: Administrate Authentication Providers`

## Authentication Delete Provider
### Description
Deletes a Authentication Provider
### URL
`POST` `multiplug/authentication/providers/delete`
### Data
* `String` `assembly`
### JSON Response Example
```
[
  {
    "assembly": "MultiPlug.Auth.Local",
    "version": "",
    "enabled": true
  },
  {
    "assembly": "MultiPlug.Auth.Machine",
    "version": "",
    "enabled": true
  }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Users: Administrate Authentication Providers`

## Authentication Enable Provider
### Description
Enables or disables a Authentication Provider
### URL
`POST` `multiplug/authentication/providers/enable`
### Data
* `String` `assembly`
* `Bool` `enable`
### JSON Response Example
```
[
  {
    "assembly": "MultiPlug.Auth.Local",
    "version": "",
    "enabled": true
  },
  {
    "assembly": "MultiPlug.Auth.Machine",
    "version": "",
    "enabled": true
  },
  {
    "assembly": "MultiPlug.Auth.Bearer",
    "version": "",
    "enabled": true
  }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Users: Administrate Authentication Providers`