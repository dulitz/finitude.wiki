# Status

Finitude reliably exports data from the Carrier/Bryant ABCD bus to [Prometheus](https://prometheus.io/). The known tables/registers are exhaustively documented in [well-commented Python](https://github.com/dulitz/finitude/blob/master/registers.py).

Finitude exports all the data that was known to the now-unmaintained project [Infinitive](https://github.com/acd/infinitive/blob/master/infinitive.go), including
* blower RPM,
* state, a/k/a "demand:" whether the system is actively heating or cooling,
* whether operating at stage 1 or stage 2, and
* cooling, heating, and humidity setpoints.

It also exports data that was not known by Infinitive and is not reported by SAM, including
* the damper positions for each zone, indicating how the available heating/cooling capacity is being allocated between zones,
* HRV/ERV state: whether it is ventilating and at what speed,
* heat pump internal temperatures and the Leaving Air Temperature sensed by the damper control, and
* model and serial number information for each device on the ABCD bus.

Finitude also tracks unknown frames for later analysis and provides a useful set of functions for decoding the meaning of fields in frames.

# Goals

* Export humidifier state.
* Change the HRV/ERV mode without being at the thermostat. SAM does not support this.
* Change the heat pump vs. furnace-or-resistive vs. system-in-control setting without being at the thermostat. This would allow switching from heat pump to gas furnace when electricity load must be limited. SAM does not support this.
* Emulate an Infinity Smart Sensor to set the thermostat's representation of the current temperature of a zone.
* Read and reset reminder settings for consumables.
* Set occupancy status of each zone. The Infinity Remote Sensor does not do this.

# Plan

1. [done] Refactor and clarify the code.
2. [done] Learn and document the segment addressing scheme for WRITE to certain registers. Infinitive called this "flags."
3. Observe SAM writing new setpoints to thermostat registers, including humidity targets.
4. Observe any register changes when HRV/ERV modes are modified at the thermostat.
5. Observe any register changes when heating control modes are modified at the thermostat.
6. Create a Grafana dashboard for the current state of the system.
  * all settings (from below)
  * heating/cooling state and stage
  * humidifier state
  * HRV/ERV state
  * air handler fan speed
  * percentage used of filter, UV lamp, humidifier pad, and ventilator pad
  * dealer name and phone
7. Create an API to change setpoints and modes.
  * set system mode
  * set per-zone cool setpoint, heat setpoint, and fan mode
  * set per-zone occupancy
  * set per-zone humidity target
  * reset to 0% used of filter, UV lamp, humidifier pad, and ventilator pad
  * set zone names
  * set vacation mode, number of hours, temp range, humidity range, fan mode
8. Emulate a Smart Sensor using temperature data from SmartThings
9. Emulate a remote humidity sensor using humidity data from SmartThings
10. Emulate a damper control module using third-party damper controllers via e.g. SmartThings