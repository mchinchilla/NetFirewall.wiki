**English** · [Español](Architecture-ES)

# Architecture

```mermaid
graph LR
    B[Browser] -->|HTTPS · nginx| W[Web UI<br/>no privileges]
    T[TUI / curl as root] --> D
    W -->|Unix socket<br/>peer check + session| D[Daemon<br/>CAP_NET_ADMIN]
    W --- P[(PostgreSQL)]
    D --- P
    H[DHCP server<br/>UDP/67] --- P
    D --> K[nftables · ip rule/route · tc<br/>WireGuard · Unbound]
```

## The processes

| Process | Runs as | What it does |
|---|---|---|
| `netfirewall-web` | `netfirewall-web`, **zero capabilities** | ASP.NET Core MVC UI (HTMX, Alpine.js, Tailwind). Reads and writes the database; asks the daemon for anything that touches the kernel. |
| `netfirewall-daemon` | root, bounded to `CAP_NET_ADMIN CAP_NET_RAW CAP_DAC_OVERRIDE CAP_CHOWN` | The only privileged process. Applies state (nftables, `tc`, policy routing, WireGuard, Unbound host names), runs the WAN and VPN health monitors, the conntrack traffic sampler and the diagnostic tools. Listens on `/run/netfirewall/control.sock`. |
| `netfirewall-dhcp` | `CAP_NET_BIND_SERVICE CAP_NET_RAW` | The DHCPv4 server, opt-in (`setup.sh --with-dhcp`). See [DHCP Server](DHCP-Server). |
| `netfirewall-bootstrap` | oneshot, `PartOf=` the daemon | Pushes the database state back into the kernel at boot. See [Operations](Operations#boot-time-apply). |
| `netfirewall-tui` | root, on the console | Spectre.Console admin: login, network interfaces, break-glass recovery. |
| `netfirewall-doctor` | any | Validates a deployment in one table. See [Doctor](Doctor). |
| `netfirewall-migrate` | any | Forward-only schema migrations. See [Operations](Operations#migrations-and-schema). |

## The daemon socket

`/run/netfirewall/control.sock` is `0660 root:netfirewall`. The Web user is a member of the
`netfirewall` group. On every connection the daemon reads the peer's credentials
(`SO_PEERCRED` on Linux) and accepts only the UIDs in `Daemon__AcceptedPeerUids` — the Web's
UID and `0` (so root tools such as the TUI or `curl` reach it). Web requests also carry the
user's session; destructive endpoints require a recent TOTP step-up.

A root peer needs no session, which is what lets the boot-time apply and the TUI's recovery
screen work when nobody is logged in.

## Data flow of a change

1. You edit a rule in the Web. It is written to PostgreSQL — nothing in the kernel changes yet.
2. The Apply page shows that the database and the live ruleset differ (per kind: firewall,
   QoS, policy routing, VPN).
3. **Apply** (with TOTP) asks the daemon to regenerate: it reads the database, writes the
   nftables file, validates it (`nft -c`), loads it, and records the result in
   `fw_apply_history`.
4. At every boot the bootstrap unit does step 3 again, so the kernel always matches the
   database.

## Sandboxing

Every unit runs under a tight systemd sandbox: `ProtectSystem=strict` with narrow
`ReadWritePaths`, `NoNewPrivileges`, `PrivateTmp`, `PrivateDevices`, `ProtectHome`,
`ProtectKernelTunables/Modules/Logs/ControlGroups/Clock/Hostname`, `LockPersonality`,
`RestrictNamespaces`, `RestrictAddressFamilies`, and a `SystemCallFilter` that denies
`@mount @swap @reboot @raw-io @cpu-emulation @privileged`.

`MemoryDenyWriteExecute` is intentionally **off**: it would crash the .NET JIT.

The Web's only writable path is `/var/lib/netfirewall/web`. Breaking into the web process
gets you neither root nor the TOTP master key (with `Daemon:UseForTotp=true` the key lives
in the daemon only — see [Security and Accounts](Security-and-Accounts#the-master-key)).

## Projects in the repository

| Project | Role |
|---|---|
| `NetFirewall.Web` | MVC UI; data grids from [NetOpenGrid](https://github.com/mchinchilla/NetOpenGrid) in same-origin iframes |
| `NetFirewall.Daemon` | Privileged daemon (minimal APIs over the Unix socket) |
| `NetFirewall.DhcpServer` | DHCP server host |
| `NetFirewall.Services` | Business logic and data access (Npgsql + RepoDb), shared by all hosts |
| `NetFirewall.Models` | POCOs, DTOs and pure helpers; `ServiceResponse<T>` envelope |
| `NetFirewall.Tui` · `NetFirewall.Doctor` · `NetFirewall.Migrations` | Console admin, deployment checker, migration runner |
| `NetFirewall.AppHost` · `NetFirewall.ServiceDefaults` · `NetFirewall.ApiService` | .NET Aspire dev orchestration |
| `NetFirewall.Tests` · `NetFirewall.Benchmarks` | xUnit suite (~1900 tests), BenchmarkDotNet |
| `NetFirewall.WanMonitor` | Deprecated standalone WAN monitor (absorbed into the daemon) |
| `deploy/` | `build-bundle.sh`, `setup.sh`, `uninstall.sh`, units, nginx, templates |

## Database

One PostgreSQL database, `net_firewall`. The schema is built by numbered, forward-only
migrations in `NetFirewall.Services/sql/migrations/`. Several services listen to
PostgreSQL `NOTIFY` so a change made in the Web (a reservation, a blocked MAC, a schedule)
reaches the daemon or the DHCP server without a restart.
