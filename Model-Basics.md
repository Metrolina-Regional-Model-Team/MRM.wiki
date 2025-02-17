# Model Area
The MRM covers 13 counties in the bi-state region of North and South Carolina. These include the counties of Anson, Cabarrus, extreme southeastern Catawba, Cleveland, Gaston, Iredell, Lincoln, Mecklenburg, Rowan, Stanly, and Union in North Carolina, and the northern panhandle of Lancaster County and York County in South Carolina. 

(Insert Metrolina Regional Model Map)

# TAZs and SE Data
## Traffic Analysis Zones
The Traffic Analysis Zone (TAZ) layer is the geographic layer to which all socioeconomic data is aggregated for the model region. Each TAZ is identified by a unique TAZ ID number, organized by county, that can be joined with a socioeconomic database.

## Socioeconomic Data
Socioeconomic (SE) or land use data is a primary an input into the travel demand model. The socioeconomic database contains all of the demographic and employment data needed for Trip Generation, including estimates of population, households, employment, and student enrollment. 

| Field     | Description |
|:----------|:-----------|
| **TAZ** | Modeled Traffic Analysis Zone |
| **HH** | Number of households in TAZ |
| **POP** | Total population in TAZ |
| **POP_HHS** | Household population in TAZ |
| **POP_GRP** | Group quarters population in TAZ |
| **MED_INC** | Median HH income in TAZ |
| **LOIND** | Number of manufacturing, industrial, warehouse, rail transportation, water transportation, pipeline transportation, wholesale, and utilities employees (NAICS) |
| **HIIND** | Number of construction, communication, waste management, postal service, air transportation, and truck transportation employees (NAICS) |
| **RTL** | Number of retail employees (NAICS) |
| **HWY** | Number of highway retail employees (NAICS) |
| **LOSVC** | Number of low visitor service employees (NAICS) |
| **HISVC** | Number of high visitor service employees (NAICS) |
| **OFFGOV** | Number of office and government employees (NAICS) |
| **EDUC** | Number of school, college, and university employees (NAICS) |
| **STU_K8** | Number of pupils in public/private kindergarten, elementary, and middle schools |
| **STU_HS** | Number of pupils in public/private high schools |
| **STU_CU** | Number of pupils in public/private colleges and universities |
| **TOTEMP** | Total employees (sum of LOIND, HIIND, RTL, HWY, LOSVC, HISVC, OFFGOV, EDUC) |
| **DORM** | "1" indicates dorms are in the TAZ |
| **STCNTY** | State and County FIPS code |
| **AREA** | GIS calculated TAZ area (sq miles) |
| **SEQ** | Sequential TAZ numbering for mode split model |
| **AREA_LU** | Partner-reported TAZ area (sq miles), excluding water bodies |
| **DISTRICT** | TAZs grouped into sub-county districts (used in 2002 & 2010 SE employment reconciliation); STCNTY concatenated with sequenced numbers |

The SE data is aggregated at the TAZ level as TAZs are the geographic basis for the land use component of the model. MRM25v1.0 has 3,805 internal TAZs, each connected to the highway networks by centroid connectors. The TAZ boundaries were developed based on the 2020 US Census block data. Population, households, employment, and student enrollment is collected, projected, and allocated at the TAZ level.  

This data is compiled in the land use file for each horizon year. 

# Highway Network

# Transit Route System