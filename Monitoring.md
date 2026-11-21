**English** · [Español](Monitoring-ES)

# Monitoring

Every role, Viewer included, can see the dashboard and the Monitoring pages.

![Dashboard](https://raw.githubusercontent.com/mchinchilla/NetFirewall/master/docs/images/dashboard.png)

## Dashboard

- **Live WAN throughput** (every ~5 s) with a 60-minute sparkline, and a 24-hour chart.
- **Where traffic is going** — top destinations LAN-wide (every ~30 s), with the organisation
  (ASN) and country behind each address.
- **WAN health card** — state, active link, latency per uplink.
- WireGuard peers, DHCP subnets and pools, services, active schedules.
- Firewall rule counts, **pending changes** and the last apply status, quick actions.

## Monitoring → Overview

Live and history tabs:

- WAN traffic series and per-interface hourly traffic;
- **top talkers** over 1 h / 6 h / 24 h / 7 d — expand a host to see its destinations;
- drop-rule hits, active schedules, WAN interfaces, WireGuard peers.

Top talkers come from a conntrack sampler in the daemon (every 30 s). It needs conntrack byte
accounting — if the panel is empty:

```bash
sysctl net.netfilter.nf_conntrack_acct    # must be 1
```

`setup.sh` installs the drop-ins that keep it on across reboots.

## Monitoring → Server

CPU, memory and load, network bandwidth, disks and file systems, processes and interfaces of the
firewall itself, plus a 5-tile strip of the last five minutes (also on the dashboard). Sampled in
memory — nothing is written to the database.

## Destination enrichment (ip.guide)

The organisation and country of a destination come from [ip.guide](https://ip.guide), looked
up in the background and **cached by prefix** (`ip_asn_cache`). Only public destination
addresses are sent — never LAN or source addresses. Turn it off with
`IpAsnResolver:Enabled=false` (daemon and Web configuration — the same switch governs both).

## Retention

| Setting | Default |
|---|---|
| `monitoring.raw_retention_hours` | 48 |
| `monitoring.hourly_retention_days` | see Settings |

## Alerts

System alerts (VPN tunnel down, DHCP pool nearly full, rogue DHCP server…) show as a
banner and in the bell menu, with history. Admin and Operator can dismiss them; the banner can
play a sound when an alert appears or clears.
