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

Notes: When  the system is sleeping for time, the ADC is disabled (note there is a minor bug, noted [here](ToDo). When the system is sleeping for pressure, the RTC alarm is disabled. This is because the interrupts are on the same pin and thus if one wrongly triggers it will wake up the system when it shouldn't. Therefore, disabling the other system mostly guarantees(except for the current bug) that it won't wake up from the wrong trigger.

#### Time based sleep
The time based sleep occurs for both the system start time and the syringe start time. This lets the user define when the system should start operating. This will prevent all actions by the system before the start time to be ignored and not cause a mistaken trigger. The syringe start time is defined to delay triggering a syringe. For example, if the syringes should trigger every week, then after the syringe triggers, the system will do a time based sleep until the next start time (a week later) and any depth changes even if it would trigger the syringe, will not occur. This is used to ignore any actions taken by the system that occur before the syringe should start sampling.

#### Pressure based sleep
The pressure based sleep occurs when the syringe is past the time it should trigger but the pressure required for the system is not hit. The depth triggering occurs by creating a treshold and when the ADC detects the threshold being hit, it will alert the system, which triggers an interrupt and wakes up the system. The threshold is determined by figuring out which direction the system will be moving. Note, the direction is determined AFTER the system wakes up from the time based sleep. Therefore when the system wakes up from sleeping for time, it will determine its current pressure and then check the pressure of the current syringe. If the current system pressure is less then the current syringe pressure, that means the system is closer to the surface than where it needs to trigger and therefore the system needs to go down to reach the treshold. The threshold is set so if the ADC detects anything greater than current syringe pressure it will wake up the system. On the flip side, when the system wakes up from the time based sleep and determines that the system's current pressure is greater than the current syringe pressure, then it know that it is farther from the surface than the actuation depth and therefore will need to rise in the water to reach the treshold. Therefore, the ADC will trigger if it detects any pressure less than the current syringe pressure. 

Just to clarify terminology:    
When I refer to the ADC, I am refering to the current system pressure, since the ADC is at the same depth as the system

#### Syringe iteration
The syringe iteration function occurs when the next set of syringes needs to be loaded into memmory. The syringes are loaded 50 at a time and there are 100 stored in the EEPROM. Therefore the first 100 syringes are loaded in the setup mode, then when the operation mode hits syrigne 51, syringes 101-150 are loaded from the sd card, and replace syringes 1-50 in EEPROM. Then when Syringe 101 is hit, Syringes 151-200 are loaded from the SD card and replace syringes 51-100. These process is repeated until the syringes run out. More specificially the number of syringes iterated is loaded from the config file during the setupmode. 

#### Logprint
This function saves data in the SD card. The file is indicated by the ENUM for the log type. Further, the time stamp is saved with every log print. Also, the log level is defined for each log, to determine the importance. This way, the file can be imported to excel and a search can easily be done for errors etc.

#### Pump Sequence
The pump sequence occurs by first forward pumping to flush the system, then the syringe is actuated and lastly the reverse pumping occurs to fill the syringe. The time and the flow rates are currently hardcoded but dymanic values need to be loaded. Right now in the config file, forward flush times, reverse pump times and pump start times are defined but these values need to be deprecated. Instead, from the diagrams folder, the equation of duty cycle vs vcc needs to be defined and that should be used instead. Therefore, the pumping time should be hardcoded to 10 seconds and instead the duty cycle should be changed (this changed was made towards the end so I could not implment it)


