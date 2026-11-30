# herald: scrolls of inquiry

Questions I had while building herald, in my own words, with what I found out. `<home-domain>` stands in for my home network's DNS domain.

| # | Question | Topic |
|---|---|---|
| [Q001](#q001-why-does-warden-give-dhcp-and-dns-isnt-it-just-a-firewall) | Why does warden give DHCP and DNS? Isn't it just a firewall? | Design |
| [Q002](#q002-why-a-separate-dhcp-and-dns-server) | Why a separate DHCP and DNS server? | Design |
| [Q003](#q003-why-an-lxc-and-not-a-vm) | Why an LXC and not a VM? | Design |
| [Q004](#q004-why-does-herald-get-vlan-tag-10-when-warden-got-none) | Why does herald get VLAN tag 10 when warden got none? | VLAN |
| [Q005](#q005-does-herald-decide-what-can-talk-to-other-vlans) | Does herald decide what can talk to other VLANs? | Design |
| [Q006](#q006-why-id-210) | Why ID 210? | Naming |
| [Q007](#q007-why-is-the-search-domain-the-wrong-place-for-1025501) | Why is the search domain the wrong place for 10.255.0.1? | DNS |
| [Q008](#q008-what-is-eth0if34) | What is `eth0@if34`? | LXC |
| [Q009](#q009-where-did-my-home-domain-in-resolvconf-come-from) | Where did my home domain in resolv.conf come from? | DNS |
| [Q010](#q010-whats-the-difference-between-useradd-and-adduser) | What's the difference between useradd and adduser? | Users |
| [Q011](#q011-i-ran-useradd-by-mistake-how-do-i-fix-it) | I ran useradd by mistake. How do I fix it? | Users |
| [Q012](#q012-does-fixing-the-user-give-it-sudo) | Does fixing the user give it sudo? | Users |
| [Q013](#q013-why-sudo-command-not-found) | Why "sudo: command not found"? | Users |
| [Q014](#q014-why-does-dhcp-range-need-a-netmask-for-vlan-20-and-40) | Why does dhcp-range need a netmask for VLAN 20 and 40? | DHCP |
| [Q015](#q015-why-not-use-an-infinite-lease-for-stable-ips) | Why not use an infinite lease for stable IPs? | DHCP |
| [Q016](#q016-what-does-nslookup-10101010-return-and-what-does-it-mean) | What does `nslookup 10.10.10.10` return, and what does it mean? | DNS |
| [Q017](#q017-how-does-dnsmasq-decide-where-an-answer-comes-from) | How does dnsmasq decide where an answer comes from? | DNS |
| [Q018](#q018-why-was-the-a-query-answered-locally-but-the-aaaa-forwarded) | Why was the A query answered locally but the AAAA forwarded? | DNS |
| [Q019](#q019-why-does-a-name-in-bazs-hosts-file-give-nxdomain) | Why does a name in baz's hosts file give NXDOMAIN? | DNS |

## Q001: Why does warden give DHCP and DNS? Isn't it just a firewall?

It doesn't anymore. That was the first plan, and I moved both to herald. In small networks the gateway often does everything (a home router routes, filters, and runs DHCP and DNS), and warden is the only box with a leg in every VLAN, so it seemed natural. But every extra service on a firewall is one more thing to attack. So warden enforces and herald serves.

## Q002: Why a separate DHCP and DNS server?

It keeps the firewall a firewall. DHCP uses broadcasts, and broadcasts don't cross VLANs, so warden runs a DHCP relay. It catches the broadcast and forwards it to herald as normal routed traffic:

```
lab box (VLAN 40) --broadcast--> warden (relay) --unicast--> herald
```

warden never hands out an address itself.

## Q003: Why an LXC and not a VM?

herald is a service, not a security boundary. My rule of thumb is containers for services and VMs for anything that enforces security, like warden. A container also uses less RAM and boots in seconds.

## Q004: Why does herald get VLAN tag 10 when warden got none?

warden's port is a trunk and herald's is an access port.

| | warden net1 | herald net0 |
|---|---|---|
| Tag | none | 10 |
| Port type | Trunk | Access |
| Carries | VLANs 10, 20, 30, 40 | VLAN 10 only |
| Who tags | Debian (`ens19.10` and so on) | Proxmox, so herald never sees tags |

## Q005: Does herald decide what can talk to other VLANs?

No, warden does. herald only answers DHCP and DNS questions. warden is the gateway (`.1`) of every VLAN, so anything leaving a VLAN goes through warden and nftables decides:

```
hexer (VLAN 40) -> warden: allowed to reach VLAN 20? -> familiar
herald (VLAN 10) -> warden: allowed to reach the internet? -> portal
```

herald is a guest in the building, and warden is the guard at every door.

## Q006: Why ID 210?

IDs match the zone: 210 is VLAN 10, 220 is VLAN 20, 230 is VLAN 30, 240 is VLAN 40. 201 and 202 are the network gear. I can tell where a box lives from its ID.

## Q007: Why is the search domain the wrong place for 10.255.0.1?

The search domain is a name suffix, not a server.

| Field | Holds | Example |
|---|---|---|
| DNS servers (`nameserver`) | Who to ask | `10.255.0.1` |
| DNS domain (`search`) | Suffix added to short names | `ws.lab`, so `ping ws-herald` tries `ws-herald.ws.lab` |

## Q008: What is `eth0@if34`?

herald's end of a virtual cable to baz. An LXC uses a veth pair: one end inside the container (`eth0`) and one on the host. `if34` is the index of the host-side interface on baz.

## Q009: Where did my home domain in resolv.conf come from?

I left the DNS domain blank when creating the container, so herald inherited baz's. Proxmox rewrites the `BEGIN PVE` block, so the fix is the CT's DNS tab, not editing the file by hand. I later set it to `ws.lab` ([I-09](../../docs/issues.md#i-09-my-home-domain-leaked-into-the-lab)).

## Q010: What's the difference between useradd and adduser?

`useradd` is the low-level tool and `adduser` is Debian's friendlier wrapper.

| | useradd | adduser |
|---|---|---|
| Style | Flags only | Asks questions |
| Home folder | Only with `-m` | Created |
| Password | Run `passwd` yourself | Asks for it |
| Shell | `/bin/sh` | bash |
| Available on | Every distro | Debian and Ubuntu |

```bash
useradd -m -s /bin/bash mave && passwd mave
adduser mave
```

## Q011: I ran useradd by mistake. How do I fix it?

Either delete the user and redo it, or finish it by hand. I finished it by hand ([write-up 004](../../writeups/004-useradd-instead-of-adduser.md)).

```bash
# redo
userdel <name> && adduser <name>

# or finish by hand
mkdir -p /home/<name>
cp -r /etc/skel/. /home/<name>/
chown -R <name>:<name> /home/<name>/
usermod -s /bin/bash <name>
passwd <name>
```

## Q012: Does fixing the user give it sudo?

No. Creating a user and giving it admin rights are separate steps.

```bash
apt install sudo
usermod -aG sudo <name>
```

`-a` means append. Without it, the user loses all its other groups. The change applies at the next login.

## Q013: Why "sudo: command not found"?

sudo wasn't installed on herald. `usermod -aG sudo` still works without the package because the `sudo` group exists by default. "command not found" means the program is missing, and "not in the sudoers file" means a permission problem. Fix: `apt install sudo` as root.

## Q014: Why does dhcp-range need a netmask for VLAN 20 and 40?

herald has no interface on those VLANs, so dnsmasq can't work out the mask by itself. For a local subnet it reads the mask from its own interface. For a relayed subnet it only gets the relay's giaddr (like `10.10.20.1`), and an address alone doesn't say how big the subnet is.

```
dhcp-range=set:victim,10.10.20.100,10.10.20.120,255.255.255.0,14d
```

## Q015: Why not use an infinite lease for stable IPs?

Rebuilt boxes would slowly drain the pool. A rebuilt VM gets a new MAC, so dnsmasq sees a new client and hands out a new address. With `infinite`, the old lease never expires, and its address stays reserved for a machine that no longer exists. After about 20 rebuilds the 21-address pool is empty.

A long but finite lease (`14d`) keeps addresses stable and still frees them. For a fixed address per box, a MAC reservation (`dhcp-host`) is the better tool. That's what hexer uses now.

## Q016: What does `nslookup 10.10.10.10` return, and what does it mean?

It's a reverse lookup: which name belongs to this address? nslookup turns the IP into `10.10.10.10.in-addr.arpa` and asks for its PTR record. The octets are reversed because DNS names read from most specific on the left to most general on the right.

When I first ran it from hexer, it returned herald's name under my home domain, answered from herald's `/etc/hosts`. The trailing dot in the answer means the name is fully qualified. Since the `ws.lab` zone went live, it returns `ws-herald.ws.lab.`

## Q017: How does dnsmasq decide where an answer comes from?

dnsmasq is a forwarder with a cache. For each query it checks its own data first (`/etc/hosts`, `address=`, `host-record=`, DHCP lease names), then its cache, and only then forwards upstream to portal.

So herald's `/etc/hosts` is served to every lab client. Anything added there becomes lab-wide DNS. That's also why both the short name and the full name worked: the hosts line lists the short name as an alias.

On a client, the hosts file is checked before DNS, in the order set by `/etc/nsswitch.conf`.

## Q018: Why was the A query answered locally but the AAAA forwarded?

The hosts line only has an IPv4 address, so herald had no local AAAA record and forwarded that query. The log showed the A answered from `/etc/hosts`, then the AAAA `forwarded` to `10.255.0.1` and coming back as `NODATA-IPv6`.

NXDOMAIN means the name doesn't exist. NODATA means the name exists but has no record of that type (the status is NOERROR with an empty answer).

It's harmless here because the client falls back to IPv4, but it does send an internal name upstream ([I-17](../../docs/issues.md#i-17-internal-names-leak-upstream)). I haven't confirmed why dnsmasq doesn't answer the missing AAAA locally.

## Q019: Why does a name in baz's hosts file give NXDOMAIN?

A hosts file only answers on its own machine. No DNS server knows the name.

`nslookup` sends a real DNS query and skips `/etc/hosts`. `getent hosts` follows `nsswitch.conf`, which checks the hosts file first. So on baz itself, `getent hosts` resolves baz's name but `nslookup` gets NXDOMAIN.

From hexer the query goes to herald (no record), then portal, then the home router (no record), so NXDOMAIN. baz is on the home LAN anyway, which the lab shouldn't reach.

To make a name resolve across the network, it needs a record on a server that clients ask, like `host-record=` in dnsmasq.
