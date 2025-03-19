[<<- Back to REST API Home](REST-API)
## Index
* [Get Configuration](#configuration)
* [Get Localisation](#localisation)
* [Set Localisation](#set-localisation)
* [Get Assets Cache](#assets-cache)
* [Set Assets Cache](#set-assets-cache)
* [Get Extensions](#extensions)
* [Set Extensions](#set-extensions)
* [Get Timeouts](#timeouts)
* [Set Timeouts](#set-timeouts)

## Configuration
### Description
Returns the MultiPlug Configuration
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
* `String` `Country`
* `String` `Language`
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
Returns the current duration the Http Assets can be cached by a web browser 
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

## Set Assets Cache
### Description
Sets the current duration the Http Assets can be cached by a web browser 
### URL
`POST` `multiplug/configuration/assetscache`
### Data
* `Number` `Days`
* `Number` `Hours`
* `Number` `Minutes`
* `Number` `Seconds`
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
Returns what actions are taken on different Extension events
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

## Set Extensions
### Description
Sets what actions are taken on different Extension events
### URL
`POST` `/multiplug/configuration/extensions`
### Data
* `Bool` `ExtensionsEnabledWhenInstalled` Optional
* `Bool` `ExtensionsDisabledAfterUnhandledException` Optional
* `String` `ExtensionsActionOnUnhandledException` Optional. Options: RestartDevice, RestartService, ShutdownDevice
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

## Set Timeouts
### Description
Sets the timeouts for the different actions applied to Extensions
### URL
`POST` `/multiplug/configuration/timeouts`
### Data
* `Number` `Initialise` Optional
* `Number` `Load` Optional
* `Number` `Recipe` Optional
* `Number` `Start` Optional
* `Number` `Pause` Optional
* `Number` `Save` Optional
* `Number` `Shutdown` Optional
* `Number` `Unload` Optional
* `Bool` `Isolation` Optional
* `Number` `RazorCompileTime` Optional. Options: 0 = Just In Time, 1 = On First Extension Use, 3 = Startup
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