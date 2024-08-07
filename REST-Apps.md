[<<- Back to REST API Home](REST-API)
## Index
* [List Apps](#list-apps)

## Authentication Providers
### Description
Lists all the Apps of each MultiPlug Extension.
### URL
`GET` `multiplug/apps`
### JSON Response Example
```
{
  "extensions": [
    {
      "name": "demo",
      "apps": [
        "Example File Upload",
        "Example Event Trace",
        "Example Full Screen",
        "Extensions Demonstration"
      ]
    },
    {
      "name": "file-importer",
      "apps": [
        "File Importer"
      ]
    },
    {
      "name": "mplib",
      "apps": [
        "Event Picker"
      ]
    }
  ]
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `List: Apps`