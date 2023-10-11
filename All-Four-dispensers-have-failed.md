## Problem: All four dispensers have failed.

Solution: 
1) Unplug the Arduino power.
<img src='https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/9ec0e76e-ecd2-4592-9491-85c0af3ea303' width='300'>

2) Check to make sure the power LED indicator for the Arduino is off <b> after unplugging </b> (Green = on)
<img src='https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/5aee512a-694c-40f7-9aba-973ba0ae9aa5' width ='300'>

* If the Arduino's light is still on, this means that the Arduino is receiving power from another source. For example, if the Arduino is connected via USB, the light would still be on.
* Unplug this alternate source. 

3) Plug in the Arduino again. All dispensers should be functioning now. 

4) If the dispensers still do not work, unplug Arduino from power again. This time, remove the motor shield as well.
<p float="left">
  <img src="https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/36d933bc-73e6-4cca-8340-b533de9ccd62" width="175"/>
  <img src="https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/b43b85dd-fcd4-43c6-882a-51d702d5ff82" width="175"/>
  <img src="https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/1f8ba008-7829-4dcb-a8c2-cb782ce9dc57" width="175"/>

At this point, the Arduino should be working again after plugging it back into a power source. However, if it doesn't-

5) Try another Arduino. Separate motor shield (small blue board as shown above) from Arduino as such:
<img src='https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/5b3a479f-d4e1-49e0-be9a-b7d802999b47'>

6) Align motor shield with new Arduino. Hold the Arduino such that the power plug is closest to you. Align motor shield such that the pin furthest to the right on the motor shield will insert into the slot labeled "A5" on the Arduino.
<img src='https://github.com/BrendonWatsonLab/Digital-Homecage/assets/142033140/6ffccfe3-f441-4ed0-a814-50a700afe0c6'>

7) Finger poke to see if dispensers are working properly.

8) If still not working, plug Arduino into USB and follow Arduino-based Diagnostics Procedure.