# PiOpsOS

> An always-resettable Raspberry Pi OS — enabling immutable, Infrastructure-as-Code (IaC) workflows without ever re-flashing an SD card.

---

## 🎯 Use Case

PiOpsOS is a Raspberry Pi operating system built for **repeatable, automated testing** and **immutable infrastructure**.

Traditional Pi provisioning requires re-flashing the SD card every time you want to test a new configuration. PiOpsOS eliminates this: your Raspberry Pi boots into a pristine, fully-customized base system, then uses a writable overlay to absorb all changes — package installs, config edits, log files, you name it. When you're done testing, a single command wipes the overlay and restores the Pi to its exact customized baseline state. No physical access needed. No SD card swaps.

This is the foundation of PiOps: applying enterprise-grade DevOps (build → test → destroy → repeat) to small Raspberry Pi clusters.

### What you can do with PiOpsOS

1. **Write and test IaC scripts** (Ansible, shell, etc.) on real hardware
2. **Iterate quickly** — break things, reset, try again, all over SSH
3. **Version your Pi image** — the generated `.img` file is reproducible and commitable
4. **Run A/B boot** — two identical boot partitions for safe rolling updates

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
| p1        | `boot_a`   | 512 MB | FAT32      | Boot partition A (kernel, firmware, boot config)     |
| p2        | `boot_b`   | 512 MB | FAT32      | Boot partition B (mirror of A, used for recovery)    |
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
│      → base rootfs mounted READ-ONLY                                            │
│    • boot_b (p2): same root, PLUS overlayroot=…dev=p4                           │
│      → base rootfs + overlayroot mounts p4 as writable overlay                  │
│                                                                                 │
│ 4. System boots normally with all changes in the overlay (p4)                   │
│                                                                                 │
│ 5. To reset: run sudo /boot/boot_to_recovery                                    │
│    → resets tryboot flag, wipes p4, reboots into boot_a                         │
│    → Pi is back to its pristine customized state                                │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Key mechanisms

- **overlayroot**: A Debian package that overlays the root filesystem with a writable layer (from p4). The base rootfs (p3) is always mounted read-only. All changes — packages, config files, logs — go into the overlay.
- **autoboot.txt with tryboot**: Controls which boot partition (A or B) gets mounted. The script `reset-overlay.sh` writes `tryboot_a_b=1` with a `[tryboot]` conditional section — if boot B succeeds, the next boot uses B normally; if boot B fails, the Pi auto-rolls back to A. This is the hardware-managed Raspberry Pi `tryboot` mechanism.
- **A/B boot with sync**: Both boot partitions carry identical kernels and firmware. When resetting, boot files are synced so nothing is ever out of date.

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
5. Configures `autoboot.txt` with tryboot: `tryboot_a_b=1` with `[tryboot]` fallback to partition A
6. Reboots into boot_b with overlayroot active

### Factory reset

```bash
# Wipe overlay and restore to pristine state (reboots into boot_a)
sudo /boot/boot_to_recovery
```

This:
1. Calls `reboot "0 tryboot"` to disable tryboot and force a clean reboot
2. The `reset-overlay.sh` script (executed on boot via `systemd.run=` in cmdline.txt) then:
   - Wipes partition p4 (overlay) with `mkfs.ext4`
   - Sets `boot_partition=1` in `autoboot.txt`
   - Reboots — Pi returns to its fully customized baseline on partition A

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

#### Idempotent testing loop

```bash
# Test your playbook
ansible-playbook site.yml --inventory ./inventory

# Break something on purpose
apt install neofetch

# Reset to pristine state
sudo /boot/boot_to_recovery
# Wait for reboot, then test again
```

---

## 📁 Repository Files

| File | Description |
|------|-------------|
| `create_epicPiOS` | Main image builder — downloads OS images, creates 4-partition layout, configures boot, overlayroot, and cloud-init |
| `boot_to_recovery` | Factory reset: calls `reboot "0 tryboot"` to disable tryboot and trigger a clean reboot (reset-overlay.sh handles the actual wipe) |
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
