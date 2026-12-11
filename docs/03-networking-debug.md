# 03 — Udev Interface Naming and VirtualBox Networking Diagnostics

## 1. Guest PCI Interface Naming (`enp0s3` vs. Host `wlp0s20f3`)

Regardless of whether VirtualBox `NIC 1` is attached to **NAT**, **NAT Network**, or **Bridged Adapter (`wlp0s20f3`)**, the guest sees an emulated **Intel PRO/1000 MT Desktop (`82540EM`)** PCI Ethernet device (`CONFIG_E1000=y`).

When the system boots up, Linux automatically renames the default network card from `eth0` to `enp0s3` based on its virtual hardware slot. Next, the startup network script (`/etc/rc.d/init.d/network`) reads the `IFACE=` line inside `/etc/sysconfig/ifconfig.*` to see which network card to turn on. If you put your host laptop's Wi-Fi name (`IFACE=wlp0s20f3`) in that file instead of the VM's enp0s3, the script cannot find it and shows `Interface wlp0s20f3 doesn't exist [ FAIL ]`.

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
