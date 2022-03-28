# Setup

## Calibration

## Shade Boss

# Calibration over MQTT

## Receiving a new Max Steps

This causes the device to reboot. This should be a rare occurrence. It requires a new discovery message be sent. Max steps has the config entity category. 

1. New max steps is written to EEPROM
2. Device reboots
3. New max steps is read from EEPROM
4. Max steps is sent as 'open_position' during discovery to Home Assistant
5. Max steps current value is sent as a state to Home Assistant
