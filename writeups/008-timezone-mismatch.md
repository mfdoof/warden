# 008: Timezone mismatch and the "PST" trap

Date: 2026-10-19. Build step 6. Fixed.

## Symptom

Logs from warden and herald were 8 hours apart. herald's dnsmasq log said `09:47 UTC`, and warden's dhcp-helper log said `21:20 PST`. I assumed warden was on Pacific time, and tried `sudo apt install timedatectl`, which failed with `Unable to locate package`.

## Cause

`timedatectl` didn't need installing. It's part of systemd. It showed warden was on UTC by then.

21:20 Philippine Standard Time is 13:20 UTC, which matched. "PST" was UTC+8, not Pacific. The boxes were set to different zones, and the abbreviation means two different things.

A command isn't the same as a package. `dpkg -S $(which timedatectl)` shows which package owns it.

## Fix

Set every box to the same zone, by name:

```bash
sudo timedatectl set-timezone Asia/Manila    # warden, herald
# portal (VyOS): set system time-zone Asia/Manila, commit, save
```

## Check

warden, herald and portal are all on `Asia/Manila`. `System clock synchronized: yes` and `RTC in local TZ: no`.

## Lesson

Use one timezone for the whole lab, set by zone name, never by abbreviation. Before installing a command, check whether it already exists (`which`) and which package owns it.
