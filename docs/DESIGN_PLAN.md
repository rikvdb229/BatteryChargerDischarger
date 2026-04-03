# BatteryTester V4: Bench Battery Charger, Discharger & Tester

## Context

Designing a self-contained **bench instrument** for battery charging, discharging, and cycle testing. Plugs into 220V mains via standard IEC power cable. No external adapters, no internal battery — a proper tool like a SkyRC or iCharger, but with WiFi, web UI, data logging, and open firmware. Target cost: $50-70 per unit.

**Capabilities:**
- Test batteries from 3.0V (single cell) to 24V (lead-acid)
- Charge at adjustable CC/CV, up to 2A
- Discharge at adjustable constant current, up to 2A (50W max)
- Cycle testing: charge → rest → discharge → rest → repeat
- Multi-chemistry presets: LiFePO4, Li-ion, Lead-acid, NiMH, Custom
- WiFi AP with web interface for configuration, monitoring, data export
- 2.8" TFT display + 3 physical buttons for local control
- SD card logging for multi-day tests

---

## 1. Power Architecture

### Mean Well provides everything

An internal **Mean Well LRS-75-36** (36V / 2.1A / 75W, ~$12) module converts 220V AC to 36V DC. This is the single power source for the entire device.

**Why 36V?** The charger is a buck converter — it can only step DOWN. To charge a 24V lead-acid battery, we need ~29.4V output (12 cells × 2.45V). With a buck, the input must be higher than the output. 36V gives enough headroom.

| Test battery | Charge voltage needed | 36V input headroom |
|---|---|---|
| Single Li-ion (4.2V) | 4.2V | 31.8V margin |
| 4S LiFePO4 (14.6V) | 14.6V | 21.4V margin |
| 6S Li-ion (25.2V) | 25.2V | 10.8V margin |
| 12V Lead-acid (14.4V) | 14.4V | 21.6V margin |
| 24V Lead-acid (29.4V) | 29.4V | 6.6V margin — OK for TPS54360 |

### No internal battery. No source charging. No boost converter.

The Mean Well is always on when the device is plugged in. During discharge tests, the MOSFETs dissipate the test battery's energy — the system itself runs from the Mean Well. This eliminates:
- 18650 / LiPo cell and holder
- TP4056 charger IC
- TPS63020 buck-boost
- AP63203 source charging tap
- Schottky OR power selection logic
- Boost converter for battery → 5V

**The power section becomes dead simple:**

```
220V AC ─── IEC C14 inlet ─── Mean Well LRS-75-36 ─── 36V DC bus
                                                          │
                                            ┌─────────────┼─────────────┐
                                            │             │             │
                                        AP63203       TPS54360      (reserve)
                                       36V → 5V      36V → variable
                                     (system power)  (charger output)
                                            │             │
                                        AP2112K       P-FET switch
                                       5V → 3.3V         │
                                            │        POST_SHUNT
                                        ESP32, TFT,       │
                                        sensors      to test battery
```

### Power budget

| Consumer | From | Power |
|----------|------|-------|
| Charger (2A @ 29V max) | 36V bus → TPS54360 | 58W max |
| System (ESP32 + TFT + fan + sensors) | 36V bus → AP63203 → 5V | ~2W |
| **Total from Mean Well** | | **~60W** |
| **Mean Well capacity** | | **75W** — comfortable |

---

## 2. Current Path

```
36V bus ── TPS54360 ── P-FET switch ──┐
            (charger buck)             │
            DAC channel B         POST_SHUNT ──── 4x MOSFET load ── GND
            controls output            │
                                       │
BATT+ (banana) ──── Shunt (0.1R) ─────┘
                         │
                      INA228 (bidirectional, ±85V, 20-bit)
                         │
BATT- (banana) ──── GND ─┘
```

- **Charge**: TPS54360 → P-FET → POST_SHUNT → shunt → BATT+. INA228 reads **negative** current.
- **Discharge**: BATT+ → shunt → POST_SHUNT → MOSFETs → GND. INA228 reads **positive** current.
- **Never both active simultaneously** — state machine enforces this.
- P-FET isolates charger output during discharge (gate driven by GPIO).
- 10k gate pulldown on MOSFETs keeps them firmly OFF during charge.

---

## 3. Enclosure: Standing Bench Instrument

