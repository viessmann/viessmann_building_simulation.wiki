## Updating
The simulation updates the target room temperature each 5 iterations. This can be changed in line 107 of building_simulation_main_function.py
## roomtemperature.csv
The target room temperature is stored in this csv-file, which is read into the building simulation by pandas. Change the value, save the file and the simulation will heat up or cool off the room.
## DynamoDB
The target room temperature can be queried from a dynamodb table. Needed steps:
* set up connection to AWS (e.g. boto3)
* edit DynamoDB_table_infos.csv (e.g. insert Key)
* set strMode to "dynamodb" (line 69 of building_simulation_main_function.py)

Structure of DynamoDB table:

![](https://github.com/viessmann/viessmann_building_simulation/blob/master/images/dynamodb.png)