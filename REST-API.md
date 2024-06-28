## Use case
Generally the REST API is called via a User Action but can also be called from a system to system action

## Permissions
Permissions are User level

## REST URLs
### [Extensions](REST-API-Extensions#extensions-enable)
* POST `multiplug/extensions/enable`
* POST `multiplug/extensions/disable`
* POST `multiplug/extensions/load`
* POST `multiplug/extensions/unload`
* POST `multiplug/extensions/remove`

### HTTPEndpoints
* GET `multiplug/httpendpoints/apps`
* GET `multiplug/httpendpoints/settings`

### Diagnostics
* GET `multiplug/diagnostics/logs/system/view`
* GET `multiplug/diagnostics/logs/system/list`
* GET `multiplug/diagnostics/logs/system/extensions/{extension}/view`
* GET `multiplug/diagnostics/logs/extensions/{extension}/view/{file}`
* GET `multiplug/diagnostics/logs/extensions/{extension}/list`

### configuration
* GET POST `multiplug/configuration/localisation`

### Users
* GET `multiplug/users`
* GET `multiplug/users/domains`
* POST `multiplug/users/add`
* POST `multiplug/users/edit`
* POST `multiplug/users/delete`
* GET `multiplug/users/acl/groups`
* POST `multiplug/users/acl/groups/add`
* POST `multiplug/users/acl/groups/remove`
* GET `multiplug/users/acl/routes`
* POST `multiplug/users/acl/routes/add`
* POST `multiplug/users/acl/routes/remove`
* GET `multiplug/users/acl/api`
* POST `multiplug/users/acl/api/add`
* POST `multiplug/users/acl/api/remove`
* GET `multiplug/users/acl/api/list`

### Authentication
* POST `multiplug/authentication`
* GET `multiplug/authentication/logout`
* GET `multiplug/authentication/providers`
* POST `multiplug/authentication/providers/add`
* POST `multiplug/authentication/providers/delete`
* POST `multiplug/authentication/providers/enable`

### Apps
* GET `multiplug/apps`

### Events
* GET `multiplug/events`

### SSDP
* GET `multiplug/ssdp/`

### Actions
* POST `multiplug/actions/deploy`

### Status
* GET `multiplug/status`

### Side Load
* POST `multiplug/sideload`

### Environment
* GET `multiplug/environment`

### Setup
* GET POST `multiplug/setup`
* POST `multiplug/setup/license`

### Permissions
* GET `multiplug/permissions`
* POST `multiplug/permissions/add`
* POST `multiplug/permissions/remove`

### Housekeeping
* GET `multiplug/housekeeping/files/extensions/{extension}/view/{file}`
* POST `multiplug/housekeeping/files/extensions/{extension}/delete/{file}`
* GET `multiplug/housekeeping/files/system/view/{file}`
* POST `multiplug/housekeeping/files/system/delete/{file}`

## Extensions
### URL
`POST` `multiplug/extensions/enable`
### Data
`String` `extension`
### JSON Response Example
```
[
 "code": 200,
 "message: "OK"
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions
* Enable or Disable Extensions
***
### URL
`POST` `multiplug/extensions/disable`
### Data
`String` `extension`
### JSON Response Example
```
[
 "code": 200,
 "message: "OK"
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions
* Enable or Disable Extensions
***




