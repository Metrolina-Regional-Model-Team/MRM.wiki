# Official MRM Scenarios
The model comes with the base year scenario and official horizon years included. The official base year is 2022. The horizon years include 2025, 2035, 2045, and 2055. 

> Run official scenario

To run an official scenario, use the scenario dropdown menu as shown below to select the year of interest.

<img width="400" alt="scenarios" src="https://github.com/user-attachments/assets/9ac0e30b-a733-4225-9232-639941721e3c">


Once the scenario is selected in the MRM drop down menu, choose "Create Scenario" under the "Metrolina" tab.

<img width="161" alt="create_scenario" src="https://github.com/user-attachments/assets/71e61c7b-8e38-45c3-a03f-eb40ed5c504d">

This will build the scenario from the master files and include the appropriate transit routes and roadway projects. Note that this step is REQUIRED prior to running the model and must be run without error. If an error message is returned, after fixing the issue, rerun the "Create Scenario" step. Review input parameters as described in more detail below.

# Custom Scenarios
Custom scenarios can be created using the following steps.

> 1. Create a folder in the "scenarios" directory and include the roadway project list with the appropriate project IDs.

New scenarios can inherit parameters from other scenarios becoming child scenarios or be created as a new scenario. In the "Scenario Selection" dropdown, Select "Design or Edit Model" to create a new scenario that uses the master files or the scenario to inherit from.

For this example, we set up a new scenario without inheriting anything by highlighting "Design or Edit Model" first.

<img width="349" alt="design_scenario" src="https://github.com/user-attachments/assets/5811e55b-e268-4cb4-ac52-641e234429d1">

This will have the same parameters as the base year scenario, but importantly, any changes made to the base scenario's parameters will not affect the test scenario. For child scenarios, changes made to parent scenarios are inherited from the child scenario.

> 2. From the "Add/Remove Scenario" menu item dropdown, choose the "Add a New Scenario" button. 

Name the new scenario and create a location for the output folder, accepting all other defaults, and click "OK". Click "OK" again to close the scenario dialog box.

![image](https://github.com/user-attachments/assets/c1976f3c-592f-4dbd-bc44-34034bc8b9cf)


> 3. Check/modify common scenario input parameters:

Select the created scenario (e.g. test) from the scenario dropdown box and double click empty space in the flowchart to open the parameter editor, or select the "Modify Parameters" menu option.

![image](https://github.com/user-attachments/assets/4c1be4fc-6e42-4dfb-8573-da8ec1cf4c80)


Make sure that the Scenario Folder is pointing to the correct location. To change it, click on the folder icon on the right. In the pop-up, select the folder location in the "Value" section and browse to the correct folder location in the dropdown.

If se data alterations are involved in this scenario (e.g. you're running the 2050 scenario), right click in the model panel beside the flow chart, select "master files" and then "Master SE". Click the icon to the right of the file name to select the edited se_xxxx.bin input file. Note that this is the se_xxxx.bin file that will be copied to the scenario folder (_name) as "scenario_se.bin". The SE data file is located here:

  Many of the model's parameters are stored in CSV files to make viewing them in GitHub easier. The flowchart can be used to browse to those files or open 
  them in TransCAD. Currently, CSV files cannot be edited in TransCAD, but this is under active development.

> 4. From the MRM menu, highlight the new scenario, and select "Create Scenario" from MRM menu option. 

Note that this step is REQUIRED and must be run without error. If an error message is returned, after fixing the issue, rerun the "Create Scenario" step.

# Run Scenarios
The scenario can be run using the green play arrow in the toolbar. This is the most common method. Alternatively, individual model steps can be run by right clicking them in the flowchart and choosing the relevant option under the "Run" context menu. Note that "Run Model to Here" will run the model to this step but will not run this step.

![Run Individual Steps](https://github.com/user-attachments/assets/f7ad9d6c-777b-4a14-af7c-b7858454fb9b)
***
