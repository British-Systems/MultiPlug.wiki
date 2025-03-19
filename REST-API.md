## Use case
Generally the REST API is called via a User Action but can also be called from a system to system action

## Permissions
Permissions are User level
* `Unrestricted`
* `List: Apps`
* `List: Settings Apps`
* `Configuration`
* `Localisation`
* `Sideload Software Updates`
* `System Status`
* `Update MultiPlug Core Software`
* `Extensions: List and Events`
* `Extensions: Enable or Disable`
* `Extensions: Load or UnLoad`
* `Extensions: Remove`
* `Extensions: List Permissions`
* `Extensions: Add or Remove Permissions`
* `Users: List`
* `Users: List Domains`
* `Users: Edit Current User`
* `Users: Add, Edit or Delete All Users`
* `Users: Administrate Groups`
* `Users: Administrate Page URL Routes`
* `Users: Administrate REST API`
* `Users: List Authentication Providers`
* `Users: Administrate Authentication Providers`
* `Actions: Deploy`
* `Diagnostics: List or View Logs`
* `Housekeeping: List or View Files`
* `Housekeeping: Delete Files`
* `Notifications: View`
* `Notifications: Edit`

## REST URLs

### [Environment](REST-API-Environment)
* `GET` `multiplug/environment`

### [Configuration](REST-API-Configuration)
* `GET` `multiplug/configuration`
* `GET` `POST` `multiplug/configuration/localisation`
* `GET` `POST` `multiplug/configuration/extensions`
* `GET` `POST` `multiplug/configuration/assetscache`
* `GET` `POST` `multiplug/configuration/timeouts`

### [Extensions](REST-API-Extensions)
* `GET` `multiplug/extensions`
* `POST` `multiplug/extensions/enable`
* `POST` `multiplug/extensions/disable`
* `POST` `multiplug/extensions/load`
* `POST` `multiplug/extensions/unload`
* `POST` `multiplug/extensions/remove`

### [HTTPEndpoints](REST-API-HTTPEndpoints)
* `GET` `multiplug/httpendpoints/apps`
* `GET` `multiplug/httpendpoints/settings`

### [Diagnostics](REST-API-Diagnostics)
* `GET` `multiplug/diagnostics/logs/system/list`
* `GET` `multiplug/diagnostics/logs/system/view`
* `GET` `multiplug/diagnostics/logs/system/extensions/{extension}/view`
* `GET` `multiplug/diagnostics/logs/extensions/{extension}/list`
* `GET` `multiplug/diagnostics/logs/extensions/{extension}/view/{file}`

### [Users](REST-API-Users)
* `GET` `multiplug/users/list`
* `GET` `multiplug/users/domains`
* `POST` `multiplug/users/add`
* `POST` `multiplug/users/edit`
* `POST` `multiplug/users/delete`
* `POST` `multiplug/users/tokens/add`
* `POST` `multiplug/users/tokens/delete`

### Users Access Control List

#### [Groups](REST-API-ACL-Groups)
* `GET` `multiplug/users/acl/groups/list`
* `GET` `multiplug/users/acl/groups`
* `POST` `multiplug/users/acl/groups/add`
* `POST` `multiplug/users/acl/groups/remove`

#### [Page URL Routes](REST-API-ACL-Routes)
* `GET` `multiplug/users/acl/routes`
* `POST` `multiplug/users/acl/routes/add`
* `POST` `multiplug/users/acl/routes/remove`

#### [MultiPlug API](REST-API-ACL-MultiPlug-API)
* `GET` `multiplug/users/acl/api/list`
* `GET` `multiplug/users/acl/api`
* `POST` `multiplug/users/acl/api/add`
* `POST` `multiplug/users/acl/api/remove`

### [Authentication](REST-Authentication)
* `POST` `multiplug/authentication`
* `GET` `multiplug/authentication/logout`
* `GET` `multiplug/authentication/providers`
* `GET` `multiplug/authentication/providers/list`
* `POST` `multiplug/authentication/providers/add`
* `POST` `multiplug/authentication/providers/delete`
* `POST` `multiplug/authentication/providers/enable`

### [Apps](REST-Apps)
* `GET` `multiplug/apps`

### [Events](REST-Events)
* `GET` `multiplug/events`

### [SSDP](REST-SSDP)
* `GET` `multiplug/ssdp/`

### [Actions](REST-Actions)
* `POST` `multiplug/actions/deploy`

### [Status](REST-Status)
* `GET` `multiplug/status`
* `POST` `multiplug/status/update`

### [Sideload](REST-Sideload)
* `POST` `multiplug/sideload`

### [Setup](REST-Setup)
* `POST` `multiplug/setup`
* `POST` `multiplug/setup/license`

### [Extension Permissions](REST-API-Extension-Permissions)
* `GET` `multiplug/permissions/list`
* `GET` `multiplug/permissions`
* `POST` `multiplug/permissions/add`
* `POST` `multiplug/permissions/remove`

### [Housekeeping](REST-API-Housekeeping)
* `GET` `multiplug/housekeeping/files/system/list`
* `GET` `multiplug/housekeeping/files/system/view/{file}`
* `POST` `multiplug/housekeeping/files/system/delete/{file}`
* `GET` `multiplug/housekeeping/files/extensions/{extension}/list`
* `GET` `multiplug/housekeeping/files/extensions/{extension}/view/{file}`
* `POST` `multiplug/housekeeping/files/extensions/{extension}/delete/{file}`

### [Notifications](REST-API-Notifications)
* `GET` `multiplug/notifications/count`
* `GET` `multiplug/notifications/list`
* `POST` `multiplug/notifications/delete`
* `POST` `multiplug/notifications/mute`
* `POST` `multiplug/notifications/unmute`
* `POST` `multiplug/notifications/muted`
* `GET` `multiplug/notifications/list`