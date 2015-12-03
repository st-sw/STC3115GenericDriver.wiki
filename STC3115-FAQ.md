# STC3115 fuel gauge Frequently Asked Questions

## 1. I configured the fuel gauge, but is not reporting a good State of Charge. What to do ?
Check if the STC3115 is running. You can use the REG_COUNTER information for purpose.
If the Gas gauge is running, the REG_COUNTER is incremented every 0.5s.

- After STC3115 powered-up, the gas gauge start the 3 first measurements, and stay in Standby mode, with REG_COUNTER value staying with value 3.
- Once STC3115 is configured to be runned (bit GG_RUN=1), the internal counter increases periodically, and is >3.

## 1. Is the gas gauge internal RAM cleared after a Soft reset ?
Yes



***
