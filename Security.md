# Security

Back to [Home](Home).

## Encryption

| Item | State |
|---|---|
| Root file system | Encrypted: LUKS2, aes-xts-plain64, 512-bit key, argon2id (256 MiB, 4 threads, 4 iterations) |
| SD card | Encrypted only if you run `fp5-sdcard encrypt` (LUKS2). The key file is on the phone, so after re-flashing only the backup passphrase (at least 8 characters) opens the card |
| Boot partition (kernel, initramfs) | NOT encrypted |
| Bootloader | Unlocked |

- Unlock takes about 1 to 3 seconds (an estimate).
- There is no passphrase recovery. A lost passphrase means lost data.

## Firewall

- nftables: all incoming traffic is dropped by default. Forwarding is dropped.
- Allowed in: loopback, replies to your own traffic, limited ping, IPv6 neighbour discovery, and on `usb0` SSH (22), DNS and DHCP.
- Outgoing traffic is allowed.

## SSH

| Path | Default | Change |
|---|---|---|
| USB (`usb0`) | On | Always on |
| Wi-Fi (`wlan0`) | Off | `sudo fp5-ssh-wlan on` / `off` |

SSH accepts public keys only. No passwords, no root login, 3 tries.

`./fp5 ssh`, `./fp5 vnc` and `./fp5 flutter-deploy` keep host key checking on. They use their own `known_hosts` file in `FP5_OUT`. A full `./fp5 flash` removes the old phone entry, because a new image has new host keys.

## Unlock over SSH (initramfs)

- While the phone waits for the passphrase, dropbear (dropbear-initramfs) runs in the initramfs on port 2222.
- Reachable only over the USB cable (`10.66.0.1`): the initramfs starts no other network (no Wi-Fi).
- Only your SSH key, user `root`. No password logins, no port forwarding.
- Before the unlock, this shell cannot see your data. The initramfs removes the USB network and stops dropbear before the system starts.
- The host key of the initramfs is stored unencrypted in the `boot` partition. A person with the phone could copy it and pretend to be your phone. This is no new risk: with an unlocked bootloader such a person can also flash a changed `boot.img` (see below).

## Passwords

Mobian's PAM settings allow passwords with only 4 characters (for numeric PINs on the lock screen). So a password you set later with `passwd` may be very short. Your password is also used for `sudo`. Choose a strong one.

## VNC

wayvnc listens only on `127.0.0.1:5900` and has no password. Reach it only through `./fp5 vnc` (SSH tunnel). It is not open on Wi-Fi.

## Accepted risk: unlocked bootloader

A person with physical access can write a changed `boot.img` or initramfs and steal your passphrase. Locking the bootloader with your own AVB keys is not planned, because it can make the phone unusable. Never run `fastboot flashing lock` while Linux is installed. See [Flashing and Recovery](Flashing-and-Recovery).
