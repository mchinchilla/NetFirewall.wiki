**English** · [Español](DHCP-Server-ES)

# DHCP Server

A DHCPv4 server written in C# for this project, following RFC 2131/2132, at under a
microsecond of CPU per packet. It runs as its own unit, `netfirewall-dhcp`, installed
opt-in:

```bash
./setup.sh --with-dhcp --dhcp-iface ens256
```

Everything is configured under **DHCP** in the UI and stored in PostgreSQL; changes reach
the running server through `NOTIFY`, without a restart.

## UI pages

| Page | What you manage |
|---|---|
| **Subnets & pools** | Subnets bound to an interface, pools, exclusions, router/DNS/domain/NTP options, lease times, PXE/HTTP boot files |
| **Reservations** | Fixed addresses by MAC, with a host name (published to the firewall's DNS) and an optional per-host lease time |
| **Leases (live)** | Current leases; *Reserve* turns a lease into a reservation; *Wake* sends Wake-on-LAN |
| **Classes** | Client classes (8 match types) and per-pool allow/deny |
| **Custom options** | Any option code, typed, at global / subnet / class / host scope |
| **Lease history** | Who had which address, when — 90 days |
| **Access control** | MAC block list and trusted relay agents |
| **Dynamic DNS** | RFC 2136 updates (TSIG) to an external DNS server |
| **Failover** | Disabled — see below |

## Protocol behaviour

- **A NAK only ever answers a REQUEST.** A DISCOVER with no address, unknown message types
  and *any internal error* are answered with silence: a NAK makes a renewing client drop its
  address.
- **REQUEST validation**: the requested address is checked against the selected subnet,
  pools, exclusions and network/broadcast/router addresses — wrong network → NAK.
- **Address stability**: DISCOVER re-offers the client's current lease, then option 50,
  then the pool. Offered addresses are held 60 s (two clients booting together never get
  the same one) and **pinged first** (`Dhcp:PingCheck`). A DECLINE quarantines the address
  for 1 h.
- **Relays**: giaddr wins over the receiving interface; replies go to relay:67, to ciaddr
  by unicast, or broadcast. Replies are padded to 300 bytes.
- **Server identifier** (54) is our address on the receiving interface, never the subnet's router.
- **Option 121** always carries a 0/0 route via the router (RFC 3442).
- **Options 61 and 82** are echoed (RFC 6842 / RFC 3046).
- **PRL (55) and max size (57)** are honoured: with a request list only what was asked for is
  sent, plus 53/54/1/3/51/58/59, the 61/82 echoes and the boot options; replies fit option 57
  (548 bytes without it). Custom options are not filtered by 55, but requested ones go first.
- **RELEASE/DECLINE** are accepted only for our server id and the client's **own** lease.
- The raw socket drops `PACKET_OTHERHOST`/`OUTGOING` and unicasts not addressed to us.
- One bad interface never stops the others.

## Options, classes and precedence

- Standard options 1/2/3/6/15/26/28/42/44/46/100/119/121 and 51/58/59 from the subnet.
- **Custom options** (DHCP → Custom options) are emitted last, **host > class > subnet >
  global**, and never override a code the server itself wrote.
- **Classes** match on vendor class, user class, MAC prefix, hardware type, client id,
  hostname, relay info or a generic option; pools can allow or deny classes, or serve known
  clients only.
- **Lease time** comes from the reservation's own `lease_time` (60 s – 1 year) or the
  subnet default.

## Network boot

| Client | Gets |
|---|---|
| BIOS / UEFI PXE (option 93, or `Arch:` in 60) | the BIOS or UEFI file, with 60 `PXEClient` + 43 |
| iPXE (user class `iPXE`) | `boot_filename_ipxe` — breaks the chainload loop |
| UEFI HTTP boot (60 `HTTPClient…`) | the subnet's HTTP URI in option 67 and 60 `HTTPClient`; no URI = a plain offer |
| ARM64 UEFI (arch 11) | `boot_filename_arm64`, falling back to the UEFI file |
| Other architectures | through a class with an option-93 match |

A boot file name longer than 127 bytes is never truncated into the `file` field.

## Access control

- **MAC block list**: a blocked MAC gets no reply to anything, and blocking releases its lease.
- **Trusted relays**: no relays listed = no change. Once one relay is trusted, packets from
  other relays are dropped; option 82 on direct packets (giaddr 0, inserted by snooping
  switches) is still answered and echoed, but can't select a class or pool. A relay marked
  *refused* is always dropped.
- **Rate limit**: a per-MAC token bucket in the receive loop, before the queue (burst 20,
  then 2/s; `Dhcp:RateLimit:{Enabled,Burst,PerSecond}`). A fixed 4096-slot table: a flood of
  spoofed MACs evicts entries, never grows memory.

## DNS names

Lease and reservation host names are published to Unbound by the daemon
(`/etc/unbound/unbound.conf.d/netfirewall-hosts.conf`), so `ping nas.home.lan` works from
the LAN. Dynamic DNS to an external server runs off the packet path.

## Alerts and history

- Pool-exhaustion banner at 85 % / 95 %.
- **Rogue DHCP server** detection: replies from another server seen on a LAN raise an alert.
- Lease history written with every lease flush, kept 90 days.
- Lease grids export to CSV / xlsx.

## Failover is disabled

The peer protocol has no listener; enabling it used to stop DHCP on both boxes, so it is
gated off. Peers can be recorded but are ignored. Run one DHCP server.

## Performance

About **0.85 µs and 2.4 KB** of CPU work per packet on the full pipeline (raw packet → reply).
The server is bound by its database writes, which are set-based write-behind from an in-memory
lease cache. Packets flow through a bounded channel (1024, drop-oldest); the periodic stats log
shows the pending count — values near capacity mean packets are being dropped.

## Status against other servers

| Area | Status |
|---|---|
| Core RFC 2131/2132 exchange, validation, conflict detection | ✅ |
| Multiple subnets/interfaces, pools, exclusions, reservations | ✅ |
| Classes, per-class pools, custom options, per-host lease/options | ✅ |
| Relays, option 82, trusted relays | ✅ |
| PXE, iPXE, UEFI HTTP boot, ARM64 | ✅ |
| Local DNS names, RFC 2136 DDNS | ✅ |
| Lease history, exhaustion and rogue-server alerts, rate limit, block list | ✅ |
| Client identifier (61) as the lease key | 🟡 echoed; leases are keyed by MAC |
| Option overload (52), FORCERENEW, LEASEQUERY, event hooks | ❌ |
| Failover / HA | ⛔ disabled on purpose |
| DHCPv6 / Router Advertisements | ❌ IPv4 only |

## Troubleshooting

Start with **Diagnostics → DHCP doctor** ([Diagnostics](Diagnostics#dhcp-doctor)). From a shell:

```bash
systemctl status netfirewall-dhcp
ss -ulpn 'sport = :67'
journalctl -u netfirewall-dhcp -n 100 --no-pager
```

A client gets no lease when: the subnet is not bound to an interface that actually carries an
address inside it, the pool is full, the MAC is blocked, the relay isn't trusted, or the input
chain doesn't accept udp/67.
