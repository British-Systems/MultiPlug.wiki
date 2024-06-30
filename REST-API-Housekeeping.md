[<<- Back to REST API Home](REST-API)
## Index
* [List System files](#housekeeping-system-list)
* [View System file](#housekeeping-system-view)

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
* `Diagnostics`

## Housekeeping System View
### Description
ddfg
### URL
`GET` `multiplug/housekeeping/files/system/view/{file}`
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
* `Diagnostics`