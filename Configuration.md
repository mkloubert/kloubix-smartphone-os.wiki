# Configuration

Back to [Home](Home).

Copy `config/fp5.conf.example` to `fp5.conf` in the project folder. Use another path with the `FP5_CONFIG` environment variable.

| Key | Default | Meaning |
|---|---|---|
| `FP5_USER` | none (required) | User name on the phone (UID 1000). Lower-case letters, digits, `_`, `-`. Not `root` |
| `FP5_SSH_PUBKEY_FILE` | `~/.ssh/id_ed25519.pub` | Public SSH key (the `.pub` file). The file must exist. A private key is refused |
| `FP5_HOSTNAME` | `fp5` | Host name of the phone |
| `FP5_KERNEL` | `6.18` | Kernel: `6.18` (from Mobian staging), `6.12` (very slow screen) or `7.3` (not tested). Only this one kernel is installed |
| `FP5_IMAGE_SIZE` | `6G` | Size of the image |
| `FP5_LOCALE` | `de_DE.UTF-8` | System language |
| `FP5_TIMEZONE` | `Europe/Berlin` | Time zone |
| `FP5_KEYMAP` | `de` | Keyboard layout |
| `FP5_OUT` | `./out` | Folder for the built images and the `known_hosts` file of the phone |
| `FP5_FLUTTER_CHANNEL` | `stable` | Flutter channel |
| `FP5_HOST` | `10.66.0.1` | Address of the phone on the USB network |
| `FP5_VNC_LOCAL_PORT` | `5901` | Local port of the VNC tunnel (not 5900: macOS Screen Sharing may use it) |
