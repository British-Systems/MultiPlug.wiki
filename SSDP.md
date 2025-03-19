### MultiPlug Network Discovery

* MultiPlug runs the [Simple Service Discovery Protocol](https://en.wikipedia.org/wiki/Simple_Service_Discovery_Protocol) listing to broadcast IP Address `239.255.255.250` on port `1900`.
* An MultiPlug instance will reply its [SSDP Description](https://github.com/British-Systems/MultiPlug/wiki/REST-SSDP#ssdp-description) using the Beacon ID of:

`urn:schemas-upnp-org:service:MultiPlug:1`

#### Windows My Network Places
(formerly known as Network Neighborhood)

Multiplug instances will be listed in Windows My Network Places
 
![image](https://github.com/user-attachments/assets/86b1c056-f44d-4da2-a0fb-64a2a95fefc6)

 

_**Also See**_

* [REST API](https://github.com/British-Systems/MultiPlug/wiki/REST-SSDP#ssdp-discover) to discover other MultiPlug instances