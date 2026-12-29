# STM32 CAN Throttle Board

> Galvanically isolated STM32G441-based CAN / CAN-FD throttle interface board for the BME Solar Boat Team (KiCad 10, PCB Rev 1.0 / Schematic Rev 1.6).

<p align="center">
  <img src="content/board_top.png" alt="STM32 CAN Throttle Board — Top View" width="680">
</p>

## About the project

This board sits at the helm/cockpit of the BME Solar Boat, reads the dual-channel analog Hall-effect throttle sensor (along with two auxiliary inputs and the protected `+5VP` sensor supply rail for diagnostics), and transmits throttle commands over a galvanically isolated CAN / CAN-FD bus to the powertrain network.

### Key features

- **Microcontroller:** `STM32G441CBT6` (LQFP-48, pin-compatible `STM32G431CBT6` drop-in alternative), `12 MHz` HSE crystal (`Y1`, `ABM8G-12.000MHZ-4Y-T3` with `12 pF` C0G load caps `C18`/`C19`), internal `VREFBUF` decoupled on `VREF+`, damped `VDDA` ferrite bead (`FB1`, `BLM18BD121SN1D`), `PB6` green status LED (`D7`), hardware `NRST` tactile button (`SW1`), `BOOT0` test pad, and 6-pin SWD + SWO header (`J5`)
- **Power supply & protection:**
  - `12 V` boat supply (`J2`) → `F1` (`350 mA / 30 V` PPTC) → `D6` (`SS14`) reverse-polarity diode → `D5` (`SMAJ18A`) TVS → `U4` (`Traco TSR 1-2450` `12 V → 5 V` buck, with `D9` `SS14` reverse-bias bypass) → `U5` (`AP2112K-3.3` `5 V → 3.3 V` LDO)
  - Dedicated off-board throttle supply branch (`+5VP` on `J4`) protected by `F3` (`120 mA / 30 V` PPTC) so a harness short cannot brown out the MCU; the `+5V` ADC monitor taps downstream of `F3`
  - USB-C bench power & USB 2.0 FS (`J1`, `GCT USB4105-GF-A`) OR-ed into `+5V` via **`U7` (`Analog Devices MAX40200AUK+T` ideal diode, `~20 mV` drop, `70 nA` reverse blocking)** with `U6` (`USBLC6-2SC6`) ESD protection (`C22` is intentionally `DNP` to limit USB inrush while providing a `+5V`/`GND` probe pad)
- **Throttle & Auxiliary Front-End (AFE):**
  - Dual redundant Hall-effect throttle inputs (`T1_IN` → `PA1`, `T2_IN` → `PA7`, `0.8–4.2 V` scaled `2:1` with `0.1%` thin-film `10 kΩ / 10 kΩ` dividers) and `+5VP` rail monitor (`PA0`, scaled `2.5:1` with `0.1%` thin-film `15 kΩ / 10 kΩ` divider)
  - Each analog channel includes `1 kΩ` series limiting, low-leakage `BAS40-04` dual Schottky clamps (`D2–D4`), and a `10 nF` C0G anti-aliasing / SAR charge-reservoir filter (`C15–C17`, `f_c ≈ 2.6 kHz`)
  - Dual protected `0–3.3 V` auxiliary / Launch Control inputs (`AUX1_IN` → `PA2`, `AUX2_IN` → `PA3` on `J6`) with `5.1 kΩ` pull-ups to `+3.3V` (`R17`/`R18`, active-low switch friendly), `10 kΩ` series limiting (`R16`/`R19`), `BAS40-04` clamps (`D10`/`D11`), and `100 nF` filtering (`C29`/`C30`)
- **Isolated CAN / CAN-FD interface:**
  - `U1` (`TI ISO1042DWV` / `DWVR`, wide-body SOIC-8W) + `U2` (`RECOM R05CTE05S-R`, semi-regulated isolated `5 V → 5 V` DC-DC, wide-body SOIC-16W) across a `≥ 6 mm` copper-free galvanic isolation barrier
  - Populated `D1` (`Nexperia PESD2CANFD60LT-QR`, `60 V` standoff for 14S `< 60 V` battery systems), polyfuse-protected bus termination (`F2` `100 mA / 60 V` PPTC + `R15` `115 Ω` `ERJ-6ENF1150V` primary compensating `F2` ~`4–5 Ω` cold resistance, or `120 Ω` `0.5 W` anti-surge `ERJP06F1200V` alt for `60 V` short survival), and `1 kΩ` series isolation resistor (`R2`) on `PB8-BOOT0` (`CANRXD`)
- **PCB stackup & fabrication:** 4-layer (`Sig / GND / GND / Sig+Pwr`), `75 × 70 mm`, **AISLER 4-Layer HD** (`1.6 mm`, `35 µm` copper, ENIG), with custom manufacturing and `6 mm` isolation DRC rules in `sbt_throttle_can_board.kicad_dru`

