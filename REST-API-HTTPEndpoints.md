[<<- Back to REST API Home](REST-API)
## Index
* [Apps](#httpendpoints-apps)
* [Settings](#httpendpoints-settings)

## HTTPEndpoints Apps
### Description
Lists all of the Apps
### URL
`GET` `multiplug/httpendpoints/apps`
### JSON Response Example
```
[
    {
        "guid": "57309f13-0069-4232-bedb-adfb3ad700ad",
        "href": "/apps/",
        "isHidden": false,
        "isPartial": true,
        "name": "Overview",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.demo/example-file-upload/",
        "isHidden": false,
        "isPartial": true,
        "name": "Example File Upload",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.demo/example-event-trace/",
        "isHidden": false,
        "isPartial": true,
        "name": "Example Event Trace",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.demo/example-full-screen/",
        "isHidden": false,
        "isPartial": false,
        "name": "Example Full Screen",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.demo/extensions-demonstration/",
        "isHidden": false,
        "isPartial": true,
        "name": "Extensions Demonstration",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.fileimporter/file-importer/",
        "isHidden": false,
        "isPartial": true,
        "name": "File Importer",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.hermes/ipc-hermes-9852-gateway/",
        "isHidden": false,
        "isPartial": false,
        "name": "IPC HERMES 9852 Gateway",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.projector/canvas/",
        "isHidden": false,
        "isPartial": false,
        "name": "Canvas",
        "type": 1
    },
    {
        "guid": null,
        "href": "/apps/multiplug.ext.smema/ipc-smema-9851-monitor/",
        "isHidden": false,
        "isPartial": false,
        "name": "IPC SMEMA 9851 Monitor",
        "type": 1
    }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `List: Apps`

## HTTPEndpoints Settings
### Description
Lists all of the Settings Apps
### URL
`GET` `multiplug/httpendpoints/settings`
### JSON Response Example
```
[
    {
        "guid": "50d282b1-6c45-4b2f-9f5b-ca886b44d278",
        "href": "/extensions/",
        "isHidden": false,
        "isPartial": true,
        "name": "Overview",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.ifttt/",
        "isHidden": false,
        "isPartial": true,
        "name": "If This Then That",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.brainboxes/",
        "isHidden": false,
        "isPartial": true,
        "name": "Brainboxes",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.hermes.config/",
        "isHidden": false,
        "isPartial": true,
        "name": "IPC HERMES 9852 Config",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.demo/",
        "isHidden": false,
        "isPartial": true,
        "name": "Demo",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.cfx/",
        "isHidden": false,
        "isPartial": true,
        "name": "IPC CFX 2591",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.fileio/",
        "isHidden": false,
        "isPartial": true,
        "name": "FileIO",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.fileimporter/",
        "isHidden": false,
        "isPartial": true,
        "name": "File Importer",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.hermes/",
        "isHidden": false,
        "isPartial": true,
        "name": "IPC HERMES 9852",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.network.sockets/",
        "isHidden": false,
        "isPartial": true,
        "name": "Network Sockets",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.network.ssdp/",
        "isHidden": false,
        "isPartial": true,
        "name": "Network SSDP Discovery",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.nuget/",
        "isHidden": false,
        "isPartial": true,
        "name": "Nuget Gallery",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.projector/",
        "isHidden": false,
        "isPartial": true,
        "name": "Projector",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.recipe.file/",
        "isHidden": false,
        "isPartial": true,
        "name": "Recipe via File",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.serialport/",
        "isHidden": false,
        "isPartial": true,
        "name": "Serial Port",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.smema/",
        "isHidden": false,
        "isPartial": true,
        "name": "IPC SMEMA 9851",
        "type": 2
    },
    {
        "guid": null,
        "href": "/extensions/multiplug.ext.transform/",
        "isHidden": false,
        "isPartial": true,
        "name": "Transformations",
        "type": 2
    }
]
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `List: Settings Apps`