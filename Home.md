# Installation
## Windows
[MultiPlug-2.2-install.exe](https://github.com/British-Systems/MultiPlug/raw/master/Windows/221/MultiPlug-2.2-install.exe)
## Linux
### Option 1 - Add to Debian Repository
To add MultiPlug Debian Repository to your instance of Linux Add the following line to **/etc/apt/sources.list** (Only need to do this once)
* deb [trusted=yes] http://apt.multiplug.uk ./

Run the following command:
* sudo apt update

To install MultiPlug run the following command:
* sudo apt-get install multiplug

Multiplug will boot and on system startup, to access it use a web browser and IP address of the device
### Option 2 - Manually download
Change the following version numbers to latest which can be found [here](https://github.com/British-Systems/MultiPlug-APT).
Run the following commands:
* wget [https://raw.githubusercontent.com/british-systems/multiPlug-apt/master/multiplug-2.2.59.deb](https://raw.githubusercontent.com/british-systems/multiPlug-apt/master/multiplug-2.2.59.deb)
* sudo apt install ./multiplug-2.2.59.deb

# Start up and Shutdown commands
## Windows

### Linux
### Add MultiPlug as a service
* systemctl daemon-reload
* systemctl enable multiplug.service
* systemctl start multiplug.service
### ## Remove MultiPlug as a service
* systemctl stop multiplug.service
* systemctl disable multiplug.service

# Run from the Command line
* 

