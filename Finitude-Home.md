# Status

* Finitude reliably exports data from the Carrier/Bryant ABCD bus to [Prometheus](https://prometheus.io/).
* The known tables/registers are exhaustively documented in [well-commented Python](https://github.com/dulitz/finitude/registers.py).
* Finitude exports all the data that was known to the now-unmaintained project [Infinitive](https://github.com/acd/infinitive/blob/master/infinitive.go), including blower RPM, whether the system is actively heating or cooling, and whether at stage 1 or stage 2.
* It also exports the damper positions for each zone, indicating how the available heating/cooling capacity is being allocated between zones. SAM does not report this.
* It also exports HRV/ERV state: whether it is ventilating and at what speed. SAM does not report this.
* It also exports model and serial number information for each device on the ABCD bus and tracks unknown frames for later analysis.

# Goals

* Export humidifier state. SAM does not report this.
* Change the HRV/ERV mode without being at the thermostat. SAM does not support this.
* Change the heat pump vs. furnace-or-resistive vs. system-in-control setting without being at the thermostat. This would allow switching from heat pump to gas furnace when electricity load must be limited.
* Emulate an Infinity Smart Sensor to set the thermostat's representation of the current temperature of a zone.

# Non-Goals

* Set occupancy status of each zone. The Infinity Remote Sensor does not do this and the SAM does not support it. Any "smart home" style integration can change the setpoints based on its occupancy model, so there is little reason to support this.

# Plan

* 