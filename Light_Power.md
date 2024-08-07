## Light Power ##


Components:

[12V Power Supply](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Power-Supply)

[Light Dimmer](https://www.digikey.com/en/products/detail/jkl-components-corp./ZDM-01/3727421?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Medium%20ROAS%20Categories&utm_term=&utm_content=&utm_id=go_cmp-20223376311_adg-_ad-__dev-c_ext-_prd-3727421_sig-CjwKCAjw1t2pBhAFEiwA_-A-NL07DECZWdvU8YyA-pLpabQ7ArWtQCZxyo9oQxYVpCTlEFC7spHSVhoCWBwQAvD_BwE&gclid=CjwKCAjw1t2pBhAFEiwA_-A-NL07DECZWdvU8YyA-pLpabQ7ArWtQCZxyo9oQxYVpCTlEFC7spHSVhoCWBwQAvD_BwE)

[Visible Light Strip](https://www.amazon.com/Flexible-Kitchen-Christmas-Non-waterproof-Daylight/dp/B00HSF65MC?th=1)

[IR Light Strip](https://www.amazon.com/SMD3528-300-IR-Infrared-Flexible-8mm-Wide-Non-Waterproof/dp/B099N8WPRL)

[Power Relay](https://www.digikey.com/en/products/detail/sparkfun-electronics/COM-15093/9856849?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Low%20ROAS%20Categories&utm_term=&utm_content=&utm_id=go_cmp-20243063506_adg-_ad-__dev-c_ext-_prd-9856849_sig-CjwKCAjw1t2pBhAFEiwA_-A-NLidD_DGJ5aj4UmLJeaK0Js-tSMdzIal_wliYb0s9PA1-WOPzPWtJBoC5KgQAvD_BwE&gclid=CjwKCAjw1t2pBhAFEiwA_-A-NLidD_DGJ5aj4UmLJeaK0Js-tSMdzIal_wliYb0s9PA1-WOPzPWtJBoC5KgQAvD_BwE)

[Red Solderable Breadboard](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Red-Solderable-Breadboard-Mini)

[LabJack](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/LabJack)

In the boxes, we use two different types of light to record behavior: Visible light (~510 nm) which is used to simulate light/dark cycles for the recorded animals, and infrared light (~431 nm), which allows for an infrared-sensitive camera to pick up behaviors during the lights-off period. 

Infrared light is powered directly from the [12V Power Supply](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Power-Supply). This light is kept on for 24 hours a day and is picked up by the [camera](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Camera), which is fitted with an infrared lens. This IR light is diffused by [acrylic](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Acrylic-Light-Diffuser-Panel), which increases the overall visibility of recorded animals. 

Visible light is more complicated. Firstly, our visible light strip is cut to contain ~6 diodes. These diodes are then connected to our light dimmer through their V+/V- OUT ports. This dimmer controls the brightness of our diodes when active, keeping the box at approximately 40 lux. 

The dimmer is further controlled to ensure adequate timing of visible light. The dimmer is connected to the power relay through the V+ IN port, while the V- IN port is connected to the solderable breadboard's GND rail. 

The V+ IN connection between the power relay and the light dimmer controls when the visible lights are on. The NO port of the power relay stands for "Normally Open", meaning that the circuit running through this component is open when power is not supplied, turning off the light. When power is supplied through the LabJack, the circuit closes, and the light turns on. This relay system is partly powered through the COM (Common) port, which receives power from the 12V rail on the solderable breadboard.  