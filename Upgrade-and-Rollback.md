**English** · [Español](Upgrade-and-Rollback-ES)

# Upgrade and Rollback

## Upgrade

```bash
tar xzf netfirewall-1.5.0.tar.gz && cd netfirewall-1.5.0
./setup.sh --preflight
./setup.sh
```

No need to repeat options: the ones that differ from the default are in
`/etc/netfirewall/setup.conf` and are reused.

An upgrade runs in this **fixed order**:

1. **Backup** the database with `pg_dump` → `/var/backups/netfirewall/net_firewall-before-1.5.0-<date>.sql.gz`.
2. **Stage** the release in `<prefix>/releases/1.5.0` (the active one keeps running).
3. **Migrate** the database with the **new** release's runner, *before* switching anything.
   If it fails, it stops here and the old release stays active.
4. Update env files (new keys only), systemd units and drop-ins.
5. **Flip** the `current` symlink → `releases/1.5.0` (atomic `mv -T`).
6. **Restart** daemon → web (→ dhcp) and health-check: unit active, Web answers on `:5000`,
   daemon `/health` reports the bundle version.
7. Daemon or Web **not healthy → automatic rollback** to the previous release.
8. Save options, prune old releases (keep 3), run `netfirewall-doctor`.

```mermaid
flowchart LR
    A[pg_dump] --> B[stage release] --> C{migrate<br/>new runner}
    C -- fail --> X[stop · old release untouched]
    C -- ok --> D[env + units] --> E[flip current] --> F[restart daemon → web → dhcp]
    F --> G{healthy?}
    G -- no --> R[automatic rollback]
    G -- yes --> H[prune + doctor]
```

Binaries never run ahead of the schema: migrating first is what makes that true. Reinstalling
the **same** version also works (useful to change options).

With boot apply enabled, the bootstrap unit is `PartOf=` the daemon, so **restarting the
daemon re-applies the database state** — the same state already applied, plus anything
that was pending.

## Rollback

```bash
./setup.sh --list-releases          # ● active   ↩ previous
./setup.sh --rollback               # back to the previous one
./setup.sh --rollback 1.4.0         # back to a specific version on disk
```

It flips the symlink and restarts the services; it takes seconds. Running `--rollback` again
from there returns to the release you left. Both commands work from **any** extracted bundle.

> **The database is NOT rolled back.** Migrations are forward-only. Additive migrations
> (new columns/tables) don't bother older binaries. If the new version dropped or renamed
> something, restore the pre-upgrade dump first:
>
> ```bash
> systemctl stop netfirewall-web netfirewall-daemon
> gunzip -c /var/backups/netfirewall/net_firewall-before-1.5.0-*.sql.gz \
>   | runuser -u postgres -- psql -d net_firewall
> ./setup.sh --rollback
> ```

## When something fails

| Fails at… | Result |
|---|---|
| Preflight / plan | Nothing changed. |
| `apt-get` | Stops; nothing of the release touched yet. |
| `pg_dump` | Stops (use `--skip-backup` only knowingly). |
| Migrations | Stops **before** the switch: the old release stays active and is not even restarted. |
| Daemon or Web don't come up | **Automatic rollback**; migrations stay applied; the journal tail is shown. |
| DHCP doesn't come up | Warning, no rollback (the firewall itself is up). |
| nginx rejects the config | Site reverted, warning. |
| Doctor reports failures | Warning; the install is considered complete. |

Only one `setup.sh` can run at a time (lock in `/run/netfirewall-setup.lock`).

## Migrating from the old `install.sh` layout

Hosts installed with the removed `deploy/install.sh` keep binaries in
`<prefix>/{daemon,web,dhcp-server,Migrations,tui}`. Run `./setup.sh --preflight`: the plan
says **"Install … over an existing config (legacy layout)"**. Check that the database shows
`existing` with the right host/user, DHCP says `yes` if you use it, and nginx says
`leave untouched`. Then `./setup.sh`:

- env files are kept (master key and password intact);
- systemd units are **replaced** by the bundle's (compare first if you edited them);
- legacy directories are **not** deleted — the summary prints the `rm -rf` for later;
- the database is backed up before migrating.

## Where releases come from

**Every push to `master` publishes a new version.** The release workflow takes the highest
`vX.Y.Z` tag, computes the next one, runs the tests, builds the bundle and creates the tag
plus the GitHub Release (tar.gz, `.sha256`, changelog).

| In the commit message | Result |
|---|---|
| *(nothing special)* | patch: `v0.6.0` → `v0.6.1` |
| `[minor]` | minor: `v0.6.1` → `v0.7.0` |
| `[major]` | major: `v0.7.0` → `v1.0.0` |
| `[skip release]` | no release; the bundle is a 14-day artifact |

A manual `v*` tag publishes that exact version. If the tests fail, no tag and no release.
