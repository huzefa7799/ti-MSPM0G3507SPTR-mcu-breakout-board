# MSPM0G3507 USB-C Development Board with CAN

A compact 2-layer development board built around the **Texas Instruments MSPM0G3507** (Arm Cortex-M0+, 80 MHz) in a 48-pin LQFP package. It is powered over USB-C, has an on-board USB-to-UART bridge, a CAN transceiver with screw-terminal bus connector, a standard SWD debug header, and breakout headers for GPIO, SPI, I2C, UART and power.

Designed in **KiCad 10**.

| | |
|---|---|
| **Author** | Huzefa Shaikh |
| **Revision** | 1 |
| **Schematic date** | 2026-11-06 |
| **Board size** | 66.75 mm × 32.75 mm |
| **Layers** | 2 (F.Cu / B.Cu), 1.6 mm FR4, GND pour on the bottom layer |
| **Mounting** | 4 × M3 holes (3.2 mm), 3 fiducials |

---

## Features

- **MSPM0G3507SPTR** microcontroller (48-pin LQFP, 0.5 mm pitch)
- **USB-C** receptacle (USB 2.0) as the 5 V power input and data connection
- **3.3 V LDO** (SPX3819M5-L-3-3) generating the logic supply from USB VBUS
- **CH340E** USB-to-UART bridge for serial communication with a PC
- **SN65HVD230** 3.3 V CAN transceiver with 120 Ω termination and ESD protection, brought out to a 2-way screw terminal
- **8 MHz crystal** on the MCU's high-frequency oscillator pins
- **10-pin 1.27 mm Arm Cortex debug header** (SWD) for programming and debugging
- Breakout headers: **10 × GPIO, SPI (4), I2C (2), UART (2), 3.3 V / GND**

---

## Microcontroller: MSPM0G3507

