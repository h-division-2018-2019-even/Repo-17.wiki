# **Identified and Prioritized Objectives**

1. Efficient
2. User-Friendly
3. Affordable
4. Storage
5. Portable

# **Weightage given to the Objectives**

SL.NO| Objectives | Weightage |
---|------------|----------|
1|Efficient   | 9 |
2|User-Friendly | 7 |
3|Affordable | 6 |
4|Storage| 5 |
5|Portable | 4 |

# **PUGH Chart**

|Objectives | Weightage  |Design 1 |Design 2 |Design 3 |Design 4|
|---|---|---|---|---|---|
| Efficient  | 9  |  - | -  | Datum  | --  |
| User-Friendly | 7 |  + |  + | Datum  | 0  |
| Affordable  | 6 | ++ |  + | Datum  | - |
| Storage  |  5 | +  | + | Datum  | -  |
| Portable  |  4 |  ++ |  + | Datum   |  + |
| + Score  |   | 32  | 22 |  0 | 4  |
| - Score |   |  9 | 9 | 0  |  29 |
| Total  |   |  23 | 13 |  0 | -25 |

# **Justification**

| Design No  | Objective  | Score given  |  Justification |
|---  |-----------|--|---|
| 1  | Efficient  | -9  | Bucket arm offers more precision in excavation and dumping |
|   | User-Friendly  | 7  | Simpler control system |
|   | Affordable  | 12  | Uses Less Resources and Simpler Mechanism |
|   |  Storage | 5  | Provides Bigger Storage Space |
|   | Portable  | 8  |  Takes up less space |
| 2  | Efficient  | -9 |  Rotating wheel isn't as efficient in excavation and dumping |
|   |  User-Friendly | 7 | Easier mechanism and Simple control system  |
|   | Affordable  |  6 | Uses Less resources and doesn't require much maintenance |
|   |  Storage | 5  |  Provides more storage Space |
|   | Portable  |  4 | Smaller and more rugged |
| 3  | Efficient |   |  - |
|   | User-Friendly |   | - |
|   | Affordable |   | - |
|   | Storage |   | - |
|   | Portable |   | - |
| 4 | Efficient  | -18 |  Storage and dumping is lot more complicated |
|   | User-Friendly  | 0 | Complicated control system |
|   | Affordable  | -6 | Earth Auger is an expensive component |
|   | Storage  | -5  |  It's difficult to store and storage space is less |
|   | Portable | 4 | Takes up less space |

_**The Selected Design is Design 1**_

***


# **Selected Design**

![Usercase](https://user-images.githubusercontent.com/46968948/53160971-09d63580-35ef-11e9-8698-643725fde43d.jpg)

# **Clustering of Functions into Sub-Systems**

![systems](https://user-images.githubusercontent.com/46971672/52912522-780db600-32d8-11e9-8de8-fa4e193d8768.PNG)

## **Subsystems Identified**

* Power unit
* Excavation and Storage Unit
* Obstacle Sensing Unit

# **Component Hierarchy**

![component hierarchy](https://user-images.githubusercontent.com/46971672/53102269-52d7ac80-3551-11e9-9d1d-e3c74dee40e2.PNG)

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




