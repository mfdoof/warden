# 002: warden install couldn't reach a mirror, and the mask was wrong

Date: 2026-10-17. Debian install on warden. Fixed.

## Symptom

The Debian installer couldn't reach any archive mirror ("Bad archive mirror"), and picking another one didn't help. After the install, `ip -4 a` showed `10.255.0.2/24` on `ens18` instead of `/30`, and `ens19` wasn't listed.

## Cause

warden's only working NIC was on the transit bridge. Nothing on that link runs DHCP, and the path through portal (address, route, NAT) wasn't set up yet. The installer had no way to reach the internet.

The `/24` was my typo during install. Transit is `10.255.0.0/30`.

`ens19` missing was expected: `ip -4 a` only lists interfaces with an IPv4 address, and the trunk has none.

## Fix

In the installer: go back and answer "no" to using a network mirror. Install only the standard system utilities.

For the mask, set `ens18` to `10.255.0.2/30` in `/etc/network/interfaces`, then:

```bash
sudo systemctl restart networking
```

## Check

`ip -4 a` shows `10.255.0.2/30`, and `ip -br link` lists `ens19`. Pings to `10.255.0.1` and `1.1.1.1` work, so NAT through portal works. The apt mirror and openssh-server went in later, after the DNS fix in [003](003-lab-dns-to-home-router.md).

## Lesson

A VM behind a router you're still building has no internet during install, so plan for an offline base install. Check the mask against the address plan.