```
FRONT:                              SIDE (cross-section):

┌────────────────────────┐          ┌─────────────────────────┐
│                        │          │  TFT + buttons          │ ← front panel
│  ┌──────────────────┐  │          │  banana jacks           │   (3D printed)
│  │                  │  │          │       │wires│           │
│  │   2.8" TFT      │  │          ├───────┼─────┼───────────┤
│  │   ILI9341        │  │          │       │     │           │
│  │   (no touch)     │  │          │  ════ MAIN PCB ════════ │ ← horizontal
│  │                  │  │          │  ESP32  TPS54360  INA228│
│  └──────────────────┘  │          │  MCP4728  AP63203  SD  │
│                        │          │                         │
│  [▲ UP] [● SEL] [▼ DN] │          │  Q1  Q2  Q3  Q4        │ ← heatsinks face up
│                        │          │  HS  HS  HS  HS        │
│  ○ BATT+    ○ BATT-   │          │                         │
│                        │          │  ┌──────────────┐      │
└────────────────────────┘          │  │  Mean Well    │      │ ← screwed to floor
                                    │  │  LRS-75-36   │      │   or side wall
BACK:                               │  └──────────────┘      │
                                    │                         │
┌────────────────────────┐          │       ○○○ FAN ○○○      │ ← back panel
│                        │          └─────────────────────────┘
│  ┌────────┐   [SMA]    │
│  │IEC C14 │    WiFi    │  ← power cable + external antenna
│  │inlet   │  antenna   │
│  └────────┘            │
│                        │
│  ┌──────────┐ [USB-C]  │
│  │ FAN      │          │  ← fan grille + USB (firmware flash)
│  │ grille   │          │
│  └──────────┘          │
│                        │
└────────────────────────┘
```

**Front panel components** (wired to main PCB, NOT a separate PCB):
- 2.8" TFT module — mounted in cutout, held by bezel/clips
- 3× Omron B3F tactile buttons — pressed into panel holes, wired to main PCB
- 2× 4mm banana jacks (red + black) — panel-mount, heavy-gauge wire to main PCB

**Inside:**
- Mean Well module screwed to enclosure floor or side wall
- Main PCB on standoffs, horizontal, above the Mean Well
- MOSFETs on top of PCB with clip-on heatsinks
- 40mm fan in back wall, pulling air across heatsinks and out

**Approximate enclosure size:** ~130×100×80mm (W×D×H). Fits comfortably on a desk.

---

## 4. Electronic Load: 4× MOSFET (unchanged)

```
            DAC ch A
              │
          ┌───┴───┐
          │MCP6002 │
          │ op-amp │
          └───┬───┘
              │ gate drive
     ┌────────┼────────┬────────┐
     │        │        │        │
  ┌──┴──┐ ┌──┴──┐ ┌──┴──┐ ┌──┴──┐
  │ Q1  │ │ Q2  │ │ Q3  │ │ Q4  │   IRFP150N × 4
  └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘
     │       │       │       │
  [0.05Ω] [0.05Ω] [0.05Ω] [0.05Ω]  source degeneration
     │       │       │       │
     └───────┴───────┴───────┘
              GND
```

- 50W max (24V @ 2A)
- 12.5W per MOSFET with clip-on heatsinks + fan = ~111°C junction temp (safe)
- MCP4725 DAC channel A sets current via MCP6002 op-amp feedback loop

---

## 5. Charger: TPS54360 Buck with DAC Control

- **TPS54360DDAR**: 3.5-60V input, 3.5A output, ~$1.50 on LCSC
- Input: 36V from Mean Well
- Output: adjustable 3-30V via MCP4728 DAC channel B injecting into FB pin
- P-FET high-side switch (AO3401) isolates output when not charging
- CC/CV implemented in firmware (10Hz control loop)

**CC/CV firmware loop:**
```
every 100ms:
  v = INA228.readVoltage()
  i = -INA228.readCurrent()    // negative = charging

  if v < targetVoltage:        // CC mode
    adjust DAC_B to maintain targetCurrent

  if v >= targetVoltage:       // CV mode
    hold DAC_B steady, current drops

  if i < terminationCurrent:   // done
    disable P-FET, transition to REST
```

---

## 6. Display + Controls

### 2.8" ILI9341 TFT (no touch)
- 240×320 pixels, 65K colors, SPI interface
- Purchased as pre-assembled module ($3-4)
- Mounted in front panel cutout, 6-pin cable to main PCB

### 3× Omron B3F tactile buttons
- UP, DOWN, SELECT
- Real tactile click feedback
- Panel-mount in front panel, wired to main PCB GPIOs
- Long-press SELECT = emergency stop

