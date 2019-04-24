# **Identified and Prioritized Objectives**

1. Serve the purpose
2. User-Friendly
3. Storage
4. Portable

# **Weightage given to the Objectives**

SL.NO| Objectives | Weightage |
---|------------|----------|
1|Serve the purpose | 9 |
2|User-Friendly | 7 |
3|Storage | 6 |
4|Portable| 5 |

# **PUGH Chart**

|Objectives | Weightage  |Design 1 |Design 2 |Design 3 |Design 4|
|---|---|---|---|---|---|
| Serve the purpose  | 9  | - | -  | Datum  | --  |
| User-Friendly | 7 |  + |  + | Datum  | 0  |
| Storage  | 6 | ++ |  + | Datum  | - |
| Portable |  5 | +  | + | Datum  | +  |
| + Score  |   | 24  | 18 |  0 | 5  |
| - Score |   |  9 | 9 | 0  |  24 |
| Total  |   |  15 | 9 |  0 | -19 |

# **Justification**

| Design No  | Objective  | Score given  |  Justification |
|---  |-----------|--|---|
| 1  | Serve the purpose  | -9  | Bucket arm offers more precision in excavation and dumping |
|   | User-Friendly  | 7  | Simpler control system |
|   |  Storage | 12 | Provides Bigger Storage Space |
|   | Portable  | 5  |  Takes up less space |
| 2  | Serve the purpose  | -9 |  Rotating wheel isn't as efficient in excavation and dumping |
|   |  User-Friendly | 7 | Easier mechanism and Simple control system  |
|   |  Storage | 6 |  Provides more storage Space |
|   | Portable  |  5 | Smaller and more rugged |
| 3  | Serve the purpose |   |  - |
|   | User-Friendly |   | - |
|   | Storage |   | - |
|   | Portable |   | - |
| 4 | Serve the purpose | -18 |  Storage and dumping is lot more complicated |
|   | User-Friendly  | 0 | Complicated control system |
|   | Storage  | -6  |  It's difficult to store and storage space is less |
|   | Portable | 5 | Takes up less space |

_**The Selected Design is Design 1**_

***


# **Selected Design**

![Usercase](https://user-images.githubusercontent.com/46968948/53160971-09d63580-35ef-11e9-8698-643725fde43d.jpg)

# **Clustering of Functions into Sub-Systems**

![subsystem](https://user-images.githubusercontent.com/46971672/53160747-946a6500-35ee-11e9-8d92-6b9e923e6b7e.PNG)

## **Subsystems Identified**

* Movement of Bot
* Obstacle Sensing and Arm Movement Unit
* Excavation and Storage Unit

# **Component Hierarchy**

![archiedit](https://user-images.githubusercontent.com/46971672/56680237-81563d00-66e4-11e9-8771-a3157645ebef.PNG)


## **Interaction between Subsystems**

1. **Movement of Bot**

|        | Obstacle Sensing and Arm  movement unit | Excavation and Storage Unit|
|--------|--------------------|--------|
|Material| 0 | 0  |
|Data  | 1  |  0  |
|Energy |  0  |  0 |
|Spatial arrangement| 1  |   1  |

**Justification**

Movement of Bot--->Obstacle Sensing and Arm movement unit(Data) : Indication if there is any obstacle and movement accordingly.

Movement of Bot--->Obstacle Sensing and Arm movement unit(Spatial Arrangement): Both the units are Physically connected.

Movement of Bot--->Excavation and Storage Unit(Spatial Arrangement): Both the Units are interconnected.

2. **Obstacle Sensing and Arm  movement unit**

|       |Movement of Bot |Excavation and Storage Unit|
|-------|-----------|--------------------|
|Material| 0  |  1 |
|Data |  1  |  0 |
|Energy | 0  |  0 |
|Spatial arrangement| 1  |  1 |

**Justification**

Obstacle Sensing and Arm movement unit--->Excavation and Storage Unit(Material): Indication if there is any obstacle and movement accordingly.

Obstacle Sensing and Arm movement unit--->Movement of Bot(Data): Indication if there is any obstacle and movement accordingly.

Obstacle Sensing and Arm movement unit--->Movement of Bot(Spatial Arrangement): Both the units are interconnected.

Obstacle Sensing and Arm movement unit--->Excavation and Storage Unit(Spatial Arrangement): Units are physically connected.

3. **Excavation and Storage Unit**

|      |Movement of Bot |Obstacle Sensing and Arm movement Unit|
|------|------------|----------------------|
|Material |  0 |  1 |
|Data |  0  |  0  |
|Energy |  0 |  0 |
|Spatial arrangement|   1 |  1  |

**Justification**

Excavation and Storage unit--->Obstacle Sensing and Arm  movement unit(Material): Excavated load is kept in storage unit with the movement of Arm.

Excavation and Storage Unit--->Obstacle Sensing and Arm  movement unit(Spatial Arrangement):  Both the units are interconnected.

Excavation and Storage Unit--->Movement of Bot(Spatial Arrangement): Units are physically connected.


