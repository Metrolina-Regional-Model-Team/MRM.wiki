This section provides guidance on how users can modify key model components, including Traffic Analysis Zones (TAZ), Socioeconomic (SE) data, and the roadway layer. 
Users will find step-by-step instructions on:
•	Modifying TAZ boundaries and attributes to reflect changes in land use or planning scenarios
•	Updating SE data, such as population, employment, and school enrollment
•	Editing the roadway layer, which includes updates to general network attributes, modifications to toll facilities, adjustments to centroid connectors, and changes to transit routes
The steps outlined below are explained from the perspective of a model user.

# Modifying Socioeconomic Data 
The land use data can be edited manually by opening the land use file (example, SE_2025.bin” for 2025) in TransCAD, saving a copy of the file and identifying it as an alternative land use file, and modifying the data in the alternative land use file as needed. 

# Modifying TAZs 
A typical model application scenario involving TAZ modification may include aggregating or splitting existing TAZs. Geographic edits may be performed on the TAZ layer in TransCAD or by exporting the TAZ Layer as a shapefile and editing it in ArcGIS. Any change in the TAZ structure requires modifications to several files. 

Before making any modifications, create copies of the following seven files:
1. TAZ file “tazXXXX.dbd” located in the TAZ folder
2. TAZ file “tazXXXX_noExtSta.dbd” located in the TAZ folder
3. The master network file MasterLinks.dbd in the MasterNet folder
4. The socioeconomic data file located in the land use folder under the horizon year folder. For example, the land use file for 2025 would be “SE_YEAR_TAZXXXX.bin” located in the LandUse folder 
5. The file “TAZNeighbors_Pct.ASC” located in the TAZ folder also needs to be updated with the new modified TAZ structure. 
6. The file “TAZ_ATYPE_template.dbf” located under in the MS_Control_Template folder needs to be updated for parking cost and CBD definition for mode choice.
7. The file “PUMAequi.prn” file located in TAZ folder

The steps below outline the process for modifying a TAZ file using geographic editing and database modification.

## TAZ Files
Any change in the TAZ structure would require modifications to the following seven files: 

> 1. TAZ file “tazXXXX.dbd” located in the TAZ folder

> 2. TAZ file “tazXXXX_noExtSta.dbd” located in the TAZ folder

> 3. The master network file MasterLinks.dbd under located in the MasterNet folder

> 4. The socioeconomic data file located in the Land Use folder under the horizon year folder. For example, the land use file for 2025 would be “SE_YEAR_TAZXXXX.bin”

> 5. The file “TAZNeighbors_Pct.ASC” located in the TAZ folder needs to be updated with the new modified TAZ structure. 

> 6. The file “TAZ_ATYPE_template.dbf” located in the MS_Control_Template folder needs to be updated for parking cost and CBD definition for mode choice. 

> 7. The file “PUMAequi.prn” file located under located in the TAZ folder

The steps below outline the process for modifying a TAZ file using geographic editing and database modification.

## TAZ Geographic Editing 
> 1. Open the copy of the TAZ layer (TAZXXXX.dbd) in TransCAD.
> 2. Open the Layer Editing Toolbar located under Tools->Editing->Layer Editing Toolbar. 
> 3. Make necessary changes to the TAZs; once edits are complete, see TAZ Database Modification. 

## TAZ Database Modification
  
> 1. Open the TAZ database; fill/edit the attributes, including the state code, county code, and TAZ number. See the below table for the range of TAZ numbers for each county in the region. Please note: All internal TAZ numbers should be less than 12000. All external TAZ numbers should be greater than 12000. The range of acceptable TAZ numbers by county is shown below.

| State Code | County Code | County Name | Range of TAZ's |
|-------------|-------------|-------------|----------------|
| 37          | 07          | Anson       | 8501- 9000     |
| 37          | 25          | Cabarrus    | 1-999          |
| 37          | 35          | Catawba     | 6500-6999      |
| 37          | 45          | Cleveland   | 4001-4999      |
| 37          | 71          | Gaston      | 2001-2999      |
| 37          | 97          | Iredell     | 5001-5999      |
| 37          | 109         | Lincoln     | 6001-6499      |
| 37          | 119         | Mecklenburg | 10001-11999    |
| 37          | 159         | Rowan       | 1001-1999      |
| 37          | 167         | Stanly      | 8001-8500      |
| 37          | 179         | Union       | 9001-9999      |
| 45          | 57          | Lancaster   | 7001-7999      |
| 45          | 91          | York        | 3001-3999      |
|             |             | External Stations | >12001       |

> 2. Sort the modified TAZ file dataview by “TAZ” in ascending order. Fill “SEQ” with sequential numbers

