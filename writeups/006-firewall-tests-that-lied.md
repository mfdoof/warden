# 006: Firewall tests that lied

Date: 2026-10-29. Build step 7 (nftables). Fixed.

## Symptom

Three firewall tests gave results that looked meaningful but tested nothing, or tested the wrong thing.

Pinging the home router and `8.8.8.8` from herald as my normal user failed with:

```
ping: socket: Operation not permitted
ping: => missing cap_net_raw+p capability or setuid?
```

With sudo, the home LAN was blocked as expected. But the ping to `8.8.8.8` worked, even though only web traffic is allowed out.

## Cause

The first error came from herald, not the firewall. A normal user in an unprivileged container can't open raw sockets, so no packet ever left herald.

The home LAN being "blocked" didn't prove anything by itself either. portal's NAT rule 90 doesn't masquerade traffic to the home LAN, so the home router has no route back to the lab. That fails even with no firewall at all.

For the `8.8.8.8` ping, `nft list ruleset` showed the rules were loaded and correct. I had run that ping on warden, not herald. warden's own traffic goes through the output chain (accept), not forward.

## Fix

I reran the tests from herald with sudo. The ping to `8.8.8.8` was dropped, and DNS to `8.8.8.8` timed out, both as expected.

## Check

All 10 firewall tests passed, before and after a reboot.

## Lesson

Before trusting a test, ask which box, which user and which chain. An error message isn't a firewall drop (a drop is silent). A failure can have another cause, like no route back. Use TCP tests (`curl`, `nc`) for services, since ping only proves ICMP.
