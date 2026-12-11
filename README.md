# Linux From Scratch (LFS 12.4) — x86_64 Source Build

A custom 64-bit Linux operating system compiled from upstream source code following the **LFS 12.4 (SysVinit)** specification in VirtualBox.

## 1. System & Toolchain Matrix

| Component | Version / Specification |
| :--- | :--- |
| **Distribution** | Linux From Scratch 12.4 (`x86_64`) |
| **Kernel** | Linux `6.16.1` (custom monolithic `.config`, no `initrd`) |
| **Compiler & Linker** | GCC `15.2.0`, Binutils `2.45` |
| **C Library & Shell** | Glibc `2.42`, Bash `5.3` |
| **Init & Device Manager** | SysVinit `3.14`, systemd-udev `257.8` |
| **Hypervisor Target** | VirtualBox (`8 vCPUs`, `8 GB RAM`, `30 GiB` GPT VHD, Legacy BIOS) |

## 2. Boot & Initialization Flow

1. **Firmware & Bootloader:** Legacy BIOS loads `i386-pc` GRUB from an exact-sector GPT `BIOS boot` partition (`ef02`).
2. **Kernel Handoff:** GRUB loads `/boot/vmlinuz-6.16.1-lfs-12.4` and passes `root=PARTUUID=... ro` directly to the kernel.
3. **Root Mount Without Initramfs:** Storage (`CONFIG_SATA_AHCI=y`) and filesystem (`CONFIG_EXT4_FS=y`) drivers are compiled directly into the kernel so `/dev/sda1` mounts without an initial RAM disk.
4. **User Space & Networking:** SysVinit enters `runlevel 3`, `udevd` renames the Intel PRO/1000 (`e1000`) NIC from `eth0` to `enp0s3`, and `/etc/rc.d/init.d/network` brings up static IPv4 routing.

## 3. Repository Structure

* [`configs/kernel-6.16.1.config`](configs/kernel-6.16.1.config) — Custom Linux `6.16.1` kernel configuration (`AHCI`, `Ext4`, and `e1000` built-in).
* [`configs/grub.cfg`](configs/grub.cfg) — Legacy GRUB bootloader menu with `UUID` and `PARTUUID` root resolution.
* [`configs/fstab`](configs/fstab) — Filesystem mount table (`/`, `/proc`, `/sys`, `/dev/pts`, `/run`).
* [`configs/inittab`](configs/inittab) — SysVinit runlevel definitions and `agetty` virtual console configuration.
* [`configs/ifconfig.enp0s3`](configs/ifconfig.enp0s3) — Static IPv4 interface configuration for `enp0s3`.
* [`configs/os-release`](configs/os-release) & [`configs/uname.txt`](configs/uname.txt) — System identification and live kernel build string.

## 4. Engineering & Troubleshooting Log

* **Guest vs. Host Interface Naming:** Even when VirtualBox bridges to a host Wi-Fi adapter (`wlp0s20f3`), the guest kernel enumerates the emulated Intel `82540EM` PCI device as `enp0s3`. Keeping `IFACE=enp0s3` in `/etc/sysconfig/ifconfig.enp0s3` prevents bootscript interface lookup failures.
* **VirtualBox NAT Gateway Routing:** Base LFS uses static IPv4 bootscripts (`SERVICE=ipv4-static`) rather than a DHCP client, requiring explicit `IP=10.0.2.15` and `GATEWAY=10.0.2.2` values for VirtualBox user-mode NAT.
* **Host-Only Subnet Restrictions:** VirtualBox 7.x restricts Host-Only adapters to `192.168.56.0/21` unless custom ranges are explicitly whitelisted in `/etc/vbox/networks.conf`.
* **Binary Footprint Reduction:** Stripped DWARF debug symbols across compiled libraries and executables after toolchain verification.
