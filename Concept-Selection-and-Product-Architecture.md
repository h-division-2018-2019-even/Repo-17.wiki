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

![Usercase](https://user-images.githubusercontent.com/46968948/52910726-d67b6a00-32c1-11e9-8952-a16ae3fbff98.jpg)

# **Clustering of Functions into Sub-Systems**

![subsystem](https://user-images.githubusercontent.com/46971672/53160747-946a6500-35ee-11e9-8d92-6b9e923e6b7e.PNG)

## **Subsystems Identified**

* Movement of Bot
* Obstacle Sensing and Arm Movement Unit
* Excavation and Storage Unit

# **Component Hierarchy**

![component](https://user-images.githubusercontent.com/46971672/53162155-6df9f900-35f1-11e9-9a21-629074eea1be.PNG)

## **Interaction between Subsystems**

1. **Power Unit**

|        |  Excavation & Storage Unit |Obstacle Sensing Unit|
|--------|--------------------|--------|
|Material| 0 | 0  |
|Data  | 0  |  0  |
|Energy |  1  |   1 |
|Spatial arrangement| 0  |   0  |

**Justification**

Power unit--->Excavation and Storage Unit(Energy) : Power unit supplies electrical energy to all the components in the excavation and storage unit.

Power unit--->Obstacle Sensing Unit(Energy) : Power unit supplies electrical energy to the IR sensor for sensing obstacles.


2. **Excavation and Storage Unit**

|       |Power Unit |Obstacle Sensing Unit|
|-------|-----------|--------------------|
|Material| 0  |  0 |
|Data |  0  |  1 |
|Energy | 1  |  0 |
|Spatial arrangement| 0  |  0 |

**Justification**


Excavation and Storage unit--->Obstacle sensing unit(Data) : Obstacle sensing unit alerts if any obstacle is present and Excavation unit moves accordingly.

Excavation and Storage unit--->Power unit(Energy) : Excavation and storage unit gets electrical energy from power unit.

3. **Obstacle Sensing Unit**

|      |Power Unit | Excavation and Storage Unit|
|------|------------|----------------------|
|Material |  0 |  0 |
|Data |  0  |  1  |
|Energy |  1 |  0 |
|Spatial arrangement|   0 |  0  |

Obstacle Sensing unit--->Power unit(Energy) : Obstacles sensing unit gets electrical energy from the Power unit.

Obstacle Sensing unit--->Excavation and Storage unit(Data) : Obstacle sensing unit alerts and the working of Excavation and storage unit depends on it.




