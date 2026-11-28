
# Configurable Multi-Mode PWM Generator

A configurable three-channel PWM controller designed
for ASIC implementation using Tiny Tapeout and the
SKY130 130 nm CMOS technology.

The design supports programmable frequency, independent
duty-cycle control, phase shifting, complementary PWM
and programmable dead-time insertion through a
register-based digital interface.

## ASIC Physical Layout

![ASIC Layout](pwm_asic_layout.png)

Physical layout generated through ASIC synthesis,
floorplanning, placement, clock tree synthesis
and routing.

## Key Features

- Three independent PWM channels
- Three complementary PWM outputs
- Four selectable operating modes
- 8-bit duty-cycle resolution
- 8-bit programmable frequency divider
- Independent phase-shift control
- Programmable dead-time insertion
- Register-based configuration
- Configuration write protection
- Safe reset and disable operation
- Single-tile ASIC implementation

## System Architecture

```mermaid
flowchart TD
    A[Register Programming Interface] --> B[Configuration Registers]
    B --> C[Mode Controller]
    B --> D[Clock Prescaler]
    CLK[System Clock] --> D
    D --> E[8-bit PWM Counter]
    E --> F[Phase Adjustment]
    B --> F
    F --> G[Duty Cycle Comparators]
    B --> G
    G --> H[Complementary and Dead-Time Logic]
    C --> H
    H --> I[Six PWM Outputs]
    C --> J[Active Status]
```

## Operating Modes

| Mode | Control Value | Function |
|---|---|---|
| 0 | 0x01 | Standard PWM |
| 1 | 0x03 | Phase-shifted PWM |
| 2 | 0x05 | Complementary PWM |
| 3 | 0x07 | Complementary PWM with dead time |

Writing 0x00 to the control register disables
the PWM generator.

## ASIC Specifications

| Parameter | Specification |
|---|---|
| Technology | SKY130 130 nm |
| Hardware Description Language | Verilog |
| Tile Configuration | 1 x 1 |
| Layout Dimensions | 161 x 111.52 um |
| Die Area | 17,954.72 um² |
| Target Clock Frequency | 10 MHz |
| Clock Period | 100 ns |
| PWM Channels | 3 |
| Complementary Outputs | 3 |
| Duty Cycle Resolution | 8 bits |
| Phase Resolution | 8 bits |
| Dead-Time Resolution | 8 bits |
| Frequency Divider | 8 bits |
| Reported Utilization | 54.088% |
| Standard Cells excluding fill and tap | 772 |
| Flip-Flops | 122 |
| Routing Wire Length | 17,909 um |

## PWM Frequency

The output PWM frequency is determined by:

F_PWM = F_CLK / (256 x (DIVIDER + 1))

At a 10 MHz input clock:

| Divider | PWM Frequency |
|---|---|
| 0 | 39.0625 kHz |
| 1 | 19.53125 kHz |
| 3 | 9.765625 kHz |
| 7 | 4.8828125 kHz |
| 255 | 152.588 Hz |

## Register Map

| Address | Register | Reset Value |
|---|---|---|
| 0x0 | CONTROL | 0x00 |
| 0x1 | DIVIDER | 0x00 |
| 0x2 | DUTY_A | 0x80 |
| 0x3 | DUTY_B | 0x80 |
| 0x4 | DUTY_C | 0x80 |
| 0x5 | PHASE_A | 0x00 |
| 0x6 | PHASE_B | 0x55 |
| 0x7 | PHASE_C | 0xAB |
| 0x8 | DEAD_TIME | 0x14 |

## Pin Configuration

### Dedicated Inputs

| Pins | Function |
|---|---|
| ui_in[7:0] | Register data |

### Bidirectional Pins Configured as Inputs

| Pins | Function |
|---|---|
| uio_in[3:0] | Register address |
| uio_in[4] | Write enable |
| uio_in[7:5] | Reserved |

### Dedicated Outputs

