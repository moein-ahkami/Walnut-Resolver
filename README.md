# Walnut-Resolver 🌰

A lightweight DNS resolver lab built with **Alpine Linux, Unbound, and QEMU/KVM**.

Walnut-Resolver provides an isolated environment for deploying and experimenting with DNS infrastructure, using a minimal Alpine Linux guest and persistent host-to-guest networking.

## Architecture

- **Host:** Arch Linux
- **Virtualization:** QEMU/KVM
- **Guest:** Alpine Linux 3.25.1
- **DNS Server:** Unbound
- **Guest Init System:** OpenRC
- **Host Service Manager:** systemd
- **Networking:** NAT + TAP

## Network Topology

| Component | IP Address | Purpose |
|---|---|---|
| Host (`tap0`) | `192.168.56.1/24` | Host-side network |
| Guest (`eth1`) | `192.168.56.2/24` | DNS service access |
| Guest (`eth0`) | DHCP | NAT / Internet access |
| Unbound | `192.168.56.2:53` | DNS resolution |

## Repository Structure

```text
Walnut-Resolver/
├── docs/
│   ├── alpine-vm-setup.md
│   ├── guest-network-configuration.md
│   ├── host-networking-dns-verification.md
│   ├── systemd-vm-autostart.md
│   └── unbound-setup.md
├── openrc-configs/
│   └── interfaces
├── systemd-configs/
│   ├── 20-tap0.netdev
│   ├── 20-tap0.network
│   └── dns01-vm.service
├── unbound-configs/
│   ├── acl.conf
│   └── listen.conf
├── .gitignore
└── README.md
```

## DNS Verification

Query the Unbound resolver directly from the host:

```sh
dig @192.168.56.2 example.com
```

Expected response status:

```text
NOERROR
```

## Configuration

Configuration files are maintained separately in the repository:

- `openrc-configs/` — Alpine guest networking.
- `systemd-configs/` — Host TAP networking and VM autostart.
- `unbound-configs/` — Unbound listener and access control settings.
- `docs/` — Infrastructure setup and configuration documentation.

## Project Goals

- Build a minimal DNS infrastructure lab.
- Understand DNS resolution and server configuration.
- Practice Linux networking and service management.
- Automate VM networking and startup.
- Maintain reproducible infrastructure configurations.

## License

To be determined.
