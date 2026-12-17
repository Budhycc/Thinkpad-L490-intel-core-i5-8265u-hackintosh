# OpenCore 1.0.8 EFI — Lenovo ThinkPad L490 (macOS Sequoia)

## Struktur Folder
- `EFI/` — Folder EFI OpenCore 1.0.8 siap pakai untuk ThinkPad L490 (macOS Sequoia).
- `.gitignore` — Mengabaikan `Downloads/`, `Examples/`, `com.apple.recovery.boot/`, file log OpenCore, dan metadata OS/editor.
- `com.apple.recovery.boot/` — Image recovery macOS (copy bersama `EFI/` ke USB installer; diabaikan Git).
- `Examples/` — 2 repo EFI contoh (`EFI-Opencore-Thinkpad-L490`, `Thinkpad-L490-hackintosh`; diabaikan Git).
- `Downloads/` — Arsip `.zip` (`Archives/`) dan hasil ekstrak (`Extracted/`; diabaikan Git).

## Kext & Komponen Utama
| Komponen | Kext / Driver | Versi |
| --- | --- | --- |
| Bootloader | OpenCore | `1.0.8` |
| Core & SMC | `Lilu.kext`, `VirtualSMC.kext` (+ `SMCProcessor`, `SMCSuperIO`, `SMCBatteryManager`, `SMCLightSensor`) | `1.7.2` / `1.3.8` |
| Graphics | `WhateverGreen.kext` | `1.7.1` |
| Audio | `AppleALC.kext` (`layout-id = 11`) | `1.9.8` |
| Ethernet | `IntelMausi.kext` | `1.0.8` |
| Wi-Fi | `itlwm.kext` (dengan **HeliPort.app**) | `2.3.0` |
| Bluetooth | `IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext`, `BlueToolFixup.kext` | `2.4.0` / `2.7.2` |
| Input (PS/2 & SMBus) | `VoodooPS2Controller.kext`, `VoodooSMBus.kext`, `VoodooRMI.kext` (`RMISMBus.kext`) | `2.3.7` / `2.2` / `1.4.3` |
| USB & ThinkPad | `USBToolBox.kext`, `UTBDefault.kext`, `ECEnabler.kext`, `BrightnessKeys.kext`, `YogaSMC.kext` | `1.2.0` / `1.0.6` / `1.0.3` |

## Cara Pakai (USB Installer)
1. Format flashdisk ke **FAT32** (GPT).
2. Salin folder `EFI/` dan `com.apple.recovery.boot/` ke root flashdisk.
3. Boot dari flashdisk (tekan `F12` saat logo Lenovo muncul).
4. Pilih `Reset NVRAM` jika sebelumnya pernah mencoba EFI lain, lalu lanjutkan ke installer macOS Sequoia.

## Spesifikasi Mesin yang Terdeteksi
- **Model**: Lenovo ThinkPad L490 (`20Q6SA1701`, BIOS `R0ZET60W (1.38)`)
- **CPU**: Intel Core i5-8265U (Whiskey Lake-U)
- **GPU**: Intel UHD Graphics 620 (`8086:3ea0`)
- **Audio**: Realtek ALC257 (`layout-id = 11`; alternatif `99`)
- **Ethernet**: Intel I219-V (`8086:15be`) -> `IntelMausi.kext`
- **Wi-Fi**: Intel Wireless-AC 9260 (`8086:2526`) -> `itlwm.kext` v2.3.0 (+ aplikasi **HeliPort** di macOS)
- **Bluetooth**: Intel Bluetooth -> `IntelBluetoothFirmware.kext` + `IntelBTPatcher.kext` + `BlueToolFixup.kext`
- **TouchPad & TrackPoint**: Elan SMBus (`00:1f.4`, `9-0015`) -> `VoodooSMBus.kext` + `VoodooRMI.kext` (`RMISMBus.kext`)
- **Keyboard**: PS/2 -> `VoodooPS2Controller.kext`
- **Storage**: ADATA SU650 SATA SSD
- **SMBIOS**: `MacBookPro15,2` (`SecureBootModel = Disabled`)

## Pengaturan BIOS yang Disarankan
- **Security -> Secure Boot**: `Disabled`
- **Security -> Security Chip / TPM**: `Disabled` (atau `Discrete/Firmware` nonaktif jika bermasalah)
- **Security -> Intel SGX**: `Disabled`
- **Config -> Thunderbolt / USB**: Pastikan USB & xHCI Hand-off aktif
- **Startup -> UEFI/Legacy Boot**: `UEFI Only`

## Catatan Pasca-Install
1. **Wi-Fi (macOS Sequoia)**: `AirportItlwm` tidak berjalan native di Sequoia, jadi EFI ini memakai `itlwm.kext`. Setelah masuk macOS, install aplikasi **HeliPort.app** untuk menyambungkan Wi-Fi.
2. **Audio**: `layout-id` diset ke `11` (`0b000000`). Jika mic/jack 3.5mm kurang cocok, bisa ubah ke `99` (`63000000`) di `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x1f,0x3)`.
3. **Serial / iCloud**: Sebelum login Apple ID / iCloud, disarankan generate ulang `SystemSerialNumber`, `MLB`, dan `SystemUUID` untuk `MacBookPro15,2` menggunakan `GenSMBIOS`.
4. **Verbose Boot**: Jika instalasi sudah stabil, hapus `-v debug=0x100 keepsyms=1` dari `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args`.
