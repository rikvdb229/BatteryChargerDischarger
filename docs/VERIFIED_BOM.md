# BattCycler V4 — Verified Bill of Materials

All C-numbers verified against the JLCPCB parts database (2026-04-03).
C-numbers marked with ✅ are confirmed in stock. ⚠️ means check stock before ordering.

---

## CORRECTIONS FROM PREVIOUS BOM

| Component | OLD C-number | Problem | NEW C-number |
|-----------|-------------|---------|-------------|
| AP63203WU (system 5V) | C2855928 | **Max input 32V < 36V bus!** | **Replaced with TPS54360 (C44377)** |
| SMAJ33CA (36V bus TVS) | C113978 | **Standoff 33V < 36V bus!** | **SMAJ40CA C132939** |
| SMAJ28CA (battery TVS) | C113970 | **Standoff 28V < 29.4V charge!** | **SMAJ36CA C87270** |
| INA228AIDGSR | C5182299 | Was a zener diode! | **C2887910** |
| MCP4728-E/UN | C504863 | Was a limit switch! | **C108207** |
| MCP6002T-I/SN | C47025 | Not found | **C7377** (SOIC-8 package) |
| BSS138 | C112118 | Not found | **C52895** |
| 0.1Ω shunt | C25979 | Not found | **C346817** |
| 0.05Ω degeneration | C218439 | Was 232kΩ! | **C2903475** |
| AO3401A P-FET | C15127 | Vds only 30V, marginal | **SI2319CDS C146287** (40V) |
| SS34 catch diodes | C8678 | 40V rating, 36V input = marginal! | **SS36 C16015** (60V) for U1, **B560C C85100** (60V/5A) for U5 |
| DZ1 zener 12V | C8056 | Doesn't exist in database! | **BZT52C12S C14643** (SOD-323) |

---

## COMPLETE VERIFIED BOM

### Sheet 1: Power System (36V → 5V → 3.3V)

| Ref | Component | Value | Package | C-number | Stock | Notes |
|-----|-----------|-------|---------|----------|-------|-------|
| J1 | Screw terminal 2P | 5.0mm | THT | ✅ C8269 | 56K | 36V input from Mean Well |
| TVS1 | SMAJ40CA-TR | 40V standoff | SMA | ✅ C132939 | 4.5K | 36V bus transient protection |
| C1 | Electrolytic SMD | 100uF/50V | D6.3×7.7mm | ✅ C3151829 | 143K | Bulk input cap |
| C2 | Ceramic | 0.1uF/50V | 0603 | ✅ C14663 | — | HF bypass near J1 |
| **U1** | **TPS54360DDAR** | 36V→5V buck | SOIC-8-EP | ✅ **C44377** | 10K | **System 5V supply** (was AP63203) |
| L1 | PNLS6045-220M | **22uH** 3A sat | 6×6mm | ✅ **C2849539** | 7K | Shielded, 3A saturation, 125mΩ |
| D1 | **SS36** | Catch diode **60V**/3A | SMA | ✅ **C16015** | 605K | NOT SS34 (40V)! TPS54360 needs ≥60V |
| RT1_CLK | Resistor | 162k 1% | 0603 | ✅ **C165760** | 19K | Sets 600kHz switching freq |
| C3, C4 | Ceramic | 10uF/50V | 1206 | ✅ C89632 | 1.1M | U1 input caps (×2) |
| C5 | Ceramic | 22uF/25V | 1210 | ✅ C52306 | 618K | U1 output cap |
| R1 | Resistor | 100k | 0603 | ✅ C25803 | — | FB divider top (sets 5V) |
| R2 | Resistor | 24.9k | 0603 | ✅ C23182 | — | FB divider bottom |
| C_BOOT1 | Ceramic | 0.1uF | 0603 | ✅ C14663 | — | Bootstrap cap (0.1uF per datasheet) |
| R_COMP1 | Resistor | 7.5k | 0603 | ✅ C23164 | — | Compensation (600kHz, 5V/1A) |
| C_COMP1 | Ceramic | 47nF | 0603 | ✅ C1713 | — | Compensation |
| C_HF1 | Ceramic | 68pF | 0603 | ✅ C1674 | — | HF compensation pole |
| **U2** | **AP2112K-3.3** | 5V→3.3V LDO | SOT-23-5 | ✅ **C51118** | 174K | System 3.3V |
| C6 | Ceramic | 10uF | 0603 | ✅ C19702 | — | LDO input |
| C7 | Ceramic | 22uF | 0805 | ✅ C45783 | — | LDO output |
| LED1 | Green | Power ON | 0805 | ✅ C2297 | — | Optional |
| R3 | Resistor | 1k | 0603 | ✅ C22548 | — | LED current limit |

