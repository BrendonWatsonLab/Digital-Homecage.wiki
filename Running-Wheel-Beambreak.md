## How to create a running wheel beambreak ##

#### Components ####
There are six main components to creating a running wheel beambreak: [The LabJack wire](https://www.digikey.com/en/products/detail/tensility-international-corp/30-00378/5270248?utm_adgroup=General&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Zombie%20SKUs&utm_term=&utm_content=General&utm_id=go_cmp-17815035045_adg-_ad-__dev-c_ext-_prd-5270248_sig-CjwKCAjwv-2pBhB-EiwAtsQZFM0qLSHQf-sG7Ws1buUqYIcys2MNfGSN1HnAU3nyLXxuopryPEMl3BoC6DgQAvD_BwE&gclid=CjwKCAjwv-2pBhB-EiwAtsQZFM0qLSHQf-sG7Ws1buUqYIcys2MNfGSN1HnAU3nyLXxuopryPEMl3BoC6DgQAvD_BwE), [the 3mm IR Beambreak](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/3mm-IR-Breambreak), [The running wheel dome](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/3D--Printed-Dispenser-Subsystem#running-wheel-internal-dome), [black heat-shrink tubing](https://www.digikey.com/en/products/detail/3m/FP301-3%2F32-48%2522-BLACK-25%2520PCS/3865002?utm_adgroup=General&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Zombie%20SKUs&utm_term=&utm_content=General&utm_id=go_cmp-17815035045_adg-_ad-__dev-c_ext-_prd-3865002_sig-CjwKCAjwv-2pBhB-EiwAtsQZFB8XAT2099GfT2lISpcQZ-7esf6QbB_BU9H7M-bzGnSBJ74lMr7K_xoC9y4QAvD_BwE&gclid=CjwKCAjwv-2pBhB-EiwAtsQZFB8XAT2099GfT2lISpcQZ-7esf6QbB_BU9H7M-bzGnSBJ74lMr7K_xoC9y4QAvD_BwE), and [male](https://www.amazon.com/Micro-Connector-150mm-Cable-Female/dp/B01DUC1PW6/ref=sr_1_4?keywords=3+pin+connector&qid=1698440865&sr=8-4) and [female](https://www.amazon.com/Micro-Connector-150mm-Cable-Female/dp/B01DUC1PW6/ref=sr_1_4?keywords=3+pin+connector&qid=1698440865&sr=8-4) 3-pin connectors.

##### LabJack Cable ####
The LabJack converts analog signals to digital output through this cable. The cable connects from the [Male 3-pin connector] to the LabJack itself through the CI01 (red), VS (green), and GND (black) ports. 

To create:

1. Cut two pieces of *black 3 x 45 mm heat shrink tubing* in half. 
2. Push three of the pieces of tubing all the way to the connector end of a Female 3-pin Connector.
3. Snip the very tips of the 3 wires of the Female 3-pin Connector
4. Then strip using 26 gauge wire strippers.
5. Take the end of the 3-Conductor Wire and strip it as well. When the wires are stripped, twist them together as seen and apply solder until they are covered. 
6. After letting the solder cool for a few seconds, slide the heat-shrink tubing over the connection, and shrink it with a lighter. 
7. Repeat with other wires.

Creating the running Wheel
1. Tape the wires of the IR beambreak together so they can easily fit through the slot in the Running Wheel Dome.
2. Feed the taped wires through, as shown:
3. The final position of the beambreak should be as such:
4. Take the Male 3-pin Connector and strip its wires with the same gauge as used for the 3-Connector wire. Add shrink tubing as was done on the Female 3-pin Connector
5. Connect the two black wires of the 3 mm IR beambreak to the Male 3-pin Connector's green wire.
6. Connect the two red wires of the 3mm IR beambreak and the Male 3-pin Connector's red wire to one leg of a 10K resistor.
7. Connect the two white wires of the 3mm IR beam break and the Male 3-pin Connector's white wire to the other leg of the 10K resistor.
8. Tape the wires to the inside of the igloo as shown.
