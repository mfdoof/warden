# warden: scrolls of inquiry

Questions I had while building warden, in my own words, with what I found out.

| # | Question | Topic |
|---|---|---|
| [Q001](#q001-why-does-net1-get-no-vlan-tag) | Why does net1 get no VLAN tag? | Proxmox |
| [Q002](#q002-why-a-vm-and-not-a-container) | Why a VM and not a container? | Design |
| [Q003](#q003-how-do-i-get-the-checksum-for-download-from-url) | How do I get the checksum for Download from URL? | Install |
| [Q004](#q004-why-did-the-installer-fail-to-reach-a-mirror) | Why did the installer fail to reach a mirror? | Install |
| [Q005](#q005-is-it-okay-to-add-apt-sources-by-hand) | Is it okay to add apt sources by hand? | apt |
| [Q006](#q006-why-deb-command-not-found) | Why "deb: command not found"? | apt |
| [Q007](#q007-why-sudo-command-not-found) | Why "sudo: command not found"? | Users |
| [Q008](#q008-why-is-the-nameserver-1025501) | Why is the nameserver 10.255.0.1? | DNS |
| [Q009](#q009-what-does-ip_forward-do) | What does ip_forward do? | Routing |
| [Q010](#q010-what-is-99-forwardconf-and-why) | What is 99-forward.conf and why? | sysctl |
| [Q011](#q011-why-does-ens19-get-no-ip) | Why does ens19 get no IP? | VLAN |
| [Q012](#q012-why-do-all-vlan-interfaces-share-one-mac) | Why do all VLAN interfaces share one MAC? | VLAN |
| [Q013](#q013-whats-the-difference-between-nftables-and-iptables) | What's the difference between nftables and iptables? | Firewall |
| [Q014](#q014-which-dhcp-relay-and-why-not-isc-dhcp-relay) | Which DHCP relay, and why not isc-dhcp-relay? | DHCP |
| [Q015](#q015-why-give-dhcp-helper-heralds-ip-and-not-its-name) | Why give dhcp-helper herald's IP and not its name? | DHCP |
| [Q016](#q016-what-does-listening-on-0000-mean) | What does listening on 0.0.0.0 mean? | Networking |
| [Q017](#q017-whats-the-difference-between-input-forward-and-output) | What's the difference between input, forward and output? | Firewall |
| [Q018](#q018-what-does-ct-state-mean) | What does ct state mean? | Firewall |
| [Q019](#q019-why-do-heralds-dhcp-replies-need-their-own-rule) | Why do herald's DHCP replies need their own rule? | Firewall |
| [Q020](#q020-what-is-a-reverse-shell-and-why-is-it-blocked) | What is a reverse shell, and why is it blocked? | Security |
| [Q021](#q021-why-leave-output-on-policy-accept) | Why leave output on policy accept? | Firewall |

## Q001: Why does net1 get no VLAN tag?

Because it's the trunk and has to carry VLANs 10, 20, 30 and 40. With a tag, Proxmox makes the port an access port: one VLAN only, with the tag stripped. With no tag on a VLAN-aware bridge, every tagged frame reaches the VM untouched, and Debian handles the tags itself with `ens19.10`, `ens19.20` and so on.

net0 has no tag either, but for a different reason: vmbr11 isn't VLAN aware.

## Q002: Why a VM and not a container?

A firewall needs its own kernel.

| | Container (LXC) | VM |
|---|---|---|
| Kernel | Shares baz's | Its own |
| If someone escapes | They land on the Proxmox host | They stay in the VM |
| nftables and VLAN modules | Loaded on the host, may be restricted | Full control |
| Realism | Not like a real firewall | Like a real box |

My rule of thumb: containers for services, VMs for anything that enforces security.

## Q003: How do I get the checksum for Download from URL?

Open the Debian ISO folder in a browser, click `SHA256SUMS` (it's plain text), and copy the hash on the line for the ISO. In Proxmox, set the hash algorithm to SHA-256 and paste it into Checksum. Nothing downloads to my laptop: Proxmox fetches and checks the ISO itself.

## Q004: Why did the installer fail to reach a mirror?

There was no internet. The only NIC was on the transit link, which had no DHCP, and the path through portal wasn't set up yet. Picking another mirror doesn't help. The fix is to go back, answer "no" to the network mirror, and add sources once networking works ([write-up 002](../../writeups/002-debian-install-no-mirror.md)).

## Q005: Is it okay to add apt sources by hand?

Yes, that's what the file is for. The installer would have written the same lines. The release name has to match the OS (`trixie`), since mixing releases can break the system, and I only use the official `deb.debian.org` and `security.debian.org`. Debian 13 also supports the newer `/etc/apt/sources.list.d/debian.sources` format. Both work.

## Q006: Why "deb: command not found"?

`deb ...` lines are file content, not commands. Open the file in an editor, paste the lines inside, save, and then run `apt update`.

## Q007: Why "sudo: command not found"?

Debian skips installing sudo when you set a root password during install. As root you don't need it. Install `sudo` later for the normal user.

## Q008: Why is the nameserver 10.255.0.1?

portal forwards DNS for the lab.

At first warden asked the home router (`10.10.100.1`) directly. NAT rule 90 doesn't NAT traffic to the home LAN, so the home router saw the source `10.255.0.2`, had no route back to it, and the reply got lost.

Now warden asks portal on the same link, and portal asks the home router from its own address, which the router can answer:

```
warden -> portal (10.255.0.1) -> home router -> internet
```

As a bonus, the lab never talks to the home LAN directly.

## Q009: What does ip_forward do?

It lets Linux pass packets between interfaces, which turns a host into a router. It's off by default, so packets addressed to another machine get dropped. warden's whole job is to sit in the middle:

```
lab box -> ens19.x -> [warden] -> ens18 -> portal -> internet
```

It has nothing to do with VLAN tags. The subinterfaces handle those. A laptop doesn't need it because it never relays anything, and VyOS has it on by default.

## Q010: What is 99-forward.conf and why?

It's a kernel settings file that's read at every boot. `/etc/sysctl.d/` is the folder for these (Debian 13 has no `/etc/sysctl.conf`). The `99` sets the load order: the last file read wins, so it overrides package defaults. `forward` is just a label, and the `.conf` extension is required.

Setting it with `sysctl -w` alone is lost on reboot.

## Q011: Why does ens19 get no IP?

It only carries the VLANs. The addresses live on the VLAN interfaces on top of it. `inet manual` brings it up without an address, and `ens19.10@ens19` means VLAN 10 on ens19.

## Q012: Why do all VLAN interfaces share one MAC?

Subinterfaces inherit the parent NIC's MAC. Each VLAN is its own broadcast domain, and switches track MACs per VLAN, so there's no conflict.

## Q013: What's the difference between nftables and iptables?

Both control the kernel firewall (netfilter). nftables is the modern replacement.

| | iptables | nftables |
|---|---|---|
| Tools | `iptables`, `ip6tables`, `arptables`, `ebtables` | Just `nft` |
| IPv4 and IPv6 | Separate | One `inet` table |
| Tables and chains | Fixed, built in | You create only what you need |
| Lists | One rule per item | Sets |
| Updates | Reloads everything | Atomic |

I use nftables because it's the Debian 13 default, the whole firewall fits in one readable file, and it loads at boot. iptables still shows up in tutorials and Docker, and on modern Debian it's often a wrapper over nftables anyway.

## Q014: Which DHCP relay, and why not isc-dhcp-relay?

dhcp-helper.

| | dhcp-helper | dnsmasq in relay mode | isc-dhcp-relay |
|---|---|---|---|
| What it does | Relay only | Full DHCP/DNS server plus relay | Relay only |
| Status | Maintained | Maintained | Deprecated. ISC DHCP ended in 2022, and Kea has no relay |
| Extra work | None | Turn off DNS (`port=0`) | |

dhcp-helper keeps warden a firewall, and it's by the same author as dnsmasq.

## Q015: Why give dhcp-helper herald's IP and not its name?

So DHCP doesn't depend on DNS. A name has to be looked up first, and herald is the DNS server. If DNS broke, DHCP would break with it.

## Q016: What does listening on 0.0.0.0 mean?

It means accepting packets on any IPv4 address the machine has. With `0.0.0.0:67`, a packet to port 67 on any of warden's addresses reaches dhcp-helper, and the program then filters by interface (`-i`). With a specific address, like herald's `10.10.10.10:53` using `bind-dynamic`, the kernel drops packets for other addresses before the program sees them.

DHCP needs the wide bind, because clients have no IP yet and broadcast to `255.255.255.255`.

It's like a receptionist who answers every phone line and hangs up on some callers, compared to one with a single phone. When a service binds wide, the firewall is the real guarantee: nftables only allows port 67 from VLANs 20 and 40.

## Q017: What's the difference between input, forward and output?

It depends on who the packet is for.

| Chain | The packet is | Example |
|---|---|---|
| `input` | For warden | SSH to warden, DHCP to the relay, a ping to warden |
| `forward` | Passing through warden | SSH to herald, DNS to herald, lab to internet |
| `output` | From warden | Relay to herald, apt updates |

A packet never hits both input and forward. Think of warden as a post office: mail for the post office goes to its own desk (input), mail for others gets sorted and sent on (forward), and mail it writes itself goes out through output.

## Q018: What does ct state mean?

Connection tracking. The kernel remembers each connection and labels every packet.

| State | Meaning |
|---|---|
| `new` | First packet of a connection |
| `established` | Part of a connection seen in both directions |
| `related` | A new connection tied to an existing one, like ICMP errors |
| `invalid` | Doesn't fit any connection, so drop it |

The `ct state` line goes first in input and forward. Open sessions (like my SSH) survive reloads, and replies don't need their own rules, so I only write rules for `new` traffic.

Docs: the nftables wiki page on matching connection tracking, `man nft`, and `sudo conntrack -L` to see the table.

## Q019: Why do herald's DHCP replies need their own rule?

herald replies to the relay's gateway address (giaddr), not to the address that asked, so connection tracking doesn't see it as a reply. Conntrack only counts a packet as a reply if it's the exact reverse of the request.

```
Request:  10.10.10.1  -> 10.10.10.10   (relay asks herald)
Reply:    10.10.10.10 -> 10.10.20.1    (herald answers the giaddr)
```

The address is different, so the reply counts as `new` and the input policy drops it. herald logs that it sent the OFFER, but the client never gets it.

```
iifname "ens19.10" ip saddr 10.10.10.10 udp dport 67 accept
```

I added this rule from reasoning before I could test it. The first real DHCP test on 2026-11-06 confirmed it's needed ([I-11](../../docs/issues.md#i-11-the-dhcp-reply-rule-was-a-guess)).

## Q020: What is a reverse shell, and why is it blocked?

With a bind shell, the victim opens a port and the attacker connects in (attacker to victim, allowed here). With a reverse shell, the attacker listens and the victim connects out (victim to attacker, dropped here).

Real networks usually block inbound connections but allow outbound ones, which is why attackers prefer reverse shells. The defense is egress filtering.

My plan: first watch reverse shells fail and figure out why, as the defender. Later, uncomment "realistic mode" (victim to attacker on 443) and watch them work, as the attacker. Nothing drops them explicitly. No accept rule matches, so the policy drop catches them.

## Q021: Why leave output on policy accept?

warden's own traffic is trusted for now, and locking it down is a later hardening step. Output only covers what warden itself sends: relay to herald, apt, DNS and NTP. If warden were compromised, output rules wouldn't help much, because the attacker could change them. Switching to drop means listing every flow, and one miss breaks DHCP or updates. Later I'll allow only herald on 67, portal on 53 and 123, and 80/443 for apt ([I-05](../../docs/issues.md#i-05-wardens-output-chain-accepts-everything)).
