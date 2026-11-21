**English** · [Español](Operations-ES)

# Operations

Running NetFirewall day to day: how state reaches the kernel, how dual-WAN failover decides,
and the shell commands that answer "it's configured but it doesn't work". The UI's own tools
are in [Diagnostics](Diagnostics).

## Kernel prerequisites

IPv4 forwarding must be on, and the dashboard's top-talkers panel needs conntrack byte
accounting. `setup.sh` installs `/etc/sysctl.d/netfirewall.conf` plus the modprobe /
modules-load drop-ins that make `nf_conntrack_acct` survive reboots, but **forwarding is your
call**:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-netfirewall-router.conf
sysctl --system
sysctl net.ipv4.ip_forward net.netfilter.nf_conntrack_acct
```

> **Policy routing + `rp_filter`:** strict reverse-path filtering (`rp_filter=1`) silently
> drops fwmark-routed traffic whose reply path differs from its inbound interface. If marked
> traffic refuses to leave by the intended WAN/VPN although `ip rule` and the table look right,
> use loose mode: `sysctl -w net.ipv4.conf.all.rp_filter=2`.

## Boot-time apply

The kernel forgets everything at reboot; the database doesn't. `netfirewall-bootstrap` (a
oneshot unit, `PartOf=` the daemon) pushes the database state back:

```mermaid
sequenceDiagram
    participant systemd
    participant Daemon as netfirewall-daemon
    participant Bootstrap as netfirewall-bootstrap
    participant Kernel
    systemd->>Daemon: start (READY=1)
    systemd->>Bootstrap: start (After=daemon)
    Bootstrap->>Daemon: POST /v1/firewall/apply?onlyIfConfigured=true
    Daemon->>Kernel: nftables
    Bootstrap->>Daemon: POST /v1/firewall/apply-qos
    Daemon->>Kernel: tc qdisc / class / filter
    Bootstrap->>Daemon: POST /v1/firewall/apply-policy-routing
    Daemon->>Kernel: ip rule + ip route
    Bootstrap->>Daemon: POST /v1/wireguard/apply
    Daemon->>Kernel: every enabled WireGuard interface
```

`onlyIfConfigured=true` means a box that was never configured is **not** locked out by an empty
default-deny ruleset at boot. Because the unit is `PartOf=` the daemon, a daemon restart
re-applies the database state too.

## Applying by hand

As root, through the daemon socket (a root peer needs no session):

```bash
SOCK=/run/netfirewall/control.sock
curl --unix-socket "$SOCK" -X POST http://daemon/v1/firewall/apply
curl --unix-socket "$SOCK" -X POST http://daemon/v1/firewall/apply-qos
curl --unix-socket "$SOCK" -X POST http://daemon/v1/firewall/apply-policy-routing
curl --unix-socket "$SOCK" -X POST http://daemon/v1/wireguard/apply             # every enabled interface
curl --unix-socket "$SOCK" -X POST "http://daemon/v1/wireguard/apply?name=wg0"  # just one
```

## Dual-WAN failover

The daemon's WAN health monitor runs every 30 s by default. For each enabled
`wan_health_config` row:

1. **Probe**: `ping -m <fwmark>` to every monitor target. The mark makes the kernel honour
   `ip rule fwmark X lookup wanN`, so the probe leaves by the WAN under test.
2. **Hysteresis**: 3 consecutive failures mark the WAN down; 5 consecutive successes mark it up.
3. **Reconcile**: the healthy WAN with the lowest priority wins; if the winner changed,
   `ip route replace default via <gw> dev <iface>` in the main table.
4. **Audit**: `wan_health_events` records every transition; `fw_apply_history` each failover.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Degrading: ping fails
    Degrading --> Healthy: ping ok
    Degrading --> Down: 3 consecutive fails
    Down --> Recovering: ping ok
    Recovering --> Down: ping fails
    Recovering --> Healthy: 5 consecutive successes
```

A service DNAT'd on the secondary WAN also needs connection-mark steering, or its replies leave
by the primary and die upstream: give **both** WANs a `probe_fwmark`.

## Troubleshooting from a shell

Everything here is read-only and safe on a live box.

**Services & sockets**

