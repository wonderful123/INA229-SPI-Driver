---
title: INA229 battery monitoring with energy and charge
description: Use the INA229 and INA228 ENERGY and CHARGE accumulators for battery coulomb counting and watt-hour logging. Covers signs, rollover time, overflow flags, resets and an Arduino example.
permalink: /ina229-battery-energy-charge/
---

The INA228 and INA229 do coulomb counting in hardware. In continuous mode the chip adds every conversion's current to a 40-bit **CHARGE** register and every conversion's power to a 40-bit **ENERGY** register, timed by an internal oscillator. Your microcontroller can sleep, be busy or poll slowly without losing charge, which is what makes these chips good for battery monitors.

## What each register measures

| Register | Units | Sign | Use it for |
| --- | --- | --- | --- |
| CHARGE (0x0A) | Coulombs: `CURRENT_LSB × CHARGE` | Signed (two's complement) | Net amp-hours in and out of a battery. Divide by 3600 for Ah. |
| ENERGY (0x09) | Joules: `51.2 × CURRENT_LSB × ENERGY` | Unsigned, only rises | Total energy through the shunt either way. Divide by 3600 for Wh. |

**ENERGY doesn't go down when a battery charges.** The POWER register is unsigned, so energy counts both directions as positive. To track a battery's state of charge, use **CHARGE**: it is signed and drops when current reverses. For energy in each direction separately, sample power and sign it with the current yourself.

## Accuracy and timing

TI specifies energy and charge accuracy as **1.0 % of full scale (maximum)**, set by the internal oscillator (±0.5 %) plus the measurement error. Averaging doesn't apply to the accumulators: every conversion is added.

Accumulation only works in **continuous** conversion modes. In triggered mode TI says the ENERGY and CHARGE results are invalid, because the chip doesn't track elapsed time between triggers.

## How long before it rolls over

At **full-scale current** the 40-bit CHARGE register rolls over after `2^20` seconds, about **12.1 days**, whatever your shunt or CURRENT_LSB. At a lower average current it lasts longer in proportion: at 10 % of the maximum it's about 121 days. ENERGY usually lasts longer still, depending on bus voltage. The [shunt chooser]({{ '/#shunt' | relative_url }}) shows both for your numbers.

On rollover the registers start again from zero and set **ENERGYOF** or **CHARGEOF** in DIAG_ALRT. Two catches:

- Reading ENERGY or CHARGE clears its overflow flag. Read DIAG_ALRT **first** if you want to know.
- Any reset clears both totals, including power loss and a reset in your own startup code. If totals must survive a reboot, save them to flash and add them back.

## Coulomb counting with INA229_SPI_Driver

```cpp
#include <INA229_SPI_Driver.h>

INA229::ArduinoSPI sensorSPI{SPI, 5};
INA229::INA229_Driver sensor{sensorSPI};

void setup() {
  Serial.begin(115200);
  SPI.begin();
  sensorSPI.begin();
  INA229::DriverConfig config;
  config.shuntResistor = 0.001;     // 1 mΩ
  config.maxExpectedCurrent = 100;  // A
  sensor.begin(config);             // default mode is continuous: accumulators run
}

void loop() {
  // Check overflow before reading the totals; reading them clears the flags.
  if (auto raw = sensor.getDiagnosticFlags()) {
    auto flags = static_cast<INA229::AlertStatus>(*raw);
    if (INA229::hasFlag(flags, INA229::AlertStatus::CHARGE_OF)) {
      Serial.println("Charge rolled over");
    }
  }
  if (auto coulombs = sensor.getChargeCoulombs()) {
    Serial.printf("Net charge: %.4f Ah\n", *coulombs / 3600.0);
  }
  if (auto joules = sensor.getEnergyJoules()) {
    Serial.printf("Energy: %.3f Wh\n", *joules / 3600.0);
  }
  delay(5000);
}
```

`sensor.resetAccumulators()` starts a new measurement window (it sets RSTACC). The library's **EnergyAndCharge** example does this when you type `r` in the serial monitor.

## Turning charge into state of charge

The INA229 gives net coulombs since the last reset, not a percentage. A simple battery gauge:

1. Start from a known point: fully charged (charger reports done), or a rested open-circuit voltage you trust.
2. `SoC = SoC_start + (charge_now_Ah − charge_start_Ah) / capacity_Ah`, with charging current reading positive. Flip the sign if your shunt is wired the other way.
3. Re-anchor at every full charge, because small offset errors add up over weeks.

The ±1 µV maximum offset means a 1 mΩ shunt can drift by up to 1 mA, about 24 mAh a day. A bigger shunt or regular re-anchoring keeps that small. See [choosing a shunt]({{ '/ina229-shunt-resistor-selection/' | relative_url }}).
