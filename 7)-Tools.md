# Select Link Analysis Tool — User Guide

This page walks a new user through running the Select Link Analysis tool (`HwyAssn_SelectLink_dbox`), including the HOT (managed lane) assignment option, from start to finish.

> **📸 Screenshot placeholder** — Add a screenshot of the full toolbox dialog here once it's open, so users can orient themselves before following the numbered steps below.
> `![Toolbox overview](images/00-toolbox-overview.png)`

---

## Before You Start

### ⚠️ Requirement: You must have a completed, full model run

**Do not attempt to run this tool on a partial or incomplete model run.** Select link analysis re-runs the highway assignment for one or more time periods using the same inputs, capacities, and (for HOT) the same feedback settings as the full model run. If the model run isn't complete, the tool either won't find the files it needs or — worse — will run "successfully" against stale or mismatched inputs and give you numbers that don't match the model.

Technically, the tool only touches a handful of files (the network, the OD matrices, and — for HOT — one prior assignment bin per period). But requiring a **full, completed model run** before you start is the safest way to guarantee:

- The network `.dbd` has every field the assignment needs (capacities, `TTfree`, `alpha`/`beta`, and — for HOT — `HOTAB`/`HOTBA`).
- The OD matrices in `tod2\` are the final, converged trip tables, not an intermediate iteration.
- The `Assn_<period>.bin` files (used to seed HOT travel times) are the ones the model actually used, not an old run left over from a prior version.

**Bottom line: run the full model first. Only start the select link tool once that run has finished without errors.**

### What you'll need before opening the tool

| Item | Where it comes from |
|---|---|
| The completed model **run directory** | Your full model run |
| The **network file** (`.dbd`) used by that run | Inside the run directory |
| An **empty output folder** you control | Create one yourself, e.g. `...\SelectLink_204494\` |
| The **link ID** you want to trace | From your network, GIS, or model documentation |
| *(HOT runs only)* `trnpnlty.bin` | One folder above the run directory |
| *(HOT runs only)* `HOT_Table.hot` | One folder above the run directory |
| *(HOT runs only)* `Assn_AMPeak.bin`, `Assn_Midday.bin`, `Assn_PMPeak.bin`, `Assn_Night.bin` | In the `HwyAssn` subfolder of the run directory (written by the full model run) |

If any of the HOT items above are missing, the tool will still run — but it will fall back to seeding HOT travel times from free-flow speeds and show a warning message. This is expected behavior, not a crash, but results will differ from the model's HOT assignment. See [Troubleshooting](#troubleshooting) below.

---

## Step 1 — Open the Tool

1. Open TransCAD.
2. Load the tool (`HwyAssn_SelectLink_dbox`) from the toolbox / macro menu, however your organization normally launches it.
3. The **SelectLink** dialog box opens.

> **📸 Screenshot placeholder**
> `![Opening the tool](images/01-open-tool.png)`

---

## Step 2 — Point the Tool at Your Completed Model Run

1. Click the top button (labeled with the directory path, initially "Directory Location") and **choose the run directory** of your completed model run.
2. Click the second button ("Network File") and **choose the network `.dbd`** file used by that run. This is typically inside the run directory you just selected.
3. Click the third button ("Output Location") and **choose (or create) an empty output folder**. This is where your select link results will be written — keep it separate from the model's own output so you don't overwrite anything.

> **📸 Screenshot placeholder** — one screenshot per sub-step works well here.
> `![Choosing run directory](images/02a-choose-directory.png)`
> `![Choosing network file](images/02b-choose-network.png)`
> `![Choosing output folder](images/02c-choose-output.png)`

---

## Step 3 — Select the Time Period(s) to Run

Check the box for each time period you want to analyze:

- ☐ **AM PEAK**
- ☐ **MIDDAY**
- ☐ **PM PEAK**
- ☐ **NIGHT**

You can check more than one box — the tool will run each checked period in sequence when you click Run.

> **📸 Screenshot placeholder**
> `![Selecting time periods](images/03-select-periods.png)`

---

## Step 4 — Choose Regular or HOT Assignment

Check **"HOT Assignment?"** only if you want the select link to run through the iterative HOT (managed lane) assignment — the same procedure the full model uses for networks with toll/managed lanes.

- **Leave it unchecked** for a standard (non-HOT) select link assignment.
- **Check it** if your network has HOV/HOT/tollonly lanes (funcl 22–25, 82–83) and you want the select link results to reflect the managed-lane diversion logic.

> ⚠️ If you check this box but your network does **not** have `HOTAB`/`HOTBA` fields, the tool will stop and show an error message rather than run an incorrect assignment.

> **📸 Screenshot placeholder**
> `![HOT assignment checkbox](images/04-hot-checkbox.png)`

---

## Step 5 — Enter the Link ID

1. Click **"Enter Link ID"**.
2. A small dialog pops up — type in the **Link ID** you want to trace (the numeric ID from your network's link layer).
3. Click **Continue**.

> **📸 Screenshot placeholder**
> `![Entering link ID](images/05-enter-link-id.png)`

---

## Step 6 — (Optional) Set the Thread Count

By default, the **Threads** box shows the number of threads TransCAD is currently using. You normally don't need to change this.

If you want to use more or fewer threads for this run (e.g., to speed things up on a machine with many cores, or to leave room for other work), type the number you want in the **Threads** field.

> ℹ️ The tool automatically restores TransCAD's original thread setting when the run finishes (or if it fails), so you don't need to change it back yourself.

> **📸 Screenshot placeholder**
> `![Thread count field](images/06-thread-count.png)`

---

## Step 7 — Run the Select Link Assignment

Click **"Run Select Link"**.

- If you left "HOT Assignment?" unchecked, the tool runs a standard MMA assignment for each checked period and writes the select link flow table and critical (select link) matrix.
- If you checked "HOT Assignment?", the tool runs the full iterative HOT procedure (typically several feedback loops) for each checked period, finishing with a select-link pass on the final iteration. **This will take noticeably longer than a regular run** — HOT assignment rebuilds and re-skims two networks (general purpose and managed-lane) and re-runs a 10-class assignment on every iteration.

While it runs, TransCAD will show its usual progress/status windows for network building, skimming, and assignment. This is normal — let it finish.

> **📸 Screenshot placeholder** — capture the progress window if possible.
> `![Running select link](images/07-run-progress.png)`

### What gets written where

| File | Location | Produced by |
|---|---|---|
| `selectlink_AM_<linkID>.bin` (+ `.dcb`) | Output folder | AM PEAK |
| `selectlink_MID_<linkID>.bin` | Output folder | MIDDAY |
| `selectlink_PM_<linkID>.bin` | Output folder | PM PEAK |
| `selectlink_NI_<linkID>.bin` | Output folder | NIGHT |
| `ODHwyVeh_<period>Select.mtx` | `<run directory>\tod2\` | each checked period — the select-link O-D matrix |

---

## Step 8 — Run "Tot Assn" to Get the Combined Summary Table

Once you've run **all four time periods** for the link you're analyzing (AM, Midday, PM, and Night must all have been run and produced their `.bin` files), click **"Tot Assn"**.

This combines all four periods into a single daily summary table:

```
Tot_Assn_<linkID>.dbf
```

written to your output folder, with directional volumes (`VolAMAB`, `VolAMBA`, `VolMIAB`, …), select-link volumes (`selVolAMAB`, …), and daily totals (`Tot_Vol`, `TOTselVol`) for every link on the network.

> ⚠️ **Tot Assn requires all four period `.bin` files to already exist in the output folder.** If you only ran, say, AM PEAK and PM PEAK, Tot Assn will fail trying to open the missing Midday/Night files. Run all four periods first, or edit the output folder path so it's pointing at a location where all four already exist.

> **📸 Screenshot placeholder**
> `![Tot Assn button and output](images/08-tot-assn.png)`

---

## Step 9 — Review Your Results

Open `Tot_Assn_<linkID>.dbf` in TransCAD (or Excel) to review link-by-link volumes and select-link shares. The `selVol*` columns tell you how much of each link's volume is made up of trips that passed through your selected link.

> **📸 Screenshot placeholder**
> `![Reviewing results](images/09-review-results.png)`

---

## Troubleshooting

| Message / Symptom | What it means | What to do |
|---|---|---|
| *"HOT Select Link - ERROR: HOTAB / HOTBA fields not found..."* | You checked "HOT Assignment?" but the network doesn't have managed-lane toll fields. | Uncheck HOT Assignment and run the standard path, or confirm you selected the right network file. |
| *"...seed assignment bin not found. Looked for: ..."* followed by a list of paths | The tool couldn't find `Assn_<period>.bin` in the expected `HwyAssn` subfolder. | Confirm the full model run actually completed and wrote these files. HOT travel times will be seeded from free-flow speeds instead — results will be close, but not identical, to the model's HOT output. |
| *"HOT HwyAssn - ERROR, HOT_Table.bin doesn't exist"* / *"HOT_Table.hot doesn't exist"* | `HOT_Table.hot` isn't in the expected folder one level above the run directory. | Locate the file from your model setup and place it in the correct folder, then re-run. |
| Volumes are close to, but not exactly matching, the full model's HOT output | Small differences (well under 1%) are normal — they reflect the MMA solver's convergence tolerance, not an error. | If differences are larger, double check that the HOT iteration count, convergence, and impedance weight settings in the tool match the values used in the full model run. |
| "Enter a Link ID first" message when clicking Run | You clicked Run Select Link before entering a link ID. | Click "Enter Link ID" and enter a value, then click Run again. |
| Tot Assn fails / can't find a file | Not all four periods have been run yet for this link ID. | Run AM PEAK, MIDDAY, PM PEAK, and NIGHT (with the same link ID and output folder) before clicking Tot Assn. |

---

## Quick Reference Checklist

Print or copy this list for a fast run-through once you're familiar with the tool:

- [ ] Full model run completed without errors
- [ ] Run directory selected
- [ ] Network file selected
- [ ] Output folder selected (empty, dedicated to this link)
- [ ] Time period(s) checked
- [ ] HOT Assignment checked/unchecked as appropriate
- [ ] Link ID entered
- [ ] Thread count confirmed (optional)
- [ ] Run Select Link clicked, all checked periods completed
- [ ] (If summarizing) All four periods run, then Tot Assn clicked
- [ ] Results reviewed in `Tot_Assn_<linkID>.dbf`
