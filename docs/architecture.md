# Architecture

Wardstone runs on baz, a Proxmox VE host that only does lab work. My main home server is a separate machine and isn't part of the lab.

## Topology

```
                  [ Home LAN 10.10.100.0/24 / Internet ]
                                  |
                                vmbr0
                                  |  eth0 10.10.100.201
                       +----------------------+
                       |  201 portal          |  VyOS: NAT, routes,
                       |      (router)        |  DNS forwarder, NTP
                       +----------------------+
                                  |  eth1 10.255.0.1
                       vmbr11 (transit) 10.255.0.0/30
                                  |  ens18 10.255.0.2
                       +----------------------+
                       |  202 warden          |  Debian + nftables,
                       |     (firewall)       |  DHCP relay
                       +----------------------+
                                  |  ens19 trunk (.10 .20 .30 .40 = x.x.x.1)
           vmbr10 (isolated, VLAN aware, no physical port)
        |                 |                 |                 |
    VLAN 10           VLAN 20           VLAN 30           VLAN 40
 10.10.10.0/24     10.10.20.0/24     10.10.30.0/24     10.10.40.0/24
        |                 |                 |                 |
+--------------+  +--------------+  +--------------+  +--------------+
| 210 herald   |  | 220 familiar |  | 230 seer     |  | 240 hexer    |
| dnsmasq LXC  |  |Metasploitable|  |Wazuh/SecOnion|  | Kali         |
| services     |  | victim       |  | monitor      |  | attacker     |
+--------------+  +--------------+  +--------------+  +--------------+
```

portal and warden are split on purpose. portal faces the outside and does NAT. warden only sees the transit link and the lab VLANs, and it does all the filtering. Every packet between two lab zones has to cross warden (router on a stick).

## Zones and addresses

| Zone | VLAN | Subnet | Gateway | ID | Box | Role | Addressing |
|---|---|---|---|---|---|---|---|
| Home LAN | none | 10.10.100.0/24 | 10.10.100.1 | 201 | portal (eth0 .201) | Uplink | Static |
| Transit | none | 10.255.0.0/30 | none | 201/202 | portal .1, warden .2 | Router to firewall | Static |
| Services | 10 | 10.10.10.0/24 | 10.10.10.1 | 210 | herald (.10) | DHCP/DNS | Static |
| Victim | 20 | 10.10.20.0/24 | 10.10.20.1 | 220 | familiar | Metasploitable | DHCP |
| Monitor | 30 | 10.10.30.0/24 | 10.10.30.1 | 230 | seer | Wazuh or Security Onion | Static |
| Attacker | 40 | 10.10.40.0/24 | 10.10.40.1 | 240 | hexer (.112, reserved) | Kali | DHCP |

DHCP only runs for VLAN 20 and 40. The dynamic pool is `.100` to `.120`, and `.2` to `.99` is meant for static addresses.

## How traffic moves

Internet: lab box, then warden, then portal (NAT), then the home router.

DHCP: a client in VLAN 20 or 40 broadcasts. Broadcasts can't cross VLANs, so dhcp-helper on warden picks them up and relays them to herald.

DNS: lab box asks herald. herald answers `ws.lab` names itself and forwards everything else to portal, which forwards to the home router.

Time: portal is the only NTP server in the lab. See [ntp.md](ntp.md).

## Lab DNS

herald serves the `ws.lab` zone with A and PTR records. The routers and firewall are named after their transit address (`ws-portal`, `ws-warden`). Each warden VLAN interface gets its own name (`gw-services`, `gw-victim`, `gw-monitor`, `gw-attacker`), so a traceroute shows which gateway a packet crossed. Unknown `ws.lab` names get NXDOMAIN at herald instead of being forwarded out.

## Firewall rules

warden's input and forward chains drop by default. Output is accept for now ([I-05](issues.md)).

| Flow | Rule |
|---|---|
| SSH | portal to warden, herald and hexer only |
| DHCP | VLAN 20/40 to the relay, herald back to the relay |
| DNS | VLAN 20/30/40 to herald, herald to portal |
| NTP | all lab VLANs to portal `10.255.0.1`, UDP 123 only |
| Internet | herald and the monitor get 80/443. The victim never does (the drop is logged). The attacker is opened by hand when needed ([I-16](issues.md)) |
| Between zones | attacker to victim allowed, victim to attacker dropped |
| Home LAN | every lab VLAN to `10.10.100.0/24` is dropped |

The live ruleset is in [hosts/warden/config/](../hosts/warden/config/).

## IDs

| ID | Box |
|---|---|
| 201 | portal |
| 202 | warden |
| 210 | herald |
| 220 | familiar |
| 230 | seer |
| 240 | hexer |

If I lock myself out of warden, the fix is the Proxmox console and `sudo nft flush ruleset`.
