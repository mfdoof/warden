# portal: incantations

portal is the lab's edge router and the only way in or out. It runs VyOS Stream 2026.03 as VM 201.

| Interface | Bridge | Address | Purpose |
|---|---|---|---|
| eth0 | vmbr0 | 10.10.100.201/24 | Home LAN (WAN side) |
| eth1 | vmbr11 | 10.255.0.1/30 | Transit to warden |

Each step below has why I did it, the commands, and how I checked it worked. The live config is in [config/portal.conf](config/portal.conf).

## 1. Verify the ISO

Why: make sure the image is genuine before installing it.

```bash
# on baz
cd /var/lib/vz/template/iso
wget https://community-downloads.vyos.dev/stream/2026.03/vyos-2026.03-generic-amd64.iso.minisig
minisign -Vm vyos-2026.03-generic-amd64.iso -P RWTR1ty93Oyontk6caB9WqmiQC4fgeyd/ejgRxCRGd2MQej7nqebHneP
```

Check: `Signature and comment signature verified`.

## 2. Create the VM

Why: a router needs one NIC on the home side and one on transit.

- ID 201, name `ws-portal`, pool `wardstone`
- 1 core, 1024 MB (ballooning off), 10 GB disk (VirtIO SCSI single)
- net0 on vmbr0 and net1 on vmbr11, both VirtIO with the Proxmox firewall off

## 3. Install to disk

Why: the live ISO forgets everything on reboot.

```
install image
# image name: default, console: KVM, then set a new password
```

Then shut down, remove the ISO from the CD drive and boot again. Check with `show system image`.

## 4. WAN address

Why: portal needs an address on the home LAN.

```
configure
set interfaces ethernet eth0 address 10.10.100.201/24
commit ; save ; exit
```

Check: `show interfaces`.

## 5. Default route

Why: anything portal doesn't know about goes to the home router.

```
configure
set protocols static route 0.0.0.0/0 next-hop 10.10.100.1
commit ; save ; exit
```

Check: `show ip route` shows `S>* 0.0.0.0/0 [1/0] via 10.10.100.1, eth0`.

## 6. DNS for portal itself

Why: portal needs to resolve names for updates and for testing.

```
configure
set system name-server 10.10.100.1
commit ; save ; exit
```

Check: ping the home router, then `1.1.1.1`, then `vyos.io`. If the IP pings work but the name doesn't, DNS is the problem.

## 7. SSH

Why: so I can manage portal from my laptop instead of the noVNC console.

```
configure
set service ssh port 2202
commit ; save ; exit
```

Check: `ssh -p 2202 vyos@10.10.100.201` from the laptop.

## 8. Transit interface

Why: the link to warden.

```
configure
set interfaces ethernet eth1 address 10.255.0.1/30
set interfaces ethernet eth1 description 'transit to ws-warden'
commit ; save ; exit
```

Check: `show ip route` shows `C>* 10.255.0.0/30 is directly connected, eth1`.

## 9. NAT

Why: lab traffic leaving eth0 is rewritten to portal's own address, so the home router can reply without knowing about the lab subnets.

```
configure
# which networks may be NATed
set firewall group network-group WS-LAB network 10.10.10.0/24
set firewall group network-group WS-LAB network 10.10.20.0/24
set firewall group network-group WS-LAB network 10.10.30.0/24
set firewall group network-group WS-LAB network 10.10.40.0/24
set firewall group network-group WS-LAB network 10.255.0.0/30

# rule 90: never NAT lab traffic going to the home LAN
set nat source rule 90 description 'no NAT to home LAN'
set nat source rule 90 outbound-interface name eth0
set nat source rule 90 destination address 10.10.100.0/24
set nat source rule 90 exclude

# rule 100: masquerade lab traffic going to the internet
set nat source rule 100 description 'Wardstone lab to internet'
set nat source rule 100 outbound-interface name eth0
set nat source rule 100 source group network-group WS-LAB
set nat source rule 100 translation address masquerade
commit ; save ; exit
```

Check: `show nat source rules`, and `show nat source translations` for live sessions.

NAT doesn't block anything. Keeping the lab away from the home LAN is warden's job.

## 10. Routes to the lab zones

Why: portal has to know the lab subnets sit behind warden.

```
configure
set protocols static route 10.10.10.0/24 next-hop 10.255.0.2
set protocols static route 10.10.20.0/24 next-hop 10.255.0.2
set protocols static route 10.10.30.0/24 next-hop 10.255.0.2
set protocols static route 10.10.40.0/24 next-hop 10.255.0.2
commit ; save ; exit
```

## 11. Fixing a typo in WS-LAB

Why: I typed `10.10.230.0/24` instead of `10.10.30.0/24`, so the monitor zone wouldn't have been NATed.

To remove a value in VyOS, use the same path as `set` but start with `delete`. Only that exact value goes. The rest of the group stays.

```
configure
show firewall group network-group WS-LAB
delete firewall group network-group WS-LAB network 10.10.230.0/24
set firewall group network-group WS-LAB network 10.10.30.0/24
compare          # - removed, + added
commit ; save ; exit
```

Check: `show configuration commands | match WS-LAB`.

Things I learned here: `delete` on a parent path removes everything under it. Nothing applies until `commit`, and `discard` undoes uncommitted changes. After a commit, `rollback <n>` goes back (see `show system commit`).

## 12. Hostname

Why: the default `vyos` doesn't tell me which box I'm on.

```
configure
set system host-name ws-portal
commit ; save ; exit
```

Check: the prompt changes to `vyos@ws-portal` after logging in again.

## 13. DNS forwarding for the lab

Why: lab boxes can't use the home router for DNS directly. NAT rule 90 skips traffic to the home LAN, so the replies never come back ([write-up 003](../../writeups/003-lab-dns-to-home-router.md)). portal answers on the transit side and forwards to its own DNS server.

```
configure
set service dns forwarding listen-address 10.255.0.1
set service dns forwarding allow-from 10.255.0.0/30
set service dns forwarding allow-from 10.10.10.0/24
set service dns forwarding allow-from 10.10.20.0/24
set service dns forwarding allow-from 10.10.30.0/24
set service dns forwarding allow-from 10.10.40.0/24
set service dns forwarding system
commit ; save ; exit
```

Check: `show configuration commands | match dns`, then from warden `ping -c 3 deb.debian.org`.

`listen-address` is transit only, never the home side. `system` means forward to portal's own name server. Only transit and herald actually need `allow-from`, so the other zones are extra ([I-03](../../docs/issues.md#i-03-portal-forwards-dns-for-more-zones-than-it-needs)).

## 14. Timezone

Why: every lab box uses the same zone so logs line up ([write-up 008](../../writeups/008-timezone-mismatch.md)).

```
configure
set system time-zone Asia/Manila
commit ; save ; exit
```

Check: `show date`. VyOS shows the zone as PST here, which means Philippine Standard Time.

## 15. NTP server for the lab

Why: the lab syncs time from portal ([I-02](../../docs/issues.md#i-02-lab-vms-had-no-time-sync)). The VyOS defaults served every private range, my home LAN included ([I-04](../../docs/issues.md#i-04-portal-served-ntp-to-every-private-range)).

```
configure
set service ntp interface eth1
delete service ntp allow-client address <each default>
set service ntp allow-client address 10.10.10.0/24      # same for 20, 30, 40
set service ntp allow-client address 10.255.0.0/30
commit ; save ; exit
```

Check: `sudo chronyc sources` (`^*` is the selected server) and `show ntp activity`.

`run` only works inside configure mode. `chronyc` is an operational command, so it runs outside it.
