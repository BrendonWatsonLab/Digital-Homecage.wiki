## Pho Behavioral Box LabJack Controller ##

This software is used by lab members on Lab Computers to record the activity of mice via the LabJack. 

This C++ code tracks activity of all dispensers. The code performs this by assigning a 0 or 1 to each variable excluding the running wheel. Once the mice triggers a dispenser by nose-poke, the software then saves that by changing the zero to a one. Then, a line is created in a CSV that lists the change along with the time the change occurred.

Here is an example of what the code looks like in action:

Upon loading the program, this text will display:

** Behavioral Box LabJack Controller:
Version #
Pho Hale 2021

CURRENT CONFIGURATION:
Computer Hostname: Watson-BB-XX 

