# Host Networking & DNS Verification (Arch Linux)

## Overview

Configure host-side TAP networking and verify connectivity between the Arch Linux host and Alpine guest (`dns01`).

## 1. Diagnose Connectivity

```sh
ip addr | grep -E '192\.168\.56\.|state '
ping -c 2 -W 2 192.168.56.2
```

Initial DNS timeouts were caused by the missing IP address on the host-side `tap0` interface.

## 2. Configure TAP Interface

Assign the host-side address:

```sh
doas ip addr add 192.168.56.1/24 dev tap0
```

## 3. Verify Connectivity & DNS

```sh
ping -c 2 192.168.56.2
dig @192.168.56.2 example.com
```

Expected DNS response:

```text
status: NOERROR
```

## Summary

Configured host-side TAP networking (`192.168.56.1/24`) and verified host-to-guest connectivity and direct DNS resolution through Unbound (`192.168.56.2:53`).
