# Guest Network Configuration (`dns01`)

## Overview

Persistent network configuration for the Alpine Linux guest using `/etc/network/interfaces`.

- `eth0`: DHCP (NAT / Internet access).
- `eth1`: Static IP (`192.168.56.2/24`) for host-to-guest communication.
- No gateway on `eth1` to preserve default routing through `eth0`.

## Configuration

Configuration file:

`/etc/network/interfaces`

The configuration is maintained in the repository under `openrc-configs/`.

## Apply Configuration

```sh
doas rc-service networking status
doas rc-service networking restart
```

## Verification

```sh
ip -br addr show
ping -c 2 -W 2 192.168.56.1
dig @192.168.56.2 example.com +time=3 +tries=1
```

Verify persistence after reboot:

```sh
doas reboot
```

## Summary

Configured persistent guest networking with DHCP on `eth0` and a static host-only address on `eth1`, preserving NAT as the default route.
