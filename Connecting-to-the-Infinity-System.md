# Physical Bus

The Carrier/Bryant ABCD bus is RS-485 on ABC. Standard cheap RS-485 adapters seem to work. Connect A to D+, B to D-, and C to Common or ground. _Do not connect D to anything on your adapter,_ as it is 24 VAC hot. Carrier recommends ordinary thermostat wire, 22 AWG or larger, or 20 AWG for runs over 100 feet. Solid, stranded, shielded, unshielded, all should work fine according to Carrier.

An RS-485 bus works best when it is a loop, with no stub segments. Second best is to unroll the loop so there are exactly two endpoints, again with no stub segments. If you add a stub segment for your RS-485 adapter, keep it short. Most modern RS-485 adapters do not need extra termination resistors. If yours has a termination setting I recommend disabling it. Check that your thermostat still communicates properly with the rest of your system after you attach your adapter.

The bus operates at 38400 bps, 8-N-1.

# Framing Protocol

The ABCD bus uses a bespoke protocol, not Modbus or anything you might be previously familiar with. Each frame has a source address, a destination address, a function (READ, WRITE, ACK, NACK, etc.), a length, data (depending on the function), and a CRC word. In response to a READ frame, the destination sends an ACK containing the requested data, or NACK if the data cannot be read. In response to a WRITE frame, the destination sends an ACK confirming the write or NACK if the data cannot be written.

Multiple devices can try to send a message at the same time and step on each other, so recipients discard any frames with an invalid CRC, and senders resend any frame that doesn't get a response (ACK or NACK) from the destination.

Multibyte fields such as CRC are always big-endian (the most significant byte goes first).

