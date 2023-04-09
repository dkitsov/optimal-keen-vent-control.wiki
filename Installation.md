# Prerequisites
## Home Assistant
## Node-RED
Node-RED needs to be installed and functioning.
## zigbee to control the vents
One of the zigbee integrations functioning in HA, with keen vents mapped and functioning. For example, I use Mosquitto broker to talk to a Rpi3 that is running Zigbee2MQTT working with deconz—but there are so many other options.  
You should be able to control the vents from the Home Assistant front end, with the 100% value corresponding to fully open and the 0% value corresponding to fully closed for the Keen Vents.
## Home Assistant climate control and room sensors
ecobee, or any other climate control system supported by HA that exposes the remote, per-room temperature sensors to HA. Alternatively, room sensors independent of the climate control system (thermostat) can be used. Still, there will be less of an alignment between what the thermostat will believe is the current house temperature (including the rooms), and the run times may not be perfectly aligned with the needs of the per-room climate control if these are not a part of the same climate control system.  
You will need a sensor in every room you have a vent.
Currently, Optimal Keen Vent Control does not account for rooms without vents, even if a room has a temperature sensor.
## Keen or other vents

## Nice to have
File Editor, a HA Official add-on—this will allow for modification of various configuration files, making it all work.  
I like to use Studio Code Server (also a HA add-on)

# Installation
## vent-settings folder
This folder needs to be placed in the **/config/**
You may want to remove or rename two or more of the .json files in that folder, depending on how many thermostats and AC units you have. If you choose to rename any of the .json files to suit your setup, you must edit the '…Vent Heat Settings' nodes in the Node-red flow accordingly.

## [Optimal Keen Vent Control.json](https://github.com/dkitsov/optimal-keen-vent-control/blob/main/Node-RED%20Flow/Optimal%20Keen%20Vent%20Control.json)
Import a flow using the Import command in Node-RED
You will have to modify the flow and the content of some of the nodes to make it work for your setup.
For example, the @dkitsov does not have two thermostats and only has one AC unit, so all of the 'Theatre' nodes were removed from the node tree.

## optimal-keen-vent-control.yaml
Place this into the /config/packages.

Edit the /config/configuration.yaml to include:
```yaml
homeassistant:
  packages: !include_dir_named packages
  
```
You'll need to edit this file to align with your setup.
