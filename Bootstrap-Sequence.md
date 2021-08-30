# Bootstrap Sequence

When the system is initially powered on, it follows certain steps to determine the configuration of the system and initialize it. These steps were observed with an Infinity Touch WiFi Thermostat SYSTXCCITC01-B with firmware CESR131626-03.60, a 58MVC furnace with firmware CESR131312-13, NIM SYSTXCCNIM01 with firmware CESR131332-01, and SAM SYSTXCCSAM01 with firmware CESR131379-03.

During the bootstrap sequence, the device at address 1f01 controls the process. Usually (perhaps always) this is the thermostat. [TODO: test what happens when you boot a system with no thermostat.] This address informs all devices on the bus that the boot sequence is in progress. If a device acting as boot controller sees a frame from 1f01 (sent by a different device), it will cease acting as boot controller. While acting as boot controller, the device responds _only_ to address 1f01 and not to any other address it may have (e.g. when acting as thermostat).

The bootstrap sequence starts by shutting down all heating or cooling systems. Controller 1f01 broadcasts a WRITE frame for register(0305) with value 0000 0000 0000 0000 0000 0000 (6 words, all zero). It then broadcasts a WRITE frame for LegacyHeatPumpStage(3e02) with value 00. It then broadcasts a WRITE frame for register(0605) with value 0000 0000 0000 00 (7 bytes, all zero). Interestingly it broadcasts each of these frames only once.

The next step in the sequence is to probe for devices. The bootstrap controller starts by attempting to READ register(030a) from thermostat 2001 (twice). If a response is received, presumably the controller ends the bootstrap sequence.

Probing continues by attempting to READ a sequence of registers from devices at various addresses. Each register is read twice before moving to the next. The sequence observed is:
* heat pump 5601, queried for registers 0704, 0705, 0706, 0707, and 0715
* air handler 4201, queried for registers 030d, 031b, and 0404
* heat pump 5601 again
* SAM 9201, queried for DeviceInfo(0104) [value]
* zone damper 6001, queried for Temperatures(0302)
* zone damper 6101, queried for Temperatures(0302)
* air handler 4001, queried for register(041c) [NACK]
* heat pump 5101, queried for register(061f)
* heat pump 5201, queried for register(061f)
* heat pump 5601, queried for register(061f)
* NIM 8001, queried for register(3405) [value: 01 00 00]
* heat pump 0e01, queried 10 times for LegacyHeatPumpTemperatures(3e01)
* heat pump 0e01, queried 10 times for register(3e0a)
* heat pump 5601 again
* air handler 4201 again

The next step in probing is to attempt to READ DeviceInfo(0104) from heat pump and air handler addresses. In our system, this starts with air handler 4001 which obtains an ACK06 response and then continues with 4201, 5001, 5101, 5201, 5401, and 5601, all of which receive no response.

Next it attempts to READ AirHandler06(0306) from air handler 4001 which obtains an ACK06 response. It then attempts to read register(030a) from 4201, 5001, 5101, 5201, 5401, and 5601.

The last step in probing is to attempt to READ from air handler 4201 the registers 0403, 0407, and 040b.

At this point the _bootstrap sequence_ is complete. The thermostat has verified that it is the only thermostat on the bus, whether there is a NIM and/or SAM in the system, whether there are zone dampers, and the types of air handlers and heat pumps, if any, that are on the bus. The address 1f01 will no longer be used, and the thermostat will begin responding (to the SAM, for example) at its usual address 2001.

## Thermostat Initialization Phase 1: Re-probing

Once the bootstrap sequence is complete, the thermostat knows that the system contains the minimum responsive devices needed to function, and it has reasonable assurance that there is no other device on the bus that thinks it's the thermostat (because it would have tried to be bootstrap controller). But it doesn't know the details of how to communicate with the system devices, and it can't be sure that no other devices are waiting to complete their self-tests and communicate. (Some devices might have different power sources, for example.) During the thermostat's initialization phase it will characterize the system it will later attempt to control.

At first, the thermostat reprobes for the most modern air handler 4201 and most modern heat pump 5601. It reprobes for zone dampers 6001 and 6101. And it reprobes for legacy heat pumps 0e01 and 5001.

Next the thermostat probes for Infinity Smart Sensors at 2101 (the Smart Sensor for zone 1) through 2801 (the Smart Sensor for zone 8) using register(041e).

Next it reprobes (again!) various registers for the most modern air handler 4201 and the most modern heat pump 5601. Then it probes DeviceInfo(0104) for modern air handlers and heat pumps: 4201, 5001, 5101, 5201, 5401, and 5601.

## Thermostat Initialization Phase 2: State Acquisition

At this point I'd say the thermostat is no longer looking for new devices, it's trying to find the state of the devices it has. But just because an important device didn't respond in Phase 1 doesn't mean we won't ask it for its state here...

