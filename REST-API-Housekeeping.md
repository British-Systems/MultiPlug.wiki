[<<- Back to REST API Home](REST-API)
## Index
* [List System files](#housekeeping-system-list)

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