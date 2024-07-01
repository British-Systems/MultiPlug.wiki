[<<- Back to REST API Home](REST-API)
## Index
* [List System files](#housekeeping-system-list)
* [View System file](#housekeeping-system-view)
* [Delete System file](#housekeeping-system-delete)
* [List Extension files](#housekeeping-extension-list)
* [View Extension file](#housekeeping-extension-view)
* [Delete Extension file](#housekeeping-extension-delete)

## Housekeeping System List
### Description
List the System file names. Orphan files are ones that aren't being used.
### URL
`GET` `/multiplug/housekeeping/files/system/list`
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
* `Housekeeping: List or View Files`

## Housekeeping System View
### Description
Returns the contents of a file
### URL
`GET` `multiplug/housekeeping/files/system/view/{file-name}`
### Data
`{file-name}` Replace for the file name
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
* `Housekeeping: List or View Files`

## Housekeeping System Delete
### Description
Deletes the file
### URL
`POST` `multiplug/housekeeping/files/system/view/{file-name}`
### Data
`{file-name}` Replace for the file name

### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Housekeeping: Delete Files`

## Housekeeping Extension List
### Description
List the Extension file names. Orphan files are ones that aren't being used.
### URL
`GET` `/multiplug/housekeeping/files/extensions/{extension-name}/list`
* `{extension-name}` Replace for the Extension Assembly name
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
* `Housekeeping: List or View Files`

## Housekeeping Extension View
### Description
Returns the contents of a file
### URL
`GET` `/multiplug/housekeeping/files/extensions/{extension-name}/view/{file-name}`
### Data
* `{extension-name}` Replace for the Extension Assembly name
* `{file-name}` Replace for the file name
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
* `Housekeeping: List or View Files`

## Housekeeping Extension Delete
### Description
Deletes the file
### URL
`POST` `multiplug/housekeeping/files/extensions/{extension-name}/delete/{file-name}`
### Data
* `{extension-name}` Replace for the Extension Assembly name
* `{file-name}` Replace for the file name
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest`
### User Permissions Required
* `Housekeeping: Delete Files`