# Security Policy

## Supported Versions

Security and hardware-safety reports apply to the latest state of the `main` branch of `Zektopic/ESP32S3-DEVKIT-MINI`.

| Branch / Release | Supported |
| ---------------- | --------- |
| `main`           | Yes       |
| Older tags (`V1-PCB`, `PCB`) | No (historical snapshots) |

## Reporting a Vulnerability or Safety Issue

If you discover a security vulnerability in the example firmware, devcontainer configuration, or a critical electrical/hardware safety issue in the KiCad schematics or PCB layout:

1. **Do not** open a public issue for exploitable security vulnerabilities or credential leaks.
2. Report it privately using **GitHub Security Advisories** ("Report a vulnerability" under the **Security** tab of `Zektopic/ESP32S3-DEVKIT-MINI`).
3. Include a clear description, affected file(s) (e.g., schematic net, footprint, or firmware file), reproduction steps or impact assessment, and any suggested mitigation.

For non-sensitive hardware design improvements (routing, silkscreen, BOM corrections), standard GitHub issues or pull requests are welcome.

## Security & Hardware Hygiene Guidelines

- **No committed secrets**: Never commit Wi-Fi SSIDs/passwords, TLS certificates, flash-encryption keys, secure-boot signing keys, or API tokens in `sdkconfig`, C source files, or `.env` files.
- **USB power safety**: Do not connect multiple USB ports (`J3` Type-C, `J4` Mini-B, `J5` Micro-AB) simultaneously. All three connectors share `VBUS`, `USB_DP`, and `USB_DN`.
- **Pre-fabrication verification**: Always run KiCad ERC and DRC and verify BOM component values and footprint compatibility before ordering PCBs or soldering.
