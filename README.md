# timelyEngr

I'm a computer engineering student interested in semiconductor testing, embedded systems and digital signal processing. I use Python and Linux to investigate hardware behavior, then compare what I observe with what the circuit or software predicts.

[Engineering résumé](https://github.com/timelyEngr/timelyEngr/blob/main/RESUME.md)

## Selected projects

### [AK820 keyboard on Linux](https://github.com/timelyEngr/ak820-linux)

I compared USB HID reports before and after keyboard shortcuts. All 82 labeled key assignments matched the reference layout. Cycling through 18 lighting modes revealed a detail that numeric sorting misses — the keyboard reaches mode `0x11` before `0x10`.

### [DRAM cell simulator](https://github.com/timelyEngr/dram-cell-simulator)

This AI-assisted learning project explores how much time a memory cell has before a stored 1 becomes unreadable. In the [simulated temperature sweep](https://github.com/timelyEngr/dram-cell-simulator/blob/main/example/retention.png), a 32 ms refresh interval works at 35 °C and fails at 45 °C. A 16 ms interval recovers the original read margin.

### [Digital logic circuits](https://github.com/timelyEngr/digital-logic-circuits)

I built a half subtractor and a half adder on breadboards. The [subtractor schematic and build photos](https://github.com/timelyEngr/digital-logic-circuits#half-subtractor) show how an inverter changes the borrow logic. Across the half adder and four individual gates, all 24 recorded outputs matched the expected truth tables.

### [Binary FSK communication system](https://github.com/timelyEngr/fsk-communication-system)

I used two matched filters to recover text from noisy tones. In one [recorded simulation](https://github.com/timelyEngr/fsk-communication-system/blob/main/project_part4.ipynb), the receiver recovered 16 of 30 messages at 11 dB and 21 of 30 at 12 dB.

### [Smart jump rope](https://github.com/timelyEngr/smart-jump-rope)

For this team prototype, I designed the handles in Onshape, selected and soldered the components, and programmed a Nano-compatible board. The handle display shows elapsed time and a calorie estimate based on workout duration.