It starts by reading AirHandler06(0306) from 4001, and then reads register(030a) from 4001, 4201, 5001, 5101, 5201, 5401, and 5601. Then it tries again to read from 4201 and 5601. It moves on to reading register(3405) from 6001, 6101, and the poor neglected NIM 8001, and then it reads a zillion heat pump state variables from every kind of heat pump, and Temperatures(0302) from the zone dampers 6001 and 6101. It finishes by reading registers 0402, 0403, and 0409 from air handler 4001. Well it doesn't quite finish, because it tries a bunch of those again (including the Smart Sensors). And then it finishes.

## Thermostat Initialization Phase 3: Shutdown Under Control

The first three frames issued in the bootstrap process were writes to control registers to shut things down. Between then and now, no control register has been written. That needs to change sometime, and that time has finally come. You know that Phase 3 has begun when you see the first WRITE. In this phase, we will only WRITE to addresses that have responded to us in the past -- finally. We'll continue to shut things down but with more confidence and verification that the devices are listening to us.

The general strategy in this section is to keep re-issuing WRITE frames over a period of time until you're sure it "took." Likewise you keep re-issuing READ frames to verify state changes. These all interleave, but I will condense them to the core and break them out by device.

### Air Handler 4001

It tries to WRITE register(0418), in my system receiving a NACK 0a. It then tries to READ register(041b), also receiving a NACK 0a. It then WRITEs to LastStatus(031c) with an initial byte of 0x21 and the rest zeroes. Receiving an ACK06 00, it moves on to READ registers 0304, 0306, and 030a.

It READs back LastStatus(031c) and observes that the initial byte is the same and the message and severity are populated (severity 3).

It tries to WRITE register(0418) with value 5a030f, but gets NACK 0a in return. It then READs registers 0404 and 040d, getting NACK 0a for the latter. Later it READs 0402 and 0409 successfully.

It WRITEs register(0305) with value 0000 0000 0000 0000 0000 0078, WRITEs UntitledAirHandler03(0403) with value 0001 0100, WRITEs UntitledAirHandler(0409) with value 0001 0000, and WRITEs UntitledAirHandler(0307) with value 0000 0000.

### NIM 8001

It READs HRVState(3404) and then issues a WRITE to turn it off. It then WRITEs all zeros to register(0305).

### register(030d) and register(0316)

Register(030d) is READ from air handler 4001, NIM 8001, and SAM 9201 at about the same time. Register(0316) is READ from air handler 4001 and NIM 8001 at about the same time.

Later, after the initial control WRITEs, Temperatures(0302) is READ from both at about the same time.

Then UnknownOneByte(030e), UnknownThreeByte(0310), and UnknownThreeByteBookend(0311) are READ from both at about the same time.

## Thermostat Initialization Phase 4: Run the Fan

This starts with several WRITEs to air handler 4001. The first is to LastStatus(031c) with an initial byte of 0x20 and the rest zeroes, and the second is to register(0305) with value 0000 0000 0330 0000 0000 0078 -- the 0330 word was zero in Phase 3. It continues to WRITE the same values to UntitledAirHandler03(0403), UntitledAirHandler(0409), and UntitledAirHandler07(0307) as it did in Phase 3.

It then READs from LastStatus(031c) and observes that the new status code 0x20 has a new message and severity 2.

The status READs from air handler 4001 have continued (registers AirHandler06(0306), 300a, 0404, and 040d). Eventually 0306 starts to show a nonzero BlowerRPM and the last byte changes from 00 to 08, and register(0404) shows changed status. Then the thermostat writes to LastStatus(031c) with an initial byte of 0x2b.

It then READs from LastStatus(031c) and observes that the new status code 0x2b has a new message and severity 1. BlowerRPM continues to climb.

It then WRITEs to LastStatus(031c) with an initial byte of 0x2b and the rest zeroes. It READs and observes that the new status code has a new message and severity 2. It then writes to register(0305) with all zeroes.

## Steady State Behavior

After initialization the thermostat will continue to periodically READ DeviceInfo(0104) from other devices, and the SAM will continue to periodically READ DeviceInfo(0104), TStatCurrentParams(3b02), TStatZoneParams(3b03), TStatUntitled(3b06) from the thermostat, to verify that bus communication continues.

## Notes

Air handler 4001 attempts to read register(030a) from device 4101 as soon as power is applied; it does not wait for the boot sequence to be initiated. It will continue these (almost always futile) attempts until its power is removed.

A SAM that has been previously configured in a successful bootstrap sequence will continue its attempts to read registers from the thermostat 2001 while the bus is down and during the initial bootstrap process: SysTime(0202), register(0420), DeviceInfo(0104), register(3003), register(3005), register(3104), TStatCurrentParams(3b02), TStatUntitled(3b06).