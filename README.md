# Wardstone

A segmented security lab on Proxmox: a VyOS router, an nftables firewall, DHCP and DNS on dnsmasq, and a Kali attacker, split into four VLAN zones and isolated from my home network. I built it from the official docs and man pages to practice system administration, network defense and attacking.

It's insecure on purpose. Instead of quietly fixing weaknesses, I record them in a [known-issues backlog](docs/issues.md) and come back to them as exercises.

![Wardstone network: zones and flows](docs/diagrams/network.svg)

## Skills shown

- Routing, static routes and source NAT on VyOS
- VLAN segmentation on a Proxmox bridge (trunk and access ports)
- Stateful firewalling with nftables: default drop, zone rules, logging, reboot testing
- DHCP across VLANs with a relay, reservations, and reading the DHCP handshake in logs
- DNS forwarding and an internal zone (`ws.lab`) with forward and reverse records
- Lab-wide time sync with chrony and systemd-timesyncd
- Debian and Kali administration: users, sudo, apt sources, systemd units
- Troubleshooting from symptom to cause, written up each time

## Highlights

- [Firewall tests that lied](writeups/006-firewall-tests-that-lied.md): three test results that looked right but tested the wrong box, user or chain.
- [nftables looked enabled but never ran](writeups/007-nftables-enabled-never-ran.md): the difference between "enabled", "preset" and "active" in systemd.
- [Unicast DHCP to herald is dropped](docs/issues.md#i-20-unicast-dhcp-to-herald-is-dropped): why leases only renew at T2, found while moving a box to a reserved address.
- [Known issues](docs/issues.md): 21 weaknesses with severity, status and the planned exercise or fix for each.

## Status

| Phase | What | Status |
|---|---|---|
| 1. Network | Bridges, router, firewall, routing, DHCP/DNS, NTP, nftables | Done |
| 2. Machines | Kali, Metasploitable, snapshots, isolation test | In progress |
| 3. Defense | Monitor box, traffic capture, Suricata IDS | Not started |
| 4. Operate | Attack, detect, analyze, restore | Not started |

Stack: Proxmox VE, VyOS Stream, Debian 13, nftables, dnsmasq, dhcp-helper, Kali Linux. Metasploitable and Wazuh or Security Onion are next.

## What's in here

| Folder | Contents |
|---|---|
| [docs/](docs/) | [Architecture](docs/architecture.md), [build order](docs/build-order.md), [software stack](docs/software-stack.md), [NTP](docs/ntp.md), [known issues](docs/issues.md) |
| [hosts/](hosts/) | One folder per box: setup steps, my questions and answers, and the live config files |
| [writeups/](writeups/) | 12 troubleshooting write-ups: symptom, cause, fix, lesson |
| [CHANGELOG.md](CHANGELOG.md) | Dated changes |

## The names

A ward stone is supposed to keep bad things out. Mine comes with a list of known holes. Each box is named after a role in a wizard's tower:

| Box | Name | Role |
|---|---|---|
| Router | portal | The only way in or out |
| Firewall | warden | Decides who goes where |
| DNS/DHCP | herald | Hands out addresses and names |
| Attacker | hexer | Casts the hexes |
| Victim | familiar | Something to practice on |
| Monitor | seer | Watches everything (not built yet) |

Setup steps are "incantations" and my questions are "scrolls of inquiry". The file names stay plain.

## Scope

Everything runs on an isolated lab network I own. Attacks only target lab machines that are vulnerable on purpose. Passwords, hashes, MAC addresses and other private details are removed.