### Sheet 2: ESP32-S3 Controller

| Ref | Component | Value | Package | C-number | Stock | Notes |
|-----|-----------|-------|---------|----------|-------|-------|
| **U3** | **ESP32-S3-WROOM-1U-N16R8** | MCU+WiFi | SMD | ✅ **C3013946** | 18K | U.FL antenna, 16MB flash, 8MB PSRAM |
| **U4** | **MCP4728-E/UN** | 4-ch DAC | MSOP-10 | ✅ **C108207** | 1.6K | I2C 0x60, ch A=load, ch B=charger |
| J2 | Micro-SD slot | Push-push | SMD | ✅ C266612 | 1.5K | SPI interface |
| SW1 | Tactile switch | Reset | 6×6mm | ✅ C720477 | — | |
| SW2 | Tactile switch | Boot | 6×6mm | ✅ C720477 | — | |
| RT1 | NTC thermistor | 10kΩ | 0805 | ✅ C2892549 | 48K | Near MOSFETs |
| R5, R6 | Resistor | 10k | 0603 | ✅ C25804 | — | EN + boot pullups |
| R7, R8 | Resistor | 4.7k | 0603 | ✅ C23162 | — | I2C pullups |
| R9 | Resistor | 10k | 0603 | ✅ C25804 | — | NTC divider |
| R10, R13 | Resistor | 100Ω | 0603 | ✅ C22775 | — | ADC series protection |
| R11 | Resistor | 200k | 0603 | ⚠️ C17540 | — | 36V sense divider top |
| R12 | Resistor | 10k | 0603 | ✅ C25804 | — | 36V sense divider bottom |
| C9-C14 | Various | Decoupling | 0603 | ✅ Various | — | 10uF + 0.1uF per IC |
| C17, C18 | Ceramic | 1nF | 0603 | ✅ C1588 | — | ADC input filters |
| C15, C16 | Ceramic | 1uF | 0603 | ✅ C15849 | — | EN filter + DAC decouple |

### Sheet 3: Charger Circuit (TPS54360 → variable voltage)

