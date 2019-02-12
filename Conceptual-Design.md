# **Problem Definition** 

Design an excavation bot which will serve the purpose of excavation i.e which can be used as an equipment to dig, lift and move material around, it should be portable and should store some amount of sample. The machine should be User-Friendly, Considering that the machine size should not exceed 2 X 2 X 2 ft and the weight of the machine should be less than 4 kg and it should be able to lift sample of around 300 grams in weight.The mode of operation of the machine would be wireless,it indicates when in working condition.It is expected to work for around 3 hrs continuously and it is designed to sense obstacles in front of it and either store some amount of excavated sample or dump the the whole load.

***


# **Use Case Diagram**

![Usercase](https://user-images.githubusercontent.com/46971672/52533397-543af500-2d59-11e9-9f99-6207de037144.jpg)

# **Black Box Representation**

![Blackbox](https://user-images.githubusercontent.com/46971672/52537267-cb3cb180-2d8a-11e9-8ec0-d2068a9f2eb9.jpg)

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

# **Morphological Chart**

| Functions  | Mean 1  | Mean 2  | Mean 3 | Mean 4 |
|---|---|---|---|---|
|Power Supply | Battery <br> <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Batteries.jpg/250px-Batteries.jpg" width="180" height="140" />  | Solar cell <br> <img src="https://www.premier1supplies.com/media/11365.jpg" width="180" height="140" />  | AC Adapter <br> <img src="https://images-na.ssl-images-amazon.com/images/I/61PE0FcaC4L._SX425_.jpg" width="140" height="140" />  |   |
| Data Input |Controller <br> <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRXLKT7HEqcQ3xPJLsQqHMiXFt5h5AvqTpH4GGaXs0odk47H3mQ" width="180" height="140" />   | Voice <br> <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT5BZ7SR2atwGfnPij6y_agO335jPmqG5mbJr3DzEfd24HdIYQ" width="180" height="140" />  | joystick <br> <img src="https://images-na.ssl-images-amazon.com/images/I/41oMu00v4YL._SX355_.jpg" width="180" height="140" />  | Gesture <br> <img src="https://cdn-images-1.medium.com/max/1600/1*qaJSvemuUWbEdsld6DVO6Q.jpeg" width="180" height="140" />  |
| Movement of Wheels |   |   |   |   |
| Movement of Arm  |   |   |   |   |
| Indication |   |   |   |   |
| Sense Obstacle  |   |   |   |   |


# CONCEPTUAL DESIGN
  