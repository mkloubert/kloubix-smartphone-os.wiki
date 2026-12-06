# Phases

Back to [Home](Home). Package lists: `device/usr/share/fp5/packages/*.list`.

| Phase | Content | How to get it |
|---|---|---|
| 1 | Console base system, Wi-Fi, SSH, firewall, encryption | `./fp5 build --phase 1`, then `./fp5 flash <prefix>` |
| 2 | Phosh desktop, switched with `desk` | `sudo fp5-phase 2` on the phone, or build `--phase 2` |
| 3 | Flutter runtime (includes phase 2) | `sudo fp5-phase 3` on the phone, or build `--phase 3` |

## Phase 1 packages

| Group | Packages |
|---|---|
| Kernel and firmware | `sc7280-support` (kernel and firmware for the Fairphone 5), `mobian-archive-keyring` |
| Disk encryption | `cryptsetup`, `cryptsetup-initramfs`, `initramfs-tools`, `zstd`, `e2fsprogs` (grow the file system); `unl0kr` (passphrase prompt at boot, installed in a second apt run) |
| System | `systemd`, `systemd-sysv`, `systemd-resolved`, `systemd-timesyncd`, `udev`, `dbus`, `libpam-systemd`, `sudo` |
| Language and console | `locales`, `console-setup`, `kbd`, `less`, `nano`, `bash-completion` |
| Network and Wi-Fi | `network-manager` (with `nmtui`), `dnsmasq-base` (DHCP and DNS for the USB network), `wpasupplicant`, `wireless-regdb`, `iw`, `rfkill`, `iproute2`, `iputils-ping`, `curl`, `ca-certificates` |
| Access and security | `openssh-server`, `nftables` (firewall), `apparmor`, `unattended-upgrades` (automatic security updates) |

## Phase 2 packages

`phosh-core` (Phosh shell with Phoc), `gnome-console` (terminal), `firefox-esr` (browser), `fonts-noto-core` (fonts), `polkitd` (permissions), `wayvnc` (remote screen for `./fp5 vnc`).

## Phase 3 packages

| Group | Packages |
|---|---|
| Flutter runtime | `libgtk-3-0t64`, `libblkid1`, `liblzma5`, `libstdc++6`, `libepoxy0`, `libegl1`, `libgles2` |
| Graphics | `mesa-vulkan-drivers`, `libgl1-mesa-dri` |
| Desktop extras | `xdg-desktop-portal-gtk` (file picker), `fonts-noto-color-emoji` |
| Deploy | `rsync` (needed by `./fp5 flutter-deploy`) |

## Flutter SDK on the phone (`--with-sdk`)

`sudo fp5-phase 3 --with-sdk` also installs `git`, `clang`, `cmake`, `ninja-build`, `pkg-config`, `libgtk-3-dev`, `xz-utils` and `unzip`. Then it clones Flutter (stable) to `~/flutter` and adds `~/flutter/bin` to `PATH` in `~/.profile`.

## Notes

- On the phone, apt needs Wi-Fi. Run `sudo apt update` first.
- A new build and flash erases the phone again and asks for a new passphrase and password.
- You may run `sudo fp5-phase N` again. It runs the hooks again: the phase 1 hook makes the console the default and the phase 2 hook disables `phosh.service`. So `desk enable-autostart` is reset; the hooks print an `INFO` line then. Run `desk enable-autostart` again if you want it.
- It also copies the overlay files again. Your own changes to them are lost, for example `/etc/nftables.conf` and `/etc/ssh/sshd_config.d/10-fp5.conf`. Save your changes first.
- Commands: [Commands](Commands). Apps: [Flutter Apps](Flutter-Apps).
