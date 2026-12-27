---
title: INA228 / INA229 current reading wrong? Causes and fixes
description: Why an INA228 or INA229 reports zero, double, 4× or 16× wrong, huge or negative current, and how to fix each case. Includes SHUNT_CAL, ADCRANGE, bit shifting and sign extension.
permalink: /ina228-ina229-current-reading-wrong/
---

Most wrong current readings on these chips come from a handful of mistakes, and the size of the error usually tells you which. Bus voltage doesn't depend on calibration, so if **voltage is right but current is wrong**, start here.

To check your own register values, enter them in the setup helper's [Fix a wrong reading]({{ '/#fix' | relative_url }}) page. It works out the true current from the shunt voltage and names the mistake.

## Current, power, energy and charge are all zero

**SHUNT_CAL is 0.** TI: "If the value loaded into the SHUNT_CAL register is zero, the current value reported through the CURRENT register is also zero." It resets to 0 at every power-up and every reset, so it has to be written each time, after any write of the RST bit.

Read SHUNT_CAL (0x02) back after writing it. If it reads 0, the SPI or I²C write isn't arriving, or a later reset wiped it.

If SHUNT_CAL is right and current is still zero, look at VSHUNT (0x04). If that's zero too, nothing reaches IN+ and IN−: check the sense wires, or make sure the current really flows through the shunt.

## Current is exactly 4× off

**ADCRANGE and SHUNT_CAL disagree.** With ADCRANGE = 1 (CONFIG bit 4, ±40.96 mV), SHUNT_CAL must be **4×** the ADCRANGE = 0 value:

```
SHUNT_CAL = 13107.2e6 × CURRENT_LSB × R_shunt   × 4 if ADCRANGE = 1
```

Either the ×4 was left out after setting ADCRANGE = 1, or it was applied while CONFIG still has ADCRANGE = 0. A reset clears CONFIG back to ADCRANGE = 0 too, so a reading that becomes 4× off later points to a reset followed by rewriting SHUNT_CAL only. Read both registers back and compare them with the formula.

## About 2× too high on a breakout board {#about-2-too-high-on-a-breakout-board}

**The chip may be sensing more than the shunt.** If the sense connections meet the current path before the shunt's own pads, the copper in between adds to the resistance. A few milliohms of trace is a lot next to a 15 mΩ shunt.

Owners of SparkFun's Qwiic INA228 board (SEN-31438) have reported this: readings near twice the real current, and an effective resistance of about 27 to 30 mΩ with a 15 mΩ shunt fitted. An INA237 board showed the same. SparkFun has said it looks like a real issue. See the [SparkFun forum thread](https://community.sparkfun.com/t/ina228-qwiic-sen-31438-current-reading-approximately-2x-actual-current/69882) for the measurements and any later fix.

To tell this apart from a settings mistake, check that `VSHUNT ÷ R` agrees with the CURRENT reading. If both are wrong by the same factor, the registers are fine and the resistance isn't what you entered.

To correct it:

1. Put a meter in series and pass a steady current that's a good part of your normal range.
2. Work out the effective resistance: `R_effective = R_entered × (chip reading ÷ meter reading)`. A 15 mΩ setting that reads 3.6 A when the meter says 2.0 A gives 27 mΩ.
3. Use that value as the shunt resistance, and check a second, different current.

Do this for each board. Copper changes by about 0.4 % per °C, so a reading corrected this way drifts more with temperature than one taken from the shunt's own pads.

## Current is 16× too high

**The 4-bit shift is missing.** CURRENT and VSHUNT are 24-bit registers with the 20-bit result in bits 23–4; bits 3–0 are reserved and read 0. Shift right by 4 before scaling:

```c
int32_t raw = (buf[0] << 16) | (buf[1] << 8) | buf[2];  // 24-bit word
raw >>= 4;                                              // now 20-bit
```

16× too **low** means you shifted twice.

## Negative currents read as huge positive numbers

**No sign extension.** CURRENT, VSHUNT and CHARGE are two's complement. After the shift, a 20-bit value with bit 19 set is negative:

```c
if (raw & 0x80000) raw -= 0x100000;   // sign-extend 20 bits
double amps = raw * current_lsb;
```

A small negative current that reads near `+2^20 × CURRENT_LSB` (about your maximum current × 2) is this bug.

## Current is negative when you expected positive

Current flowing from **IN+ to IN−** reads positive. Swap the sense wires, or treat negative as charging. The CHARGE register follows the same sign.

## Off by some other factor

- **Shunt value in the wrong units.** 2 mΩ is `0.002` ohms. Entering `2` or `0.02` makes SHUNT_CAL 1000× or 10× too big.
- **Two different CURRENT_LSB values.** SHUNT_CAL and the reading conversion must use the same CURRENT_LSB. Rounding one but not the other gives a fixed error, usually small.
- **SHUNT_CAL over 32767.** Bit 15 is reserved, so the top bit is lost. Lower CURRENT_LSB or use a smaller shunt.
- **The shunt isn't the value printed on it,** or the sense wires aren't on its own pads. The calculation from VSHUNT ÷ R won't match a meter either. Use Kelvin connections and measure the shunt.

## Readings are 0 or stuck at the maximum, and MATHOF is set

**More current flows than SHUNT_CAL was scaled for.** TI's FAQ: when the shunt sees more current than the one used to calculate SHUNT_CAL, the MATHOF flag (DIAG_ALRT bit 9) is set and "the results may show 0, or possibly the max register value." Recalculate with a higher maximum current. MATHOF stays set until another conversion or an accumulator reset.

## Small, steady errors

TI's FAQ also lists causes outside the registers: shunt tolerance larger than expected, sense traces carrying load current, unbalanced or oversized input filter resistors (keep them within the datasheet's values and equal on both inputs), and surge currents at the inputs (a 1–10 nF capacitor across IN+ and IN− helps). If VSHUNT ÷ R disagrees with a meter, look here before the code.

## Current clips at a fixed value

The shunt voltage is past full scale: ±163.84 mV (ADCRANGE 0) or ±40.96 mV (ADCRANGE 1). Use the wider range or a smaller shunt. If VSHUNT is still inside the range, the current is above the maximum used for CURRENT_LSB and SHUNT_CAL: see the MATHOF section above. The [shunt chooser]({{ '/#shunt' | relative_url }}) shows the headroom for each shunt.

## Reading jumps between two values

CURRENT and VSHUNT are read in separate transfers and can come from different conversions. With a changing load they won't agree exactly. Increase averaging (AVG bits in ADC_CONFIG), or read straight after the conversion-ready flag.

INA229_SPI_Driver handles the shift, sign extension, ADCRANGE scaling and SHUNT_CAL, and checks after each reset that its settings are still in place.