### Screen layout (landscape, 320×240)

```
┌──────────────────────────────────────────┐
│ BattCycler v4.0         WiFi ● 2 clients │  Status bar
├──────────────────────────────────────────┤
│  12.45V     1.002A     CHARGING   CC     │  Live readings
│  ████████████████░░░░  72%               │  Progress
├──────────────────────────────────────────┤
│  Cycle 2/5     LiFePO4 4S               │  Cycle info
│  Charged: 1.234 Ah    Discharged: —      │
│  Time: 1:23:45        Temp: 32°C         │
├──────────────────────────────────────────┤
│  ▲ Current: 1.0A    ● Start/Stop        │  Button hints
└──────────────────────────────────────────┘
```

### Web UI (WiFi AP)
- Full configuration: chemistry, cell count, charge/discharge current, cutoff voltages, cycle count, rest times
- Live monitoring with graphs
- Data export (CSV from SD card)
- The "nice interface" for detailed setup. Buttons for daily operation.

---

## 7. Component List

### Power Section
| Component | Package | Cost | Notes |
|-----------|---------|------|-------|
| Mean Well LRS-75-36 | Module (~80×52×29mm) | $12 | 220V AC → 36V/2.1A/75W. Internal, screwed to enclosure. |
| IEC C14 inlet + fuse holder | Panel mount | $1 | Standard PC power cable socket |
| AP63203WU | TSOT-26 | $0.45 | 36V → 5V system power |
| AP2112K-3.3 | SOT-23-5 | $0.08 | 5V → 3.3V for ESP32/sensors |
| TPS54360DDAR | SOP-8 | $1.50 | Charger buck, 36V → variable |
| AO3401 P-MOSFET | SOT-23 | $0.05 | Charge path isolation switch |

### Measurement & Control
| Component | Package | Cost | Notes |
|-----------|---------|------|-------|
| ESP32-S3-WROOM-1U-N16R8 | Module | $3.70 | **C3013946** — confirmed JLCPCB stock. 16MB flash, 8MB PSRAM, U.FL antenna, native USB. |
| INA228AIDGSR | MSOP-10 | $1.80 | 20-bit bidirectional power monitor |
| MCP4728 | MSOP-10 | $0.80 | 4-channel 12-bit DAC (ch A = load, ch B = charger) |
| MCP6002 | MSOP-8 | $0.25 | Rail-to-rail op-amp for load current control |
| 0.1Ω 1% 2W shunt | 2512 | $0.15 | Kelvin connection |
| 4× IRFP150N | TO-247 (THT) | $2.00 | Load MOSFETs, clip-on heatsinks |
| 4× 0.05Ω 1% 1W | 2512 | $0.40 | Source degeneration |

### UI & Storage
| Component | Package | Cost | Notes |
|-----------|---------|------|-------|
| ILI9341 2.8" TFT module (no touch) | Module | $3.50 | SPI, 240×320, front-panel mount |
| Micro-SD card slot | SMD | $0.30 | SPI, JLCPCB places it |
| 3× Omron B3F-1000 | 12mm THT | $0.60 | Tactile buttons, panel mount |
| BSS138 | SOT-23 | $0.02 | Fan PWM driver |
| JST-XH 3P | THT | $0.08 | Fan connector |
| 10kΩ NTC | 0805 | $0.05 | Temp sense near MOSFETs |

### Protection
| Component | Package | Cost | Notes |
|-----------|---------|------|-------|
| SMAJ33CA TVS | SMA | $0.12 | 36V bus protection |
| SMAJ28CA TVS | SMA | $0.12 | Battery input protection |
| PTC fuse 3A | 1812 | $0.10 | Battery input |
| SS34 Schottky | SMA | $0.05 | Reverse polarity on battery input |
| 10kΩ gate pulldown | 0603 | $0.01 | MOSFET safety |

### Connectors

**On the PCB (JLCPCB can place JST-XH headers):**
| Component | Type | Cost | Purpose |
|-----------|------|------|---------|
| J1 — Screw terminal 5.08mm 2-pin | THT | $0.10 | 36V input from Mean Well (permanent) |
| J3 — JST-XH 8-pin header | THT | $0.12 | TFT display cable |
| J5 — JST-XH 5-pin header | THT | $0.08 | Buttons cable (3 signals + 3V3 + GND) |
| J6 — XT30PW-M right-angle | THT | $0.30 | Battery path (2A, keyed, gold) |
| J7 — JST-XH 3-pin header | THT | $0.08 | Fan (5V + PWM + GND) |
| J4 — USB-C 16-pin | SMD | $0.35 | Firmware flash / debug |

