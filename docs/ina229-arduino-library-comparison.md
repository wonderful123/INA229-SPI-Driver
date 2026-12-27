---
title: INA229 libraries compared
description: A fair comparison of INA229 drivers for Arduino, ESP32, PlatformIO, ESPHome and Rust, including INA229_SPI_Driver and Rob Tillaart's INA229 library, and which to choose for which board.
permalink: /ina229-arduino-library-comparison/
---

There are a few good ways to drive an INA229. Which is best depends mostly on your board and whether you need the chip's alert thresholds. This page is written by the author of INA229_SPI_Driver, so it says plainly where the other options are the better choice.

## Short answer

- **ESP32 or Raspberry Pi Pico, and you want failures reported rather than shown as zeros:** INA229_SPI_Driver.
- **Arduino Uno, Mega or another classic AVR board, or you need software SPI or alert limits:** Rob Tillaart's INA229.
- **Home Assistant:** ESPHome's built-in `ina2xx_spi` sensor; no C++ needed.
- **Rust and embedded-hal:** the `ina229` crate.

## Arduino libraries side by side

| | INA229_SPI_Driver | RobTillaart/INA229 |
| --- | --- | --- |
| Install | Arduino Library Manager, PlatformIO registry | Arduino Library Manager; includes a PlatformIO `library.json` |
| Boards | ESP32 and Raspberry Pi Pico / Pico 2, built in CI; core is portable C++17 | All architectures (`architectures=*`) |
| C++ standard | Needs C++17 | Works with the default C++11 toolchains, AVR included |
| SPI | Hardware SPI through an adapter; any SPI via the `ISPI` interface | Hardware or software SPI |
| Readings | Volts, amps, watts, joules, coulombs, °C, each as `std::optional`: a failed read is empty, not 0 | Float/double values, plus raw register access |
| Calibration | From shunt ohms and max current; `validate()` explains bad settings before touching the chip | From shunt and max current |
| Startup checks | Resets, checks TI's ID, reads back every setting | `begin()`, with manufacturer and device ID getters |
| After a chip reset | Detects it and restores settings | Not covered in its README |
| Alert thresholds | Reads diagnostic flags; no threshold setters yet | Setters for shunt, bus, temperature and power limits |
| Temperature compensation | Yes | Yes |
| Tests | 117 native unit tests with sanitizers in CI | arduino_ci test runner in CI |
| Licence | MIT | MIT |

Rob Tillaart's README says his library is confirmed to work. INA229_SPI_Driver's core has been run with physical INA229s on a WCH CH582F, but its ESP32 and Pico builds have only been compiled and unit tested, and it has no published accuracy figures yet. If you need something proven on an Arduino board today, choose his. Check readings against a meter for your setup either way, and report what you find.

## Non-Arduino options

- **ESPHome:** the `ina2xx_spi` platform supports the INA229 and INA239 and exposes energy and charge to Home Assistant. See [esphome.io](https://esphome.io/components/sensor/ina2xx/).
- **Rust:** the [`ina229` crate](https://docs.rs/ina229/) is an embedded-hal driver.
- **Other C++ platforms (ESP-IDF, STM32 HAL, Zephyr, Linux spidev):** INA229_SPI_Driver's core has no Arduino dependency. Implement two methods of [`INA229::ISPI`](https://github.com/wonderful123/INA229-SPI-Driver/blob/main/src/INA229/ISPI.hpp) for your SPI driver and link the CMake target `INA229::Driver`.

## The same math underneath

Whichever library you use, it writes the same SHUNT_CAL value: `13107.2e6 × CURRENT_LSB × R_shunt`, ×4 for ADCRANGE = 1. Use the [setup helper]({{ '/#setup' | relative_url }}) to check a library's numbers, or [troubleshooting]({{ '/ina228-ina229-current-reading-wrong/' | relative_url }}) if a reading looks wrong.

*Compared against RobTillaart/INA229 0.6.1. Corrections are welcome as a GitHub issue.*
