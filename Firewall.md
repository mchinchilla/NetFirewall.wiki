**English** · [Español](Firewall-ES)

# Firewall

Everything under **Firewall** in the UI is stored in PostgreSQL. **Saving changes nothing in
the kernel**: the **Apply / Live ruleset** page regenerates nftables, QoS and policy routing
from the database. All Firewall pages require the **Admin** or **Operator** role.

## Filter rules

Fields: chain (`input`, `forward`, `output`), action (`accept`, `drop`, `reject`, `log`),
protocol, inbound/outbound interface, source and destination (literal addresses or
[network objects](Network-and-WAN#network-objects-and-services)), destination ports (literal or named
services), connection state, rate limit, log prefix, priority, enabled, an optional
[schedule](#schedules) and *invert schedule*.

- The editor shows a **live preview of the exact nft line**, produced by the same generator
  Apply uses.
- The list can be shown in evaluation order; rules that can never match (shadowed by an
  earlier one) are flagged.
- **Bypass guard**: an `accept` rule that would match all traffic (for example tcp + a rate
  limit and nothing else) is refused on save and skipped by the generator — it would make the
  default `drop` unreachable.
- A rule whose objects resolve to nothing is **skipped, never widened** to "any".
- Rules use `iifname`/`oifname`, so a rule naming an interface that is down (e.g. a tunnel)
  still loads.

## NAT and port forwards

- **NAT rules**: `masquerade` or `snat`, source network, output interface, SNAT address, priority.
- **Port forwards** (DNAT): protocol, inbound interface, allowed sources, external port or
  range, internal IP and port, priority.

A port forward on the **secondary** WAN needs both WANs to have a probe fwmark, or replies leave
by the primary — see [Network and WAN](Network-and-WAN#two-wans-and-failover).

## Traffic marks and mangle rules

- **Traffic marks**: a named fwmark value (and a description).
- **Mangle rules**: chain (`prerouting`/`postrouting`), mark to set, protocol,
  source/destination, ports. Marks drive QoS classes and policy routing.

Each generated marking rule ends in `return`: `meta mark set` is not terminal, and without it a
later broad rule would overwrite a specific host's mark.

## QoS

One configuration per interface (enabled, total bandwidth in Mbps), each with classes: name,
mark, guaranteed Mbps, ceiling Mbps, priority. Apply renders a `tc` HTB script; the Apply page
shows it before you push it.

## Schedules

A schedule is a name, days of the week, start and end time, an IANA time zone and an enabled
flag. A window whose start is after its end wraps past midnight.

Attach a schedule to a filter rule, or use **Time policy** on the Filter rules page:

- **Block during the window** — a drop rule live inside the window ("block the kids' devices
  after 22:00").
- **Allow during the window** — the same rule with *invert*, live outside the window.

Schedules are the one thing that applies **by itself**: a watcher in the daemon regenerates
nftables at every window start and end, at daemon start, and when a schedule or a scheduled
rule changes. Because it regenerates the whole ruleset from the database, **any other
unapplied firewall edit goes live at that moment too** — apply or revert pending edits before
a window boundary.

## Apply / Live ruleset

Three sections, each with a preview and an **Apply** button that requires a TOTP step-up:

| Section | Preview | Apply |
|---|---|---|
| nftables | generated config next to the live `nft list ruleset` | `nft -c -f` validation, backup of the current ruleset, load; rollback from the backup on failure |
| QoS | the `tc` script | `tc qdisc / class / filter` |
| Policy routing | a daemon dry run | `ip rule`, `ip route`, `/etc/iproute2/rt_tables` |

Every Apply is recorded in `fw_apply_history`. The dashboard shows **pending changes** — edits
recorded in the audit log since the last successful apply of that kind — so you can see when the
database and the kernel have drifted apart.

Deleting a filter, NAT, port-forward, mark, mangle or QoS row also requires a TOTP step-up.

## Audit log

Table, record, action, old and new values and user for every change. Retention:
`audit.retention_days` (Settings).

## Setup wizard

`/setup/wizard` (Admin; also in the sidebar) builds a first configuration in five steps:

1. **Network** — give each NIC a role (`wan_primary`, `wan_secondary`, `lan`, `vpn`,
   `disabled`), DHCP or static addressing, MTU, MAC override. Service-owned devices
   (`wg*`, `tun*`, `docker*`, `br-*`, `veth*`, …) are hidden.
2. **LAN** — server IP and mask, DHCP on/off with range, domain and lease time.
3. **Firewall** — either manual toggles (NAT, SSH, ICMP, DHCP, DNS, Web UI, LAN → WAN, drop
   invalid; a default input drop is always added) or a **starting rule set**:
   - archetype **Gateway** (NAT, default-deny WAN), **Router** (no NAT) or **Bastion** (input
     only, no forwarding);
   - toggles for NAT, multi-WAN (2+ WANs), management access (SSH + 443 from the
     `MGMT_SOURCES` object), ICMP, DHCP, DNS, and a disabled example port forward;
   - it creates named objects (`LAN_NETWORKS`, `RFC1918`, `BOGONS`, `MGMT_SOURCES`) and rows
     tagged `[tpl]`. Re-running replaces only tagged rows; *Clear template* removes them.
4. **Services** — DNS forwarder upstreams, WireGuard (subnet, port), QoS (download/upload).
5. **Review and Apply** (TOTP) — writes everything, applies DNS, WireGuard and QoS. It does
   **not** push nftables (do it from Firewall → Apply) and does not restart networking (a
   *Restart networking* button appears afterwards).

A box with no enabled input rule is never locked out at boot: the boot-time and startup applies
skip it until you have one.
