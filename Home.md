# Webpage
* The home of MultiPlug is [multiplug.app](https://www.multiplug.app)
* [Installation](Installation)
* [Startup and Shutdown](Startup-and-Shutdown)
* [Diagnostic](Diagnostic)
* [Home Directories](Home-Directories)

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



