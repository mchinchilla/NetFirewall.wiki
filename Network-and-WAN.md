**English** · [Español](Network-and-WAN-ES)

# Network and WAN

## Interfaces

**Network → Interfaces**: name, type (`WAN`, `LAN`, `VPN`…), role, DHCP or static addressing,
IP, mask, gateway, DNS, MTU, VLAN id and parent, MAC override, description, auto-start, enabled.

- **Re-detect** reconciles the list with the NICs the kernel sees.
- **Preview** shows the file that would be written; **Apply** (TOTP) writes it with the writer
  that matches the distribution:

| Host uses | Written to | Then |
|---|---|---|
| ifupdown (Debian) | `/etc/network/interfaces.d/` (old file backed up) | `ifdown`/`ifup`, `ip` fallback |
| netplan (Ubuntu) | `/etc/netplan/<prefix>-<iface>.yaml` | `netplan apply` |
| NetworkManager | connection profile | `nmcli` reload/up |

The console TUI (`netfirewall-tui`) can edit and apply interfaces too — useful when a bad
address cut you off from the web UI.

## Static routes

**Network → Static routes**: interface, destination, gateway, metric, description, enabled and an
optional policy table. **Apply** (TOTP) rewrites the interface's persistent config and runs
`ip route replace` right away; **Delete** runs `ip route del`. Editing requires Admin or Operator.

## Network objects and services

Rules refer to **names**, not raw addresses or ports — change an object once and every rule using
it follows at the next Apply.

- **Objects** (Network → Objects): `host` (a list, ranges allowed), `network`, `range`, `group`
  and `fqdn`. The edit drawer shows everywhere an object is used.
- **FQDN objects** are resolved at apply time with a TTL cache
  (`network_objects.fqdn_ttl_seconds`); if DNS fails, the last known addresses are reused.
- **Services** (Network → Services): protocol (`tcp`, `udp`, `tcp+udp`, `icmp`), port or range,
  category; groups are supported; common services ship built in.

Objects are expanded when the firewall is applied, not live.

## Two WANs and failover

**Network → WAN failover** configures each uplink's health probe:

| Field | Meaning |
|---|---|
| Priority | Lower wins while healthy |
| Ping targets | Hosts to probe (empty = the gateway) |
| Probe fwmark | The mark the probe carries (`ping -m`), so it leaves by **this** WAN's policy rule |
| Failover / recovery threshold | Consecutive failures to mark down (default 3) / successes to mark up (default 5) |
| Enabled | |

The daemon probes about every 30 s, and when the winner changes it replaces the default route in
the main table. Changes take effect on the next cycle. If every WAN is down, the current default
route is kept. The full decision logic is in [Operations](Operations#dual-wan-failover).

- **Test a WAN by its mark, never with `-I`**: `ping -m 256 1.1.1.1`. Policy routing ignores
  `ping -I`, so a `-I` failure proves nothing.
- **Manual override** (TOTP): pin a WAN as active. The pin holds only while that WAN is
  healthy; if it goes down the pin is cleared. While pinned, automatic failover is frozen (the
  WAN doctor warns).
- **Inbound services on the secondary WAN** need a probe fwmark on **both** WANs, so the
  replies are steered back out the link they came in on.

Per-WAN throughput, latency and health are on the dashboard and on the WAN health card; a
speed test pinned to one link is in [Diagnostics](Diagnostics#wan-speed-test).

## Policy routing

Named routing tables and `fwmark → table` rules live in the database and are applied from
**Firewall → Apply** (policy routing section) or by the VPN *Apply all*. You normally don't edit
them by hand: the VPN egress panel, the setup wizard and the templates create them. See
[VPN → Send LAN devices through a tunnel](VPN#send-lan-devices-through-a-tunnel).

`rp_filter=1` (strict) silently drops policy-routed replies; use `2` (loose) — see
[Operations](Operations#kernel-prerequisites).

## Wake-on-LAN

Saved devices and Wake buttons on DHCP rows — see [Wake-on-LAN](Wake-on-LAN).
