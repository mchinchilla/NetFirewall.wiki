**English** · [Español](Development-ES)

# Development

## Prerequisites

- .NET 11 SDK
- The **standalone** [`tailwindcss`](https://github.com/tailwindlabs/tailwindcss/releases) binary
  on `PATH` (the Web build compiles `Styles/site.css` with it — never npm)
- PostgreSQL (14+, 19 recommended) for the dev database and the database-backed tests

## Everyday commands

```bash
dotnet build                                          # also compiles Tailwind
dotnet test                                           # ~1900 tests; the DB ones need a local PostgreSQL
dotnet test --filter "FullyQualifiedName~SomeTest"
dotnet run --project NetFirewall.Migrations -- status # applied / pending / drifted
dotnet run --project NetFirewall.Migrations -- up     # migrate the dev database
dotnet run --project NetFirewall.Migrations -- reset  # DROP SCHEMA public CASCADE + up — DEV ONLY
dotnet run --project NetFirewall.AppHost              # Aspire: Web + ApiService + DHCP server
tailwindcss -i NetFirewall.Web/Styles/site.css -o NetFirewall.Web/wwwroot/css/site.css --watch
```

The migration runner's connection string: `--connection "Host=…"` > `NETFIREWALL_CONN` >
`ConnectionStrings:DefaultConnection` in `NetFirewall.Web/appsettings.json`.

Under Aspire only the Web, ApiService and DHCP server come up; the daemon needs Linux and root
for most of what it does. With `Daemon:UseForTotp=false` the Web keeps the TOTP key itself, so
login works without a daemon.

## Project rules

These are non-negotiable — the full text is in
[CLAUDE.md](https://github.com/mchinchilla/NetFirewall/blob/master/CLAUDE.md):

1. **No npm / Node tooling.** HTMX and Alpine.js are vendored under `wwwroot/lib/`; Tailwind is
   the standalone binary.
2. **Async/await everywhere** — no `.Result`, `.Wait()`, or `.then()` chains in JS.
3. **One CSS file, one JS file**: `Styles/site.css` and `wwwroot/js/site.js`. No `<style>`
   blocks, no scoped CSS.
4. **Validate every input on both sides** (HTML5 + Alpine client-side, `ModelState` and
   service guards server-side).
5. **Typed contracts**: backend → UI returns `ServiceResponse<T>` (`Success`, `Message`,
   `Data`, `Timestamp`).
6. **Always show user feedback** — toast, alert, inline error or status pill, for success
   and failure (`HX-Trigger: showToast`).
7. **Decompose into partials** (`_PartialName.cshtml`); `_Layout` only composes.
8. **Every process is a DI-registered service** behind an interface — no static managers,
   no `Process.Start` outside an injected runner.
9. **All styling through theme tokens** (`--surface-*`, `--accent*`, `--feedback-*`): no hex
   literals or raw Tailwind palette classes in views.
10. **No SQL or IO in controllers** — controllers compose, services do.

Several are enforced by tests: `CheckboxPostContractTests`, `RawJsonInAttributeTests`,
`NoInterpolatedProcessArgsTest` (processes are spawned with argument vectors only),
`ServiceRegistrationTests`.

## Migrations

Files live in `NetFirewall.Services/sql/migrations/`, named `NNNNN_description.sql` (5-digit
prefix, applied in order, each in its own transaction).

- **Forward-only.** To revert, write a new migration.
- **Never edit an applied migration**: the runner checks SHA-256 and refuses to continue.
- Ship the migration with the code that needs it — `setup.sh` migrates before switching binaries.

## Tests and benchmarks

- `NetFirewall.Tests` — xUnit + Moq. Tests against a real PostgreSQL use
  `[Collection("Postgres")]` and `PostgresFixture`, reading the connection string from the test
  project's `appsettings.json`.
- `NetFirewall.Benchmarks` — BenchmarkDotNet: full DHCP pipeline, single packet, lease flush.
  Run with `DOTNET_gcServer=0` and `-c Release`; on .NET 11 use `--inProcess`.
  `Allocated: -` on the hot path is the regression gate. Read `docs/PerformanceAnalysis.md`
  before touching the DHCP packet path.

## Release bundle

```bash
deploy/build-bundle.sh                     # version = git describe
deploy/build-bundle.sh --version 1.5.0-rc1
deploy/build-bundle.sh --rid linux-arm64   # ARM build (file name gets -linux-arm64)
deploy/build-bundle.sh --output /tmp/dist  # default dist/
```

It publishes daemon, web, dhcp-server, migrations, tui and doctor **self-contained**, and
hard-links the identical runtime files across the six components (~125 MB per release on disk
instead of ~600 MB; ~50 MB tar.gz). No secret ships: env templates carry `__REPLACE__`
placeholders and the build fails if a real master key slips in.

Never write *through* a file in an installed release directory — the hard links would change
every component. Remove the file and create a new one.

### Versions

| Repository state | Version |
|---|---|
| On tag `v1.4.0` | `1.4.0` |
| 3 commits after, plain `dotnet build` | `1.4.1-dev.3` (predicted next patch) |
| With uncommitted changes | `…-dirty` |
| No tag | `0.0.0-dev` |

The same string is in the tar.gz name, `VERSION`, `releases/<version>`, the assemblies'
`InformationalVersion` (System info card, daemon `/health`) and `BUILD_INFO`.

## CI

- `ci.yml` — build + tests on every push and PR, plus `bash -n` on the deploy scripts.
- `release.yml` — every push to `master` releases the next version (see
  [Upgrade and Rollback](Upgrade-and-Rollback#where-releases-come-from)). The whole suite must pass.

## Data grids

List pages use [NetOpenGrid](https://github.com/mchinchilla/NetOpenGrid) in a same-origin
iframe (`_Grid.cshtml` → `/netgrid/{id}?embed=1`), so the grid's htmx/Alpine stay apart from
the host's. Grid definitions are in `Grids/<Area>/<Feature>Grid.cs`; raw cells go only through
`Grids/GridCell.cs` (HTML-encodes); row actions are `[data-nf-action]` buttons replayed in the
host, so antiforgery, TOTP step-up and toasts keep working. Per-grid roles use
`GridAccessPolicy` (MVC `[Authorize]` does not cover `/netgrid/*`).

## Adding a diagnostic tool or doctor check

Follow the safety rules in [Diagnostics](Diagnostics): argument vectors only, validate in Web
**and** daemon, run through `IDiagnosticRunner`, fail soft (Skip, never throw), clean up in a
`finally` and sweep at startup. A doctor check implements `IDoctorCheck<TContext>` and reads
state through the doctor's memoised context.
