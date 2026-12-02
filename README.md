# PiOpsOS

> An always-resettable Raspberry Pi OS — enabling immutable, Infrastructure-as-Code (IaC) workflows without ever re-flashing an SD card.

---

## 🎯 Use Case

PiOpsOS is a Raspberry Pi operating system built for **repeatable, automated testing** and **immutable infrastructure**.

Traditional Pi provisioning requires re-flashing the SD card every time you want to test a new configuration. PiOpsOS eliminates this: your Raspberry Pi boots into a pristine, fully-customized base system, then uses a writable overlay to absorb all changes — package installs, config edits, log files, you name it. When boot B fails (e.g. corrupted config or broken kernel), the hardware tryboot mechanism auto-rolls back to boot A and wipes the overlay on next boot. No physical access needed. No SD card swaps.

This is the foundation of PiOps: applying enterprise-grade DevOps (build → test → destroy → repeat) to small Raspberry Pi clusters.

### What you can do with PiOpsOS

1. **Write and test IaC scripts** (Ansible, shell, etc.) on real hardware
2. **Iterate quickly** — break things, trigger auto-fallback, try again, all over SSH
3. **Version your Pi image** — the generated `.img` file is reproducible and commitable
4. **Run A/B boot with hardware fallback** — two boot partitions, automatic rollback to A if B fails

---

## 🏗️ Architecture

PiOpsOS uses a **4-partition layout** on the storage device (SD card, USB, or NVMe):

```
┌──────────────────────────────────────────────────────────────────┐
│  Storage Device (SD card / USB / NVMe)                           │
├──────────┬──────────┬──────────────┬────────────────────────────┤
│  p1      │  p2      │   p3         │         p4                 │
│  boot_a  │  boot_b  │  rootfs      │    overlay                   │
│  512 MiB │  512 MiB │  4 GiB       │  remaining space             │
│  FAT32   │  FAT32   │  ext4        │    ext4                      │
│          │          │  read-write  │    wiped on reset            │
└──────────┴──────────┴──────────────┴────────────────────────────┘
```

### Partition details

| Partition | Label  | Size   | Filesystem | Purpose                                              |
|-----------|--------|--------|------------|------------------------------------------------------|
| p1        | `boot_a`   | 512 MB | FAT32      | Boot partition A (recovery/fallback — tryboot target) |
| p2        | `boot_b`   | 512 MB | FAT32      | Boot partition B (normal working boot with overlay)  |
| p3        | `rootfs`   | 4 GB   | ext4       | Base root filesystem — your customized OS image      |
| p4        | `overlay`  | free   | ext4       | Writable overlay — all changes land here, wiped on reset |

### Boot flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 1. Raspberry Pi powers on                                                       │
│                                                                                 │
│ 2. /boot/firmware/autoboot.txt is read → determines p1 or p2                    │
│    → contents are mounted as /boot/firmware                                     │
│                                                                                 │
│ 3. kernel cmdline (cmdline.txt) is parsed:                                      │
│    • boot_a (p1): root=/dev/…p3 rootfstype=ext4 ro                              │
│      → base rootfs mounted READ-ONLY (no overlay)                               │
│    • boot_b (p2): same root, PLUS overlayroot=…dev=p4                           │
│      → base rootfs + overlayroot mounts p4 as writable overlay                  │
│                                                                                 │
│ 4. System boots normally with all changes in the overlay (p4)                   │
│                                                                                 │
│ 5. If boot_b fails to boot, the tryboot mechanism                               │
│    → auto-rolls back to boot_a on next power-on                                 │
│    → reset-overlay.sh runs and wipes p4 (overlay)                               │
│    → Pi returns to its fully customized baseline on boot_a                      │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Key mechanisms

- **overlayroot**: A Debian package that overlays the root filesystem with a writable layer (from p4). The base rootfs (p3) is always mounted read-only. All changes — packages, config files, logs — go into the overlay.
- **autoboot.txt with tryboot**: Controls which boot partition gets mounted. The image builder writes `tryboot_a_b=1` with a `[tryboot]` conditional section in `autoboot.txt` — the default boot is partition 2 (boot_b); if boot_b fails, the Pi auto-rolls back to partition 1 (boot_a). This is the hardware-managed Raspberry Pi `tryboot` mechanism.
- **A/B boot with sync**: Both boot partitions carry identical kernels and firmware. When resetting, boot files are synced so nothing is ever out of date.
- **Automatic reset on fallback**: `reset-overlay.sh` is written to boot_a by cloud-init during first boot. It runs on every boot via `systemd.run=` in cmdline.txt. When tryboot fires (boot B failed), it wipes partition p4 with `mkfs.ext4`, sets a systemd drop-in so boot_a continues to mount boot_b as `/boot/firmware`, and reboots the Pi into the clean, fully customized baseline on partition A.

---

## 📦 Building Your Image

You have two options for building a PiOpsOS image.

### Option A: Build on a Raspberry Pi (recommended)

Building directly on a Raspberry Pi is the simplest path — no Docker or special host required.

