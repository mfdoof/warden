# 007: nftables looked enabled but never ran

Date: 2026-10-21. Build step 7 (nftables). Fixed.

## Symptom

`/etc/nftables.conf` existed and `systemctl status nftables` seemed to say "enabled". But `sudo nft list ruleset` was empty, and `journalctl -u nftables` said `-- No entries --`. Any rules in the file would have disappeared at the next reboot.

## Cause

An empty journal means the service never ran. A failed run would have left a log line. `systemctl is-enabled nftables` said `disabled`.

The "enabled" I saw was the preset on the Loaded line:

```
Loaded: loaded (...nftables.service; disabled; preset: enabled)
```

Debian ships nftables disabled, so a bad ruleset can't lock you out at boot. The preset is only the vendor's default suggestion.

## Fix

Enable it only after the ruleset works when applied by hand:

```bash
sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables.service
```

The symlink goes into `sysinit.target`, so the rules load before networking comes up.

## Check

`is-enabled` says enabled. After a reboot, `nft list ruleset` shows the table, `journalctl -u nftables -b` has entries, and the status is `active (exited)`.

## Lesson

`systemctl status` shows three different things: Loaded (enabled or disabled at boot), Active (running now), and the preset (a default only). Use `is-enabled` to be sure. `nft list ruleset` is what the kernel actually has.
