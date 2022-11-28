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
