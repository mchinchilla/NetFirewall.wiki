**English** · [Español](Diagnostics-ES)

# Diagnostics

The **Diagnostics** section answers two questions the rest of the UI cannot: *where would
this packet go?* and *where did it die?*

Every tool runs **in the daemon** (it needs root, `CAP_NET_ADMIN` for `ping -m`, and the kernel
journal). The Web validates the form, the daemon validates it again, runs it within a time
budget and records it in history. Most tools are **read-only**; the remedies next to a failed
check link to the pages that apply changes.

## Tools

| Tool | What it runs | Why it exists |
|---|---|---|
| Ping | `ping -n -c N -W T [-m mark \| -I iface]` | A WAN or tunnel must be tested by its **fwmark**, not `-I`: policy routing ignores the bind, so a `-I` failure proves nothing. |
| Traceroute | `traceroute -n -q 1`, or `ping -t <ttl> -m <mark>` per hop when a mark is set | traceroute has no fwmark option. |
| Route oracle | `ip -j route get <dst> [from] [iif] [mark]` | Which table and device the kernel picks, policy tables included. |
| Conntrack lookup | `conntrack -L -o extended` with kernel-side filters | The **reply tuple** shows what a flow was NATed to — tunnel address = left via the tunnel. |
| Drop log | `journalctl -k` | Decodes nftables `log prefix` lines (INPUT_DROP, FORWARD_DROP, SPOOFED_SRC…), martians and WireGuard messages, with top prefixes/sources/ports. |
| Interfaces & neighbours | `/sys/class/net`, `ip -j addr`, `ip -j neigh` | Link state, MTU, counters, errors, ARP. |
| Kernel tunables | `/proc/sys` + conntrack metrics | `ip_forward`, **effective** `rp_filter` (strict silently drops policy-routed replies), `log_martians`, conntrack headroom. |

## Doctors

Four checklists on one engine: checks run concurrently with bounded parallelism, each with
its own deadline; a check that overruns or throws becomes a **Skip** instead of sinking the
report. Every run is saved to history.

| Doctor | Answers |
|---|---|
| **VPN** | Why does the tunnel show connected but carry nothing? |
| **WAN** | Why is traffic on the wrong uplink, or why did failover not fire? |
| **DHCP** | Why is this client not getting a lease? |
| **DNS** | Why can't the LAN resolve? |

### VPN doctor

~24 checks against one memoised context (twenty checks cost one `nft list ruleset` and one
`wg show dump`):

- **Config** — interface enabled, valid host CIDR, `Table=off` when an upstream peer exists,
  peer roles coherent, MTU sane.
- **Interface** — present, up, live address == configured address, MTU, listen port.
- **Handshake** — per peer; a fresh handshake with `rx = 0` is flagged ("the far end drops us").
- **Path** — `ip route get <endpoint>` must not loop into the tunnel.
- **Policy routing** — the rule for the tunnel mark exists, its table isn't empty and has
  `default dev <iface>`, and a marked probe really selects the tunnel.
- **Firewall** (live ruleset) — masquerade out the tunnel, LAN ↔ tunnel forwarding, listener
  accepted, no unconstrained `meta mark set` catch-all.
- **Kernel** and **Journal** — sysctls and recent drops/martians for the interface.

Beside the checklist:

