[English](Wake-on-LAN) · **Español**

# Wake-on-LAN

Enciende equipos dormidos desde el firewall: **Network → Wake-on-LAN**, o el botón **Wake** en
cualquier fila de reserva o lease de DHCP.

## Cómo viaja un encendido

```
Web (zero caps)                        daemon (root, CAP_NET_RAW)
  validates the form ──POST /v1/wol/wake──▶ re-validates everything
                                            picks the LAN link
                                            SO_BINDTODEVICE <link>
                                            udp → 255.255.255.255:9  ×3
```

- **Carga**: el magic packet (6 × `0xFF` + la MAC 16 veces, 102 bytes), enviado tres veces con
  100 ms de separación.
- **Lo envía el daemon** en un socket ligado al enlace elegido, así ni el policy routing ni la
  ruta por defecto deciden a dónde va un encendido.
- **Qué enlace**: la interfaz de la petición cuando se indica; si no, el enlace LAN cuya subred
  contiene la IP del dispositivo (gana el prefijo más largo). Sin ninguna de las dos, la
  petición se rechaza.
- **Enlaces rechazados**: cualquiera de tipo `WAN` o `VPN`, `lo`, y cualquier enlace caído.
- **Quién**: Admin y Operator, sin step-up. Cada intento se audita (`wol.sent` / `wol.failed`).

## Dispositivos guardados

Nombre, MAC (única), interfaz, puerto UDP (9 por defecto), descripción, último encendido
(cuándo/quién). La lista se cruza con DHCP por MAC para mostrar la IP reservada (o, si no, la
del último lease) y el nombre de host; los dispositivos aparecen en la búsqueda global.

**Varios a la vez**: marca dispositivos y el botón se convierte en **Wake selected (k)**; sin
nada marcado es **Wake all (N)**. Ambos confirman la cantidad exacta. Una selección perdida se
rechaza, nunca se amplía a todos. El toast es verde cuando se enviaron todos, ámbar nombrando
las fallas, y rojo cuando no se envió ninguno.

**El estado** sale de la tabla ARP del firewall, que se refresca cada 15 s:

| Badge | Significado |
|---|---|
| online | respondió ARP en los últimos ~30 s |
| checking | el kernel lo está volviendo a verificar |
| idle | recordado, no confirmado — un equipo dormido también se ve así |
| offline | no respondió ARP |
| not seen | no está en la tabla |

## Si nada se enciende

1. WoL habilitado en la BIOS/UEFI ("Wake on LAN", "Power on by PCI-E").
2. Windows: adaptador → Administración de energía → "Wake on Magic Packet"; desactiva el
   Inicio rápido.
3. El equipo debe estar conectado por cable y con alimentación en standby; la mayoría de los
   adaptadores Wi-Fi nunca escuchan.
4. Lee el toast y la fila de auditoría: la interfaz y la subred usadas aparecen en el mensaje
   de éxito.
5. Mira el cable: `tcpdump -ni <lan-if> 'udp port 9 and ether broadcast'`
   (o Diagnostics → Packet capture con el filtro `udp port 9`).
