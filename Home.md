# Installation
## Windows
Download the following installer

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

# Start up and Shutdown Services
## Windows
By default MultiPlug runs as a Windows Service

### Start or Stop the service after startup
Run the appropriate command below **as Administrator**
* net start multiplug
* net stop multiplug

You can also open the Windows Services GUI using the command
* services.msc

### Add or Remove the Windows Service to run on startup
Run the appropriate command below 
* sc.exe create MultiPlug binPath= "C:\Program Files (x86)\British Systems\MultiPlug\MultiPlug.Service.exe"
* sc.exe delete MultiPlug

## Linux
By default MultiPlug runs as a Linux daemon
### Enable or Disable the daemon on Linux startup
* sudo systemctl enable multiplug.service
* sudo systemctl disable multiplug.service
### Start or Stop the daemon after startup
* sudo systemctl start multiplug.service
* sudo systemctl stop multiplug.service

# Start up Commands
Optionally MultiPlug can be run from the command line using the following commands while the service (above) isn't running. Logging will be outputted to the console using the -trace argument. Striking the return key will call the Shutdown procedure. Change Directory (cd) into the default installation directory prior to running these commands.
## Windows
* MultiPlug.CLI.exe start -trace
## Linux
* sudo mono MultiPlug.CLI.exe start -trace

# Default Installation (Home) Directory
## Windows
* C:\Program Files (x86)\British Systems\MultiPlug
## Linux
* /usr/bin/multiplug/

# Log and Configuration Files
### /diag/MultiPlug.log
Encoded log file that isn't intended for user use.
### /diag/MultiPlug.EN.log
Compiled log file of MultiPlug.log into the local language. This is created on-demand following a user command.
### /config/MultiPlug.config
The global configuration file
### /config/MultiPlug.ACL.config
Contains the Access-Control List of users who can access URL endpoints.
### /config/MultiPlug.Theme.config
Defines the assembly locations of the Razor themes for each of the URL endpoints.
### /config/License.xml
### /MultiPlug.lock
Indicate Multiplug is running if the XML 'heartbeat' attribute isn't more than the heartbeat 'interval' attribute. If it is, this indicates that this is a Orphan file and will be refreshed on next start. Orphan files are caused by the lack of a safe shutdown previously. Changing the 'state' attribute to 'shutdown' is action the shutdown procedure.