**Panel-mount (wired, not on PCB):**
| Component | Cost | Notes |
|-----------|------|-------|
| 2× 4mm banana jacks (red/black) | $0.80 | Front panel → XT30 female → J6 on PCB |
| 3× Omron B3F buttons | $0.60 | Front panel → JST-XH cable → J5 on PCB |
| IEC C14 inlet with fuse | $1.00 | Back panel → screw terminal J1 on PCB |
| SMA panel-mount antenna + U.FL pigtail | $1.50 | Back panel → U.FL on ESP32 module |

**Connector philosophy: JST-XH everywhere for signals, XT30 for power, screw terminals for permanent wiring.**

### Approximate BOM Total
| Category | Cost |
|----------|------|
| PCB fabrication (5 pcs) | $3-5 |
| SMT assembly | $15-20 |
| Extended parts fee | $9 |
| Mean Well LRS-75-36 | $12 |
| ILI9341 TFT module | $3.50 |
| 4× IRFP150N + heatsinks | $3.20 |
| Buttons + connectors + IEC inlet | $3.50 |
| 40mm fan | $1.00 |
| 3D printed enclosure | $2-5 |
| **Total per unit** | **$52-63** |

---

## 8. PCB Layout

### Board: ~95mm × 75mm, 2-layer, 1oz copper
### All components on top. Bottom = ground plane.

```
TOP VIEW:
┌───────────────────────────────────────────────────────────────┐
│                                                                │
│  [USB-C]  [AP63203 36→5V]  [AP2112K 5→3.3V]                  │  SYSTEM POWER
│                                                                │
│  [ESP32-S3-WROOM]          [TPS54360 + L2]  [P-FET]          │  MCU + CHARGER
│                             (charger buck)                     │
│  [MCP4728]  [MCP6002]     [SD card slot]                      │  CONTROL + STORAGE
│                                                                │
│  [TFT connector]  [Button connector]   [INA228] [SHUNT]      │  INTERFACE + SENSE
│  (6-pin header)   (5-pin header)        Kelvin traces         │
│                                                                │
│  [36V in]  │Q1│ │Q2│ │Q3│ │Q4│  [Fan JST]  [BATT± header]   │  LOAD + CONNECTORS
│  (from MW)  4× IRFP150N, heatsinks      (to front banana)    │
└───────────────────────────────────────────────────────────────┘

BOTTOM: Pure ground plane. No components.
```

The main PCB has **no banana jacks, no buttons, no display** on it — just pin headers for wiring to the front-panel-mounted components. This keeps the PCB clean and purely electronic.

---

## 9. GPIO Allocation (ESP32-S3)

| Function | GPIO | Notes |
|----------|------|-------|
| I2C SDA | 8 | INA228, MCP4728 |
| I2C SCL | 9 | |
| BTN_UP | 3 | Wired from front panel |
| BTN_DOWN | 4 | |
| BTN_SELECT | 5 | Long-press = emergency stop |
| LED_STATUS | 6 | On main PCB |
| FAN_PWM | 7 | BSS138 driver |
| CHARGE_PATH_EN | 10 | P-FET gate for charger output |
| TFT_CS | 11 | SPI |
| TFT_DC | 12 | |
| TFT_RST | 13 | |
| TFT_BL | 14 | PWM backlight |
| SD_CS | 15 | Micro-SD chip select |
| USB_DN | 19 | Native USB |
| USB_DP | 20 | |
| TEMP_SENSE | 1 | ADC, NTC near MOSFETs |
| DC_SENSE | 2 | ADC, 36V bus voltage divider |
| TFT_MOSI | 35 | SPI (shared: TFT + SD) |
| TFT_SCLK | 36 | |
| TFT_MISO | 37 | |
| **Total** | **20** | **of 45 available** |

Simpler than before — no battery sense, no source charger enable, no touch controller.

---

## 10. Firmware Architecture

### State Machine

```
IDLE ──> CHARGING ──> CHARGE_REST ──> DISCHARGING ──> DISCHARGE_REST ──┐
                                                                        │
  ┌─────────────────── (cycle < total) ────────────────────────────────┘
  └──> COMPLETE
```

### FreeRTOS Tasks

