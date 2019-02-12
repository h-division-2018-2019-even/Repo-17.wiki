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



# CONCEPTUAL DESIGN
  