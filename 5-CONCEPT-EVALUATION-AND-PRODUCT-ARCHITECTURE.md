 ## Assign weights for objectives  
|OBJECTIVES|WEIGHTS|
|----------|-------|
|User friendly|9|
|semi automatic|7|
|light weight|6|
|portable|5|
## PUGH CHART
|DESIGN OBJECTIVES|WEIGHTS|DESIGN1|DESIGN2|DESIGN3|DESIGN4|DESIGN5|
|-----------------|-------|-------|-------|-------|-------|-------|
|user friendly|9|datum|-|0|-|-|
|semiautomatic|7|datum|--|+|+|+|
|light weight|6|datum|+|+|-|++|
|portable|5|datum|++|+|+|-|
|score(+)| |27|16|18|12|19|
|score(-)| |0|-23|0|-15|-14|
|total| |27|-7|18|-3|5|
## 5.1 JUSTIFICATIONS FOR THE SCORE GIVING
### DESIGN 1
|OBJECTIVES|SCORE ALLOCATED|JUSTIFICATION FOR SCORE|
|----------|---------------|-----------------------|
|User friendly|Datum|Reference|
|Semiautomatic|Datum|Reference|
|Light weight|Datum|Reference|
|Portable|Datum|Reference|
### DESIGN 2
|OBJECTIVES|SCORE ALLOCATED|JUSTIFICATION FOR SCORE|
|----------|---------------|-----------------------|
|User friendly|-|The design is operated through wireless and phone applications and it is complicated to use compared to datum|
|Semiautomatic|--|This design is automatic|
|Light weight|+|made up of lightweight parts hence it is light weight |
|portable|++|design is light weight and has wheels hence it is portable|
### DESIGN3
|OBJECTIVES|SCORE ALLOCATED|JUSTIFICATION FOR SCORE|
|----------|---------------|-----------------------|
|User friendly|0| the design can be operated easily as datum|
|Semiautomatic| +|manual refill and dispense rangoli automatically|
|light weight|+| haven't made up of heavy parts , hence it is light weight|
|portable| +| the design have wheels ,it is portable|
## 5.2 SELECTED DESIGN
![selected design](https://www.linkpicture.com/q/IMG-20220122-WA0000.jpg)
## 5.3 PRODUCT ARCHITECTURE
|SI.NO|OBJECTIVE OBSERVED|
|-----|------------------|
|1|User friendly|
|2|Semiautomatic|
|3|Lightweight|
|4|Portable|

## 5.4 FUNCTION CLUSTERING
![Function clustering](https://i.postimg.cc/wMT7RKGH/Server-Network-Diagram-4.jpg)
## 5.5 INTERACTION BETWEEN SUBSYSTEM
|SI.NO|SUBSYSTEM|
|-----|---------|
|1| Rangoli making|
|2|Movement|
|3|Indication|
|4|Casing|

|Rangoli making|Movement|Indication|Casing|
|--------------|--------|--------|------|
|Material|No|Yes|Yes|
|Data|No|Yes|No|
|Spatial|Yes|Yes|Yes|

|Movement|Rangoli making|Indication|Casing|
|--------|--------------|--------|------|
|Material|No|Yes|Yes
|Data|No|Yes|No|
|Spatial|Yes|Yes|Yes|

|Indication|Movement|Rangoli making|Casing|
|--------|--------|--------------|------|
|Material|No|Yes|No|
|Data|Yes|Yes|No|
|Spatial|Yes|Yes|No|

|Casing|Indication|Movement|Rangoli making|
|------|--------|--------|--------------|
|Material|Yes|No|Yes|
|Data|No|Yes|Yes|
|Spatial|Yes|Yes|Yes|

