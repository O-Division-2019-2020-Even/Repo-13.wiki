# # # Conceptual Design and Product Architecture

|Sl no|Functioms|
|-----|---------|
|1|On-off system|
|2|Sense the tape|
|3|Place the tape|
|4|Hold the tape|
|5|Dispense the tape|
|6|Cutting the tape|
|7|Alert signal when tape gets over|
|8|Indicate process completion|

# Product architecture

## Function tree

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/ss.JPG)


## Clustering

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/ssss.JPG)

## Morphological chart

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/222.PNG)

## Design 1


![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/WhatsApp%20Image%202020-02-05%20at%207.10.35%20PM.jpeg)

## Design 2

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/rehaman%202.JPG)

## Design 3

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/rehaman.JPG)


# Design 4

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/WhatsApp%20Image%202020-02-05%20at%209.11.47%20PM.jpeg)

# Identified and Prioritized Objectives

1.Safety


2.User friendly


3.Cost


4.Portability



# Weightage for stated objectives

|Objectives|Weightage|
|----------|---------|
|Safety|7|
|Portability|8|
|cost|4|
|User friendly|6|

# PUGH CHART

|Objectives|Design 1|Design 2|Design 3|Design 4|
|----------|--------|--------|--------|--------|
|Safety|Datum|+|+|-|
|Portability|Datum|--|--|-|
|Cost|Datum|--|--|+|
|User friendly|Datum|++|+|-|
|+ score|0|19|13|4|
|- score|0|24|24|21|
|Total|0|-5|-11|-17|


# JUSTIFICATION

|Design idea no|Objectives|score given|justification|
|--------------|----------|-----------|-------------|
|2|Safety|+|It is fully automatic,no work is required from human|
||Portability|--|Due to heavy weight and sensitivity of the machine,portable of the machine is not possible|
||Cost|--|Materials are costly|
||User friendly|++|Due to less human work it is user friendly|
|3|Safety|+|It is fully automatic,no work is required from human|
||Portability|--|It is heavy weight and fixed|
||cost|--|Due to highly advanced technology|
||User friendly|+|Due to less human work it is user friendly|
|4|Safety|-|Due to some human manual work,there is chance of getting hurt|
||Portability|-|The machine is fixed|
||Cost|+|Due to semi automatic costlier parts are not required|
||User friendly|-|Since the machine is semi automatic there is a chance of getting hurt|



# Bill of Materials 

|Slno|Material with which the part is made up of|specification of the part|Quantity required|fabrication process if needed|
|----|------------------------------------------|-------------------------|-----------------|----------------------------|
|1|Casing|Foam sheet|(10×10×10)cm|4|cutting and bending|
|2|Blades|Metal|15 cm long,2cm wide,1cm thick|3|cutting|
|3|Housing for micro controller|Foam sheet|(10×10)cm|1|| |
|4|Dc geared motor|-|12v,60rpm|2|-|
|5|Micro controller|Arduino mega|At2560|1|-|
|6|IR sensor|-|Sense the tape|1|-|
|7|Spur Gears|Fiber|Rotating|3|-|

# Flow chart

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/123456789.PNG)

# Cricuit diagram

![](https://github.com/O-Division-2019-2020-Even/Repo-13/blob/master/WhatsApp%20Image%202020-04-18%20at%207.47.12%20AM.jpeg)

# Function specification

|sl no|fumction|Specification|
|-----|--------|-------------|
|1|dispensing tape|when the button is pressed|
|2|cutting the tape|when button ispressed|