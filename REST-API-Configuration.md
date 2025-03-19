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