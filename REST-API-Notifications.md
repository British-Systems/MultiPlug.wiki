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
{
    "count": 2
}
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
* `number` `count` The maximum number of notifications to return
* `number` `page` The division of all the notifications for Pagination. Minimum value should be 1
### JSON Response Example
```
{
    "notifications": [
        {
            "id": "f33066c1-30b7-4900-bacc-a1d1f2155e0f",
            "source": "MultiPlug.Ext.Demo",
            "type": "Warning",
            "assignedTo": null,
            "time": "2025-03-19T13:25:48+00:00",
            "message": "The Disk space is running low",
            "href": "",
            "sourceMuted": false,
            "typeMuted": false
        },
        {
            "id": "5e1cb6fb-c98e-4fc8-8852-a79c09850dcf",
            "source": "MultiPlug.Ext.Demo",
            "type": "Advisory",
            "assignedTo": null,
            "time": "2025-03-19T13:24:22+00:00",
            "message": "Verbose logging is enabled. To prevent a performance reduction it is recommended to disable Verbose logging.",
            "href": "",
            "sourceMuted": false,
            "typeMuted": false
        }
    ]
}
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