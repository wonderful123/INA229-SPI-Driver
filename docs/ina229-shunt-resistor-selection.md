---
title: Choosing a shunt resistor for the INA228 and INA229
description: How to pick the shunt resistance and ADCRANGE for a TI INA228 or INA229, trading accuracy at low current against heat, with worked examples for 10 A, 50 A and 100 A.
permalink: /ina229-shunt-resistor-selection/
---

The INA228 and INA229 measure the voltage across a shunt resistor, with a full-scale range of **±163.84 mV** (ADCRANGE = 0) or **±40.96 mV** (ADCRANGE = 1). Choosing the shunt means picking the resistance that uses most of that range at your largest current without overheating.

## The rule

```
R_shunt ≤ V_full_scale / I_max
```

TI's own example: 10 A on the ±163.84 mV range allows at most 16.38 mΩ, so they choose the nearest standard value below it, **16.2 mΩ**. Leave 10–20 % headroom if your peaks aren't well known. Above full scale the ADC clips and every reading based on current is wrong.

The shunt is only one of two limits. The maximum current you calibrate for sets `CURRENT_LSB = I_max / 2^19`, and the CURRENT register tops out at ±I_max, so you can read up to the **smaller** of `V_full_scale / R` and that I_max. With 15 mΩ and I_max = 5 A, the shunt allows ±10.9 A but readings stop at ±5 A: above that the chip's maths overflows (MATHOF) and current, power, energy and charge won't read correctly. Set I_max to your real peak, start-up surges included.

## Why bigger is more accurate

The chip's shunt offset is at most **±1 µV**, and its gain error is at most **±0.05 %**. The offset is a fixed voltage, so the current error it causes is `1 µV / R`:

| Shunt | Offset as current | Error at 100 mA | Heat at 20 A |
| --- | --- | --- | --- |
| 0.5 mΩ | 2 mA | 2 % | 0.2 W |
| 2 mΩ | 0.5 mA | 0.5 % | 0.8 W |
| 6 mΩ | 0.17 mA | 0.17 % | 2.4 W |

At large currents the gain error and the shunt's own tolerance (often 1 %) dominate. The shunt size mostly matters for **small currents**, such as a battery system's idle draw.

## Why bigger is hotter

The shunt dissipates `P = I² × R`. At 50 A, a 2 mΩ shunt makes 5 W. Use a part rated for at least twice the heat you calculate, and remember a hot shunt changes value. Its temperature coefficient (ppm/°C) can be entered into the chip's **SHUNT_TEMPCO** register for compensation, which works best when the shunt and the INA229 are thermally close.

## ADCRANGE = 1: a smaller shunt for the same current

The ±40.96 mV range lets you use a shunt **4× smaller** at the same current, cutting heat by 4×. Its steps are 4× finer (78.125 nV instead of 312.5 nV), but the ±1 µV offset stays the same, so low-current accuracy gets worse in proportion to the smaller shunt. Use it when heat or a standard low-value shunt forces you to. If you do, SHUNT_CAL must be multiplied by 4, a common mistake.

## Worked examples

| Max current | ADCRANGE 0 | ADCRANGE 1 | Notes |
| --- | --- | --- | --- |
| 10 A | 15 mΩ (150 mV, 1.5 W) | 3 mΩ (30 mV, 0.3 W) | TI example uses 16.2 mΩ with no headroom |
| 50 A | 3 mΩ (150 mV, 7.5 W) | 0.75 mΩ (37.5 mV, 1.9 W) | Range 1 is usually the practical choice |
| 100 A | 1.5 mΩ (150 mV, 15 W) | 0.3 mΩ (30 mV, 3 W) | Or a 100 A / 75 mV industrial shunt (0.75 mΩ) on range 0 |

Industrial shunts are marked with current and voltage. A **100 A / 75 mV** shunt is 75 mV ÷ 100 A = **0.75 mΩ**. A 75 mV drop fits the ±163.84 mV range but not the ±40.96 mV one.

## Then set the registers

With the shunt chosen:

```
CURRENT_LSB = I_max / 2^19
SHUNT_CAL   = 13107.2e6 × CURRENT_LSB × R_shunt      (×4 for ADCRANGE = 1)
```

SHUNT_CAL must land between 1 and 32767. With the minimum CURRENT_LSB this becomes `25000 × I_max × R_shunt`, so a shunt that uses the ADC range sensibly always fits.

The [shunt chooser]({{ '/#shunt' | relative_url }}) does all of this for your numbers and shows the error at your typical current and the heat at your maximum. Then [Set up my board]({{ '/#setup' | relative_url }}) writes the code.
