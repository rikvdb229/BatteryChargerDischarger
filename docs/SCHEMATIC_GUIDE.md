# BattCycler V4 — EasyEDA Schematic Guide

**Updated 2026-04-03.** C-numbers verified against JLCPCB database.

**Design principle:** Follow datasheet typical application circuits. Don't reinvent component values — use what the IC manufacturer tested and validated. This guide tells you WHAT to place and HOW to connect. For component VALUES (caps, inductors, resistors), refer to the linked datasheets.

**Workflow:** You select components in EasyEDA. Export BOM. Claude reviews.

---

## Project Setup

1. **File → New → Project** → "BattCycler_V4"
2. Create **5 schematic sheets**:

| Sheet | Name | Purpose |
|-------|------|---------|
| 1 | Power_System | 36V input, TPS54360 → 5V, AP2112K → 3.3V |
| 2 | ESP32S3_Controller | MCU, DAC, SD card, ADC inputs |
| 3 | Charger_Circuit | TPS54360 variable buck, P-FET switch |
| 4 | Discharge_Load_Sensing | INA228, op-amp, 4× MOSFET, battery input protection |
| 5 | Connectors_Interface | TFT header, USB-C, XT30, rotary encoder, fan, E-stop |

---

# SHEET 1: POWER SYSTEM

## Architecture

```
220V AC ─── IEC C14 (external) ─── Mean Well LRS-75-36 (external)
                                          │
                                      +36V DC → J1 screw terminal → PCB
                                          │
                                          ├── TVS1 (SMAJ40CA) + C1 + C2 (protection & decoupling)
                                          │
                              ┌───────────┴───────────┐
                              │                       │
                          U1: TPS54360            +36V net to Sheet 3
                          36V → 5V                 (charger TPS54360 input)
                              │
                          +5V rail
                              │
                          U2: AP2112K
                          5V → 3.3V
                              │
                          +3V3 rail → ESP32, DAC, INA228, TFT
```

**What this sheet does:** Takes the 36V DC from the Mean Well power supply, converts it to +5V (for the op-amp, fan, and TFT backlight) and +3V3 (for the ESP32, DAC, INA228, and TFT logic). Also provides the +36V bus to Sheet 3 for the charger.

## Key Datasheet

