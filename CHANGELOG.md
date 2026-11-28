# Changelog — Galaxy M32 4G (SM-M325F, India)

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
