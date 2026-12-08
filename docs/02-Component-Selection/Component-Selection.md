---
title: Component Selection 
---


### Motor

*Table 1: Motor Component Selection*

| Solution | Pros | Cons |
| :--- | :--- | :--- |
| ![](Screenshot%202026-10-16%20172221.png)<br><br>**Option 1**<br>942-PPN7PA12C1-ND<br>$4.50/each<br>[Link to Product](https://www.digikey.com/en/products/detail/nmb-technologies-corporation/PPN7PA12C1/2417079) | * The product is relatively cheap compared to others.<br> * Meets the requirements for the overall design objective of a lampshade.<br> * It is simple to wire. | * Requires an external mounting system for the overall project.<br> * Requires a clamping system for the attachment on the shaft of the motor itself. |
| ![](Screenshot%202026-10-16%20172943.png)<br><br>**Option 2**<br>942-PAN14EE12AA1-ND<br>$6.27/each<br>[Link to Product](https://www.digikey.com/en/products/detail/nmb-technologies-corporation/PAN14EE12AA1/2417070) | * The product is not that expensive compared to other ones on the market.<br> * Meets the requirements for the overall design objective of a lampshade that moves up and down to cover a plant.<br> * It is relatively simple to wire. | * Also requires an external mounting system for the overall project in order to function.<br> * Requires a clamping system for the attachment on the shaft of the motor itself in order to work. |
| ![](Screenshot%202026-10-16%20173226.png)<br><br>**Option 3**<br>1528-2589-ND<br>$2.95/each<br>[Link to Product](https://www.digikey.com/en/products/detail/adafruit-industries-llc/3777/8687221) | * The product is very cheap compared to other ones on the market.<br> * Meets the requirements for the overall design objective of a lampshade that moves up and down to cover a plant.<br> * It is very simple to wire. | * This motor also requires an external mounting system for the overall project in order to function.<br> * Requires a clamping system for the attachment on the shaft of the motor itself in order to work.<br> * The shaft is offset by 90 degrees which could very well cause trouble. |

**Choice:** Option 1: 942-PPN7PA12C1-ND DC motor

**Rationale:** This DC Motor design is where the shaft just comes out straight from the motor instead of having that 90 degree offset like in option 3. As to why I went with this one over option 2, it is because it is cheaper.

---

### Solenoid

*Table 2: Solenoid Component Selection*

| Solution | Pros | Cons |
| :--- | :--- | :--- |
| ![](Screenshot%202026-10-16%20173450.png)<br><br>**Option 1**<br>1568-11015-ND<br>$6.50/each<br>[Link to Product](https://www.digikey.com/en/products/detail/sparkfun-electronics/11015/6163694) | * The product is pretty cheap compared to other ones on the market.<br> * It meets the requirements for the overall design objective of a valve that switches the flow of water between banks.<br> * It is very simple to wire. | * This solenoid requires an external mounting system for the overall project in order to function.<br> * Requires an extension system for the attachment on the shaft of the solenoid in order to connect. |
| ![](Screenshot%202026-10-16%20173817.png)<br><br>**Option 2**<br>1528-2797-ND<br>$7.50/each<br>[Link to Product](https://www.digikey.com/en/products/detail/adafruit-industries-llc/3992/9826285) | * The product is pretty inexpensive compared to other ones on the market.<br> * It meets the requirements for the overall design objective of a valve that switches the flow of water between banks.<br> * It is very simple to wire. | * This solenoid requires an external mounting system for the overall project in order to function.<br> * Requires an extension system for the attachment on the shaft of the solenoid in order to connect. |
| ![](Screenshot%202026-10-16%20174107.png)<br><br>**Option 3**<br>1144-1402-ND<br>$16.92/each<br>[Link to Product](https://www.digikey.com/en/products/detail/delta-electronics/DSOL-0630-05C/6599950) | * The product is still slightly cheaper compared to other ones on the market.<br> * It meets the requirements for the overall design objective of a valve that switches the flow of water between banks.<br> * It is not extremely difficult to wire. | * This solenoid requires an external mounting system for the overall project in order to function.<br> * It will require a more advanced mounting system.<br>* Requires an extension system for the attachment on the shaft of the solenoid in order to connect. |

**Choice:** Option 1: 1568-11015-ND 5 volts DC solenoid

**Rationale:** This solenoid design is a push solenoid and it is rated for 5 volts which is what the PIC powers. I like it better than option 2 because the shaft looks easier to connect a water valve ring to. As to why I went with this one over option 3, it is because it is way cheaper and more simple to work with.

---

### Summary Table

So to summarize my selection to meet all of the project requirements. I decided to go with for the motors, Option 1: 942-PPN7PA12C1-ND DC motor, because this DC Motor design is where the shaft just comes out straight from the motor instead of having that 90 degree offset like in option 3. As to why I went with this one over option 2, it is because it is cheaper. I also no longer needed a solenoid, mosfet, or even an H-bridge for this project anymore because of my 2 teammates, Jacob and Carlos dropping out of the team.
