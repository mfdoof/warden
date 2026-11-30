# 012: Kali had no network: wrong interface name and a stray character

Date: 2026-11-06. Build step 8 (Kali) and the step 6 DHCP test. Fixed.

## Symptom

hexer's install finished, but it had no network at all. It didn't even try DHCP.

`ip -4 a` showed only `lo`. `ip link show` showed `eth0` with the right MAC, but `state DOWN`. Bringing it up and running `dhclient eth0` failed with `dhclient: command not found`, because the minimal install doesn't include it. `systemctl status networking` said `active (exited)`, so it had already run at boot.

## Cause

There were two separate bugs, found one after the other.

`/etc/network/interfaces` named `ens18`. That was the installer's guess, but the running kernel had named the interface `eth0`, so nothing configured it.

After I fixed the name, `sudo systemctl restart networking` failed with `option with empty value` and `couldn't read interfaces file`. `journalctl -xeu networking.service` pointed at the exact line, and reopening the file showed a stray `i` on its own line, left over from my edit.

What helped: I checked the link state before touching DHCP, which proved the interface existed, so it was config and not hardware. I checked which network stack was actually running (there was no NetworkManager unit at all) before reaching for other DHCP tools. And I read the config file instead of assuming it was right.

## Fix

```bash
sudo nano /etc/network/interfaces
# allow-hotplug ens18  ->  allow-hotplug eth0
# iface ens18 inet dhcp  ->  iface eth0 inet dhcp
# delete the stray "i" line
sudo systemctl restart networking
ip -4 a
```

## Check

eth0 got an address from the pool. On herald, `journalctl -u dnsmasq -f` showed OFFER, REQUEST and ACK for hexer. That passed the build step 6 gate and confirmed the herald-to-relay reply rule is needed ([I-11](../docs/issues.md#i-11-the-dhcp-reply-rule-was-a-guess)).

## Lesson

Check the link state (`ip link show`) before reaching for a DHCP client. "No IP" and "link down" are different problems. Don't trust the installer's predicted interface name, confirm it with `ip link show`. After editing a config file by hand, `journalctl -xeu <service>` or rereading the file beats guessing. Here it named the exact line.
