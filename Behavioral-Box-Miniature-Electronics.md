## Description ##

There are several different types of miniature electronics- all of which are used in creating the water/food dispersal system.

One group is primarily used for the beam breaks, while the other group is used for the transduction of the beam break signal from the food/water signal to the solenoid.


## Beam Break Mini-Electronics ##
The only mini-electronics used here is a [220-Ohm resistor](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF14JT220R/1741346), which is inserted through the [Photo Interrupter Board](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Photo-Interrupter-Board).

## Solderable Breadboard Mini ##

- [MOSFET](https://www.digikey.com/en/products/detail/vishay-siliconix/IRLD014PBF/812481): A through-hole transistor that controls the voltage passing between the Arduino/Motorshield and the solenoid. 

- [10K Ohm Resistor](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF14JT10K0/1741265): Resistor that attenuates voltage that passes between the Arduino/Motorshield and the solenoid. 

- [Zener Diode](): Diode that protects the Solenoids from any excessive voltage, causing current flow to reverse in case of this. 