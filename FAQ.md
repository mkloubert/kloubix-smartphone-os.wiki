# FAQ

Back to [Home](Home).

**Is my data encrypted?**
Yes. The root file system is LUKS2. The boot partition is not. See [Security](Security).

**Where is the passphrase reset?**
There is none. If you lose the passphrase, the data is lost.

**Can I always re-flash?**
Yes, as long as the phone reaches fastboot mode (power + volume down). See [Flashing and Recovery](Flashing-and-Recovery).

**Can I go back to Android?**
Yes. Run `./fp5 restore-android` and follow the Fairphone factory image steps. Do not lock the bootloader while Linux is installed.

**Why no calls or audio?**
This project does not set up the modem or audio. It is a minimal system.

**Can I use VNC over Wi-Fi?**
No. wayvnc listens only on `127.0.0.1:5900`. Use `./fp5 vnc` (SSH tunnel).

**Can I use SSH over Wi-Fi?**
Yes, on purpose: `sudo fp5-ssh-wlan on`. It is off by default.

**How do I update?**
On the phone: `sudo apt update && sudo apt full-upgrade`. A kernel update rewrites the boot partition.

**Why is the bootloader unlocked?**
Linux needs it. This is an accepted risk. See [Security](Security).
