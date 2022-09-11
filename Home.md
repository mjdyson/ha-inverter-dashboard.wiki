Welcome to the ha-inverter-dashboard wiki!

# Introduction
Having recently installed a solar + battery system in my house, I soon realised that there are limitations on how much power the hybrid inverter could provide - especially when all of the high-draw kitchen appliances are running at once. The main goal has been to reduce reliance on the grid and working as much as possible within the capabilities of the system. Communicating the intricacies of the system with my family has been hard, so as a result, I decided to create a Home Assistant dashboard to help out. It takes into account all of the variables and offers an easy to digest visualisation on how much headroom there is left in the system.

# System Details
* 5kW Hybrid Inverter (Max Output)
* 6kW Solar PV Array (3-3 split evenly over West/East orientation)
* 10kWh Batteries
  * 3kW Max Output from Batteries

# Goals
1. To help the family make better decisions about high-usage appliance scheduling
2. To indicate when have a higher house load than the system can support, to help the family decide that some things need to wait until later
3. To provide a view of how much system capacity is left, to help the family decide that more things can be put on
4. To offer meaningful statistics about daily costs
5. To display time remaining until our off-peak tariff (to easily add delays to appliances that run overnight)

![Energy Dashboard Annotated](https://user-images.githubusercontent.com/4598068/189481685-e70c3447-18fe-49e1-abd5-c04964399200.png)

# Current Energy Mix
https://github.com/MindFreeze/ha-sankey-chart
This section is driven by a HACS component called Sankey Chart.
More information ... >>

# 0-100% Utilisation

# Daily Cost of Consumption

# Other Stats

# Inverter Utilisation