**Requirements:**
- A Raspberry Pi (any model that supports Raspberry Pi OS Trixie/Bookworm)
- At least one Raspberry Pi OS `.xz` image file (download from [raspberrypi.com](https://www.raspberrypi.com/software/))
- A recovery image (can be the same as the main OS — the builder handles this)
- ~16 GB storage on the build Pi

**Steps:**

```bash
# 1. Install build dependencies
sudo apt update
sudo apt install -y uuid-runtime parted curl unzip kpartx xz-utils fdisk e2fsprogs dosfstools

# 2. Clone this repository
git clone https://github.com/einfachIT/PiOpsOS.git
cd PiOpsOS

# 3. Run the builder (pass two URLs or paths to .xz images)
#    If recovery == main OS, just pass the same file twice
sudo ./create_epicPiOS "path/to/recovery-image.xz" "path/to/main-image.xz"

# 4. The script downloads, extracts, creates the 4-partition layout,
#    configures boot files, overlayroot, and writes the final image.

# 5. The image file is produced in ./tmp/<os-base-name>.restore.img
```

### Option B: Build in Docker on a Linux host

```bash
# Server image
docker run -t -v /dev:/dev -v $(pwd):/PiOpsOS --privileged ubuntu:24.04 \
  /bin/bash -c 'cd PiOpsOS; ./epic-server-answers | ./create_epicPiOS'

# Desktop image
docker run -t -v /dev:/dev -v $(pwd):/PiOpsOS --privileged ubuntu:24.04 \
  /bin/bash -c 'cd PiOpsOS; ./epic-desktop-answers | ./create_epicPiOS'
```

The resulting image is in `./tmp/`.

### Flashing the image

```bash
# Find your device
lsblk

# Flash (replace /dev/sdX with your device!)
export DEVICE=/dev/sdX
sudo dd if=tmp/<image-name>.restore.img of=$DEVICE bs=4M status=progress
sudo sync
```

---

## 🚀 Usage

### First boot

On the Pi's first boot, `cloud-init` reads `/boot/firmware/vendor-data` and:
1. Installs `overlayroot` and `cloud-guest-utils`
2. Copies initramfs files to the boot_b partition (`/boot/b`)
3. Expands the overlay partition (p4) to fill the remaining drive
4. Writes `reset-overlay.sh` to boot_a
5. Configures `autoboot.txt` with tryboot: default `boot_partition=2` (boot_b), `[tryboot]` fallback to `boot_partition=1` (boot_a)
6. Reboots into boot_b (the normal working boot) with overlayroot active

### Automatic reset (on boot B failure)

The only reset mechanism is automatic: if the Pi fails to boot from boot_b, the hardware tryboot mechanism automatically falls back to boot_a on the next power-on. At that point `reset-overlay.sh` runs (invoked via `systemd.run=` in cmdline.txt on every boot), detects that tryboot is active, wipes partition p4 with `mkfs.ext4`, and reboots. The Pi returns to its fully customized baseline on partition A.

This is triggered by:
- A corrupted boot_b partition (broken kernel, missing firmware)
- A broken kernel command line in boot_b
- Any other boot failure that prevents boot_b from starting

### Important Notes

#### Kernel upgrades

Upgrading the kernel (`raspberrypi-kernel`) may break the reset capability. The kernel package is held by default:

```bash
apt-mark hold raspberrypi-kernel
```

If you need a newer kernel, you must update the image using `create_epicPiOS` with the new kernel `.deb` files included.

#### Partition sizes

The default layout creates a ~12 GB image:
- **boot_a**: 512 MB — plenty for kernels and firmware
- **boot_b**: 512 MB — mirror of boot_a
- **rootfs**: 4 GB — base OS + customizations (always read-write in this layout)
- **overlay**: everything remaining — where all changes accumulate

#### Testing loop

```bash
# Test your playbook
ansible-playbook site.yml --inventory ./inventory

# Break something on purpose (e.g. break boot_b)
# Then power-cycle the Pi — it will auto-fallback to boot_a and wipe p4
```

---

## 📁 Repository Files

| File | Description |
|------|-------------|
| `create_epicPiOS` | Main image builder — downloads OS images, creates 4-partition layout, configures boot, overlayroot, and cloud-init |
| `boot_to_recovery` | Helper script — calls `reboot` (used for manual reboot with a log message) |
| `epic-server-answers` | Non-interactive answers for server image build |
| `os_list.json` | List of supported OS images |
| `create_epicPiOS.overlayfs.bak` | Backup of previous image builder version |

---

## 🔗 Related

- **PiOps** — The broader infrastructure framework that uses PiOpsOS as its base image
- **[Epic Ansible Collection](https://github.com/einfachIT/ansible-collection-epic)** — Roles and playbooks for provisioning PiOpsOS nodes
- **[overlayroot](https://wiki.ubuntu.com/overlayroot)** — Debian tool for read-only root with writable overlay

---

## License

See [LICENSE](LICENSE) for details.
