Placed in the _/config/vent-settings/_ are three JSON documents: heat_night.json, heat.json, and cool.json.
While most key-value pairs are the same in all three, there are differences in "min_position" per my sonic and thermal comfort preferences for different situations.
## Example
Each is structured in a similar fashion. As an example, here is the content of the heat_night.json:
```JSON
{
  "vstw": [
    {
    "vent": "group.dining_room_vents", 
    "sensor": "sensor.kitchen_temperature_2", 
    "target": "input_number.dining_room_keen_target",
    "weight": 1,
    "min_position": 10
  },
  {
    "vent": "group.hallway_bathroom_vents", 
    "sensor": "sensor.hallway_bathroom_temperature_2", 
    "target": "input_number.hallway_bathroom_keen_target",
    "weight": 0.5,
    "min_position": 5
  },
  {
    "vent": "group.living_room_vents", 
    "sensor": "sensor.living_room_temperature_2", 
    "target": "input_number.living_room_keen_target",
    "weight": 1,
    "min_position": 10
  },
  {
    "vent": "group.office_vents", 
    "sensor": "sensor.office_temperature_2", 
    "target": "input_number.office_keen_target",
    "weight": 0.5,
    "min_position": 11
  },
  {
    "vent": "group.primary_bedroom_vents", 
    "sensor": "sensor.master_bedroom_temperature_2", 
    "target": "input_number.primary_bedroom_keen_target",
    "weight": 0.75,
    "min_position": 12
  },
  {
    "vent": "group.primary_bathroom_vents", 
    "sensor": "sensor.master_bathroom_temperature_2",  
    "target": "input_number.primary_bathroom_keen_target",
    "weight": 0.5,
    "min_position": 5
    }
  ]
}
```

## Structure of the file

The JSON file contains an array of objects under the key "vstw." Each object represents a configuration for a specific vent in a particular room. The file has six objects representing six different rooms: dining room, hallway bathroom, living room, office, primary bedroom, and primary bathroom.

## Key-Value Pairs Explanation

1. **vent**: This key contains a string value representing the unique identifier for the group of vents in the room. Each room's vent group is named using the format `group.<room_name>_vents`. This corresponds to the name of the vent entities in Home Assistant.

2. **sensor**: This key contains a string value representing the unique identifier for the temperature sensor in the respective room. Each room's sensor is named using the format `sensor.<room_name>_temperature`.

3. **target**: This key contains a string value representing the unique identifier for the target temperature input in the respective room. Each room's target temperature input is named using the format `input_number.<room_name>_keen_target`.

4. **weight**: This key contains a numeric value (a float) representing the weight factor for the room's vent. The weight is not used directly for vent position calculation but rather for calculating the mean of all the vents in the system. Some vents are larger and therefore have a higher weight when the airflow is considered, and how much a particular vent being opened or closed affects the pressure in the system. This is not highly scientific. I based the weights on their opening dimensions and the apparent duct ceiling outlet sizes.

5. **min_position**: This key contains an integer value representing the minimum position (in percentage) to which the vent can be set. This value prevents the vent from being closed completely, ensuring a minimum level of airflow. If this value is not present, the Node-Red function calculating the positions of the vents will use the MIN_POSITION constant.

