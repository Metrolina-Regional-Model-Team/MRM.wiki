# Official MRM Scenarios
The model comes with the base year scenario and official horizon years included. The official base year is 2022. The horizon years include 2025, 2035, 2045, and 2055. 

> Run official scenario

To run an official scenario, use the scenario dropdown menu as shown below to select the year of interest.

<img width="400" alt="scenarios" src="https://github.com/user-attachments/assets/9ac0e30b-a733-4225-9232-639941721e3c">


Once the scenario is selected in the MRM drop down menu, choose "Create Scenario" under the "Metrolina" tab.

<img width="161" alt="create_scenario" src="https://github.com/user-attachments/assets/71e61c7b-8e38-45c3-a03f-eb40ed5c504d">

This will build the scenario from the master files and include the appropriate transit routes and roadway projects. Note that this step is REQUIRED prior to running the model and must be run without error. If an error message is returned, after fixing the issue, rerun the "Create Scenario" step. 

# Running the Model
Scenarios can be run using the green play arrow in the model toolbar. This is the most common method. Alternatively, the full model or individual model steps can be run by right clicking them in the flowchart and choosing the relevant option under the "Run" context menu. Note that "Run Model to Here" will run the model to this step but will not run this step.

<img width="566" alt="image" src="https://github.com/user-attachments/assets/8db903ce-3c0a-4864-bd19-6d1c311676f8" />

# Custom Scenarios
The current version of the MRM’s “Create Tour Directory” is tied to a batch routine file that copies the following:

1. Metrolina Directory – all input files needed to run model components successfully.
2. Run Subdirectory - all files needed to run the model scenario successfully. 

Currently, the Run Subdirectory is tied to the scenario’s run year. This is important to note, as any changes the user makes specific to external station volumes, land use and/or transit must occur in the year folders of the MRM (Run Subdirectory). In contrast, any changes to the model network, project list, or tolls must occur in the MasterNet folder (Metrolina Directory). 

The two examples below detail why this distinction is important for scenario creation.

## Example 1 - Modified Land Use Scenario
In this example, the user needs to run a 2022 scenario with modified 2022 land use file. To prepare the scenario, the user first adds the modified land use file to the 2022 Run Subdirectory folder as seen below. 

![image](https://github.com/user-attachments/assets/db17ad8a-cd64-4cf3-a308-c89743511c94)

After the modified land use file is placed in the Run Subdirectory, the following steps are needed.

> 1. From the "Add/Remove Scenario" menu item dropdown, choose the "Add a New Scenario" button.

![image](https://github.com/user-attachments/assets/6086a417-228a-458d-929e-ab26f9899adc)

_Note: The user can choose to make the Scenario a “Child” of the Base Year Scenario or create a new “Parent” scenario. If the user chooses to make the scenario a “Child”, the new Scenario will inherit all parameters from the Parent: Base Year, including folder name.  In this situation, the user has decided to create a new “Parent” scenario and walk through the steps to ensure all input files are correct._

> 2. From the "Add/Remove Scenario" dialog box, click “Add a New Scenario” and create a location for the output folder, accepting all other defaults, and click "OK". Click "OK" again to close the scenario dialog box.

![image](https://github.com/user-attachments/assets/9eb20705-9db1-49c5-84ff-f2ace34986b9)

![image](https://github.com/user-attachments/assets/45b11eb4-2bc9-477c-9d81-bab165dcd821)

> 3. From the “Scenario Dropdown” menu select the new scenario.

![image](https://github.com/user-attachments/assets/ebf4043e-6a52-401f-9422-3a386f952601)

> 4. In the “Flow Chart Window”, right click in the white space and select “Edit Scenario Parameters” or simply double click.

![image](https://github.com/user-attachments/assets/8d46fa1f-71f5-46a6-a812-34c9a4a7cc8c)

> 5. Select “Run Folders” from the side panel and update the Run Year and Scenario Name and click “Apply” .

![image](https://github.com/user-attachments/assets/c366b237-0d55-49c4-a8be-6627312ffc12)

![image](https://github.com/user-attachments/assets/c0ebdef3-8d3c-4795-bb1a-7744590042a4)

> 6. Remember, the Land Use file will default the official land use for the run year. To update it to the modified Land Use file, select “Land Use” and click on the folder with the magnifier glass. When the dialog box opens, click “Choose File” and point it to its correct location.

![image](https://github.com/user-attachments/assets/841bbe29-57f3-4bd5-a31b-e2d5e80dca00)```

![image](https://github.com/user-attachments/assets/b999ec29-ddd9-466a-85cc-788b0be3c5e1)```

![image](https://github.com/user-attachments/assets/90b583ac-8b6f-49a0-8329-ba9a64548f16)```

> 7. Once the correct file location is selected, select “Apply” and then “OK” to close the “Scenario Parameters” 

![image](https://github.com/user-attachments/assets/8aa9b582-d7da-4ae1-9e03-166b3e7835c4)

> 8. The run files have now been update to reflect the modified land use file, the user can now click “Create Scenario” and then “Run” the model as needed.

![image](https://github.com/user-attachments/assets/94e130f5-cfbb-46c8-b5af-82bc4e07a0c5)```

## Example 2 - Modified Network and Project List

# Scenario Parameters
With the selected scenario from the scenario dropdown box, the user can double click the empty space in the flowchart to open the parameter editor or select the "Modify Parameters" menu option to view the scenario parameters. Within the “Scenario Parameters”, the user can update the Run Folders, and key input files such as the scenario’s land use and network files, and make adjustments to mode split and TOD factors.

![image](https://github.com/user-attachments/assets/fe4eca1a-c5ae-429d-9257-cd67a9cb3fb9)

# Model Parameters
Most parameters in the flowchart are not meant to be edited during model application. This includes things like logit coefficients and other calibrated/validated model parameters. However, some model parameters are exposed to allow for scenario analysis to change.
To view the “Model Parameters”, right click in the white space of the model and select “Edit Model Parameters”. This will allow the user to view and modify parameters related to the model such as Mode Split and Time of Day factors. In addition, the user can add additional model parameters.

![image](https://github.com/user-attachments/assets/2a4687e9-51cc-4ba8-a0d5-c6e0660aab53)

