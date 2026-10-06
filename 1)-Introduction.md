# TransCAD Version
The current version of the MRM requires TransCAD Version 10.0, Build 40615 (64-bit). A warning message will appear when opening the flow chart if an earlier version of TransCAD or an older build is installed on your computer.

To ensure that partners across all State DOTs are able to replicate the official model results, the model’s code automatically sets TransCAD Preferences to run using 16 processing threads.

As of 2022, Caliper achieved the best processing times using the latest Dell machines with 12-th gen Intel CPUs.

* Dell XPS Desktop 8950
* 12th Gen Intel(R) Core(TM) i9-12900K processor (16-Core, 30MB Cache, 3.2GHz to 5.2GHz )
* Performance CPU liquid cooling (optional)
* 64GB DDR5, 2x 32GB, at 4400MHz
* 2TB M.2 PCIe NVMe solid state drive
* Windows 11 Pro (this is key for optimum performance)

# Download the model
The model can be downloaded in two ways:

1. Access a zip file here: [Zip](https://github.com/Metrolina-Regional-Model-Team/MRM/releases)
2. Clone the open source model repository from here: [Repo](https://github.com/Metrolina-Regional-Model-Team/MRM)
The model downloaded from the repository will be the latest official version of the MRM. 

Clone or unzip the model to your local drive.

# Open the model
Find the 'tdm.model' file, drag and drop it into TransCAD (or from TC, use File -> Open).

All model scripts are compiled automatically when the flowchart is opened. This simplifies model installation and also ensures that the latest scripts are used. Before beginning a run, ensure you have a minimum of 100 GB available on your drive per HY run. Runtime varies by horizon year, typically ranging from approximately 12 hours for the base year to 18 hours for the furthest horizon year.

# Model Numbering Convention
MRM(a)v(b).(c)

(a) model built, calibrated, validated
(b) major changes completed (study area expansion, SE data forecast revisions, MTP project edits)
(c) moderate changes completed (capacity restrained assignment type or mode choice model parameter modification)

For example, MRM25v1.3

# More Information
For more detailed model documentation please visit our [GitHub Page](https://metrolina-regional-model-team.github.io/MRM/)