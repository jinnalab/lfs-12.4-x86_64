# 03 — Udev Interface Naming and VirtualBox Networking Diagnostics

## 1. Guest PCI Interface Naming (`enp0s3` vs. Host `wlp0s20f3`)

Regardless of whether VirtualBox `NIC 1` is attached to **NAT**, **NAT Network**, or **Bridged Adapter (`wlp0s20f3`)**, the guest sees an emulated **Intel PRO/1000 MT Desktop (`82540EM`)** PCI Ethernet device (`CONFIG_E1000=y`).

During boot, `systemd-udevd 257.8` applies predictable network interface naming (`scheme v257`) and renames `eth0` to `enp0s3` (PCI bus `00`, slot `03`, function `0`). Because `/etc/rc.d/init.d/network` reads `IFACE=` inside `/etc/sysconfig/ifconfig.*`, using the host's wireless name (`IFACE=wlp0s20f3`) causes `Interface wlp0s20f3 doesn't exist [ FAIL ]`.

## 2. Static IPv4 Bootscript Configuration

Base LFS 12.4 omits a DHCP client and configures networking statically through `/etc/sysconfig/ifconfig.enp0s3` (`SERVICE=ipv4-static`):

```ini
ONBOOT=yes
IFACE=enp0s3
SERVICE=ipv4-static
IP=10.20.30.41
GATEWAY=10.20.30.1
PREFIX=24
BROADCAST=10.20.30.255
