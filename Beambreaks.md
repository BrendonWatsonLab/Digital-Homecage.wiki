Info:
Modified from I.Cerda Thesis:

To chronically track food and water consumption and preference, nose-pokes must be detected at the four water or food dispensing ports located inside the mouse cage. To that end, our system employs four Beambreak Assemblies, one at each dispensing port, comprised of an optical switch photointerruptor relying on infrared light (Mouser Electronics), a male 3-pin connector that interfaces with the female connectors of the Motor Shield Assembly, and a 220 Ω current-limiter resistor to protect the infrared LED. When the mouse introduces its nose in one of the ports fitted with the photointerruptor, the assembly generates a digital output signal that is picked up by the Motor Shield Assembly and it triggers the corresponding dispensing action as outlined in the Arduino-Motor Shield Construct section.

# Water Beambreaks:

<details>
<summary>Food Beambreaks (aka FlatBoy):</summary>
<br>

### FlatBoy Wiring Diagram:
![FlatboyBeambreak Simple Diagram](https://user-images.githubusercontent.com/83973317/205415367-1fd5def8-859f-46ad-bec4-f7c523493266.jpg)

<details>
<summary> Assembly Instructions:</summary>
<br>

1) Get 3x Female, 3-pin connectors.
<img src="https://user-images.githubusercontent.com/83973317/206590517-519d6efe-e8ad-40e8-8446-f15c29ec9323.jpg" width="250" height="250" />

2) Remove the WHITE wire from one of the 3-pin connectors (you can just pull it out).
<img src="https://user-images.githubusercontent.com/83973317/206591478-76930139-0967-4efd-86fa-2c83c637b109.jpg" width="250" height="250" />

3) To this first 3-pin connector that is missing a WHITE wire, solder a 220 Ohm resistor to the GREEN wire. 
<img src="https://user-images.githubusercontent.com/83973317/206591691-fe50f98f-c745-4c4f-aa5f-d2a47feb5686.jpg" width="250" height="250" />

4) Solder the other end of the 220 Ohm resistor to the GREEN wire of a second 3-pin connector.
<img src="https://user-images.githubusercontent.com/83973317/206591924-d7d84ffc-ac76-4d46-aeb7-766d1c01a7ae.jpg" width="250" height="250" />

5) Solder the WHITE wire of a third 3-pin connector such that it BYPASSES the resistor and connects to the GREEN wire of the second 3-pin connector.
<img src="https://user-images.githubusercontent.com/83973317/206592129-8ae49fc4-5733-4154-9600-0e72512011a1.jpg" width="250" height="250" />

6) Solder the WHITE wire of the second 3-pin connector to the GREEN wire of the third 3-pin connector.
<img src="https://user-images.githubusercontent.com/83973317/206592348-31f39497-5c19-44ac-b268-ff3eb759db53.jpg" width="250" height="250" />

7) Solder the RED wires of the first, second, and third 3-pin connectors together.
<img src="https://user-images.githubusercontent.com/83973317/206592466-35692c6d-9d4a-42a6-862a-de0c3c4d9a96.jpg" width="250" height="250" />



</details>
</details>



***

<details>
<summary>COMPONENTS:</summary>
<br>

- [Optical Switch, Part #852-GP1A57HRJ00F](https://www.mouser.com/ProductDetail/Sharp-Microelectronics/GP1A57HRJ00F?qs=sGAEpiMZZMunSJzOHbijljSc6Gx9NxGB) : A black optical switch photointerruptor that's used for detecting mouse nosepokes at the ports.
- [Photo Interrupter Breakout Board, Part #474-BOB-09322](https://www.mouser.com/ProductDetail/SparkFun/BOB-09322?qs=sGAEpiMZZMuWWq7rhECaKT9OgWmy%252b1r9fDrzoGKiRBo%3D) : Used to attach the Optical Switch to a 220 Ohm resistor and finally to a Male 3-Pin Connector. USED FOR WATER BEAMRBEAKS ONLY.
- [220 Ohm resistor](https://www.amazon.com/EDGELEC-Resistor-Tolerance-Resistance-Optional/dp/B07HDGF48W/ref=sr_1_3?crid=3EI4HQAFL1T6R&keywords=220+ohm+resistor&qid=1667333379&qu=eyJxc2MiOiIyLjczIiwicXNhIjoiMi45NCIsInFzcCI6IjIuNzkifQ%3D%3D&sprefix=220+ohm+resistor%2Caps%2C86&sr=8-3)     

</details>