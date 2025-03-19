[<<- Back to REST API Home](REST-API)
## Index
* [Number of Notifications](#notifications-count)
* [List Notifications](#notifications-list)
* [Delete Notification](#notification-delete)
* [Mute Notification](#notification-mute)
* [Unmute Notification](#notification-unmute)
* [Muted Notifications](#notifications-muted)

## Notifications Count
### Description
Returns the number of Notifications
### URL
`GET` `multiplug/notifications/count`
### JSON Response Example
```
[
  {
    "fullName": "MultiPlug.Core-27062024.log",
    "orphan": true
  },
  {
    "fullName": "MultiPlug.Core-28062024.log",
    "orphan": true
  },
  {
    "fullName": "MultiPlug.Core-29062024.log",
    "orphan": true
  },
  {
    "fullName": "MultiPlug.Core.EN.def",
    "orphan": true
  }
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Notifications: View`

## Notifications List
### Description
Returns a list of Notifications
### URL
`GET` `multiplug/notifications/list`
### Data
`{file}` Replace for the file name
### JSON Response Example
```
[
  "400\t27062024152754",
  "429\t27062024152754\t1.0.6.0",
  "442\t27062024152754\t1.0.0.0",
  "403\t27062024152754\t1.0.71.0",
  "405\t27062024152754\t2.2.81.0",
  "444\t27062024152754\t1.0.7.0",
  "440\t27062024152754\t1.0.7.0",
  "407\t27062024152754\t1.0.8.0",
  "409\t27062024152754\t1.0.7.0",
  "415\t27062024152754\t1.0.5.0"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Notifications: View`

## Notification Delete
### Description
Deletes the file
### URL
`POST` `multiplug/notifications/delete`
### Data
`{file}` Replace for the file name

### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Notifications: Edit`

## Notification Mute
### Description
Mutes a Notification by ID
### URL
`POST` `multiplug/notifications/mute`
* `{extension}` Replace for the Extension Assembly name
### JSON Response Example
```
[
  {
    "fullName": "Extension.Domain.MultiPlug.Ext.Hermes.EN.def",
    "orphan": true
  },
  {
    "fullName": "Extension.Domain.MultiPlug.Ext.Hermes.log",
    "orphan": true
  },
  {
    "fullName": "Global.log",
    "orphan": false
  },
  {
    "fullName": "lan1.log",
    "orphan": false
  },
  {
    "fullName": "MultiPlug.Ext.Hermes.EN.def",
    "orphan": true
  }
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Notifications: Edit`

## Notification Unmute
### Description
Unmutes a Notification by ID
### URL
`POST` `multiplug/notifications/unmute`
### Data
* `{extension}` Replace for the Extension Assembly name
* `{file}` Replace for the file name
### JSON Response Example
```
[
  "0\t17102021113218\tMultiPlug.Ext.Hermes.EN.def",
  "23,28062021142102",
  "23,28062021143930",
  "23,28062021152938",
  "23,28062021153316",
  "23,28062021154125",
  "23,28062021161923",
  "23\t25042022205439",
  "23\t25042022205710"
]
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Notifications: Edit`

## Notifications Muted
### Description
Returns a list of Muted a Notifications
### URL
`POST` `multiplug/notifications/muted`
### Data
* `{extension}` Replace for the Extension Assembly name
* `{file}` Replace for the file name
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Notifications: View`