[frames.py](https://github.com/dulitz/finitude/blob/master/frames.py) is the most precise documentation for this protocol.

# Devices

| Device Class | Address Range | Description |
| ------------ | ------------- | ----------- |
| thermostat   | 1900 - 20ff, usually 2001 | e.g. Infinity Touch Thermostat; maximum 1 per system; all the brains of the outfit are here |
| sensor       | 2100 - 28ff, usually 2201 | Infinity Smart Sensor SYSTXCCSMS01; maximum 8 per system; zone 1 sensor 2101, zone 2 2201, ... zone 8 2801 |
| air handler and/or furnace | 4000 - 43ff, usually 4001, 4101, or 4201 | 58MVC at 4001 |
| heat pump    | 5000 - 53ff, usually 5001, 5101, or 5201 | 25VNA8 at 5201 |
| damper controller | 6000 - 61ff, usually 6001 | controls HRV/ERV and damper positions for a multi-zone system; maximum 2 per system; 6001 zones 1-4, 6101 zones 5-8 |
| NIM          | 8000 - 80ff, usually 8001 | controls a non-communicating air conditioner or HRV/ERV; maximum 1 per system |
| SAM          | 9200 - 92ff, usually 9201 | provides an RS-232 ASCII interface for controlling some parts of the system |
| service tool | ?? | takes over from thermostat when servicing a heat pump, allows tech to control system from heat pump location |
| broadcast    | f1f1 | thermostat broadcasts date and time to this address |

The second byte of a device address is always observed to be 01. Rumor has it that Carrier commercial HVAC systems might use other values in the second byte of the address.

The thermostat issues most READ or WRITE requests to other devices. The SAM issues a few READ and WRITE requests to the thermostat and none to other devices. Air handler 4001 attempts to read from 4101 periodically but we have never observed a response since all our systems have only one air handler. The other devices are never observed to act as bus master; they only respond to READ or WRITE requests issued by the thermostat or SAM.

# Tables, Registers, and Segments

A device's state is read by reading its registers, and the device is controlled by writing its registers. Each register has a _register number_, an arbitrary _name_ that we have given it, and _contents_ that are a fixed length in bytes. Fields are defined at fixed byte offsets within the register contents. Each field has a specific meaning or function. The register as a whole may be read-only or read-write, but even for a read-write register not all fields may be writable.

For one register number, the fields are generally the same among all devices in a device class (that is, any damper controller will have the same fields), but the same register number on a different device class (say, an air handler) may have different fields.

> _Example:_ Damper controller register 0319 is named `DamperState` and is read-only. It contains one field that is 8 bytes long. The first byte represents the damper position for zone 1, the second byte the damper position for zone 2, and so on up to zone 8. Damper position 0 represents a fully closed damper, while 0x0f represents a fully open damper. A damper position of 0xff means that this damper controller does not have that zone.

The high order portion of the register number is the table number. A table is simply a group of registers. Tables have names stored in the device itself. While this fact is interesting, it's not helpful for our purposes. The registers within a single table may have some kind of similar purpose, or they may not.

Some writable registers are _segmented:_ each field belongs to one segment. Segments are numbered as powers of two: the first segment is 1, the second 2, the third 4, the fourth 8, the fifth 0x10, etc.

# Reading and Writing Registers

To read the register of a device, send it a READ frame containing a _three byte_ register number; the most significant (first) byte is always zero. If the device is functional, and if your frame was not stepped on by some other bus master, and if your register number is valid, the device will respond with an ACK06 frame that includes the register number followed by the contents of the register. If the device is not functional it will not respond; if your frame was clobbered by another sender your message will be ignored; and if your register number is invalid, the device will respond with a NACK frame.

Writing a register is more complex. You send a WRITE frame containing the three byte register number, followed by a three byte segment mask _if the register is segmented,_ followed by the new contents of the register. If the register is not segmented, the WRITE frame does not contain a segment mask and the WRITE will replace the contents of the entire register. If the register is segmented, the segment mask is required and it indicates which segments should be replaced by the data in the WRITE frame. The segment mask is the logical-OR of all the segment numbers that should be replaced by data in the WRITE frame.

> _Note_ that regardless of the values in your segment mask, the WRITE frame must include "new contents" that span the whole length of the register. But for segments whose segment numbers are not OR'ed into the segment mask, those portions of the data are ignored.

For unsegmented registers, the length of the WRITE payload should be the sum of the register length plus 3 (for the register number). For segmented registers, the length of the WRITE payload should be the sum of the register length plus 6 (for the register number and segment mask). If
* the register number is valid, and
* the register is writable, and
* the segment mask is valid for a segmented register, and
* the length of the WRITE frame is valid for the register's length, and
* the data in the fields is within range, and
* the device is functional, and
* your frame was not stepped on by another sender,

then the device will respond with an ACK06 frame containing one data byte with value 0. If the register number is invalid, or if the segment mask is invalid or missing for a segmented register (or present for a non-segmented register), or if the length is incorrect, the device will respond with a NACK frame.

> _Note_ that you must be prepared to resend your WRITE until you receive an ACK06 (or NACK), since your WRITE may have been clobbered by another bus master.

[registers.py](https://github.com/dulitz/finitude/blob/master/registers.py) is the most precise documentation of what registers exist and what their fields mean.

# The System

The point of the Infinity communicating system -- why the ABCD bus exists at all -- is so that the system can operate in equilibrium instead of turning on and off as the temperature oscillates around a setpoint. Equilibrium is more comfortable, and it's also more efficient. When you drive you stay close to the center of your lane, you don't wait to get close to the lane line before you change your steering. That smoothness, anticipating and correcting deviations before they become noticeable, is the goal of a communicating system.

The thermostat's job, like a driver's, is to find that equilibrium. From its own UI, from the Carrier app, and from the SAM, the thermostat obtains information from the user about the desired conditions in the space: temperature setpoints for each zone and one humidity target for the system. It also obtains constraints from the user about what functions it can use (such as mode, fan mode, HRV mode, and auxiliary heat mode). The thermostat issues READ requests to all other components to obtain information about the state of the system. And then it issues WRITE requests to command the components to act to bring the system state into closer conformance with the desired conditions: to cool more if the temperature is rising in COOL mode, to heat more if the temperature is falling in HEAT mode.

## User I/O

The thermostat maintains registers with settings from the end user. These registers are populated but are never read or written unless there is a SAM in the system. The SAM reads these registers to report on settings the user may have made in the Carrier app or at the thermostat itself. The SAM writes these registers to change the settings.

* TStatCurrentParams(3b02) reports current temperature and humidity for each zone, the HvacMode, and the set of zones that are unoccupied.
* TStatZoneParams(3b03) reports the heat and cool setpoints for each zone, the humidity target for each zone, the current timer value for any zone that is on a timed hold, and the name of each zone. Note that the system only uses one humidity target so all active zones should be set to that target. Timed holds no longer really exist with Touch thermostats, as the thermostat doesn't contain its own programmed schedule, but the field remains.
* TStatVacationParams(3b04) indicates whether vacation mode is active and if so the number of hours until it ends. It shows the min and max temperatures allowed for all zones, the min and max humidity allowed for all zones, and the fan mode in use for vacation.
* 3b06 is also read and written by the SAM. It includes a zone bitmap (possibly indicating which zones are valid), and fields for the dealer's name and phone number.

## Reading System State

For a thermostat, one of the most important pieces of data is temperatures. One register, Temperatures(0306), is entirely dedicated to them.

## Commanding the Components

DamperControl(0308) controls the zone dampers attached to the first damper control 0x6001 (zones 1-4) or the second damper control 0x6101 (zones 5-8). The first and second damper control modules are identical and differ only in DIP switch settings. The register has a damper setting for all 8 zones, and the same values are written to both damper controls. The damper control will ignore half of the zones; which half it ignores is controlled by the DIP switches.

HRVState(3404) controls the HRV/ERV attached to either the damper control 0x6001 or the NIM 0x8001. Note that the second damper control (for zones 4-8) should not have an HRV/ERV attached, according to its installation guide. There is one HRV/ERV per system.

# Bootstrap Sequence

When the system is initially powered on, it follows certain steps to determine the configuration of the system. [TODO: find out what these are, because no one has written these down]

# Analysis

The documentation of every field, and indeed the idea that a particular set of bytes form a field, was the product of someone's work. This section describes how to suss out the meaning or function of an unknown field.