| Ref | Component | Value | Package | C-number | Stock | Notes |
|-----|-----------|-------|---------|----------|-------|-------|
| **U5** | **TPS54360DDAR** | Charger buck | SOIC-8-EP | ✅ **C44377** | 10K | 36V → 3-30V adjustable |
| L2 | SMDRI127-330MT | **33uH** 5.5A sat | 12.3×12.3mm | ✅ **C9400** | 49K | Shielded, 5.5A sat. Larger: OK for charger. |
| D2 | **B560C-13-F** | Catch diode **60V/5A** | SMC | ✅ **C85100** | 63K | 5A rating for 2A charger (NOT SS34!) |
| RT2_CLK | Resistor | 324k 1% | 0603 | ✅ **C136936** | 4.3K | Sets 300kHz switching freq |
| C19, C20 | Ceramic | 10uF/50V | 1206 | ✅ C89632 | 1.1M | Charger input caps (×2) |
| C21-C24out | Ceramic | **10uF/50V** | 1206 | ✅ **C89632** | 1.1M | Output caps **×4** (2×10uF = 20uF effective, 50V rated for variable output) |
| C23 | Ceramic | 0.1uF/50V | 0603 | ✅ C14663 | — | HF bypass |
| C_BOOT2 | Ceramic | 0.1uF | 0603 | ✅ C14663 | — | Bootstrap (0.1uF per datasheet) |
| R_COMP2 | Resistor | 18k | 0603 | ✅ C25810 | — | Compensation (300kHz, variable/2A) |
| C_COMP2 | Ceramic | 47nF | 0603 | ✅ C1713 | — | Compensation |
| C_HF2 | Ceramic | 56pF | 0603 | ✅ C1673 | — | HF compensation pole |
| R14 | Resistor | 100k | 0603 | ✅ C25803 | — | FB divider top |
| R15 | Resistor | 3.3k | 0603 | ✅ C22978 | — | FB divider bottom (default ~25V) |
| R_INJ | Resistor | 47k | 0603 | ✅ C25819 | — | DAC→FB injection |
| **Q5** | **SI2319CDS-T1-GE3** | P-FET 40V | SOT-23 | ✅ **C146287** | 40K | Charge path switch (was AO3401 30V) |
| Q6 | BSS138 | N-FET driver | SOT-23 | ✅ **C52895** | 27K | Level shift for P-FET gate |
| R16 | Resistor | 10k | 0603 | ✅ C25804 | — | P-FET gate pullup (default OFF) |
| R17 | Resistor | 10k | 0603 | ✅ C25804 | — | Gate drive divider |
| DZ1 | **BZT52C12S** | 12V zener | SOD-323 | ✅ **C14643** | 129K | Vgs clamp for P-FET (CRITICAL) |

### Sheet 4: Discharge Load + Sensing

| Ref | Component | Value | Package | C-number | Stock | Notes |
|-----|-----------|-------|---------|----------|-------|-------|
| F2 | PTC fuse | 3A | 1812 | ✅ C883136 | — | Battery input |
| TVS2 | SMAJ36CA | 36V standoff | SMA | ✅ **C87270** | 377K | Battery transient protection |
| D3 | SS34 | Reverse polarity | SMA | ✅ C8678 | 2.1M | |
| **U6** | **INA228AIDGSR** | Power monitor | VSSOP-10 | ✅ **C2887910** | 590 | 20-bit bidirectional |
| **R_SHUNT** | **CSRN2512FTR100** | 0.1Ω 1% 2W | 2512 | ✅ **C346817** | 2.4K | Kelvin connection! |
| **U7** | **MCP6002T-I/SN** | Op-amp | SOIC-8 | ✅ **C7377** | 84K | Rail-to-rail |
| Q1-Q4 | IRFP150N | Load FETs | TO-247 | — external | — | Hand solder, ×4 |
| **R_DEG1-4** | **HoJLR2512-3W-50mR** | 0.05Ω 1% 3W | 2512 | ✅ **C2903475** | 123K | Source degeneration ×4 |
| R18 | Resistor | 100Ω | 0603 | ✅ C22775 | — | Gate series |
| R19 | Resistor | 100Ω | 0603 | ✅ C22775 | — | Op-amp input protection |
| R20 | Resistor | 10k | 0603 | ✅ C25804 | — | Gate pulldown SAFETY |
| C24, C25 | Ceramic | 0.1uF | 0603 | ✅ C14663 | — | INA228 + op-amp decouple |
| C26, C27 | Ceramic | 1nF | 0603 | ✅ C1588 | — | INA228 input filter |
| C28 | Ceramic | 10nF | 0603 | ✅ C1624 | — | Compensation cap CRITICAL |
| D4 | 1N5819 | Flyback | SMA | ✅ C2474 | — | |

### Sheet 5: User Interface + Connectors

