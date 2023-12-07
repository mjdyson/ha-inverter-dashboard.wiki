Welcome to the ha-inverter-dashboard wiki!

# Introduction
Having recently installed a solar + battery system in my house, I soon realised that there are limitations on how much power the hybrid inverter could provide - especially when all of the high-draw kitchen appliances are running at once. The main goal has been to reduce reliance on the grid and working as much as possible within the capabilities of the system. Communicating the intricacies of the system with my family has been hard, so as a result, I decided to create a Home Assistant dashboard to help out. It takes into account all of the variables and offers an easy to digest visualisation on how much headroom there is left in the system.

In order to get the data in near real time (around every 2-3 seconds), I bought Solar Assistant. This feeds live data over MQTT to HA and has been well worth the money. 
[https://solar-assistant.io/](https://solar-assistant.io/)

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

![Energy Dashboard Annotated](https://github.com/mjdyson/ha-inverter-dashboard/assets/4598068/df4896e9-be3a-47d2-86f5-5c83d3c00ddf)

# Current Energy Mix
This section is driven by a HACS component called Sankey Chart. [https://github.com/MindFreeze/ha-sankey-chart](https://github.com/MindFreeze/ha-sankey-chart)

Guidance through this card is going to be heavily dependent on the entities you have in your system and how you want them displayed. Use my example as a formatting guide. The important thing is that you create children links from the items you display on the left, to the entities on the right. 

My thoughts were to have all of my providers on the left, and the consumers on the right.

* Grid power (red / bad), drives house load and battery charging
* Solar power (orange / like the sun), drives house load, battery charging and export
* Battery power (green / good), drives house load and export (maybe)

```
type: vertical-stack
title: Energy Usage
cards:
  - type: custom:sankey-chart
    header: Energy Usage
    height: 370
    show_names: true
    wide: true
    round: 2
    unit_prefix: k
    sections:
      - entities:
          - entity_id: sensor.grid_power_in
            name: from grid
            color: red
            children:
              - sensor.load_power_calc
              - sensor.battery_power_charge
          - entity_id: sensor.battery_power_discharge
            name: from batteries
            color: green
            children:
              - sensor.load_power_calc
              - sensor.grid_power_out
          - entity_id: sensor.pv_power
            name: from solar
            color: orange
            children:
              - sensor.load_power_calc
              - sensor.battery_power_charge
              - sensor.grid_power_out
      - entities:
          - entity_id: sensor.load_power_calc
            name: house load
            color: grey
          - entity_id: sensor.battery_power_charge
            color: green
            name: battery charging
          - entity_id: sensor.grid_power_out
            color: red
            name: grid power out
view_layout:
  grid-area: graph
```

# 0-100% Utilisation
This bar card needs a bit of setting up. with some template sensors. You'll want to use the templates.yaml file to add some of the following code in.
[https://www.home-assistant.io/integrations/template/](https://www.home-assistant.io/integrations/template/)

I defined utilisation as the current usage as a percentage of the total available (or demand/max * 100)

The maximum my hybrid inverter can output is 5kW.
The maximum my batteries can output is 3kW. 
The actual maximum output at any given time is variable:
* During the darkness of night, the maximum "green" output is from the batteries alone, or 3kW
* During the brightest day of sunshine, the maximum green output is 5kW from solar power alone.
* In cases when solar is not so strong, my batteries will top up the green output to 5kW max (e.g. 2kW Solar + 3kW Batteries)

To calculate the max output I assumed that 3000W are always available, except when my batteries at at 20% or less (this is the minimum SoC I maintain to protect the batteries). The else condition is for when my batteries are no longer outputting, just take solar power. 

```
- name: "Inverter Max Output"
  unit_of_measurement: "W"
  state: >-
    {% if (states.sensor.battery_state_of_charge.state | float > 20) -%} 
      {{ 3000 + states.sensor.pv_power.state | float }}
    {%- else -%}
      {{ states.sensor.pv_power.state | float }}
    {%- endif %}
```

The next issue to overcome, was to cap my max output at 5000W. In truth, I could have incorporated this into the previous step, but I like to show my working.

```
- name: "Inverter Max Output Capped"
  unit_of_measurement: "W"
  state: >-
    {% if (states.sensor.inverter_max_output.state | float > 5000) -%} 
      {{ 5000 }}
    {%- else -%}
      {{ states.sensor.inverter_max_output.state }}
    {%- endif %}
```

The final part for the template sensors is the utilisation value. Here, the load_power state is the instantaneous PV output from the panels coming direct from Solar Assistant's MQTT feed into HA.

```
- name: "Inverter Utilisation"
  unit_of_measurement: "%"
  state: >-
    {{ (states.sensor.load_power.state | float / states.sensor.inverter_max_output_capped.state | float * 100) | round(0) }}
```

The bar card itself is quite straightforward.
I added an extra horizontal stack in the process so that I could fit the other entity cards to the side.

```
- type: vertical-stack
  cards:
    - type: horizontal-stack
      title: Inverter
      cards:
        - type: custom:bar-card
          height: 550px
          direction: up
          positions:
            icon: 'off'
            indicator: inside
            name: outside
          severity:
            - color: Green
              to: '25'
              from: '0'
            - color: Orange
              from: '26'
              to: '75'
            - color: Red
              from: '76'
              to: '100'
          entities:
            - entity: sensor.inverter_utilisation
              name: Inverter utilisation
```

# Daily Cost of Consumption

# Other Stats

# Inverter Utilisation