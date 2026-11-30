# Known issues

Wardstone isn't meant to be secure from the start. When I find a weakness, I record it here instead of quietly fixing it. Some I fix later, and some I keep as targets for an attack exercise.

Status: **Open** (not handled yet), **Kept** (left on purpose), **Fixed**.
Severity is the impact if someone abused it, not how urgent it is.

| # | Issue | Box | Severity | Status |
|---|---|---|---|---|
| [I-01](#i-01-the-victim-can-reach-the-internet-through-dns) | The victim can reach the internet through DNS | warden, herald | High | Kept |
| [I-02](#i-02-lab-vms-had-no-time-sync) | Lab VMs had no time sync | warden | Medium | Fixed |
| [I-03](#i-03-portal-forwards-dns-for-more-zones-than-it-needs) | portal forwards DNS for more zones than it needs | portal | Medium | Open |
| [I-04](#i-04-portal-served-ntp-to-every-private-range) | portal served NTP to every private range | portal | Low | Fixed |
| [I-05](#i-05-wardens-output-chain-accepts-everything) | warden's output chain accepts everything | warden | Medium | Kept |
| [I-06](#i-06-most-drops-arent-logged) | Most drops aren't logged | warden | Low | Open |
| [I-07](#i-07-dhcp-helper-listens-on-every-interface) | dhcp-helper listens on every interface | warden | Low | Kept |
| [I-08](#i-08-ipv6-is-unmanaged) | IPv6 is unmanaged | herald, warden | Low | Open |
| [I-09](#i-09-my-home-domain-leaked-into-the-lab) | My home domain leaked into the lab | herald | Low | Fixed |
| [I-10](#i-10-wardens-ssh-settings-arent-reviewed) | warden's SSH settings aren't reviewed | warden | Low | Open |
| [I-11](#i-11-the-dhcp-reply-rule-was-a-guess) | The DHCP reply rule was a guess | warden | none | Fixed |
| [I-12](#i-12-no-ssh-path-to-new-boxes) | No SSH path to new boxes | warden | none | Fixed |
| [I-13](#i-13-no-rules-for-the-monitor-zone) | No rules for the monitor zone | warden | none | Open |
| [I-14](#i-14-wardens-ntp-falls-back-to-the-internet-silently) | warden's NTP falls back to the internet silently | warden | Low | Kept |
| [I-15](#i-15-lab-time-comes-from-unauthenticated-ntp) | Lab time comes from unauthenticated NTP | portal, baz | Medium | Open |
| [I-16](#i-16-the-attackers-internet-access-is-switched-by-hand) | The attacker's internet access is switched by hand | warden | Low | Kept |
| [I-17](#i-17-internal-names-leak-upstream) | Internal names leak upstream | herald, portal | Low | Open |
| [I-18](#i-18-lab-dns-zone) | Lab DNS zone | herald | Low | Open |
| [I-19](#i-19-hexers-address-was-a-plain-dhcp-lease) | hexer's address was a plain DHCP lease | herald, warden | Low | Fixed |
| [I-20](#i-20-unicast-dhcp-to-herald-is-dropped) | Unicast DHCP to herald is dropped | warden | Low | Open |
| [I-21](#i-21-portal-ssh-uses-a-password-only) | portal SSH uses a password only | portal | Low | Open |

## I-01: The victim can reach the internet through DNS

VLAN 20 can query herald, and herald forwards anything it doesn't know upstream. So data can be smuggled out inside DNS lookups (DNS tunneling), and "no internet for the victim" isn't fully true.

Kept for a lesson: try DNS tunneling from familiar and detect it on seer. To fix it, I'd block DNS for VLAN 20 or have herald answer only lab names for that zone.

## I-02: Lab VMs had no time sync

warden blocked NTP (UDP 123). Fixed 2026-10-30: the lab can reach portal on UDP 123 and warden syncs from portal. hexer uses portal too. familiar and seer still need it once they're built.

## I-03: portal forwards DNS for more zones than it needs

portal's `allow-from` includes VLANs 20, 30 and 40, but only transit and herald's VLAN 10 need it. Right now only warden stops the other zones. Fix: remove the extra entries, so there are two layers instead of one.

## I-04: portal served NTP to every private range

VyOS's default `allow-client` covered `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`, which includes my home LAN. Fixed 2026-10-29 by narrowing it to the lab subnets and transit. Defaults open more than you'd expect.

## I-05: warden's output chain accepts everything

warden itself can send anything anywhere. Later I'll allow only what it needs: herald on 67, portal on 53 and 123, and 80/443 for apt.

## I-06: Most drops aren't logged

Only victim to internet is logged. Every other policy drop leaves no trace, which makes troubleshooting slow and gives seer nothing to see. Fix: a rate-limited `log` rule before the policy drop.

## I-07: dhcp-helper listens on every interface

It binds `0.0.0.0:67` and relies on its own `-i` filter plus the firewall. That's normal for DHCP, and the firewall is the real guarantee, so I'm keeping it.

## I-08: IPv6 is unmanaged

dnsmasq listens on `fe80::`, and nftables has no ICMPv6 rules. The input drop also blocks neighbor discovery. That's fine while the lab is IPv4 only, but attackers like forgotten IPv6. I need to either turn it off in the lab or write rules for it.

## I-09: My home domain leaked into the lab

herald inherited my home DNS domain from baz, and Proxmox wrote it into herald's hosts file, so lab boxes could resolve herald under it. Fixed 2026-11-18 by setting herald's DNS domain to `ws.lab` in Proxmox.

## I-10: warden's SSH settings aren't reviewed

SSH is on port 22 and only reachable from portal, but I haven't checked password versus key login or root login. Next step: review `sshd_config` (keys only, no root login).

## I-11: The DHCP reply rule was a guess

I added the herald-to-relay rule from reading about `giaddr`, before I could test it. The first real DHCP test (2026-11-06) showed the OFFER and ACK go through it. Confirmed and kept.

## I-12: No SSH path to new boxes

Only herald was reachable from portal. Fixed 2026-11-18 with a portal-to-hexer rule. familiar and seer need the same when they're built.

## I-13: No rules for the monitor zone

VLAN 30 only has a placeholder. I'll add rules once I choose between Wazuh and Security Onion.

## I-14: warden's NTP falls back to the internet silently

timesyncd's `FallbackNTP` (the Debian pool) is still active. If portal stops answering, warden switches to the internet and drifts away from the rest of the lab without any alert. Fix: set `FallbackNTP=` to empty in the drop-in.

## I-15: Lab time comes from unauthenticated NTP

portal and baz sync from public pool servers without NTS. Plain NTP has no authentication, so someone on the path could spoof replies and skew the lab's clock. That breaks TLS, log correlation and 2FA windows.

Planned exercise: spoof NTP against portal or baz. Fixes: NTS-capable servers (at least three, so they can cross-check), or my own stratum 1 server using a GPS module with PPS.

## I-16: The attacker's internet access is switched by hand

I uncomment the attacker's internet rule, run apt or install tools, then comment it out again. It's easy to forget to close it. Unlike the victim's rule, it also has no log prefix, so there's no record of when it was open.

On-demand access is the design, so it's kept. Follow-ups: an `ATTACKER-OUT` log prefix and a checklist step to close it.

## I-17: Internal names leak upstream

herald forwards whatever it can't answer to portal, and portal forwards to my home router. I saw lab lookups leaving portal on 2026-11-08, which exposes lab names and activity outside the lab.

Partly fixed 2026-11-18: `local=/ws.lab/` stops `ws.lab` names from being forwarded. Still leaking: my home domain, single-label names, and AAAA lookups for names that only exist in hosts files. Next: `domain-needed`, `bogus-priv`, and narrowing portal's forwarding (I-03).

## I-18: Lab DNS zone

The `ws.lab` zone is live (2026-11-18) with A and PTR records for portal, warden, herald and the four gateways. hexer registers itself through DHCP. I chose `local=` over `auth-zone`.

Still open: a DNS attack exercise against the zone from hexer (spoofing and similar), defended from seer once it's built.

## I-19: hexer's address was a plain DHCP lease

hexer had `.113` from the dynamic pool, and the portal-to-hexer SSH rule depended on it. If the lease changed, the rule would point at whatever box got `.113` next.

Fixed 2026-11-30 with a `dhcp-host` reservation on herald, matched on hexer's MAC, at `.112`. The SSH rule moved to `.112`.

Two notes. `.112` is still inside the dynamic pool, which goes against my own address plan (`.2` to `.99` for fixed addresses). And a MAC can be changed with one command, so a box that spoofs hexer's MAC could take its reservation and get through the SSH rule. That's a future exercise.

## I-20: Unicast DHCP to herald is dropped

Found 2026-11-30. Broadcast DHCP works because dhcp-helper on warden relays it. But a DHCP release, and a renewal at T1 (half the lease), go as unicast straight from the client to herald. That traffic goes through warden's forward chain, which has no rule for UDP 67 to herald, so it's dropped.

What that means: `dhcpcd -k` on hexer never reached herald, and clients can't renew at T1. They only renew at T2 (87.5% of the lease) when they fall back to broadcasting. Still to do: confirm it with drop counters on warden, then decide whether to fix or keep it.

## I-21: portal SSH uses a password only

portal has no SSH keys, only a password login. VyOS also has a password reset option in its boot menu, so anyone with the Proxmox console can likely take over (not tested yet). Next: add a key for my user, then decide on password login.