| Ref | Component | Value | Package | C-number | Stock | Notes |
|-----|-----------|-------|---------|----------|-------|-------|
| J3 | JST-XH 8-pin | TFT cable | THT | ✅ C157972 | 27K | B8B-XH-A |
| J4 | USB-C 16-pin | Firmware | SMD | ✅ C2765186 | 946K | |
| J5 | JST-XH 5-pin | Buttons | THT | ✅ C157991 | 106K | B5B-XH-A |
| J6 | XT30PW-M | Battery | THT | ✅ C431092 | 77K | 30A rated, keyed, gold |
| J7 | JST-XH 3-pin | Fan | THT | ✅ C144394 | 126K | B3B-XH-A |
| R21, R22 | Resistor | 5.1k | 0603 | ✅ C23186 | — | USB CC pulldowns |
| R23 | Resistor | 1M | 0603 | ✅ C22935 | — | USB shield |
| R24 | Resistor | 1k | 0603 | ✅ C22548 | — | Fan gate + LED |
| R25-R27 | Resistor | 10k | 0603 | ✅ C25804 | — | Button pullups |
| C29-C31 | Ceramic | 0.1uF | 0603 | ✅ C14663 | — | Button debounce |
| Q7 | BSS138 | Fan driver | SOT-23 | ✅ C52895 | 27K | |
| D5 | 1N5819 | Fan flyback | SMA | ✅ C2474 | — | |
| LED2 | Green | Status | 0805 | ✅ C72043 | — | |

### External / Hand-Solder Components

| Component | Source | Est. Cost | Notes |
|-----------|--------|-----------|-------|
| Mean Well LRS-75-36 | Mouser/DigiKey/AliExpress | $12 | 220V AC → 36V DC, 75W |
| IEC C14 inlet + fuse | AliExpress | $1 | Panel mount, back of enclosure |
| SMA antenna + U.FL pigtail | AliExpress | $1.50 | Panel mount, back of enclosure |
| ILI9341 2.8" TFT (no touch) | AliExpress | $3.50 | SPI module, front panel |
| 4× IRFP150N TO-247 | AliExpress/Mouser | $2.00 | Hand solder |
| 4× TO-247 clip-on heatsinks | AliExpress | $1.20 | |
| 3× Omron B3F-1000 buttons | LCSC C93157 | $0.22 | Front panel, wired |
| 2× 4mm banana jacks | AliExpress | $0.80 | Front panel |
| 40mm 5V fan | AliExpress | $1.00 | Back panel |
| 3D printed enclosure | Filament | $2-5 | |

---

## ALL TBDs RESOLVED (2026-04-03)

All previously TBD items now have verified C-numbers:
- ✅ L1: 22uH PNLS6045-220M (**C2849539**) — 3A sat, 6×6mm
- ✅ L2: 33uH SMDRI127-330MT (**C9400**) — 5.5A sat, 12.3mm
- ✅ DZ1: BZT52C12S 12V zener (**C14643**) — SOD-323, 129K stock
- ✅ D1: SS36 60V catch diode (**C16015**) — for system 5V buck
- ✅ D2: B560C-13-F 60V/5A catch diode (**C85100**) — for charger buck
- ✅ RT1_CLK: 162k (**C165760**) — sets 600kHz for U1
- ✅ RT2_CLK: 324k (**C136936**) — sets 300kHz for U5
- ✅ Compensation: R/C values per TPS54360 datasheet for each converter
- ✅ C21-C24out: Changed from 22uF/50V (doesn't exist in small package) to **4× 10uF/50V C89632** (1206, same part as input caps). 
- ✅ R11 (200k, **C17540**) — confirmed fine by user.

---

## Cost Summary

| Category | Cost |
|----------|------|
| PCB fab (5 pcs JLCPCB) | $3-5 |
| SMT assembly | $15-20 |
| Extended parts fee (~5 parts) | $7.50 |
| Mean Well LRS-75-36 | $12 |
| TFT module + antenna + connectors | $6 |
| MOSFETs + heatsinks + fan | $4.20 |
| Buttons + banana jacks + IEC inlet | $3 |
| Enclosure | $2-5 |
| **Total per unit** | **$53-63** |
