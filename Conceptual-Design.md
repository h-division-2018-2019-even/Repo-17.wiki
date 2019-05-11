# **Problem Definition** 

Design an excavation bot which will serve the purpose of excavation i.e which can be used as an equipment to dig, lift and move material around, it should be portable and should store some amount of sample. The machine should be User-Friendly, Considering that the machine size should not exceed 1 X 1 X 1 ft and the weight of the machine should be less than 5 kg and it should be able to lift sample of around 300 grams in weight.The mode of operation of the machine would be wireless,it indicates when in working condition.It is expected to work for around 3 hrs continuously and it is designed to sense obstacles in front of it and either store some amount of excavated sample or dump the the whole load.

***

# **Black Box Representation**

![img_20190210_231807-1](https://user-images.githubusercontent.com/46971672/52779463-37aaff80-306e-11e9-8312-8f90cd3fe4b1.jpg)


# **Functional Tree**

![functiontree1](https://user-images.githubusercontent.com/46971672/52547013-1b972c00-2dea-11e9-8753-c4314911add2.PNG)

# **User Interaction - System Behaviour  table**

**1) Turn ON/OFF**

User Action | System Behaviour 
---------|-------
Turn on the device| Receives signal <br> Supplies power to all electronic components 
Turn off the device| Receives signal <br> Cuts power supply from electronic components

**2) Movement of Bot**

User Action | System Behaviour
---------|--------
Uses the arrow key to move forward | Accepts Signal <br> Moves forward
Uses the arrow key to move backward | Accepts signal <br> Moves Backward
Uses the arrow key to move left/right | Accepts signal <br> Moves Left/right

**3) Movement of the Bucket Arm**

User Action | System Behaviour
--------|--------
Uses the Controller to move the arm | Accepts Signal <br> Moves the arm
Uses the controller to rotate the bucket | Accepts Signal <br> Rotates Bucket

**4) Sensing Obstacles**

|User Action | System Behaviour|
|---|---|
|   | Indicates presence of obstacle in front of it |
|Moves the bot accordingly | Stops indication|

# **Glass Box**

