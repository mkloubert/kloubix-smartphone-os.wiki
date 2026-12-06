# Flashing and Recovery

Back to [Home](Home).

## Unlock the bootloader (once)

WARNING: This erases all data on the phone. Back up first.

1. Get an unlock code from Fairphone (IMEI 1 and serial number): https://support.fairphone.com/hc/en-us/articles/10492476238865
2. Settings, About phone, tap "Build number" 7 times.
3. In developer options, switch on "OEM unlocking". Type the unlock code on the phone when it asks.
4. Switch off the phone. Hold power + volume down (fastboot mode).
5. On the Mac: `fastboot flashing unlock`. Confirm with the volume and power keys.
6. Check (optional): `fastboot oem device-info` shows "Device unlocked: true".

Do NOT run `fastboot flashing unlock_critical`.

## Fastboot mode

Enter fastboot mode: switch the phone off, then hold power + volume down. In the unlock screen, the volume keys and the power key confirm (see above).

## Flash

| Command | Writes |
|---|---|
| `./fp5 flash <prefix>` | `boot`, `userdata`, erases `dtbo`, reboots. Erases all data. Type `FP5` |
| `./fp5 flash --boot-only <prefix>.boot.img` | Only `boot`. Type `BOOT` |

- Use one phone only, or set `ANDROID_SERIAL`.
- The command checks for product FP5 and an unlocked bootloader.
- If a step fails, the phone stays in fastboot. Run the same command again.
- Each new image makes new SSH host keys. `./fp5` keeps the phone's host key in its own file `out/known_hosts` (in `FP5_OUT`). A full `./fp5 flash <prefix>` removes the old entry for `FP5_HOST`. `--boot-only` keeps it.

## Rescue

As long as the phone reaches fastboot mode (power + volume down), you can re-flash. Run `./fp5 flash --boot-only <prefix>.boot.img` or the full `./fp5 flash <prefix>`.

- The `.boot.img` for `--boot-only` must come from the same build as the flashed rootfs. Its initramfs knows the LUKS UUID of that build. A boot image of another build cannot open the encrypted data.
- After kernel updates on the phone, this boot image may be older than the kernel modules on the phone. Then some drivers (for example Wi-Fi) may not load. Use it only to start the phone, then reinstall the kernel package (for example `sudo apt install --reinstall linux-image-6.12-sc7280`) so the Mobian hook writes a matching boot partition (not yet tested on the device).

## A/B slots

`./fp5 flash` writes `boot` of the active slot only. The other slot holds Android's boot image, which cannot open the encrypted data. Do not switch slots to recover.

## Never lock the bootloader

WARNING: Never run `fastboot flashing lock` while Linux is installed. The phone may not start again.

## Back to Android

Run `./fp5 restore-android`. It shows the steps and writes nothing: get the official Fairphone 5 factory image (https://support.fairphone.com), boot into fastboot mode, run its flash script, let Android start once. Lock the bootloader only after Android has booted once (optional).
