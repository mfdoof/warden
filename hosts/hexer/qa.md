# hexer: scrolls of inquiry

Questions I had while building hexer, in my own words, with what I found out.

| # | Question | Topic |
|---|---|---|
| [Q001](#q001-why-did-hexer-get-113-and-not-100-the-first-address-in-the-pool) | Why did hexer get `.113` and not `.100`, the first address in the pool? | DHCP |
| [Q002](#q002-why-didnt-networking-work-right-after-install) | Why didn't networking work right after install? | Network |
| [Q003](#q003-why-did-qm-vncproxy-240-refuse-to-run) | Why did `qm vncproxy 240` refuse to run? | Proxmox |
| [Q004](#q004-why-was-apt-empty-after-install) | Why was apt empty after install? | apt |
| [Q005](#q005-what-is-the-deb822-format) | What is the DEB822 format? | apt |
| [Q006](#q006-does-hexerwslab-need-a-dns-record) | Does `hexer.ws.lab` need a DNS record? | DNS |
| [Q007](#q007-what-are-t1-and-t2) | What are T1 and T2? | DHCP |

## Q001: Why did hexer get `.113` and not `.100`, the first address in the pool?

There were two DHCP conversations. The installer did an early probe and got `.112` with no hostname, then the installed system asked again and got `.113` with the hostname `hexer`. They used different client-identifier types, and dnsmasq treats a different client ID as a different client, even with the same MAC. More in [setup step 5](setup.md#5-end-to-end-dhcp-test).

## Q002: Why didn't networking work right after install?

`/etc/network/interfaces` named `ens18`, but the real interface is `eth0`, so nothing was configured for it ([write-up 012](../../writeups/012-kali-dhcp-wrong-interface.md)).

## Q003: Why did `qm vncproxy 240` refuse to run?

It's backend plumbing that the Proxmox web GUI drives with its own ticket system. It isn't meant to be run by hand ([write-up 011](../../writeups/011-headless-kali-install-vnc.md)).

## Q004: Why was apt empty after install?

The installer left only a commented-out `deb cdrom:` line and set up no network mirror. My best guess is the unusual install over VNC and SSH, but I haven't confirmed it. See [setup step 7](setup.md#7-apt-sources).

## Q005: What is the DEB822 format?

A newer way to write apt sources. Each source is a block of fields in a `.sources` file, instead of one long line in `sources.list`. Kali uses it from 2026.2 on. It needs `Types:`, `URIs:`, `Suites:`, `Components:` and `Signed-By:`.

## Q006: Does `hexer.ws.lab` need a DNS record?

No. hexer sends its hostname when it asks for a lease, and because herald has `domain=ws.lab`, dnsmasq registers `hexer.ws.lab` for that lease by itself. The reverse lookup works too. The name follows whatever address hexer has. A firewall rule doesn't, which is why hexer also got a reserved address.

## Q007: What are T1 and T2?

The two timers a DHCP client uses to keep its lease. herald sends them as options 58 and 59.

At T1 (half the lease, 7 days here), the client asks the server that gave it the lease for an extension. It knows that server, so it sends unicast.

If that keeps failing until T2 (87.5%, 12 days 6 hours here), it broadcasts to any DHCP server. That's for when the original server has died and a backup can take over.

If nothing answers by the end of the lease, it drops the address and starts over with DISCOVER.

In Wardstone the T1 step fails, because warden drops unicast DHCP to herald ([I-20](../../docs/issues.md#i-20-unicast-dhcp-to-herald-is-dropped)). So hexer only renews at T2, when the relay picks up the broadcast. Details are in RFC 2131, section 4.4.5.
