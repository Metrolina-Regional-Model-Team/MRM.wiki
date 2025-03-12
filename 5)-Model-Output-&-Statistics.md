## Loaded Networks 
Each model release includes the official loaded shapefiles within the Assets Folder ([see releases](https://github.com/Metrolina-Regional-Model-Team/MRM/releases)). Each loaded shapefile is made up of its respective year’s network and assignment file (TOT_ASSN_HOT.bin). Each loaded shapefile is made up of its respective year’s network joined with the final assignment file (TOT_ASSN_HOT.bin). The network contains detailed assignment attributes by time of day including volumes, capacities, vehicle miles traveled, and vehicle hours traveled. This data can be opened in ArcGIS.

## Loaded TAZs
Each model release includes an official Socioeconomic Data (SE) database files and the Traffic Analysis Zones (TAZ) shapefile within its Assets Folder ([see releases](https://github.com/Metrolina-Regional-Model-Team/MRM/releases)). This data can be opened in ArcGIS. 

## RunStats
The model statistics for each run can be tabulated for each model run using the “runstats” excel spreadsheet. This spreadsheet consists of a series of tabs that contain the model statistics for the key steps of the model running process. The runstats spreadsheet should be completed and reviewed for each model run. The spreadsheet creates formatted summary tables of the model output statistics produced as part of the full model run. Official model runstats for the calibration / base year and each horizon / future are located under the respective year in the Official Model Outputs folder of the official model distribution set (see Model Releases). 

As part of the statistics generating process, the user will need to open the runstats spreadsheet and enable macros. After the spreadsheet is open and macros are enabled, click on the TuDu tab. The TuDu tab provides information on how the spreadsheets are populated. Click the ‘Import CSVs’ button to populate the tabs. This button will prompt the user to navigate to the Report folder of users’ completed run. After the user navigates to the Report Folder, the user will need to select all of the CSVs within this folder. To select all, click the first CSV listed within the folder, then click shift and select the last CSV within the folder. Once all of the CSVs are highlighted, click open.  

The import may take up to 2 minutes. Once the import is complete, a pop up will appear that states ‘Check that all files have been imported to tabs’. The user should confirm that 21 new tabs have appeared within the spreadsheet. The new tabs will not have tab color. Below is a general description of the different input and output tabs in the spreadsheet that will guide a user to generate the model statistics for each scenario.

### Instruction Tab 

TuDu:  Documents model run description, year, and date and includes brief notes on how the spreadsheets are populated. The user will need to click the ‘Click here to import CSVs button’ to ensure all input files are imported to their respective tabs. All input files can be found in the Report folder of the model year run. 

It is important to update this tab with the date of the run, its run year, and description. The dates highlighted in red are from the Calibration statistics. Their corresponding output tabs are red in color to provide distinction. 

### Output Tabs 
All the output tabs are automatically populated using data provided from the input files. The tabs that are created without color come from the model run’s results, and the tabs in red come from Calibration statistics. 

#### Model Statistics
| Tab   | Description |
|:----------|:-----------|
| **Tour Frequency** | Summarizes the allocation of household (HH) tours by Home-Based School (SCH), Home-Based University (HBU), Home-Based Work (HBW), Home-Based Shop (HBS), and Home-Based Other (HBO).|
| **Destination Choice** | Summarizes and compares trip generation and distribution by purpose, tour direction, average time, and stop distributions.|
| **Destination Choice (County)** | Summarizes trip generation by origin, final destination, and stops for each county in the region. |
| **TOD 1** | Summarizes trips by time day pre-mode choice |
| **Mode Choice** | Summarizes mode choice trips by purpose, time period (Peak, Offpeak), and mode. It calculates % transit trips using premium service and bus service, and calculates mode of transit access by purpose and time of day (Peak, OffPeak). |
| **TOD 2** | Summarizes trips by vehicle classification in a 24-hour time period.|
| **VMT1997** | Summarizes VMT and speeds by county, time of day (AM Peak, PM Peak, Midday, Night) for each county or portion of each county included in the 1997 Ozone NAAQS Non-Attainment Area.
| **VMT2008AQ** | Summarizes VMT and speeds by county, time of day (AM Peak, PM Peak, Midday, Night) for each county or portion of each county included in the 2008 Ozone NAAQS Non-Attainment Area.|
| **VMTCnty** | Summarizes VMT and speeds by county, time of day (AM Peak, PM Peak, Midday, Night) for each county.|
| **Transit_Stats** | Summarizes transit passenger statistics by mode for each transit system including peak / offpeak and access mode. Summarizes passenger and vehicle miles and hours by system and mode. |

#### Calibration Statistics 
| Tab   | Description |
|:----------|:-----------|
| **Screenline** | Summarizes statistics for each screenline (should only be populated for calibration / base year runs). |
| **Counts** | Summarizes count and model volume data and statistics for the region, for Mecklenburg County, and for the aggregate of the remaining counties by both area type and function classification (should only be populated for calibration / base year runs). |
| **Counts by County** | Summarizes count and model volume data and statistics for each county by facility type (freeway, expressways, thoroughfares, other) and area type (residential, commercial, rural) (should only be populated for calibration / base year runs). |
| **Counts by VolGroup** | Summarizes count and model volume data and statistics for the region and each county by volume group. |