![glassbox](https://user-images.githubusercontent.com/46971672/52731918-ed317080-2fe4-11e9-8b2d-b8e38dad41af.PNG)

# **Morphological Chart**

| Functions  | Mean 1  | Mean 2  | Mean 3 | Mean 4 |
|---|---|---|---|---|
|Power Supply | Battery <br> <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Batteries.jpg/250px-Batteries.jpg" width="180" height="140" />  | Solar cell <br> <img src="https://www.premier1supplies.com/media/11365.jpg" width="180" height="140" />  | AC Adapter <br> <img src="https://images-na.ssl-images-amazon.com/images/I/61PE0FcaC4L._SX425_.jpg" width="140" height="140" />  | DC Adapter <br> <img src="https://images-na.ssl-images-amazon.com/images/I/41HdrORY%2BiL._SX342_.jpg" width="140" height="140" /> |
| Data Input |Controller <br> <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRXLKT7HEqcQ3xPJLsQqHMiXFt5h5AvqTpH4GGaXs0odk47H3mQ" width="180" height="140" />   | Voice <br> <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT5BZ7SR2atwGfnPij6y_agO335jPmqG5mbJr3DzEfd24HdIYQ" width="180" height="140" />  | joystick <br> <img src="https://images-na.ssl-images-amazon.com/images/I/41oMu00v4YL._SX355_.jpg" width="180" height="140" />  | Bluetooth <br> <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQUgysoRy9hsP_C2y38oy4jZWqjt8ftlrq0UjZk9hYsFNxuHe3B" width="180" height="140" />  |
| Movement of Wheels |Stepper Motor <br> <img src="https://img.dxcdn.com/productimages/sku_151607_1.jpg" width="180" height="140" />   |Hydrauic Motor <br> <img src="https://i.ebayimg.com/images/g/AAUAAOSwFIRbvlZo/s-l300.jpg" width="180" height="140" />   |AC Motor <br> <img src="https://media.rs-online.com/t_large/F0716086-01.jpg" width="180" height="140" />   | DC Motor <br> <img src="https://robu.in/wp-content/uploads/2015/10/robu-1.jpg" width="180" height="140" />  |
| Movement of Bot | Wheels <br> <img src="https://www.tirebuyer.com/medias/sys_master/h09/h34/9171220758558.jpg" width="180" height="140" />| conveyer belt with wheels <br> <img src="https://st2.depositphotos.com/1917447/6859/v/950/depositphotos_68593381-stock-illustration-conveyor-belt-with-wheels-pack.jpg" width="180" height="140" />  | spider Legs <br> <img src="https://i.ebayimg.com/images/g/PhYAAOSwo4pYDdNI/s-l300.jpg" width="180" height="140" />  |   |
| Arm type  | Simple Bucket <br> <img src="https://www.rootgrapple.com/wp-content/uploads/2016/12/stiff-arm-back-hoe-e1431527491554.jpg" width="180" height="140" />  | Bucket Wheel  <br> <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQToP2sJnVAxtGmDvN3eiYxUhvqCterMpD9RrMlwWQsXsz_yUQYmw" width="180" height="140" />  | Earth Auger <br> <img src="https://images.homedepot-static.com/productImages/4c4dbebd-281b-43e0-8a69-fceaaaef9152/svn/powermate-auger-heads-pea438-64_1000.jpg" width="180" height="140" />  | Cleanup Bucket <br> <img src="http://s7d2.scene7.com/is/image/Caterpillar/CM20181005-53229-61713?$cc-g$" width="180" height="140" />  |
| Indication |LED's <br> <img src="https://www.tts-group.co.uk/on/demandware.static/-/Sites-TTSGroupE-commerceMaster/default/dw0a8cf642/images/hi-res/1003727_01_TC-LED_002.jpg" width="180" height="140" />   | LCD's <br> <img src="https://cdn.instructables.com/FZZ/NURQ/HNY22BYX/FZZNURQHNY22BYX.LARGE.jpg" width="180" height="140" />  | Vibrate <br> <img src="https://cdn.instructables.com/F8P/AAD5/J1V7XAAS/F8PAAD5J1V7XAAS.LARGE.jpg" width="180" height="140" />  | Beep alert <br> <img src="https://eclats-antivols.fr/27777-large_default/buzzer-alarm-siren-beep-220v-ac-hyt3015c-230v-240v-ac-sound-device.jpg" width="180" height="140" />  |
| Sense Obstacle  | IR sensor <br> <img src="https://5.imimg.com/data5/PH/XF/MY-45321773/ir-sensor-module-for-arduino-2f-rasberry-pi-500x500.jpg" width="180" height="140" /> | Ultrasonic Sensor <br> <img src="https://5.imimg.com/data5/AN/CW/MY-22955615/ultrasonic-sensor-module-hc-sr04-500x500.jpg" width="180" height="140" />   | PIR Sensor <br> <img src="https://images-na.ssl-images-amazon.com/images/I/41GQjQkHUSL._SX342_.jpg" width="180" height="140" /> | |
|Storage | Cubic Plastic box <br> <img src="https://images-na.ssl-images-amazon.com/images/I/71n2unvqdRL._SX466_.jpg" width="180" height="140" /> | Steel Tray <br> <img src="https://5.imimg.com/data5/HO/DM/MY-16157956/stainless-steel-deep-tray-500x500.jpg" width="180" height="140" /> | Glass Box <br> <img src="https://5.imimg.com/data5/HR/AR/MY-12117604/acrylic-box-500x500.jpg" width="180" height="140" /> | |

# CONCEPTUAL DESIGNS

**Design 1**
![Usercase](https://user-images.githubusercontent.com/46968948/53160971-09d63580-35ef-11e9-8698-643725fde43d.jpg)

* Motion through wheels
* Uses Clean-up bucket
* Uses IR sensors for obstacle detection
* LED Indication
* Uses linkage mechanism



**Design 2** 
![Usercase](https://user-images.githubusercontent.com/46968948/52910727-d7ac9700-32c1-11e9-8838-fbd6c77168c4.jpg)

* Motion through conveyor wheels
* Uses bucket wheels
* For storing of the sample the wheel should be rotated in the opposite direction
* Uses IR Sensors for obstacle detection
* LED Indication
* Engine can be rotated

**Design 3**

![Usercase](https://user-images.githubusercontent.com/46968948/52718471-910d2300-2fc9-11e9-9f54-b390ad5a5b8d.jpg)

* Motion through conveyer wheels
* Rotating Base Arm and Bucket
* Uses IR sensors
* Uses Linkage Mechanism
* LED indication


**Design 4**

![Usercase](https://user-images.githubusercontent.com/46968948/52719298-6328de00-2fcb-11e9-8229-16ff1628b807.jpg)

* Uses Wheels
* Uses Earth Auger
* Uses IR Sensor
* LED indication



  