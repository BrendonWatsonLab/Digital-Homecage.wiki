### Components
[Arduino Mega 2560](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3?selectedStore=us)

[Female/Male Connector Cable](https://www.amazon.com/BTF-LIGHTING-Connectors-WS2812B-WS2811-WS2812/dp/B01DC0KIT2)

[IR Beam Break](https://www.digikey.com/en/products/detail/sharp-socle-technology/GP1A57HRJ00F/718287)

[Motor shield](https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/install-headers)

[Photoresistor Board](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Photo-Interrupter-Board)

[Red Solderable Breadboard](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Red-Solderable-Breadboard-Mini)

[Solenoid](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/3-2-Solenoids)


### Assembly

When the mice are placed into the cage, and they poke their nose into the IR Beam Break, the IR light that is sent through the device is temporarily interrupted or broken. This causes a signal to be transmitted from the female/male connector to the Motor Shield/Arduino. This signal is then relayed from the 3/6 pin on the Motor Shield to the 8/11 pin on the same Motor Shield. This connection is then relayed to the Solderable Breadboard up to the solenoids. This triggers an electric pulse that causes the solenoid to open for about a second. This causes a pressure drop that allows water to be dispensed to the mice. The Arduino records this signal and sends it to the LabJack, which then records the beam-break signal for the entire duration of the breaking of the IR light. While beam breaks are recorded as being constant during the interval where the mouse is poking, dispenses have a three-second delay between each event. 



