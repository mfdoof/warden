# 009: timesyncd drop-in ignored because it was a file

Date: 2026-10-30. Lab time sync (I-02). Fixed.

## Symptom

I pointed warden's NTP at portal in a drop-in, but systemd never read it.

The header of `timesyncd.conf` says to create drop-ins in `/etc/systemd/timesyncd.conf.d/`. I copied the whole file and saved it as `/etc/systemd/timesyncd.conf.d`.

## Cause

vim's status bar showed the path ending in `.conf.d`, not `.conf.d/<name>.conf`. In `ls /etc/systemd`, `network`, `system` and `user` were blue (directories), and `timesyncd.conf.d` was white, a regular file.

systemd only reads `*.conf` files inside a `.conf.d` directory. I'd created a file where a directory was expected.

## Fix

```bash
sudo rm /etc/systemd/timesyncd.conf.d
sudo mkdir /etc/systemd/timesyncd.conf.d
# then created warden.conf inside it: [Time] and NTP=10.255.0.1
sudo systemctl restart systemd-timesyncd
```

## Check

`systemd-analyze cat-config systemd/timesyncd.conf` lists `warden.conf`, and `timedatectl timesync-status` shows server `10.255.0.1`.

## Lesson

`.d` means directory. Check with `ls -ld` (the first character is `d`) or `systemd-analyze cat-config`. A drop-in only needs the section header and the lines you change. Commented `#Key=value` lines are defaults that still apply.
