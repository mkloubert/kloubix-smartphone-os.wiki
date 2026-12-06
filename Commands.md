# Commands

Back to [Home](Home).

## `./fp5` (on the Mac)

| Command | What it does | Example |
|---|---|---|
| `help` | Shows the help | `./fp5 help` |
| `doctor` | Checks Docker, fastboot, free space, `fp5.conf`, the SSH public key file and, if a phone is in fastboot mode, its product and unlock state | `./fp5 doctor` |
| `build` | Builds the encrypted image. Options: `--phase <1\|2\|3>`, `--wifi-ssid <ssid>`, `--rebuild-builder` | `./fp5 build --phase 1 --wifi-ssid "MyWifi"` |
| `flash` | Writes the image with fastboot. Asks you to type `FP5` | `./fp5 flash fp5-phase1-20261206-1320` |
| `flash --boot-only` | Writes only the boot partition. Asks you to type `BOOT` | `./fp5 flash --boot-only <prefix>.boot.img` |
| `unlock` | Unlocks the encrypted phone over SSH on the USB network while it waits for the passphrase (dropbear in the initramfs, port 2222). `--shell` opens a shell in the initramfs | `./fp5 unlock` |
| `ssh` | Connects over the USB network | `./fp5 ssh` |
| `flutter-deploy` | Builds a Flutter app for arm64 and copies it to the phone. `--no-run` does not start it | `./fp5 flutter-deploy ~/myapp --no-run` |
| `vnc` | Shows the phone screen over an SSH tunnel. `--no-open` opens no viewer. Stop with Ctrl-C | `./fp5 vnc --no-open` |
| `restore-android` | Shows how to go back to Android. Writes nothing | `./fp5 restore-android` |
| `test` | Runs the tests. `--integration <name>` runs one integration test (`rootfs`, `image`, `flutter_smoke`, `build`) | `./fp5 test --integration rootfs` |

## `fp5-phase` (on the phone, with sudo)

| Command | What it does | Example |
|---|---|---|
| `fp5-phase <1\|2\|3>` | Installs the packages and files of all phases up to this one | `sudo fp5-phase 2` |
| `fp5-phase 3 --with-sdk` | Also clones the Flutter SDK into `~/flutter` | `sudo fp5-phase 3 --with-sdk` |

Other options: `--root DIR` uses another root directory instead of `/`; `--no-apt` skips apt. `--with-sdk` works only with phase 3.

## `desk` (on the phone, normal user)

| Command | What it does | Example |
|---|---|---|
| `desk start` | Starts Phosh | `desk start` |
| `desk stop` | Back to the console. Works inside Phosh too | `desk stop` |
| `desk restart` | Restarts Phosh. Use SSH or the console, not Phosh | `desk restart` |
| `desk status` | Shows the state | `desk status` |
| `desk enable-autostart` | Starts Phosh at boot (uses sudo itself) | `desk enable-autostart` |
| `desk disable-autostart` | Starts the console at boot | `desk disable-autostart` |
| `desk vnc on` | Starts wayvnc on `127.0.0.1:5900`. Phosh must run | `desk vnc on` |
| `desk vnc off` | Stops wayvnc | `desk vnc off` |
| `desk vnc status` | Shows `on` or `off` | `desk vnc status` |

## `fp5-ssh-wlan` (on the phone, with sudo)

| Command | What it does | Example |
|---|---|---|
| `on` | Opens SSH (port 22) on `wlan0`. `--root DIR` uses another root directory | `sudo fp5-ssh-wlan on` |
| `off` | Closes it again (default) | `sudo fp5-ssh-wlan off` |
| `status` | Shows the state | `sudo fp5-ssh-wlan status` |

## `fp5-sdcard` (on the phone, with sudo)

| Command | What it does | Example |
|---|---|---|
| `status` | Shows the SD card state. `--root DIR` uses another root directory | `sudo fp5-sdcard status` |
| `encrypt` | Erases and encrypts the SD card (LUKS2). Type `ERASE`. Asks for a backup passphrase (at least 8 characters, twice). The key file is on the phone: after re-flashing, only the backup passphrase opens the card. Mounted at `/media/sdcard` after boot. `--device /dev/mmcblkN` picks the card | `sudo fp5-sdcard encrypt` |
