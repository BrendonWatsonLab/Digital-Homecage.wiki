ARDUINO & MOTORSHIELD 

### Components

[Arduino Mega 2560](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3?selectedStore=us)

[Buck Converter](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Buck-Converter)

[Motorshield](https://www.adafruit.com/product/1438)

[Male and Female 3-pin connectors](https://www.amazon.com/BTF-LIGHTING-Connectors-WS2812B-WS2811-WS2812/dp/B01DC0KIT2)

[Red Solderable BreadBoard Mini](https://www.sparkfun.com/products/12702)

[Stepper Motor]()

The Arduino and Motorshield are powered through the power supply and subsequent relay to the Solderable BreadBoard. 12 volts are routed through the power supply. The connection of the GND and PWR rails through a Barrel Jack male connector is then connected to the Arduino Mega which is then powered. The Motorshield is physically connected to the Arduino, powering it as well. However, this does not power the motors themselves. The motors require 9V to turn appropriately, and as such require their connection.

The Solderable Breadboard relays 12V to the Buck Converter, which is set to lower output voltage to 9V. This stepped-down voltage is then run to the positive and negative terminals on the Motorshield, completing the connection. 

