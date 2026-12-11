# 02 — Building the Compiler Toolchain and Startup System

## 1. Why the Build Happens in Two Stages

If you compile a new operating system directly on a host machine, programs can accidentally link against the host's software libraries. LFS 12.4 avoids this with a two-step build:

1. **Temporary Cross-Toolchain (`$LFS/tools`):** First, we compile an isolated set of build tools (`Binutils 2.45`, `GCC 15.2.0`, Linux `6.16.1` headers, and `Glibc 2.42`) that only look inside the `$LFS` folder.
2. **Locked `chroot` Build:** Next, we switch the root directory into `$LFS` using `chroot` so the host OS is completely hidden, and compile the final system packages (`Glibc 2.42`, `GCC 15.2.0`, `Bash 5.3`, `Coreutils`, `IPRoute2`, and `systemd-udev 257.8`) from scratch.

## 2. Saving Disk Space with Symbol Stripping

By default, compilers pack extra debugging notes (DWARF symbols) inside compiled programs and libraries so developers can trace crashes. Once the build tests passed, we ran the `strip` tool to remove those unused debugging notes—cutting hundreds of megabytes of extra disk usage and helping programs load faster.

## 3. How SysVinit Starts the System

Instead of `systemd`, LFS 12.4 uses classic **SysVinit 3.14** startup scripts paired with **systemd-udev 257.8** for hardware detection:

* `/etc/inittab` sets `runlevel 3` (multi-user text console) as the default mode and opens six login terminals (`tty1`–`tty6`).
* `/etc/rc.d/rcS.d/` runs early boot tasks such as checking the disk (`checkfs`), mounting filesystems (`mountfs`), and loading kernel settings (`sysctl`).
* `/etc/rc.d/rc3.d/` starts background logging (`sysklogd`) and turns on networking (`network`).
* `/etc/locale.conf` and `/etc/profile` set the system language and character encoding to `en_US.UTF-8`.
