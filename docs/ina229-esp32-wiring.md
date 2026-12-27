---
title: INA229 ESP32 wiring and first reading
description: How to wire a TI INA229 SPI power monitor to an ESP32, which pins to use, how to connect the shunt and VBUS, and a complete Arduino sketch that prints voltage and current.
permalink: /ina229-esp32-wiring/
---

The INA229 talks SPI, runs from 2.7 V to 5.5 V, and measures a bus of up to 85 V. That means it can sit on a 12 V, 24 V or 48 V battery while its logic side runs from the ESP32's 3.3 V.

## Wiring diagram

<img src="{{ '/assets/ina229-esp32-wiring.jpg' | relative_url }}" width="2688" height="1512" style="width:100%;height:auto" alt="Wiring diagram of an ESP32 and an INA229 module: 3V3 to VCC, GND to GND, GPIO 5 to CS, GPIO 18 to SCLK, GPIO 19 to MISO, GPIO 23 to MOSI and optional GPIO 22 to ALERT. An external shunt sits between the main fuse and the load, with IN+ and VBUS on the battery side and IN− on the load side">

This shows an external shunt on the high side, between the battery and the load. Fit the main fuse close to the battery, size it for your cable, and disconnect the battery while you wire it up.

**Use one shunt, not two.** Many modules come with their own shunt, usually marked R015 or R002. With an external shunt, that one has to be removed, or the two sit in parallel, the readings are wrong and load current flows through the thin sense wires. To use the module's own shunt instead, leave out the external one and run the load current through the module's IN+ and IN− terminals, within its rating.

## Pin connections

| INA229 pin | ESP32 Dev Module | Notes |
| --- | --- | --- |
| VS | 3.3 V | Chip supply, 2.7–5.5 V. Use the same supply as the ESP32 so the logic levels match. |
| GND | GND | Shared with the ESP32 and the circuit being measured. |
| SCLK | GPIO 18 | SPI clock (VSPI default). |
| SDO (MISO) | GPIO 19 | Data from the INA229. |
| SDI (MOSI) | GPIO 23 | Data to the INA229. |
| CS | GPIO 5 | Any free GPIO works; pass it to the driver. |
| ALERT | Any input GPIO, optional | Open-drain; needs a pull-up. |
| IN+ / IN− | Across the shunt | Use Kelvin (sense) connections on the shunt's own pads. |
| VBUS | The rail to measure | Measurement input only, up to 85 V. Not a power pin. |

The SPI bus runs in **mode 1** (CPOL = 0, CPHA = 1), MSB first. The driver's Arduino adapter uses 1 MHz by default, which is plenty for these readings.

> If the module's datasheet and this table disagree, follow the module. Breakout boards rename pins and some add level shifters or their own shunt.

## High side or low side

The INA229's inputs work from −0.3 V to 85 V common mode, so the shunt can go in the positive lead (high side) or the ground lead (low side).

- **High side** (shunt between supply and load) is usually better. The load keeps a solid ground, and the chip can see a short to ground.
- **Low side** (shunt between load and ground) works too. The load's ground then floats a few millivolts above system ground.

Current flowing from IN+ to IN− reads positive. If your readings have the wrong sign, swap IN+ and IN−, or treat negative as charging.

## The first sketch

Install **INA229_SPI_Driver** from the Arduino Library Manager (or `wonderful123/INA229_SPI_Driver` in PlatformIO), then upload this. Set the shunt value and the largest current you expect.

```cpp
#include <INA229_SPI_Driver.h>

constexpr uint8_t CHIP_SELECT = 5;
INA229::ArduinoSPI sensorSPI{SPI, CHIP_SELECT};
INA229::INA229_Driver sensor{sensorSPI};

void setup() {
  Serial.begin(115200);
  SPI.begin();            // SCLK 18, MISO 19, MOSI 23 on ESP32 Dev Module
  sensorSPI.begin();

  INA229::DriverConfig config;
  config.shuntResistor = 0.002;     // ohms: 2 mΩ
  config.maxExpectedCurrent = 10;   // amps, including peaks

  const char *error = nullptr;
  if (config.validate(&error) != INA229::Status::OK) {
    Serial.println(error);
    return;
  }
  auto status = sensor.begin(config);
  Serial.println(INA229::statusToString(status).data());
}

void loop() {
  auto volts = sensor.getBusVoltage();
  auto amps = sensor.getCurrentAmps();
  if (volts && amps) {
    Serial.printf("%.4f V  %.6f A\n", *volts, *amps);
  } else {
    Serial.println(INA229::statusToString(sensor.getLastStatus()).data());
  }
  delay(1000);
}
```

`begin()` resets the chip, checks TI's manufacturer ID (0x5449) and reads back every setting it wrote. If it reports **Device ID Mismatch** or **Communication Error**, the problem is the SPI wiring, not the shunt.

## If it doesn't work

- **Communication error / ID mismatch:** check MISO and MOSI aren't swapped, that CS goes to the pin you passed, and that VS and GND are connected. A floating MISO often reads as 0x0000 or 0xFFFF.
- **Voltage right, current zero:** SHUNT_CAL is zero or the shunt isn't between IN+ and IN−. The driver writes SHUNT_CAL for you, so check the shunt wiring.
- **Current off by a fixed factor:** the shunt value in the code is wrong (2 mΩ is `0.002`, not `2`). Use the [troubleshooting page]({{ '/ina228-ina229-current-reading-wrong/' | relative_url }}) or the setup helper's [Fix a wrong reading]({{ '/#fix' | relative_url }}) page.

Not sure what values to use? [Set up my board]({{ '/#setup' | relative_url }}) works them out from your shunt, and the [shunt chooser]({{ '/#shunt' | relative_url }}) suggests one if you don't have it yet.