From the [MSPM0G350x datasheet](https://www.ti.com/product/MSPM0G3507) (SLASEX6C):

| Parameter | Value |
|---|---|
| Core | Arm 32-bit Cortex-M0+ with MPU, up to 80 MHz |
| Flash | 128 KB, with error correction code (ECC) |
| SRAM | 32 KB, with hardware parity option |
| Supply voltage | 1.62 V to 3.6 V |
| Temperature range | −40 °C to 125 °C |
| ADC | 2 × 12-bit, 4 Msps, simultaneous sampling, up to 17 external channels |
| DAC | 1 × 12-bit, 1 Msps, with output buffer |
| Op-amps / comparators | 2 × zero-drift chopper op-amps (programmable gain up to 32×), 1 general-purpose amplifier, 3 high-speed comparators with 8-bit reference DACs |
| Voltage reference | Configurable internal 1.4 V or 2.5 V, external VREF± supported |
| Communication | 4 × UART, 2 × I2C (up to 1 Mbit/s), 2 × SPI (one up to 32 Mbit/s), 1 × CAN (CAN 2.0 A/B and CAN-FD) |
| Timers | 2 × 16-bit advanced timers (up to 12 PWM channels), general-purpose timers (16-bit and 32-bit, incl. QEI), 2 × window watchdog, RTC with alarm/calendar |
| Other peripherals | 7-channel DMA, math accelerator (DIV, SQRT, MAC, TRIG), AES-128/256, CRC-16/32, true random number generator |
| Clocks | Internal 4 to 32 MHz SYSOSC, PLL up to 80 MHz, 32 kHz LFOSC, external 4 to 48 MHz crystal (HFXT), external 32 kHz crystal (LFXT) |
| Debug | 2-pin Serial Wire Debug (SWD) |
| Low-power figures | RUN: 101 µA/MHz, SLEEP: 40 µA/MHz, STOP: 190 µA at 4 MHz, STANDBY: 1.5 µA, SHUTDOWN: 80 nA |
| Package used here | 48-pin LQFP (PT), 0.5 mm pitch |

---

## CAN Transceiver: SN65HVD230

From the [SN65HVD23x datasheet](https://www.ti.com/product/SN65HVD230) (SLOS346O):

| Parameter | Value |
|---|---|
| Standard | ISO 11898-2 (high-speed CAN physical layer) |
| Supply | Single 3.3 V (3.0 V to 3.6 V) |
| Data rate | Up to 1 Mbps |
| Bus common-mode range | −2 V to 7 V |
| Bus ESD protection | ±16 kV HBM on CANH, CANL and GND |
| Bus loading | High input impedance, up to 120 nodes |
| Protection | Thermal shutdown, open-circuit fail-safe receiver, glitch-free power-up/down for hot plugging |
| Modes (RS pin) | High speed (RS to GND), slope control (10 kΩ to 100 kΩ to GND), standby (RS high) |
| Package | SOIC-8 (4.90 mm × 3.91 mm) |

---

## Hardware Overview

```
                      +3V3
 USB-C ── VBUS ── R1 ──► SPX3819 LDO ──┬──► MSPM0G3507 ──── SWD header
   │  D+/D- ─ USBLC6 ─► CH340E ──UART──┤        │  │  │
   │                                   │        │  │  └── GPIO / SPI / I2C / UART headers
   └─ CC1/CC2 ─ 5.1k to GND            │        │  └───── 8 MHz crystal
                                       │        └──────── PA26/PA27 ─ R ─► SN65HVD230 ─► CAN screw terminal
                                       └─ 3V3 / GND header
```

### Power

USB-C VBUS (5 V) passes through a 0 Ω link (R1) into the SPX3819 LDO, which generates the 3.3 V rail for every device on the board. The `PWR` header exposes this 3.3 V rail and ground.

### USB-C and USB-UART

The USB-C connector carries power and the USB 2.0 data pair. The data lines go through an ESD protection device to the CH340E, which converts USB to UART and connects to the MCU's UART0 pins (PA0 TX, PA1 RX) with PA8 (RTS) and PA9 (CTS) available for flow control.

### CAN

The MCU's CAN controller (PA26 = CAN_TX, PA27 = CAN_RX) connects to the SN65HVD230 through 47 Ω series resistors. The transceiver's CANH and CANL lines go through an ESD protection device to the screw terminal, with a 120 Ω termination resistor fitted across the bus.

> **Note:** the 120 Ω termination is permanently fitted. Only the two end nodes of a CAN bus should be terminated, so if this board is a middle node, remove R12.

### Debug and programming

A standard 10-pin 1.27 mm Arm Cortex debug connector carries SWDIO (PA19), SWCLK (PA20), NRST, 3.3 V (target voltage reference) and GND. SWO/TDO, TDI and KEY pins are not connected.

---

## Pin Breakout

### GPIO header (`J8`, 1×10)

| Pin | MCU pin | Notes |
|---|---|---|
| 1 | PB6 | GPIO |
| 2 | PB7 | GPIO |
| 3 | PB8 | GPIO |
| 4 | PB9 | GPIO |
| 5 | PB14 | GPIO |
| 6 | PB15 | GPIO |
| 7 | PB16 | GPIO |
| 8 | PA12 | GPIO (high-speed IO) |
| 9 | PA13 | GPIO (high-speed IO) |
| 10 | PA14 | GPIO (high-speed IO, ADC channel A0_12) |

### SPI header (`J7`, 1×4): SPI1

| Pin | Signal | MCU pin |
|---|---|---|
| 1 | CS | PA15 |
| 2 | POCI | PA16 |
| 3 | SCK | PA17 |
| 4 | PICO | PA18 |

> PA18 is also the MCU's default bootloader (BSL) invoke pin. If you drive it high during reset, the device can enter the bootloader.

### I2C header (`J6`, 1×2)

| Pin | Signal | MCU pin |
|---|---|---|
| 1 | SDA | PA10 |
| 2 | SCL | PA11 |

PA10/PA11 support both I2C0 and I2C1 through pin multiplexing. These are also high-drive IOs. Add external pull-ups on SDA and SCL for your bus (none are fitted on this board).

### UART header (`J5`, 1×2): UART3

| Pin | Signal | MCU pin |
|---|---|---|
| 1 | TX | PB2 |
| 2 | RX | PB3 |

### Power header (`J4`, 1×2)

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | +3V3 |

Treat this header as a 3.3 V output. Do not back-feed it from an external supply while USB is connected.

### CAN terminal (`J3`)

| Pin | Signal |
|---|---|
| 1 | CANH |
| 2 | CANL |

### SWD header (`SWD`, 2×5, 1.27 mm)

| Pin | Signal |
|---|---|
| 1 | +3V3 |
| 2 | SWDIO (PA19) |
| 3, 5, 9 | GND |
| 4 | SWCLK (PA20) |
| 10 | NRST |
| 6, 7, 8 | Not connected |

### Pins not broken out

PA3, PA4, PA7, PA22, PA24, PA25, PA28, PA31, PB17, PB18, PB19, PB20 and PB24 are left unconnected. Per the datasheet, configure unused pins as GPIO and set them to output low, or as inputs with the internal pull-up/pull-down enabled.

---

## Why Each Component Is Used

### Power

| Ref | Part | Purpose |
|---|---|---|
| U1 | SPX3819M5-L-3-3 (SOT-23-5) | Low-noise LDO. Steps the 5 V USB supply down to 3.3 V for the MCU, CH340E and CAN transceiver. |
| R1 | 0 Ω | Link between VBUS and the LDO input rail. It can be removed to isolate the 5 V feed. |
| C1 | 470 nF | Decoupling on raw VBUS. |
| C2, C3 | 470 nF, 10 µF | Input capacitors for the LDO. |
| C4 | 470 nF | Bypass capacitor on the LDO's BP pin to reduce output noise. |
| C5 | 10 µF | LDO output capacitor. |
| C6, C7 | 470 nF | Local decoupling for the CH340E. |
| C11 | 10 µF | MCU VDD capacitor. The datasheet specifies a 10 µF capacitor between VDD and VSS, placed close to the pins. |
| C15 | 100 nF | CAN transceiver supply decoupling. The SN65HVD23x datasheet recommends a 100 nF ceramic capacitor as close to VCC and GND as possible. |

### USB-C and USB-UART

| Ref | Part | Purpose |
|---|---|---|
| J1 | USB-C receptacle (GCT USB4105, USB 2.0, 16-pin, top-mount) | Power input and USB data connection. |
| R2, R3 | 5.1 kΩ | Pull-downs on CC1 and CC2. They identify the board as a USB-C sink so a USB-C source supplies 5 V. |
| D1 | USBLC6-2SC6 | ESD protection on the USB data lines and VBUS. |
| U2 | CH340E (MSOP-10) | USB-to-UART bridge so a PC can talk to the MCU's UART. It runs from 3.3 V and needs no external crystal. |

### Microcontroller support circuitry

| Ref | Part | Purpose |
|---|---|---|
| X1 | 8 MHz crystal (3225) | External high-frequency crystal for the MCU's HFXT oscillator (supports 4 to 48 MHz), giving an accurate clock source. |
| C8, C9 | 15 pF | Crystal load capacitors. |
| R4 | 100 kΩ | Connected between ROSC (PA2) and ground. The datasheet specifies a 100 kΩ resistor here for the SYSOSC frequency correction loop, which improves internal oscillator accuracy. |
| C12 | 470 nF | VCORE capacitor. The datasheet requires 470 nF between VCORE and VSS, with nothing else connected to the VCORE pin. |
| R8 | 5.1 kΩ | NRST pull-up to 3.3 V. The datasheet states NRST must be pulled high or the device cannot start. |
| C14 | 470 nF | NRST filter capacitor to reduce noise and spurious resets. |
| C10 | 1 µF | Decoupling between VREF+ and VREF−, as the datasheet requires when external reference pins are used. |
| R5 | 0 Ω | Ties VREF− to ground. It can be removed if VREF− must be separated from ground. |

### CAN interface

| Ref | Part | Purpose |
|---|---|---|
| U5 | SN65HVD230 (SOIC-8) | 3.3 V CAN transceiver, ISO 11898-2 compliant, up to 1 Mbps. It matches the MCU's 3.3 V logic levels directly. |
| R10, R11 | 47 Ω | Series resistors on the TXD and RXD lines to limit current on the digital lines, as suggested in TI's layout guidelines. |
| R9 | 10 kΩ | RS pin to ground. This selects slope-control mode (about 15 V/µs per the datasheet) to reduce EMI. Use 0 Ω for full-speed edges. |
| R12 | 120 Ω | CAN bus termination. |
| D2 | TPD2E2U06DCK (SC-70) | ESD protection for the CAN bus lines at the connector. |
| J3 | 2-way screw terminal, 5.08 mm | CAN bus connection. |

### Debug and headers

| Ref | Part | Purpose |
|---|---|---|
| SWD | 2×5 1.27 mm Arm Cortex debug header | Programming and debugging through a standard SWD probe. |
| J4 to J8 | 2.54 mm pin headers | Breakout for power, UART, I2C, SPI and GPIO. |

---

## Bill of Materials (summary)

| Qty | Value | Package | References |
|---|---|---|---|
| 1 | MSPM0G3507SPTR | LQFP-48 (7×7 mm, 0.5 mm pitch) | U3 |
| 1 | SPX3819M5-L-3-3 | SOT-23-5 | U1 |
| 1 | CH340E | MSOP-10 | U2 |
| 1 | SN65HVD230 | SOIC-8 | U5 |
| 1 | USBLC6-2SC6 | SOT-23-6 | D1 |
| 1 | TPD2E2U06DCK | SC-70 | D2 |
| 1 | 8 MHz crystal | 3225, 4-pin | X1 |
| 1 | USB-C receptacle (USB4105 type, 16-pin) | SMD, top-mount horizontal | J1 |
| 1 | Screw terminal, 5.08 mm, 2-way | TB007-508-02 | J3 |
| 1 | Pin header 1×10, 2.54 mm | THT | J8 |
| 1 | Pin header 1×4, 2.54 mm | THT | J7 |
| 3 | Pin header 1×2, 2.54 mm | THT | J4, J5, J6 |
| 1 | Pin header 2×5, 1.27 mm | THT | SWD |
| 5 | 470 nF | 0805 | C1, C2, C4, C6, C7 |
| 1 | 470 nF | 0603 | C12 |
| 1 | 470 nF | 0805 | C14 |
| 3 | 10 µF | 0805 | C3, C5, C11 |
| 1 | 100 nF | 0805 | C15 |
| 1 | 1 µF | 0805 | C10 |
| 2 | 15 pF | 0805 | C8, C9 |
| 2 | 0 Ω | 0603 | R1, R5 |
| 3 | 5.1 kΩ | 0603 | R2, R3, R8 |
| 1 | 100 kΩ | 0603 | R4 |
| 1 | 10 kΩ | 0603 | R9 |
| 2 | 47 Ω | 0603 | R10, R11 |
| 1 | 120 Ω | 0603 | R12 |

---

## PCB Notes

- 2-layer board, 1.6 mm thickness, with a solid GND pour on the bottom copper layer
- Board outline 66.75 mm × 32.75 mm, with four M3 mounting holes in the corners
- Design-rule minimums: 0.152 mm track width, 0.152 mm clearance, 0.6 mm via diameter with 0.3 mm drill, 0.5 mm copper-to-edge clearance
- Power tracks are 0.5 mm; signal tracks are 0.2 mm to 0.3 mm
- Fiducials are placed for pick-and-place assembly

---

## Datasheets

- [MSPM0G350x Mixed-Signal Microcontrollers With CAN-FD Interface (SLASEX6C)](https://www.ti.com/product/MSPM0G3507)
- [SN65HVD230, SN65HVD231, SN65HVD232 3.3-V CAN Bus Transceivers (SLOS346O)](https://www.ti.com/product/SN65HVD230)

## License

Add your preferred license here (for example MIT for software, CERN-OHL-P for hardware).