# Changelog — Galaxy M32 4G (SM-M325F, India)

## [lineage-24.0-20261218](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/tag/lineage-24.0-20261218) — 2026-12-18

Unofficial LineageOS 24.0 (Android 17), full OTA for SM-M325F (`m32dd`), build `1797595494`. Android security patch `2026-12-01`. For SM-M325F only.

### Changes since December 10
- **Kernel:** built from the India maintainer's kernel tree (4.14.357, KernelSU-Next + SusFS). Contains the IPv6 UDP cork fix (`d42e21c`) that restores two-way VoLTE call audio and the kernel-side AOD charging-info fix. Source: <https://github.com/rohitgalaxym32-code/android_kernel_samsung_mt6768>, branch `lineage-24.0-ksu-m32`, commit `d42e21c`.
- **Calls:** hanging up an answered incoming VoLTE call now sends the SIP BYE on the outgoing UE-to-P-CSCF flow instead of the server-accepted socket. The P-CSCF accepts it, so the remote party's call ends immediately instead of staying active until they hang up.
- **Shared with the December 15 EU build:** background blur in Quick Settings and the notification shade, Dolby DAP default and AudioFX session handling, display profile selection, dynamic Settings search, proximity handling during calls, mobile-data switch gating, HIDL-only radio probing, and improved VoLTE playback when speech resumes after silence.
- **OrangeFox (separate, not bundled):** use the latest [OrangeFox release](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest). The 2026-12-18 India recovery build includes the runtime Android security-patch reader required for December 2026 and newer ROMs. Older builds up to 2026-12-10 use a baked 2026-11-01 patch level and may not show the PIN prompt on those ROMs.

### Installation
Install from your current recovery; data is kept. If OrangeFox is installed, update to the latest OrangeFox release first. No new download-mode package is needed: `dtbo` and top-level `vbmeta` are unchanged, and the included `m32dd-download-mode-AP.tar` remains the one-time first-install package. Google Apps are not included. The updater writes `boot`, `vbmeta_system` and `vbmeta_vendor` and verifies all nine partitions.

### Testing and known limitations
Host checks passed (signature, installer scope, readback script, SHA-256); the kernel bytes in `boot.img` match the delivered image and the PhhIms BYE fix is present in the APK. This build has not been installed on an SM-M325F yet. The maintainer reported the kernel and call fixes working on his device with the same sources. Vibration does not work; the same failure occurs on the stock firmware of this device. Google Apps are not included.

## [lineage-24.0-20261210](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/tag/lineage-24.0-20261210) — 2026-12-10

Unofficial LineageOS 24.0 (Android 17), full OTA for SM-M325F (`m32dd`), build `1796924143`. Android security patch `2026-11-01`. For SM-M325F only.

### Fixed
- **Installer verifies every partition.** After writing, the updater re-reads `boot`, `dtbo`, `vbmeta`, `vbmeta_system`, `vbmeta_vendor` and the ranges `block_image_update` actually wrote in `system`, `vendor`, `product` and `odm`, and aborts on any mismatch (`E3100`/`E3101`).
- **Native App Zygote:** capability queries are limited to the range the running kernel supports.
- **VoLTE:** an unrelated SIP CANCEL or BYE no longer stops an active call. The INVITE CSeq and a zero Content-Length are serialized as separate headers in the SIP 487 response.
- **AOD:** the short display wake lock used by EU for clock ticks while the display is in doze suspend is now enabled. Commit `5e7d1a0` also sets `config_dozeAlwaysOnEnabled=false` so AOD is opt-in by default, matching EU.

### Changed
- **Top-level `vbmeta` is chain-only and byte-identical across builds.** `dtbo` and `vbmeta` sit in the eMMC region (WP groups 3-15, 24-128 MiB) that the bootloader power-on write-protects (eMMC WP type 2) on every normal and recovery boot. Flash `m32dd-download-mode-AP.tar` once in Samsung Download Mode as a separate AP flash from OrangeFox; every later update installs entirely from OrangeFox.

### Validation and known issues
- Built and host-gated with the same installer and static `vbmeta` as EU; **no on-device validation on SM-M325F yet.**
- Requires [OrangeFox for Galaxy M32](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest) (`2026-12-10-v13`).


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
