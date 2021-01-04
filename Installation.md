# Installation
## Windows
Download the following installer

[MultiPlug-2.2-install.exe](https://downloads.multiplug.app/Windows/221/MultiPlug-2.2-install.exe)
## Linux
### Option 1 - Add to Debian Repository
To add MultiPlug Debian Repository to your instance of Linux Add the following line to **/etc/apt/sources.list** (This only needs to be done once)
* deb [trusted=yes] https://apt.multiplug.app ./

Run the following command:
* sudo apt update

To install MultiPlug run the following command:
* sudo apt-get install multiplug

Multiplug will boot and on system startup, to access it use a web browser and IP address of the device
### Option 2 - Manually download
Change the following version numbers to latest which can be found [here](https://github.com/British-Systems/MultiPlug-APT).
Run the following commands:
* wget [https://apt.multiplug.app/multiplug-2.2.68.deb](https://apt.multiplug.app/multiplug-2.2.68.deb)
* sudo apt install ./multiplug-2.2.59.deb