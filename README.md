# STM32 CAN Throttle Board

> Galvanically isolated STM32G441-based CAN / CAN-FD throttle interface board for the BME Solar Boat Team (KiCad 10, PCB Rev 1.0 / Schematic Rev 1.6).

<p align="center">
  <img src="content/board_top.png" alt="STM32 CAN Throttle Board — Top View" width="680">
</p>

## What this board does

This board sits in the cockpit/helm of the BME Solar Boat. Its job is simple:

1. **Read the driver's inputs:** It measures the dual-channel Hall-effect throttle lever (`T1` and `T2`), checks the throttle's `+5V` supply voltage for fault diagnostics, and reads two optional auxiliary / Launch Control switches (`AUX1`, `AUX2`).
2. **Send commands over CAN:** It converts those readings into CAN / CAN-FD messages for the boat's powertrain network.
3. **Protect the cockpit & your laptop:** The CAN side is **galvanically isolated** from the microcontroller and USB-C port. That means there is no electrical wire connecting the boat's noisy/high-voltage CAN ground (`GND2`) to the logic ground (`GND1`), protecting both the STM32 and any laptop plugged in for debugging.

---

## How the hardware works

### 1. Microcontroller & clocking
- **MCU (`U3`):** `STM32G441CBT6` (Arm Cortex-M4, `170 MHz`, `128 KB` Flash, LQFP-48; pin-compatible `STM32G431CBT6` works as a drop-in alternative).
- **Clock (`Y1`):** External `12 MHz` quartz crystal (`ABM8G-12.000MHZ-4Y-T3`) with `12 pF` C0G load capacitors (`C18`, `C19`) for accurate CAN-FD and USB timing.
- **Clean analog power:** The MCU's analog supply (`VDDA`) is filtered from `+3.3V` through a damped ferrite bead (`FB1`, `BLM18BD121SN1D`, `0.4 Ω` DCR) so digital switching noise doesn't corrupt throttle ADC readings. The internal `VREFBUF` reference is decoupled on `VREF+`.
- **Debug & status:** Green status LED (`D7`) on `PB6`, hardware reset button (`SW1`, `NRST`), `BOOT0` test pad, and a 6-pin ST-Link SWD + SWO header (`J5`).

### 2. Power supply & protection (12 V boat power or USB-C desk power)
You can power the board either from the **boat's `12 V` system (`J2`)** or from a **USB-C cable (`J1`)** on your desk — even at the same time:
- **12 V boat input (`J2`):** Passes through a resettable polyfuse (`F1`, `350 mA / 30 V` PPTC), a reverse-polarity diode (`D6`, `SS14`), and a surge-clamping TVS diode (`D5`, `SMAJ18A`) before stepping down to `+5V` via a switching buck module (`U4`, `Traco TSR 1-2450`). Diode `D9` (`SS14`) protects `U4` from reverse bias when only USB-C is plugged in.
- **3.3 V logic rail:** Linear regulator `U5` (`AP2112K-3.3`) steps `+5V` down to `+3.3V` for the MCU and logic side of the CAN isolator.
- **USB-C bench power & data (`J1`):** `GCT USB4105-GF-A` with ESD protection (`U6`, `USBLC6-2SC6`). Power merges into `+5V` through an **ideal diode (`U7`, `MAX40200AUK+T`)** — only `~20 mV` voltage drop forward, while blocking current (`70 nA` leakage) from flowing back into your laptop when `12 V` is connected. (`C22` is intentionally unpopulated / `DNP` to limit USB hot-plug inrush while doubling as a `+5V`/`GND` probe point.)
- **Protected external throttle supply (`+5VP` on `J4`):** Runs through its own smaller resettable fuse (`F3`, `120 mA / 30 V` PPTC). If the throttle cable shorts to ground in the cockpit, only `F3` trips — the STM32 stays powered and detects the drop via the downstream `+5VP` voltage monitor (`PA0`).

