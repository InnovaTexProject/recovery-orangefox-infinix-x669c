# 🦊 OrangeFox Recovery R12.0 — Infinix HOT 30i (X669C)

> **Developer: ItsFariz(InnovaTex)**
> Unofficial OrangeFox R12.0 (fox_12.1) for the **Infinix HOT 30i (X669C)**. Stock kernel inside recovery.

## Device
- Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) — MediaTek Helio G37 (MT6765), arm64
- Tested firmware: stock Android 12 (`SP1A.210812.016/250122V1402`, XOS 12)
- A/B slots, recovery-as-boot, 32 MiB partitions

## Downloads (Releases)
| File | Purpose |
|---|---|
| `OrangeFox-R12.0-X669C.img` | Fastboot flash to recovery partition, or `fastboot boot` it directly |
| `SHA256SUMS.txt` | Checksums |

## Features
- Stock `/data` (FBE) decryption with device PIN/pattern
- Touchscreen, MTP, ADB in recovery
- Backup/restore of critical partitions (`boot`, `nvram`, `nvdata`)
- Stock 4.19.191 kernel + stock DTB + stock Trustonic Keymaster TA (`250121V700`) inside

## Changelog
- **ofrp-x669c-16** — first device-verified stable build: boot, touch, PIN decryption, MTP/ADB verified
- Fixed FBE PIN decryption (latest Trustonic TA + stock keymaster/gatekeeper libs)
- Fixed Magisk detection (`system/bin/init` excluded from UPX compression)
- Correct dark theme + 720x1612 resolution; BootHdr v2 (OS 12.0.0, patch 2025-01); WIB timezone preset

## Install
```bash
fastboot flash recovery OrangeFox-R12.0-X669C.img
# or boot once without flashing:
fastboot boot OrangeFox-R12.0-X669C.img
```
The installer ZIP is postponed until single-slot flashing is proven safe — use the `.img` via fastboot for now.

## Known issues
- Tested only on the stock ROM. Always back up `boot_a`, `boot_b`, `vbmeta`, and `nvdata`/`nvram` (IMEI) first.

## Bug reports
Open an Issue with your firmware fingerprint, reproduction steps, and screenshots/logs if possible.

## Sources
- Device tree: this repo (generated with `twrpdtgen` + InnovaTexProject X669C fixes)
- Build system: OrangeFox R12.0 (`fox_12.1`) — original project `InnovaTexProject/orangefox-infinix-x669c`
- Kernel & DTB: stock from X669C Android 12 firmware

⚠️ **Disclaimer:** Tested only on the stock ROM. Use at your own risk. **Developer: ItsFariz(InnovaTex)**
