## Current Files

### Arudino Current Draw.xlsx
Contains information regarding different configurations of the Arudino setup and the corresponding current draw. This excel sheet gives an idea of what the current draw is of each componenent. Also, data from this sheet can be used to determine areas for power improvment. Note: The Essential code is now fully integrated with the new sleep method, so the data from the first sleep method is not as relevant. 

### Arudino Pinout.xlsx
Contains the system pinout for all the components. All connections are relative to the Pro min pins. Also, certain pins need pull down resistors. The Pins with the * are pins that require a pull down resistor

### Flowrate data new motor controller.xlsx
#### Flow Rate Data sheet
Contains a lot of data regarding flow rates for the new pump controller. Data is taken at varying VCC voltages from the power supply. Also, the Voltage indicated is the voltage on the VR pin which controls the speed of the pump. All the data was taken using an Arudino controller the motor pump and pumping for exactly 10 second. A SPST was used to control power to the motor. On the right is a graph of Vpot vs Flow Rate. After testing various data points with the trendline equations, the trendline data is not a bad representation of the flow rate. Towards the lower voltages, the equation starts to become less accurate. 
#### Sheet1
This sheet contains data regarding keeping the pumping time constant and flow rate constant and trying to create an equation for the duty cycle in terms of VCC voltage. Using the equations found from Flow Rate Data sheet, I found what the corresponding duty cycle should be for each VCC voltage at 4mL/s and 6mL/s. Then I conducted tests at those duty cycles to find out how well the assumption held up. As shown from the data, it held up pretty nicely. Towards the bottom I graphed out the trendline and it found to correlate well and also be linear. Therefore, depending on the VCC voltage, the duty cycle can be set properly to allow for a constant flow rate.
#### Sheet2
This is more misc data that may not be as relevant. This contains data finding out for each VCC voltage what was the duty cycle vs Flow Rate data.
### Mosfet Pinout.pdf
Contains the pinout for the Syringe Mosfet Board. 
### Pump Circuit Diagram.pdf
Contains the circuit diagram of the new pump motor controller
### SDcard_EEPROM format.xlsx
Contains the memory layout of the EEPROM and the SD card. 
### Sample-times.xlsx
Contains a lot of calibration data for the pressure sensor, temp sensor etc