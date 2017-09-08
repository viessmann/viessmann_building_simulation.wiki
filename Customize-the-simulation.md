## Integrating Sensors
If you want to use real sensors or other input sources you can edit the lines 118 to 120 in building_simulation_main_function.py:
    
        fltOutdoorTemp = dfInput["outdoor_temperature"].iloc[h]
        fltSolarRadiation = dfInput["solar_radiation"].iloc[h]
        intWaterUsage = dfInput["use_water"].iloc[h]
    
These variables are set in each loop and used for the calculations.

## Temporal Resolution
If you want to change the temporal resolution of the input data you have to resample the csv-file (InputData.csv) and to adapt the parameter in line 72:
    
    fltTimeStep = 0.083
     
