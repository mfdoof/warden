# Wardstone

Wardstone is a small virtual security lab I'm building on a Proxmox host at home. It has a router, a firewall, a DNS/DHCP server, an attacker box and (soon) a victim and a monitor. I use it to practice networking, firewalling, and attacking and defending systems, mostly from the official docs and man pages.

It is not secure, and that's on purpose. When I find a weakness I write it down in [docs/issues.md](docs/issues.md) instead of quietly fixing it. Some of those weaknesses are future attack exercises. The lab is a work in progress and this repo grows with it.

## The names

A ward stone is supposed to keep bad things out. Mine has a list of known holes, which felt like the right joke. Every box is named after a role in a wizard's tower:

| Box | Name | Why |
|---|---|---|
| Router | portal | The only way in or out of the lab |
| Firewall | warden | Decides who goes where between the zones |
| DNS/DHCP | herald | Hands out addresses and announces names |
| Attacker (Kali) | hexer | Casts the hexes |
| Victim (Metasploitable) | familiar | Every wizard needs something to practice on |
| Monitor | seer | Watches everything (not built yet) |

The theme shows up in the doc headings too. Setup steps are "incantations" and my questions are "scrolls of inquiry". File names stay plain so they're easy to find.

## Network

```
                  [ Home LAN / Internet ]
                            |
                          vmbr0
                            |
                 +---------------------+
                 |  portal (VyOS)      |  NAT, routes, DNS forwarder, NTP
                 +---------------------+
                            |
                 vmbr11 transit 10.255.0.0/30
                            |
                 +---------------------+
                 |  warden (Debian)    |  nftables, DHCP relay
                 +---------------------+
                            |  trunk: VLAN 10, 20, 30, 40
             vmbr10 (isolated, VLAN aware, no physical port)
        |               |               |               |
    VLAN 10         VLAN 20         VLAN 30         VLAN 40
   services         victim          monitor        attacker
    herald         familiar          seer           hexer
```

Every lab VLAN is blocked from reaching my home LAN. The attacker can reach the victim, but the victim can't connect back to the attacker, so reverse shells fail on purpose. More detail is in [docs/architecture.md](docs/architecture.md).

## Status

| Phase | What | Status |
|---|---|---|
| 1. Network | Bridges, router, firewall, routing, DHCP/DNS, NTP, nftables | Done |
| 2. Machines | Kali, Metasploitable, snapshots, isolation test | In progress |
| 3. Defense | Monitor box, traffic capture, IDS | Not started |
| 4. Operate | Attack, detect, analyze, restore | Not started |

The full step list with its test gates is in [docs/build-order.md](docs/build-order.md). Dated changes are in [CHANGELOG.md](CHANGELOG.md).

## Stack

Proxmox VE, VyOS Stream, Debian 13 with nftables, dnsmasq, dhcp-helper, Kali Linux. Metasploitable and Wazuh or Security Onion are next. Versions and the options I rejected are in [docs/software-stack.md](docs/software-stack.md).

## What's in here

| Folder | Contents |
|---|---|
| [docs/](docs/) | Architecture, build order, software stack, NTP, known issues |
| [hosts/](hosts/) | One folder per box: setup steps, my questions and answers, and the live config files |
| [writeups/](writeups/) | Troubleshooting write-ups: what broke, why, how I fixed it, what I learned |

## Scope

Everything here runs on an isolated lab network I own. Attacks only target machines inside the lab that are vulnerable on purpose. Passwords, hashes, MAC addresses and anything else private have been removed or replaced with placeholders.
