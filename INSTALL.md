# First install — LineageOS 24.0 for Galaxy M32 4G, India SKU (SM-M325F)

Download the ROM ZIP and its SHA-256 file from the [latest India release](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/latest) and verify the checksum before flashing.

Do **not** use the `m32` zip on this phone. Both packages pass the same assert, so a
wrong-SKU zip will not be rejected — it will install and then boot-loop on mismatched
dtbo/vbmeta.

Preconditions: bootloader unlocked, TWRP 3.6.11 running, USB debugging works in TWRP
(`adb devices` must show the device in state `recovery`, not `device`).

---

## 0. Sanity checks

```
adb devices -l
adb shell getprop ro.boot.bootloader
```

Note: `model:` reported by TWRP is not a reliable SKU indicator — confirm SM-M325F in stock Settings, on the device label, or in Download Mode. Verify the ZIP hash separately.

## 1. Initialise the device for custom ROMs (first time only)

This is the step that has to happen once, while a Samsung stock system is still on
the phone. It disables the auto-restore of stock recovery and Samsung's security
services that otherwise fight the custom ROM. Skip it if the phone already ran a
custom ROM before.

Before starting, back up your data off-device. Bootloader unlocking and Format Data erase user data. This guide documents the TWRP installation path. Galaxy M32 4G recovery builds can be shared, but use firmware and a vbmeta setup appropriate to your model and installation path. Never relock the bootloader while running a custom ROM.

Check whether your TWRP already ships the installer:

```
adb shell which multidisabler
```

**If it prints a path** (Mujammil's TWRP does):

```
adb shell multidisabler
```

**If it prints nothing**, flash the zip instead:

```
adb push multidisabler-samsung-3.1.zip /tmp/
adb shell twrp install /tmp/multidisabler-samsung-3.1.zip
```

Either way you must see the script finish without errors. Reboot to recovery once
afterwards (`adb reboot recovery`) so /data is usable again.

## 2. Format data (required for a clean install)

```
adb shell twrp format data
```

Use `format data`, **not** `wipe data` — a plain wipe leaves /data/media and the
encryption metadata in place, and the new ROM will fail to boot.

Everything in `/data` and `/sdcard` is gone after this step. Copy photos and downloads
off the phone first. Nothing you push before this step survives it.

## 3. Prepare the ROM ZIP

Use a microSD card readable in TWRP for the verified ROM ZIP. Do not stage it in
`/data/local/tmp` after formatting: creating that directory from recovery can prevent
an encrypted clean install from booting.

## 4. Install

In TWRP, choose **Install → Select Storage**, select the microSD card and choose the ROM ZIP.

Expected tail of the output:

```
Patching system image unconditionally...
Patching vendor image unconditionally...
Patching product image unconditionally...
Patching odm image unconditionally...
Patching firmware images...
script succeeded: result was [1.000000]
```

## 5. Reboot

If you want Google Apps, follow the [optional GApps guide](GAPPS.md) **before the first system boot**.

```
adb shell sync
adb shell twrp reboot
```

First boot takes about 5 minutes and adb is not available during it. Leave the phone
alone until the setup wizard appears.

## 6. Verify the installed build

After setup, re-enable USB debugging and compare `adb shell getprop ro.build.version.incremental` with the build ID in the release notes. A successful TWRP install message alone does not prove the new build booted.
