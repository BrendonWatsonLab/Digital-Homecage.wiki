### Components
[Arduino Mega 2560](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3?selectedStore=us)

[Female/Male Connector Cable](https://www.amazon.com/BTF-LIGHTING-Connectors-WS2812B-WS2811-WS2812/dp/B01DC0KIT2)

[IR Beam Break](https://www.digikey.com/en/products/detail/sharp-socle-technology/GP1A57HRJ00F/718287)

[Motor shield](https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/install-headers)

[Photoresistor Board](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Photo-Interrupter-Board)

[Stepper Motor](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Motor)

[Red Solderable Breadboard](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Red-Solderable-Breadboard-Mini)


### Assembly

Once the mouse pushes their nose into a food beam break, a signal is sent from this [specialized beam break](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Beambreaks) to the 5/7 port of the Motorshield assembly. From here, a signal is sent to both food stepper motors. This signal causes the stepper motors to turn counter-clockwise 30 degrees, dispensing approximately one food pellet. Similarly to the water beam break, this beam break signal is then received by the LabJack, and each dispense has a three-second interval between them to stop the mice from dispensing constantly. 