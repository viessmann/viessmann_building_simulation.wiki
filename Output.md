## Code
The output is realized as a sequence of prints:



        print("==============================================================")
        print("Datetime: " + dtTimestamp.strftime("%Y-%m-%d %H:%M"))
        print("Outdoor-Temp: " + format(fltOutdoorTemp, '.2f') + " °C")
        print("Solar-Radiation: " + format(fltSolarRadiation, '.2f') + " kW / m²")
        print("Water-Usage: " + str(intWaterUsage))
        print()
        print("Room-Temp: " + format(fltIndoorTemp, '.2f') + " °C")
        print("Water-Temp: " + format(fltWaterTemp, '.2f') + " °C")
        print()
        print("Heat-Energy: " + format(fltECH, '.3f') + " kWh")
        print("Water-Energy: " + format(fltECW, '.3f') + " kWh")
        print("Solar-Energy: " + format(fltSE, '.3f') + " kWh")
        print()
        print("Energy-Consumption: " + format(fltEnergyConsumption, '.3f') + " kWh")




## Comments
The first 4 values (Datetime, Outdoor-Temp, Solar-Radiation, Water-Usage) represent the input values for the current loop.

The following 2 values (Room-Temp, Water-Temp) are the reached target values of the current loop.

The next 3 values (Heat-Energy, Water-Energy, Solar-Energy) represent the current energy consumption (heat and water) and the generation (solar) of this loop.

The last value (Energy-Consumption) is the accumulated energy consumption of this and all previous loops (if solar energy is bigger than the sum of the energy consumption by heating and warm water preparation, than this loop is set to zero).
## Example
![](https://github.com/viessmann/viessmann_building_simulation/blob/master/images/output.png)