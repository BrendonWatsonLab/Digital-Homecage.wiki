## Problem ##

Several finger pokes (10+) don't lead to regular or sucrose water dispensing.

## Solution ##

* Quick Solution

-Insert and appropriate sized plunger into the water syringe. Finger poke again to see if water dispenses properly. This slight pressure may be enough to restart dispensing.

* If this doesn't work

-Hold the solenoid that corresponds to the failing dispenser. Finger poke.
-If a "click" is felt, the solenoid is not the source of the problem
-If no click is felt, replace solenoid. 

* If this STILL doesn't work

-Arduino connection may be faulty. Use a beam break tester (male beam break connector soldered to LED). Take tester and place it into the male connector for solenoid (red end of tester to red end of male tester. Poke beam break. If the signal is being transduced correctly, then the light will glow. If not, then the beam break is the problem-replace it.

* And finally, if all else fails

-Check perforated board connection that corresponds to the failing dispenser. Shorted/broken wires can cause a failure to dispensing. 