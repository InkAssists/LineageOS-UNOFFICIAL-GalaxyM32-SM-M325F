# LineageOS 24.0 UNOFFICIAL — Galaxy M32 4G (SM-M325F, India)

Unofficial Android 17 build for **SM-M325F (`m32dd`) only**. Do not flash on the EU SM-M325FV. Recovery may accept either ZIP because they share the `m32` device assertion. That is not a compatibility check.

## Downloads

[GitHub Releases](../../releases) · [Flash instructions](INSTALL.md) · [Changelog](CHANGELOG.md)

2026-11-27 · Build incremental `1795793320` · Security patch `2026-11-01`

Back up your data off-device before unlocking or formatting. Never relock the bootloader while running custom firmware. Do not rely on this build for critical calls or dual-SIM service.

## What's working

The 2026-11-27 build booted on SM-M325F with both SIMs loaded and in service. LTE IMS registration was observed on both slots at different times. Playback, AudioFX, voice recording, and video recording with both cameras were tested on the previous build.

## Known issues

- **Dual SIM:** Reliable SIM slot 1 detection across reboots, dual-SIM calling, and mobile data have not been confirmed.
- **Call audio:** Local voice feedback and inconsistent outgoing audio may occur. See the changelog for details.
- **KernelSU:** Not included as a supported feature; aftermarket compatibility has not been tested.

Other features are not covered by this test report. When reporting a problem, include your exact model, build incremental, and reproduction steps. Remove phone numbers, SIM identifiers, and other private data before posting logs publicly.

## Credits

Device trees: [samsung-mt6768-aosp](https://github.com/samsung-mt6768-aosp). TWRP: Mujammil. Thanks to Loki for testing the India build.
