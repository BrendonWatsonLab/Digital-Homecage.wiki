ARDUINO & MOTORSHIELD 

### Components ### 

[Arduino Mega 2560](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3?selectedStore=us)

[Buck Converter](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Buck-Converter)

[Custom Bottom Board](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Motorshield-Custom-Bottom-Board)

[Motorshield](https://www.adafruit.com/product/1438)

[Male and Female 3-pin connectors](https://www.amazon.com/BTF-LIGHTING-Connectors-WS2812B-WS2811-WS2812/dp/B01DC0KIT2)

[Red Solderable BreadBoard Mini](https://www.sparkfun.com/products/12702)

[Stepper Motor](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Motor)

#### Power

To power the Arduino, 12V are sent from the Power Supply to the Solderable Breadboard, then relayed to the Arduino, powering it. The Motorshield is then connected atop the Arduino, delivering 5V of power.

The motors are powered via another connection. 12V from the Solderable Breadboard is stepped down to 9V via the Buck Converter. This 9V connection is then sent to the Motorshield. 

#### BeamBreak Connections

To ensure that all BeamBreaks are powered and relay signals appropriately, a [board](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Motorshield-Custom-Bottom-Board) is connected to the bottom of the Motorshield that allows relay of 5V from the Arduino to all food and water BeamBreaks. Similarly, this connection also allows signal relay to proceed appropriately. 

BeamBreak Connections are arranged as such: 
| Motorshield Port    | BeamBreak Designation |
|---------------------|-----------------------|
| 3                   | Water 1               |
| 5                   | Food 1                |
| 6                   | Water 2               |
| 7                   | Food 2                |
| 8                   | Solenoid 1            |
| 11                  | Solenoid 2            |
| Gnd                 | Ground                |
| 5V                  | Power                 |

And the digital output locations are mirrored across the Arduino. 


