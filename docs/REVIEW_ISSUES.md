# BattCycler V4 — Schematic Review Issues

**Review date: 2026-04-04.** Based on BOM and netlist exported from EasyEDA.

---

## BUGS — must fix before PCB order

### BUG 1 — CRITICAL: R3 timing resistor wrong value

- **R3 = 13kΩ** on U1 RT/CLK (pin 4). This sets the TPS54360 switching frequency.
- 13kΩ would set fsw > 4MHz, well above the 2.5MHz maximum.
- The converter will not regulate properly and may damage itself.
- **Fix:** Change R3 to **~100kΩ** (for ~600kHz) or **162kΩ** per the original guide. R3 and R6 currently share the same BOM line (both 13kΩ). R6 = 13kΩ on COMP is fine — only R3 is wrong. They need to be different values.

### BUG 2 — HIGH: GPIO46 shorted to I2C_SDA

- Netlist shows U3.16 (GPIO46) on the I2C_SDA net alongside R9.1, U3.12, U4.3, U6.4.
- GPIO46 should NOT be connected to I2C_SDA. This was left over when R9 was moved to the correct net — the old GPIO46 trace was not removed.
- This shorts an unused GPIO to the I2C bus, which could cause bus contention.
- **Fix:** Disconnect U3 pin 16 (GPIO46) from the I2C_SDA net. Leave GPIO46 unconnected.

### BUG 3 — HIGH: R33 (ENC_PUSH pullup) miswired

- R33 (10kΩ pullup for encoder push button) is connected between the GND side of C34 and +3V3, instead of between ENC_PUSH and +3V3.
- Netlist evidence: `$5N2499: C34.2 R33.1` — R33 is on C34 pin 2 (GND side), not on ENC_PUSH.
- The encoder push button has no pullup. GPIO5 will float when the button is not pressed.
- **Fix:** Connect R33 between +3V3 and the ENC_PUSH net (same node as C34.1, J5.3, U3.5).

---

## CONCERNS — verify or decide

### CONCERN A — TFT MISO not connected

- J3 (TFT header) has 8 pins: VCC, GND, CS, RST, DC, MOSI, SCLK, BL. No MISO.
- SPI_MISO only connects to the SD card (J2.7) and ESP32 (U3.30).
- The ILI9341 is write-only in this configuration — no pixel readback needed.
- **Verdict:** OK by design. No action needed.

### CONCERN B — C23/C24 are electrolytics, guide says ceramic

- BOM: RVT1H220M0605 (22uF 50V electrolytic, SMD 6.3mm can).
- Guide specifies 22uF 50V X7R 1210 ceramic.
- Electrolytics have ~100-500mΩ ESR vs ~3mΩ for ceramics. This means higher output ripple (~50-120mV) on the charger output.
- For CC/CV battery charging, this ripple is acceptable. The higher ESR also adds a zero to the compensation loop, which can help stability.
- **Verdict:** Acceptable as-is. Optionally add a 4.7uF 50V 0805 ceramic in parallel for cleaner HF filtering.

### CONCERN C — INA228 INP/INM pin mapping

- U6.9 on POST_SHUNT, U6.10 on BATT_FUSED.
- Verify in EasyEDA which physical pin is INP and which is INM.
- If swapped relative to the current direction, discharge current reads negative (or vice versa). This can be handled in firmware but is easier to get right in hardware.
- **Verdict:** Verify pin mapping. Not a showstopper — sign can be handled in firmware.

### CONCERN D — FB net names (cosmetic)

- Sheet 1 uses net name "FB", Sheet 3 uses "FB2".
- These are separate nets (no conflict), but the guide calls them "FB_5V" and "FB_CHG".
- **Verdict:** Rename if you want consistency with the guide. Functionally correct as-is.

---

## EXTENDED PARTS — optional optimization

These FOJAN-brand resistors are extended ($3 each). Swap to UNI-ROYAL equivalents if basic versions exist:

| Designator | Value | Current LCSC | Potential basic swap |
|------------|-------|--------------|---------------------|
| R22 | 18kΩ 0603 | C2907001 (FOJAN) | UNI-ROYAL 18kΩ 0603 |
| R13 | 200kΩ 0402 | C2906866 (FOJAN) | UNI-ROYAL 200kΩ 0402 |

Oddball precision values (R1=523kΩ, R2=84.5kΩ, R4=53.6kΩ, R5=10.2kΩ, R16=324kΩ) will always be extended regardless of brand.
