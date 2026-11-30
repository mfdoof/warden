# portal: scrolls of inquiry

Questions I had while building portal, in my own words, with what I found out.

| # | Question | Topic |
|---|---|---|
| [Q001](#q001-is-vyos-free) | Is VyOS free? | Licensing |
| [Q002](#q002-what-should-i-name-the-image) | What should I name the image? | Install |
| [Q003](#q003-kvm-or-serial-console) | KVM or serial console? | Install |
| [Q004](#q004-why-doesnt-set-service-ssh-port-2202-work) | Why doesn't `set service ssh port 2202` work? | SSH |
| [Q005](#q005-why-does-clear-say-incomplete-command) | Why does `clear` say incomplete command? | CLI |
| [Q006](#q006-what-does-the-default-route-command-mean) | What does the default route command mean? | Routing |
| [Q007](#q007-how-do-i-read-show-ip-route) | How do I read `show ip route`? | Routing |
| [Q008](#q008-why-is-there-a-connected-route-for-102550030) | Why is there a connected route for 10.255.0.0/30? | Routing |
| [Q009](#q009-what-do-the-nat-commands-do-and-how-do-i-tighten-them) | What do the NAT commands do and how do I tighten them? | NAT |
| [Q010](#q010-where-does-exclude-come-from-and-why-is-it-rule-90) | Where does `exclude` come from, and why is it rule 90? | NAT |
| [Q011](#q011-why-would-a-packet-go-to-my-home-lan-at-all) | Why would a packet go to my home LAN at all? | NAT |
| [Q012](#q012-why-is-the-next-hop-for-the-lab-zones-1025502) | Why is the next hop for the lab zones 10.255.0.2? | Routing |
| [Q013](#q013-in-a-real-network-is-the-switch-before-or-after-the-firewall) | In a real network, is the switch before or after the firewall? | Topology |
| [Q014](#q014-how-do-i-delete-a-wrong-value-in-vyos) | How do I delete a wrong value in VyOS? | CLI |

## Q001: Is VyOS free?

Yes, Rolling and Stream are free. Rolling is bleeding edge with no stability promise. Stream comes out quarterly as a preview of the next LTS, and it's what Wardstone uses. Prebuilt LTS images need a subscription, though you can build LTS yourself for free.

## Q002: What should I name the image?

Keep the default (`2026.03`). VyOS can keep several images side by side, and the name is how you tell them apart when you upgrade or roll back.

```
show system image
set system image default-boot <name>
```

## Q003: KVM or serial console?

KVM. That's the VM's virtual screen, and Proxmox noVNC shows it without any setup. Serial needs a serial port added to the VM and the xterm.js console, or you get a blank screen after boot.

## Q004: Why doesn't `set service ssh port 2202` work?

It's usually one of these:

1. I wasn't in config mode. Run `configure` first (the prompt changes to `#`).
2. I didn't `commit` (apply) and `save` (keep after reboot).
3. A fresh VyOS has no IP, so nothing can reach SSH.
4. The ISO was still attached, so I booted the live system and lost my changes.
5. I forgot the port when connecting: `ssh -p 2202 vyos@<ip>`.

## Q005: Why does `clear` say incomplete command?

In VyOS, `clear` is a family of commands and needs a subcommand, like `clear interfaces counters`. To clear the screen, use `clear console` or Ctrl+L.

## Q006: What does the default route command mean?

`set protocols static route 0.0.0.0/0 next-hop 10.10.100.1` means "anything I don't know where to send, give to the home router."

`protocols static` is a route I typed in by hand. `0.0.0.0/0` matches every address, which makes it the default route. `next-hop 10.10.100.1` is the home router.

A router only knows its directly connected networks, so the default route is the catch-all. The most specific route always wins: a `/32` beats a `/24`, which beats `/0`. It's like mail: you deliver on your own street, and everything else goes to the post office.

## Q007: How do I read `show ip route`?

Each line is a destination and how to get there.

```
S>* 0.0.0.0/0 [1/0] via 10.10.100.1, eth0, weight 1, 00:01:18
C>* 10.10.100.0/24 is directly connected, eth0
L>* 10.10.100.201/32 is directly connected, eth0
```

The first letter is the type: `S` static, `C` connected, `L` local (the router's own IP). `>` means it's the selected best route and `*` means it's installed. `[1/0]` is administrative distance and metric. Distance is how much the router trusts the source (connected is 0, static is 1), and lower wins. The time at the end is the route's age.

| Destination | Matches | Goes to |
|---|---|---|
| 10.10.100.201 | /32 | The router itself |
| 10.10.100.50 | /24 | Straight out eth0 |
| 1.1.1.1 | /0 | 10.10.100.1 |

## Q008: Why is there a connected route for 10.255.0.0/30?

Giving eth1 the address `10.255.0.1/30` tells VyOS that subnet is on eth1, so it adds a `C` route for the subnet and an `L` route for its own address.

A `/30` has 4 addresses and 2 usable ones, which fits a link between exactly two boxes:

| Address | Use |
|---|---|
| 10.255.0.0 | Network |
| 10.255.0.1 | portal (eth1) |
| 10.255.0.2 | warden |
| 10.255.0.3 | Broadcast |

I used `10.255.x.x` so transit links stand out from the lab zones and the home LAN.

## Q009: What do the NAT commands do and how do I tighten them?

Source NAT rewrites the lab addresses to portal's own address (`10.10.100.201`) when traffic leaves eth0.

| Part | Meaning |
|---|---|
| `nat source` | Change the source address of outgoing packets |
| `rule 100` | Rule number. Lower numbers run first |
| `outbound-interface name eth0` | Only traffic leaving eth0 |
| `source group ...` | Which senders the rule applies to |
| `translation address masquerade` | Use eth0's current address as the new source |
| `exclude` | Matching traffic isn't NATed at all |

The home router doesn't know `10.10.10.0/24` exists. With NAT it only sees portal's address, so replies come back to portal, and portal translates them back.

My first version used `10.0.0.0/8`, which was too loose because it also covers the home LAN. The tighter version uses a network group with only the four lab zones and transit, plus rule 90, so lab traffic to the home LAN is never NATed.

NAT isn't security. It doesn't block anything. That's the firewall's job.

## Q010: Where does `exclude` come from, and why is it rule 90?

`exclude` is a real VyOS option, but it's missing from the NAT44 docs page. I found it in the `vyos-1x` source (`interface-definitions/include/nat-exclude.xml.i`), where the help text says it excludes matching packets from NAT. Pressing Tab on the box confirms it.

NAT rules are checked from the lowest number up, and the first match wins. Rule 90 matches traffic leaving eth0 for `10.10.100.0/24` and leaves it unchanged, so rule 100 never sees it.

Why skip NAT there? If that traffic were NATed, it would hide the real lab address behind portal's and look like normal router traffic. warden should block it anyway, so rule 90 is a second layer.

Numbering in gaps leaves room to add rules later without renumbering. Exceptions get lower numbers than the general rule they're an exception to.

| Rule | Purpose |
|---|---|
| 90 | Exception: don't NAT traffic to the home LAN |
| 100 | General: masquerade lab traffic to the internet |
| 101 to 199 | Room for later |

## Q011: Why would a packet go to my home LAN at all?

A typo in an nmap target, a tool that scans "nearby" networks, or malware on the victim trying to spread. The path exists (hexer, warden, portal, eth0, home LAN). The firewall should stop it, and rule 90 is the backup.

With `exclude`, the packet keeps its real lab address. It shows up in logs as the actual lab box, and home devices have no route back to it, so the connection fails. Without rule 90, rule 100 would disguise it as portal and the replies would work.

## Q012: Why is the next hop for the lab zones 10.255.0.2?

That's warden's transit address. The lab zones sit behind warden, not directly on portal.

```
portal ---vmbr11--- warden ---vmbr10--- lab zones
  .1     transit      .2
```

Without these routes, replies to `10.10.10.x` would match the default route and go back out to the home router, the wrong way. A next hop has to be on a directly connected network: portal can reach `10.255.0.2` through eth1, but it can't reach `10.10.10.1`. The routes only become active (`S>*`) once warden is up on `10.255.0.2`.

## Q013: In a real network, is the switch before or after the firewall?

After: internet, router, firewall, switch, PCs. The switch connects the inside devices, and the firewall guards the door. Bigger networks sometimes have a small edge switch in front of the firewall (for redundant firewalls or a DMZ), but the switch users plug into is always behind it.

| Real network | Wardstone |
|---|---|
| Router | portal |
| Router to firewall link | vmbr11 |
| Firewall | warden |
| Switch | vmbr10 |
| PCs | hexer, familiar, seer |

## Q014: How do I delete a wrong value in VyOS?

Use the same path as `set`, but start with `delete`.

```
configure
delete firewall group network-group WS-LAB network 10.10.230.0/24
set firewall group network-group WS-LAB network 10.10.30.0/24
compare
commit ; save ; exit
```

With a value, `delete` removes only that value. Without one (`delete firewall group network-group WS-LAB`), it removes the whole node and everything under it. `discard` throws away uncommitted changes, and `rollback <n>` goes back to an older commit (it reboots).
