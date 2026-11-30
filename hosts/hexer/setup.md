# hexer: incantations

hexer is the attacker box. It runs Kali Linux 2026.3 (installer image, no desktop) as VM 240 on VLAN 40.

| Interface | Bridge | VLAN tag | Address | Purpose |
|---|---|---|---|---|
| eth0 | vmbr10 | 40 | 10.10.40.112 (DHCP reservation) | Attacker zone |

The installer guessed the interface would be called `ens18`, but the kernel named it `eth0`. Check with `ip link show` instead of trusting the installer ([write-up 012](../../writeups/012-kali-dhcp-wrong-interface.md)).

## 1. Download and verify the ISO

Why: make sure the image is genuine before installing.

```bash
# on baz
cd /var/lib/vz/template/iso
wget https://cdimage.kali.org/kali-2026.3/kali-linux-2026.3-installer-amd64.iso
sha256sum kali-linux-2026.3-installer-amd64.iso
```

Check: the hash matches the installer line (not the live one) in that folder's checksum list.

## 2. Create the VM

Why: 2 cores, 4 GB RAM and a 20 GB disk on VLAN 40, in the same style as warden.

```bash
qm create 240 \
  --name hexer --pool wardstone \
  --sockets 1 --cores 2 --cpu host \
  --memory 4096 \
  --net0 virtio,bridge=vmbr10,tag=40 \
  --scsihw virtio-scsi-single \
  --scsi0 local-lvm:20,iothread=1,ssd=1 \
  --ide2 local:iso/kali-linux-2026.3-installer-amd64.iso,media=cdrom \
  --boot order=ide2\;scsi0 \
  --ostype l26
```

## 3. Install over VNC without the Proxmox web GUI

Why: I didn't have the web GUI available. `qm vncproxy` is backend plumbing that needs a Proxmox ticket and fails when run directly. So I added a separate VNC listener bound to localhost and reached it through an SSH tunnel, without exposing it on the LAN ([write-up 011](../../writeups/011-headless-kali-install-vnc.md)).

```bash
qm set 240 --args "-vnc 127.0.0.1:77,password=on"
qm stop 240 ; qm start 240     # args only apply when the process starts
qm monitor 240
(qemu) info vnc                 # read the real display id, don't assume it
(qemu) set_password vnc <password> -d vnc2
```

From the laptop, in its own terminal:

```
ssh -L 5977:localhost:5977 <baz>
open vnc://localhost:5977
```

Installer choices: default language and keyboard, hostname `hexer`, domain left blank, the whole disk in one partition, and no desktop.

The VNC `args:` line is still in the VM config. It only listens on localhost, but I should remove it once I don't need it.

## 4. Fix networking

Why: after the first boot, eth0 was down and never tried DHCP.

`ip link show` showed eth0 present but DOWN, so it was a config problem, not hardware. `/etc/network/interfaces` named `ens18`. I changed both lines to `eth0` (and removed a stray `i` I'd typed on its own line):

```
allow-hotplug eth0
iface eth0 inet dhcp
```

```bash
sudo systemctl restart networking
ip -4 a
```

Check: eth0 got an address from the `.100` to `.120` pool.

## 5. End-to-end DHCP test

Why: this was the gate for build step 6.

On herald, `sudo journalctl -u dnsmasq -f` showed OFFER, REQUEST and ACK for hexer. That proved the whole chain: hexer to warden's relay, to herald, and back. It also proved the herald-to-relay reply rule is really needed ([I-11](../../docs/issues.md#i-11-the-dhcp-reply-rule-was-a-guess)).

hexer got `.113` instead of `.100`. The lease file had two entries for the same MAC with different client-identifier types: one from the installer's early DHCP probe (`.112`, no hostname) and one from the installed system (`.113`). dnsmasq treats a different client ID as a new client, even with the same MAC.

## 6. Open internet for installs

Why: the attacker zone has no internet by default. I open it by hand when I need to install something ([I-16](../../docs/issues.md#i-16-the-attackers-internet-access-is-switched-by-hand)).

On warden, uncomment this line in the forward chain, then check and reload:

```
iifname "ens19.40" oifname "ens18" tcp dport { 80, 443 } accept
```

```bash
sudo nft -c -f /etc/nftables.conf && sudo nft -f /etc/nftables.conf
```

## 7. apt sources

Why: after install, `sources.list` only had a commented-out `deb cdrom:` line and `sources.list.d/` was empty, so apt had nothing to use. I think the unusual install method is why no network mirror was set up.

Kali 2026.2 and later use the DEB822 format. I created `/etc/apt/sources.list.d/kali.sources` ([config/kali.sources](config/kali.sources)), following kali.org's docs on apt sources. The `Signed-By:` line pointing at the keyring is required.

Check: `sudo apt update` works.

## 8. SSH

```bash
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
systemctl status ssh
```

`preset: disabled` on the ssh service is only the distro's default suggestion. `enable --now` overrides it on purpose.

sshd listens on port 2202, the same port as portal's SSH. It listens on every address, so the firewall is the real boundary, the same as on herald and warden. On warden, the forward rule allows only portal to reach hexer on that port:

```
iifname "ens18" ip saddr 10.255.0.1 ip daddr 10.10.40.112 tcp dport 2202 accept
```

Check from portal: `ssh -p 2202 doof@10.10.40.112`. The port in the command, the port sshd listens on, and the port in warden's rule all have to match. If one is different, warden finds no matching rule, drops the packets, and the connection just hangs instead of being refused.

## 9. Time sync from portal

Why: one time source for the whole lab ([I-02](../../docs/issues.md#i-02-lab-vms-had-no-time-sync)).

`/etc/systemd/timesyncd.conf.d/hexer.conf` ([config/timesyncd-hexer.conf](config/timesyncd-hexer.conf)):

```
[Time]
NTP=10.255.0.1
```

```bash
sudo systemctl restart systemd-timesyncd
timedatectl timesync-status       # Server: 10.255.0.1, stratum 3
```

## 10. Fixed address

Why: warden's SSH rule points at one address, and a normal lease can change ([I-19](../../docs/issues.md#i-19-hexers-address-was-a-plain-dhcp-lease)).

herald has a `dhcp-host` reservation for hexer's MAC at `.112` (see [herald setup](../herald/setup.md#7-dhcp-reservation-for-hexer)). To move hexer onto it, I released the old lease and asked for a new one:

```bash
sudo dhcpcd -k eth0     # release only, doesn't ask for a new lease
sudo dhcpcd eth0        # start over with DISCOVER
```

The release never reached herald. It's sent unicast and warden drops it ([I-20](../../docs/issues.md#i-20-unicast-dhcp-to-herald-is-dropped)). The new request was a broadcast, so the relay handled it, and herald's log showed `DHCPACK(eth0) 10.10.40.112` with the `known` tag.

`hexer.ws.lab` resolves forward and backward, because dnsmasq registers DHCP clients under `ws.lab` itself.

## Still to do

Take a snapshot (build step 10), and capture `qm config 240` and the network config for [config/](config/).
