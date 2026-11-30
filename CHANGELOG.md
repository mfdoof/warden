# Changelog

Newest first. Issues are in [docs/issues.md](docs/issues.md), troubleshooting in [writeups/](writeups/).

## 2026-11-30

- herald: DHCP reservation for hexer at `10.10.40.112`, matched on MAC (I-19).
- warden: portal-to-hexer SSH rule moved from `.113` to `.112`.
- Found that unicast DHCP (release, T1 renew) to herald is dropped by warden (I-20).
- Logged portal SSH as password only (I-21).

## 2026-11-18

- warden: SSH rule from portal to hexer (I-12).
- herald: lab DNS zone `ws.lab` with A and PTR records. Unknown `ws.lab` names are no longer forwarded (I-18, I-17).
- herald: DNS domain switched to `ws.lab` (I-09).

## 2026-11-08

- hexer: apt sources fixed, NTP pointed at portal.
- warden: attacker internet rule opened for installs (I-16).

## 2026-11-06

- First end-to-end DHCP test with hexer through warden's relay passed (I-11).
- portal and baz moved to the same upstream NTP pool.

## 2026-10-30

- Lab NTP working: lab VLANs to portal on UDP 123, warden syncs from portal (I-02).

## 2026-10-29

- warden: nftables active and enabled at boot. Reboot gate passed (step 7).
- portal: NTP clients narrowed to the lab and transit (I-04).
