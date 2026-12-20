# Systemd Network & VM Autostart (Arch Linux)

## Overview

Persistent TAP networking and automatic startup of the Alpine VM (`dns01`) using `systemd-networkd` and a dedicated systemd service.

## Configuration Files

All configuration files are available in the repository under `systemd-configs/`.

| File | System Path |
|---|---|
| `20-tap0.netdev` | `/etc/systemd/network/20-tap0.netdev` |
| `20-tap0.network` | `/etc/systemd/network/20-tap0.network` |
| `dns01-vm.service` | `/etc/systemd/system/dns01-vm.service` |

Copy each file from the repository to its corresponding system path.

## Enable & Start

```sh
doas systemctl daemon-reload
doas systemctl enable --now systemd-networkd dns01-vm.service
```

## Verification

```sh
systemctl status dns01-vm.service --no-pager
ip addr show dev tap0
ping -c 2 -W 2 192.168.56.2
dig @192.168.56.2 example.com +time=3 +tries=1
```

## Summary

Configured persistent TAP networking and automatic VM startup through systemd. All required configuration files are maintained in the repository under `systemd/`.
