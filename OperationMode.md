### This walk through complimenents the comments in the code. Reading through the comments and understanding the various functions will aid understanding the code

## Assumptions
Formatted data from the setup mode and macro excel sheets 
EEPROM format

## Basic Overview
Operation mode will always start up from where it left off. The current syringe iteration is stored in EEPROM so if the system gets powered off, when it gets power again it will start from the value in EEPROM. Therefore, the only way to reset the system back to syringe iteration 0, setupmode needs to be run.

#### PC_COMMS
There are two modes defined by the PC_COMMS header. If the value is 1, then serial prints will work, otherwise if it is 0, then the system will not serial print. This is a must when the system is actually being deployed. Serial prints greatly slow down the system and disabling them increases the speed considerably. 

#### Sleep modes
There are two kinds of sleep that I defined. There is a time based sleep and the pressure based sleep.    
The time based sleep is used when the system is waiting for the start time of the system or a syringe.    
The pressure based sleep is used when the system is waiting for a pressue to trigger then syringe actuation.   
The time based sleep uses the RTC alarms to trigger the interrupt, while the pressure based sleep used the ALERT pin of the ADC to trigger the intterupt.    
When the system is sleeping, everything is disabled except for the interrupt wake up. Furthermore, before going to sleep the sensor enable pin is turned off which disabled all the sensors, including the SD card. Therefore when the system wakes up, the SD card is reinitalized.

#### Syringe iteration
The syringe iteration function occurs when the next set of syringes needs to be loaded into memmory. The syringes are loaded 50 at a time and there are 100 stored in the EEPROM. Therefore the first 100 syringes are loaded in the setup mode, then when the operation mode hits syrigne 51, syringes 101-150 are loaded from the sd card, and replace syringes 1-50 in EEPROM. Then when Syringe 101 is hit, Syringes 151-200 are loaded from the SD card and replace syringes 51-100. These process is repeated until the syringes run out. More specificially the number of syringes iterated is loaded from the config file during the setupmode. 



