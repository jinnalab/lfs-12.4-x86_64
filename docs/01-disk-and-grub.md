# 01 — Disk Partitioning, Kernel Configuration, and GRUB Bootloader

## 1. GPT Disk Geometry for Legacy BIOS

Although VirtualBox was configured with **Legacy BIOS** firmware rather than UEFI, the 30 GiB target disk (`lfs_1.vhd`) uses a **GUID Partition Table (GPT)** layout:

| Partition | Type / Code | Size | Filesystem / Role |
| :--- | :--- | :--- | :--- |
| `/dev/sda1` (or boot partition) | `BIOS boot` (`ef02`) | `1 MiB` (sectors `2048–4095`) | Raw unformatted space for GRUB `core.img` |
| Root partition | `Linux filesystem` (`8300`) | `~29.9 GiB` | `ext4` root filesystem (`/`) |

Because GPT lacks the 63-sector post-MBR gap used by MBR disks, `grub-install --target=i386-pc` requires a dedicated `1 MiB` `BIOS boot` partition (`ef02`) to embed Stage 1.5 (`core.img`) without overwriting filesystem metadata.

## 2. Device Shift Resilience (`sdb` to `sda`)

During initial partitioning and chroot compilation from the Arch Linux host environment, the virtual disk was attached as a secondary drive (`/dev/sdb`). When booted standalone inside VirtualBox as the primary SATA drive, the kernel enumerated it as `/dev/sda`.

To prevent boot panics across drive order changes:
* `/boot/grub/grub.cfg` locates the root filesystem using `search --no-floppy --fs-uuid --set=root ...` and passes `root=PARTUUID=... ro` on the kernel command line.
* `/etc/fstab` mounts `/` via `UUID` rather than hardcoded `/dev/sdX` device nodes.

## 3. Monolithic Kernel 6.16.1 Drivers (No Initramfs)

To boot directly into `/dev/sda1` without building an `initramfs` / `initrd` image, storage and root filesystem drivers were compiled directly into `vmlinuz-6.16.1-lfs-12.4` (`=y` rather than `=m`):

* `CONFIG_ATA=y` and `CONFIG_SATA_AHCI=y` — VirtualBox SATA AHCI controller support.
* `CONFIG_BLK_DEV_SD=y` — SCSI/SATA disk support (`/dev/sda`).
* `CONFIG_EXT4_FS=y` — Root Ext4 filesystem driver.
* `CONFIG_DEVTMPFS=y` and `CONFIG_DEVTMPFS_MOUNT=y` — Early `/dev` population before SysVinit starts `udevd`.
