# STM32 CAN Throttle Board

> Galvanically isolated STM32G431-based CAN throttle interface board for the BME Solar Boat Team (KiCad 10 hardware project).

## About the project

This board sits at the helm/cockpit of the BME Solar Boat, reads the dual-channel analog Hall-effect throttle sensor (plus the 5 V sensor supply rail for diagnostics), and transmits throttle commands over a galvanically isolated CAN / CAN-FD bus to the powertrain network.

### Key features

- **Microcontroller:** `STM32G431CBT6` (LQFP-48, 8 MHz HSE crystal, internal `VREFBUF` decoupled on `VREF+`, filtered `VDDA`, `PB6` status LED, hardware `NRST` button, debug test points `TP1–TP5`)
- **Power supply:**
  - `12 V` boat supply → `F1` polyfuse → `D6` (`SS14`) reverse-polarity diode → `D5` (`SMAJ18A`) TVS → `Traco TSR 1-2450` buck (`12 V → 5 V`, with `D9` reverse-bias bypass) → `AP2112K-3.3` LDO (`5 V → 3.3 V`)
  - USB-C (`J1`) bench power OR-ed into `+5V` via `D8` (`SS14`) with `USBLC6-2SC6` ESD protection
- **Throttle Analog Front-End (AFE):**
  - Dual redundant throttle inputs (`T1_IN`, `T2_IN`, `0.8–4.2 V` scaled 2:1 to `0.4–2.1 V`) and `+5V` supply monitor (scaled 2.5:1 to `2.0 V`)
  - Each channel includes `1 kΩ` current limiting, `BAT54S` Schottky clamping, and a `2.2 nF` C0G anti-aliasing / SAR charge-reservoir filter
- **Isolated CAN interface:**
  - `TI ISO1042DWVR` (wide-body SOIC-8W) + `RECOM R05CTE05S-R` isolated `5 V → 5 V` DC-DC converter (wide-body SOIC-16W) across a $\ge 6\text{ mm}$ copper-free galvanic isolation barrier
  - Optional `PESD2CANFD60LT-Q` CAN ESD TVS (`D1`), polyfuse-protected `115 Ω` bus termination (`F2` + `R15`), and `1 kΩ` series isolation resistor (`R2`) on `PB8-BOOT0` (`CANRXD`)
- **PCB stackup & fabrication:** 4-layer (`Sig / GND / GND / Sig+Pwr`), **AISLER 4-Layer HD** (`1.6 mm`, `35 µm` copper, ENIG), with custom manufacturing and isolation DRC rules in `sbt_throttle_can_board.kicad_dru`

## Repository structure

```text
STM32_CAN_ThrottleBoard/
├── README.md
├── .gitignore
├── sbt_throttle_can_board.kicad_pro   # KiCad 10 project settings & netclasses
├── sbt_throttle_can_board.kicad_sch   # Schematic
├── sbt_throttle_can_board.kicad_pcb   # 4-layer PCB layout (AISLER 4-Layer HD)
├── sbt_throttle_can_board.kicad_dru   # AISLER + 6 mm isolation custom DRC rules
├── sym-lib-table                      # Portable (${KIPRJMOD}) symbol library table
├── fp-lib-table                       # Portable (${KIPRJMOD}) footprint library table
└── libs/
    ├── marine_iso.kicad_sym           # Custom isolation symbols (ISO1042DWVR, R05CTE05S-R, PESD2CANFD60LT-Q)
    └── marine_iso.pretty/             # Project footprint library
```

## Usage

- **KiCad version:** `10.0+`
- **Open the project:** `sbt_throttle_can_board.kicad_pro`
- **First bring-up note (`PB8-BOOT0`):** Because `ISO1042` holds `RXD` high at idle, a factory-fresh `STM32G431CBT6` will initially enter the System Memory bootloader. Connect via `J_SWD1` (5-pin SWD), flash firmware, and program Option Bytes `nSWBOOT0 = 0`, `nBOOT0 = 1` so the MCU boots from Flash on subsequent resets.
- **Manufacturing files:** See the [Releases](../../releases) page

## Contributors

| Name | GitHub |
|------|--------|
| Gergely Kelecsényi | [@kelcsenyiger](https://github.com/kelcsenyiger) |
| Elsiyar Islyamova | [@elsiyar](https://github.com/elsiyar) |

## Supervisor

| Name | GitHub |
|------|--------|
| Balázs Finaczy | [@Blaseus](https://github.com/Blaseus) |

---

**BME Solar Boat Team** · [github.com/BME-SBT](https://github.com/BME-SBT)
