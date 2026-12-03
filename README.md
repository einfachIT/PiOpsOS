# PiOpsOS

An always-resettable Operating System based on Raspberry Pi OS (Trixie). Inspired by [MagPi](https://magpi.raspberrypi.com/articles/raspberry-pi-recovery-partition), code mainly copied from PJ Evans [GitHub repo](https://github.com/mrpjevans/raspbian_restore).

## TL;DR — Quick Start with Raspberry Pi Imager

**1. Open Raspberry Pi Imager** on your PC/Mac.

**2. Choose OS → Use custom** (or "Other specific OS" → "Custom").

**3. Paste this URL:**
```
https://github.com/einfachIT/PiOpsOS/releases/latest/download/os_list.json
```
This is a **permanent link** that always points to the latest PiOpsOS release. It will be available for use on your Raspberry Pi devices via the Pi Imager.

**4. Select your PiOpsOS flavor:**
- **Server** — Headless, cloud-init ready, factory reset capable
- **Desktop** — Same as Server + desktop environment (GUI)

**5. Write to your SD card** and boot!

> **Note:** After updating the custom OS list, restart Pi Imager for the new images to appear. Releases are not frequent, so this is usually not needed often.

## What is PiOpsOS?

PiOpsOS is a custom Raspberry Pi operating system designed for **DevOps automation** and **Infrastructure as Code**. It allows you to:

1. **Boot a clean OS** — Fresh, unconfigured system every time
2. **Configure automatically** via cloud-init or your scripts (e.g. Ansible)
3. **Test your setup** — Apply IaC, verify with tools like Testinfra
4. **Reset instantly** — Factory reset without re-flashing the SD card
5. **Repeat** — Test different configurations on the same Pi, all via SSH

### Key Features
- **Factory Reset:** Run `sudo /boot/boot_to_recovery restore` to reset your Pi to a clean state — no physical SD card access needed
- **Kernel Hold:** `raspberrypi-kernel` is held to prevent upgrade-induced reset failures (see [issue #27](https://github.com/einfachIT/epicPiOS/issues/27))
- **Cloud-init Ready:** Pre-configured for unattended network and user setup
- **Supports:** Pi 5, Pi 4, Pi 3, Pi Zero 2W (64-bit)

## Important Notes

- **Upgrading the kernel may break the reset capability.** The `raspberrypi-kernel` package is set on hold via `apt-mark hold raspberrypi-kernel`.

## Usage

### Manual Image Download

1. Download the latest images from [GitHub Releases](https://github.com/einfachIT/PiOpsOS/releases)
2. Write to SD card using Raspberry Pi Imager or `dd`
3. Boot your Raspberry Pi
4. Factory reset: `sudo /boot/boot_to_recovery restore`

### Switch Boot Partition

- To boot into recovery: `sudo /boot/boot_to_recovery`
- To boot into normal system: `sudo /boot/boot_to_root`

## Build

Build locally on your workstation:

```bash
cd epicPiOS
# Server image
./epic-server-answers | ./create_epicPiOS
# Desktop image
./epic-desktop-answers | ./create_epicPiOS
```

The resulting image is stored in `./tmp/`.

Full Docker build:

```bash
docker run -t \
  -v /dev:/dev \
  -v $(pwd):/epicPiOS \
  --privileged \
  ubuntu:focal \
  /bin/bash -c 'cd epicPiOS; ./epic-server-answers | ./create_epicPiOS'
```

# Runner check commit
