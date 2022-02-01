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
|user friendly|9|+|+|+|0|datum|
|semiautomatic|7|+|-|+|+|datum|
|light weight|6|-|+|0|+|datum|
|portable|5|--|++|+|+|datum|
|score(+)| |16|25|21|18|27|
|score(-)| |16|7|0|0|0|
|total| |0|18|21|18|27|
## 5.1 JUSTIFICATIONS FOR THE SCORE GIVING
### DESIGN 1
|OBJECTIVES|SCORE ALLOCATED|JUSTIFICATION FOR SCORE|
|----------|---------------|-----------------------|
|User friendly|+|can take input and draw|
|Semiautomatic|+|manual refill and automatically dispense rangoli|
|Light weight|-|metal parts are used hence machine is heavy|
|Portable|--|it has belt mechanism hence it is not portable|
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
|User friendly|+| the design can be operated easily by user|
|Semiautomatic| +|manual refill and dispense rangoli automatically|
|light weight|0| it is heavy compared to datum|
|portable| +| the design have wheels ,it is portable|
### DESIGN4
|OBJECTIVES|SCORE ALLOCATED|JUSTIFICATION FOR SCORE|
|----------|---------------|-----------------------|
|User friendly|0|the design can be operated as similar as datum|
|Semi automatic|+|manual refill |
|Light weight|+|it doesn't made up of heavy parts hence it is lightweight|
portable|+|it has wheels hence it is portable|
### DESIGN5
|OBJECTIVES|SCORE ALLOCATED|JUSTIFICATION FOR SCORE|
|----------|---------------|-----------------------|
|User friendly|+|reference|
|semiautomatic|+|reference|
|light weight|+|reference|
|portable|+|reference
## 5.2 SELECTED DESIGN
![Concept selection](https://www.linkpicture.com/q/IMG-20220201-WA0037.jpg)
## 5.3 PRODUCT ARCHITECTURE
|SI.NO|OBJECTIVE OBSERVED|
|-----|------------------|
|1|User friendly|
|2|Semiautomatic|
|3|Lightweight|
|4|Portable|

## 5.4 FUNCTION CLUSTERING
![Function clustering](https://i.postimg.cc/v8c2pGpL/Server-Network-Diagram.jpg)
## 5.5 INTERACTION BETWEEN SUBSYSTEM
|SI.NO|SUBSYSTEM|
|-----|---------|
|1| Rangoli design|
|2|Movement|
|3|Indication|
|4|Storage|

|Rangoli design|Movement|Indication|Storage|
|--------------|--------|----------|-------|
|Material|No|No|N0|
|Data|No|Yes|Yes|
|Spatial|Yes|Yes|Yes|

|Movement|Rangoli design|Indication|Storage|
|--------|--------------|----------|-------|
|Material|No|Yes|No|
|Data|No|Yes|Yes|
|Spatial|Yes|Yes|Yes|

|Indication|Movement|Rangoli design|Storage|
|--------|--------|----------------|-------|
|Material|No|No|Yes|
|Data|Yes|Yes|No|
|Spatial|Yes|Yes|Yes|

|Storage|Indication|Movement|Rangoli design|
|-------|----------|--------|--------------|
|Material|No|No|Yes|
|Data|Yes|Yes|No|
|Spatial|Yes|Yes|Yes|
