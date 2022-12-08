Info:
Modified from I.Cerda Thesis:

To chronically track food and water consumption and preference, nose-pokes must be detected at the four water or food dispensing ports located inside the mouse cage. To that end, our system employs four Beambreak Assemblies, one at each dispensing port, comprised of an optical switch photointerruptor relying on infrared light (Mouser Electronics), a male 3-pin connector that interfaces with the female connectors of the Motor Shield Assembly, and a 220 Ω current-limiter resistor to protect the infrared LED. When the mouse introduces its nose in one of the ports fitted with the photointerruptor, the assembly generates a digital output signal that is picked up by the Motor Shield Assembly and it triggers the corresponding dispensing action as outlined in the Arduino-Motor Shield Construct section.

# Water Beambreaks:

# Food Beambreaks (aka FlatBoy beambreaks):

### FlatBoy Wiring Diagram:
![FlatboyBeambreak Simple Diagram](https://user-images.githubusercontent.com/83973317/205415367-1fd5def8-859f-46ad-bec4-f7c523493266.jpg)

<details>
<summary> Assembly Instructions:</summary>
<br>

1) Get 3x Male 3pin connectors.
<img src="https://user-images.githubusercontent.com/83973317/206590517-519d6efe-e8ad-40e8-8446-f15c29ec9323.jpg" width="250" height="250" />

2) Remove the white wire from one of the 3-pin connectors (you can just pull it out).
<img src="https://user-images.githubusercontent.com/83973317/206591478-76930139-0967-4efd-86fa-2c83c637b109.jpg" width="250" height="250" />

3) 

</details>


***

## Components:
- [Optical Switch, Part #852-GP1A57HRJ00F](https://www.mouser.com/ProductDetail/Sharp-Microelectronics/GP1A57HRJ00F?qs=sGAEpiMZZMunSJzOHbijljSc6Gx9NxGB) : A black optical switch photointerruptor that's used for detecting mouse nosepokes at the ports.
- [Photo Interrupter Breakout Board, Part #474-BOB-09322](https://www.mouser.com/ProductDetail/SparkFun/BOB-09322?qs=sGAEpiMZZMuWWq7rhECaKT9OgWmy%252b1r9fDrzoGKiRBo%3D) : Used to attach the Optical Switch to a 220 Ohm resistor and finally to a Male 3-Pin Connector. USED FOR WATER BEAMRBEAKS ONLY.
- [220 Ohm resistor](https://www.amazon.com/EDGELEC-Resistor-Tolerance-Resistance-Optional/dp/B07HDGF48W/ref=sr_1_3?crid=3EI4HQAFL1T6R&keywords=220+ohm+resistor&qid=1667333379&qu=eyJxc2MiOiIyLjczIiwicXNhIjoiMi45NCIsInFzcCI6IjIuNzkifQ%3D%3D&sprefix=220+ohm+resistor%2Caps%2C86&sr=8-3)     
