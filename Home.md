# Status

Finitude reliably exports data from the Carrier/Bryant ABCD bus to [Prometheus](https://prometheus.io/). The known tables/registers are exhaustively documented in [well-commented Python](https://github.com/dulitz/finitude/registers.py).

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
* Set occupancy status of each zone. The Infinity Remote Sensor does not do this. The SAM does support it.

# Plan

1. [done] Refactor and clarify the code.
2. [done] Learn and document the segment addressing scheme for WRITE to certain registers. Infinitive called this "flags."
3. Observe SAM writing new setpoints to thermostat registers, including humidity targets.
4. Observe any register changes when HRV/ERV modes are modified at the thermostat.
5. Observe any register changes when heating control modes are modified at the thermostat.
6. Test writing setpoints to the thermostat.
...
low. Test writing occupancy status and vacation state.