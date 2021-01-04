At runtime MultiPlug creates an encoded log file and optionally MultiPlug Extensions can create their own. The encoded log file should be compiled before it can be read by a user. 

# Compiling an Encoded Log File
* Using the command line cd (Change Directory) into the MultiPlug [home directory](Home-Directories) 
* On Windows use the command 'MultiPlug.CLI.exe compile'
* On Linux use the command 'sudo mono MultiPlug.CLI.exe compile'
* You will be presented with a list of Encoded log files to compile and a list of human-language definition files to use.

# MultiPlug Core Log Files
### /diag/MultiPlug.log
Encoded log file that isn't intended for user use.
### /diag/MultiPlug.EN.def
The local language definition file that is used to compile the Encoded log file into the human friendly MultiPlug-MultiPlug.EN.txt.
### /diag/MultiPlug-MultiPlug.EN.txt
The compiled log file of MultiPlug.log into the local language defined by MultiPlug.EN.def. This is created on-demand following a user command see above.

# MultiPlug Extension Log Files
### /extensions/[Extension Name]/diag/*.log
Encoded log file that isn't intended for user use.
### /extensions/[Extension Name]/diag/*.def
The local language definition file that is used to compile the Encoded log file into the human friendly *.txt file.
### /extensions/[Extension Name]/diag/*.txt
The compiled log file of *.log into the local language defined by the *.def file. This is created on-demand following a user command see above.