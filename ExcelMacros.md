## Files
ConfigFileSet.xlsm
SampleTableCreate.xlsm

#### Notes:
When using these files remember to Enable Editing and then Enable Content to allow the Macros to function properly

### ConfigFileSet.xlsm
This excel file generates the configuration values for the system. These values are placed at the very top of the EEPROM address (more in the setup mode). Once all the values are set, the excel macro will extract the Arudino readable values from the human readable values. Then it will ask for a location to save the file. This should always be saved directly onto the SD card unless the SD card is not present. Once saved, all the correctly generated values will be saved at that location will the correct name.
### SampleTableCreate.xlsm
This excel file gernates the syringe iteration values for the system. The time and the depth(in meters, also I believe it can only be an int not a float (needs to be tested) but the change won't be too hard if it isn't) is stored in the columns. Rows can be added to add more syringes. Each row is for one syringe. Also, the system will execute the syringes in the order that they are placed. Therefore, once the syringe in row 2 is done, then it will load the syringe in row 3 etc. 

## Functionality
### Verify Data
Both excel Macros have an option to verify data. This will check all the values and make sure that the values are formatted correctly or are in the correct value range. If not, then it will indicate it by telling the user how many errors there are and a hint at what the problem is. 
### Export Data
Both excel Macros have the option to export data. This takes all the data, converts it into the appropriate system format and then exports it to the correct file name. Note, export data WILL work even if there are errors, so it is the users job to verify the data first and fix errors before exporting the data. 

## Editing the Macros
To edit the code for the Macros. The developer tab in Mircosoft Excel needs to be enabled. To do that, right click on the ribbon and click on the check box for the Developer tab. Then in developer tab click on design mode and double click on the buttons to open up the code. Look up tutorials online on how VBA macros work.