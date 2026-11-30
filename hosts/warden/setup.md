# warden: incantations

warden is the lab's firewall and the gateway for every lab zone. It runs Debian 13.7 (trixie) as VM 202. All traffic between zones, and between the lab and the outside, passes through it.

| Interface | Bridge | VLAN | Address | Purpose |
|---|---|---|---|---|
| ens18 | vmbr11 | none | 10.255.0.2/30 | Transit to portal |
| ens19 | vmbr10 | trunk | none | Trunk, no IP |
| ens19.10 | vmbr10 | 10 | 10.10.10.1/24 | Gateway, services |
| ens19.20 | vmbr10 | 20 | 10.10.20.1/24 | Gateway, victim |
| ens19.30 | vmbr10 | 30 | 10.10.30.1/24 | Gateway, monitor |
| ens19.40 | vmbr10 | 40 | 10.10.40.1/24 | Gateway, attacker |

The config files are in [config/](config/).

## 1. Download the ISO

Why: get the installer onto baz and make sure it arrived intact.

In Proxmox: local, ISO Images, Download from URL. Use the Debian netinst URL, pick SHA-256, and paste this ISO's line from `SHA256SUMS` in the same folder. Check: the download finishes without a checksum error.

## 2. Create the VM

Why: a firewall with one NIC on transit and one trunk NIC on the lab bridge.

- ID 202, name `ws-warden`, pool `wardstone`
- 1 core (type `host`), 1024 MB, 8 GB disk (VirtIO SCSI single)
- net0 on vmbr11, VirtIO, firewall off, no VLAN tag
- net1 on vmbr10, VirtIO, firewall off, no VLAN tag, so it's a trunk

## 3. Install Debian offline

Why: the only uplink is transit, which has no DHCP and wasn't routed yet, so no mirror is reachable ([write-up 002](../../writeups/002-debian-install-no-mirror.md)).

Static address `10.255.0.2`, gateway `10.255.0.1`. Answer "no" to the network mirror, and only install the standard system utilities.

## 4. Transit address

Why: the link to portal, and a fix for the `/24` I typed during install.

`/etc/network/interfaces`:

```
auto ens18
iface ens18 inet static
    address 10.255.0.2/30
    gateway 10.255.0.1
```

```bash
systemctl restart networking
```

Check: `ip -4 a`, then ping `10.255.0.1` and `1.1.1.1`.

## 5. DNS

Why: warden resolves names through portal. Asking the home router directly fails because NAT rule 90 doesn't NAT that traffic ([write-up 003](../../writeups/003-lab-dns-to-home-router.md)). This needs portal's DNS forwarding to be set up first.

`/etc/resolv.conf`:

```
nameserver 10.255.0.1
```

Check: `ping -c 3 deb.debian.org`.

## 6. apt sources

Why: the offline install only knows about the CD.

Comment out the `deb cdrom:` line in `/etc/apt/sources.list` and add the trixie, trixie-updates and trixie-security lines (see [config/sources.list](config/sources.list)). Then `apt update`.

Check: no `Err:` or `Failed to fetch` lines.

## 7. SSH

Why: so I can manage warden from my laptop instead of the console.

```bash
apt install openssh-server
systemctl status ssh
```

## 8. IP forwarding

Why: this turns warden from a host into a router. Without it, the kernel drops packets meant for other machines.

`/etc/sysctl.d/99-forward.conf`:

```
net.ipv4.ip_forward=1
```

```bash
sysctl --system
sysctl net.ipv4.ip_forward     # should print 1
```

## 9. VLAN interfaces

Why: one gateway per lab zone on the trunk.

Add `ens19` as `manual` and one `ens19.<vlan>` block per zone to `/etc/network/interfaces` (full file in [config/interfaces](config/interfaces)), then restart networking.

Check: `ip -br a`, and `ip -br link` shows every `ens19.x` sharing ens19's MAC.

Watch the names. I once typed `auto ens10.20`, and VLAN 20 stayed down after boot.

## 10. Check portal's routes

Why: portal's lab routes only become active once `10.255.0.2` exists.

On portal, `show ip route` should now show each lab subnet as `S>*` via `10.255.0.2`.

## 11. DHCP relay

Why: DHCP broadcasts can't cross VLANs, so dhcp-helper forwards them to herald.

```bash
sudo apt install dhcp-helper
```

`/etc/default/dhcp-helper`:

```
DHCPHELPER_OPTS="-s 10.10.10.10 -i ens19.20 -i ens19.40"
```

```bash
sudo systemctl restart dhcp-helper
sudo ss -ulpn                    # dhcp-helper on 0.0.0.0:67
systemctl status dhcp-helper
```

`-s` uses herald's IP rather than its name, so the relay doesn't depend on DNS. It's one `-i` per interface, with no commas. I removed the package's default `-b eth0`. The wide `0.0.0.0:67` bind is normal for DHCP, and the firewall limits it ([I-07](../../docs/issues.md#i-07-dhcp-helper-listens-on-every-interface)).

## 12. nftables

Why: drop by default, block the lab from the home LAN, and only allow the flows the lab needs.

Before starting:

```bash
sudo nft list ruleset               # empty
systemctl is-enabled nftables       # disabled by default on Debian
cp /etc/nftables.conf nftables.conf.orig
```

A rule reads as matches followed by a verdict: interface, source, destination, port, then accept or drop. `input` is traffic to warden, `forward` is traffic through warden, and `output` is traffic from warden.

Apply it with the Proxmox console open, in case I lock myself out:

```bash
sudo nft -c -f /etc/nftables.conf   # check only. No output means OK
sudo nft -f /etc/nftables.conf      # apply
sudo nft list ruleset               # what the kernel actually has
sudo systemctl enable nftables      # load at boot
sudo reboot
```

If I lock myself out: `sudo nft flush ruleset` from the console.

After the reboot, `sudo nft list ruleset`, `journalctl -u nftables -b`, and `systemctl status nftables` (shows `active (exited)`). Enabling the service mattered: on my first try the rules never loaded at boot ([write-up 007](../../writeups/007-nftables-enabled-never-ran.md)).

When testing, test from the right box, and test what should fail as well as what should work ([write-up 006](../../writeups/006-firewall-tests-that-lied.md)).

## 13. Timezone

```bash
sudo timedatectl set-timezone Asia/Manila
```

Same zone on every lab box, so logs line up ([write-up 008](../../writeups/008-timezone-mismatch.md)).

## 14. Time sync from portal

Why: one time source for the whole lab ([I-02](../../docs/issues.md#i-02-lab-vms-had-no-time-sync)).

The forward rule from step 12 lets the lab VLANs reach `10.255.0.1` on UDP 123. warden's own NTP doesn't need a rule, because it goes out through `output` and the reply comes back as established.

```bash
sudo mkdir -p /etc/systemd/timesyncd.conf.d     # a directory, not a file
# then create warden.conf inside it, see config/
sudo systemctl restart systemd-timesyncd
```

Check: `timedatectl timesync-status` shows `Server: 10.255.0.1`, and `systemd-analyze cat-config systemd/timesyncd.conf` lists `warden.conf`. My first attempt saved the drop-in as a file instead of inside a directory, and it was silently ignored ([write-up 009](../../writeups/009-timesyncd-drop-in-ignored.md)).
