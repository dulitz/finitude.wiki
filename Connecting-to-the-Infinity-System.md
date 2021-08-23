# Physical Bus

The Carrier/Bryant ABCD bus is RS-485 on ABC. Standard cheap RS-485 adapters seem to work. Connect A to D-, B to D+, and C to Common or ground. _Do not connect D to anything on your adapter,_ as it is 24 VAC hot.

An RS-485 bus works best when it is a loop, with no stub segments. If you add a stub segment for your RS-485 adapter, keep it short. Most modern RS-485 adapters do not need extra termination resistors; if yours has a termination setting I recommend disabling it. Check that your thermostat still communicates properly with the rest of your system after you attach your adapter.

The bus operates at 38400 bps, 8-N-1.

# Framing Protocol

The ABCD bus uses a bespoke protocol, not Modbus or anything you might be previously familiar with. Each frame has a source address, a destination address, a function (READ, WRITE, ACK, NAK, etc.), a length, data (depending on the function), and a CRC word. In response to a READ frame, the destination sends an ACK containing the requested data, or NAK if the data cannot be read. In response to a WRITE frame, the destination sends an ACK confirming the write or NAK if the data cannot be written.

Multiple devices can try to send a message at the same time and step on each other, so recipients discard any frames with an invalid CRC, and senders resend any frame that doesn't get a response (ACK or NAK) from the destination.

[frames.py](https://github.com/dulitz/finitude/blob/master/frames.py) is the most precise documentation for this protocol.

# Devices

| Device Class | Address Range | Description |
| ------------ | ------------- | ----------- |
| thermostat   | 1900 - 21ff, usually 0x2001 | |
| damper controller | 0x6000 - 0x6fff, usually 0x6001 | controls damper positions for a multi-zone system |
| NIM          | 0x8000 - 0x80ff, usually 0x8001 | controls a non-communicating air conditioner |
| SAM          | 0x9200 - 0x92ff, usually 0x9201 | provides an RS-232 ASCII interface for controlling some parts of the system |

