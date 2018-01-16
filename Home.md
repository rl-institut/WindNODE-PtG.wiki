# ---Documentation for "windnode_dp_ptg_prignitz"---

##  1) Restrictive area (here: environment.windnode_ptg_prignitz)

## Format:
- GIS-shapefile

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
--> create table for insertion of restrictive and selective area
--> insert data on restrictive area into table on restrictive and selective area
--> buffer (here: 1 m for Polygons, 50 m for Points and Lines)
--> combine
--> optional:


2) Selective area

Format:
- GIS-shapefile

Needed information:
- geometry

Needed components:
- gasgrid
- pv powerplants
- wind powerplants

Proceeding:
--> insert data on selective area into table on restrictive and selective area
--> buffer (here: 5 km for gasgrid, 1 km for pv and wind power plants)
--> optional: calculate PV and wind capacity


3) CO2-sources (here: environment.windnode_ptg_co2_prignitz)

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
--> create table for insertion of CO2-sources
--> insert data on CO2-sources into table on CO2-sources
--> check if CO2-sources are suitable:
	Step 1: Check if CO2 source is in restrictive area
	Step 2: Check if CO2 source is within 5 km radius of gasgrid
	Step 3: Check if CO2 source is within 1 km radius of pv or wind power plants
--> calculate CO2-potential (if necessary)
--> calculate electrical capacity for electrical PtG capacity
	(choose adequate value for full load hours, here: 2500, 4000 and 5500)
--> optional: calculate shortest distance CO2-source to gas grid


4) Scaling (not in script)Welcome to the WindNODE-PtG wiki!