### 3. Throttle & Launch Control inputs (Analog Front-End)
Because the STM32's analog pins only tolerate up to `3.3 V` (not `5 V`), every off-board signal goes through a divider, filter, and clamp:
- **Dual throttle channels (`T1_IN` → `PA1`, `T2_IN` → `PA7`):** The sensor outputs `0.8–4.2 V`. Precision `0.1%` thin-film `10 kΩ / 10 kΩ` dividers scale this `2:1` down to `0.4–2.1 V` (`0–6.6 V` non-clipping range). High-precision `0.1%` resistors prevent false plausibility mismatches between `T1` and `T2`.
- **Throttle supply monitor (`+5VP` → `PA0`):** Scaled `2.5:1` with a `0.1%` thin-film `15 kΩ / 10 kΩ` divider (nominal `5.0 V` reads `2.0 V` at the MCU) so firmware can cancel supply drift and detect a tripped `F3` fuse.
- **Fault protection & filtering:** Each analog channel has a `1 kΩ` current-limiting resistor, low-leakage dual Schottky clamp diodes (`D2–D4`, `BAS40-04`) to safely divert over/under-voltage faults, and a `10 nF` C0G/NP0 filter capacitor (`C15–C17`, $f_c \approx 2.6\text{ kHz}$).
- **Launch Control / Auxiliary inputs (`AUX1_IN` → `PA2`, `AUX2_IN` → `PA3` on `J6`):** Designed for simple switches wired to `GND`. Each input has a `5.1 kΩ` **pull-up resistor to `+3.3V`** (`R17`, `R18` — reads HIGH when open, LOW when pressed to `GND`), a `10 kΩ` series protection resistor (`R16`, `R19`), `BAS40-04` clamps (`D10`, `D11`), and `100 nF` hardware debounce/filtering (`C29`, `C30`).

### 4. Galvanically isolated CAN / CAN-FD bus
- **Isolation barrier:** `U1` (`TI ISO1042DWV`, wide-body SOIC-8W) transfers CAN data across the barrier, while `U2` (`RECOM R05CTE05S-R`, wide-body SOIC-16W) supplies isolated `5 V` power (`VCC2` / `GND2`) to the bus side. All 4 copper layers keep a strict **`≥ 6 mm` copper-free gap** between the logic side and CAN side.
- **Bus protection & termination:** Populated `60 V` CAN-FD ESD diode (`D1`, `Nexperia PESD2CANFD60LT-QR`, safe for 14S `< 60 V` battery packs) plus on-board bus termination using a resettable fuse (`F2`, `100 mA / 60 V` PPTC) in series with `R15` (`115 Ω` `ERJ-6ENF1150V` primary — chosen so `115 Ω + ~4–5 Ω` from `F2` equals `~120 Ω`; optional `120 Ω` `0.5 W` anti-surge alt `ERJP06F1200V` for surviving direct `60 V` bus shorts).
- **Boot safety resistor (`R2`):** `1 kΩ` series resistor between `U1` `RXD` and `PB8-BOOT0` so `BOOT0` can still be probed or overridden cleanly.

### 5. PCB stackup & fabrication
- **Board size & layers:** `75 × 70 mm`, 4 layers (`Signal / GND / GND / Signal+Power`), mounting holes `4× M3` on a `67 × 62 mm` grid (use nylon standoffs to preserve isolation).
- **Fab target:** **AISLER 4-Layer HD** (`1.6 mm`, `35 µm` copper, ENIG), with custom fab and `6 mm` isolation rules encoded in [sbt_throttle_can_board.kicad_dru](sbt_throttle_can_board.kicad_dru).

---

## Connector pinouts & safety limits

*(Every pinout and voltage limit below is also printed on the back silkscreen of the PCB for quick reference in the boat.)*

