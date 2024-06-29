[<<- Back to REST API Home](REST-API)
## Index
* [Environment](#environment)

## Environment
### Description
Returns the MultiPlug Environment values
### URL
`GET` `multiplug/environment`
### JSON Response Example
```
{
  "machineName": "DELL1",
  "onTime": "29/06/2024 15:06:34.072",
  "onGuid": "9d555cba-aac1-4408-9185-2ac43e62b61f",
  "version": "2.2.81.0",
  "systemState": 2,
  "safeMode": false,
  "location": "",
  "internetConnection": true,
  "osVersion": "Win32NT"
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Environment`