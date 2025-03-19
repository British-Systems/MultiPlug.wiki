[<<- Back to REST API Home](REST-API)
## Index
* [Configuration](#configuration)
* [Localisation](#localisation)
* [Set Localisation](#set-localisation)
* [Assets Cache](#assets-cache)
* [Set Assets Cache](#set-assets-cache)
* [Extensions](#extensions)
* [Set Extensions](#set-extensions)
* [Timeouts](#timeouts)
* [Set Timeouts](#set-timeouts)

## Configuration
### Description
The MultiPlug Configuration
### URL
`GET` `multiplug/configuration`
### JSON Response Example
```
{
  "logging": 0,
  "hostBindings": [
    "http://localhost",
    "http://multiplug.local"
  ],
  "hostIpsAtRuntime": [
    "192.168.1.2",
    "192.168.190.1",
    "192.168.230.1"
  ],
  "hostByIP": true,
  "hostByIPPort": 80,
  "hostByIpSecure": false,
  "dashboardDefault": "App Name",
  "inEvaluation": false,
  "license": {
    "licensee": "Joe Bloggs",
    "serialNumber": "AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE",
    "expiry": "None",
    "version": "2.*.*"
  },
  "assetsCacheDefault": "01:00:00",
  "theme": "",
  "localisation": {
    "country": "GB",
    "language": "EN"
  }
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Configuration`

## Localisation
### Description
Returns the MultiPlug localisation configuration
### URL
`GET` `multiplug/configuration/localisation`
### JSON Response Example
```
{
  "country": "GB",
  "language": "EN"
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Localisation`

## Set Localisation
### Description
Sets the MultiPlug localisation configuration
### URL
`POST` `multiplug/configuration/localisation`
### Data
* `String` `country`
* `String` `language`
### JSON Response Example
```
{
  "country": "GB",
  "language": "EN"
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `Bad Request`
### User Permissions Required
* `Localisation`

## Assets Cache
### Description
Gets the current duration the Http Assets can be cached by a web browser 
### URL
`GET` `multiplug/configuration/assetscache`
### JSON Response Example
```
{
    "days": 0,
    "hours": 1,
    "minutes": 0,
    "seconds": 0
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Configuration`

## Extensions
### Description
Gets what action is taken on Extension handling
### URL
`GET` `/multiplug/configuration/extensions`
### JSON Response Example
```
{
    "extensionsEnabledWhenInstalled": true,
    "extensionsDisabledAfterUnhandledException": true,
    "extensionsActionOnUnhandledException": "RestartDevice",
    "extensionsActionsOnUnhandledException": [
        "RestartDevice",
        "RestartService",
        "ShutdownDevice"
    ]
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Configuration`

## Timeouts
### Description
Gets the timeouts for the different actions applied to Extensions
### URL
`GET` `/multiplug/configuration/timeouts`
### JSON Response Example
```
{
    "initialise": 5,
    "load": 5,
    "pause": 5,
    "recipe": 5,
    "save": 5,
    "shutdown": 5,
    "start": 5,
    "unload": 5,
    "isolation": false,
    "razorCompileTime": 1
}
```
### HTTP Response Codes
* `200` `OK`
### User Permissions Required
* `Configuration`