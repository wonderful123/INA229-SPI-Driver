# INA229 SPI Driver

[![Arduino Library](https://www.ardu-badge.com/badge/INA229_SPI_Driver.svg)](https://www.ardu-badge.com/INA229_SPI_Driver)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/wonderful123/library/INA229_SPI_Driver.svg)](https://registry.platformio.org/libraries/wonderful123/INA229_SPI_Driver)
[![Native tests](https://github.com/wonderful123/INA229-SPI-Driver/actions/workflows/tests.yml/badge.svg)](https://github.com/wonderful123/INA229-SPI-Driver/actions/workflows/tests.yml)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An Arduino and PlatformIO library for the **TI INA229** power monitor, for
**ESP32** and **Raspberry Pi Pico**. Measure a battery or DC supply up to 85 V:
volts, amps (charging and discharging), watts, watt-hours, amp-hours and
temperature, over SPI.

- **Every reading the chip offers**, in real units: no register maths.
- **A failed read is reported, never shown as 0.** Each reading is a
  `std::optional`: if the chip stops responding you get an empty value, so a
  loose wire can't pass for "no current".
- **Checks your settings before it starts** and explains a bad shunt or
  current value in plain words.
- **Survives chip resets.** It notices when the INA229 has lost its settings
  and writes them back.

## Quick look

```cpp
#include <INA229_SPI_Driver.h>

INA229::ArduinoSPI sensorSPI{SPI, 5};   // chip select on pin 5
INA229::INA229_Driver sensor{sensorSPI};

void setup() {
  Serial.begin(115200);
  SPI.begin();
  sensorSPI.begin();

  INA229::DriverConfig config;
  config.shuntResistor = 0.002;     // ohms (2 mΩ)
  config.maxExpectedCurrent = 10;   // amps
  if (sensor.begin(config) != INA229::Status::OK) Serial.println("INA229 not found");
}

void loop() {
  const auto volts = sensor.getBusVoltage();
  const auto amps = sensor.getCurrentAmps();
  const auto ampHours = sensor.getChargeCoulombs();
  if (volts && amps && ampHours) {
    Serial.print(*volts, 3);           Serial.print(" V  ");
    Serial.print(*amps, 4);            Serial.print(" A  ");
    Serial.print(*ampHours / 3600, 4); Serial.println(" Ah");
  } else {
    Serial.println("read failed");    // a failed read is never shown as 0
  }
  delay(1000);
}
```

```text
12.012 V  1.0034 A  0.0421 Ah
```

The numbers are illustrative. [Install](#install) · [Wiring](#wire-the-sensor) ·
[Examples](#examples) · [API](#measurement-api) · [Other platforms](#portable-c)

## Not sure about your shunt?

<a href="https://wonderful123.github.io/INA229-SPI-Driver/"><img src="docs/assets/setup-helper.png" width="480" alt="The setup helper checking a 15 mΩ shunt from 10 mA to 5 A: readings stop at the 5 A current limit (the shunt allows 10.9 A); worst-case error 0.72 % at 10 mA and 0.051 % at 5 A"></a>

The free [**setup helper**](https://wonderful123.github.io/INA229-SPI-Driver/)
tells you whether your shunt suits your currents, how accurate it is from
standby to full load and how hot it gets, then writes the setup code. It also
covers the INA228, and has a
[troubleshooter for wrong readings](https://wonderful123.github.io/INA229-SPI-Driver/#fix).
Guides: [choosing a shunt](https://wonderful123.github.io/INA229-SPI-Driver/ina229-shunt-resistor-selection/) ·
[battery energy and charge](https://wonderful123.github.io/INA229-SPI-Driver/ina229-battery-energy-charge/) ·
[ESP32 wiring](https://wonderful123.github.io/INA229-SPI-Driver/ina229-esp32-wiring/) ·
[INA229 libraries compared](https://wonderful123.github.io/INA229-SPI-Driver/ina229-arduino-library-comparison/)

Using an **INA228**? It's the I²C version and needs a different library, such
as Adafruit_INA228; the setup helper writes the code for it. Classic
Arduino Uno and Mega boards aren't supported, because this library needs C++17.

## Install

### Arduino IDE

1. In **Boards Manager**, install **esp32 by Espressif Systems**. Use core
   **3.3.12** to match the tested build.
   For a Raspberry Pi Pico or Pico 2, install **Raspberry Pi Pico/RP2040/RP2350**
   by Earle F. Philhower (core 6.5.0 is tested) instead.
2. In **Library Manager**, search for **INA229_SPI_Driver** by **Josh Jenkins**
   and install it.
3. Select **ESP32 Dev Module** (or your Pico board) and open **File → Examples →
   INA229_SPI_Driver → BasicReadings**.

For ZIP installation, download the Arduino library ZIP from
[GitHub Releases](https://github.com/wonderful123/INA229-SPI-Driver/releases)
and select **Sketch → Include Library → Add .ZIP Library**.

### PlatformIO

Add this to your project's `platformio.ini`:

```ini
[env:esp32dev]
platform = espressif32@6.10.0
board = esp32dev
framework = arduino
monitor_speed = 115200
build_unflags = -std=gnu++11
build_flags = -std=gnu++17
lib_deps = wonderful123/INA229_SPI_Driver
```

The sketch also needs C++17 because it includes the driver's public headers.
Copy [BasicReadings.ino](examples/BasicReadings/BasicReadings.ino) into
`src/main.cpp` to try it. For Git-based installation, use
`https://github.com/wonderful123/INA229-SPI-Driver.git#v1.1.1` as the dependency.

## Get your first reading

### Wire the sensor

<img src="docs/assets/ina229-esp32-wiring.jpg" width="720" alt="Wiring diagram of an ESP32 and an INA229 module: 3V3 to VCC, GND to GND, GPIO 5 to CS, GPIO 18 to SCLK, GPIO 19 to MISO, GPIO 23 to MOSI and optional GPIO 22 to ALERT. An external shunt sits between the main fuse and the load, with IN+ and VBUS on the battery side and IN− on the load side">

| INA229 module | ESP32 Dev Module |
| --- | --- |
| VS / module supply | 3.3 V, if supported by the module |
| GND | Common ground with the ESP32 and monitored circuit |
| SCLK | GPIO 18 |
| MISO | GPIO 19 |
| MOSI | GPIO 23 |
| CS | GPIO 5 |

This pinout is for **ESP32 Dev Module**. On a Raspberry Pi Pico, `SPI` defaults to SCK GP18, MOSI GP19 and MISO GP16; the examples use GP5 for CS. For other boards, configure the SPI
pins and chip select to match your wiring. Connect **IN+ and IN− across the
shunt**, preferably with Kelvin sense connections, and **VBUS to the bus
voltage being measured**, following the module's wiring instructions and
ratings. VBUS is the voltage sense input. VS powers the INA229.
See the [TI datasheet](https://www.ti.com/lit/ds/symlink/ina229.pdf).

### Configure and run BasicReadings

Not sure your shunt suits your currents? The [setup helper](https://wonderful123.github.io/INA229-SPI-Driver/) shows the accuracy from your smallest to your largest current and the heat in the shunt, suggests a better one if needed, and writes this configuration for you.

1. Set `config.shuntResistor` in ohms. The sketch uses **0.002 Ω (2 mΩ)**.
   A shunt marked **100 A / 50 mV** is **0.0005 Ω (0.5 mΩ)**.
2. Set `config.maxExpectedCurrent` in amps. The sketch uses **10 A**. This
   value sets the current scale. Allow for expected peaks and choose a shunt
   range that can accommodate the resulting voltage drop.
3. Upload the sketch and open the serial monitor at **115200 baud**.

Illustrative output for a 12 V bus and a 1 A load flowing from IN+ toward IN−:

```text
INA229 ready. Open Serial Monitor at 115200 baud.
Bus voltage (V): 12.0000
Current (A): 1.000000
```

Actual readings depend on the circuit and shunt. Reversing the current reverses its sign.

An **invalid configuration** message points to the shunt, current scale, or
ADC settings. For an **initialization failure**, check sensor power, ground,
CS, and SPI wiring. If voltage looks right but current has the wrong scale
or sign, check the shunt resistance and IN+/IN− orientation. The
[examples guide](examples/README.md) includes wiring and build commands.

## Examples

| Sketch | Use it to |
| --- | --- |
| [BasicReadings](examples/BasicReadings/BasicReadings.ino) | Get bus voltage and signed current |
| [AllMeasurements](examples/AllMeasurements/AllMeasurements.ino) | Read all seven measurements |
| [EnergyAndCharge](examples/EnergyAndCharge/EnergyAndCharge.ino) | Display Wh and signed Ah, inspect overflow flags, and request an accumulator reset with `r` |
| [PrecisionAndTemperature](examples/PrecisionAndTemperature/PrecisionAndTemperature.ino) | Set shunt range, conversion times, averaging, and shunt temperature compensation |
| [DiagnosticsAndRecovery](examples/DiagnosticsAndRecovery/DiagnosticsAndRecovery.ino) | Read IDs and flags and force a configuration check |

## Measurement API

Include `<INA229_SPI_Driver.h>`. The older `INA229.h` and `INA229Driver.h`
headers are available for existing sketches.

| Getter | Value returned when available |
| --- | --- |
| `getBusVoltage()` | Bus voltage in V |
| `getShuntVoltageVolts()` | Signed differential shunt voltage in V |
| `getCurrentAmps()` | Signed current in A |
| `getDieTemperature()` | INA229 die temperature in °C |
| `getPowerWatts()` | Unsigned power in W |
| `getEnergyJoules()` | Unsigned accumulated energy in J. Divide by 3600 for Wh. |
| `getChargeCoulombs()` | Signed net accumulated charge in C. Divide by 3600 for Ah. |

Every measurement getter returns `std::optional<double>`. An empty value
means the driver did not pass its health check. A populated value means the
health check allowed the read, sometimes using cached state. A register that
reads as all zeros or all ones is checked against the chip's settings before
it is returned, so a lost connection isn't reported as zero. The SPI interface
has no per-transfer error result, so other corrupted data isn't detected on
each read. Getters read individual
registers and can return data from different conversion cycles.

### Configuration and recovery

- `DriverConfig::validate(&error)` checks the settings and can return an
  explanation. The shunt range defaults to **±163.84 mV**. Select **±40.96 mV**
  for a smaller differential input range. If using temperature compensation,
  enter the shunt's coefficient in ppm/°C. Compensation uses the INA229's die
  temperature, so thermal coupling matters.
- `begin()` resets the chip, checks the TI manufacturer ID, and verifies
  readback of CONFIG, ADC_CONFIG, SHUNT_CAL, and SHUNT_TEMPCO. It does not
  check conversion readiness. Use `getDeviceId()` to inspect the
  INA229 die ID and revision separately.
- The driver can reuse a successful health check for up to seven subsequent
  accesses. `isHealthy()` forces a configuration check and can reapply
  settings after a mismatch. After initialization or possible recovery, allow
  a full conversion cycle for your settings before relying on fresh data.
  The default continuous configuration takes about **3.2 ms** per cycle.
- Read diagnostic flags before reading the accumulators when checking for
  overflow. Energy and charge can roll over, and reading either accumulator
  clears its overflow flag. Reading DIAG_ALRT can also clear latched flags.
  A device reset, including the reset in a successful `begin()`, clears
  accumulated totals. Recovery restores settings only.
  `resetAccumulators()` sends the clear command without verifying the result.
- The public API exposes diagnostic flags but provides no alert-threshold
  configuration or separate single-shot retrigger method.

See the [public header](src/INA229/INA229.hpp) for diagnostic and status methods.

## Portable C++

The core uses the C++17 standard library. Implement the two methods in
[`INA229::ISPI`](src/INA229/ISPI.hpp) and pass the adapter to
`INA229::INA229_Driver`. Keep chip select asserted across the command and
payload, use SPI mode 1 and MSB first, and follow the datasheet timing.
The adapter must outlive the driver and must not throw. Serialize access to a
shared bus. The included Arduino adapter defaults to 1 MHz.

CMake projects can add this repository as a subdirectory and link
`INA229::Driver`. Use `-DBUILD_TESTING=OFF` for a driver-only build.
Native tests require a C++20 compiler and use GoogleTest/GoogleMock.

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## Compatibility and validation

| Target | Build coverage |
| --- | --- |
| Arduino IDE or CLI | ESP32 Dev Module with Espressif Arduino core 3.3.12 |
| Arduino IDE or CLI | Raspberry Pi Pico (RP2040) and Pico 2 (RP2350) with the Earle Philhower core 6.5.0 |
| PlatformIO | `esp32dev` with `espressif32@6.10.0` (Arduino core 2.0.17) and explicit C++17 flags |
| Other C++17 targets | Bring your own [`ISPI` adapter](src/INA229/ISPI.hpp) and validate on your board |
| Classic Arduino Uno and Mega (AVR) | Unsupported with their default toolchains |

CI also compiles every example for ESP8266, Arduino UNO R4 Minima, Teensy 4.1
and STM32 Nucleo F411RE, but those boards aren't declared as supported yet.

**Hardware status:** tested with real INA229s on a WCH CH582F. The driver core
is platform independent, so the same code runs on ESP32, Raspberry Pi Pico and
any other C++17 target; only the SPI adapter changes. The included Arduino
adapter is a thin wrapper around the standard SPI library and is covered by
unit tests, but hasn't been run on a physical ESP32 or Pico yet. The
lost-connection check added in 1.1.1 is unit tested only so far. If you run
the library on real hardware, please
[open an issue](https://github.com/wonderful123/INA229-SPI-Driver/issues/new)
with your board, shunt and how the readings compare with a meter, whether good
or bad.

The [v1.0.0 changelog](CHANGELOG.md) records 117 passing native checks,
including C++17 compatibility and Arduino SPI transaction tests, plus
sanitizer runs. CI runs the [native tests](.github/workflows/tests.yml) and
[builds the examples](.github/workflows/packaging.yml) for every board listed here.

[MIT License](LICENSE) · [Changelog](CHANGELOG.md) ·
[Release workflow](.github/workflows/release.yml)
