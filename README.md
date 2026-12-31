# Laptop Stand PCB

Custom STM32-based PWM fan controller PCB and 3D-printed laptop stand with dual 120 mm fans. Designed in KiCad and SolidWorks.

![3D render of the PCB](docs/LaptopStand3dPCB.png)

## Overview
A 2-layer PCB that drives two 12 V PWM fans with tachometer feedback, powered from either USB or a 12 V barrel jack. Reads a DS18B20 temperature sensor and sets fan speed.

## Hardware
- **MCU:** STM32F103C8T6 with 16 MHz crystal
- **Power:** Diode-OR input (USB 5 V / 12 V barrel jack), TSR 1-2450 buck converter (12 V to 5 V) feeding an AMS1117-3.3 regulator
- **Fan drive:** 2N7002 MOSFETs on PWM outputs, with gate resistors and pulldowns
- **Sensors/IO:** DS18B20 temperature sensor, IR receiver, tach inputs, SWD header, 8 test points

## Results
Tested with a Dell XPS laptop at idle, room temperature 21°C, fans at 100% speed for 5 minutes. Data logged with HWiNFO64.

GPU temperature was about 5°C lower with the stand than without it. Idle test only; load testing is planned.

![GPU temperature with and without stand](docs/GPU%20Temperature%20Graph.png)

## Repository contents
| Folder | Contents |
|---|---|
| `KiCAD/` | KiCad project (schematic and PCB layout) |
| `Gerbers/` | Manufacturing files (zip) |
| `docs/` | Schematic PDF, BOM, renders, test graph |
| `enclosure/` | SolidWorks part and STL files for the stand |

## Notes
- The 120 mm fan STL files are downloaded models.
- Firmware not included in this repo (AI-assisted, tested on the board).
## Known issues (rev 1)
- The IR receiver footprint doesn't match the Arduino IR receiver module's pinout, so it's connected with jumper wires. Fix planned for the next revision.
- The 12 V input has no on/off switch, so the barrel jack has to be unplugged each time. A switch is planned for the next revision.
