**English** · [Español](Security-and-Accounts-ES)

# Security and Accounts

## Roles

| Role | Can |
|---|---|
| **Viewer** | Dashboard, Monitoring, live DHCP leases, alerts (read), search, own account and appearance |
| **Operator** | Viewer + Firewall (incl. Apply), static routes, objects and services, VPN, DHCP, Wake-on-LAN, read-only diagnostics, dismiss alerts |
| **Admin** | Operator + Settings, setup wizard, web terminal, invasive diagnostics (flow inspector, capture, speed test) |

Roles decide **what** you can do. On top of that, **TOTP step-up** decides **when**: every
action that touches the kernel (Apply, interface/route changes, VPN key operations) and most
deletes ask for a fresh TOTP code. A step-up lasts 15 minutes; then you're asked again.

## Login

- Password (Argon2), then a **TOTP code or a recovery code**. Every account must enroll TOTP;
  a user without it is sent to enrollment (QR code + 10 recovery codes).
- **Lockout**: 5 failures (password or TOTP) lock the account for 15 minutes.
- Sessions slide for 8 hours.
- **Account → Security**: remaining recovery codes, regenerate them (the old ones stop
  working at once), active sessions with revoke.
- **Account → Profile**: name, phone, time zone, locale.

Every login, failure, step-up and sensitive action is written to the auth audit log.

## The first admin

When no user exists, the Web logs a one-time bootstrap link:

```bash
journalctl -u netfirewall-web | grep -i bootstrap
```

It creates the first admin and goes straight to TOTP enrollment. Once used, the page returns 404.

## The master key

`NETFIREWALL_MASTER_KEY` is the AES-256-GCM key that encrypts every user's TOTP secret at rest.

> **The daemon and the Web must hold the byte-for-byte identical key.** If they differ, every
> valid code is rejected with "Invalid TOTP code" — no other error.

| File | Mode | Used by |
|---|---|---|
| `/etc/netfirewall/daemon.env` | `0600 root:root` | the daemon: crypto for the Web, the web terminal's TOTP gate |
| `/etc/netfirewall/web.env` | `0640 root:netfirewall` | the Web, only when `Daemon:UseForTotp=false` |

- With `Daemon:UseForTotp=true` (the production default) the Web asks the daemon to
  encrypt/decrypt over the socket, so a compromised Web process can't copy the key. If the
  daemon is down, TOTP enrollment and verification fail loudly.
- `setup.sh` resolves the key **once** and writes it to both files; an upgrade **never**
  rotates it. If both files carry different keys, setup stops and lets you choose.
- **Back it up** outside the host. Losing it means every user re-enrolls TOTP.
- **Rotating** = new key in both files, restart both services, everyone re-enrolls. There is no
  re-encrypt-in-place.
- Never bake it into a VM template or image — every clone would share it.

Checking a live host (compares hashes, not the secret):

```bash
grep '^NETFIREWALL_MASTER_KEY=' /etc/netfirewall/daemon.env | sha256sum
grep '^NETFIREWALL_MASTER_KEY=' /etc/netfirewall/web.env    | sha256sum
tr '\0' '\n' < /proc/$(pgrep -x netfirewall-daemon)/environ | grep -c NETFIREWALL_MASTER_KEY  # → 1
```

`netfirewall-doctor` runs the same comparison.

## Locked out: the console TUI

`netfirewall-tui`, run as root on the console (or over SSH), talks to the daemon socket
directly. Its **Recovery** screen needs no web session — only a root peer — and can:

- reset a user's password,
- disable a user's TOTP (they re-enroll at next login),
- clear a lockout.

The TUI also logs in normally (username + password + TOTP in one screen) to edit network
interfaces when a bad address cut you off from the web UI.

## Web terminal

**System → Terminal** (Admin only) opens a root shell in the browser. Every open asks for a
**fresh TOTP code** (the 15-minute step-up doesn't count), the daemon hands out a single-use
ticket for the WebSocket, and cross-origin upgrades are rejected. Behind your own proxy, pass the
WebSocket `Upgrade` headers.

## Settings

**System → Settings** (Admin; every save needs TOTP): appearance defaults, firewall name, DHCP
defaults, monitoring and audit retention, VPN public endpoint and client DNS, diagnostics,
network-object FQDN TTL.

**Appearance** (any user, the theme switcher in the header): light / dark / system, accent preset,
sidebar and density — saved in a cookie per browser.

## Hardening at a glance

- The Web has **no Linux capabilities**; only the daemon touches the kernel, and it checks the
  caller's UID on its socket (see [Architecture](Architecture#the-daemon-socket)).
- systemd sandboxing on every unit; the daemon is bounded to
  `CAP_NET_ADMIN CAP_NET_RAW CAP_DAC_OVERRIDE CAP_CHOWN`.
- Diagnostic tools spawn processes with argument vectors only, and validate input in the Web
  and again in the daemon.
- No secrets in the release bundle; env templates carry placeholders.
- Nothing is loaded from the Internet by the UI.

## Known gaps

- There is no user-management page yet (create users, change roles) and no change-password
  form in the web UI; passwords can be reset from the TUI.
