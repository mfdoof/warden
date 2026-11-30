# 001: Lab bridges missing from the Proxmox GUI

Date: 2026-10-17. Build step 3 (adding portal's second NIC). Fixed.

## Symptom

`vmbr11` didn't show up in the bridge dropdown when I added a second NIC to portal, even though the bridge existed and was up.

I had started creating `vmbr10` in the GUI but never clicked Apply. Then I created `vmbr10` and `vmbr11` by editing `/etc/network/interfaces` in the terminal and ran `ifreload -a`. `ip -br link` showed both bridges working, but the GUI didn't list them.

## Cause

`ip -br link show type bridge` showed both bridges up, so the system itself was fine. `grep` found both in the main interfaces file, and the syntax was valid, including `bridge-ports none`.

System, Network in the GUI showed "Pending changes", with a diff against `/etc/network/interfaces.new`. That file was from 11:42, my old GUI attempt. The real file was from 11:58, my terminal edit.

When you don't apply a GUI change, Proxmox saves it to `interfaces.new`. While that file exists, the GUI shows it instead of the real config, which hid my newer terminal edits.

## Fix

Throw away the stale pending changes. Don't click Apply, because that would overwrite the working config.

```bash
sudo rm /etc/network/interfaces.new
```

The Revert button in System, Network deletes the same file. That's what I used.

## Check

No more "Pending changes". `vmbr10` and `vmbr11` are listed as Linux bridges, and `vmbr11` can be picked for portal's net1.

## Lesson

Don't mix GUI and terminal network edits. If you use the GUI, Apply or Revert right away. If you edit the file, check for `interfaces.new` first.
