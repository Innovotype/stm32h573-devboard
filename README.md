# STM32H573 Development Board

A compact 35 × 35 mm, 4-layer development board for the STM32H573 high-performance microcontroller, with USB-C power and programming, SWD debug, external clocks and the most useful GPIO broken out.

![STM32H573 development board, top view](docs/images/board-top.jpg)

## Overview

The STM32H573 combines high performance, plenty of memory, a small package and a competitive price, which makes it a strong general-purpose MCU. This board puts it on a 35 × 35 mm PCB with everything needed to prototype: clean 3.3 V power, accurate clocks, programming over USB-C or SWD, and GPIO on headers.

## Key specifications

| | |
|---|---|
| Board | 35 × 35 mm, 4 layers (signal / plane / plane / signal) |
| Microcontroller | STM32H573RIT6 (LQFP-64): Arm Cortex-M33, 250 MHz, 2 MB flash |
| Clocks | 8 MHz HSE crystal, 32.768 kHz LSE crystal for the RTC |
| USB | USB-C receptacle for power and native USB data |
| Protection | USBLC6-2SC6 ESD clamp on D+/D−, Schottky diode on the 5 V input |
| Regulator | LD1117S33, 5 V → 3.3 V LDO |
| Debug | SWD header (SWDIO, SWCLK, SWO, NRST) |
| User interface | BOOT0 and RESET buttons; RGB, power and blink LEDs |
| LED drive | RGB channels switched by DMG1012 N-MOSFETs |
| I/O | Power, ground and the most usable GPIO on 4-pin headers |
| Parts | 60 footprints |
| EDA tool | KiCad 10 |

## Design notes

- **Programming.** Firmware loads over USB-C through the STM32's built-in bootloader (hold BOOT0, press RESET), or through the SWD header with any ST-LINK-compatible probe. SWO is broken out for trace output.
- **Clocking.** The 8 MHz HSE gives an accurate system clock for USB and timing. The 32.768 kHz LSE keeps the real-time clock accurate. Load capacitors are sized from each crystal's load capacitance and stray capacitance.
- **Stack-up.** The two inner layers are plane layers, giving solid references under a dense 35 × 35 mm layout.
- **Net classes.** Dedicated classes for power, ground, USB, NRST and BOOT nets set routing rules per function.

## Repository contents

```
hardware/kicad/
  STM32_Light-Show.kicad_pro   KiCad project (open this)
  STM32_Light-Show.kicad_sch   Schematic
  STM32_Light-Show.kicad_pcb   4-layer PCB layout
docs/images/                   Board images
```

## Opening the project

Open `hardware/kicad/STM32_Light-Show.kicad_pro` in KiCad 10 or later. Symbols and footprints are stored inside the schematic and PCB files, so the design opens and views correctly without external libraries.

## Credits

Built following the RoboticWorx tutorial [Build custom STM32s from scratch](https://roboticworx.io/blogs/projects/build-custom-stm32s-from-scratch-tutorial), which uses the same feature set. This repository contains my KiCad implementation of the board.

## License

Hardware design files are released under the [CERN Open Hardware Licence v2 – Permissive](LICENSE) (CERN-OHL-P-2.0).

---

Designed by **Mohamed Osman** · [Innovotype](https://innovotype.com) · Innovation made into prototypes
