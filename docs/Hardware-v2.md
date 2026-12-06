# Hardware V2.0

## Overview

If we were to build a **Version 2.0** of the Light Sensing Subsystem PCB, the primary goals would be improving power-stage efficiency and input protection, adding calibration/filtering flexibility for the photoresistor signal chain, and hardening off-board connections for multi-board integration.

## Proposed Improvements (Referenced to Current Schematic)

### 1. Power Regulation & Input Protection (`J2`, `F1`, `U3`)
In the current schematic, power enters via barrel jack `J2` through fuse `F1` and filter capacitors `C4`/`C1` into linear regulator `U3` (`L7805CV` / `LM7805`) to generate `+5 V`.
* **Improvement:** Add reverse-polarity protection on the input power path and evaluate a higher-efficiency switching regulator option (or improved thermal dissipation layout) for `U3`.
* **Why:** While `F1` helps protect against overcurrent, reverse-polarity input or higher step-down voltage drops across `U3` can waste power as heat or risk board damage during bench testing.

### 2. Analog Signal Conditioning & ADC Protection (`R1`, `R2`, `R9`, `C2`, `U2A`, `RA0`)
The current schematic conditions the photoresistor voltage divider (`R1`, `R2`) with `R9` and `C2` through op-amp stage `U2A` (`MCP6004`) into `RA0` (`AN0`) on `U1` (`PIC18F57Q43`).
* **Improvement:** Provide flexible gain/offset or filter tuning options and add input protection on the ADC/analog path.
* **Why:** Photoresistor tolerances and ambient light ranges can vary significantly across environments; adjustable conditioning makes tuning the `0–5 V` ADC span more accurate without swapping fixed resistors repeatedly.

### 3. Inter-Board Connector & I/O Robustness (`J1`, `RC2`, `RC3`, `RA1`, `RA2`)
Connector `J1` links the subsystem to external/teammate hardware via UART lines (`RC2`/`RC3`) alongside local user/debug I/O (`SW1` on `RA2` and `D2` on `RA1`).
* **Improvement:** Add clearer connector pin/direction silkscreen markings, series/ESD protection on external lines, and accessible test/status points.
* **Why:** Inter-board wiring and enclosure integration introduce cable handling and noise risks; clearer labels and line protection reduce integration mistakes during team testing.
