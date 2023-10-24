*From I.Cerda Thesis:*

The Circuit Panel Assembly shown takes in 12 V of power from the AC/DC converter and
distributes it to key components of the Digital Homecage, including the Light Relay Station, the Arduino, and
the Motor Shield. The Circuit Panel Assembly consists of a 12 V Arduino Barrel Jack Wire Assembly, a Buck
Converter Power Assembly, a 12 V Visible Light Relay Power Wire Assembly, and a Power Distribution Board
Assembly. It also houses the Water Solenoid Valve Driving Circuit.

## Setting up the Power Relay Assembly ##

There are four main components to this relay: the 12V Arduino Barrel Jack Assembly, the 12V Buck Converter Power Wire Assembly, the 12V Visible Light Relay Power Wire Assembly, and the Buck Converter to 9V Motor Shield Power Wire Assembly.

#### Power Distribution Wire ####
- These wires will be the main way that the light and solenoids receive power. This system is made of two ~24" conductor wires, [one red](https://www.digikey.com/en/products/detail/belden-inc/8522-0021000/7389317), and [one black](https://www.digikey.com/en/products/detail/belden-inc/9986-0101000/7389336) that are lightly twisted and inserted into the [female barrel jack](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Barrel-Jack-Breakout---Female). 

#### 12V Arduino Barrel Jack Assembly ####
- For the 12V Arduino Assembly, take a [White Barrel Jack 2 Conductor Cable](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/White-Barrel-Jack-2%E2%80%90Conductor-cable)
and cut it to ~21 inches long. The male end of this cable will connect to the Arduino Mega/Motor Shield Construct. The exposed wires should be soldered to the power and GND sections of the red breadboard, as denoted by the location of the [Power Distribution Wire]().

#### 12V Buck Converter Power Wire Assembly ####
-  The Buck Converter will allow the motor shield to be powered from the power source. To connect, you will need to solder one shorter (~4" long) 2-conductor cable that runs between the [Power Distribution Wire]()'s 12V and GND rails to the Buck Converter's input pins. Then solder another connector of the same length to both of the output pins. These will connect to the Motor Shield and power it.

#### Light Dimmer ####
- This [Light Dimmer](https://www.digikey.com/en/products/detail/jkl-components-corp./ZDM-01/3727421?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Medium%20ROAS%20Categories&utm_term=&utm_content=&utm_id=go_cmp-20223376311_adg-_ad-__dev-c_ext-_prd-3727421_sig-CjwKCAjw1t2pBhAFEiwA_-A-NL07DECZWdvU8YyA-pLpabQ7ArWtQCZxyo9oQxYVpCTlEFC7spHSVhoCWBwQAvD_BwE&gclid=CjwKCAjw1t2pBhAFEiwA_-A-NL07DECZWdvU8YyA-pLpabQ7ArWtQCZxyo9oQxYVpCTlEFC7spHSVhoCWBwQAvD_BwE) will be the main way that the box's lights can be controlled, allowing for testing of different environmental conditions on animal behavior. To connect this to every other piece in the assembly, take 20" of 2 Conductor Cable, and connect one end into the "V- in" input on the device. The other end should be connected to the "COM" section of the [Visible Light relay](https://www.digikey.com/en/products/detail/sparkfun-electronics/COM-15093/9856849?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Low%20ROAS%20Categories&utm_term=&utm_content=&utm_id=go_cmp-20243063506_adg-_ad-__dev-c_ext-_prd-9856849_sig-CjwKCAjw1t2pBhAFEiwA_-A-NLidD_DGJ5aj4UmLJeaK0Js-tSMdzIal_wliYb0s9PA1-WOPzPWtJBoC5KgQAvD_BwE&gclid=CjwKCAjw1t2pBhAFEiwA_-A-NLidD_DGJ5aj4UmLJeaK0Js-tSMdzIal_wliYb0s9PA1-WOPzPWtJBoC5KgQAvD_BwE). Then take the other end and solder the "COM" wire to the section of the breadboard being powered by the red power distribution wire. Take the "V- in" wire and solder it to section of the breadboard being grounded by the black GND wire.

#### 12V Visible Light Relay Power Wire Assembly ####
- Next, we must connect the visible light relay assembly to our dimmer so that we can control the brightness of our lights. To do so, take a 4" long conductor cable and connect the "V+ in" side of the dimmer to the "NO" side of the visible relay. The other cable will be from a 20" White 2 Conductor Cable. Then solder the "COM" wire to the section of the breadboard being powered by the red power distribution wire.

***Insert New Picture***
![089449bc-a6c5-4fa7-98f2-ceed48012a16](https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/bfa6914c-3c01-4fa1-8fe9-cba0cd35209f)

