# 005: Checking port 53 before installing dnsmasq

Date: 2026-10-19. herald, DHCP and DNS setup. Fixed.

This one is a check that went right, not a failure.

## Symptom

dnsmasq starts as soon as it's installed and needs port 53. If another service already holds that port, dnsmasq fails to start. So I checked before installing.

## Cause

Before the install, `sudo lsof -i :53` printed nothing, so nothing was listening on 53. The `sudo` matters: without it, lsof can't see other users' processes and can come back empty even when the port is taken.

After installing the Debian package (not the upstream tarball, so Debian handles updates and the systemd service):

```
COMMAND  PID    USER FD   TYPE   DEVICE SIZE/OFF NODE NAME
dnsmasq 1242 dnsmasq 4u  IPv4 22066084      0t0  UDP *:domain
dnsmasq 1242 dnsmasq 5u  IPv4 22066085      0t0  TCP *:domain (LISTEN)
dnsmasq 1242 dnsmasq 6u  IPv6 22066086      0t0  UDP *:domain
dnsmasq 1242 dnsmasq 7u  IPv6 22066087      0t0  TCP *:domain (LISTEN)
```

dnsmasq runs as its own unprivileged user. `domain` is port 53, because lsof shows service names from `/etc/services`. It listens on UDP, which DNS normally uses, and on TCP for large replies and zone transfers, over both IPv4 and IPv6. The `*` means every interface, which is the default before any config.

## Fix

No conflict, so I installed `dnsmasq` from the Debian repo.

## Check

Port 53 was free before the install, and dnsmasq held it afterwards on UDP and TCP, IPv4 and IPv6.

## Lesson

Check the port before installing a service that needs a fixed one, and use `sudo` with lsof. Follow-up: dnsmasq listens everywhere by default, so the config step limits it to herald's lab interface.
