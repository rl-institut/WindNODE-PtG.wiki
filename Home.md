##  Documentation for "windnode_dp_ptg_prignitz"

###  1) Restrictive area (here: environment.windnode_ptg_prignitz)

Format:
* GIS-shapefile

Needed information:
- geometry

Needed components:
- nature reserves 
- nature parks (only core areas)
- natura 2000 areas
- natural monuments
- water reserves
- floodwater retention areas
- protected landscape elements
- already used areas
- areas with unsuitable slopes (here: irrelevant)

Proceeding:
1. create table for insertion of restrictive and selective area
2. insert data on restrictive area into table on restrictive and selective area
3. buffer (here: 1 m for Polygons, 50 m for Points and Lines)
4. combine


### 2) Selective area

Format:
- GIS-shapefile

Needed information:
- geometry

Needed components:
- gasgrid
- pv powerplants
- wind powerplants

Proceeding:
1. insert data on selective area into table on restrictive and selective area
2. buffer (here: 5 km for gasgrid, 1 km for pv and wind power plants)
3. optional: calculate PV and wind capacity


###  3) CO2-sources (here: environment.windnode_ptg_co2_prignitz)

Format:
- GIS-shapefile

Needed information:
- geometry (locations should be accurate in order to get valid results!)
- yearly CO2-volume (can be calculated via yearly electricity production via average full load hours)

Needed components:
- biogas plants
- sewage plants
- landfill plants
- industrial plants

Proceeding:
1. create table for insertion of CO2-sources
2. insert data on CO2-sources into table on CO2-sources
3. check if CO2-sources are suitable:
* Step 1: Check if CO2 source is in restrictive area
* Step 2: Check if CO2 source is within 5 km radius of gasgrid
* Step 3: Check if CO2 source is within 1 km radius of pv or wind power plants
4. calculate CO2-potential (if necessary)
5. calculate electrical capacity for electrical PtG capacity
	(choose adequate value for full load hours, here: 2500, 4000 and 5500)
6. optional: calculate shortest distance CO2-source to gas grid


###  4) Scaling (not in script)

### Graphical representation of process:

![](https://user-images.githubusercontent.com/34476533/35046276-c6478168-fb96-11e7-830e-6338220966ea.png)