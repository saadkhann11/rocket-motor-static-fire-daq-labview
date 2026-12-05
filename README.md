# Rocket Motor Static-Fire DAQ (CompactRIO, LabVIEW)

A two-part data acquisition system for solid rocket motor static-fire tests. A **cRIO-9053** records thrust, chamber pressures and thermocouples at high speed. A **Windows host** arms the test, shows live data, detects ignition and burn end, and writes a report-ready CSV with impulse, Isp and motor class.

![Host front panel](docs/images/host-front-panel.png)

## What it does

- **Arm / fire / record:** keyboard-driven operator flow (F5 Arm, F3 Disarm, F4 Stop Run, F9 Tare) with a guarded Arm Enable switch and a colour state banner: IDLE, ARMED, RECORDING, DONE, POST-TEST, LINK LOST.
- **Pre-trigger buffer:** a fixed-memory ring buffer on the RT target keeps the last N seconds before ignition, so the start of the burn is never lost.
- **Ignition and burn-end detection:** trigger on the ignition voltage. The burn ends when thrust or pressure falls below a cutoff for a hold count. A spike filter rejects single-sample glitches.
- **Results:** total impulse (lbf·s and N·s), motor class, burn time, average and peak thrust, Isp, and average and peak forward and aft pressure, in English and SI units.
- **Post-test thermocouple log:** keeps logging TC1 to TC10 for a set number of minutes after the burn to capture heat soak, with the peak of each channel.
- **Robust link:** host and RT talk over UDP with chunked run transfer and automatic resend. The DAQmx acquisition restarts automatically after a read error, so long recordings run without error -200279.
- **Calibration:** load cell span calibration against a known load, tare, invert, and per-channel range settings, saved to XML and reloaded at start.
- **Simulator mode:** every module runs without hardware (`Use Hardware` off), so the whole chain can be tested on a PC.

## Hardware

| Item | Use |
|---|---|
| NI cRIO-9053 | Real-time acquisition target |
| Bridge module (load cell, 2 mV/V) | Thrust |
| Analog input module | Forward and aft chamber pressure transducers, ignition voltage |
| Thermocouple module | TC1 to TC10 |
| Windows PC | Host UI, Ethernet to the cRIO |

## Project layout

```
RocketMotorDAQ.lvproj     open this
App/
  Host_Main.vi            host UI (My Computer)
  RT_Main.vi              acquisition program (RT CompactRIO Target)
  Logo.png                header image shown by Host_Main
Sim/                      subVIs shared by both programs: acquisition, scaling,
                          trigger/stop detection, impulse, state machine,
                          UDP message packing, CSV writer, simulators
docs/images/              screenshots
```

## Requirements

- LabVIEW 2026 (64-bit) with LabVIEW Real-Time and NI CompactRIO drivers
- NI-DAQmx on the cRIO

## How to run

1. Open `RocketMotorDAQ.lvproj`. Set the cRIO's IP address on **RT CompactRIO Target** (the default 192.168.1.88 is a placeholder) and connect.
2. Under the RT target open `App/RT_Main.vi`. Set **Use Hardware**, the device prefix and the Host Address, then run.
3. Under My Computer open `App/Host_Main.vi`. Set **RT Address** and **Output Folder**, then run.
4. Fill in Test Name and Propellant Weight. Turn on Arm Enable, press **ARM (F5)**, and fire. The CSV is written to the Output Folder when the run is DONE.

To try it without hardware, run `RT_Main.vi` with Use Hardware off and a Sim Burn Period above 0.

## RT program

![RT front panel](docs/images/rt-front-panel.png)

---
Developed by **Saad Khan**, Certified LabVIEW Developer. This is client work shared with permission; client branding and test data have been removed.
