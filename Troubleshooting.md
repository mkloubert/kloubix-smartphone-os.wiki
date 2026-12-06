# Troubleshooting

Back to [Home](Home).

| Problem | Fix |
|---|---|
| Build says device-mapper device `root` exists | A build was killed hard. Restart Docker Desktop, then build again |
| Phone does not start after flashing | Hold power + volume down. Run `./fp5 flash <prefix>` or `./fp5 flash --boot-only <prefix>.boot.img` (the boot image must come from the same build as the flashed rootfs). Do not switch slots. Last step: `./fp5 restore-android` |
| `./fp5 ssh`: `REMOTE HOST IDENTIFICATION HAS CHANGED` | The phone has new host keys, but the old entry was not removed (for example after flashing with plain fastboot). If you are sure it is your phone: `ssh-keygen -R 10.66.0.1 -f out/known_hosts` (use your `FP5_HOST` and `FP5_OUT`) |
| `desk` autostart is off after `sudo fp5-phase N` | Running a phase again resets it (the hook prints an `INFO` line). Run `desk enable-autostart` again |
| `flash` finds no or several devices | Connect one phone, or set `ANDROID_SERIAL` |
| `flash` says bootloader is locked | `fastboot flashing unlock` (erases the phone) |
| `./fp5 vnc`: wayvnc stopped | On the phone: `journalctl --user -u fp5-wayvnc` |
| macOS Screen Sharing refuses VNC | Use RealVNC Viewer or TigerVNC |
| `flutter-deploy`: rsync missing | `sudo fp5-phase 3` on the phone |
| `./fp5 unlock` cannot connect | Keep the USB cable connected. Wait about 30 seconds after power on. The Mac must get an address from `10.66.0.10` to `10.66.0.20`. `./fp5 unlock --shell` and `/run/fp5-usbnet.log` help with the search |
| Screen stays black instead of unl0kr | Wait a few seconds: unl0kr starts when the display driver is ready. If it stays black, unlock from the Mac with `./fp5 unlock` |
| Mac sees no USB device from the phone in the initramfs | The DSP firmware may be in the initramfs. On the phone: `sudo lsinitramfs /boot/initrd.img-* \| grep fairphone5` must show nothing (hook `fp5-no-dsp-firmware`) |
| `./fp5 ssh`: `Network is unreachable` right after the unlock | The system is still starting. Wait about one minute |
| No on-screen keyboard on the console | Use SSH over USB or a USB-C or Bluetooth keyboard |
| Wrong screen scale in Phosh | Find the output name (`wlr-randr` is not installed by default: `sudo apt install wlr-randr`; or use `journalctl -b -u phosh`). If not `DSI-1`, change `phoc.ini` |
| Ctrl-C during build | First press stops cleanly, second kills hard |
