# Software stack

| Role | Software | Version | Status | Why | Docs |
|---|---|---|---|---|---|
| Hypervisor | Proxmox VE | | In use | Already running on baz | pve.proxmox.com/wiki |
| Router | VyOS Stream (portal) | 2026.03 | In use | Free, and I get to practice routing from a CLI | docs.vyos.io |
| Firewall | Debian + nftables (warden) | Debian 13.7 | In use | Learn firewalling directly, without a GUI | wiki.nftables.org |
| DHCP/DNS | dnsmasq (herald, LXC) | 2.91 | In use | DHCP and DNS in one small config file, kept off the firewall | `man dnsmasq` |
| DHCP relay | dhcp-helper (warden) | 1.2 | In use | Broadcasts can't cross VLANs. It only relays, it's maintained, and warden stays a firewall. VLANs 20 and 40 only | `man dhcp-helper` |
| Switch | Proxmox Linux bridge (VLAN aware) | | In use | Built in, no extra VM | Proxmox wiki, Network Configuration |
| Attacker | Kali Linux (hexer) | 2026.3 | In use | Standard pentest toolkit | kali.org/docs |
| Victim | Metasploitable (familiar) | | Planned | Vulnerable on purpose | docs.rapid7.com |
| Monitor/IDS | Wazuh or Security Onion, plus Suricata (seer) | | Undecided | Detection and analysis that survives a firewall swap | documentation.wazuh.com, docs.securityonion.net |

## Planned changes

| Change | Replaces | Reason |
|---|---|---|
| FortiGate or pfSense | nftables firewall | Experience with an enterprise GUI firewall |
| Open vSwitch | Linux bridge | Port mirroring for the monitor |

## Rejected

| Software | Reason |
|---|---|
| OPNsense | I picked VyOS and nftables to do more by hand |
| pfSense as the router | Same reason. It may come back later as the firewall |
| VyOS LTS | The prebuilt images need a subscription. Stream is free |
| isc-dhcp-relay | ISC DHCP reached end of life in 2022, and Kea has no relay |
| dnsmasq in relay mode | It would put a full DHCP/DNS server on the firewall |

## Open questions

- Wazuh or Security Onion? It depends on how much RAM baz has left.
- Should there be a Windows victim as well as Metasploitable?
- Settled: should the lab have internet access? herald and the monitor get web only (80/443). The victim never does. The attacker gets it on demand.
