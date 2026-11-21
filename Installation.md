**English** · [Español](Installation-ES)

# Installation

NetFirewall ships as a **release bundle**: a `tar.gz` with every binary already compiled
(self-contained — no .NET on the host), the SQL migrations, the systemd units, the
configuration templates and `setup.sh`. The same script **installs** a new firewall and
**upgrades** a running one (see [Upgrade and Rollback](Upgrade-and-Rollback)).

## Host requirements

| Requirement | Detail |
|---|---|
| OS | Debian 12/13 or Ubuntu 22.04+ (others with `--skip-packages`, untested) |
| Architecture | x86_64 (the bundle on GitHub Releases). arm64: build it with `deploy/build-bundle.sh --rid linux-arm64` (see [Development](Development#release-bundle)) |
| Init | systemd as PID 1 |
| User | `root` (no `sudo`; the script requires root) |
| Disk | ~125 MB per release under `--prefix` (3 kept by default); the bundle is ~50 MB |
| Network | apt repositories (and `apt.postgresql.org`) **only** if packages are missing |

`setup.sh` installs with `apt-get` whatever is missing from:
`ca-certificates curl openssl nftables iproute2 conntrack iputils-ping tcpdump traceroute wireguard-tools libicuNN`,
plus `postgresql-client-19`, `postgresql-19` when the database is local and **no
PostgreSQL is installed yet**, and `nginx` when it configures the proxy.

### PostgreSQL 19 (official PGDG repository)

Distributions ship older PostgreSQL releases, so `setup.sh` adds the official
`apt.postgresql.org` repository and installs `--pg-version` (default **19**).

- The repository signing key **ships in the bundle**; its fingerprint is checked
  (`B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8`) before it is installed.
- An existing PGDG source on the host is reused, not duplicated.
- The client (`pg_dump`) is always ≥ the local server, so the pre-upgrade backup works.
- `--no-pgdg` uses the distribution packages instead.

**An already-installed PostgreSQL is never touched.** Installing `postgresql-19` next to a
17 cluster would create a second, empty cluster on port 5433. To move an existing server
to 19, by hand and after a backup:

```bash
pg_dump -U netfirewall -h 127.0.0.1 net_firewall | gzip > /root/net_firewall-pre-pg19.sql.gz
systemctl stop netfirewall-web netfirewall-daemon netfirewall-dhcp
apt-get install -y postgresql-19
pg_lsclusters                             # an empty 19/main? pg_dropcluster --stop 19 main
pg_upgradecluster -v 19 17 main           # 17 → 19/main on 5432; 17 stays down on 5433
systemctl start netfirewall-daemon netfirewall-web netfirewall-dhcp
netfirewall-doctor                        # "PostgreSQL 19", migrations up to date
pg_dropcluster 17 main                    # once you're satisfied
```

## Fresh install

Download the bundle from [GitHub Releases](https://github.com/mchinchilla/NetFirewall/releases)
(check it against its `.sha256`), copy it to the firewall and, as root:

```bash
tar xzf netfirewall-1.4.0.tar.gz
cd netfirewall-1.4.0
./setup.sh --preflight     # checks host, bundle, disk and DB; changes nothing
./setup.sh                 # installs, then runs netfirewall-doctor
```

With the defaults a fresh install:

- installs PostgreSQL locally and creates the `netfirewall` role and `net_firewall`
  database with a random password;
- generates the AES-256 **master key** and writes the same value to `daemon.env` and
  `web.env` (see [Security and Accounts](Security-and-Accounts#the-master-key));
- enables **boot-time apply** (`netfirewall-bootstrap.service`);
- configures nginx with TLS (self-signed) on `:443` → `127.0.0.1:5000`;
- starts daemon + web and runs `netfirewall-doctor`.

At the end it prints the new master key in a box: **store it somewhere safe** — losing it
invalidates every TOTP enrollment.

### First login

```bash
journalctl -u netfirewall-web | grep -i bootstrap   # one-time link for the first admin
```

Open the link, create the first admin and enroll TOTP. The [setup wizard](Firewall#setup-wizard)
then walks you through interfaces and a default-deny starting rule set.

### Kernel prerequisite: forwarding

The firewall is a router, but **IPv4 forwarding is your call** — `setup.sh` doesn't enable it:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-netfirewall-router.conf
sysctl --system
```

### Common variations

```bash
# DHCP server on ens256
./setup.sh --with-dhcp --dhcp-iface ens256

# Remote database (password required the first time)
./setup.sh --db-host 10.0.0.5 --db-password 'S3cr3t0' --db-name net_firewall

# Your own certificate instead of the self-signed one
./setup.sh --tls-cert /etc/letsencrypt/live/fw.example.com/fullchain.pem \
           --tls-key  /etc/letsencrypt/live/fw.example.com/privkey.pem

# Leave nginx alone (you have your own proxy) and don't install packages
./setup.sh --skip-nginx --skip-packages

# Unattended (CI / Ansible): no confirmation prompt
./setup.sh --yes
```

> **Own reverse proxy?** The data grids run in same-origin iframes, so the proxy must send
> `X-Frame-Options: SAMEORIGIN` (not `DENY`). `netfirewall-doctor` warns when it doesn't.
> The web terminal also needs WebSocket upgrade headers.

## `setup.sh` options

**Saved** = written to `/etc/netfirewall/setup.conf` when it differs from the default and
reused by the next run. Command line > `setup.conf` > default.

### Modes

| Option | Description |
|---|---|
| *(none)* | Install, or upgrade the installed release. |
| `--preflight` | Check bundle, host, disk and DB connection, show the plan. **Changes nothing.** Non-zero exit on problems. |
| `--rollback [VERSION]` | Activate the previous release (or `VERSION`) and restart. |
| `--list-releases` | Releases on disk, which is active and which is previous. |
| `-h`, `--help` | Short help. |

### Layout

| Option | Default | Saved | Description |
|---|---|---|---|
| `--prefix DIR` | `/opt/tekium` | ✓ | Install root: `DIR/releases/<version>`, active one at `DIR/current`. |
| `--keep-releases N` | `3` | ✓ | Releases kept after an upgrade (min 2; active and previous are never deleted). |

### Database

| Option | Default | Saved | Description |
|---|---|---|---|
| `--db-host HOST` | `127.0.0.1` | ✓ | `127.0.0.1`/`localhost`/`::1` = **local**: install PostgreSQL if missing, create role + DB. Anything else = remote, only connects. |
| `--db-port PORT` | `5432` | ✓ | |
| `--db-name NAME` | `net_firewall` | ✓ | Plain identifier. |
| `--db-user USER` | `netfirewall` | ✓ | Plain identifier. |
| `--pg-version N` | `19` | ✓ | Major version for a **new** local server and for the client. |
| `--no-pgdg` | — | ✓ | Distribution PostgreSQL packages instead of PGDG. |
| `--db-password PASS` | — | ✗ | Fresh local: generated if omitted. Fresh remote: **required**. Upgrade: read back from the env files. No `;`, quotes, `\` or spaces. |

Passing **any** `--db-*` rewrites `ConnectionStrings__DefaultConnection` in the env files
(keeping extra options such as `Pooling`). Without them, the env files rule on upgrade.

### Services

| Option | Default | Saved | Description |
|---|---|---|---|
| `--with-dhcp` | auto | ✓ | Install and enable `netfirewall-dhcp.service` (UDP/67). |
| `--without-dhcp` | auto | ✓ | Stop and remove the DHCP unit. |
| `--dhcp-iface IF` | first NIC | ✓ | Fallback interface (`DHCP__Interface`); enabled subnets in the DB win at run time. |
| `--with-boot-apply` | auto | ✓ | Install `netfirewall-bootstrap.service` (push DB state to the kernel at every boot). |
| `--without-boot-apply` | auto | ✓ | Remove it. |

**auto** = keep what's installed: DHCP is never removed unless you say so; boot apply is on
for fresh installs and kept as-is on upgrades.

### Reverse proxy

| Option | Default | Description |
|---|---|---|
| `--configure-nginx` | auto | Write and enable the nginx site (TLS on `:443`, redirect from `:80`, WebSocket for the terminal). |
| `--skip-nginx` | | Never touch nginx. |
| `--tls-cert FILE` | self-signed | Certificate for nginx. Implies `--configure-nginx`. |
| `--tls-key FILE` | | Its key (required with `--tls-cert`). |

**auto** = only on a fresh install and if the site doesn't exist. If `nginx -t` rejects the
config, everything is reverted. The self-signed certificate lives in `/etc/netfirewall/tls/`,
covers the hostname, `localhost` and every global IPv4 of the box, and lasts 10 years.

### Other

| Option | Default | Saved | Description |
|---|---|---|---|
| `--skip-packages` | off | ✓ | Never run `apt-get`; only report what's missing. |
| `--apply-seeds` | off | ✗ | Apply `deploy/seeds/*.sql` (idempotent, host-specific defaults). |
| `--skip-backup` | off | ✗ | Upgrade without the `pg_dump`. |
| `--backup-dir DIR` | `/var/backups/netfirewall` | ✓ | Dump destination (0700, files 0600). |
| `--backup-keep N` | `10` | ✓ | Dumps kept. |
| `--skip-doctor` | off | ✗ | Don't run `netfirewall-doctor` at the end. |
| `--forget-options` | | ✗ | Ignore `setup.conf` this run (and rewrite it). |
| `-y`, `--yes` | | ✗ | No confirmation prompt (also implied when stdin isn't a terminal). |

`NO_COLOR=1` disables colours, spinner and boxes.

## What each step does

| # | Step | What it does |
|---|---|---|
| 1 | Host and bundle | Bundle complete, systemd, architecture, OS, disk. Resolves the state (new / upgrade / legacy), shows the **plan**, asks to confirm. |
| 2 | Packages | `apt-get install` of what's missing. |
| 3 | Accounts and directories | `netfirewall` group, `netfirewall-web` system user, dirs under `/etc`, `/var/lib`, `/var/log`; `/run/netfirewall` via tmpfiles.d. |
| 4 | PostgreSQL | Local: start the cluster, create role + DB if missing. Remote: nothing. |
| 5 | Database backup | Compressed `pg_dump` (not on fresh installs). |
| 6 | Release | Copy to `releases/<version>`, write `appsettings.Production.json`. |
| 7 | Database migrations | `netfirewall-migrate up` from the **new** release. |
| 8 | Configuration and secrets | Env files (create or complete), identical master key in daemon and web. |
| 9 | systemd and system files | Units, sysctl/modprobe/modules-load drop-ins, `/usr/local/bin` links, man page, bash completion. |
| 10 | Reverse proxy | nginx, when applicable. |
| 11 | Switch and restart | `current` symlink, restart, health checks; automatic rollback on failure. |
| 12 | Cleanup | Save `setup.conf`, prune old releases. |
| 13 | Verification | `netfirewall-doctor` (failures are reported, not rolled back). |

## On-disk layout

```
/opt/tekium/                         ← --prefix
├── current -> releases/1.5.0        ← what the units run
├── .previous                        ← "1.4.0" (target of --rollback)
└── releases/1.4.0/  releases/1.5.0/
        daemon/ web/ dhcp-server/ tui/ doctor/ migrations/ bin/  VERSION  BUILD_INFO

/etc/netfirewall/
├── daemon.env   0600 root:root          DB + master key + peer UIDs
├── web.env      0640 root:netfirewall   DB + master key
├── dhcp.env     0640 root:root          (with --with-dhcp)
├── setup.conf                           saved options (parsed, never executed; no password)
└── tls/                                 self-signed certificate

/etc/systemd/system/netfirewall-{daemon,web[,dhcp][,bootstrap]}.service
/usr/local/bin/netfirewall-{tui,doctor,migrate} -> /opt/tekium/current/...
/var/lib/netfirewall/       state (web, daemon, captures, speed tests)
/var/log/netfirewall/       logs + setup-<date>.log of every run
/var/backups/netfirewall/   pre-upgrade dumps
```

## Env files

- **Missing file** → rendered from its template.
- **Existing file** → **kept as is**; only keys the template has and the file lacks are
  appended. Hand edits survive upgrades.
- With `--db-*` only the `ConnectionStrings__DefaultConnection` line is rewritten.

## What `setup.sh` never touches

- The **live nftables ruleset**, routes, `ip rule`, WireGuard, network config
  (`/etc/network`, netplan, NetworkManager). It only restarts NetFirewall services.
- An existing master key or database password.
- An existing nginx site on upgrade.
- The database outside forward-only migrations (never a `DROP`).
- Other products' files under `--prefix`.

## Uninstall

```bash
./uninstall.sh            # stop and remove units, releases and links; keep config, state and DB
./uninstall.sh --purge    # also delete /etc/netfirewall, state, logs and users (asks you to type "purge")
```

The database is **never** dropped automatically; the script prints the commands.

## Logs

```bash
ls /var/log/netfirewall/setup-*.log        # full log of every run
journalctl -u netfirewall-daemon -u netfirewall-web -e
netfirewall-doctor
cat /opt/tekium/current/BUILD_INFO         # exact version + commit in production
```
