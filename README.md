# ESP32S3-DEVKIT-MINI

[![Hardware](https://img.shields.io/badge/Hardware-KiCad%207-314CB0?logo=kicad&logoColor=white)](ESP-DEVKIT-MINI.kicad_pro)
[![MCU](https://img.shields.io/badge/MCU-ESP32--S3--MINI--1--N8-E7352C?logo=espressif&logoColor=white)](ESP-DEVKIT-MINI.kicad_sch)
[![PCB](https://img.shields.io/badge/PCB-2--Layer%20%7C%2025.4%20%C3%97%2068.55%20mm-2E7D32)](ESP-DEVKIT-MINI.kicad_pcb)

Compact ESP32-S3 development board designed in KiCad 7 based on the Espressif reference schematics, intended as the hardware foundation for a global datalogger project. Features **USB Type-C**, **USB Mini-B**, and **USB Micro-AB** connectors alongside an onboard CP2102N USB-to-UART bridge and SK6812MINI addressable RGB LED.

> **Work in Progress**: This hardware design is actively evolving — feedback, schematic reviews, and layout improvements are welcome. Please review the [Hardware Safety & Pre-Fabrication Notes](#hardware-safety--pre-fabrication-notes) before ordering PCBs.

![PCB Render 1](https://github.com/manupawickramasinghe/ESP32S3-DEVKIT-MINI/assets/73810867/9a434e68-8ddd-4bd6-9119-d41d57b16494)
![PCB Render 2](https://github.com/manupawickramasinghe/ESP32S3-DEVKIT-MINI/assets/73810867/0afc963a-db78-45fa-999b-786238534c19)

---

## Table of Contents

- [Hardware Specifications](#hardware-specifications)
- [Bill of Materials (Schematic Inventory)](#bill-of-materials-schematic-inventory)
- [Repository Structure](#repository-structure)
- [Hardware Safety & Pre-Fabrication Notes](#hardware-safety--pre-fabrication-notes)
- [Opening & Manufacturing the Design](#opening--manufacturing-the-design)
- [Example Firmware (`Examples/blink`)](#example-firmware-examplesblink)
- [Roadmap / To-Do](#roadmap--to-do)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

---

## Hardware Specifications

Verified from [`ESP-DEVKIT-MINI.kicad_sch`](ESP-DEVKIT-MINI.kicad_sch) and [`ESP-DEVKIT-MINI.kicad_pcb`](ESP-DEVKIT-MINI.kicad_pcb):

| Parameter | Specification |
| --- | --- |
| **EDA Tool** | KiCad 7 (`kicad_sch` v20230121 / `kicad_pcb` v20221018) |
| **PCB Stackup & Size** | 2-layer (`F.Cu`, `B.Cu`), **25.40 mm × 68.55 mm** (1.00 in × 2.70 in) |
| **MCU Module** | `U1` — Espressif **ESP32-S3-MINI-1-N8** (8 MB flash, Wi-Fi / BLE) |
| **USB-to-UART Bridge** | `U2` — Silicon Labs **CP2102N-Axx-xQFN28** (QFN-28) |
| **Voltage Regulator** | `U3` — **SGM2212-3.3XKC3G/TR** 3.3 V LDO (SOT-223-3) |
| **USB Connectors** | `J3` USB Type-C (`Palconn UTC16-G`), `J4` USB Mini-B (`Lumberg 2486_01`), `J5` USB Micro-AB (`Molex 47590-0001`) |
| **GPIO Headers** | `J1`, `J2` — Dual 1×22-pin vertical headers, **2.00 mm pitch** |
| **Indicators** | `D6` — **SK6812MINI** addressable RGB LED (data on `GPIO48`); `D1` — 0603 LED |
| **Buttons & Auto-Reset** | `SW1`, `SW2` — Omron `B3FS` tactile switches; `Q1`, `Q2` — `L8050QLT1G` NPN transistors (SOT-23) |
| **Protection** | `D2` — `1N5819HW-7-F` Schottky diode; `D3`–`D5` — TVS diodes (see pre-fab notes) |

---

## Bill of Materials (Schematic Inventory)

Extracted from the 45 non-power components in [`ESP-DEVKIT-MINI.kicad_sch`](ESP-DEVKIT-MINI.kicad_sch):

| Designators | Qty | Schematic Value | PCB Footprint |
| --- | ---: | --- | --- |
| `U1` | 1 | `ESP32-S3-MINI-1-N8` | `XCVR_ESP32-S3-MINI-1-N8` |
| `U2` | 1 | `CP2102N-Axx-xQFN28` | `QFN-28-1EP_5x5mm_P0.5mm_EP3.35x3.35mm` |
| `U3` | 1 | `SGM2212-3.3XKC3G/TR` | `SOT-223-3_TabPin2` |
| `J1`, `J2` | 2 | `Conn_01x22_Pin` | `PinHeader_1x22_P2.00mm_Vertical` |
| `J3` | 1 | `USB_C_Receptacle_USB2.0` | `USB_C_Receptacle_Palconn_UTC16-G` |
| `J4` | 1 | `USB_B_Mini` | `USB_Mini-B_Lumberg_2486_01_Horizontal` |
| `J5` | 1 | `USB_B_Micro` | `USB_Micro-AB_Molex_47590-0001` |
| `D6` | 1 | `SK6812MINI` | `LED_SK6812MINI_PLCC4_3.5x3.5mm_P1.75mm` |
| `D1` | 1 | `LED` | `LED_0603_1608Metric` |
| `D2` | 1 | `1N5819HW-7-F` | `R_0805_2012Metric` |
| `D3`–`D5` | 3 | `1.5KE6.8CA`\* | `R_0603`\* |
| `Q1`, `Q2` | 2 | `L8050QLT1G` | `SOT-23` |
| `SW1`, `SW2` | 2 | `SW_Omron_B3FS` | `SW_SPST_Omron_B3FS-100xP` |
| `C1`, `C3`–`C5`, `C7` | 5 | `0.1uF_0603_16V` | `C_0603_1608Metric` |
| `C2`, `C6`, `C8`–`C12` | 7 | `10uF_1206_35V`\* | `C_0603_1608Metric`\* |
| `R11`, `R12` | 2 | `10k` | `R_0603` |
| `R1`–`R10`, `R13`–`R15` | 13 | `0R_0603`\* | `R_0603` |

*\*See [Hardware Safety & Pre-Fabrication Notes](#hardware-safety--pre-fabrication-notes) regarding schematic values and footprint mismatches to verify before assembly.*

---

## Repository Structure

```text
.
├── ESP-DEVKIT-MINI.kicad_pro       # KiCad 7 project settings & design rules
├── ESP-DEVKIT-MINI.kicad_sch       # Schematic (45 components)
├── ESP-DEVKIT-MINI.kicad_pcb       # 2-layer PCB layout (25.40 × 68.55 mm)
├── ESP-DEVKIT-MINI.kicad_prl       # KiCad local project preferences
├── ESP-DEVKIT-MINI.round-tracks-config # Round-tracks plugin configuration
├── gerbers/                        # Drill files (PTH/NPTH .drl, drill maps, report.txt)
├── gerbers.zip                     # Archive of gerbers/ (drill files only — see warning below)
├── ESP-DEVKIT-MINI-backups/        # Historical KiCad auto-backup archives
├── Examples/
│   └── blink/                      # ESP-IDF blink firmware example + devcontainer + Wokwi config
├── .github/dependabot.yml          # Automated dependency updates (Docker / GitHub Actions)
├── .gitignore                      # KiCad, ESP-IDF, Python, and secret ignore rules
├── SECURITY.md                     # Security & hardware-safety reporting policy
└── README.md
```

---

## Hardware Safety & Pre-Fabrication Notes

> [!WARNING]
> **Never connect more than one USB port at the same time.** `J3` (USB Type-C), `J4` (USB Mini-B), and `J5` (USB Micro-AB) all share the same `VBUS`, `USB_DP`, and `USB_DN` nets without power-ORing isolation. Connecting multiple hosts or power supplies simultaneously can back-power a host port or damage the board.

Before sending this design to a PCB fabricator or assembly house, verify the following items identified in the current KiCad files:

1. **Incomplete Gerber Export**: `gerbers/` and `gerbers.zip` currently contain only Excellon drill files (`ESP-DEVKIT-MINI-PTH.drl`, `ESP-DEVKIT-MINI-NPTH.drl`), drill maps, and `report.txt` — they do **not** include copper (`F.Cu`/`B.Cu`), solder mask, silkscreen, or `Edge.Cuts` Gerber layers. Re-plot the full Gerber set from KiCad before ordering.
2. **USB-C `CC1`/`CC2` Pull-Downs**: On `J3` (`USB_C_Receptacle_USB2.0`), pads `A5` (`CC1`) and `B5` (`CC2`) are currently unconnected. Without two 5.1 kΩ resistors to `GND`, USB-C to USB-C hosts/chargers will not supply 5 V `VBUS` (only USB-A to USB-C cables will power the board).
3. **Schematic Value vs. Footprint Verification**:
   - `R1`–`R10` and `R13`–`R15` are currently `0R_0603` values in the schematic — confirm intended resistance values (e.g., LED current-limiting, `EN`/`BOOT` pull-ups, USB/UART series resistors) against the Espressif ESP32-S3-DevKitM-1 reference schematic.
   - `C2`, `C6`, `C8`–`C12` are named `10uF_1206_35V` in the schematic but assigned `C_0603_1608Metric` footprints; source 0603-package 10 µF capacitors (rated ≥10 V) or update the footprints.
   - `D3`–`D5` are named `1.5KE6.8CA` (normally an axial DO-201AD package) on `R_0603` footprints; substitute 0603-compatible ESD/TVS diodes (e.g., low-capacitance 5 V USB ESD diodes).
4. **Run ERC & DRC**: Open the project in KiCad 7+ and run both Electrical Rules Check (ERC) and Design Rules Check (DRC) with your fabricator's constraints before exporting Gerbers.

---

## Opening & Manufacturing the Design

1. Install **KiCad 7.0 or newer** (https://www.kicad.org/).
2. Open [`ESP-DEVKIT-MINI.kicad_pro`](ESP-DEVKIT-MINI.kicad_pro).
3. Review the schematic (`ESP-DEVKIT-MINI.kicad_sch`) and PCB (`ESP-DEVKIT-MINI.kicad_pcb`), resolve any ERC/DRC findings, and verify component values/footprints.
4. Export full manufacturing files via **File → Fabrication Outputs → Gerbers (.gbr)** (including `F.Cu`, `B.Cu`, `F.Mask`, `B.Mask`, `F.Silkscreen`, `B.Silkscreen`, `Edge.Cuts`) and **Drill Files (.drl)**.

---

## Example Firmware (`Examples/blink`)

The [`Examples/blink`](Examples/blink) directory contains an **ESP-IDF** blink project configured for `esp32s3`, along with a `.devcontainer` setup and `wokwi.toml` simulation config.

### Build & Flash (ESP-IDF)

Prerequisites: [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/) installed and sourced in your shell (`export.sh` / `export.ps1`).

```bash
cd Examples/blink
idf.py set-target esp32s3
idf.py menuconfig   # Optional: configure LED type (RMT vs GPIO) and blink period
idf.py build
idf.py -p <SERIAL_PORT> flash monitor
```

> [!NOTE]
> In [`Examples/blink/main/blink_example_main.c`](Examples/blink/main/blink_example_main.c), `BLINK_GPIO` is currently defined as `GPIO_NUM_2`, whereas the PCB routes the onboard `SK6812MINI` RGB LED (`D6`) to **`GPIO48`** (which is also the default `CONFIG_BLINK_GPIO` for `esp32s3` in [`Examples/blink/main/Kconfig.projbuild`](Examples/blink/main/Kconfig.projbuild)). Update `BLINK_GPIO` to `CONFIG_BLINK_GPIO` (or `GPIO_NUM_48`) when testing the onboard RGB LED.

---

## Roadmap / To-Do

Original project roadmap items:

- [ ] Implement USB (add `CC1`/`CC2` 5.1 kΩ pull-downs for full USB-C compatibility and finalize ESD/series protection)
- [ ] Add separate I2C and SPI connectors for external datalogger modules
- [ ] Complete silkscreen labeling (pinout markings, board name/revision, polarity indicators)
- [ ] Improve PCB routing and layout aesthetics

---

## Security

See [`SECURITY.md`](SECURITY.md) for reporting vulnerabilities or hardware safety issues and for secret/flashing hygiene guidelines.

---

## Contributing

Contributions are welcome! To propose hardware or firmware improvements:

1. Fork the repository and create a descriptive branch from `main`.
2. For KiCad changes, avoid committing auto-backup archives (`*-backups/`) or local preferences (`*.kicad_prl`, `fp-info-cache`).
3. Include a summary of ERC/DRC results (or build output for firmware changes) in your Pull Request.

---

## License

No repository-wide `LICENSE` file has been added yet; all rights remain with the repository owner unless otherwise specified. The Espressif example code under `Examples/blink/` carries Espressif's Public Domain / `CC0-1.0` headers.
