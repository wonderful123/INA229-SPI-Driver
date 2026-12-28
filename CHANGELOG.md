# Changelog

## 1.1.1 — 2026-12-28

- Report a lost connection on the first read. The driver confirms the chip's
  settings whenever a register reads as all zeros or all ones. Before this, up
  to seven readings could show 0 or a wrong value after a wire came loose.
  This check is covered by unit tests and not yet by a hardware test.
- Fix the setup helper's largest current. It showed only the shunt's input
  limit (±10.9 A in the example); it now shows that and the configured current
  limit (±5 A), and says which one stops the readings.
- Explain breakout boards that read about twice the real current, and how to
  correct for them.
- Update the hardware status: tested with real INA229s on a WCH CH582F. The
  Arduino SPI adapter is unit tested but not yet run on a physical ESP32 or Pico.
- Add an ESP32 wiring diagram to the README and wiring guide.
- Simplify the library comparison and board support notes.

## 1.1.0 — 2026-12-28

Documentation, discoverability and build coverage. The driver code is unchanged.

- Add a documentation site (GitHub Pages, `docs/`) with an INA228/INA229 shunt
  calculator, a register decoder for wrong current readings, and guides to
  ESP32 wiring, shunt selection, energy and charge, and INA229 libraries.
- Link the calculator and guides from the README.
- Improve the Arduino Library Manager and PlatformIO descriptions and keywords.
- Support the Raspberry Pi Pico (RP2040) and Pico 2 (RP2350) with the Earle
  Philhower Arduino core 6.5.0; every example compiles for both.
- Compile every example on more Arduino cores in CI (RP2040, RP2350, ESP8266,
  UNO R4, Teensy 4.1 and STM32). Only boards that pass are listed as supported.

## 1.0.0 — 2026-10-31

Initial public release of **INA229 SPI Driver**, a portable C++17 driver with
Arduino and PlatformIO ESP32 support.

- Read voltage, signed current, power, energy, signed charge, and die temperature
  in physical units, with explicit status and optional measurement results.
- Configure shunt range, conversion times, averaging, and temperature compensation.
- Verify configuration readback and restore settings after detected mismatches.
- Reject nonfinite inputs and invalid register settings; encode temperature
  coefficients correctly at 1 ppm/°C per register step.
- Provide the `INA229_SPI_Driver.h` public header and retain `INA229.h` and
  `INA229Driver.h` compatibility includes.
- Include five standalone Arduino examples, local PlatformIO environments,
  wiring guidance, an API overview, and an MIT license.
- Pass 117 native checks, including regression coverage, C++17 compatibility,
  SPI-adapter checks, and sanitizer validation.
- Compile every example under Arduino ESP32 core 3.3.12 and PlatformIO's Arduino
  2.0.17 toolchain. Core 3.3.12 fixes the upstream touch-driver deprecation.
- Gate GitHub releases on native and embedded checks; attach installable
  Arduino/PlatformIO archives and SHA-256 checksums.
- Remove redundant datasheet and Windows metadata copies and unused embedded
  scaffolding from the native test runner.

### Scope and limitations

Physical-device timing and measurement accuracy have not yet been verified.
Alert-threshold configuration and a separate single-shot retrigger API are not
included. Classic AVR boards are not supported by their default toolchains.
Configuration recovery cannot restore lost accumulated energy or charge.

GitHub publication does not automatically register the library with Arduino
Library Manager or the PlatformIO Registry.
