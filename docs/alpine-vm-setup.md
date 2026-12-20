# Alpine Linux VM Setup (QEMU/KVM)

## Overview

Provisioning an Alpine Linux VM (`dns01`) using QEMU/KVM without libvirt.

## VM Specifications

| Component | Configuration |
|---|---|
| OS | Alpine Linux 3.25.1 |
| Hypervisor | QEMU/KVM |
| Machine | q35 |
| CPU | 1 vCPU (host) |
| RAM | 512 MB |
| Disk | 8 GB QCOW2 |
| Network | NAT + TAP |
| Console | Serial |

## 1. Create Virtual Disk

```sh
qemu-img create -f qcow2 alpine-dns.qcow2 8G
```

## 2. Install Alpine Linux

```sh
qemu-system-x86_64 \
  -enable-kvm \
  -machine q35 \
  -cpu host \
  -smp 1 \
  -m 512M \
  -drive file=alpine-dns.qcow2,format=qcow2,if=virtio \
  -cdrom /path/to/alpine-virt.iso \
  -boot order=d \
  -netdev user,id=net0,hostfwd=tcp::2223-:22 \
  -device virtio-net-pci,netdev=net0 \
  -display none \
  -serial mon:stdio
```

## 3. Run VM (NAT + TAP)

```sh
qemu-system-x86_64 \
  -enable-kvm \
  -machine q35 \
  -cpu host \
  -smp 1 \
  -m 512M \
  -drive file=alpine-dns.qcow2,format=qcow2,if=virtio \
  -boot order=c \
  -netdev user,id=net0,hostfwd=tcp::2223-:22 \
  -device virtio-net-pci,netdev=net0 \
  -netdev tap,id=net1,ifname=tap0,script=no,downscript=no \
  -device virtio-net-pci,netdev=net1 \
  -display none \
  -serial mon:stdio
```

## Network Architecture

| Interface | Backend | Purpose |
|---|---|---|
| eth0 | User-mode NAT | Internet access |
| eth1 | TAP (`tap0`) | Host-to-guest networking |

**SSH Access:**

```sh
ssh -p 2223 user@127.0.0.1
```

## Summary

Alpine Linux VM provisioned with QEMU/KVM, using QCOW2 storage, NAT connectivity, SSH port forwarding, and TAP networking. Ready for DNS lab deployment.
