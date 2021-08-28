# Overview

The point of the Infinity communicating system -- why the ABCD bus exists at all -- is so that the system can operate in equilibrium instead of turning on and off as the temperature oscillates around a setpoint. Equilibrium is more comfortable, and it's also more efficient. When you drive you stay close to the center of your lane, you don't wait to get close to the lane line before you change your steering. That smoothness, anticipating and correcting deviations before they become noticeable, is the goal of a communicating system.

The thermostat's job, like a driver's, is to find that equilibrium. From its own UI, from the Carrier app, and from the SAM, the thermostat obtains information from the user about the desired conditions in the space: temperature setpoints for each zone and one humidity target for the system. It also obtains constraints from the user about what functions it can use (such as mode, fan mode, HRV mode, and auxiliary heat mode). The thermostat issues READ requests to all other components to obtain information about the state of the system. And then it issues WRITE requests to command the components to act to bring the system state into closer conformance with the desired conditions: to cool more if the temperature is rising in COOL mode, to heat more if the temperature is falling in HEAT mode.

# Interacting With the Thermostat

The highest level way to interact with the system is to change the settings of the thermostat and read whatever system status the thermostat provides. This is what the SAM does.

## The Thermostat

The thermostat maintains registers with settings from the end user. These registers are populated but are never read or written unless there is a SAM in the system. The SAM reads these registers to report on settings the user may have made in the Carrier app or at the thermostat itself. The SAM writes these registers to change the settings.

* TStatCurrentParams(3b02) reports current temperature and humidity for each zone, the HvacMode, and the set of zones that are unoccupied.
* TStatZoneParams(3b03) reports the heat and cool setpoints for each zone, the humidity target for each zone, the current timer value for any zone that is on a timed hold, and the name of each zone. Note that the system only uses one humidity target so all active zones should be set to that target. Timed holds no longer really exist with Touch thermostats, as the thermostat doesn't contain its own programmed schedule, but the field remains.
* TStatVacationParams(3b04) indicates whether vacation mode is active and if so the number of hours until it ends. It shows the min and max temperatures allowed for all zones, the min and max humidity allowed for all zones, and the fan mode in use for vacation.
* 3b06 is also read and written by the SAM. It includes a zone bitmap (possibly indicating which zones are valid), and fields for the dealer's name and phone number.

## Other Components

Another way to interact with the system is to change the settings of the components directly, and observe their low-level status. This allows finer-grained control than you might get from the thermostat, but the downside is that this will often fail as the thermostat will override your settings with its own. So mostly we will read the low-level status.

For an HVAC system, one of the most important pieces of data is temperatures. One register, Temperatures(0306), is entirely dedicated to them.

## Commanding the Components

DamperControl(0308) controls the zone dampers attached to the first damper control 0x6001 (zones 1-4) or the second damper control 0x6101 (zones 5-8). The first and second damper control modules are identical and differ only in DIP switch settings. The register has a damper setting for all 8 zones, and the same values are written to both damper controls. The damper control will ignore half of the zones; which half it ignores is controlled by the DIP switches.

HRVState(3404) controls the HRV/ERV attached to either the damper control 0x6001 or the NIM 0x8001. Note that the second damper control (for zones 4-8) should not have an HRV/ERV attached, according to its installation guide. There is one HRV/ERV per system.