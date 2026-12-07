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
| No on-screen keyboard on the console | Use SSH over USB or a Bluetooth keyboard (USB keyboards on the phone do not work: the port is USB device only) |
| Phosh is very slow, many `kickoff timeout` lines in `sudo journalctl -k` | Kernel 6.12. Move to 6.18 (see the guide, section 8) |
| No USB with kernel 6.18 (Mac sees nothing, `/sys/class/udc/*/state` is `not attached`) | `dr_mode` in the DTB is not `peripheral`. Unlock on the screen and log in over Wi-Fi (`fp5-ssh-wlan on` must be set) or on the console. Run `sudo fp5-dtb-usb`, then `sudo /etc/kernel/postinst.d/zz-qcom-bootimg $(uname -r)`, then restart |
| No sound from the speaker | Needs kernel 7.3. Check `cat /proc/asound/cards` (`Fairphone 5`), the firmware (`find /lib/firmware -iname 'aw88261*'`, else `sudo droid-juicer` while 7.3 runs, then restart), the routing (`sudo fp5-audio-route`) and `wpctl status` (`Built-in Audio Pro` with `*`; only `Dummy Output` means the WirePlumber rule is missing: `sudo fp5-phase "$(cat /etc/fp5-phase)"`). See the guide, section 8, "Sound" |
| USB stops working some minutes after boot with kernel 6.18 (`dmesg` shows `remote wakeup not configured`, `/sys/class/udc/*/state` stays `default`) | Known problem, cause not found yet. Log in over Wi-Fi and run: `echo a600000.usb \| sudo tee /sys/bus/platform/drivers/dwc3-qcom/unbind`, wait 2 s, `echo a600000.usb \| sudo tee /sys/bus/platform/drivers/dwc3-qcom/bind`, then `echo a600000.usb \| sudo tee /sys/kernel/config/usb_gadget/g1/UDC` |
| No touch or no USB at the unlock screen with kernel 6.18 | The module list `fp5-usb-touch` is missing in the initramfs. Copy the new `device/` files to the phone (guide, section 8, "Move a phone from kernel 6.12 to 6.18", steps 1 and 2), then `sudo update-initramfs -u` |
| Wrong screen scale in Phosh | Find the output name (`wlr-randr` is not installed by default: `sudo apt install wlr-randr`; or use `journalctl -b -u phosh`). If not `DSI-1`, change `phoc.ini` |
| Ctrl-C during build | First press stops cleanly, second kills hard |
