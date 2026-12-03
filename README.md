# Prototype F103_BMI160 FC

**English** · [Tiếng Việt](README.vi.md)

[![License: CERN-OHL-W-2.0](https://img.shields.io/badge/License-CERN--OHL--W--2.0-blue.svg)](LICENSE)
[![Hardware: KiCad 10](https://img.shields.io/badge/Hardware-KiCad%2010-blue.svg)](https://www.kicad.org/)
[![MCU: STM32F103C8T6](https://img.shields.io/badge/MCU-STM32F103C8T6-orange.svg)](https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8.html)
[![IMU: Bosch BMI160](https://img.shields.io/badge/IMU-Bosch%20BMI160-green.svg)](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi160/)
[![Status: In fabrication](https://img.shields.io/badge/Status-In%20fabrication-yellow.svg)](#prototype-f103_bmi160-fc)
[![Board: 25.05 x 30.05 mm](https://img.shields.io/badge/Board-25.05%20%C3%97%2030.05%20mm-lightgrey.svg)](#specifications)

<p align="center">
  <img src="docs/images/render_top.png" alt="Prototype F103_BMI160 FC — 3D top render" width="760">
</p>

---

## Overview

**Prototype F103_BMI160 FC** is a small, open-hardware flight controller board aimed at small fixed-wing RC models and simple stabilization applications. It is built around the **STM32F103C8T6** microcontroller and the **Bosch BMI160** 6-axis IMU, and provides **6 PWM channels** for servos/motors, **2 UART ports** for a receiver or telemetry, and a 2.54 mm header for easy servo wiring.

This is an **independent project**, not a successor or a scaled-down version of another design.

This repository is **hardware-only**: schematic, PCB, BOM, Gerber files and 3D model. Firmware is not included.

> **Status:** **V1.0.0 — in fabrication**, not flight-tested. Specifications and pin assignments may change in a future revision.

## Features

- **STM32F103C8T6** (Arm Cortex-M3, LQFP-48), 8 MHz external crystal, 3.3 V supply.
- **Bosch BMI160** 6-axis IMU (accelerometer + gyroscope) over **4-wire SPI**.
- **6 PWM channels**: 2 motor channels (TIM3) and 4 servo channels (TIM4).
- **2 UART ports** on 4-pin JST-SH 1.0 mm headers (RX / TX / +5V / GND).
- **3×7, 2.54 mm header**: 6 signal channels plus a spare power column for a 5 V bulk/filter capacitor.
- **5 V → 3.3 V** regulation with an **AP2112K-3.3** (600 mA).
- **BOOT0** button and **SWD** exposed on two bottom-side test pads.
- **Power LED** and **status LED**.
- **2-layer PCB**, **25.05 × 30.05 mm**.

## Specifications

| Item | Value |
| :--- | :--- |
| MCU | STM32F103C8T6, Arm Cortex-M3, LQFP-48 |
| IMU | Bosch BMI160, 6-DoF (accelerometer + gyroscope), LGA-14 |
| IMU interface | 4-wire SPI, up to 10 MHz |
| PWM | 6 channels: M1, M2 (TIM3) + S1–S4 (TIM4) |
| UART | 2 ports: USART1 and USART3, 3.3 V logic |
| Power input | 5 V via J4 (header) or J2/J3 (JST-SH) |
| Regulator | AP2112K-3.3, 600 mA |
| PCB size | 25.05 × 30.05 mm |
| Layers | 2 |
| PCB thickness | 1.6 mm |
| Copper weight | 1 oz |
| Minimum track / clearance | 0.2 mm / 0.2 mm |
| Via | 0.6 mm / 0.3 mm |
| Mounting holes | None |
| Connectors | 1× 3×7 header (2.54 mm), 2× 4-pin JST-SH (1.0 mm) |
| Debug | SWDIO / SWCLK on two bottom-side test pads |

## Block diagram

```mermaid
flowchart LR
    PWR["5 V input<br/>J4 / J2 / J3"] --> REG["AP2112K-3.3<br/>600 mA"]
    REG --> MCU["STM32F103C8T6"]
    REG --> IMU["Bosch BMI160<br/>6-DoF"]
    MCU <-->|"SPI1 4-wire"| IMU
    MCU --> PWM["6× PWM<br/>M1 M2 S1–S4"]
    RX1["Receiver / Telemetry"] <-->|"USART1 (J2)"| MCU
    RX2["Receiver / Telemetry"] <-->|"USART3 (J3)"| MCU
    MCU --> LED["Status LED"]
    DBG["SWD + BOOT0"] --- MCU
```

## Pinout

### 6 PWM channels

| Channel | MCU pin | Timer | Note |
| :---: | :---: | :---: | :--- |
| **M1** | PB4 | TIM3_CH1 | Defaults to NJTRST — disable JTAG, keep SWD |
| **M2** | PB5 | TIM3_CH2 | |
| **S1** | PB6 | TIM4_CH1 | |
| **S2** | PB7 | TIM4_CH2 | |
| **S3** | PB8 | TIM4_CH3 | |
| **S4** | PB9 | TIM4_CH4 | |

### 3×7 header (J4 + J1)

The header has three rows: **+5V** (J4), **GND** (J4) and **signal** (J1). Each servo/motor channel uses one 3-pin column.

| Function | +5V (J4) | GND (J4) | Signal (J1) |
| :--- | :---: | :---: | :---: |
| M1 | 13 | 14 | 1 |
| M2 | 11 | 12 | 2 |
| S1 | 9 | 10 | 3 |
| S2 | 7 | 8 | 4 |
| S3 | 5 | 6 | 5 |
| S4 | 3 | 4 | 6 |
| **Spare — 5 V bulk/filter cap** | 1 | 2 | 7 (NC) |

> The spare column (currently silkscreened **“BO”**) has **+5V and GND**, while its signal pin is **unconnected**. It is intended for a **bulk or filter capacitor on the 5 V rail**, not a seventh servo channel.

### UART

| Header | Peripheral | MCU pins | Pin order |
| :---: | :---: | :--- | :--- |
| **J2** (“UART1”) | USART1 | PA9 (TX), PA10 (RX) | 1 RX1 · 2 TX1 · 3 +5V · 4 GND |
| **J3** (“UART2”) | USART3 | PB10 (TX), PB11 (RX) | 1 RX2 · 2 TX2 · 3 +5V · 4 GND |

> **Note:** the header is labeled “UART2” but uses **USART3** (PB10/PB11), not USART2.

### BMI160 (SPI1)

| Signal | MCU pin | BMI160 pin |
| :--- | :---: | :---: |
| SCK | PA5 | 13 (SCx) |
| MISO | PA6 | 1 (SDO) |
| MOSI | PA7 | 14 (SDx) |
| CS | PB0 | 12 (CSB) |
| INT1 / INT2 | — | 4 / 9 (not connected) |

### SWD, BOOT0 and reset

| Function | Pin | Note |
| :--- | :---: | :--- |
| SWDIO | PA13 → TP1 | Bottom-side test pad |
| SWCLK | PA14 → TP2 | Bottom-side test pad |
| BOOT0 | SW1 + R4 10 kΩ pulldown | Hold SW1 while powering up to enter the ROM bootloader |
| NRST | C14 100 nF | **No reset button** — reset by power cycle or software reset over SWD |
| BOOT1 / PB2 | R5 10 kΩ pulldown | |

### LEDs

| LED | Function | Control |
| :---: | :--- | :--- |
| **D1** | Power LED | 3V3 through R1 330 Ω |
| **D2** | Status LED | PB1, active-low, through R2 330 Ω |

## Power

- Supply **5 V** through the **J4** header or through **J2/J3** (JST-SH). **Do not feed multiple 5 V sources at the same time.**
- **AP2112K-3.3** generates the 3.3 V rail, up to 600 mA; EN is pulled to 5 V through R3 10 kΩ.
- Input capacitors: **10 µF + 1 µF**; output capacitors: **1 µF + 10 µF**.
- Decoupling: 4× 100 nF around the MCU; 2× 100 nF + 10 µF around the IMU.
- The 1.0 mm JST-SH headers are suitable for low current only (about 1 A). High-current servos/motors should be powered through the 2.54 mm header.
- The board has **no** reverse-polarity protection, fuse or TVS.

## Hardware notes for firmware

This section summarizes the hardware constraints to keep in mind when writing firmware. The repository does not include firmware.

- **PB4 is NJTRST** by default. To use **M1 / TIM3_CH1**, firmware must disable JTAG (remap) and keep SWD only.
- **“UART2” is USART3** (PB10/PB11), not USART2.
- USART1 and USART3 **cannot invert the RX signal in hardware**. SBUS (inverted) needs an external inverter; ELRS/CRSF (non-inverted) can be connected directly.
- **The BMI160 powers up in I2C mode.** A **rising edge on CS** after power-up is required to switch to SPI (a dummy read of address `0x7F` is recommended before real communication), or set the `spi_en` bit in `NV_CONF` (0x70) to select SPI permanently. CSB has an internal 75–150 kΩ pull-up.
- **SPI is limited to 10 MHz** (with VDDIO ≥ 1.71 V).
- **BMI160 INT1/INT2 are not connected** → firmware must **poll** the sensor over SPI; there is no data-ready interrupt.
- **BOOT0:** hold SW1 while powering up/resetting to enter the ROM bootloader; release it to run firmware from flash.
- **No reset button:** use a power cycle or a software reset over SWD (NRST is not exposed on the test pads).
- **No 3.3 V output** for peripherals; every header provides 5 V only.
- Status LED **D2 on PB1 is active-low**.
- Unused pins available: PA0–PA4, PA8, PA11/PA12/PA15, PB3, PB12–PB15, PC13–PC15.

## Mechanical and enclosure

- PCB is **25.05 × 30.05 mm** with **no mounting holes**. It is intended to be mounted with a **3D-printed enclosure**, adhesive or heat-shrink.
- **3D enclosure file: TBD** (not included yet).

## Repository structure

```text
.
├── F103_BMI160.kicad_pro          # KiCad project
├── F103_BMI160.kicad_sch          # Schematic
├── F103_BMI160.kicad_pcb          # PCB layout
├── Model/
│   ├── F103_BMI160.step           # Board 3D model
│   └── F103_BMI160_solidcraft.sc  # SolidCraft container (3D model)
├── docs/
│   └── images/
│       └── render_top.png         # 3D top render
├── bom/
│   └── ibom.html                  # Interactive BOM
├── production/
│   ├── PROTOTYPE_PCB_V1.0.0.zip   # Gerber + drill
│   ├── bom.csv                    # Fabrication BOM
│   ├── F103_BMI160.csv            # KiCad BOM export
│   ├── designators.csv
│   ├── positions.csv              # Pick & place
│   └── netlist.ipc
├── fabrication-toolkit-options.json
├── LICENSE                        # CERN-OHL-W-2.0
├── README.md                      # This file (English)
└── README.vi.md                   # Vietnamese
```

## Manufacturing and BOM

- **Gerber + drill:** `production/PROTOTYPE_PCB_V1.0.0.zip`.
- **Fabrication BOM:** `production/bom.csv`; **interactive BOM:** `bom/ibom.html`.
- **The BOM has no LCSC part numbers yet** — select them before ordering.
- The following parts are **excluded from the automatic BOM** and must be ordered separately: **U1 (BMI160)**, **D1/D2 (LEDs)**, **J1–J4 (connectors)** and **TP1/TP2 (test points)**.
- Recommended fabrication: **2 layers, 1.6 mm, 1 oz**, minimum track/clearance **0.2 mm**, vias **0.6/0.3 mm**.
- The board has **no fiducials**.

## Known limitations

- The BMI160 is a **6-DoF** IMU with no magnetometer → yaw/heading will drift over time.
- No barometer, buzzer, blackbox, or battery voltage/current sensing.
- No mounting holes and no fiducials.
- BOM has no part numbers yet.
- 3D enclosure file is not available yet.

## License

Released under the **CERN Open Hardware Licence Version 2 – Weakly Reciprocal (CERN-OHL-W-2.0)**. See [LICENSE](LICENSE) for the full text.

## Disclaimer

This is **prototype hardware** intended for learning and experimentation. You are responsible for assembly, power-up and operation. Always verify power polarity, current draw and rail isolation before connecting servos, receivers or batteries.

## Contact

- GitHub: [@kappyphm](https://github.com/kappyphm)
- Repository: [github.com/kappyphm/Prototype-F103_BMI160-FC](https://github.com/kappyphm/Prototype-F103_BMI160-FC)
