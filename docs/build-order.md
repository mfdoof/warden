# Build order

The lab is built in four phases. Two steps are gates: no attack runs until both pass.

## Phase 1: network (done)

- [x] **1. Plan.** Settle subnets, VLANs and VM resources. See [software-stack.md](software-stack.md).
- [x] **2. Bridges.** `vmbr10` is the isolated, VLAN-aware lab bridge with no physical port. `vmbr11` is the transit link. Docs: Proxmox wiki, Network Configuration.
- [x] **3. Router.** VyOS Stream on portal, eth0 on the home bridge and eth1 on transit, with NAT and a default route. Docs: docs.vyos.io (Installation, NAT).
- [x] **4. Firewall VM.** Debian on warden, one NIC on transit and one trunk NIC on the lab bridge. Docs: Debian Installation Guide.
- [x] **5. Routing.** `ip_forward=1`, VLAN subinterfaces 10/20/30/40 on warden, and static routes on portal back to the lab subnets. Docs: Debian wiki (NetworkConfiguration), VyOS static routes.
- [x] **6. DHCP and DNS.** dnsmasq in an LXC (herald) on VLAN 10, with dhcp-helper on warden relaying requests from each zone. warden stays firewall-only. Docs: `man dnsmasq`, `man dhcp-helper`.
  - 2026-11-06: end-to-end test with hexer passed (DISCOVER to ACK through herald).
  - 2026-11-18: lab DNS zone `ws.lab` with A and PTR records.
- [x] **6.5. Time.** portal serves NTP to the lab only. Lab boxes and warden sync from portal, and portal and baz share one upstream pool so logs line up. Docs: [ntp.md](ntp.md), docs.vyos.io (NTP), chrony.conf(5), systemd.timesyncd(5).
- [x] **7. nftables.** Default drop, lab blocked from the home LAN, rules between zones, saved to `/etc/nftables.conf` and enabled at boot. Docs: wiki.nftables.org.
  - **Gate:** reboot, then confirm the rules are still loaded. Passed 2026-10-29.

## Phase 2: machines (in progress)

- [ ] **8. Kali (hexer)** on VLAN 40. Installed, reachable over SSH from portal, address reserved on herald. Snapshot still to take. Docs: kali.org/docs.
- [ ] **9. Metasploitable (familiar)** on VLAN 20, with no internet access (enforced with a logged drop on warden). Docs: docs.rapid7.com.
- [ ] **10. Snapshots** of every VM.
- [ ] **11. Isolation test.** From Kali, ping and nmap the victim (should work), then try the home LAN and my home server (should fail). Docs: nmap.org/book.
  - **Gate:** the home LAN must be unreachable.

## Phase 3: defense

- [ ] **12. Monitor (seer)** on VLAN 30, running Wazuh or Security Onion.
- [ ] **13. Visibility.** Start with tcpdump on warden, then move to Open vSwitch port mirroring.
- [ ] **14. IDS.** Suricata on the monitor box.

## Phase 4: operate

- [ ] **15. Full cycle.** Attack, detect, analyze and write it up. Restore snapshots between runs.

## Later

- [ ] Swap the nftables firewall for FortiGate or pfSense, keeping the same subnets and VLANs.
