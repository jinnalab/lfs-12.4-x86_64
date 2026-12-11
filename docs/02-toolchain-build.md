# 02 — Toolchain Isolation, Native Build, and SysVinit Configuration

## 1. Two-Stage Toolchain Bootstrap

Building LFS 12.4 from source separates the build into two stages so host libraries from Arch Linux never leak into the target system:

1. **Cross-Toolchain (`$LFS/tools`):** Compiled `Binutils 2.45` (Pass 1) and `GCC 15.2.0` (Pass 1) targeting `x86_64-lfs-linux-gnu`, followed by Linux `6.16.1` sanitized API headers and `Glibc 2.42` linked against the isolated cross-compiler.
2. **Chroot Environment:** Mounted virtual kernel filesystems (`/dev`, `/dev/pts`, `/proc`, `/sys`, `/run`) under `$LFS`, entered `chroot`, and natively rebuilt `Glibc 2.42`, `Binutils 2.45`, `GCC 15.2.0`, `Bash 5.3`, `Coreutils`, `IPRoute2`, `Kmod`, and `systemd-udev 257.8`.

## 2. Binary Footprint Optimization (DWARF Stripping)

Compiling GCC and Glibc with default debug flags generates hundreds of megabytes of DWARF debugging sections inside shared libraries and executables. After completing toolchain testsuites, debug symbols were stripped safely using `strip --strip-debug` on static libraries and `strip --strip-unneeded` on binaries and non-active shared libraries to reduce disk footprint and speed up dynamic linking.

## 3. SysVinit Runlevels and System Locale

Unlike distributions managed by `systemd`, LFS 12.4 uses **SysVinit 3.14** paired with standalone **systemd-udev 257.8**:

* `/etc/inittab` sets `id:3:initdefault:` for multi-user console boot and spawns six `agetty` virtual terminals (`tty1`–`tty6`).
* `/etc/rc.d/rcS.d/` executes early hardware initialization (`mountvirtfs`, `udev`, `swap`, `checkfs`, `mountfs`, and `sysctl`).
* `/etc/rc.d/rc3.d/` starts the system logger (`sysklogd`) and static network bootscripts (`network`).
* System locale is configured for `en_US.UTF-8` via `/etc/profile` and `/etc/locale.conf`.
