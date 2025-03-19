[<<- Back to REST API Home](REST-API)
## Index
* [Get SSDP Description](#ssdp-description)
* [Discover Multiplug Instances](#ssdp-discover)

## SSDP Description
### Description
Returns the current SSDP XML description of MultiPlug
### URL
`GET` `multiplug/ssdp`
### XML Response Example
```
<root xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="urn:schemas-upnp-org:device-1-0">
 <specVersion>
  <major>1</major>
  <minor>0</minor>
 </specVersion>
 <device>
  <deviceType>urn:schemas-upnp-org:service:MultiPlug:1</deviceType>
  <friendlyName>NameOfDevice</friendlyName>
  <manufacturer>British Systems</manufacturer>
  <manufacturerURL>https://www.multiplug.app</manufacturerURL>
  <modelDescription>MultiPlug .Net Edge Computing Platform</modelDescription>
  <modelName>MultiPlug</modelName>
  <modelNumber>2.2.81.0</modelNumber>
  <modelURL>https://www.multiplug.app</modelURL>
  <UDN>uuid:1234ef93-dd78-4511-afdd-6d05d9564bef</UDN>
  <serialNumber>1234d9564bef</serialNumber>
  <serviceList>
   <service/>
  </serviceList>
  <presentationURL>http://192.168.1.2:80/</presentationURL>
  <iconList>
   <icon>
    <mimetype>image/png</mimetype>
    <width>128</width>
    <height>128</height>
    <depth>32</depth>
    <url>http://192.168.1.2:80/multiplug/ssdp/ssdp.png</url>
   </icon>
  </iconList>
 </device>
</root>
```
### HTTP Response Codes
* `200` `OK`

## SSDP Discover
### Description
Returns a list of other Multiplug instances found on the local network
### URL
`GET` `multiplug/ssdp/discover`
### JSON Response Example
```
{
    "discovered": [
        {
            "presentationURL": "http://192.168.1.52:80/",
            "friendlyName": "RasPi-1"
        },
        {
            "presentationURL": "http://192.168.1.11:80/",
            "friendlyName": "RasPi-2"
        }
    ]
}
```
### HTTP Response Codes
* `200` `OK`