# Via the Command Line ( MultiPlug.CLI.exe )
You can update both the MultiPlug Core and any extensions via the command line while MultiPlug is stopped.
* Navigate to the MultiPlug [Home Directory](Home-Directories).
* Run `MultiPlug.CLI.exe update -e MultiPlug.Ext.MPLib` (replace to MultiPlug.Ext.MPLib with the Extension assembly name) update an Extension

OR
* Run `MultiPlug.CLI.exe update -c` to update the MultiPlug Core

The latest version will be downloaded from the internet.

# Via APT
If MultiPlug is running on Linux and was installed using the Repository (https://apt.multiplug.app) you can run the following commands at the command line.
* `sudo apt update`
* `sudo apt-get install --only-upgrade multiplug`

# Within MultiPlug
Updates can be conducted via the web browser:
* `multiplug.local/settings/update/` (replace multiplug.local with the multiplug IP Address)

# Via the Windows Discovery App and SSH
The [Windows Discovery](Discovery) App allows you to update the MultiPlug instance via SSH. This is mainly targeted at Linux installations.

