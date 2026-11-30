# Time (NTP)

Every box in the lab needs the same time, or logs from different boxes can't be lined up during an investigation. This is build step 6.5.

## Topology

```
public pool (2.debian.pool.ntp.org)
        |                         |
        v                         v
       baz <-- shares clock --- herald (LXC, can't set its own clock)

       portal --- NTP server for the lab (eth1) ---> warden, VLANs 10/20/30/40
```

portal is the only NTP server in the lab. Everything else is a client.

baz and portal sync from the same upstream pool on purpose, so every log in the lab traces back to one source. That source is still plain, unauthenticated NTP ([I-15](issues.md)).

herald is a container, so it can't set its own clock. It always shows baz's time. It can query portal to compare, but it can't sync from it.

warden and the lab VMs sync from portal (`10.255.0.1`) with `systemd-timesyncd`.

## Firewall rule (warden, forward chain)

```
iifname { "ens19.10", "ens19.20", "ens19.30", "ens19.40" } ip daddr 10.255.0.1 oifname "ens18" udp dport 123 accept
```

Lab VLANs can reach portal on UDP 123 and nothing else. warden's own NTP request doesn't need a rule, because it leaves through the output chain (accept) and the reply comes back as established.

## Commands

| Box | Command | What it shows |
|---|---|---|
| portal | `show service ntp` | NTP config (config mode) |
| portal | `sudo chronyc sources` | Servers. `^*` is the selected one, `^+` is combined with it, `^-` and `^?` aren't used |
| portal | `sudo chronyc tracking` | portal's own offset and stability |
| portal | `show ntp activity` | Which servers are online |
| baz | `sudo chronyc sources`, `chronyc tracking` | Same as on portal |
| warden | `timedatectl timesync-status` | Which server, offset, poll interval |
| warden | `systemd-analyze cat-config systemd/timesyncd.conf` | Confirms the drop-in is actually read |
| herald | `ntpdate -q 10.255.0.1` | Compares herald's clock to portal without changing anything |
| herald | `timedatectl` | Shows NTP inactive. That's normal for an LXC |

## Reading the output

Stratum is the number of hops from a reference clock. portal is its upstream's stratum plus one, and lab clients are portal's plus one.

Poll is the interval as a power of two in seconds (6 is 64 s, 10 is about 17 minutes). It grows as a source proves stable.

Reach is the last 8 replies as an octal bitmask. `377` means all 8 answered.

## Config locations

| Box | Where |
|---|---|
| portal | VyOS config tree (`set service ntp ...`), not a flat file |
| baz | `/etc/chrony/chrony.conf`, drop-ins in `/etc/chrony/sources.d/` |
| warden | `/etc/systemd/timesyncd.conf.d/warden.conf`. `timesyncd.conf.d` has to be a directory ([write-up 009](../writeups/009-timesyncd-drop-in-ignored.md)) |
| herald | none |

## Known issues

[I-14](issues.md): warden still falls back to the Debian pool if portal stops answering, with no alert.

[I-15](issues.md): portal and baz trust unauthenticated public servers. Spoofing NTP against them is a planned exercise.
