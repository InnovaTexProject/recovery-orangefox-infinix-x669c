# 🦊 OrangeFox Recovery R12.0 — Infinix HOT 30i (X669C)

> **Developer: ItsFariz(InnovaTex)**
> Custom recovery OrangeFox R12.0 (fox_12.1) untuk **Infinix HOT 30i (X669C)**.
> Kernel di dalam recovery ini adalah **stok kernel 4.19.191** — recovery tidak membawa kernel custom.

---

## 🇮🇩 Bahasa Indonesia

### 📱 Perangkat yang didukung
| Item | Detail |
|---|---|
| Device | Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) |
| SoC | MediaTek Helio G37 (MT6765), arm64-v8a |
| Firmware yang diuji | ROM stok Android 12 (`SP1A.210812.016/250122V1402`, XOS 12) |
| Partisi | A/B slots, recovery-as-boot, partisi 32 MiB |

### 📥 Unduhan (tab Releases)
| File | Fungsi |
|---|---|
| `OrangeFox-R12.0-X669C.img` | Image recovery untuk fastboot flash / fastboot boot |
| `OrangeFox-R12.0-X669C-Flash.zip` | ZIP installer untuk flash dari recovery lain (ada banner + cek device) |

### ✨ Fitur
- Dekripsi `/data` (FBE) dengan PIN/pola perangkat stok
- MTP + ADB di recovery, backup/restore partisi kritis (`boot`, `nvram`, `nvdata`)
- Kernel stok 4.19.191 + DTB stok, Trustonic Keymaster TA stok (`250121V700`)
- Kompatibel dengan root solution modern (Magisk/APatch/KernelSU/SukiSU)

### ⚠️ Status pengujian & bug yang diketahui
- **Hanya diuji penuh di ROM stok** (Android 12). Di custom ROM lain belum diuji — lapor bila ada masalah.
- Installer ZIP adalah build komunitas dengan output banner kustom; bila gagal flash via ZIP, gunakan metode fastboot dengan file `.img`.
- Selalu backup `boot_a`, `boot_b`, `vbmeta`, dan `nvdata`/`nvram` (IMEI) sebelum oprek.

### 🔧 Cara flash
```bash
# via fastboot (dari bootloader)
fastboot flash recovery OrangeFox-R12.0-X669C.img
# atau boot sekali tanpa flash:
fastboot boot OrangeFox-R12.0-X669C.img
```
Atau flash file ZIP-nya dari recovery yang sudah ada (OrangeFox/TWRP).

### 🐞 Lapor bug
Buka **Issues** di repo ini. Sertakan: varian firmware (`ro.build.fingerprint`), langkah reproduksi, dan bila bisa screenshot/log (`dmesg` dari recovery).

### 📚 Sumber kode
- Device tree: folder ini (hasil generate `twrpdtgen` + perbaikan InnovaTexProject untuk X669C)
- Build system: OrangeFox R12.0 (`fox_12.1`), proyek asli di repo `InnovaTexProject/orangefox-infinix-x669c`
- Kernel & DTB: stok dari firmware X669C Android 12

---

## 🇬🇧 English

### 📱 Supported device
| Item | Detail |
|---|---|
| Device | Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) |
| SoC | MediaTek Helio G37 (MT6765), arm64-v8a |
| Tested firmware | Stock Android 12 ROM (`SP1A.210812.016/250122V1402`, XOS 12) |
| Partition layout | A/B slots, recovery-as-boot, 32 MiB partitions |

### 📥 Downloads (Releases tab)
| File | Purpose |
|---|---|
| `OrangeFox-R12.0-X669C.img` | Recovery image for fastboot flash / fastboot boot |
| `OrangeFox-R12.0-X669C-Flash.zip` | Installer ZIP to flash from another recovery (with banner + device checks) |

### ✨ Features
- Stock `/data` (FBE) decryption with device PIN/pattern
- MTP + ADB in recovery, backup/restore of critical partitions (`boot`, `nvram`, `nvdata`)
- Stock 4.19.191 kernel + stock DTB, stock Trustonic Keymaster TA (`250121V700`) inside
- Compatible with modern root solutions (Magisk/APatch/KernelSU/SukiSU)

### ⚠️ Test status & known bugs
- **Fully tested only on the stock ROM** (Android 12). Not yet tested on custom ROMs — please report issues.
- The ZIP installer is a community build with a custom banner output; if ZIP flashing fails, use the fastboot `.img` method.
- Always back up `boot_a`, `boot_b`, `vbmeta`, and `nvdata`/`nvram` (IMEI) before modifying your device.

### 🔧 Flashing
```bash
# via fastboot (from bootloader)
fastboot flash recovery OrangeFox-R12.0-X669C.img
# or boot once without flashing:
fastboot boot OrangeFox-R12.0-X669C.img
```
Or flash the ZIP file from an existing recovery (OrangeFox/TWRP).

### 🐞 Bug reports
Open an **Issue** in this repo. Include: firmware variant (`ro.build.fingerprint`), reproduction steps, and screenshots/logs (`dmesg` from recovery) if possible.

### 📚 Sources
- Device tree: this folder (generated with `twrpdtgen` + InnovaTexProject fixes for X669C)
- Build system: OrangeFox R12.0 (`fox_12.1`), original project in repo `InnovaTexProject/orangefox-infinix-x669c`
- Kernel & DTB: stock from X669C Android 12 firmware

### 📝 Changelog
- **ofrp-x669c-16**: build stabil terverifikasi (boot, sentuh, dekripsi PIN, MTP/ADB); fix dekripsi FBE (Trustonic TA terbaru) + fix Magisk terdeteksi (init tanpa UPX) + tema/resolusi benar.

---

⚠️ **Disclaimer:** Hanya diuji di ROM stok. Gunakan dengan risiko sendiri. **Developer: ItsFariz(InnovaTex)**
