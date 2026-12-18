# LineageOS 24.0 UNOFFICIAL — Samsung Galaxy M32 4G (India)

This repository hosts unofficial LineageOS 24.0 (Android 17) full OTA packages for the Samsung Galaxy M32 4G **SM-M325F (`m32dd`)**. It is not affiliated with the official LineageOS project.

## Downloads and documentation

- [Latest release](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/latest) — download the ROM ZIP and its SHA-256 checksum.
- [OrangeFox Recovery](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest) — the recovery required by this release
- [All releases](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases) — browse previous builds and their release notes.
- [Installation guide](INSTALL.md) — install OrangeFox, then sideload the India ROM.
- [Optional Google Apps](GAPPS.md) — download and installation instructions.
- [Changelog](CHANGELOG.md) — build changes, validation notes, and known issues.

## Compatibility

Check your exact model number before flashing. The **SM-M325FV (EU)** has its own [release channel](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/releases/latest). Both variants can report `m32` in recovery, so ZIP acceptance does not establish compatibility. Back up your data before installing and never relock the bootloader while running custom firmware.

The [OrangeFox recovery port](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest) is shared between both Galaxy M32 4G models and is required for this release. Use the latest OrangeFox release: the 2026-12-18 India recovery build includes the runtime Android security-patch reader needed for December 2026 and newer ROMs (older builds, including the 2026-12-10 release, use a baked patch level and may not show the PIN prompt). Do not use TWRP, the older community OrangeFox build, a separate vbmeta disabler, or a multidisabler. The [India installation guide](INSTALL.md) documents the OrangeFox installation path.

## Credits

Device trees: [samsung-mt6768-aosp](https://github.com/samsung-mt6768-aosp). Recovery: [OrangeFox Recovery Project](https://gitlab.com/OrangeFox) and TeamWin. Thanks to Mujammil for the earlier TWRP port, and to Loki for testing the India builds.
