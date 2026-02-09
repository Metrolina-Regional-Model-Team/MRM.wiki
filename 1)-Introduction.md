# TransCAD Version
The current version of the MRM requires TransCAD Version 10.0, Build 40615 (64-bit). A warning message will appear when opening the flow chart if an earlier version of TransCAD or an older build is installed on your computer.

To ensure that partners across all State DOTs are able to replicate the official model results, the model’s code automatically sets TransCAD Preferences to run using 16 processing threads.

# Download the model
The model can be downloaded in two ways:

1. Access a zip file here: [Zip](https://github.com/Metrolina-Regional-Model-Team/MRM/releases)
2. Clone the open source model repository from here: [Repo](https://github.com/Metrolina-Regional-Model-Team/MRM)
The model downloaded from the repository will be the latest official version of the MRM. 

Clone or unzip the model to your local drive.

# Open the model
Find the 'tdm.model' file, drag and drop it into TransCAD (or from TC, use File -> Open).

All model scripts are compiled automatically when the flowchart is opened. This simplifies model installation and also ensures that the latest scripts are used. Before beginning a run, ensure you have a minimum of 100 GB available on your drive per HY run.

# Model Numbering Convention
MRM25(a)v(b).(c).(d)

(a) model built, calibrated, validated
(b) major changes completed (study area expansion, SE data forecast revisions, MTP project edits)
(c) moderate changes completed (capacity restrained assignment type or mode choice model parameter modification)
(d) minor changes completed (network coding error correction or zonal centroid connector modification)

For example, MRM25v1.3.1.