# Changelog — Galaxy M32 4G (SM-M325F, India)

## [lineage-24.0-20261207](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/tag/lineage-24.0-20261207) — 2026-12-07

Unofficial LineageOS 24.0 (Android 17), full OTA for SM-M325F (`m32dd`), build `1796664814`. Android security patch `2026-11-01`. For SM-M325F only.

### Fixed
- Installer consolidation: the full OTA now writes boot, DTBO and all three vbmeta images in addition to the four logical partitions. A failed firmware write now aborts the installation instead of being reported as success; previous India packages attempted these writes without checking the result.
- This release requires [our OrangeFox port](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest). Do not use TWRP, the older community OrangeFox build, a separate vbmeta disabler, or a multidisabler.

### Validation and known issues
- Package contents and checksums were verified before publication. On-device clean installation and a data-preserving update of this exact build on SM-M325F are not yet confirmed; tester validation is pending. If the installation aborts, save the recovery log before rebooting - already-written partitions are not rolled back.
- Intermittent call echo and ringback after answer were reported on preceding builds. Dual-SIM/IMS reliability and intermittent vibration remain unverified.


## [lineage-24.0-20261204](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/tag/lineage-24.0-20261204) — 2026-12-04

Unofficial LineageOS 24.0 (Android 17), full OTA for SM-M325F (`m32dd`), build `1796407877`. Android security patch `2026-11-01`.

### Fixed
- Added missing standard and car-kit Bluetooth SCO output routes for calls.
- PhhIms lets AudioPolicy select the microphone when SCO is active; other IMS calls keep the existing built-in microphone override.

### Validation and known issues
- Both routing changes were verified in the package. The exact ZIP and Bluetooth calls on the India variant have not been tested on-device.
- The preceding India build booted after a clean install. A data-preserving upgrade remains unverified; a userdata metadata-key error previously caused recovery to restart. See the installation guide before upgrading.
- Intermittent call echo and ringback after answer were reported on the preceding build. Dual-SIM/IMS reliability and intermittent vibration remain unverified.


## [lineage-24.0-20261127] — 2026-11-27 (SM-M325F, India)

Unofficial LineageOS 24.0 (Android 17), build incremental `1795793320`,
Android security patch `2026-11-01`. For SM-M325F (`m32dd`) only.

### Fixed
- Prevent an early VoLTE audio packet send failure from stopping the microphone worker before the call is answered. This addresses one cause of missing outgoing audio; it does not fix all call audio issues.

### Verified on device
- The build booted with both SIMs loaded and in service. LTE IMS registration was observed on both slots at different times; reliable dual-SIM calling and mobile data are not confirmed.

### Known issues
- During calls, you may intermittently hear your own voice. On speakerphone it can sound as if it comes from the earpiece. The tester did not hear it in recordings or voice messages.
- Call audio can be inconsistent. SIM slot 1 was detected on the tested boot, but reliable detection across reboots has not been confirmed.
