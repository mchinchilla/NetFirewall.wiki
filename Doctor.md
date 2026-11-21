**English** · [Español](Doctor-ES)

# netfirewall-doctor

A console tool that validates a NetFirewall deployment end to end and tells you, in one table,
what's wrong and how to fix it. It catches silent deploy drift — the kind that "works at login
but breaks the terminal" (a daemon missing its master key). Every release bundle ships it and
`setup.sh` runs it as its last step.

## Running

```bash
netfirewall-doctor                     # everything
netfirewall-doctor --service daemon    # only daemon-relevant checks
netfirewall-doctor --json              # machine-readable
netfirewall-doctor --json | jq '.[] | select(.status != "pass")'
netfirewall-doctor --prefix /opt/tekium/current --etc /etc/netfirewall   # non-default layout
```

From the repository: `dotnet run --project NetFirewall.Doctor -- --service all`.

| Flag | Meaning |
|---|---|
| `--service web\|daemon\|dhcp\|tui\|all` | Filter checks (default `all`) |
| `--json` | JSON array of `{category, name, status, message, remedy, detail}` |
| `--prefix <path>` | Release to inspect (default: the one the doctor ships in, else `/opt/tekium/current`) |
| `--etc <path>` | Config directory (default `/etc/netfirewall`) |
| `--help` | Usage, exit codes, examples |

**Exit code**: `0` = no failures (warnings allowed), `1` = at least one failure.

## Checks

| Category | Verifies |
|---|---|
| Env | `daemon.env` + `web.env` exist (daemon.env 0600); required keys present and not placeholders |
| Master key | `NETFIREWALL_MASTER_KEY` in **both** env files and **byte-identical** |
| Installed release | `VERSION` present; warns on a non-bundle layout |
| Paths | Binaries under the prefix; `/etc` and `/var/lib` directories |
| systemd | Daemon and Web active (Fail if not); DHCP optional (Warn) |
| Daemon | Socket exists and answers `/health` |
| Diagnostic tools | The binaries the Diagnostics section uses (ping, conntrack, tcpdump…) are on `PATH` (Warn if missing) |
| DHCP | Deployed, connection string set, configured interface exists, something on UDP/67, its **own** DB connection sees `dhcp_leases` |
| Database | Connection works, PostgreSQL ≥ 14, `__migrations` and core tables present |
| Migrations | Every shipped `.sql` applied (Warn on pending); no applied file drifted (Fail) |
| nginx framing | Warns if the proxy sends `X-Frame-Options: DENY` (the grids need `SAMEORIGIN`) |

Statuses: `✓` pass · `✗` fail · `⚠` warn · `–` skip.

The DHCP server is optional (`setup.sh --with-dhcp`), so its absence warns rather than fails.

## Behaviour

- **Fail-soft**: a check never throws — a missing file, an unreachable daemon or a DB error
  becomes a Fail or Skip with a remedy.
- **Cross-platform**: on macOS/Windows the Linux-only checks report Skip instead of false failures.

## Adding a check

Implement `ICheck` in `NetFirewall.Doctor/Checks/`, add it to the `checks` array in `Program.cs`
and return a `CheckResult` (Pass/Warn/Fail/Skip) with a one-line remedy. Gate Linux-only logic
behind `ctx.IsLinux`. Unit tests live in `NetFirewall.Tests/Doctor/`.