```bash
systemctl status netfirewall-daemon netfirewall-web netfirewall-dhcp
journalctl -u netfirewall-daemon -n 100 --no-pager
ls -l /run/netfirewall/control.sock                      # 0660 root:netfirewall
curl --unix-socket /run/netfirewall/control.sock http://daemon/health
netfirewall-doctor
```

**nftables**

```bash
nft list ruleset
nft -c -f /etc/nftables.conf           # validate the generated file WITHOUT applying
```

> Mangle gotcha: `meta mark set` is **not** terminal. Each marking rule must end in `return`,
> or a later broad rule overwrites the mark of a specific host above it and that host silently
> leaves by the wrong link.

**Policy routing**

```bash
ip rule show
ip route show table all
cat /etc/iproute2/rt_tables
ip route get 8.8.8.8 from 192.168.99.66 mark 0x500   # which device would this marked packet use?
```

**Conntrack (top-talkers panel empty)**

```bash
sysctl net.netfilter.nf_conntrack_acct              # MUST be 1, or bytes= is missing
sysctl -w net.netfilter.nf_conntrack_acct=1
conntrack -L -o extended 2>/dev/null | head -3 | grep -o "bytes=[0-9]*"
```

**WireGuard**

```bash
wg show
ip -br link show type wireguard
```

**WAN**

```bash
sysctl net.ipv4.ip_forward
ping -m 256 -c2 1.1.1.1         # test a WAN by its fwmark; -I is ignored by policy routing
ip route show default
```

## Migrations and schema

```bash
netfirewall-migrate status   # applied / pending / drifted
netfirewall-migrate up       # apply pending (setup.sh does this on every upgrade, before switching)
```

Forward-only: to undo a change, write a new migration. `__migrations` keeps the SHA-256 of
every applied file; the runner refuses to continue if one was edited.

| Range | Domain |
|---|---|
| `00001–00004` | Extensions + firewall core (interfaces, filter/NAT/mangle, marks, static routes, QoS, audit) |
| `00005–00010` | DHCP (subnets, pools, options, relay, failover, DDNS) + setup wizard |
| `00011` | Auth (users, sessions, TOTP secrets, auth audit log) |
| `00012–00013` | System metrics + app settings |
| `00014, 00021` | WireGuard (servers, peers, modes) |
| `00015–00020` | Network objects, FQDN sets, user profile, search, schedules, services |
| `00022` | Apply history (per-kind drift detection) |
| `00023` | Policy routing (named tables + fwmark rules) |
| `00024` | LAN traffic samples (top talkers) |
| `00025–00026` | WAN health + probe fwmark |
| `00027–00029` | Per-destination traffic, ASN cache, network metrics |
| `00030–00031` | Global search index |
| `00032–00033, 00036–00037` | WireGuard route modes, VPN health monitor, peer roles |
| `00034–00035` | WAN health auto-seed + manual active-WAN override |
| `00038–00040` | DHCP lease-delete notify, schedule inversion, orphan cleanup |
| `00041` | Diagnostics run history |
| `00042` | Wake-on-LAN devices |
| `00043–00044` | Dismissable system alerts, DHCP reservation notify |
| `00045` | One WireGuard interface per role |
| `00046–00049` | DHCP: iPXE boot file, custom options, reservation host names, lease history |
| `00050` | WireGuard split journal (confirm or revert) |
| `00051–00054` | DHCP: per-reservation lease time, HTTP/ARM64 boot, MAC block list, relay agents |

## Audit and apply history

```sql
SELECT event_type, username, ip, occurred_at FROM auth_audit_log ORDER BY occurred_at DESC LIMIT 20;
SELECT kind, success, applied_at, applied_by, message FROM fw_apply_history ORDER BY applied_at DESC LIMIT 20;
```

## Deprecated pieces

| Item | Replaced by |
|---|---|
| `Bash/firewall.sh` | `netfirewall-bootstrap.service` + policy routing tables in the DB |
| `NetFirewall.WanMonitor` / `netfirewall-wanmonitor.service` | WAN health monitor inside the daemon — disable the old unit when upgrading |
| `wg-quick@wg0.service` | Daemon-managed WireGuard interfaces |
| DHCP failover | Disabled (peer protocol not implemented) |
| `deploy/install.sh`, appliance `.deb` + ISO | Release bundle + `setup.sh` |