> 3. Beginning with 1. Export the modified TAZ file to a standard geographic file with the ID Field set to “SEQ”. Save the standard geographic file using a similar naming convention (note that XXXX is the total number of zones).

> 4. Make a selection set of the internal zones and export them, saving the file with a naming convention similar to “tazXXXX_noExtSta.dbd”. 

> 5. With the new modified TAZ structure, the master network will also have to be modified to match the new TAZ structure. TAZs that were split or disaggregated need new centroids and TAZs that were aggregated need centroid connectors removed. More information is provided below on how to modify centroid connectors in the model network. 

> 6. The new modified TAZ structure requires the land use file also be appropriately modified. Modify the copy of the land use file i.e. add or remove TAZ information and reallocate the household & employment data to match the new TAZ structure. Save the modified land use file with the “TAZ” field sorted in ascending order. Fill the SEQ field with sequential numbers beginning with 1. 

> 7. Update file “TAZNeighbors_Pct.ASC” located under “C:\MRM\TAZ” with the new TAZ structure. Go to Model Tools >Run TAZ Neighbors(zone_pct). (This is not available yet)

> 8. Under “TAZ file” navigate to the modified TAZ files, select it and click ok. Then click “Run TAZ Neighbors”. This step takes a few hours to run and creates an updated “TAZNeighbors_Pct.ASC”. (This is not available yet)

> 9. Ceate \MS_Control_Template\TAZ_ATYPE_template.dbf. This file is the basis for parking cost and CBD definition for mode choice. The mode choice CBD is not the same as that calculated in the AreaType. 

> 10. PUMAequiv.bin  - With the new TAZ, the “PUMAequiv.bin.prn” file in the TAZ folder needs to be updated. 

