# Link Diff Tool

The main application of this tool is to identify spatial and attribute changes between two link layers. After selecting the base and new link layers, it generates two maps that visually highlight the differences between them.

## Step 1 — Open the Tool
1. Find it in the Metrolina drop down menu: Metrolina -> Tools -> Link Diff Tool
2. A dialog box will pop up.

![image](https://github.com/user-attachments/assets/174ac8c2-b523-4dbb-bde9-1611e480c757)

## Step 2 — Input and Output Files

1. Input

Old/Base DBD: The original/unmodified layer. This will be displayed in the left map and any links deleted in the 'New DBD' will be highlighted.

New DBD: The modified layer. This will be displayed in the right map, and any attribute or spatial changes will be highlighted.

2. Output

Two maps with selection sets are created to identify where changes have taken place.
Note that the 'New DBD' is modified by having additional fields added. Existing fields are not modified.

# Fixed OD Assignment

A full model run is not always necessary when we are evaluating a relatively small change to the transportation network. In these situations, we can build on an existing scenario that has already established the travel demand. By keeping the demand consistent and applying it to the updated network, we can focus on understanding how the proposed change influences traffic patterns without repeating the entire modeling process. This tool allows you to perform exactly this type of analysis without having to rerun the entire travel demand model from scratch.

Start by creating a new scenario with the roadway changes you want to evaluate. This could be a small change to a roadway attribute, or it could involve adding or removing a project from the network.

## Step 1 — Open the Tool
1. Open the model in TransCAD.
2. Select a Scenario that we want to evaluate and/or we created with modified network from "Design or Edit Scenario" dropdown menu.
2. Next go to Metrolina > Tools > Fixed OD Assignment. 
3. The Fixed OD Assignment dialog box opens.

![image](https://github.com/user-attachments/assets/3a4f8d7e-c54f-4e38-9eb9-49cf184a5123)

## Step 2 - Select Reference Scenario
1. Browse and select the reference scenario folder that has already been completed through the full model run. This scenario will be used as the basis of the analysis. Fixed demand or OD tables will be used from this scenario.

![image](https://github.com/user-attachments/assets/3d1fc195-67e9-469f-82b5-d494c7bdf76d)

2. The Analysis Scenario will be the same exact scenario you selected earlier from dropdown menu.

## Step 3 - Run the Tool
Once you hit "Run", the tool will start running the analysis and once finished, you will see a message "Fixed OD Assignment Complete".


# Select Link Analysis Tool

Select link analysis identifies where the traffic on a specific link of a highway network is coming from and going to, by tracing the origin-destination trips that actually use that link — including, when run with HOT assignment, how many of those trips are paying to use the managed lanes.


---
**⚠️ Requirement: Must have a complete, full model run**

**Do not attempt to run this tool on a partial or incomplete model run.** Select link analysis re-runs the highway assignment for one or more time periods using the same inputs, capacities, and (for HOT) the same feedback settings as the full model run. If the model run isn't complete, the tool either won't find the files it needs or — worse — will run "successfully" against stale or mismatched inputs and give the numbers that don't match the model.

Technically, the tool only touches a handful of files (the network, the OD matrices, and — for HOT — one prior assignment bin per period). But requiring a **full, completed model run** before running the tool is the safest way to ensure consistent results.


---

## Step 1 — Open the Tool

1. Open the model in TransCAD.
2. Select a Scenario.

![image](https://github.com/user-attachments/assets/22b851a9-c37c-4862-a86e-71fb4c48b61e)

3. Next go to Metrolina > Tools > Select Link Analysis. 
4. The Select Link dialog box opens.

![image](https://github.com/user-attachments/assets/8901dc8f-8d1a-41e6-a099-3bc3ecfbb931)



---

## Step 2 — Point the Tool at Completed Model Run

1. Click the "Directory Location" button to choose any one of the scenario folders of the completed model run.

![image](https://github.com/user-attachments/assets/0c894994-1d6a-459a-ad7d-dcfbc9af5dd1)

2. Click the second button ("Network File") and **choose the network `.dbd`** file used by that run. This is typically inside the run directory just selected earlier.

![image](https://github.com/user-attachments/assets/403fccf9-f5e2-44a6-9b91-11c570d43f68)

3. Click the third button ("Output Location") and **choose (or create) an empty output folder**. This is where select link results will be written.


---

## Step 3 — Thread Count and Select the Time Period(s) to Run

By default, the Threads field displays the number of threads currently being used by TransCAD. Enter a different number in the Threads field to use more or fewer threads for the current run. Minor variations may occur when the number of threads is changed.

Select the checkbox for each time period to be analyzed. Multiple time periods can be selected; when Run is clicked, the tool analyzes each selected period in sequence.


ℹ Note
The tool automatically restores TransCAD's original thread setting when the run finishes (or if it fails).


---

## Step 4 — Choose Regular or HOT Assignment

Check "HOT Assignment" only when the select link should run through the iterative HOT (managed lane) assignment. Leave it unchecked for a standard (non-HOT) select link assignment.


---

## Step 5 — Enter the Link ID

1. Click **"Enter Link ID"**.
2. A small dialog pops up — enter the Link ID to be traced (the numeric ID from the network’s link layer).
3. Click **Continue**.

![image](https://github.com/user-attachments/assets/cdea88c9-68b8-4ba5-ae84-634140c643ea)


---

## Step 6 — Run the Select Link Assignment

Click **"Run Select Link"**.

---

## Step 7 — Run "Tot Assn" to Get the Combined Summary Table

After all four time periods—AM, Midday, PM, and Night—have been run and their .bin files generated, click “Tot Assn.”

This combines all four periods into a single daily summary table:


`Tot_Assn_<linkID>.dbf`


The file is written to the output folder and contains directional volumes (VolAMAB, VolAMBA, VolMIAB, …), select-link volumes (selVolAMAB, …), and daily totals (Tot_Vol, TOTselVol) for every link on the network.

> ⚠️ **Tot Assn requires all four period `.bin` files to already exist in the output folder.**

---

## Step 8 — Review Results

Open `Tot_Assn_<linkID>.dbf` in TransCAD (or Excel) to review link-by-link volumes and select-link shares. The `selVol*` columns show how much of each link’s volume consists of trips that passed through the selected link.

# Delete Files

This tool lets you choose between two slimmed down versions of model output. Doing such helps reduce scenario folder size by approximately 55-65 GB.

## Step 1 — Open the Tool

1. Find it in the Metrolina drop down menu: Metrolina -> Tools -> Delete Files
2. A dialog box will pop up.

![image](https://github.com/user-attachments/assets/cb2dd6a7-ce3b-482b-b9c5-0d320d53d385)

## Step 2 — Choosing Scenario and Model Output Profile

1. Click on browse and choose the scenario folder that you run the tool against.
2. Select between two slimmed down model versions from the dropdown menu and hit "Delete Files".

# Loaded Shapefile

## Step 1 — Open the Tool

1. Open the Model in TransCAD and choose a scenario first from the dropdown menu.
2. Then go to: Metrolina -> Tools -> Loaded Shapefile
3. A dialog box will pop up.

![image](https://github.com/user-attachments/assets/ab410af7-1dc3-4b5a-b25e-962b646b2b46)

## Step 2 — Choosing Network and Final Assignment Output

1. To choose the network, browse and choose the scenario folder

![image](https://github.com/user-attachments/assets/2471e5e5-8a3d-4ee6-9f86-7dd813890ccd)

2. Choose the HOT folder for the final assignment file by going to scenario folder > HwyAssn > HOT.
Then click "Run"

![image](https://github.com/user-attachments/assets/8cd693a0-0b3c-489e-8829-c4d327e34272)
 
The final loaded shapefile along with metadata are exported to MRM > Metrolina > Scenario > Report > LoadedShapeFile 
