### SIGNAL FROM INTAN TO LIGHT RELAY BOARD:

Carries a 5V(?) signal from labjack to light relay board to turn on/off visible LED's based on configuration found in labjackcontroller.ino(TO DO LINK THIS)

From the labjack CB15 Terminal Board (addon board pic below):

VS: Red wire from cable connecting Labjack CB15 "VS" on middle right block to "DC+" on the light relay board.

GND: Black wire from cable connecting Labjack CB15 "GND" on middle right block to "DC-" on the light relay board.

CIO0: Empty

CIO1: White wire from cable connecting Labjack CB15 "VS" on middle right block to "IN" on the light relay board.

### LJ to Intan:

Carries a 5V(?) signal from an individual labjack to intan in order to see when the lights are on/off in the box for purposes of circadian alignment of Labjack data acquistion. Note: When the 5V(?) signal turns OFF, the visible LED's turn ON.

Use a pair of twisted twisted wires. One carries a 5V(?) pulse to one of the digital IN pins on the intan board. The other is GND and it plugs into one of the GND pins in the Intan board. 

From the labjack CB15 Terminal Board (addon board pic below):

GND: The same GND port will connect one wire (from a twisted pair of wires) to any "GND" pin on the Intan.

CIO1: The same CIO1 port will connect one wire (from the same twisted pair of wires as GND above) to any "Digital In" pin on the Intan.
Keep track of the box this wire comes from and which Digital In on Intan it screws to. 

CIO0: Empty

![Labjack CB15 AddOn Board](https://user-images.githubusercontent.com/83973317/204377106-dd1dd886-5889-4786-b60c-33666942ae74.jpg)

# BASLER CAMERA TO INTAN:

Wiring that connects the basler camera to INTAN recording system. 

1) On wire that connects the camera to the INTAN, cut of all but brown, white and green wire. Solder the tips of these wires.

2) Wire Meanings:

     a) Brown wire (labelled as BB##a): Takes 5V from pulse generator to the camera for the start/stop signal each hour. Solder male ____ to the end of 
     the wire to make connecting easier. This wire is Line 3 in PYLON software. 

     b) Green wire (labelled as BB##b ): Connects camera to an INTAN digitial in port. Gives INTAN the timestamps of each frame recorded by the camera. 
     This wire is Line 4 in the PYLON software.

     c) White wire (labelled as BB##c): Connects the camera to a GROUND port on the INTAN. (Need to clarify this-> Pin 6 hardware. Functions as GND for 
     direct-coupled GPIO)

# PYLON SETTINGS:

Cameras must be properly set up with Basler Pylon before they can be used with streampix.

NOTE: PYLON is extremely annoying with regards to how it handles scroll wheel inputs. You could change settings without even noticing while scrolling down a page. DO NOT USE SCROLL WHEEL WITH PYLON.

Image format Control: While Binning Horizontal Mode and Binning Vertical Mode are set to "Average" Change the Binning Horizontal values to 2. This should change the resolution (width and height in image format control) to 640x512

Acquisition Control: Exposure time is set to 5000.00us
Make sure the "Enable Acquisition" Check box is CHECKED. Change Acquisition Frame Rate to 30.

Digital I/O control: Line selector -> Line 4 
Line mode -> Output
Line Source -> Exposure Active
Line Inverter-> Box is CHECKED

User Set Control: Allows you to save these settings, as well as control the default settings that the camera loads when it's unplugged/re-plugged.
I want to save the changes I made above to User Set 1.
1) User Set Selector -> User Set 1
2) User Set Default -> User Set 1
3) User Set Save -> Execute
4) User Set Load -> Execute

# To activate Streampix:

First Follow instructions [here](https://www.norpix.com/support/wibu.php) to activate the USB dongle key and streampix software. Streampix license MUST be activated before you can actually see the camera feed on streampix software:

Then, follow Lezio Bueno's tutorials on setting up the streampix environment: [https://drive.google.com/drive/folders/1UsHu8wqjX_w_g1SUQhUc7NcvFjpvGYbF?usp=sharing](https://drive.google.com/drive/folders/1UsHu8wqjX_w_g1SUQhUc7NcvFjpvGYbF?usp=sharing)