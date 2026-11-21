**English** · [Español](Wake-on-LAN-ES)

# Wake-on-LAN

Power on sleeping machines from the firewall: **Network → Wake-on-LAN**, or the **Wake** button
on any DHCP reservation or lease row.

## How a wake travels

```
Web (zero caps)                        daemon (root, CAP_NET_RAW)
  validates the form ──POST /v1/wol/wake──▶ re-validates everything
                                            picks the LAN link
                                            SO_BINDTODEVICE <link>
                                            udp → 255.255.255.255:9  ×3
```

- **Payload**: the magic packet (6 × `0xFF` + the MAC 16 times, 102 bytes), sent three times
  100 ms apart.
- **The daemon sends it** on a socket bound to the chosen link, so policy routing and the
  default route never decide where a wake goes.
- **Which link**: the request's interface when given; otherwise the LAN link whose subnet holds
  the device's IP (longest prefix wins). With neither, the request is refused.
- **Refused links**: anything typed `WAN` or `VPN`, `lo`, and any link that is down.
- **Who**: Admin and Operator, no step-up. Every attempt is audited (`wol.sent` / `wol.failed`).

## Saved devices

Name, MAC (unique), interface, UDP port (default 9), description, last woken at/by. The list
joins DHCP by MAC to show the reserved (else last-leased) IP and host name; devices appear in
the global search.

**Several at once**: tick devices and the button becomes **Wake selected (k)**; with nothing
ticked it is **Wake all (N)**. Both confirm the exact count. A lost selection is refused, never
widened to everything. The toast is green when all were sent, amber naming the failures, red
when none were.

**Status** comes from the firewall's ARP table, refreshed every 15 s:

| Badge | Meaning |
|---|---|
| online | answered ARP within ~30 s |
| checking | the kernel is re-checking it |
| idle | remembered, not confirmed — a sleeping machine looks like this too |
| offline | did not answer ARP |
| not seen | not in the table |

## If nothing wakes up

1. WoL enabled in the BIOS/UEFI ("Wake on LAN", "Power on by PCI-E").
2. Windows: adapter → Power Management → "Wake on Magic Packet"; turn Fast Startup off.
3. The machine must be wired and on standby power; most Wi-Fi adapters never listen.
4. Read the toast and audit row: the interface and subnet used are in the success message.
5. Watch the wire: `tcpdump -ni <lan-if> 'udp port 9 and ether broadcast'`
   (or Diagnostics → Packet capture with filter `udp port 9`).
