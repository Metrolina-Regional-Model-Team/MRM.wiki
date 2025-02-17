# Modifying TAZs and MasterLinks
This page explains the steps involved in editing and preparing the data for creating application scenarios. The majority of the model application scenarios involve: 

* Adjusting socioeconomic data, and/or 
* Modifying the model network 

The steps are explained from the perspective of a model user and hence outline the steps that are typically used for scenario analysis such as adding/removing roadways, managing projects for horizon years, adjusting socioeconomic data, etc. 

## Modifying Socioeconomic Data 
The land use data can be edited manually by opening the land use file (example, SE_2025.bin” for 2025) in TransCAD, saving a copy of the file and identifying it as an alternative land use file, and modifying the data in the alternative land use file as needed. For example, you might want to test an alternative in which a zone becomes heavily populated. To change the information, find the TAZ and change the appropriate data to the new numbers and save the updated file, example “SE_2025_TAZXXXX.bin”.

## Modifying TAZs 
A typical model application scenario involving TAZ modification may include aggregating or splitting existing TAZs. Before commencing with any modification, create a copy of the existing files.

### TAZ Files
Any change in the TAZ structure would require modifications to the following seven files: 

> 1. TAZ file “tazXXXX.dbd” located under C:\MRM22\TAZ 

> 2. TAZ file “tazXXXX_noExtSta.dbd” located under C:\MRM22\TAZ 

> 3. The master network file MasterLinks.dbd under “C:\MRM\MasterNet” 

> 4. The socioeconomic data file located in the land use folder under the horizon year folder. For example, the land use file for 2025 would be “SE_2025_TAZXXXX.bin” located under “C:\MRM22\2025\landuse\” 

> 5. The file “TAZNeighbors_Pct.ASC” located under “C:\MRM22\TAZ” also needs to be updated with the new modified TAZ structure. 

> 6. The file “TAZ_ATYPE_template.dbf” located under C:\MRM22\MS_Control_Template needs to be updated for parking cost and CBD definition for mode choice. 

> 7. The file “PUMAequi.prn” file located under C:\MRM22\TAZ 

The steps below explain the process for making a TAZ file modification: 

### TAZ Modification Steps
> 1. Archive a copy of files 1-7. described above using the archiving feature in TransCAD
  
> 2. Make the required geographic edits to the archived copy of “tazXXXX.dbd” file (splitting into smaller zones or aggregating into larger zones) using the “Map Editing” tool under Tools-> Map Editing->Toolbox. Ensure the attributes in modified TAZ file are appropriately filled (see table 3 for descriptions). Please note: All internal TAZ numbers should be less than 12000. All external TAZ numbers should be greater than 12000. The range of acceptable TAZ numbers by county is shown below. 

| State Code | County Code | County Name | Range of TAZ's |
|-------------|-------------|-------------|----------------|
| 37          | 07          | Anson       | X-XXXX         |
| 37          | 25          | Cabarrus    | 1-999          |
| 37          | 35          | Catawba     | 6500-6999      |
| 37          | 45          | Cleveland   | 4001-4999      |
| 37          | 71          | Gaston      | 2001-2999      |
| 37          | 97          | Iredell     | 5001-5999      |
| 37          | 109         | Lincoln     | 6001-6499      |
| 37          | 119         | Mecklenburg | 10001-11999    |
| 37          | 159         | Rowan       | 1001-1999      |
| 37          | 167         | Stanly      | 8001-8999      |
| 37          | 179         | Union       | 9001-9999      |
| 45          | 57          | Lancaster   | 7001-7999      |
| 45          | 91          | York        | 3001-3999      |
|             |             | External Stations | >12001       |

> 3. Sort the modified TAZ file dataview by “TAZ” in ascending order. Fill “SEQ” with sequential numbers  

> 4. Beginning with 1. Export the modified TAZ file to a standard geographic file with the ID Field set to “SEQ”. Save the standard geographic file using a similar naming convention (note that XXXX is the total number of zones). 

> 5. Make a selection set of the internal zones and export them, saving the file with a naming convention similar to “tazXXXX_noExtSta.dbd”. 

> 6. With the new modified TAZ structure, the master network will also have to be modified to match the new TAZ structure. TAZs that were split or disaggregated need new centroids and TAZs that were aggregated need centroid connectors removed. See section below on how to modify centroid connectors in the model network. 

> 7. The new modified TAZ structure requires the land use file also be appropriately modified. Modify the copy of the land use file i.e. add or remove TAZ information and reallocate the household & employment data to match the new TAZ structure. Save the modified land use file with the “TAZ” field sorted in ascending order. Fill the SEQ field with sequential numbers beginning with 1. 

> 8. Update file “TAZNeighbors_Pct.ASC” located under “C:\MRM\TAZ” with the new TAZ structure. Go to Model Tools >Run TAZ Neighbors(zone_pct). (This is not available yet)

> 9. Under “TAZ file” navigate to the modified TAZ files, select it and click ok. Then click “Run TAZ Neighbors”. This step takes a few hours to run and creates an updated “TAZNeighbors_Pct.ASC”. (This is not available yet)

> 10. Ceate \MS_Control_Template\TAZ_ATYPE_template.dbf. This file is the basis for parking cost and CBD definition for mode choice. The mode choice CBD is not the same as that calculated in the AreaType. 

> 11. PUMAequiv.bin  - With the new TAZ, the “PUMAequiv.bin.prn” file in the TAZ folder needs to be updated. 

## Modifying MasterLinks
The Master Links include all the existing and future planned projects in the study area. This also captures all the attributes necessary for creating the scenario network (capacity, speeds, lane configuration etc.). The model uses three files to create a scenario network; the official master network, a project list providing details of the project and build year, and a toll data file that contains the toll facilities and the toll rates. The master network database has over 200 attributes that code the unique features of each link. The attributes need to be appropriately modified for creating scenario-specific files. 

### Adding New Centroid Connectors 
Anytime the TAZ zone structure is modified, the centroid connectors of the master network have to be appropriately modified. Newly created zones require new connectors, while zones that no longer exist (because they were deleted or aggregated) require that the corresponding existing connector be deleted. To do this, follow the steps below: 

> 1. Create a copy of the master network

> 2. Add all the appropriate centroid connectors and code them appropriately (use Table 27 as a guide) 

> 3. Open the network in TransCAD & turn the node layer on. 

> 4. Change the working layer to “Master Endpoints”.

> 5. Open the “Master Endpoints” dataview and add a new column called “New ID”. 

> 6. Copy the “ID” values to “New ID”.  

> 7. Change the values in the “New ID” field for the new TAZs. See Table 22 to understand the numbering convention. 
 
> 8. Under the “Centroid” column enter “1” for the new TAZs and “2” for external stations. 
 
> 9. Close the data view and change the working layer to “Master Network”. Select Tools->Export. 

> 10. Select “Standard Geographic File” under the “To” pull down menu and change the value in the “Node ID Field” to “New ID” (as shown in Figure 56). Click “OK”. The “Save as” window will open. Navigate to the location where the files need to be saved and click “Save”. 

The master network is now modified. 

