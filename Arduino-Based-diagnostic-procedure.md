## Problem: Arduino is still not functioning

### Solution: Check the code


1. Connect non-functioning Arduino to the computer Using a USB B to USB cable. 
* Note, Arduino software can be downloaded via 
[this link](https://www.arduino.cc/en/software).
2. Once connected, open Arduino software.
3. Once opened, select File > Open Recent > "Food_hopper_pho"

   -Should be located at C:\Common\repo\Food_hopper_pho

   -Must be a folder with multiple files. For example, "Common.h"
4. Next, select Tools > Port > COMXX ArduinoXX
5. Select the common.h tab (a text file) and find the line starting with "#define IS_DIAGNOSTIC_MODE"
6. In that line, change "False" to "True", and save the file.
Now, you will upload the debugging firmware. The debugging firmware is called "FoodHopperDebug.pde" and can be found here. 

The .pde file is used by Processing, a Java-based IDE that the Arduino uses. 

7. To run the debugger, open the Processing App on your PC (download link found [here](https://processing.org/)) and open the FoodHopperDebug.pde file. 
8. Now, hit Run. 
9. If the Arduino is connected, a colorful GUI will appear if the Arduino is connected (INSERT IMAGE HERE). No recognized Arduino will show this image (INSERT HERE).
10. Once it's open, you should see a colorful GUI with two water panels on the left and two food panels on the right. 

-Our lab uses a 0 or 1 system for denoting water & food dispensers. 0 denotes the dispenser closer to the "origin" of the box (or the front), and 1 denotes the dispenser farther from the front, closer to the LabJack. 

Now is a great time to test the Arduino's communication to the rest of the dispenser system. 

11. To control the food-related functions:
 
-  1. Top Button (Repeated normal dispenses) - 4 out of the 5 buttons will cause the dispense to move forward, and one will cause the stepper motor to reverse.

-  2. Bottom Button (Unjamming)- "Tick tock" feature goes back and forth, and simple reverse causes stepper to consistently spin backwards. 

-  3. Auto dispense toggle, dispenses every 5 sec.

12. To control water functions:

- 1. Open or close Solenoid by clicking on the Solenoid icon (will toggle to keep it permanently open or close).

- 2. "Normal dispense" executes a normal 300 ms open/close of the Solenoid.

13. When finished, close debug software.

14. Return to Arduino code common.h

15. Find the line starting with #define IS_DIAGNOSTIC_MODE, and change "True" back to "False".

16. Save the file.

17. Upload firmware by clicking the upload button (INSERT IMAGE HERE)

18. Do NOT unplug Arduino while firmware uploads (while the upload button is yellow)

19. After upload, you may unplug the USB and reconnect Arduino to behavioral box.




