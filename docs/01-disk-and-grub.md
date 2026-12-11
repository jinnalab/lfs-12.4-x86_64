# 01 — Disk Setup, Kernel Drivers, and Bootloader (GRUB)

## 1. How the 30 GiB Virtual Disk Is Divided

This VM boots in **Legacy BIOS** mode using a modern **GPT** partition layout on the 30 GiB virtual disk (`lfs_1.vhd`). Because GPT disks do not leave empty space after the first sector like older MBR disks do, the bootloader needs its own tiny partition:

| Partition | Type / Code | Size | Purpose |
| :--- | :--- | :--- | :--- |
| Boot partition | `BIOS boot` (`ef02`) | `1 MiB` (sectors `2048–4095`) | Raw unformatted space where GRUB stores its core boot code |
| Root partition (`/`) | `Linux filesystem` (`8300`) | `~29.9 GiB` | Formatted as `ext4` to hold the entire Linux OS |

## 2. Preventing Boot Errors When Drive Names Change (`sdb` to `sda`)

While building LFS from the host system, the virtual disk showed up as the second drive (`/dev/sdb`). When booted on its own inside VirtualBox, it became the first drive (`/dev/sda`).

If config files hardcode `/dev/sdb1`, the system fails to boot as soon as the drive letter changes. To avoid this:
* `/boot/grub/grub.cfg` finds the root partition using its unique hardware ID (`PARTUUID=...`).
* `/etc/fstab` mounts `/` using its filesystem `UUID=...`.

## 3. Booting Without an Initramfs Helper Image

Most Linux distributions use a temporary helper file (`initrd` / `initramfs`) to load hard-drive drivers before mounting `/`. To keep startup simple and self-contained, those drivers were built directly into the Linux `6.16.1` kernel (`=y`):

* `CONFIG_SATA_AHCI=y` — Lets the kernel talk to VirtualBox's SATA controller.
* `CONFIG_BLK_DEV_SD=y` — Detects SATA hard drives (`/dev/sda`).
* `CONFIG_EXT4_FS=y` — Reads the `ext4` root filesystem immediately at boot.
* `CONFIG_DEVTMPFS=y` and `CONFIG_DEVTMPFS_MOUNT=y` — Creates device files in `/dev` before startup scripts run.
