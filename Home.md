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
By default MultiPlug runs as a Windows Service

**Run as Administrator** to start and stop the service from the command line
* net start multiplug
* net stop multiplug

You can also open the Windows Services GUI using the command line command
* services.msc

To Add or Remove the Windows Service run the appropriate command 
* sc.exe create MultiPlug binPath= "C:\Program Files (x86)\British Systems\MultiPlug\MultiPlug.Service.exe"
* sc.exe delete MultiPlug

## Linux
By default MultiPlug runs as a Linux daemon
### Add MultiPlug as a service
* sudo systemctl daemon-reload
* sudo systemctl enable multiplug.service
* sudo systemctl start multiplug.service
### Remove MultiPlug as a service
* sudo systemctl stop multiplug.service
* sudo systemctl disable multiplug.service

# Run from the Command line
* 

