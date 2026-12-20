# Unbound DNS Setup (`dns01`)

## Overview

Installation and configuration of Unbound as a local DNS resolver on Alpine Linux, managed by OpenRC.

## 1. Installation

```sh
doas apk update
doas apk add unbound unbound-openrc
```

## 2. Configuration

Deploy repository configuration files (`listen.conf` and `acl.conf`) to:

```text
/etc/unbound/unbound.conf.d/
```

DNS listening addresses:

- `127.0.0.1:53`
- `192.168.56.2:53`

## 3. Service Management

```sh
doas unbound-checkconf
doas rc-update add unbound default
doas rc-service unbound restart
```

## 4. Resolver Configuration

Point the guest system resolver to local Unbound and prevent automatic modifications:

```sh
printf 'nameserver 127.0.0.1\n' | doas tee /etc/resolv.conf
doas chattr +i /etc/resolv.conf
```

## 5. Verification

```sh
getent hosts example.com
```

## Summary

Unbound installed and configured as the local DNS resolver, listening on loopback and the TAP network address. OpenRC service enabled at boot and `/etc/resolv.conf` locked against automatic overwrites.
