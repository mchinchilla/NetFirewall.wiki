**English** · [Español](Home-ES)

# NetFirewall

**A Linux firewall you run from a browser, where the database is the configuration.**

Firewall rules, DHCP, WireGuard, two Internet links, QoS and policy routing, all kept in
one PostgreSQL database and turned into nftables, routes and tunnels by one small
privileged daemon. You manage it from a web UI, a console TUI or a shell. It runs on a
plain Debian or Ubuntu box and installs from a single tarball.

![NetFirewall dashboard](https://raw.githubusercontent.com/mchinchilla/NetFirewall/master/docs/images/dashboard.png)

## The idea

- **The database is the configuration.** Every rule, lease, peer and route lives in
  PostgreSQL. The kernel holds a copy derived from it: *Apply* regenerates the copy, the
  box re-applies it at every boot, and the UI shows when the two have drifted apart. Back
  up the database and you have backed up the firewall.
- **Only one process can touch the kernel.** The web UI runs as an unprivileged user with
  no capabilities. Every change to nftables, routes, `tc` or WireGuard goes through a
  daemon on a Unix socket that checks who is calling (`SO_PEERCRED`) and with which session.
- **Every change can be taken back.** Destructive actions ask for your TOTP code again,
  applies keep a backup, an upgrade that doesn't come back healthy rolls itself back, and a
  rule whose objects resolve to nothing is skipped, never widened to "any".
- **Nothing is fetched at run time.** Scripts, styles, fonts and the PostgreSQL repository
  key ship in the bundle.

> The reference documentation lives in [`docs/`](https://github.com/mchinchilla/NetFirewall/tree/master/docs)
> in the repository and is the canonical source. This wiki explains, gives context and goes deeper.

## Where to start

| I want to… | Read |
|---|---|
| Install it on a new box | [Installation](Installation) |
| Upgrade or roll back | [Upgrade and Rollback](Upgrade-and-Rollback) |
| Understand the moving parts | [Architecture](Architecture) |
| Write rules, NAT, QoS, schedules | [Firewall](Firewall) |
| Configure interfaces, two WANs, routes, objects | [Network and WAN](Network-and-WAN) |
| Run the LAN's DHCP | [DHCP Server](DHCP-Server) |
| Remote access and outbound tunnels | [VPN](VPN) |
| Watch traffic and the box | [Monitoring](Monitoring) |
| Find out why something doesn't work | [Diagnostics](Diagnostics) · [Operations](Operations) · [Doctor](Doctor) |
| Users, TOTP, the master key, recovery | [Security and Accounts](Security-and-Accounts) |
| Wake machines on the LAN | [Wake-on-LAN](Wake-on-LAN) |
| Build, test, contribute | [Development](Development) |

## Limits

Worth knowing before you put it in front of your network:

- **IPv4 only.** No DHCPv6, no router advertisements, no IPv6 rules yet.
- **One box.** DHCP failover between two firewalls is disabled: the peer protocol isn't
  implemented, and turning it on used to stop DHCP on both.
- **Debian and Ubuntu** with systemd are the only tested hosts.
- **Two features call out on purpose:** the organisation/country of a destination comes from
  [ip.guide](https://ip.guide) (cached by prefix), and the speed test downloads test files.

## License

MIT — see [LICENSE.txt](https://github.com/mchinchilla/NetFirewall/blob/master/LICENSE.txt).
