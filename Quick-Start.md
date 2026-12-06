# Quick Start

Back to [Home](Home). Long version: `docs/guide.md`.

1. Install Docker Desktop (4 CPUs, 20 GB free) and `brew install android-platform-tools`.
2. Back up the phone. Unlock the bootloader (this erases the phone). See [Flashing and Recovery](Flashing-and-Recovery).
3. Copy the config and set `FP5_USER`: `cp config/fp5.conf.example fp5.conf`. See [Configuration](Configuration).
4. Check the Mac: `./fp5 doctor`.
5. Build phase 1: `./fp5 build --phase 1` (or add `--wifi-ssid "MyWifi"`). It asks for the disk passphrase, the user password and, with `--wifi-ssid`, the Wi-Fi password.
6. Put the phone in fastboot mode (power + volume down) and run `./fp5 flash <prefix>`. Type `FP5` to confirm.
7. Start the phone with the USB cable connected. Unlock it from the Mac with `./fp5 unlock`, or type the passphrase in unl0kr on the phone. After the firmware copy, the phone reboots; unlock it each time.
8. Connect: `./fp5 ssh`.
9. For the desktop: `sudo fp5-phase 2` on the phone, then `desk start`. See [Phases](Phases).

WARNING: The passphrase cannot be recovered. If you lose it, the data is lost.
