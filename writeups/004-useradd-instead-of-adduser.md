# 004: herald user created with useradd instead of adduser

Date: 2026-10-19. herald, first admin user. Fixed.

## Symptom

I meant to run `adduser doof` and ran `useradd doof`. It asked no questions and set no password.

## Cause

`getent passwd doof` showed what was missing:

```
doof:x:1000:1000::/home/doof:/bin/sh
```

The fields are name, password placeholder, UID, GID, comment, home and shell. The home path was set, but the folder didn't exist. The shell was `/bin/sh`, with no tab completion or history. With no password, the account couldn't log in.

`useradd` is the low-level tool and only does what you pass as flags. `adduser`, Debian's wrapper, sets up the home folder, the default files, the shell and the password for you.

## Fix

I did by hand what `adduser` would have done, instead of deleting the user:

```bash
mkdir -p /home/doof
chown -R doof:doof /home/doof
usermod -s /bin/bash doof
passwd doof
usermod -aG sudo doof
```

I missed two things at first and added them after:

```bash
cp -r /etc/skel/. /home/doof/     # default .bashrc and .profile
chown -R doof:doof /home/doof/
apt install sudo                  # the container template has no sudo
```

## Check

`getent passwd doof` ends in `/bin/bash`. `ls -la /home/doof` shows `.bashrc` and `.profile` owned by doof. `id doof` lists `27(sudo)`. After logging in as doof, `sudo whoami` prints `root`. The first try said "command not found", because sudo wasn't installed yet.

## Lesson

On Debian, type `adduser` by hand, and use `useradd` with explicit flags (`-m -s /bin/bash`) in scripts. Creating a user and granting sudo are separate steps. `-aG` needs the `a`, or the user is removed from every other group, and group changes apply at the next login. "command not found" means the program is missing. "not in the sudoers file" is a permission problem.
