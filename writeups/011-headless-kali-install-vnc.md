# 011: Headless Kali install and the wrong VNC display

Date: 2026-11-06. Build step 8 (Kali). Fixed.

## Symptom

I needed to see hexer's installer screen, but I only had a terminal and SSH to baz, from outside my home network, with no Proxmox web GUI. Setting a VNC password kept failing with "No VNC display is present", or it seemed to work but the password didn't match when I connected.

`qm vncproxy 240` from the shell failed with `LC_PVE_TICKET not set, VNC proxy without password is forbidden`.

## Cause

`qm vncproxy` is meant to be driven by the Proxmox backend as a stdin/stdout proxy, not run by hand. The error message says what it needs, and I read it literally instead of retrying.

So I added my own VNC listener with `args: -vnc 127.0.0.1:77,password=on` and reached it through the SSH connection, instead of binding it to every address. `set_password vnc <pw>` with no `-d`, and my guesses `-d vnc77` and `-d 77`, failed or silently set the wrong display.

`ps aux | grep qemu.*240` showed two `-vnc` flags on the running process: Proxmox's own default (a Unix socket) and the one I added. Proxmox always runs its own VNC server for each VM, so `args:` creates a second one. QEMU's monitor names displays by an internal id that it assigns itself, not by the address or port you give it. `info vnc` in `qm monitor 240` listed both by their real names: `vnc2` for mine and `default` for Proxmox's.

## Fix

```bash
# on baz
qm set 240 --args "-vnc 127.0.0.1:77,password=on"
qm stop 240 ; qm start 240          # args only apply when the process starts

qm monitor 240
(qemu) info vnc                     # read the real display id first
(qemu) set_password vnc <password> -d vnc2
```

```bash
# on the laptop, in its own terminal, kept open
ssh -L 5977:localhost:5977 <baz>
open vnc://localhost:5977
```

## Check

`info vnc` showed both displays after setting the password, and Screen Sharing through the tunnel reached the Kali installer.

## Lesson

`qm vncproxy` is backend plumbing, not a command to run directly. A VM always has Proxmox's own VNC server as well as anything added through `args:`, so check `info vnc` for the real display id before using `set_password -d`. Bind a temporary listener to `127.0.0.1` and reach it through an SSH tunnel, especially from outside the home network.