### Connectors & electrical ratings

| Connector | Type | Pinout | Operating Range | Fault / Protection |
| :--- | :--- | :--- | :--- | :--- |
| **`J2` (12V Power)** | WAGO `2604-1102` (5.0 mm) | `1: +12V`, `2: GND1` | `8–18 V` | `-30 / +19 V` (`F1`, `D6`, `D5` `SMAJ18A`) |
| **`J1` (USB-C)** | GCT `USB4105-GF-A` | USB 2.0 FS + `VBUS` (`U7`) | `5 V` | `5.25 V` max (`U6`, `U7`) |
| **`J4` (Throttle)** | WAGO `2601-1106` (3.5 mm) | `1: T2_IN`, `2: T1_IN`, `3–4: GND1`, `5–6: +5VP` | `T1/T2`: `0–5 V` (`0–6.6 V` non-clipping)<br>`+5VP`: `5 V` (`F3` `120 mA` PPTC) | `T1/T2`: `-25 / +30 V`<br>`+5VP`: GND short protected |
| **`J6` (Aux)** | WAGO `2601-1103` (3.5 mm) | `1: AUX2_IN`, `2: GND1`, `3: AUX1_IN` | `0–3.3 V` | `-10 / +12 V` |
| **`J3` (Iso CAN)** | WAGO `2601-1103` (3.5 mm) | `1: CAN+`, `2: CAN-`, `3: GND2` | `±30 V` | `±60 V` isolated (`ISO1042` `±70 V`) |
| **`J5` (SWD)** | 1×6 2.54 mm Header | `1: +3.3V`, `2: SWCLK`, `3: GND1`, `4: SWDIO`, `5: NRST`, `6: SWO` | `3.3 V` | Unprotected — only connect Pin 1 when otherwise unpowered |

## Repository structure

```text
STM32_CAN_ThrottleBoard/
├── README.md
├── .gitignore
├── sbt_throttle_can_board.kicad_pro   # KiCad 10 project settings, netclasses & BOM presets
├── sbt_throttle_can_board.kicad_sch   # Schematic (full Manufacturer/MPN/Spec/Alt_MPN metadata)
├── sbt_throttle_can_board.kicad_pcb   # 4-layer PCB layout (AISLER 4-Layer HD, 75 × 70 mm)
├── sbt_throttle_can_board.kicad_dru   # AISLER + 6 mm isolation custom DRC rules
├── sym-lib-table                      # Portable (${KIPRJMOD}) symbol library table
├── fp-lib-table                       # Portable (${KIPRJMOD}) footprint library table
├── ibom.config.ini                    # Interactive HTML BOM plugin configuration
├── bom/
│   ├── ibom.html                      # Interactive HTML assembly BOM
│   ├── tme_quick_order_1brd.csv       # TME Quick Buy CSV (1-board delta order)
│   └── tme_quick_order_5brd.csv       # TME Quick Buy CSV (5-board delta order)
├── content/
│   ├── board_top.png                  # 3D rendered top view of the assembled PCB
│   └── bme-sbt-logo.svg               # Team logo artwork
├── libs/
│   ├── marine_iso.kicad_sym           # Custom symbols (ISO1042DWVR, R05CTE05S-R, PESD2CANFD60LT-Q, WAGO)
│   ├── marine_iso.pretty/             # Project footprints (WAGO 2601/2604, AISLER-safe USB4105, logos)
│   └── marine_iso.3dshapes/           # WAGO 2601/2604 STEP 3D models
└── sim/                               # Ngspice & LTspice analog/power verification testbenches
```

## Usage

- **KiCad version:** `10.0+`
- **Open the project:** `sbt_throttle_can_board.kicad_pro`
- **BOM & assembly:** The project defines two turnkey KiCad BOM presets (`Procurement_BOM` and `Assembly_PCBA_NoDNP`) grouped by `MPN` with `Manufacturer`, `MPN`, `Spec`, and `Alt_MPN` fields populated for every part (primary MPNs prioritize existing BME SBT workshop InvenTree stock), alongside [bom/ibom.html](bom/ibom.html) for interactive soldering and `bom/tme_quick_order_*.csv` for the non-stock TME delta order.
- **First bring-up note (`PB8-BOOT0`):** Because `ISO1042` holds `RXD` high at idle, a factory-fresh `STM32G441CBT6` will initially enter the System Memory bootloader. Connect via `J5` (6-pin SWD + SWO; do not connect Pin 1 `+3.3V` while `12 V` or USB-C power is attached), flash firmware, and program Option Bytes `nSWBOOT0 = 0`, `nBOOT0 = 1` so the MCU boots from Flash on subsequent resets.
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
