# Frequently Asked Questions
**Device:** STC3115 fuel gauge from STMicroelectronics

## General

### > What is SOC ?
SoC means **S**tate **O**f **C**harge. It refers to the battery capacity in percentage (%)
The SOC of a battery is very difficult to estimate as a battery doesn't have a linear behavior. So a specific algorithm is needed to estimate the battery state of charge with the best accuracy.

### > What is Voltage monitoring accuracy ?
0.25%

### > What is Current monitoring accuracy ?
It depends on the layout around the Sense resistor

### > I configured the fuel gauge, but is not reporting a good State of Charge. What to do ?
Check if the STC3115 is running. You can use the REG_COUNTER information for purpose.
If the Gas gauge is running, the REG_COUNTER is incremented every 0.5s.

- After STC3115 powered-up, the gas gauge start the 3 first measurements, and stay in Standby mode, with REG_COUNTER value staying with value 3.
- Once STC3115 is configured to be run (bit GG_RUN=1), the internal counter increases periodically, and is >3.

### > Is the gas gauge internal RAM cleared after a Soft reset ?
Yes. Information is kept in the RAM for re-use.

## Hardware specific
### > I don't get the 0.5% accuracy for the SoC reported.
The IC layout is very important to get the best accuracy with the Gas gauge. Follow the layout recommendation in the App Note.


## Software specific
### > How to use the Soft-reset.
In a standard case, the Software reset should not be used often. Only when critical errors occur, or during SW development for easier debug (without removing the battery every time).

_(End of file)_
