## Pho Behavioral Box LabJack Controller ##

This software is used by lab members on Lab Computers to record the activity of mice via the LabJack. 

This C++ code tracks activity of all dispensers. The code performs this by assigning a 0 or 1 to each variable excluding the running wheel. Once the mice triggers a dispenser by nose-poke, the software then saves that by changing the zero to a one. Then, a line is created in a CSV that lists the change along with the time the change occurred.

Here is an example of what the code looks like in action:

Upon loading the program, this text will display:

** Behavioral Box LabJack Controller:
Version #
Pho Hale 2021

CURRENT CONFIGURATION:==============================================
Computer Hostname: Watson-BB-XX 

Experiment Name: Exp_XX
Cohort Name: cohort_xx
Animal Name: Amimal_xx

Filesystem:
 Output Directory: C:/Common/data/experiment_xx/cohort_xx/animal_xx/
 Historical data loading is enables and the output directory is C:/Common/data/experiment_xx/cohort_xx/animal_xx
Webserver is enabled. It can be accessed via a web browser at URL http://xx.x.x.x:xxxx
==================================================== END CURRENT CONFIGURATION

(^ The above section just out lines where the files that will be retrieved by the program will be stored, as well as any backup locations- these can all be changed by editing)

Scanning for attached Labjacks...
Found 1 device connections
Successfully read json data from C:/Common/config/phoBehavioralBoxLabjackController-LogicalChannelSetupConfig.json! Attempting to parse as a LoadedLogicalChannelsSetupConfiguration object...
Successfully loaded C:/Common/config/phoBehavioralBoxLabjackController-LogicalChannelSetupConfig.json as JSON and updated this->loadedChannelSetupConfig!
Sucessfully loading config from C:/Common/config/phoBehavioralBoxLabjackController-LogicalChannelSetupConfig.json!