| Connector | Type | Pinout | Normal Operating Range | Survives Faults Up To |
| :--- | :--- | :--- | :--- | :--- |
| **`J2` (12V Power)** | WAGO `2604-1102` (5.0 mm) | `1: +12V`, `2: GND1` | `8–18 V` | `-30 / +19 V` (`F1`, `D6`, `D5`) |
| **`J1` (USB-C)** | GCT `USB4105-GF-A` | USB 2.0 FS + `VBUS` | `5 V` | `5.25 V` max (`U6`, `U7`) |
| **`J4` (Throttle)** | WAGO `2601-1106` (3.5 mm) | `1: T2_IN`, `2: T1_IN`, `3–4: GND1`, `5–6: +5VP` | `T1/T2`: `0–5 V` (`0–6.6 V` non-clipping)<br>`+5VP`: `5 V` (`F3` `120 mA` PPTC) | `T1/T2`: `-25 / +30 V`<br>`+5VP`: short to `GND` |
| **`J6` (Launch / Aux)** | WAGO `2601-1103` (3.5 mm) | `1: AUX2_IN`, `2: GND1`, `3: AUX1_IN` | `0–3.3 V` (pulled UP to `3.3 V`) | `-10 / +12 V` |
| **`J3` (Isolated CAN)** | WAGO `2601-1103` (3.5 mm) | `1: CAN+`, `2: CAN-`, `3: GND2` | `±30 V` | `±60 V` isolated (`ISO1042` `±70 V`) |
| **`J5` (ST-Link SWD)** | 1×6 2.54 mm Header | `1: +3.3V`, `2: SWCLK`, `3: GND1`, `4: SWDIO`, `5: NRST`, `6: SWO` | `3.3 V` | **Unprotected** — never connect Pin 1 if `12 V` or USB-C is plugged in |

---

## Getting started (order, assemble & flash)

1. **Open the project:** Install **KiCad 10.0+** and open `sbt_throttle_can_board.kicad_pro`. All custom symbols, footprints, and 3D models are bundled inside `libs/` and load automatically.
2. **Order PCBs & parts:** Download the pre-exported fabrication files and BOM CSVs from the [Releases](../../releases) page.
   - **PCBs:** Upload `sbt_throttle_can_board.kicad_pcb` directly to AISLER (4-Layer HD), or use the Gerber `.zip` from Releases for any other fab.
   - **Parts:** Primary MPNs in the BOM prioritize parts already in the BME SBT workshop InvenTree stock. Use `bom/tme_quick_order_1brd.csv` (or `5brd.csv`) in TME Quick Buy to order only the remaining non-stock components.
3. **Solder the board:** Open [bom/ibom.html](bom/ibom.html) in your browser for an interactive clickable part locator (`C22` is intentionally skipped as `DNP`).
4. **First-time STM32 flashing (important `PB8-BOOT0` tip!):**
   - On the `STM32G441`, pin `PB8` is shared between `FDCAN1_RX` and the `BOOT0` strap pin.
   - Because the `ISO1042` CAN transceiver holds `RXD` **HIGH** when idle, a brand-new chip from the factory will think `BOOT0 = 1` on power-up and sit in the built-in ROM bootloader instead of running your firmware.
   - **Fix (one-time per board):** Connect an ST-Link to `J5` (leave Pin 1 `+3.3V` disconnected if powered by USB-C or `12 V`), flash your firmware, and in STM32CubeProgrammer set Option Bytes **`nSWBOOT0 = 0`** and **`nBOOT0 = 1`**. After that, the board will always boot straight into your firmware.

---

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
│   ├── ibom.html                      # Interactive HTML assembly BOM (C22 DNP skipped)
│   ├── tme_quick_order_1brd.csv       # TME Quick Buy CSV (1-board non-stock delta order)
│   └── tme_quick_order_5brd.csv       # TME Quick Buy CSV (5-board non-stock delta order)
├── content/
│   ├── board_top.png                  # 3D rendered top view of the assembled PCB
│   ├── board_bottom.png               # 3D rendered bottom view (pinouts & ratings silkscreen)
│   ├── board_iso.png                  # 3D rendered isometric view of the assembled PCB
│   └── bme-sbt-logo.svg               # Team logo artwork
├── libs/
│   ├── marine_iso.kicad_sym           # Custom symbols (ISO1042DWVR, R05CTE05S-R, PESD2CANFD60LT-Q, WAGO)
│   ├── marine_iso.pretty/             # Project footprints (WAGO 2601/2604, AISLER-safe USB4105, logos)
│   └── marine_iso.3dshapes/           # WAGO 2601/2604 STEP 3D models
└── sim/                               # Ngspice & LTspice analog/power verification testbenches
```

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
