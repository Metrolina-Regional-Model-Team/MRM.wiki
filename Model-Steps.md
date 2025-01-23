# Initial Processing
## Build_Networks
## Area_Type
## Cap_Spd
## RouteSystemSetUp
# Skimming
## HwySkim_Free 
(First iteration only)
## Prepare_Transit_Files 
(First iteration only)
## HwySkim_Peak
## FillParkCost
## AutoSkims_Free
## AutoSkims_Peak
## Reg_NonMotorized 
(First iteration only)
## Reg_PPrmW
## Reg_PPrmD
## Reg_PPrmDrop
## Reg_PBusW
## Reg_PBusD
## Reg_PBusDrop
# Trip Generation
## ExtStaforTripGen 
(First iteration only)
## HHMET 
(First iteration only)
## Tour_Accessibility 
(First iteration only)
## Tour_XX 
(First iteration only)
## Tour_Frequency 
(First iteration only)
# Trip Distribution
## TD_TranPath_Peak
## TD_TranPath_Free
## Tour_DestinationChoice
# Trucks
## Tour_TruckTGTD
# Mode Split
## Tour_ToD1
## Tour Mode Split
# Intermediate Stops
## Tour_IS
## Tour_IS_Location
# [Create OD]
## Tour TOD Combinations
Assign forward and return TOD (AM, MD, PM, NT) to each tour
## Create Trips
Create purpose specific trip file and purpose specific TOD (AM, MD, PM, NT) matrices
## Create IE EI OD
Create IX/XI matrices by time period directly from dc tour file(s)
## Create Highway OD (AM period)
Combine all purposes, IE/EI, Truck and Commercial data to create OD for AMPeak time period
# Peak Highway Assignment
## HwyAssn_RunAMPeak
# Convergence
## Feedback_TravelTime 
(First four (4) iterations only)

After feedback travel time, loop back to skimming and repeat subsequent model steps. After fifth (5th) skim, move forward to next step (Post Feedback).
# Post Feedback
## Create Highway OD (PM period)
## HwyAssn_RunPMPeak
## Create Highway OD (MD period)
## HwyAssn_RunMidday
## Create Highway OD (NT period)
## HwyAssn_RunNight
# Transit Assignment
## Transit_Input
## PPrmW_Assign
## PPrmD_Assign
## PPrmDrop_Assign
## PBusW_Assign
## PBusD_Assign
## PBusDrop_Assign
## OPPrmW_Assign
## OPPrmD_Assign
## OPPrmDrop_Assign
## OPBusW_Assign
## OPBusD_Assign
## OPBusDrop_Assign
# HOT [Assignment]
## HwyAssn_RunHOTAMPeak
## HwyAssn_RunHOTPMPeak
## HwyAssn_RunHOTMidday
## HwyAssn_RunHOTNight
## HwyAssn_RunHOTTotAssn
# Summaries
## ODMatrixStats
## VMTAQ
## AvgTripLenTrips_tour
## MSMatrixStats
## HighwayCalibrationStats
## Tour_RunStats
## Transit_Pax_Stats
## Transit_Operations_Stats
## Transit_Boardings
## Transit_RunStats
## Other Summaries
## Destroy Progress Bars
