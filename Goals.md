I had a few requirements for this that it needed to accomplish to be succesfull to me. There are also some things that others might consider requirements and while I designed this ultimately for myself, I wanted to explain why I didn't have those requirements and how you might modify this repository to make those changes if you so desired.

My requirements
* Automatic opening and closing the blinds around sunset
  * At sunrise + 3 hours the blinds should open. At sunset - 3 hours the blinds should close. 
  * Ideally times are easily configurable and controlled through an external system (Home Assistant or Google Home) to keep the blind simple
* In-place calibration
  * In the event of a power loss, drift or other calibration issue, I should be able to fix the issue without removing the blind from the wall
  * Should be able to send commands to the device to lower or raise each motor individually by a set number of steps 
  * Should be able to send a new current position or new state without having to manually intervene with the device itself (through a UI is fine)
* Recovers from a power loss if the blind is OPEN or CLOSED (ie not MOVING)
  * The blind should not require intervention if power is lost while the blind is not moving
  * If the blind loses power while moving, it is acceptable for it to require a recalibration, this should be rare enough to virtually never happen
  * It would be a nice to have if it never required recalibration due to power loss

Common requirements but ones I did not have
* Automatic calibration
  * This would be an end-stop or some other mechanism to reset the open/closed positions
  * This is a nice to have that I was not able to devise an elegant cost effective solution to (open to ideas, discussed below)
* Manual operation if Home Assistant or WiFi is down
  * Would require some kind of button or remote
  * May be worth doing for tweaking or resetting the calibration easily
* Manual operation if Power is out
  * Would need some kind of mechanical release of the motor gears
* Recovering from an unfinished close/open during Power outage
  * Hopefully this is an unlikely scenario but if power is lost during an open/close the blind will need to be reset and recalibrated
* Supporting any state between OPEN and CLOSED
  * It seems pretty typical to want the blinds half open or say 25% open but I just want them open or closed
  * Potentially there could be implications for recovering from power off if you lose power at a partial position
  * Though this could be mitigated by changing the requirement to: Recovers from a power loss if power was not lost while MOVING. 

Investigated solutions:
* Remembering the position using FLASH/EEPROM
  * Limited writes, could eventually stop working. 
  * Could use an external EEPROM chip that saves automatically on power off but that would increase the cost and complexity
  * Could still be viable if you don't save to FLASH often, for instance only saving twice per day at 100k flashes would work for over 100 years 
  * Supposedly easy to capture shutdown with [2 capacitors and a resistor](https://www.youtube.com/watch?v=i2YsKacRZOs) but still adds complexity
  * And then there is something like (EEPROMR_rotate)[https://github.com/xoseperez/eeprom_rotate/blob/master/examples/ota/ota.ino] which will rotate different EEPROM sectors keeping your writes even higher.
* Remembering the position using MQTT
  * You can retain messages using an MQTT flag and both the MQTT integration and ESPHome support retain
  * The MQTT integration supports retain for all command messages (position, tilt, state) and not individually. 
  * This is typically considered a 'bad idea' if there is other control outside of MQTT, say a physical button on the device, because then the MQTT retained state will mismatch the device state.
* Detecting the motor stalling as an end stop
  * The motor I chose has a very low power draw in (40mA normal, 500mA stall) so you need a high sensitivity low noise low current sensor. 
  * I tried the ACS712 5A but it did not work for this application
* A mechanical end-stop
  * I can't find room for one - there is less than 1/4 inch space between blind and frame. 
  * Have not given up but fitting one in seems unlikely. 
* Using a magnetic encoder instead of an optical one
  * Vertical space is at a premium so putting it above the motor (not ideal if the coupling breaks anyway) or below the drive gear are not really options
  * And coupling it (as the optical one is) as far as I can tell would require an additional circuit board or breakout board, the optical sensor does not
* A mechanical encoder may be an interesting approach
  * Not sure how much additional engineering this would take and if it could be fit into the small space. Something like [this](https://kzread.info/dash/how-it-s-work-blind-motor-mechanical-endstop/nn2YxsetnqTNlso.html).