| Pin | Function |
|---|---|
| uo_out[0] | PWM A |
| uo_out[1] | PWM A Complementary |
| uo_out[2] | PWM B |
| uo_out[3] | PWM B Complementary |
| uo_out[4] | PWM C |
| uo_out[5] | PWM C Complementary |
| uo_out[6] | Active Status |
| uo_out[7] | Reserved |

## Verification Results

| Verification Stage | Result |
|---|---|
| Vivado Functional Verification | 16/16 Passed |
| Cocotb RTL Verification | 16/16 Passed |
| ASIC Synthesis | Passed |
| Placement and Routing | Completed |
| Gate-Level Simulation | Passed |
| Tiny Tapeout Prechecks | 17/17 Passed |
| Design Rule Checking | Passed |
| Layout Versus Schematic | Passed |
| Multi-Corner Timing Analysis | 9/9 Passed |

## ASIC Timing Results

| Timing Parameter | Result |
|---|---|
| Target Clock Period | 100 ns |
| Worst Setup Slack | +52.653 ns |
| Worst Hold Slack | +0.103 ns |
| Total Negative Slack | 0 ns |
| Timing Violations | 0 |

The implemented design meets the configured
10 MHz timing target across the analyzed
process and parasitic corners.

## Functional Verification Coverage

The comprehensive test suite verifies:

1. Reset behavior and bidirectional pin configuration
2. PWM frequency
3. Channel A duty cycle
4. Channel B duty cycle
5. Channel C duty cycle
6. Phase shifting
7. Complementary output operation
8. Programmable dead time
9. Frequency divider operation
10. Zero duty cycle
11. Maximum duty cycle
12. Register write protection
13. Complementary output non-overlap
14. Generator disable behavior
15. Project enable behavior
16. Reset during operation

## Design Tools

- Xilinx Vivado 2022.2
- Verilog HDL
- Icarus Verilog
- Cocotb
- Verilator
- Yosys
- LibreLane
- OpenROAD
- Magic
- KLayout
- Netgen
- GitHub Actions
- SKY130 PDK
- Tiny Tapeout

## Repository Structure

```text
tt-configurable-pwm/
|
|-- src/
|   |-- tt_um_configurable_pwm.v
|   |-- pwm_multimode.v
|   |-- pwm_deadtime.v
|   |-- config.json
|
|-- test/
|   |-- tb.v
|   |-- test.py
|   |-- Makefile
|   |-- requirements.txt
|
|-- docs/
|   |-- info.md
|
|-- .github/workflows/
|-- info.yaml
|-- pwm_asic_layout.png
|-- README.md
```

Key project files are shown above.

## Potential Applications

- Three-phase PWM control
- Motor control systems
- DC-DC converter controllers
- Digital power electronics
- LED brightness control
- Embedded control systems
- Educational ASIC development

External gate drivers and protection circuits
are required for high-power applications.

## Project Status

- [x] RTL development
- [x] Functional simulation
- [x] FPGA-targeted synthesis
- [x] RTL automated verification
- [x] ASIC synthesis
- [x] Floorplanning
- [x] Placement
- [x] Clock tree synthesis
- [x] Routing
- [x] Gate-level verification
- [x] DRC verification
- [x] LVS verification
- [x] Static timing analysis
- [ ] Final shuttle compatibility review
- [ ] Tapeout submission
- [ ] Silicon fabrication
- [ ] Post-silicon validation

## Documentation

For detailed register programming instructions,
operating modes and testing procedures, refer to
the [Project Datasheet](docs/info.md).

## Development Acknowledgement

This project was developed as an educational ASIC
design project with AI-assisted RTL development,
debugging, documentation and workflow guidance.

The project involved hands-on simulation, verification,
GitHub integration and ASIC implementation.

Reported results are based on simulation and
pre-silicon implementation reports, not measurements
from fabricated silicon.

## Acknowledgements

- Tiny Tapeout
- SkyWater SKY130 PDK community
- Open-source EDA tool developers
- OpenAI ChatGPT for development assistance
