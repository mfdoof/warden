# herald: incantations

herald hands out addresses and answers DNS for the lab. It's an LXC container (CT 210) running Debian 13 and dnsmasq 2.91, on VLAN 10.

| Interface | Bridge | VLAN | Address | Purpose |
|---|---|---|---|---|
| eth0 | vmbr10 | 10 (access) | 10.10.10.10/24 | Services zone |

Gateway `10.10.10.1` (warden). Upstream DNS `10.255.0.1` (portal). The config files are in [config/](config/).

## 1. Download the template

Why: containers are built from a template, not an ISO.

In Proxmox: local, CT Templates, Templates, then `debian-13-standard`.

## 2. Create the container

Why: herald is a service, not a security boundary, so a container is enough ([Q003](qa.md#q003-why-an-lxc-and-not-a-vm)).

- CT ID 210, hostname `ws-herald`, pool `wardstone`
- Unprivileged, nesting on
- 1 core, 512 MB RAM, 512 MB swap, 4 GB disk
- net0 on vmbr10 with VLAN tag 10, firewall off
- Static `10.10.10.10/24`, gateway `10.10.10.1`
- DNS server `10.255.0.1`, DNS domain `ws.lab`

Check on baz: `pct config 210`.

`tag=10` makes this an access port. Proxmox adds and strips the tag, so herald never sees it. The DNS server goes in "DNS servers", not "DNS domain", which is a name suffix. The wizard suggested ID 203, and I changed it to 210 to match the zone.

## 3. Check the network

Why: prove that VLAN 10 to warden to portal to the internet works.

```bash
pct enter 210
ip -br a
cat /etc/resolv.conf
ping -c 3 10.10.10.1
ping -c 3 deb.debian.org
```

Expected: `eth0@if34 UP 10.10.10.10/24`, and both pings work.

## 4. Admin user

Why: don't work as root day to day.

What I meant to run was `adduser`. I ran `useradd` by mistake, which creates a bare user with no home folder and the wrong shell, so I finished the job by hand ([write-up 004](../../writeups/004-useradd-instead-of-adduser.md)):

```bash
useradd doof
mkdir -p /home/doof
cp -r /etc/skel/. /home/doof/
chown -R doof:doof /home/doof/
usermod -s /bin/bash doof
passwd doof
apt install sudo
usermod -aG sudo doof
```

Check: `getent passwd doof` ends in `/bin/bash`, `id doof` includes `27(sudo)`, and after `su - doof`, `sudo whoami` prints `root`.

## 5. dnsmasq

Why: hand out addresses and answer DNS for the lab zones.

Check that port 53 is free, then install from the Debian repo, not the upstream tarball ([write-up 005](../../writeups/005-port-53-check-before-dnsmasq.md)):

```bash
sudo lsof -i :53            # empty means free
sudo apt install dnsmasq
```

To find where Debian loads config from, look at the running process (`ps <pid>` or `/proc/<pid>/cmdline`). `-7 /etc/dnsmasq.d,...` means that folder is already loaded, so my settings go in `/etc/dnsmasq.d/wardstone.conf` and I don't touch `dnsmasq.conf`.

The main settings (full file in [config/wardstone.conf](config/wardstone.conf)):

```
interface=eth0
bind-dynamic

dhcp-range=set:victim,10.10.20.100,10.10.20.120,255.255.255.0,14d
dhcp-range=set:attacker,10.10.40.100,10.10.40.120,255.255.255.0,14d

dhcp-option=tag:victim,option:router,10.10.20.1
dhcp-option=tag:attacker,option:router,10.10.40.1
dhcp-option=option:dns-server,10.10.10.10
```

`interface=eth0` with `bind-dynamic` listens only on eth0 and loopback, and still works if eth0 comes up late.

The pools are `.100` to `.120` (21 addresses), and `.2` to `.99` is kept for static addresses. The netmask is required because these subnets are relayed ([Q014](qa.md#q014-why-does-dhcp-range-need-a-netmask-for-vlan-20-and-40)). Leases are 14 days, not infinite ([Q015](qa.md#q015-why-not-use-an-infinite-lease-for-stable-ips)).

`set:` in a range labels the zone, and `tag:` in `dhcp-option` matches that label, so the spelling has to be identical. The DNS option has no tag because every zone uses the same server. Zones 10 and 30 are static, so they have no range.

```bash
sudo dnsmasq --test
sudo systemctl restart dnsmasq
sudo systemctl status dnsmasq       # both ranges, bound to eth0
sudo lsof -i :53                    # 10.10.10.10 and localhost, no *
```

Debian also passes `--local-service`, which only answers local subnets. It has no effect when `interface=` is set, so VLAN 20 and 40 clients still get answers.

## 6. Lab DNS zone

Why: lab boxes get real names, reverse lookups work, and unknown lab names stop leaking upstream ([I-18](../../docs/issues.md#i-18-lab-dns-zone), [I-17](../../docs/issues.md#i-17-internal-names-leak-upstream)).

```
domain=ws.lab
local=/ws.lab/
host-record=ws-portal.ws.lab,ws-portal,10.255.0.1
host-record=gw-attacker.ws.lab,gw-attacker,10.10.40.1
# one line per box and gateway
```

`host-record` creates an A record for every name on the line, but a PTR only for the first one, so the full name goes first. `local=/ws.lab/` makes herald answer NXDOMAIN for unknown `ws.lab` names instead of forwarding them. DHCP clients like hexer register themselves under `domain=`.

Check from hexer: `dig -x 10.10.10.10` returns `ws-herald.ws.lab` with the `aa` flag, and `nslookup nope.ws.lab` returns NXDOMAIN. herald's log shows `config nope.ws.lab is NXDOMAIN` with no `forwarded` line.

## 7. DHCP reservation for hexer

Why: warden's SSH rule needs hexer to keep the same address ([I-19](../../docs/issues.md#i-19-hexers-address-was-a-plain-dhcp-lease)).

```
dhcp-host=<hexer MAC>,10.10.40.112
```

The reservation matches on MAC, because the client chooses its own hostname. After restarting dnsmasq, hexer keeps its old lease until it asks again. The log shows the `known` tag when the reservation matches.

## 8. Timezone

```bash
sudo timedatectl set-timezone Asia/Manila
```

In an LXC only the zone changes. The clock itself comes from baz.

## 9. Ping as a normal user

`ping` as `doof` fails with `missing cap_net_raw+p capability`. An unprivileged LXC can't keep ping's file capability, and `net.ipv4.ping_group_range` blocks everyone by default. It's not the firewall. Use `sudo ping`, or allow the group with a file in `/etc/sysctl.d/`.

## Known quirks

The boot log says `warning: interface eth0 does not currently exist`. The container's eth0 comes up after dnsmasq starts, and `bind-dynamic` picks it up. It's harmless, and `sudo lsof -i :53` confirms it.
