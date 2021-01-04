MultiPlug can be run by a Service or by the Command Line.

# Windows
By default MultiPlug runs as a Windows Service

## Start or Stop the service after startup
Run the appropriate command below **as Administrator**
* net start multiplug
* net stop multiplug

You can also open the Windows Services GUI using the command
* services.msc

## Add or Remove the Windows Service to run on startup
Run the appropriate command below 
* sc.exe create MultiPlug binPath= "C:\Program Files (x86)\British Systems\MultiPlug\MultiPlug.Service.exe"
* sc.exe delete MultiPlug

# Linux
By default MultiPlug runs as a Linux daemon
## Enable or Disable the daemon on Linux startup
* sudo systemctl enable multiplug
* sudo systemctl disable multiplug
## Start or Stop the daemon after startup
* sudo systemctl start multiplug
* sudo systemctl stop multiplug

# Start up Commands
Optionally MultiPlug can be run from the command line using the following commands while the service (above) isn't running. Logging will be outputted to the console using the -trace argument. Striking the return key will call the Shutdown procedure. Change Directory (cd) into the default installation directory prior to running these commands.
## Windows
* MultiPlug.CLI.exe start -trace
## Linux
* sudo mono MultiPlug.CLI.exe start -trace