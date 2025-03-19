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
* `Number` `count` The maximum number of notifications to return
* `Number` `page` The division of all the notifications for Pagination. Minimum value should be 1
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
            "message": "Verbose logging is enabled.",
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
Deletes a Notification
### URL
`POST` `multiplug/notifications/delete`
### Data
`String` `Id` The ID of the Notification
### JSON Response Example
```
{
    "count": 2
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Notifications: Edit`

## Notification Mute
### Description
Mutes Notifications by Source or, Source and Type
### URL
`POST` `multiplug/notifications/mute`
### Data
* `String` `source` The Source, normally being a Extension name as MultiPlug.Ext.Example
* `String` `type` Optional. The Notification type, which is Source defined.
### JSON Response Example
```
{
    "muted": [
        {
            "source": "multiplug.ext.demo",
            "type": "advisory"
        }
    ]
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Notifications: Edit`

## Notification Unmute
### Description
Unmutes Notifications by Source or, Source and Type
### URL
`POST` `multiplug/notifications/unmute`
### Data
* `String` `source` The Source, normally being a Extension name as MultiPlug.Ext.Example
* `String` `type` Optional. The Notification type, which is Source defined.
### JSON Response Example
```
{
    "muted": [
        {
            "source": "multiplug.ext.demo",
            "type": "advisory"
        }
    ]
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Notifications: Edit`

## Notifications Muted
### Description
Returns a list of Muted a Notifications
### URL
`POST` `multiplug/notifications/muted`
### JSON Response Example
```
{
    "muted": [
        {
            "source": "multiplug.ext.demo",
            "type": "advisory"
        }
    ]
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Notifications: View`