- **Data-plane probe** — reads `wg show transfer`, pings, reads again, and classifies:
  `ok` · `remote-drops` (tx grows, rx flat → our source isn't in their AllowedIPs) ·
  `local-routing` (nothing entered the tunnel) · `replies-dropped` (rp_filter or INPUT) ·
  `no-interface` · `inconclusive`.
- **Compare with issued config** — paste the wg-quick config the remote admin sent; it diffs
  Address, keys, endpoint, AllowedIPs and MTU. Private and preshared keys are stripped in the
  Web **and** the daemon and never stored.

### WAN doctor

Compares the database, the kernel's policy routing and what the health monitor believes:
inventory and link state; failover config (`wan_health_config` must cover every WAN with
targets and a probe fwmark — an empty table is a **Fail**); monitor verdict and staleness;
per-WAN rule + `ip route get … mark` leaving by that WAN; default-route owner vs the active
WAN (a manual override is a Warn); live ping per WAN by mark.

### DHCP doctor

Unit active and enabled, UDP/67 bound; every enabled subnet bound to an interface that carries
an address in it; pools sane, pool pressure warns at 80 % and fails at 95 %; recent lease
activity; input chain accepts udp/67. DHCP not installed = Skip.

### DNS doctor

Raw DNS queries from the daemon (no `dig` dependency): resolver unit active; something listens
on 53 (loopback-only = Fail); an A query answered locally **and on each LAN address as a client
would**; firewall rules for 53; upstream reachability (pointing at the WAN doctor when it fails).

## Invasive tools

These change the box (or fill an uplink) while they run: **Admin only, TOTP step-up**, audited,
and **one at a time box-wide**. They run as daemon jobs; the page polls until they finish.

### Flow inspector

"Which rule decided this packet's fate?" It creates a table of its own, `ip netfw_diag`, with
chains at priority **-300** (raw hook, before conntrack) whose only rule sets `nftrace` on the
packets you describe, then streams `nft monitor trace`. Your ruleset is never edited; cleanup is
one atomic `nft delete table` in a `finally`, repeated at daemon start. At least one matcher is
required. If you ever find it left behind:

```bash
nft delete table ip netfw_diag
```

### Packet capture

`timeout --signal=INT <sec> tcpdump … -w <file> <filter>` — bounded **and** a valid pcap.
Filters pass a character allow-list and a real `tcpdump -d` compile. Files are named by job id
under `/var/lib/netfirewall/daemon/captures` and expire after
`diagnostics.capture_retention_hours` (default 24). Snaplen 64 = headers only. Needs
`AF_PACKET` in the daemon unit (it is there; remove it to disable captures).

### WAN speed test

Downloads through **one** uplink and reports average and peak Mbps, time to first byte and a
live per-second curve.

- **Steered by fwmark, never by interface**: every socket gets `SO_MARK` = the WAN's
  `probe_fwmark`. A WAN without a probe mark is refused.
- **Speed burst** (5–30 s, 1–8 parallel HTTP/1.1 connections, byte cap 10–2000 MB) or
  **full download** (a whole file such as a distro ISO, up to 180 min, chunked and resumable
  when the server supports ranges; reports slowest second, stall seconds and reconnects).
- **Sources**: a curated list (Cloudflare, Hetzner, OVH, openSUSE and AlmaLinux ISOs) or a
  custom http/https URL whose address must be **public** at connect time.
- Other traffic on the WAN during the test is measured and shown separately.
- **Keep the file** (optional): downloadable for 24 h, then deleted; quota 20 GB and a 1 GB
  free-space reserve by default. *Measure to this browser* gives the firewall → client speed.

## Who can do what

| Action | Role | Step-up |
|---|---|---|
| Read-only tools and doctors | Admin, Operator | no |
| Purge history | Admin | TOTP |
| Flow inspector, packet capture, start a speed test | Admin | TOTP |
| List / download / delete kept speed-test files | Admin | no |

## History

Every run (who, parameters, result, duration) is kept in `diag_runs`. **Diagnostics → History**
filters by tool, status, date and "only my runs", and renders the same panel as the live run.
Retention `diagnostics.history_retention_days` (default 30, `0` = forever).

`ok` / `warn` / `fail` = the tool ran and that is its verdict (100 % ping loss is `fail`);
`error` / `timeout` / `busy` = it did not complete.

## Settings

`diagnostics.history_retention_days`, `diagnostics.doctor_budget_seconds` (10–25),
`diagnostics.probe_default_target`, `diagnostics.journal_max_lines`,
`diagnostics.capture_retention_hours`.
