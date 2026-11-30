# 003: warden's DNS failed through portal

Date: 2026-10-17. warden, adding apt mirrors. Fixed.

## Symptom

`apt update` on warden failed with "Temporary failure resolving". `ping 1.1.1.1` worked, so routing and NAT were fine but DNS wasn't. (There was also a typo, `trixie-update` instead of `trixie-updates`, but fixing it didn't help.) `/etc/resolv.conf` pointed at the home router, `10.10.100.1`.

## Cause

Ping by IP working while names fail means the problem is reaching the DNS server, not reaching the internet.

portal's NAT rule 90 deliberately skips traffic to the home LAN. So warden's DNS queries reached the home router with the source address `10.255.0.2`. The home router has no route to `10.255.0.0/30`, and the replies were lost.

## Fix

portal became the DNS forwarder for the lab. It listens only on the transit side and forwards to its own DNS server, which it reaches from its home LAN address.

On portal:

```
configure
set service dns forwarding listen-address 10.255.0.1
set service dns forwarding allow-from 10.255.0.0/30
set service dns forwarding allow-from 10.10.10.0/24
set service dns forwarding allow-from 10.10.20.0/24
set service dns forwarding allow-from 10.10.30.0/24
set service dns forwarding system
commit ; save ; exit
```

On warden, `/etc/resolv.conf`:

```
nameserver 10.255.0.1
```

The path is now warden, portal, home router, internet.

## Check

`show configuration commands | match dns` shows the forwarding config, and it's saved in `/config/config.boot`. `ping deb.debian.org` resolves from warden, and `apt update` works.

## Lesson

When ping by IP works and by name fails, it's DNS. Check the path to the DNS server, not just to the internet. Lab boxes get DNS from portal and never talk to the home LAN directly, which also fits the firewall rule that blocks the lab from the home LAN.
