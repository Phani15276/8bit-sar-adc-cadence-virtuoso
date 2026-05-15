# 8-bit SAR ADC using Charge Redistribution (Cadence Virtuoso)

## Overview
Designed an 8-bit Successive Approximation Register (SAR) ADC using charge redistribution architecture in Cadence Virtuoso. The design focuses on low-power analog-to-digital conversion using capacitive DAC and comparator-based decision making.

## Tool Used
- Cadence Virtuoso (Schematic Design)
- Spectre Simulator
- CMOS 180nm technology (if this is your node)

## Architecture
- Sample and Hold Circuit
- Strong-Arm Latch Comparator
- Binary-weighted Capacitive DAC (Charge Redistribution)
- SAR Control Logic (mixed-signal/behavioral depending on implementation)

## Specifications
- Resolution: 8-bit
- Input Range: 0 – 0.8 V
- Supply Voltage: 1.2 V
- Architecture: SAR ADC (Charge Redistribution type)

## Verification
- Transient simulation performed in Spectre
- Output digital code verified for ramp and sine inputs
- Correct monotonic conversion observed

## Outcome
- Functional 8-bit SAR ADC verified at circuit level
- Validated charge redistribution switching behavior

## Repository Contents
- Schematic screenshots
- Simulation results (waveforms)
- Design documentation