| Task | Core | Rate | Purpose |
|------|------|------|---------|
| Control loop | 1 | 10 Hz | Sensors, state machine, DAC outputs, safety |
| Display + logging | 1 | 2 Hz | TFT rendering, SD writes, recovery |
| WiFi + web | 0 | — | Web server, DNS, API |

### Key Firmware Changes from Existing Code

| Change | Effort | Detail |
|--------|--------|--------|
| State machine | Medium | Replace boolean flags with CyclePhase enum |
| FreeRTOS tasks | Medium | Split loop() into control + display tasks |
| Signed current | Low | Remove fabs() in sensor reads, preserve sign |
| ChargeController | Medium | New class mirroring LoadController, drives DAC ch B |
| TFT display | Medium | TFT_eSPI library, screen layout rendering |
| Button input | Low | 3 GPIOs, debounce, menu navigation |
| SD card logging | Low | Standard SD library, log per cycle |
| Chemistry presets | Low | Struct with per-chemistry V/I limits |
| Web UI cycling | Medium | New endpoints + cycle config page |

---

## 11. Safety

| Layer | Protection |
|-------|-----------|
| **Mains** | Mean Well is fully isolated, CE certified. IEC inlet has integrated fuse. Our PCB never touches mains. |
| **36V bus** | SMAJ33CA TVS clamps spikes. PTC fuse on bus (optional). |
| **Battery input** | SMAJ28CA TVS (28V standoff), SS34 reverse polarity diode, 3A PTC fuse |
| **Charge** | P-FET isolates charger when not active. Firmware OVP: max voltage per chemistry + 0.5V margin. Charge timeout (12h). |
| **Discharge** | 10k gate pulldown keeps MOSFETs off when unpowered. Firmware OCP at 2.5A. |
| **Thermal** | NTC near MOSFETs. Fan ramps at 65°C. Load cut at 80°C. |
| **Firmware** | State machine guards (can't charge without 36V bus detected). Watchdog timer. Emergency stop via button. |

---

## 12. Implementation Sequence

| Step | What |
|------|------|
| 1 | **V4 schematic** in EasyEDA: power (Mean Well input, AP63203, TPS54360), MCU (ESP32-S3, MCP4728), load (4× MOSFET, INA228), connectors (TFT, buttons, banana, SD, fan) |
| 2 | **LCSC stock check** for TPS54360, MCP4728, INA228, ESP32-S3-WROOM |
| 3 | **PCB layout** ~95×75mm, thermal zoning, Kelvin shunt |
| 4 | **Order PCB** from JLCPCB (SMT assembly). Hand-solder: MOSFETs, connectors, headers |
| 5 | **Bring-up**: 36V bus → 5V → 3.3V → I2C scan → TFT → INA228 → low-power discharge → low-power charge |
| 6 | **Firmware**: state machine, TFT rendering, charge control, button input, SD logging |
| 7 | **Web UI**: cycle config, live status, data export |
| 8 | **Enclosure**: 3D print standing box, mount Mean Well, TFT, buttons, banana jacks, fan |
| 9 | **Full test**: charge → rest → discharge → rest → repeat on a real LiFePO4 pack |

---

## 13. All Decisions

| Decision | Choice |
|----------|--------|
| Power input | **220V AC via IEC C14 inlet → Mean Well LRS-75-36 (36V/75W)** |
| Internal battery | **None** — bench instrument, always mains powered |
| Charger | **On-board TPS54360 buck**, DAC-controlled, CC/CV in firmware |
| Discharge load | **4× IRFP150N TO-247**, clip-on heatsinks, 50W max |
| Display | **2.8" ILI9341 TFT (no touch)**, SPI, front-panel mounted |
| Buttons | **3× Omron B3F** tactile, front-panel mounted, wired to main PCB |
| Battery connection | **4mm banana jacks**, front panel |
| SD card | **Yes**, micro-SD on SPI bus |
| PCB count | **One main PCB** (~95×75mm). Display + buttons + banana jacks are panel-mounted and wired. |
| Enclosure | **3D printed standing box** (~130×100×80mm). Mean Well inside, fan in back. |
| MCU | **ESP32-S3-WROOM-1U-N8R2** (U.FL antenna connector variant) |
| WiFi antenna | **External SMA antenna** on back panel via U.FL pigtail. Avoids EMI from TPS54360 + Mean Well switching noise. |
| Measurement | **INA228** bidirectional, 20-bit |
