# BatteryChargerDischarger

A bench battery charger, discharger, and cycle tester. Self-contained instrument powered from 220V mains via internal Mean Well PSU.

## Features

- **Charge**: CC/CV charging at adjustable voltage (3-30V) and current (up to 2A)
- **Discharge**: Constant current discharge up to 2A (50W max electronic load)
- **Cycle test**: Charge → rest → discharge → rest → repeat (configurable)
- **Multi-chemistry**: LiFePO4, Li-ion, Lead-acid, NiMH, custom presets
- **WiFi**: Web interface for configuration, live monitoring, data export
- **Display**: 2.8" TFT with rotary encoder for local control
- **Logging**: Micro-SD card for multi-day cycle test data
- **Safety**: Bidirectional INA228 measurement, thermal protection, emergency stop

## Hardware

- **MCU**: ESP32-S3-WROOM-1U (WiFi, external antenna)
- **Power**: Mean Well LRS-75-36 (220V AC → 36V DC, 75W)
- **Charger**: TPS54360 programmable buck converter, DAC-controlled
- **Load**: 4× IRFP150N TO-247 MOSFETs, op-amp constant current control
- **Measurement**: INA228 20-bit bidirectional current/voltage monitor
- **Control**: MCP4728 4-channel DAC + MCP6002 op-amp

## Documentation

- [Design Plan](docs/DESIGN_PLAN.md) — Full architecture, power system, enclosure concept
- [Schematic Guide](docs/SCHEMATIC_GUIDE.md) — 5-sheet EasyEDA wiring guide
- [Verified BOM](docs/VERIFIED_BOM.md) — All components with verified LCSC C-numbers

## Project Structure

```
BatteryChargerDischarger/
├── docs/                  ← Design documentation
│   ├── DESIGN_PLAN.md
│   ├── SCHEMATIC_GUIDE.md
│   └── VERIFIED_BOM.md
├── pcb/                   ← PCB design files
│   ├── schematic/         ← EasyEDA project files
│   ├── bom/               ← Generated BOMs
│   ├── gerbers/           ← Manufacturing files
│   └── enclosure/         ← 3D print STL/STEP files
├── firmware/              ← ESP32-S3 firmware
│   ├── src/
│   └── include/
└── README.md
```

## Status

**Design phase** — Schematic in progress in EasyEDA.

## Cost

~$55-65 per unit including PCB, SMT assembly, Mean Well PSU, display, and enclosure.
