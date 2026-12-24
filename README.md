# ESP32S3-DEVKIT-MINI

[![Hardware](https://img.shields.io/badge/Hardware-KiCad%2010-314CB0?logo=kicad&logoColor=white)](ESP-DEVKIT-MINI.kicad_pro)
[![MCU](https://img.shields.io/badge/MCU-ESP32--S3--MINI--1--N8-E7352C?logo=espressif&logoColor=white)](ESP-DEVKIT-MINI.kicad_sch)
[![PCB](https://img.shields.io/badge/PCB-2--Layer%20%7C%2025.4%20%C3%97%2050.8%20mm-2E7D32)](ESP-DEVKIT-MINI.kicad_pcb)

Small ESP32-S3 development board with one USB-C connector, a CP2102N USB-to-serial chip, automatic reset for flashing, an RGB LED and every usable GPIO on two pin headers. It is meant as the base for a datalogger project.

> **Status: revision 2.0, not built yet.** The schematic and layout pass KiCad's checks with no errors, but no board has been made or tested. Order a small batch first and read [Before you order](#before-you-order).

| Top | Bottom |
| --- | --- |
| ![Top of the board](images/board-top.png) | ![Bottom of the board](images/board-bottom.png) |

![The board in 3D](images/board-3d.png)

---

## Table of Contents

- [Hardware Specifications](#hardware-specifications)
- [Pinout](#pinout)
- [Powering the board](#powering-the-board)
- [Bill of Materials](#bill-of-materials)
- [Repository Structure](#repository-structure)
- [Before you order](#before-you-order)
- [Opening & Manufacturing the Design](#opening--manufacturing-the-design)
- [What changed from the first version](#what-changed-from-the-first-version)
- [Example Firmware (`Examples/blink`)](#example-firmware-examplesblink)
- [Roadmap / To-Do](#roadmap--to-do)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

---

## Hardware Specifications

| Parameter | Specification |
| --- | --- |
| **EDA tool** | KiCad 10 (the files do not open in KiCad 7, 8 or 9) |
| **Board** | 2 layers, **25.4 mm × 50.8 mm** (1.0 in × 2.0 in), 1.6 mm thick, 2 mm rounded corners |
| **MCU module** | `U1`: Espressif **ESP32-S3-MINI-1-N8** (8 MB flash, Wi-Fi and Bluetooth LE) |
| **USB** | `J3`: USB-C (HRO `TYPE-C-31-M-12`), with 5.1 kΩ CC resistors and a `USBLC6-2SC6` ESD protector (`U4`) |
| **USB to serial** | `U2`: Silicon Labs **CP2102N-A02-GQFN28R**, with the usual two-transistor auto reset (`Q1`, `Q2`) |
| **3.3 V supply** | `U3`: **SGM2212-3.3**, 800 mA rated |
| **Pin headers** | `J1`, `J2`: 1×22 pins, **2.00 mm pitch**, rows 22.0 mm apart |
| **LEDs** | `D1`: red power LED. `D4`: **SK6812MINI** RGB LED on `GPIO48` |
| **Buttons** | `SW1` RST, `SW2` BOOT (Omron `B3U-1000P`) |
| **Smallest features** | 0.2 mm tracks and gaps, 0.3 mm holes in 0.6 mm vias, 0402 passives |

---

## Pinout

Pin 1 is the square pad at the antenna end. The order is the same as on the first version of this board and on Espressif's ESP32-S3-DevKitM-1. The names are printed on both sides of the board.

| Pin | `J1` (left, seen from the top) | `J2` (right) |
| ---: | --- | --- |
| 1 | 3V3 | GND |
| 2 | GPIO0 (BOOT) | RST (EN) |
| 3 | GPIO1 | GPIO46 (strapping) |
| 4 | GPIO2 | GPIO45 (strapping) |
| 5 | GPIO3 (strapping) | RX (GPIO44) |
| 6 | GPIO4 | TX (GPIO43) |
| 7 | GPIO5 | GPIO42 |
| 8 | GPIO6 | GPIO41 |
| 9 | GPIO7 | GPIO40 |
| 10 | GPIO8 | GPIO39 |
| 11 | GPIO9 | GPIO38 |
| 12 | GPIO10 | GPIO37 |
| 13 | GPIO11 | GPIO36 |
| 14 | GPIO12 | GPIO35 |
| 15 | GPIO13 | GPIO34 |
| 16 | GPIO14 | GPIO33 |
| 17 | GPIO15 | GPIO26 |
| 18 | GPIO16 | GPIO21 |
| 19 | GPIO17 | GPIO20 (USB D+) |
| 20 | GPIO18 | GPIO19 (USB D-) |
| 21 | 5V | GPIO48 (RGB LED) |
| 22 | GND | GPIO47 |

- **Boot pins:** `GPIO0`, `GPIO3`, `GPIO45` and `GPIO46` are read at power-up. Keep `GPIO45` and `GPIO46` low or unconnected at that moment, and don't put a large capacitor on `GPIO0`.
- **Native USB:** the USB-C connector goes to the CP2102N serial chip. The ESP32-S3's own USB is only on header pins `GPIO19` and `GPIO20`.
- **RX and TX** are shared with the CP2102N through 470 Ω resistors.
- **Breadboards:** 2.00 mm headers don't fit a standard 2.54 mm breadboard.

---

## Powering the board

Use **one** of these at a time:

1. **USB-C.** The `5V` pin then carries USB 5 V, minus about 0.4 V lost in `D2`.
2. **The `5V` pin.** `D2` stops it from feeding back into the USB port.
3. **The `3V3` pin**, with a clean 3.3 V supply. Never do this while USB or 5 V is connected.

Plan for about **300 mA** from the `3V3` pin for your own parts. The regulator is rated for 800 mA, but the ESP32-S3 takes part of that during Wi-Fi and the small board limits how much heat it can lose. This is a calculated figure, not a measured one.

Keep metal, wires and other boards 15 mm away from the antenna, which hangs over the top edge.

---

## Bill of Materials

37 parts, all on the top side except the pin headers. The full list with maker part numbers is in [`fab/bom.csv`](fab/bom.csv).

| Designators | Qty | Value | Package | LCSC |
| --- | ---: | --- | --- | --- |
| `C1` | 1 | 10u | `C_0603_1608Metric` | C19702 |
| `C2`, `C6` | 2 | 4.7u | `C_0603_1608Metric` | C19666 |
| `C3`, `C4` | 2 | 10u | `C_0402_1005Metric` | C15525 |
| `C5`, `C8` | 2 | 1u | `C_0402_1005Metric` | C52923 |
| `C7`, `C9` | 2 | 100n | `C_0402_1005Metric` | C1525 |
| `D1` | 1 | PWR red | `LED_0603_1608Metric` | C2286 |
| `D2` | 1 | 1N5819HW | `D_SOD-123` | C82544 |
| `D3` | 1 | 1N4148WS | `D_SOD-323` | C2128 |
| `D4` | 1 | SK6812MINI | `LED_SK6812MINI_3.5x3.5mm` | C2886570 |
| `J1`, `J2` | 2 | 1x22 2.00 mm | `PinHeader_1x22_P2.00mm_Vertical_NoSilk` | any 2.00 mm header |
| `J3` | 1 | USB-C | `USB_C_HRO_TYPE-C-31-M-12_NoSilk` | C165948 |
| `Q1`, `Q2` | 2 | SS8050 | `SOT-23` | C2150 |
| `R1`, `R2` | 2 | 5.1k | `R_0402_1005Metric` | C25905 |
| `R3`, `R6` | 2 | 1k | `R_0402_1005Metric` | C11702 |
| `R4`, `R5`, `R13` | 3 | 470 | `R_0402_1005Metric` | C25117 |
| `R7` | 1 | 22k | `R_0402_1005Metric` | C25768 |
| `R8` | 1 | 47k | `R_0402_1005Metric` | C25792 |
| `R9`, `R10`, `R11`, `R12` | 4 | 10k | `R_0402_1005Metric` | C25744 |
| `SW1` | 1 | RST | `SW_SPST_B3U-1000P` | C231329 |
| `SW2` | 1 | BOOT | `SW_SPST_B3U-1000P` | C231329 |
| `U1` | 1 | ESP32-S3-MINI-1-N8 | `ESP32-S3-MINI-1` | C2913206 |
| `U2` | 1 | CP2102N-A02-GQFN28R | `QFN-28-1EP_5x5mm_P0.5mm_EP3.35x3.35mm` | C964632 |
| `U3` | 1 | SGM2212-3.3XKC3G/TR | `SOT-223-3_TabPin2` | C3294699 |
| `U4` | 1 | USBLC6-2SC6 | `SOT-23-6` | C7519 |

---

## Repository Structure

```text
.
├── ESP-DEVKIT-MINI.kicad_pro       # KiCad 10 project and design rules
├── ESP-DEVKIT-MINI.kicad_sch       # Schematic (37 components)
├── ESP-DEVKIT-MINI.kicad_pcb       # 2-layer layout (25.4 × 50.8 mm)
├── ESP-DEVKIT-MINI.pretty/         # Footprints made for this board
├── fp-lib-table                    # Tells KiCad where those footprints are
├── 3d/                             # Simplified 3D model of the module
├── gerbers/, gerbers.zip           # Full order set: copper, mask, paste, silkscreen, outline, drills
├── fab/                            # BOM, positions, JLCPCB versions of both, schematic PDF, assembly drawing, STEP
├── images/                         # Pictures of the board
├── ESP-DEVKIT-MINI.kicad_prl       # KiCad local preferences (from the first version)
├── ESP-DEVKIT-MINI.round-tracks-config # Round-tracks plugin settings (from the first version)
├── ESP-DEVKIT-MINI-backups/        # Automatic backups of the first version
├── Examples/
│   └── blink/                      # ESP-IDF blink example, devcontainer and Wokwi config
├── SECURITY.md
└── README.md
```

---

## Before you order

Checked in KiCad 10.0.9: ERC 0 violations, DRC 0 violations, 0 unconnected items, 0 differences between schematic and board. The module, header, serial chip and regulator pins were compared with the makers' datasheets, and the Gerbers were opened in a separate viewer.

Not checked yet:

1. **No board has been built.** Order five or so first, and test power, flashing, Wi-Fi and the RGB LED.
2. **Stock and part numbers.** Look up each LCSC number at order time, `D1` (`C2286`) above all.
3. **Part rotations.** JLCPCB often needs some parts turned. Compare every part with [`fab/ESP-DEVKIT-MINI-assembly.pdf`](fab/ESP-DEVKIT-MINI-assembly.pdf) in the order preview, mainly `U1`, `U2`, `U3`, `U4`, `J3`, `Q1`, `Q2`, `D1` to `D4`.
4. **Heat and radio.** Regulator temperature and antenna range are not measured.

The USB data pair is short and routed together over ground, but it isn't an impedance-controlled pair. That is fine for the CP2102N, which runs at 12 Mbit/s.

---

## Opening & Manufacturing the Design

1. Install **KiCad 10** (https://www.kicad.org/) and open [`ESP-DEVKIT-MINI.kicad_pro`](ESP-DEVKIT-MINI.kicad_pro).
2. For bare boards, upload [`gerbers.zip`](gerbers.zip): 2 layers, 1.6 mm, 1 oz copper, any colour. Lead-free HASL works, ENIG is easier for `U1` and `U2`.
3. For assembly at JLCPCB, add [`fab/jlcpcb-bom.csv`](fab/jlcpcb-bom.csv) and [`fab/jlcpcb-positions.csv`](fab/jlcpcb-positions.csv). The pin headers aren't in those files, so solder them by hand from the back.
4. After any change, run ERC and DRC again and export everything in `gerbers/` and `fab/` again.

`U1` and `U2` have pads underneath, so use solder paste with hot air or a hotplate.

---

## What changed from the first version

| | First version | Revision 2.0 |
| --- | --- | --- |
| **Size** | 25.4 × 68.55 mm, square corners | 25.4 × 50.8 mm, 2 mm rounded corners |
| **USB** | USB-C, Mini-B and Micro-AB sharing one supply | USB-C only |
| **USB-C power** | `CC1` and `CC2` not connected, so C-to-C cables gave no power | 5.1 kΩ to ground on each |
| **Resistors** | 13 values were `0R` placeholders | Real values, from the notes in the old schematic and the datasheets |
| **Wrong parts** | 1206 capacitors and large axial TVS diodes on 0603 pads, a diode on resistor pads | Every part matches its footprint |
| **RGB LED** | Ran from 3.3 V, below its minimum supply, with no capacitor | About 4 V through `D3`, with `C9` beside it |
| **Layout** | 19 connections missing, 11 DRC errors | Fully routed, 0 errors |
| **Silkscreen** | Incomplete | Pin names on both sides, part names, values, revision and border |
| **Order files** | Drill files only | Full Gerber set, BOM, positions |

If you have something made for the first version:

- **Header pins:** same order and 2.00 mm pitch, but the rows are **22.0 mm** apart instead of 21.48 mm.
- **USB:** Mini-B and Micro-B cables no longer fit.
- **Buttons:** both are smaller and sit on either side of the USB-C connector.
- **Part numbers changed:** the RGB LED is now `D4` (it was `D6`). It is still on `GPIO48`.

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
> In [`Examples/blink/main/blink_example_main.c`](Examples/blink/main/blink_example_main.c), `BLINK_GPIO` is currently defined as `GPIO_NUM_2`, whereas the PCB routes the onboard `SK6812MINI` RGB LED (`D4`) to **`GPIO48`** (which is also the default `CONFIG_BLINK_GPIO` for `esp32s3` in [`Examples/blink/main/Kconfig.projbuild`](Examples/blink/main/Kconfig.projbuild)). Update `BLINK_GPIO` to `CONFIG_BLINK_GPIO` (or `GPIO_NUM_48`) when testing the onboard RGB LED.

---

## Roadmap / To-Do

- [x] Finish USB-C (CC resistors and ESD protection)
- [x] Complete the silkscreen (pin names, board name and revision, polarity marks)
- [x] Improve routing and layout
- [ ] Build and test the first boards
- [ ] Add separate I2C and SPI connectors for external datalogger modules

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
