[<<- Back to REST API Home](REST-API)
## Index
* [Setup MultiPlug](#setup-multiPlug)
* [MultiPlug License](#multiPlug-license)

## Setup MultiPlug
### Description
Sets the Super User Account and Environment settings
### Data
* `String` `username`
* `String` `password`
* `String` `passwordagain`
* `String` `language`
* `String` `country`
### URL
`POST` `multiplug/setup`
### HTTP Response Codes
* `302` `Redirect` - Redirects to home page
### User Permissions Required
* None (One Time Super User Setup)

## MultiPlug License
### Description
Sideloads the software license as a .xml file.
### Data
* `xml file`
### URL
`POST` `multiplug/setup/license`
### HTTP Response Codes
* `302` `Redirect` - Redirects to home page
### User Permissions Required
* None (One Time Super User Setup)
