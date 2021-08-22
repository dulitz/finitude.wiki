# Status

* Finitude reliably exports data from the Carrier/Bryant ABCD bus to Prometheus.
* The known tables/registers are exhaustively documented in [well-commented Python](https://github.com/dulitz/finitude/registers.py).
* Finitude exports all the data known to [Infinitive](https://github.com/acd/infinitive/blob/master/infinitive.go), including blower RPM, whether the system is actively heating or cooling, and whether at stage 1 or stage 2.
* It also exports the damper positions for each zone, indicating how the available heating/cooling capacity is being allocated between zones. SAM does not report this.
* It also exports HRV/ERV state: whether it is ventilating and at what speed. SAM does not report this.
* It also exports model and serial number information for each device on the ABCD bus and tracks unknown frames for later analysis.

# Goals

* Export humidifier state. SAM does not report this.
* Change the HRV/ERV mode without being at the thermostat..SAM does not support this.
* Change the heat pump / furnace-or-resistive / system-in-control setting without being at the thermostat.
* Set occupancy status of each zone. The Carrier Infinity Remote Sensor does not do this and the SAM does not support it.
* Emulate a Carrier Infinity Smart Sensor to set current temperature of a zone.

# Plan

* 