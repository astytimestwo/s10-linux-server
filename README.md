# Old phone, new Linux home server: postmarketOS on a Galaxy S10

An old Samsung Galaxy S10 (SM-G973F, Exynos 9820, 8 GB RAM) running real Linux instead of Android, as a silent home server that is always on. It draws roughly 2 W (an estimate, not measured). It boots [Nura](https://nura.eco) (the renamed postmarketOS, with Alpine Linux underneath) on a patched 4.14 kernel. The screen stays black, and everything is reached over SSH and the network.

This is not Termux and not a chroot inside Android. Android is gone.

This repo has everything it took: the patches that made an abandoned port boot again, a second kernel round that fixed what a server needs, the configs and scripts running on the phone, a rule-based way to let AI coding agents use root, and notes on every problem hit along the way.

> **Status (11 Nov 2026):** set up on 7–8 Nov 2026 and running since. Tested so far: recovery from reboots (watchdog-triggered and manual), a simulated 5 GHz Wi-Fi failure (automatic fallback to 2.4 GHz), a kernel swap flashed from the running system, and several quiet nights at ~33 °C. Longer-term reliability is still being measured.

## Is this for you?

You need a **Galaxy S10 (SM-G973F, Exynos)**, a **Windows PC** (the flashing guide uses Odin; on Linux you'd use Heimdall, not covered here) with WSL for building, and comfort with a terminal. Flashing wipes the phone, trips Knox permanently, and may cost you a few evenings in recovery mode. The device port is archived upstream, so a future pmaports change may break it; the patches here are tested against pmaports as of November 2026 and kernel 4.14.316.

## What it does

| Job | How |
|---|---|
| Remote shell + coding agents | SSH (keys only) + tmux; Claude Code runs on the phone and keeps working with the laptop closed |
| Root for the agents, safely | [`gatekeeper/`](gatekeeper/): a rule-based `s10-sudo` that runs a fixed list of safe root commands without a password and refuses the rest |
| Reach it from anywhere | Tailscale (direct connection, no port forwarding) |
| File server | Samba share for Windows Explorer, on a 107 GB ext4 partition (old Android userdata) |
| Download station | aria2 + AriaNg web UI: paste a link from any device, the phone finishes it |
| Audio | [`audio/`](audio/): ALSA loopback → CamillaDSP → USB sound card, locked so nothing can bypass the DSP (crossover) |
| Looking after itself | firewall, hardware watchdog, Wi-Fi watchdog with 5 GHz → 2.4 GHz fallback, temperature logger, vibration signals at boot |

## Hardware status on this kernel

| Works | Doesn't work | Untested |
|---|---|---|
| Wi-Fi 2.4 + 5 GHz (bcmdhd) | Display (panel driver fails, screen stays black) | USB Ethernet adapters (drivers are in the kernel) |
| USB host: sound card, storage | Built-in speaker/mic (no usable ALSA card) | Cameras, modem/SIM, sensors, NFC, Bluetooth |
| Charging with an 80 % cap | USB networking to **Windows** (works from Linux/WSL) | Fast charging |
| Hardware watchdog | nf_tables (left off on purpose, see [kernel v2](docs/kernel-v2.md)) | Sound through a real USB sound card with the DSP in the path |
| Vibration motor, rear flash LED | Loadable kernel modules (everything is built in) | |
| Thermal throttling (holds 83 °C under full load) | | |
| Since kernel v2: ALSA loopback, overlayfs, unprivileged user namespaces, multi-port firewall rules, a truthful load average | | |

Details and numbers: [docs/hardware-and-results.md](docs/hardware-and-results.md).

## ⚠ Safety

A lithium battery on a charger 24/7 deserves some care:
- Keep the phone uncovered with air around it, not in a drawer or on a heater. Idle it runs ~30 °C; a sustained full load reaches 83 °C at the CPU.
- Use the 80 % charge cap (in `s10-tune.start`); sitting at 100 % is what makes batteries swell.
- If the back starts to bulge, the battery is swelling: unplug it and stop using it.

## Repo layout

```
pmaports-patches/   5 patches on top of pmaports: 4 to make the port boot, 1 for kernel v2
rootfs/             files as they sit on the phone (etc/, usr/local/, home/user/)
gatekeeper/         s10-sudo: rule-based root access for agents, with its test suite
audio/              the audio path and its lock (device rule, CamillaDSP service, owner tools)
agents/             the notes file every AI agent on the phone reads (CLAUDE.md)
scripts/            helpers: partition backup, aria2 install, SSH over USB via WSL, boot image repack
docs/               build + flash, kernel v2, setup, services, agents, problems and fixes, results
```

## Read next

1. [docs/build-and-flash.md](docs/build-and-flash.md): building the image with pmbootstrap and flashing it with Odin + TWRP
2. [docs/setup.md](docs/setup.md): first boot without a screen, Wi-Fi, storage, firewall, watchdog
3. [docs/kernel-v2.md](docs/kernel-v2.md): the second kernel: loopback, user namespaces, a load average of 11 explained and fixed, and swapping a kernel from the running system
4. [docs/services.md](docs/services.md): Tailscale, Samba, aria2, Claude Code, audio
5. [docs/agents.md](docs/agents.md): running AI coding agents on it: root through a gatekeeper, a shared notes file, what went wrong first
6. [docs/problems-and-fixes.md](docs/problems-and-fixes.md): bootloops, a firewall lockout, a 3-minute boot, "connected but unreachable" Wi-Fi, Spotify blocking librespot, and more
7. [docs/hardware-and-results.md](docs/hardware-and-results.md): what works, thermals, storage and network speed

## Glossary

- **postmarketOS / Nura**: a Linux distribution for phones (Nura is its new name); based on Alpine Linux.
- **pmaports / pmbootstrap**: postmarketOS's package recipes, and the tool that builds an image from them.
- **Downstream kernel**: the phone maker's (here LineageOS's) old Android kernel, as opposed to mainline Linux.
- **Odin**: Samsung's Windows flashing tool. **Download mode**: the bootloader mode Odin talks to.
- **TWRP**: a custom recovery (a tiny Linux with a touchscreen UI) used for backups and writing partitions.
- **vbmeta**: Android Verified Boot data; flashing a "verification disabled" one lets the phone boot a custom kernel.
- **Knox**: Samsung's security flag; unlocking trips it permanently (Samsung Pay etc. stop working forever).
- **OpenRC**: the init system (starts services). **doas / sudo**: run a command as root. **musl**: Alpine's C library (glibc binaries don't run).
- **BSSID**: the hardware address of one Wi-Fi access point/band. **pstore**: kernel logs kept in RAM across a reboot.
- **ALSA loopback**: a virtual sound card; what is played into one side can be recorded from the other ("virtual cable").
- **TEE / TrustZone**: the processor's "secure world"; Samsung's driver for it is `tzdev`.

## Credits

- [postmarketOS / Nura](https://nura.eco) and the original `samsung-beyond1lte-downstream` port maintainers
- LineageOS for the Exynos 9820 kernel the port is based on
- TWRP, Tailscale, aria2 + AriaNg, CamillaDSP, Samba

## License

MIT for everything written here (see [LICENSE](LICENSE)). The files in `pmaports-patches/` modify pmaports and the Linux kernel and fall under those projects' licenses (the kernel patches are GPL-2.0).