**TPS54360 datasheet: [SLVSBB4G](https://www.ti.com/lit/ds/symlink/tps54360.pdf)**
- See **Figure 25** (page 17): Typical Application circuit
- See **Section 9.2**: Detailed Design Procedure
- Use the datasheet component values — they are tested and proven.

## Components

### 36V Input Protection

| Ref | Component | LCSC | Notes |
|-----|-----------|------|-------|
| J1 | WJ128V-5.0-02P screw terminal | **C8269** | 2-pin, 5mm pitch. Wires from Mean Well. |
| TVS1 | SMAJ40CA-TR | **C132939** | 40V standoff bidirectional TVS. Protects against 36V bus transients. |
| C1 | 100uF/50V electrolytic SMD | **C3151829** | Bulk decoupling. D6.3×7.7mm package. Place near J1. |
| C2 | 100nF/50V ceramic 0603 | **C14663** | High-frequency bypass. Place very close to J1. |

### TPS54360 Buck: 36V → 5V (U1)

**Follow TPS54360 datasheet Figure 25 / Section 9.2 for all passive values.**

| Ref | Component | LCSC | Notes |
|-----|-----------|------|-------|
| U1 | TPS54360DDAR | **C44377** | 3.5-60V input, 3A, SOIC-8-EP. |
| D1 | B560C-13-F | **C85100** | **60V/5A** catch diode. Per datasheet recommendation. NOT SS34 (40V)! |
| L1 | Inductor | **per datasheet** | Value from datasheet Section 9.2.4. |
| C3 | 0.1uF ceramic | **C14663** | Bootstrap cap. Between BOOT pin and SW pin. |
| C4, C5 | Input caps ×2 | **per datasheet** | Place close to VIN pin. |
| C6, C7 | Output caps ×2 | **per datasheet** | Place close to +5V output. |
| R1 | UVLO upper resistor | **per datasheet** | From +36V to EN pin. Sets turn-on voltage. |
| R2 | UVLO lower resistor | **per datasheet** | From EN pin to GND. **Must be ~100kΩ range, NOT 100Ω!** |
| R3 | RT/CLK timing resistor | **per datasheet** | From RT/CLK pin to GND. Sets switching frequency. |
| R4 | FB divider top | **per datasheet** | From +5V output to FB_5V pin. |
| R5 | FB divider bottom | **per datasheet** | From FB_5V pin to GND. Together with R4 sets output voltage. |
| R6, C8, C9 | Compensation network | **per datasheet** | Section 9.2.7. Connected to COMP pin. **Don't skip this!** |

### AP2112K LDO: 5V → 3.3V (U2)

| Ref | Component | LCSC | Notes |
|-----|-----------|------|-------|
| U2 | AP2112K-3.3TRG1 | **C51118** | 600mA, low dropout, SOT-23-5. |
| C10 | 1uF ceramic 0603 | **C15849** | Input cap. Place close to VIN pin. |
| C11 | 1uF ceramic 0603 | **C15849** | Output cap. Place close to VOUT pin. |

## Wiring — Step by Step

### 36V Input

1. **J1 pin 1** (positive terminal) → connect to net **+36V**
2. **J1 pin 2** (negative terminal) → connect to **GND**
3. **TVS1** (SMAJ40CA): place between +36V and GND, cathode band toward +36V. This clamps any voltage spikes above ~44V.
4. **C1** (100uF electrolytic): place between +36V and GND, as close to J1 as possible. Observe polarity (+ to +36V).
5. **C2** (100nF ceramic): place between +36V and GND, right next to J1. This catches high-frequency noise that the electrolytic can't.

### TPS54360 System Buck (U1): 36V → 5V

**Follow the datasheet Figure 25 for the exact wiring. Below is a description of each pin:**

6. **VIN (pin 2)** ← connect to +36V bus. Place the two input caps (**C4**, **C5**) as close as physically possible to this pin and pin 7 (GND). Short, wide traces.
7. **BOOT (pin 1)** → connect through **C3** (0.1uF ceramic) to **SW (pin 8)**. This is the bootstrap capacitor that provides gate drive voltage for the high-side FET. Keep this trace short.
8. **SW (pin 8)** → this is the switching node. Two connections from this pin:
   - Through **L1** (inductor) to the net **+5V** (the output)
   - To **D1** (B560C) cathode. D1 anode goes to GND. This is the catch/freewheeling diode. Place D1 close to SW pin.
9. **GND (pin 7) and exposed pad (pin 9)** → connect to **GND**. The exposed pad is the main thermal path — ensure a good solder connection and connect it to the ground plane.
10. **EN (pin 3)** → connect to the UVLO resistor divider:
    - **R1** from **+36V** to EN pin
    - **R2** from EN pin to **GND**
    - This sets the minimum input voltage before the converter starts. With 523kΩ top and 84.5kΩ bottom (from your design), the converter enables at ~7.3V.
    - **Double-check that R2 is in the ~100kΩ range, not 100Ω. 100Ω would prevent the converter from ever turning on.**
11. **RT/CLK (pin 4)** → connect through **R3** to **GND**. This resistor sets the switching frequency. 162kΩ gives ~600kHz. No other connections to this pin.
12. **FB (pin 5)** → connect to the feedback resistor divider. Label this node **FB_5V**:
    - **R4** from **+5V output** to FB_5V
    - **R5** from FB_5V to **GND**
    - These set the output voltage: Vout = 0.8V × (1 + R4 / R5)
    - With 53.6kΩ / 10.2kΩ: Vout = 0.8 × 6.255 = **5.0V** ✓
13. **COMP (pin 6)** → connect to the compensation network:
    - **R6** from COMP pin, then **C8** to **GND** (series RC)
    - **C9** from COMP pin to FB_5V (adds a high-frequency pole)
    - Values from datasheet Section 9.2.7. **Do not leave this pin floating — the converter will oscillate.**
14. **Output capacitors** (**C6**, **C7**): place across **+5V** to **GND**, close to where L1 connects to the output. These smooth the output voltage.

### AP2112K LDO (U2): 5V → 3.3V

15. **VIN (pin 1)** ← connect to **+5V** rail. Place **C10** (1uF) between this pin and GND, as close as possible.
16. **GND (pin 2)** → connect to **GND**
17. **EN (pin 3)** ← connect to **+5V** (always enabled — the LDO turns on whenever +5V is present)
18. **NC (pin 4)** → leave unconnected (no connection)
19. **VOUT (pin 5)** → connect to net **+3V3**. Place **C11** (1uF) between this pin and GND, close to the pin. This is the 3.3V supply for the ESP32 and all logic ICs.

---

# SHEET 2: ESP32-S3 CONTROLLER

## Architecture

```
                              +3V3 (from Sheet 1)
                                  │
                          ┌───────┴───────┐
                          │  ESP32-S3     │
                          │  WROOM-1U     │
                          │               │
                          │  GPIO8/9 ─────┼──── I2C bus ──┬── MCP4728 DAC (on this sheet)
                          │               │               └── INA228 (on Sheet 4)
                          │               │
                          │  GPIO35/36/37 ┼──── SPI bus ──┬── SD card slot (on this sheet)
                          │               │               └── TFT display (via header, Sheet 5)
                          │               │
                          │  GPIO3/4/5/6 ─┼──── Inputs from rotary encoder + E-stop (Sheet 5)
                          │               │
                          │  GPIO1/2 ─────┼──── ADC: temperature sensor + 36V bus monitor
                          │               │
                          │  GPIO10 ──────┼──── CHARGE_PATH_EN (to Sheet 3)
                          │               │
                          │  GPIO7/11-16 ─┼──── Outputs: fan, TFT control, LED (to Sheet 5)
                          │               │
                          │  GPIO19/20 ───┼──── USB (to Sheet 5)
                          │               │
                          └───────────────┘
                                  │
                          U.FL antenna connector → pigtail → SMA on back panel
```

**What this sheet does:** The ESP32-S3 is the brain. It connects to the DAC (which controls both charger voltage and discharge current), the SD card (for data logging), and routes all the GPIO signals to the other sheets. The I2C bus goes to Sheet 4 (INA228). The SPI bus goes to Sheet 5 (TFT display) and the SD card. Various GPIOs go to Sheet 5 (encoder, buttons, fan, LED) and Sheet 3 (charger enable).

## Key Datasheets
- **ESP32-S3-WROOM-1U**: [Espressif datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf) — see Section 3 for pin descriptions
- **MCP4728**: [Microchip datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/22187E.pdf)

## Components

| Ref | Component | LCSC | Notes |
|-----|-----------|------|-------|
| **U3** | ESP32-S3-WROOM-1U-N16R8 | **C3013946** | U.FL antenna connector. 16MB flash, 8MB PSRAM. |
| **U4** | MCP4728-E/UN | **C108207** | 4-channel 12-bit I2C DAC. MSOP-10. Address 0x60. |
| J2 | TF-104 micro-SD slot | **C266612** | Push-push SMD. SPI interface. |
| SW1 | Tactile 6×6mm | **C720477** | Reset button (on PCB, not front panel) |
| SW2 | Tactile 6×6mm | **C720477** | Boot/flash button (on PCB) |
| RT1 | 10kΩ NTC thermistor 0805 | **C2892549** | Place near MOSFETs on Sheet 4 area of PCB |

### Passives

| Value | LCSC | Qty | Used for |
|-------|------|-----|----------|
| 10kΩ 0603 | **C25804** | 4 | EN pullup (R7), boot pullup (R8), NTC divider (R11), 36V divider bottom (R14) |
| 4.7kΩ 0603 | **C23162** | 2 | I2C pullups (R9, R10) — one on SDA, one on SCL |
| 100Ω 0603 | **C22775** | 2 | ADC series protection resistors (R12, R15) |
| 200kΩ 0603 | **C17540** | 1 | 36V sense divider top (R13) |
| 22uF 0805 | **C45783** | 1 | ESP32 bulk power decoupling (C12) |
| 0.1uF 0603 | **C14663** | 3 | IC bypass caps (C13, C15, C17) — ESP32, MCP4728, SD card |
| 10uF 0603 | **C19702** | 1 | MCP4728 bulk decoupling (C16) |
| 1uF 0603 | **C15849** | 1 | EN reset filter (C14) |
| 1nF 0603 | **C1588** | 2 | ADC input low-pass filters (C18, C19) |

## Wiring — Step by Step

### ESP32-S3 Power

1. **3V3 (pin 2)** ← connect to **+3V3** rail (from Sheet 1, U2 output)
2. **GND (pin 1) and exposed pad** → connect to **GND**. The exposed pad needs a solid GND connection.
3. Place **C12** (22uF) between +3V3 and GND, close to pin 2. This is bulk decoupling for the ESP32.
4. Place **C13** (0.1uF) between +3V3 and GND, as close to pin 2 as physically possible. This catches high-frequency noise.

### Reset Circuit

5. **EN (pin 3)** → connect to **R7** (10kΩ). Other end of R7 → **+3V3**. This pulls EN high by default (chip enabled).
6. **EN** → also connect to **C14** (1uF). Other end of C14 → **GND**. This filters noise on the EN pin and provides a slight power-on delay.
7. **EN** → also connect to one side of **SW1** (reset button). Other side of SW1 → **GND**. Pressing SW1 pulls EN low, resetting the ESP32.

### Boot Mode

8. **GPIO0 (pin 27)** → connect to **R8** (10kΩ). Other end of R8 → **+3V3**. Normally pulled high (normal boot).
9. **GPIO0** → also connect to one side of **SW2** (boot button). Other side of SW2 → **GND**. Hold SW2 while pressing SW1 (reset) to enter firmware download mode.

### I2C Bus

The I2C bus connects to two devices: MCP4728 (on this sheet) and INA228 (on Sheet 4).

10. **GPIO8** → label this net **I2C_SDA**. Connect **R9** (4.7kΩ) from I2C_SDA to **+3V3**. This is the SDA pullup resistor.
11. **GPIO9** → label this net **I2C_SCL**. Connect **R10** (4.7kΩ) from I2C_SCL to **+3V3**. This is the SCL pullup resistor.

### SPI Bus

The SPI bus is shared between the TFT display (via header to Sheet 5) and the SD card (J2 on this sheet). Each device has its own CS (chip select) pin.

12. **GPIO35** → label this net **SPI_MOSI** (Master Out, Slave In — data from ESP32 to devices)
13. **GPIO36** → label this net **SPI_SCLK** (SPI clock)
14. **GPIO37** → label this net **SPI_MISO** (Master In, Slave Out — data from devices to ESP32)

### USB

Native USB on the ESP32-S3. Directly connects to the USB-C connector on Sheet 5.

15. **GPIO19** → label this net **USB_DN** (USB data negative)
16. **GPIO20** → label this net **USB_DP** (USB data positive)

### GPIO Outputs to Other Sheets

These are simple point-to-point connections from ESP32 GPIO pins to net labels. The actual components (TFT, fan, LED, etc.) are on Sheet 5.

17. **GPIO7** → net **FAN_PWM** — PWM signal to control fan speed (Sheet 5)
18. **GPIO10** → net **CHARGE_PATH_EN** — enables/disables the charger P-FET switch (Sheet 3)
19. **GPIO11** → net **TFT_CS** — TFT display chip select (Sheet 5)
20. **GPIO12** → net **TFT_DC** — TFT data/command select (Sheet 5)
21. **GPIO13** → net **TFT_RST** — TFT reset (Sheet 5)
22. **GPIO14** → net **TFT_BL** — TFT backlight brightness via PWM (Sheet 5)
23. **GPIO15** → net **SD_CS** — SD card chip select (directly to J2 on this sheet)
24. **GPIO16** → net **LED_STATUS** — status LED on PCB or Sheet 5

### GPIO Inputs from Other Sheets

These signals come from the rotary encoder and emergency stop button on Sheet 5.

25. **GPIO3** → net **ENC_A** — rotary encoder channel A (Sheet 5)
26. **GPIO4** → net **ENC_B** — rotary encoder channel B (Sheet 5)
27. **GPIO5** → net **ENC_PUSH** — rotary encoder push button (Sheet 5)
28. **GPIO6** → net **ESTOP** — emergency stop button (Sheet 5)

### Temperature Sensing (Analog Input on GPIO1)

This is an NTC thermistor voltage divider. The NTC resistance changes with temperature, shifting the voltage at the divider midpoint.

29. Connect **+3V3** → **R11** (10kΩ fixed resistor) → net **TEMP_NODE**
30. Connect **TEMP_NODE** → **RT1** (10kΩ NTC thermistor) → **GND**
31. Connect **TEMP_NODE** → **R12** (100Ω series resistor) → one side of **C18** (1nF)
32. Other side of **C18** → **GND**
33. The junction between R10 and C17 connects to **GPIO1** (ADC1_CH0)

*R10 + C17 form a low-pass filter to remove noise before the ADC input. At 25°C, RT1 = 10kΩ and the voltage at TEMP_NODE = 3.3V × 10k/(10k+10k) = 1.65V. As temperature rises, RT1 resistance drops and voltage drops.*

### 36V Bus Voltage Monitoring (Analog Input on GPIO2)

This resistor divider scales the 36V bus voltage down to a safe level for the ESP32 ADC (max 3.3V).

34. Connect **+36V** → **R13** (200kΩ) → net **DC_SENSE**
35. Connect **DC_SENSE** → **R14** (10kΩ) → **GND**
36. Connect **DC_SENSE** → **R15** (100Ω series resistor) → one side of **C19** (1nF)
37. Other side of **C19** → **GND**
38. The junction between R15 and C19 connects to **GPIO2** (ADC1_CH1)

*Divider ratio: 10k / (200k + 10k) = 1/21. At 36V input, the ADC sees 36/21 = 1.71V. At 42V (max transient), the ADC sees 2.0V. Both safely below 3.3V. R15 + C19 are the same low-pass filter as the temp sensor.*

### MCP4728 DAC (U4)

The MCP4728 has 4 output channels. We use channel A for discharge current control and channel B for charger voltage control.

39. **VDD (pin 1)** ← connect to **+3V3**. Place **C16** (10uF) and **C15** (0.1uF) between VDD and GND, close to the pin.
40. **VSS (pin 4)** → connect to **GND**
41. **SDA (pin 9)** ← connect to net **I2C_SDA** (the pullup R9 is already on this net)
42. **SCL (pin 8)** ← connect to net **I2C_SCL** (the pullup R10 is already on this net)
43. **LDAC (pin 5)** → connect to **GND**. This makes the DAC output update immediately when new data is written via I2C. (If you connect to +3V3, outputs only update on a LDAC pulse — we don't want that.)
44. **RDY (pin 7)** → leave unconnected (NC). This is a ready/busy indicator we don't need.
45. **VOUTA (pin 6)** → label this net **DAC_A**. This goes to Sheet 4 where it sets the discharge current through the op-amp.
46. **VOUTB (pin 3)** → label this net **DAC_B**. This goes to Sheet 3 where it controls the charger output voltage via the FB injection resistor.
47. **VOUTC (pin 10)** → leave unconnected (NC). Spare channel for future use.
48. **VOUTD (pin 2)** → leave unconnected (NC). Spare channel for future use.

### SD Card Slot (J2)

The SD card communicates via SPI. It shares the SPI bus with the TFT display but has its own chip select.

49. **DAT0 / MISO** → connect to net **SPI_MISO**
50. **CMD / MOSI** → connect to net **SPI_MOSI**
51. **CLK** → connect to net **SPI_SCLK**
52. **CD / DAT3 / CS** → connect to net **SD_CS** (GPIO15)
53. **VDD** → connect to **+3V3**. Place **C17** (0.1uF) between VDD and GND, close to the slot.
54. **VSS** → connect to **GND**

*The SD card slot stays on the main PCB. To mount it on the front panel, use a micro-SD FPC extender cable — it plugs into J2 on one end, and the SD card slot on the other end mounts in the front panel.*

---

# SHEET 3: CHARGER CIRCUIT

## Architecture

```
+36V (from Sheet 1, J1)
    │
    ├── Input caps (close to U5 VIN)
    │
    U5: TPS54360 (charger buck converter)
    │
    │   FB pin ← R17 to output
    │           ← R18 to GND
    │           ← R19 ← DAC_B (from Sheet 2, MCP4728 channel B)
    │                      ESP32 adjusts DAC_B to control output voltage
    │
    SW pin → L2 (inductor) → CHARGER_OUT
    │                              │
    D2 (catch diode to GND)        │
                                   │
                              Q5: SI2319CDS (P-channel MOSFET switch)
                              Source ← CHARGER_OUT
                              Drain → POST_SHUNT (to Sheet 4)
                              Gate ← controlled by Q6 (BSS138) via CHARGE_PATH_EN (GPIO10)
                                     DZ1 (12V zener) clamps Vgs
                              │
                              Default: OFF (P-FET gate pulled to source by R20)
                              When CHARGE_PATH_EN = HIGH: Q6 pulls gate to GND → P-FET ON
```

**What this sheet does:** A second TPS54360 buck converter generates a variable output voltage (3-30V) controlled by the ESP32 via DAC channel B. A P-channel MOSFET switch isolates the charger output from the battery path when not charging. During charging, the ESP32 enables the P-FET and adjusts DAC_B in a closed loop to maintain constant current (CC) or constant voltage (CV).

## Key Datasheet

**TPS54360: [SLVSBB4G](https://www.ti.com/lit/ds/symlink/tps54360.pdf)**
- Same IC as Sheet 1, but configured for variable output (3-30V)
- **Use lower switching frequency (~300kHz)** — the wide output range needs margin for minimum on-time at low duty cycles
- Section 9.2 for design procedure. Adjust inductor and compensation for your output range.

## Components

| Ref | Component | LCSC | Notes |
|-----|-----------|------|-------|
| **U5** | TPS54360DDAR | **C44377** | Same IC as U1 on Sheet 1. |
| **D2** | B560C-13-F | **C85100** | 60V/5A catch diode. **Must be 60V rated!** |
| L2 | **47uH** inductor, ≥3A sat | **you select** | 47uH calculated per Section 9.2.4 for 36V→3-30V at 300kHz. Shielded, 12mm+ package. |
| **Q5** | SI2319CDS-T1-GE3 | **C146287** | **40V P-channel MOSFET.** Charge path switch. NOT AO3401 (30V)! |
| Q6 | BSS138 | **C52895** | N-FET for level shifting the CHARGE_PATH_EN signal to drive the P-FET gate. |
| **DZ1** | BZT52C12S | **C14643** | 12V zener diode, SOD-323. Clamps Q5 Vgs to max -12V. **Critical for protecting Q5!** |

### TPS54360 Passives

| Ref | Value | LCSC | Notes |
|-----|-------|------|-------|
| R16 | ~324kΩ 1% | **you select** | Sets ~300kHz switching frequency. From RT/CLK to GND. |
| R17 | 100kΩ | **C25803** | FB divider top: from CHARGER_OUT to FB_CHG. |
| R18 | 3.3kΩ | **C22978** | FB divider bottom: from FB_CHG to GND. Default output ~25V without DAC. |
| R19 | 47kΩ | **C25819** | DAC injection: from DAC_B (Sheet 2) to FB_CHG. This is how the ESP32 controls the output voltage. |
| R20 | 10kΩ | **C25804** | P-FET gate pullup: from CHARGER_OUT to Q5 gate. Keeps P-FET OFF by default. |
| R21 | 10kΩ | **C25804** | Q6 gate series resistor. From CHARGE_PATH_EN to Q6 gate. |
| C20 | 0.1uF | **C14663** | Bootstrap cap: BOOT to SW. |
| C21, C22 | Input caps ×2 | **per datasheet** | Place close to U5 VIN pin. Same approach as U1. |
| C23, C24 | 22uF 50V X7R 1210 ×2 | **you select** | Output caps. ≥50V rated for 30V output. |
| R22 | 18kΩ | **you select** | Compensation resistor. From COMP pin, in series with C25. |
| C25 | 2.2nF | **you select** | Compensation cap. In series with R22 to GND. |
| C26 | 47pF | **you select** | HF pole cap. From COMP to FB_CHG. |

## Wiring — Step by Step

### TPS54360 Charger Buck (U5)

The wiring is the same pattern as U1 on Sheet 1, with one key difference: the FB pin has a third connection (DAC injection).

1. **VIN (pin 2)** ← connect to **+36V**. Place **C21**, **C22** (input caps) between VIN and GND, as close as possible.
2. **BOOT (pin 1)** → **C20** (0.1uF) → **SW (pin 8)**
3. **SW (pin 8)** → through **L2** (inductor) → net **CHARGER_OUT**
4. **SW (pin 8)** → also to **D2** (B560C) cathode. D2 anode → **GND**. Place D2 close to SW.
5. **GND (pin 7, exposed pad pin 9)** → **GND**. Solid thermal connection.
6. **EN (pin 3)** → UVLO divider (same approach as U1). Or connect directly to +36V for always-on (simpler, converter starts as soon as Mean Well provides 36V).
7. **RT/CLK (pin 4)** → **R16** (~324kΩ) → **GND**. Sets ~300kHz switching frequency.
8. **COMP (pin 6)** → compensation network: **R22** (18kΩ) in series with **C25** (2.2nF) to **GND**. **C26** (47pF) from COMP to FB_CHG.
9. **FB (pin 5)** → label this node **FB_CHG**. This pin has **THREE connections**:
   - **R17** (100kΩ) connecting from **CHARGER_OUT** to FB_CHG
   - **R18** (3.3kΩ) connecting from FB_CHG to **GND**
   - **R19** (47kΩ) connecting from net **DAC_B** (from Sheet 2) to FB_CHG
10. Place **output capacitors** (**C23**, **C24** — 22uF 50V X7R each) between CHARGER_OUT and GND.

*How DAC voltage control works: The FB_CHG pin wants to see 0.8V. The divider R17/R18 sets a default output of ~25V. When the ESP32 writes a voltage to DAC_B, current flows through R19 into the FB node, shifting the operating point. The firmware doesn't need to calculate exact values — it reads the actual output voltage from the INA228 and adjusts DAC_B in a closed loop until the desired voltage is reached.*

### P-FET Charge Path Switch (Q5 + Q6 + DZ1)

This circuit isolates the charger output from the battery path. The P-FET defaults to OFF (safe). The ESP32 turns it ON via GPIO10 when charging.

11. **Q5 (SI2319CDS) Source pin** ← connect to **CHARGER_OUT** (the TPS54360 output)
12. **Q5 Drain pin** → connect to net **POST_SHUNT**. This net goes to Sheet 4, where it connects to the INA228 shunt and the MOSFET load.
13. **R20** (10kΩ): connect from **CHARGER_OUT** to **Q5 Gate**. This pulls the gate to the same voltage as the source, so Vgs = 0 and the P-FET is OFF by default.
14. **DZ1** (12V zener): connect cathode to **Q5 Source** (= CHARGER_OUT), anode to **Q5 Gate**. This clamps the gate-source voltage to a maximum of -12V, protecting Q5 when the gate is pulled low. Without this zener, Vgs could exceed the MOSFET's max rating at high charger output voltages.
15. **Q6** (BSS138 N-channel MOSFET):
    - **Gate** ← connect through **R21** (10kΩ) to net **CHARGE_PATH_EN** (GPIO10 from Sheet 2)
    - **Drain** → connect to **Q5 Gate**
    - **Source** → connect to **GND**
16. When CHARGE_PATH_EN is LOW: Q6 is off, R20 pulls Q5 gate to source, Vgs = 0, **Q5 is OFF** (charger output isolated from battery).
17. When CHARGE_PATH_EN is HIGH: Q6 turns on, pulls Q5 gate toward GND. Vgs becomes negative (clamped to -12V by DZ1). **Q5 turns ON**, connecting charger output to POST_SHUNT.

---

# SHEET 4: DISCHARGE LOAD + SENSING

## Architecture

```
BATT+ (banana jack, from Sheet 5 via XT30)
    │
    D3 (SS34 Schottky) ← reverse polarity protection
    │
    F2 (3A PTC fuse)
    │
    net BATT_FUSED
    │        │
    │     TVS2 (SMAJ36CA) to GND ← overvoltage protection
    │
    R_SHUNT (0.1Ω)
    │      │
    │   INA228 senses voltage across shunt (Kelvin connection!)
    │      │   Also measures battery voltage on VBUS pin
    │      │   Bidirectional: positive = discharge, negative = charge
    │
    net POST_SHUNT ←─── also connects to Sheet 3 (charger P-FET drain)
    │
    ├── MCP6002 op-amp IN- ← senses POST_SHUNT voltage (= I × 0.1Ω)
    │   MCP6002 IN+ ← DAC_A (discharge current setpoint from Sheet 2)
    │   MCP6002 OUT → through R35/R36/R37/R38 (10Ω each) → individual MOSFET gates
    │
    ├── Q1 drain ── Q1 source ── R_DEG1 (0.05Ω) ── GND
    ├── Q2 drain ── Q2 source ── R_DEG2 (0.05Ω) ── GND
    ├── Q3 drain ── Q3 source ── R_DEG3 (0.05Ω) ── GND
    └── Q4 drain ── Q4 source ── R_DEG4 (0.05Ω) ── GND
                                                      │
BATT- (banana jack) ─────────────────────────────── GND
```

**What this sheet does:** This is the heart of the tester. The INA228 measures the battery's voltage and current (bidirectionally — positive during discharge, negative during charge). The MCP6002 op-amp compares the DAC setpoint to the actual current through the shunt and drives the MOSFET gates to maintain constant current. The four parallel MOSFETs are the electronic load — they dissipate the battery's energy as heat, controlled precisely by the feedback loop.

## Key Datasheets
- **INA228**: [SBOS913](https://www.ti.com/lit/ds/symlink/ina228.pdf) — see Section 9.1 for typical application
- **MCP6002**: [DS21733](https://ww1.microchip.com/downloads/en/DeviceDoc/21733j.pdf)

## Components

| Ref | Component | LCSC | Notes |
|-----|-----------|------|-------|
| F2 | 3A PTC fuse, 1812 | **C883136** | Self-resetting fuse on battery input. |
| TVS2 | SMAJ36CA | **C87270** | **36V standoff.** NOT 28V! Protects against overvoltage on battery input. |
| D3 | SS34 | **C8678** | Reverse polarity Schottky. 40V/3A. In series with BATT+ path. If battery is connected backwards, D3 blocks current. |
| **U6** | INA228AIDGSR | **C2887910** | 20-bit bidirectional current/voltage/power monitor. VSSOP-10. I2C address 0x40. |
| **R_SHUNT** | 0.1Ω 1% 2W, 2512 | **C346817** | Current sense shunt. **Kelvin connection is critical for accuracy!** |
| **U7** | MCP6002T-I/SN | **C7377** | Dual rail-to-rail op-amp. **SOIC-8 package.** |
| Q1-Q4 | IRFP250N ×4 | **C20624228** | TO-247, 200V/30A, 214W. Through-hole, hand-solder after SMT. Individual clip-on heatsinks. Linear mode — individual gate resistors required! |
| R_DEG ×4 | 0.05Ω 1% 3W, 2512 | **C2903475** | Source degeneration resistors. One per MOSFET. Ensures equal current sharing. |

### Passives

| Ref | Value | LCSC | Purpose |
|-----|-------|------|---------|
| R35, R36, R37, R38 | 10Ω 0603 ×4 | **C22859** | Individual gate resistors, one per MOSFET. Prevents parasitic oscillation between paralleled linear-mode FETs. |
| R24 | 100Ω 0603 | **C22775** | DAC_A to op-amp IN+. Protects the DAC output and filters noise. |
| R25 | 10kΩ 0603 | **C25804** | **SAFETY: Gate pulldown to GND.** Ensures all MOSFETs are OFF when the op-amp is unpowered or the ESP32 is resetting. Without this resistor, the gates float and MOSFETs may turn on uncontrolled. |
| C27 | 0.1uF 0603 | **C14663** | INA228 power supply bypass. Place between VS and GND, close to INA228. |
| C28 | 0.1uF 0603 | **C14663** | MCP6002 power supply bypass. Place between VDD and GND, close to MCP6002. |
| C29 | 1nF 0603 | **C1588** | INA228 IN+ input filter. From IN+ pin to GND. |
| C30 | 1nF 0603 | **C1588** | INA228 IN- input filter. From IN- pin to GND. |
| C31 | 10nF 0603 | **C1624** | **Op-amp compensation capacitor. CRITICAL for loop stability.** Connects from op-amp OUT to IN-. Without this, the feedback loop will oscillate and MOSFETs will buzz or overheat. |
| D4 | 1N5819 | **C2474** | Flyback/freewheeling diode across the MOSFET load. Cathode to POST_SHUNT, anode to GND. |

## Wiring — Step by Step

### Battery Input Protection

1. Net **BATT+** (from J6 on Sheet 5) → connect to **D3** (SS34) **anode**
2. **D3 cathode** → connect to **F2** (3A PTC fuse) pin 1
3. **F2 pin 2** → label this net **BATT_FUSED**. This is the protected battery positive.
4. **TVS2** (SMAJ36CA): connect across **BATT_FUSED** to **GND**. Cathode band toward BATT_FUSED. This clamps any voltage spike above ~40V on the battery input.
5. Net **BATT-** (from J6 on Sheet 5) → connects to **GND**

### Current Sense Shunt

6. **BATT_FUSED** → connect to **R_SHUNT pin 1** (high side). Use a **wide trace** (≥3mm) for this connection — it carries up to 2A.
7. **R_SHUNT pin 2** (low side) → label this net **POST_SHUNT**. Also a **wide trace**.

### INA228 (U6) — Bidirectional Current/Voltage Monitor

**⚠️ KELVIN CONNECTION IS THE #1 ACCURACY REQUIREMENT FOR THIS DESIGN**

The shunt resistor R_SHUNT has **4 connections** — 2 for current and 2 for voltage sensing:
- **2 WIDE traces** (≥3mm): carry the actual load current between BATT_FUSED and POST_SHUNT. These are the power connections.
- **2 THIN traces**: sense the voltage drop across the shunt. These connect directly at the resistor pads (not on the current traces!) to the INA228 IN+ and IN- pins.
- **The sense traces must NOT share copper with the current traces.** If they do, resistive voltage drops in the trace will add errors to the measurement.

8. **VS (pin 1)** ← connect to **+3V3**. Place **C27** (0.1uF) between VS and GND, close to this pin.
9. **GND (pin 2)** → connect to **GND**
10. **VBUS (pin 3)** ← connect to **BATT_FUSED**. This pin measures the battery's absolute voltage (not the shunt voltage). The INA228 uses this to calculate power.
11. **IN- (pin 4)** ← connect via a **thin Kelvin sense trace** directly from R_SHUNT **pin 2 pad** (the POST_SHUNT side). Do NOT connect this to the POST_SHUNT net's main copper — connect it at the resistor pad itself.
12. **IN+ (pin 5)** ← connect via a **thin Kelvin sense trace** directly from R_SHUNT **pin 1 pad** (the BATT_FUSED side). Same rule — connect at the pad, not on the power trace.
13. **SCL (pin 6)** ← connect to net **I2C_SCL** (from Sheet 2)
14. **SDA (pin 7)** ← connect to net **I2C_SDA** (from Sheet 2)
15. **ALERT (pin 8)** → leave unconnected (NC). Optionally route to a spare ESP32 GPIO for hardware OVP/OCP interrupt in a future firmware version.
16. **A0 (pin 9)** → connect to **GND** (sets bit 0 of I2C address)
17. **A1 (pin 10)** → connect to **GND** (sets bit 1 of I2C address). With A0=GND and A1=GND, the I2C address is **0x40**.
18. Place **C29** (1nF) from **IN+** to **GND** (input filter).
19. Place **C30** (1nF) from **IN-** to **GND** (input filter).

### MCP6002 Op-Amp (U7) — Constant Current Discharge Control

The MCP6002 is a dual op-amp. We use op-amp A for the current control loop. Op-amp B is unused and must be wired as a unity follower to prevent oscillation.

20. **VDD (pin 8)** ← connect to **+5V** (from Sheet 1). Place **C28** (0.1uF) between VDD and GND, close to this pin. The op-amp runs from 5V so it can drive the MOSFET gates above the ~2V threshold.
21. **VSS (pin 4)** → connect to **GND**

**Op-amp A (pins 1, 2, 3) — Active: discharge current control loop:**

22. **IN+ (pin 3)** ← connect through **R24** (100Ω) to net **DAC_A** (from MCP4728 channel A on Sheet 2). The DAC output voltage sets the desired discharge current: I = V_DAC / 0.1Ω. For example, DAC outputs 0.1V → 1A discharge current.
23. **IN- (pin 2)** ← connect to net **POST_SHUNT**. This is the voltage at the low side of the shunt, which equals I_load × 0.1Ω. The op-amp compares this to the DAC setpoint.
24. **OUT (pin 1)** → connect to the op-amp output net. From this net, four individual gate resistors fan out: **R35** (10Ω) → Q1 gate, **R36** (10Ω) → Q2 gate, **R37** (10Ω) → Q3 gate, **R38** (10Ω) → Q4 gate. Individual resistors prevent parasitic oscillation between paralleled linear-mode MOSFETs.
25. **C31** (10nF): connect from **OUT (pin 1)** to **IN- (pin 2)**. This is the **compensation capacitor** — it stabilizes the feedback loop. **If you omit this capacitor, the loop will oscillate and the MOSFETs will buzz audibly and may overheat.**

**Op-amp B (pins 5, 6, 7) — Unused: must be wired as unity follower:**

26. **IN+ (pin 5)** → connect to **GND**
27. **IN- (pin 6)** → connect directly to **OUT (pin 7)**. This wires op-amp B as a unity gain buffer with no signal, preventing it from oscillating and injecting noise into the power supply.

### 4× IRFP250N MOSFETs (Q1-Q4)

These are through-hole TO-247 packages. They will be hand-soldered after JLCPCB does the SMT assembly. Operating in **linear mode** (not switching) — individual gate resistors are critical.

28. **Each gate** gets its own 10Ω resistor from the op-amp output: R35 → Q1 gate, R36 → Q2 gate, R37 → Q3 gate, R38 → Q4 gate.
29. **R25** (10kΩ): connect from the **gate bus** to **GND**. This is the safety pulldown — it ensures all gates are at 0V (MOSFETs OFF) when the circuit is unpowered. **Do not omit this resistor.**
30. **All 4 drains** → connect together to net **POST_SHUNT**. Use **wide traces** — this carries up to 2A total.
31. **Q1 source** → connect to **R_DEG1** (0.05Ω). Other end of R_DEG1 → **GND**.
32. **Q2 source** → connect to **R_DEG2** (0.05Ω). Other end of R_DEG2 → **GND**.
33. **Q3 source** → connect to **R_DEG3** (0.05Ω). Other end of R_DEG3 → **GND**.
34. **Q4 source** → connect to **R_DEG4** (0.05Ω). Other end of R_DEG4 → **GND**.

*The degeneration resistors ensure equal current sharing. Without them, one MOSFET could hog most of the current due to slight Vgs(th) differences, leading to thermal runaway.*

35. **Wide GND bus**: connect all four degeneration resistor GND ends together with a wide trace, running to the main GND plane and ultimately back to the BATT- banana jack.

### Flyback Protection

36. **D4** (1N5819): cathode → **POST_SHUNT**, anode → **GND**. This protects against inductive voltage spikes when the MOSFETs switch.

---

# SHEET 5: CONNECTORS & INTERFACE

## Architecture

```
                    FRONT PANEL (wired to PCB via connectors)
                    ┌─────────────────────────────────┐
                    │                                  │
                    │  ILI9341 TFT ──── J3 (8-pin JST-XH)
                    │                                  │
                    │  Rotary encoder ── J5 (5-pin JST-XH)
                    │                                  │
                    │  E-stop button ─── J8 (2-pin JST-XH)
                    │                                  │
                    │  Banana jacks ──── J6 (XT30)
                    │                                  │
                    │  SD card slot ──── FPC extender into J2 (Sheet 2)
                    │                                  │
                    └─────────────────────────────────┘

                    BACK PANEL
                    ┌─────────────────────────────────┐
                    │  IEC C14 power ─── (to Mean Well, not on PCB)
                    │  SMA antenna ───── (U.FL pigtail to ESP32)
                    │  USB-C ─────────── J4 (on PCB edge)
                    │  Fan ──────────── J7 (3-pin JST-XH)
                    └─────────────────────────────────┘

                    ON PCB
                    ┌─────────────────────────────────┐
                    │  Q7 (BSS138) ──── Fan PWM driver
                    │  LED1 ─────────── Status LED
                    │  Pullups + debounce caps for encoder/E-stop
                    └─────────────────────────────────┘
```

**What this sheet does:** All the connectors that interface the main PCB with the enclosure-mounted components. The front panel has the TFT display, rotary encoder, emergency stop button, banana jacks, and SD card slot — all connected to the PCB via JST-XH cables and the XT30 connector. The back panel has USB-C (directly on the PCB edge), the fan, and the WiFi antenna.

## Components

| Ref | Component | LCSC | Notes |
|-----|-----------|------|-------|
| **J3** | B8B-XH-A (JST-XH 8-pin) | **C157972** | TFT display cable |
| **J4** | USB-C 16-pin | **C2765186** | Firmware flashing + debug |
| **J5** | B5B-XH-A (JST-XH 5-pin) | **C157991** | Rotary encoder cable |
| **J6** | XT30PW-M | **C431092** | Battery connection. 30A rated, keyed, gold contacts. |
| **J7** | B3B-XH-A (JST-XH 3-pin) | **C144394** | Fan connector |
| **J8** | JST-XH 2-pin | **C131337** | Emergency stop button cable |
| Q7 | BSS138 | **C52895** | Fan PWM N-FET driver |
| LED1 | Green 0805 | **C72043** | Status LED |
| D5 | 1N5819 | **C2474** | Fan flyback diode |

### Passives

| Ref | Value | LCSC | Qty | Purpose |
|-----|-------|------|-----|---------|
| R26, R27 | 5.1kΩ 0603 | **C23186** | 2 | USB-C CC1/CC2 pulldowns (identify as USB 2.0 device) |
| R28 | 1MΩ 0603 | **C22935** | 1 | USB shield to GND (ESD drain path) |
| R29 | 1kΩ 0603 | **C22548** | 1 | Fan BSS138 gate resistor |
| R30 | 1kΩ 0603 | **C22548** | 1 | Status LED current limit resistor |
| R31 | 10kΩ 0603 | **C25804** | 1 | Encoder channel A pullup to +3V3 |
| R32 | 10kΩ 0603 | **C25804** | 1 | Encoder channel B pullup to +3V3 |
| R33 | 10kΩ 0603 | **C25804** | 1 | Encoder push button pullup to +3V3 |
| R34 | 10kΩ 0603 | **C25804** | 1 | Emergency stop pullup to +3V3 |
| C32 | 0.1uF 0603 | **C14663** | 1 | Encoder A debounce |
| C33 | 0.1uF 0603 | **C14663** | 1 | Encoder B debounce |
| C34 | 0.1uF 0603 | **C14663** | 1 | Encoder push debounce |
| C35 | 0.1uF 0603 | **C14663** | 1 | E-stop debounce |

## Panel-Mount Components (not on PCB — wired via cables)

| Component | Mounts on | Connects to PCB via |
|-----------|-----------|---------------------|
| **ILI9341 2.8" TFT** (no touch, SPI module) | Front panel cutout | 8-wire cable to J3 (JST-XH) |
| **EC11E15244B2 rotary encoder** (**C470754**) | Front panel, M7 hole + nut | 5-wire cable to J5 (JST-XH) |
| **Emergency stop button** (big, red, normally-closed) | Front panel, large hole | 2-wire cable to J8 (JST-XH) |
| **4mm banana jacks** (red + black) | Front panel, 2× holes | Heavy-gauge wire → XT30 female → J6 |
| **Micro-SD FPC extender cable** | Front panel (slot end) | Plugs into J2 on Sheet 2 (main PCB) |
| **40mm 5V fan** | Back panel, with grille | Wire directly to J7 (JST-XH) |
| **SMA WiFi antenna** + U.FL pigtail | Back panel, SMA hole + nut | U.FL pigtail snaps onto ESP32 module |

## Wiring — Step by Step

### TFT Display Header (J3) — 8 pins

The ILI9341 module connects via an 8-wire cable with JST-XH connectors. Match the pin order to your specific module's pinout — adjust if needed.

| J3 Pin | Signal | Net name | Goes to | Notes |
|--------|--------|----------|---------|-------|
| 1 | VCC | +3V3 | Power rail | Powers the TFT logic |
| 2 | GND | GND | Ground | |
| 3 | CS | TFT_CS | GPIO11 | Active low — selects the TFT on the SPI bus |
| 4 | RST | TFT_RST | GPIO13 | Resets the TFT controller |
| 5 | DC | TFT_DC | GPIO12 | Selects data vs command mode |
| 6 | MOSI | SPI_MOSI | GPIO35 | SPI data to display |
| 7 | SCLK | SPI_SCLK | GPIO36 | SPI clock |
| 8 | BL | TFT_BL | GPIO14 | Backlight control (PWM for brightness) |

1. Wire each J3 pin to the corresponding net label as shown above.
2. The SPI signals (MOSI, SCLK) are shared with the SD card on Sheet 2.
3. The TFT_BL pin can be connected directly to +3V3 if you don't need PWM brightness control.

### USB-C Connector (J4)

The USB-C connector provides firmware flashing and debug. It sits on the PCB edge, accessible from the back panel.

4. **VBUS (pins A4, B4 / pins 2, 11)** → net **+5V_USB**. This can optionally be used as an alternate 5V source (e.g., when the Mean Well is not connected). For now, leave it unconnected or add a Schottky diode to the +5V rail if you want USB power backup.
5. **CC1 pin** → **R26** (5.1kΩ) → **GND**. This pulldown identifies the device as a USB 2.0 device to the host.
6. **CC2 pin** → **R27** (5.1kΩ) → **GND**. Same as CC1.
7. **D+ (pins A6, B6)** → wire together → net **USB_DP** (GPIO20 on Sheet 2)
8. **D- (pins A7, B7)** → wire together → net **USB_DN** (GPIO19 on Sheet 2)
9. **GND pins (A1, B1, A12, B12)** → all to **GND**
10. **Shield/housing** → **R28** (1MΩ) → **GND**. The high-value resistor provides an ESD drain path without creating a ground loop.

### Rotary Encoder Header (J5) — 5 pins

The rotary encoder replaces traditional up/down/select buttons. Turn the knob to navigate menus and adjust values, push to select.

| J5 Pin | Signal | Net | GPIO | Components on PCB |
|--------|--------|-----|------|-------------------|
| 1 | Encoder A | ENC_A | GPIO3 | R31 (10kΩ) pullup to +3V3 + C32 (0.1uF) to GND |
| 2 | Encoder B | ENC_B | GPIO4 | R32 (10kΩ) pullup to +3V3 + C33 (0.1uF) to GND |
| 3 | Push button | ENC_PUSH | GPIO5 | R33 (10kΩ) pullup to +3V3 + C34 (0.1uF) to GND |
| 4 | +3V3 | +3V3 | — | Power for encoder (some encoders need a common pin voltage) |
| 5 | GND | GND | — | Common ground |

For each encoder signal (pins 1-3):
11. Connect the J5 pin to its net label (e.g., J5 pin 1 → ENC_A)
12. Connect a **10kΩ pullup resistor** from the net to **+3V3**. This ensures the signal is HIGH when the encoder contact is open.
13. Connect a **0.1uF debounce capacitor** from the net to **GND**. This filters mechanical bounce from the encoder contacts.
14. The net label connects to the corresponding ESP32 GPIO on Sheet 2.

*The EC11 encoder has 5 pins: A, Common (C), B for rotation, plus SW1, SW2 for the push button. Wire the rotation Common to GND. Wire SW2 to GND. Then A → J5 pin 1, B → J5 pin 2, SW1 → J5 pin 3.*

### Emergency Stop Header (J8) — 2 pins

A big red button on the front panel. When pressed, firmware immediately shuts down the charger and discharge load.

15. **J8 pin 1** → net **ESTOP**
16. **J8 pin 2** → **GND**
17. Connect **R34** (10kΩ) from **ESTOP** to **+3V3** (pullup)
18. Connect **C35** (0.1uF) from **ESTOP** to **GND** (debounce)
19. Net **ESTOP** connects to **GPIO6** on Sheet 2.

*Use a normally-closed (NC) push button. When not pressed, the button shorts ESTOP to GND → GPIO6 reads LOW (safe). When pressed, the circuit opens → R28 pulls ESTOP HIGH → GPIO6 reads HIGH → firmware triggers emergency shutdown. This is fail-safe: if the wire breaks, ESTOP goes HIGH (shutdown).*

### Battery Connection (J6 — XT30)

The XT30 connector provides a keyed, gold-plated, high-current connection for the battery under test.

20. **J6 pin 1** (positive, usually marked +) → net **BATT+** (goes to Sheet 4, battery input path)
21. **J6 pin 2** (negative) → **GND**

*On the front panel side: solder a female XT30 connector to heavy-gauge wires (~16 AWG). Connect the wires to the banana jacks. This creates the path: banana jack → wire → XT30 female → XT30 male (J6 on PCB) → Sheet 4 battery input.*

### Fan Control

The fan is a 40mm 5V DC fan mounted in the back panel. The BSS138 N-FET provides PWM speed control.

22. **Q7 (BSS138) Gate** ← connect through **R29** (1kΩ) to net **FAN_PWM** (GPIO7 from Sheet 2). The 1kΩ resistor limits gate current.
23. **Q7 Source** → connect to **GND**
24. **Q7 Drain** → connect to **J7 pin 2** (fan negative/PWM wire)
25. **J7 pin 1** ← connect to **+5V** (fan power — 5V fans draw up to 200mA)
26. **J7 pin 3** → connect to **GND** (fan ground reference)
27. **D5** (1N5819): connect **anode** to **J7 pin 2**, **cathode** to **+5V**. This is the flyback diode — it absorbs the voltage spike when the fan motor switches off, protecting Q7.

*When FAN_PWM is HIGH: Q7 turns on → J7 pin 2 is pulled to GND → fan has voltage across it → fan spins. When FAN_PWM is LOW: Q7 off → no current → fan stops. PWM modulation controls the speed.*

### Status LED

28. **LED1 anode** ← connect through **R30** (1kΩ) to net **LED_STATUS** (GPIO16 from Sheet 2). The 1kΩ resistor limits LED current to ~3mA at 3.3V, or ~2mA if driven from a GPIO (plenty visible for a green LED).
29. **LED1 cathode** → connect to **GND**

---

# GPIO SUMMARY (ESP32-S3)

| GPIO | Function | Dir | Sheet | Notes |
|------|----------|-----|-------|-------|
| 1 | TEMP_SENSE | ADC in | 2 | NTC thermistor voltage divider |
| 2 | DC_SENSE | ADC in | 2 | 36V bus monitoring (1:21 divider) |
| 3 | ENC_A | Digital in | 5 | Rotary encoder channel A |
| 4 | ENC_B | Digital in | 5 | Rotary encoder channel B |
| 5 | ENC_PUSH | Digital in | 5 | Rotary encoder push button |
| 6 | ESTOP | Digital in | 5 | Emergency stop (NC button, HIGH = stop) |
| 7 | FAN_PWM | PWM out | 5 | Fan speed control via BSS138 |
| 8 | I2C_SDA | Bidir | 2→4 | I2C data bus (INA228 + MCP4728) |
| 9 | I2C_SCL | Digital out | 2→4 | I2C clock |
| 10 | CHARGE_PATH_EN | Digital out | 3 | Charger P-FET enable (HIGH = charging) |
| 11 | TFT_CS | Digital out | 5 | TFT chip select (active low) |
| 12 | TFT_DC | Digital out | 5 | TFT data/command |
| 13 | TFT_RST | Digital out | 5 | TFT reset |
| 14 | TFT_BL | PWM out | 5 | TFT backlight brightness |
| 15 | SD_CS | Digital out | 2 | SD card chip select (active low) |
| 16 | LED_STATUS | Digital out | 5 | Status LED |
| 19 | USB_DN | Bidir | 5 | USB data negative |
| 20 | USB_DP | Bidir | 5 | USB data positive |
| 35 | SPI_MOSI | Digital out | 2→5 | SPI data to TFT + SD |
| 36 | SPI_SCLK | Digital out | 2→5 | SPI clock |
| 37 | SPI_MISO | Digital in | 2→5 | SPI data from TFT + SD |
| **21 used** | | | | **24 GPIOs still free** |

---

# GLOBAL NET LIST

| Net | From → To | Purpose |
|-----|-----------|---------|
| **+36V** | Sheet 1 (J1) → Sheet 3 (U5 VIN) | Mean Well 36V DC bus |
| **+5V** | Sheet 1 (U1 out) → Sheet 4 (U7 VDD), Sheet 5 (fan, TFT BL) | System 5V rail |
| **+3V3** | Sheet 1 (U2 out) → Sheet 2 (ESP32, DAC), Sheet 4 (INA228), Sheet 5 (TFT, encoder pullups) | Logic 3.3V rail |
| **GND** | All sheets | Common ground |
| **I2C_SDA** | Sheet 2 (GPIO8) → Sheet 4 (INA228 SDA) | I2C data bus. Pullup on Sheet 2. |
| **I2C_SCL** | Sheet 2 (GPIO9) → Sheet 4 (INA228 SCL) | I2C clock. Pullup on Sheet 2. |
| **SPI_MOSI** | Sheet 2 (GPIO35) → Sheet 5 (J3 TFT), Sheet 2 (J2 SD) | SPI data out |
| **SPI_SCLK** | Sheet 2 (GPIO36) → Sheet 5 (J3 TFT), Sheet 2 (J2 SD) | SPI clock |
| **SPI_MISO** | Sheet 2 (GPIO37) ← Sheet 2 (J2 SD) | SPI data in (SD card only, TFT is write-only) |
| **DAC_A** | Sheet 2 (MCP4728 VOUTA) → Sheet 4 (op-amp IN+ via R24) | Discharge current setpoint |
| **DAC_B** | Sheet 2 (MCP4728 VOUTB) → Sheet 3 (TPS54360 FB_CHG via R19) | Charger voltage control |
| **POST_SHUNT** | Sheet 4 (R_SHUNT low side) ↔ Sheet 3 (Q5 drain) | Junction: MOSFET drains + charger output |
| **CHARGE_PATH_EN** | Sheet 2 (GPIO10) → Sheet 3 (Q6 gate via R21) | Charger P-FET enable |
| **BATT+** | Sheet 5 (J6 pin 1) → Sheet 4 (D3 anode) | Battery positive from banana jacks |
| **ENC_A** | Sheet 5 (J5 pin 1) → Sheet 2 (GPIO3) | Rotary encoder channel A |
| **ENC_B** | Sheet 5 (J5 pin 2) → Sheet 2 (GPIO4) | Rotary encoder channel B |
| **ENC_PUSH** | Sheet 5 (J5 pin 3) → Sheet 2 (GPIO5) | Encoder push button |
| **ESTOP** | Sheet 5 (J8 pin 1) → Sheet 2 (GPIO6) | Emergency stop |
| **FAN_PWM** | Sheet 2 (GPIO7) → Sheet 5 (Q7 gate via R29) | Fan speed PWM |
| **LED_STATUS** | Sheet 2 (GPIO16) → Sheet 5 (LED1 via R30) | Status indicator |
| **TFT_CS** | Sheet 2 (GPIO11) → Sheet 5 (J3 pin 3) | Display chip select |
| **TFT_DC** | Sheet 2 (GPIO12) → Sheet 5 (J3 pin 5) | Display data/command |
| **TFT_RST** | Sheet 2 (GPIO13) → Sheet 5 (J3 pin 4) | Display reset |
| **TFT_BL** | Sheet 2 (GPIO14) → Sheet 5 (J3 pin 8) | Display backlight PWM |
| **SD_CS** | Sheet 2 (GPIO15) → Sheet 2 (J2 CS) | SD card chip select |
| **USB_DP** | Sheet 2 (GPIO20) → Sheet 5 (J4 D+) | USB data positive |
| **USB_DN** | Sheet 2 (GPIO19) → Sheet 5 (J4 D-) | USB data negative |

---

# VERIFICATION CHECKLIST

## I2C Devices
| Device | Address | Sheet | Purpose |
|--------|---------|-------|---------|
| INA228 | 0x40 | 4 | Current/voltage/power measurement |
| MCP4728 | 0x60 | 2 | 4-channel DAC for load + charger control |

## SPI Devices (shared MOSI/MISO/SCLK, separate CS)
| Device | CS Pin | Sheet | Purpose |
|--------|--------|-------|---------|
| ILI9341 TFT | GPIO11 | 5 | Display |
| Micro-SD | GPIO15 | 2 | Data logging |

## Power-On Test Sequence

1. **36V bus**: Connect Mean Well to J1. Measure +36V at the bus. TVS1 should not be hot.
2. **5V rail**: Measure at U1 output. Should be 5.0V ±5%.
3. **3.3V rail**: Measure at U2 output. Should be 3.3V ±3%.
4. **I2C scan**: Flash a basic I2C scanner sketch. Should find 0x40 (INA228) and 0x60 (MCP4728).
5. **TFT display**: Connect TFT module to J3. Run a TFT_eSPI test sketch. Should show colors.
6. **Rotary encoder**: Connect encoder to J5. Rotate and verify GPIO3/4 toggle. Press and verify GPIO5.
7. **E-stop**: Connect button to J8. Verify GPIO6 goes HIGH when pressed.
8. **SD card**: Insert card via FPC extender into J2. Run SD test sketch. Should list files.
9. **Low-power discharge**: Set DAC_A to ~0.05V (via I2C to MCP4728). Connect 12V bench supply to banana jacks. Verify ~0.5A flows through load. INA228 should read positive current.
10. **Low-power charge**: Assert CHARGE_PATH_EN (GPIO10 HIGH). Adjust DAC_B. Verify INA228 reads negative current (current flowing into battery).
11. **Fan**: Set GPIO7 HIGH. Fan should spin. Try PWM at 50% duty. Fan should spin slower.