All of the files needed to start a model run with the modified structure are now complete. See ["Running  the Model"](https://github.com/Metrolina-Regional-Model-Team/MRM/wiki/2)-Scenarios#running-the-model) run the model with updated TAZ data.

# Modifying the Master Roadway Layer
The Master Roadway Layer contains the existing roadway network and future planned projects for the model region. This also captures all the attributes necessary for creating the scenario network (capacity, speeds, lane configuration etc.). The model uses three files to create a scenario network; the master roadway layer, a project list providing details of the project and build year, and a toll data file that contains the toll facilities and the toll rates. The master roadway layer database contains over 200 attributes that code the unique features of each link. The attributes need to be appropriately modified for creating scenario-specific files. Refer to the detailed table of field attributes, descriptions, and appropriate values. 

Below are the basic steps of editing the necessary layers and files, along with some tips and best practices. 

## Modifying an Existing Network
When modifying the existing network, a model user may have to modify the geographic layer, and/or the database attributes. The following section outlines geographic edits, including updating attributes, adding, splitting, or merging links, repositioning links, and adding turn prohibitions.

### Geographic Layer Editing
To modify the geographic layer, the model user will use the “Layer Editing” toolbox located under Tools-> Editing-> Layer Editing Toolbar. The user will make the necessary edits to the network. These edits may include one of more of the following: adding new links, splitting or joining links, moving link intersecting locations, importing lines, and adding turn prohibitions. 

![image](https://github.com/user-attachments/assets/a2b80a2c-f6dd-45e3-8b00-b420283f4fb8)
![image](https://github.com/user-attachments/assets/3e3f59da-0e87-40ab-aa9d-b4b2cf9f7eda)


### Link Attribute Editing
Once the geographic layers edits are completed the user must update the link database to ensure the fields are correctly filled. To edit link attributes, use the info tool to click on a link – this will open a window displaying the link attributes. Alternatively, right click on the layer in the display manager and select open new dataview. This will open the entire link database, which is preferred for editing attributes for multiple links at once. 

#### Critical Attributes
Listed below are the attributes which must be filled properly for the model to run through initial processing.
-	Direction code (default set to “0”)
-	Anode and Bnode                                                                                                               	
-	Functional Class						
-	Number of lanes by direction							
-	Facility Type
-	Speed Limit		
-	Roadway features (parking, pedestrian activity, development density, driveway density)
-	Land use 			
-	Intersection controls by Anode and Bnode					
-	Intersection turn prohibitions by Anode and Bnode	
-	Number of left/thru/right lanes at intersection by Anode and Bnode 
-	State, County, and TAZ

### Adding New Links
The following steps outline how to add a link to the model network.

> 1. Select “Add Line” in the Layer Editing Toolbox 
> 2. Click on the start location of the new link, this will set the A Node location. Starting on an existing node will attach the new link at that node; starting on an existing link will split the link, creating a new node. 
> 3. Progressively click on the map to set the vertices of the new link. Note that the line geometry can be edited after creating the link by selecting “Modify Line”. 
> 4. Once ready to complete the link, double click to set the B Node. Same principles for existing links and nodes apply as mentioned in Step 2. Select the green light to save edits. You are now ready to fill in the attributes of the new line.

![image](https://github.com/user-attachments/assets/d940e74d-2073-4561-8240-20e473fee82e)

> 5. Fill in the Direction, A Node, and B Node fields.  
> 6. Either manually fill the remaining necessary attributes or copy and paste from an adjacent or comparable link and edit as necessary.

![image](https://github.com/user-attachments/assets/05eb47ef-32f5-4ce6-96ab-a0a4af88268f)


### Splitting Links
The following steps outline how to split a link in the model network.

> 1. Before splitting a link, select “Configure Settings” in the Layer Editing Toolbar; select “Update” under Join/Split Aggregation Method

![image](https://github.com/user-attachments/assets/aa77ed9d-4dd3-401b-a702-a4900fb79955)

> 2. Set the B Node attributes and necessary link attributes (see above) to “Copy”; leave the A Node attributes and non-critical attributes as “Blank”.

![image](https://github.com/user-attachments/assets/a79ff578-05c2-4f81-8161-a4fe314ffe25)

> 3. Select “Modify Line” in the Layer Editing Toolbox; click on the link you wish to split. This will show the line and its vertices.
> 4. Select “Split Line” in the Layer Editing Toolbox; click on the line where you wish to split the link and create a new node. Click the green light to save the edit. 

![image](https://github.com/user-attachments/assets/47792b5e-6b27-4df1-9c21-e993a7e54497)

> 5. Enter/ adjust the field attributes for the new link and adjust them for the old link as necessary. Most critical fields filled automatically if steps 1 and 2 were completed. 

### Joining Links
The following steps outline how to join a link in the model network.
> 1. Select “Join Lines” in the Layer Editing Toolbar.
> 2. Select the link which you wish to retain; the new joined line will have the link ID and attributes of the selected link. If no link is selected, the longer of the two links and its attributes will be retained. 
> 3. Select the node which connects the two links; the node will disappear. Click the green light to save the edits.
> 4. Edit the attributes as necessary.

![image](https://github.com/user-attachments/assets/c718a0d9-0fd7-420b-a3a0-fa6b2ba530b5) 
![image](https://github.com/user-attachments/assets/7bbb82c9-512e-4aab-939b-686c1b1b455b)

### Adding Turn Prohibitions 
The following steps outline how to add turn prohibitions to a model link in the model network and update the turn penalty file.

> 1. Identify the link with a prohibited movement and the link to which movements are not allowed. In the  example below, the new link (240670) has a left turn prohibited at the A Node, prohibiting turns on to links 205061 and 204823.

![image](https://github.com/user-attachments/assets/6fac9ae6-9535-4c0d-8d26-bdca7d9173d3)

> 2. Open the turn penalty file (trnpnlty.bin). Archive a copy of the official file in a different location.
> 3. Add a record for each link combination (two link combinations in the example). Enter the link with the prohibited movement in the “From_ID” field and the links to which movements are not allowed in the “To_ID” field. Leave the “Penalty” field blank.

![image](https://github.com/user-attachments/assets/7340d21b-220c-4144-865d-d903f5663bf4)

> 4. The prohibited movements are now entered. Close the turn penalty file. When running the model with the new link, ensure that the modified turn penalty file is placed in the MRM folder. 

### Adding Centroid Connectors 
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

## Transit Route System Editing 
### Coding Transit Links in the Master Network 
#### Fixed Guideways
Links – Guideway (30 or 40) should be fact type=U, lanesAB=1 and lanesBA=1, etc (add all necessary attributes); Must have walk to transit (85) and centcon to transit (92); A to B directions – Station Node should be B Node 

Nodes – Nodes must be located at station locations, Node database must be edited for station data (List attributes ie Station=1) 

#### Park and Rides 
Links – Network Connection/ drive to to PNR should be funcl 7 with B node at PNR Node, then funcl 85 to connect pnr (A node) to node where station location is (B Node); only one drive to pnr allowed (or multplie drive to pnr if turn penalties are added to prevent thru trips); 

Nodes – PNR should be Station=2 

### Modifying the Transit Route System
In the Metrolina Regional Model, the highway layer is underlying network for the transit route system. Each time you make changes to the Master Roadway Layer, you must ensure that the transit routes reload and verify without any errors. For example, after splitting a link in the highway network, if there is a transit route at that location (on top of the link), you must fix the transit route as well (See example below).  

The transit network must match the built highway network for each horizon year. A common error that occurs is when master network is edited, the user overlooks the transit route causing a mismatch between the master and transit network. This results in the transit route not loading properly and the transit portion of the model will not run. This problem must be addressed before a model run can be completed.  

#### Adding, Removing, or Editing Routes 
To modify the Route System, use the Route System Editing toolbox located under the Route Systems tab. Once geographic edits are complete and the route system has been verified, the user should make the following data edits to the Vehicle Routes and/or Route Stops database as necessary: 
•	Fill Stop Attributes – If editing stops, open the Route Stops dataview and fill fields as necessary. 
•	Retag Stops to Nodes – In addition to manually filling the stop attributes, retag stops to nodes using the “Tag Stops to Nodes” tool (See Step 8, Example below). 
•	Fill Route Attributes – If creating a new route, open the Vehicle Routes dataview and fill fields as necessary. 
•	Recalculate Route Distance – In addition to manually filling the route attributes, recalculate the distance field using the “Compute Route Attributes” tool (See Step 9, Example below). 
 
In addition, editing the route system may also require updating the following files:  
•	Station Database File (station_database.dbf) 
•	Track ID File (Track_ID.dbf) 
•	Transit Corridor File (transit_coridor_id.dbf) 

####Example: Fixing a Transit Route after Network Editing 
> 1. Run Initial Processing using the modified network; the run will crash and produce an error log for the routes (transysl.err) and  stops (transyss.err).  
  
<img width="613" height="239" alt="image" src="https://github.com/user-attachments/assets/f1d00617-a59d-4aab-9d3c-1a1bb1996c9a" />


> 2. Open the Transit Route System in the run folder; make the RegNet layer the working layer, select create under the Networks/Paths tab, and create a .net file. Leave all fields in the default setting.  
  
<img width="313" height="132" alt="image" src="https://github.com/user-attachments/assets/f9e541f3-2e6f-4ceb-8dd5-08ead02be262" />


> 3. Make the Vehicle Routes layer the working layer; open the Route System Editing toolbox (located under the Route Systems tab) and resolve all errors listed in the error files. In this example, our edits from the Master Roadway Layer Editing section resulted in a gap on two routes.  

<img width="844" height="459" alt="image" src="https://github.com/user-attachments/assets/e9e97be6-44e0-4127-9b2c-b8f1401fffef" />

  
> 4. Select Route 487, then select the “Insert into route(s)” tool under the third drop down arrow in the Route System Editing toolbox. Fill the gap in the direction of the route and click the green signal icon to save the edits. Repeat for Route 486 (the opposing route).  

> 5. If stop errors exist, resolve those as well. In this example, our network edits did not affect any stops, but we will move a stop to an adjacent node for good measure: Select both routes, select “Move a route stop” under the fourth drop down arrow in the Route System Editing toolbox. Move the stops to the adjacent node and save the edits. 
  
<img width="676" height="415" alt="image" src="https://github.com/user-attachments/assets/764e896b-dfc7-4e02-9ea7-92c7107d385d" />


> 6. Once changes are complete, select Reload under the Route Systems tab to reload the Route System; if errors remain, this will overwrite the existing error list with an updated error list.
  
> 7. Repeat steps 2 through 6 until the route system reloads successfully with no errors. 

> 8. Once errors are resolved, select the “Tag Stops to Nodes” tool under the Public Transport tab; set the search distance to 0.02 (default is 0.2) and select the UserID field to store the data.  
  
<img width="326" height="219" alt="image" src="https://github.com/user-attachments/assets/3ac9bbbf-3a55-456a-ad89-8c22a23752fa" />


> 9. In addition, select “Compute Route Attributes” from the Utilities drop-down arrow under the Public Transport tab; next to the Distance field, select Length and click OK. This will recalculate the Distance field for the Vehicle Routes database. 
   
<img width="651" height="609" alt="image" src="https://github.com/user-attachments/assets/d9ee3933-3c1b-4fda-88e9-9c1983a189a2" />


> 10. Select Verify under the Route Systems tab to verify the route system (keep default settings); if successful, the route system layer is now complete.  
   
<img width="290" height="438" alt="image" src="https://github.com/user-attachments/assets/bb91a5a2-a183-43da-99d5-6c7a99404e64" />
 
<img width="360" height="181" alt="image" src="https://github.com/user-attachments/assets/e49d863c-2bc6-472b-935a-f332360008bb" />


> 11. Copy the edited transit files from the run folder to the horizon year folder, overwriting the existing files. 
> 12. Re-run initial processing, this step should now successfully run through to completion. 
