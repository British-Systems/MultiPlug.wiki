[<<- Back to REST API Home](REST-API)
## Index
* [List Events](#list-events)

## List Events
### Description
Lists all the Events of each MultiPlug Extension.
### URL
`GET` `multiplug/events`
### JSON Response Example
```
{
  "extensions": [
    {
      "name": "Projector",
      "events": [
        "534f1bfe-93cc-4d4e-b389-2b76a287a889"
      ]
    },
    {
      "name": "Serial Port",
      "events": [
        "Log-864927fe-20cd-4ddd-958f-972f54199af3",
        "SerialPortRead-47d673b"
      ]
    }
  ]
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Extensions: List and Events`