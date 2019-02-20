## List of Objectives Identified

* Stable.
* Light weight.
* Withstand vibration.
* Well insulated.
* Easy to use.


## Weight-age of stated objectives

|Objectives| Weight-age|
|-|-|
|stable|7|
|safety|9|
|Light Weight|6|
|Insulated|8|
|Easy to use|5|

## PUGH CHART

objective|design1|design2|design3|design4
-|-|-|-|-
Insulated|datum|+|+|++
stability|datum|+|0|0
lightweight|datum|--|+|+
safety|datum|--|+|++
easy to use|datum|-|--|+
+score|datum|15|23|45
-score|datum|35|10|0
total|datum|-20|13|45

## concept design.

design 4.
## Justification : 
design no.|objectives|given score|justification
-|-|-|-
1|insulated|0|datum
-|stability|0|datum
-|lightweight|0|datum
-|safety|0|datum
-|easy to use|0|datum
2|insulated|+| the design is well insulated
-|stability|+|it is stable
 -|lightweight|-|as it uses heavy machinery it will not be lightweight
 -|safety|--|the machine uses laser for cutting hance it will not be safe for common people
 -|easy to use|-|it will not be esy to assemble and use laser.
3|insulated|+|it is well insulated
 -|stability|0|it will be stable
 -|lightweight|+| the machine will be light weight as all components are light weight.
-|safety|++|the machine will be very safe for use. 
-|easy to use|+|as it is manullly operatd it will be easy to use
4|insulated|++|the machine is  well insulated.
 -|stability|0|As it is using motors and shfts it may be slightly unstable.
 -|lightweight|+|the machine is lightweight
 -|safety|++|As it is automated there is less chance of shock and cutting by blades.
 -|easy to use|+|It will be preprogrammed input so it will be easy to use



## **Clustering of sub-function and functions into sub system in glass box**
![screenshot 19](https://user-images.githubusercontent.com/46972111/52918371-2be46500-331c-11e9-9224-3df8ada155dc.png)

## Functional Tree vs Component Hierarchy

|-|Functions|Components|
|-|-|-|
1|Paper input and processing|Paper storage space|
|2|Movement of the blade|Horizontal gear system|
|3|Choosing Design|switches|
|4|Storage|Rectanglaur|
|5| Indication| LED |
|6| Cleaning| Brush |

 

## Identified Sub System List

|SI.No| Sub System Name|
|-|-|
|1|Input System|
|2|Paper Storage System|
|3|Paper cutting System|
|4|Cleaning System|

## System Interaction Details Table
             Sub System 1(Input System)
|-|pape storage system|pape cutting system|cleaning system
|-|-|-|-|
|Energy Interaction|0|0|0|
|Data Interaction|0|1|0|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|0|

           Sub System 2(Paper storage system)
|-|input system|cutting system|cleaning system|
|-|-|-|-|
|Energy Interaction|0|1|0|
|Data Interaction|1|0|0|
|Material Interaction|0|1|0|
|Spatial Interaction|0|0|0|

          Sub System 3(Paper cutting system)
|-|Input System |storage System|cleaning System |
|-|-|-|-|
|Energy Interaction|0|0|0|
|Material Interaction|0|1|1|
|Data Interaction|1|0|0|
|Spatial Interaction|0|1|0|


