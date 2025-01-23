# Model Area
The MRM covers 13 counties in the bi-state region of North and South Carolina. These include the counties of Anson, Cabarrus, extreme southeastern Catawba, Cleveland, Gaston, Iredell, Lincoln, Mecklenburg, Rowan, Stanly, and Union in North Carolina, and the northern panhandle of Lancaster County and York County in South Carolina. 

(Insert Metrolina Regional Model Map)

# TAZs and SE Data
## Traffic Analysis Zones
The Traffic Analysis Zone (TAZ) layer is the geographic layer to which all socioeconomic data is aggregated for the model region. The TAZ structure of MRM25v1.0 consists of 3,896 zones, including 3,805 internal zones and 91 external stations. Each TAZ is identified by a unique TAZ ID number, organized by county, that can be joined with a socioeconomic database.

(Insert Map of TAZ's)

(Insert link to table showing numbering scheme)

(Consider removing of significantly shortening) The Metrolina TAZ layer numbering scheme places internal TAZs at the beginning of the numbering sequence, followed by external TAZs and then network nodes. Internal TAZ numbers begin with a network node ID of 1 (matching the “TAZ” field in the TAZ layer), external TAZ numbers begin with 12,001, and network node numbers start at 13,001. With this internal TAZ numbering range there are enough numbers available to have a unique set of TAZ numbers for each county if subarea analysis is desired. The field attributes of the TAZ structure can be viewed here: 

(Insert link to attribute table). 

## Socioeconomic Data
Socioeconomic (SE) or land use data is a primary an input into the travel demand model. The SE data consists of estimates of population, households,  employment, and student enrollment. Existing and projected land uses are important inputs to the Metrolina Regional Model due to the symbiotic relationship between land use and travel demand. Details on the SE development and projections for MRM25v1.0 can be found here:

(insert link to documentation)

The SE data is aggregated at the TAZ level as TAZs are the geographic basis for the land use component of the model. MRM25v1.0 has 3,805 internal TAZs, each connected to the highway networks by centroid connectors. These TAZs were originally developed from the 2010 2020 US Census block data. Population, households, employment, and student enrollment is collected, projected, and allocated at the TAZ level. 

# Highway Network

# Transit Route System