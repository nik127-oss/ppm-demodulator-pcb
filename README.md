# PPM Demodulator PCB

A two-layer PCB that recovers the message signal from a pulse position modulated (PPM) waveform, designed in Autodesk EAGLE 9.6.2.

Designed by **Nikhil Reddy**.

| Top | Bottom |
|---|---|
| ![Top of the board](images/board-top.png) | ![Bottom of the board](images/board-bottom.png) |

## How it works

1. **Pulse shaping:** a quad NAND gate (4011D) turns the variable-position pulses into a waveform suited to analog recovery.
2. **Amplifying and filtering:** the first op-amp stage (AD811N) and its RC network amplify and smooth that waveform.
3. **Output:** the second op-amp stage (AD811N) delivers the recovered message signal.

![Schematic](images/schematic.png)

## Board

| Property | Value |
|---|---|
| Size | 60.63 mm × 45.71 mm |
| Copper layers | 2 |
| Thickness | 1.57 mm |
| Input / output | JP1 / JP2, 2-pin headers |

![Layout](images/layout.png)

## Parts

| Reference | Value | Package |
|---|---|---|
| NAND_4 | 4011D | SO14 |
| IC2, IC3 | AD811N | DIL08 |
| R1, R2, R7, R8 | 1 kΩ | 0207/15 |
| R3 | 10 kΩ | 0207/15 |
| R4 | 10 Ω | 0207/15 |
| R5 | 560 Ω | 0207/15 |
| R6 | 100 kΩ | 0207/15 |
| R9 | 15 kΩ | 0207/15 |
| C1, C4 | 0.1 µF | C5B5 |
| C2, C5 | 1 µF | C10B5 |
| C3 | 0.01 µF | C5B5 |
| JP1, JP2 | 2-pin header | 1X02 |

## Files

- `eagle/`: schematic (`ppm_demodulator.sch`) and board (`ppm_demodulator.brd`)
- `eagle/backups/`: earlier schematic versions saved by EAGLE
- `CAMOutputs/GerberFiles/`: Gerber files for fabrication
- `CAMOutputs/DrillFiles/`: drill file
- `CAMOutputs/Assembly/`: parts list and pick-and-place files
