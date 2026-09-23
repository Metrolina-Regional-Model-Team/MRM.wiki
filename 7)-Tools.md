# Select Link Analysis Tool — User Guide

Select link analysis identifies where the traffic on a specific link of your highway network is coming from and going to, by tracing the origin-destination trips that actually use that link — including, when run with HOT assignment, how many of those trips are paying to use the managed lanes.


---

### ⚠️ Requirement: You must have a complete, full model run

**Do not attempt to run this tool on a partial or incomplete model run.** Select link analysis re-runs the highway assignment for one or more time periods using the same inputs, capacities, and (for HOT) the same feedback settings as the full model run. If the model run isn't complete, the tool either won't find the files it needs or — worse — will run "successfully" against stale or mismatched inputs and give you numbers that don't match the model.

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

## Step 2 — Point the Tool at Your Completed Model Run

1. Click the "Directory Location" button to choose any one of the scenario folders of your completed model run.

![image](https://github.com/user-attachments/assets/0c894994-1d6a-459a-ad7d-dcfbc9af5dd1)

2. Click the second button ("Network File") and **choose the network `.dbd`** file used by that run. This is typically inside the run directory just selected earlier.

![image](https://github.com/user-attachments/assets/403fccf9-f5e2-44a6-9b91-11c570d43f68)

3. Click the third button ("Output Location") and **choose (or create) an empty output folder**. This is where your select link results will be written.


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
2. A small dialog pops up — type in the **Link ID** you want to trace (the numeric ID from your network's link layer).
3. Click **Continue**.

![image](https://github.com/user-attachments/assets/cdea88c9-68b8-4ba5-ae84-634140c643ea)


---

## Step 6 — Run the Select Link Assignment

Click **"Run Select Link"**.

---

## Step 8 — Run "Tot Assn" to Get the Combined Summary Table

After all four time periods—AM, Midday, PM, and Night—have been run and their .bin files generated, click “Tot Assn.”

This combines all four periods into a single daily summary table:

```
Tot_Assn_<linkID>.dbf
```

The file is written to the output folder and contains directional volumes (VolAMAB, VolAMBA, VolMIAB, …), select-link volumes (selVolAMAB, …), and daily totals (Tot_Vol, TOTselVol) for every link on the network.

> ⚠️ **Tot Assn requires all four period `.bin` files to already exist in the output folder.**

---

## Step 9 — Review Your Results

Open `Tot_Assn_<linkID>.dbf` in TransCAD (or Excel) to review link-by-link volumes and select-link shares. The `selVol*` columns tell you how much of each link's volume is made up of trips that passed through your selected link.
