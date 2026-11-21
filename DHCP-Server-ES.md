[English](DHCP-Server) · **Español**

# Servidor DHCP

Un servidor DHCPv4 escrito en C# para este proyecto, que sigue los RFC 2131/2132, con menos
de un microsegundo de CPU por paquete. Corre como su propia unidad, `netfirewall-dhcp`, que
se instala de forma opcional:

```bash
./setup.sh --with-dhcp --dhcp-iface ens256
```

Todo se configura en **DHCP** dentro de la interfaz y se guarda en PostgreSQL; los cambios
llegan al servidor en ejecución por `NOTIFY`, sin reiniciar.

## Páginas de la interfaz

| Página | Qué administras |
|---|---|
| **Subnets & pools** | Subredes asociadas a una interfaz, pools, exclusiones, opciones de router/DNS/dominio/NTP, tiempos de lease, archivos de arranque PXE/HTTP |
| **Reservations** | Direcciones fijas por MAC, con un nombre de host (publicado en el DNS del firewall) y un tiempo de lease opcional por host |
| **Leases (live)** | Leases actuales; *Reserve* convierte un lease en reserva; *Wake* envía Wake-on-LAN |
| **Classes** | Clases de clientes (8 tipos de coincidencia) y permitir/denegar por pool |
| **Custom options** | Cualquier código de opción, tipado, a nivel global / subred / clase / host |
| **Lease history** | Quién tuvo qué dirección y cuándo — 90 días |
| **Access control** | Lista de bloqueo de MAC y relay agents de confianza |
| **Dynamic DNS** | Actualizaciones RFC 2136 (TSIG) a un servidor DNS externo |
| **Failover** | Desactivado — ver abajo |

## Comportamiento del protocolo

- **Un NAK solo responde a un REQUEST.** Un DISCOVER sin dirección, los tipos de mensaje
  desconocidos y *cualquier error interno* se responden con silencio: un NAK hace que un
  cliente que está renovando suelte su dirección.
- **Validación del REQUEST**: la dirección pedida se compara con la subred seleccionada, los
  pools, las exclusiones y las direcciones de red/broadcast/router — red equivocada → NAK.
- **Estabilidad de la dirección**: DISCOVER vuelve a ofrecer el lease actual del cliente,
  luego la opción 50, luego el pool. Las direcciones ofrecidas se reservan 60 s (dos clientes
  que arrancan juntos nunca reciben la misma) y **se les hace ping primero**
  (`Dhcp:PingCheck`). Un DECLINE pone la dirección en cuarentena por 1 h.
- **Relays**: giaddr gana sobre la interfaz de recepción; las respuestas van a relay:67, a
  ciaddr por unicast, o por broadcast. Las respuestas se rellenan hasta 300 bytes.
- **Server identifier** (54) es nuestra dirección en la interfaz de recepción, nunca el router
  de la subred.
- **La opción 121** siempre lleva una ruta 0/0 vía el router (RFC 3442).
- **Las opciones 61 y 82** se devuelven tal cual (RFC 6842 / RFC 3046).
- **PRL (55) y tamaño máximo (57)** se respetan: con una lista de peticiones solo se envía lo
  que se pidió, más 53/54/1/3/51/58/59, los ecos de 61/82 y las opciones de arranque; las
  respuestas caben en la opción 57 (548 bytes sin ella). Las opciones personalizadas no se
  filtran por la 55, pero las pedidas van primero.
- **RELEASE/DECLINE** solo se aceptan para nuestro server id y el lease **propio** del cliente.
- El raw socket descarta `PACKET_OTHERHOST`/`OUTGOING` y los unicast que no van dirigidos a nosotros.
- Una interfaz con problemas nunca detiene a las demás.

## Opciones, clases y precedencia

- Opciones estándar 1/2/3/6/15/26/28/42/44/46/100/119/121 y 51/58/59 desde la subred.
- **Opciones personalizadas** (DHCP → Custom options) se emiten al final, **host > clase >
  subred > global**, y nunca sobrescriben un código que el propio servidor escribió.
- **Las clases** coinciden por vendor class, user class, prefijo de MAC, tipo de hardware,
  client id, hostname, relay info o una opción genérica; los pools pueden permitir o denegar
  clases, o atender solo a clientes conocidos.
- **El tiempo de lease** sale del `lease_time` propio de la reserva (60 s – 1 año) o del valor
  por defecto de la subred.

## Arranque por red

| Cliente | Recibe |
|---|---|
| PXE BIOS / UEFI (opción 93, o `Arch:` en la 60) | el archivo BIOS o UEFI, con 60 `PXEClient` + 43 |
| iPXE (user class `iPXE`) | `boot_filename_ipxe` — rompe el bucle de chainload |
| Arranque HTTP UEFI (60 `HTTPClient…`) | el URI HTTP de la subred en la opción 67 y 60 `HTTPClient`; sin URI = una oferta normal |
| UEFI ARM64 (arch 11) | `boot_filename_arm64`, con el archivo UEFI como respaldo |
| Otras arquitecturas | mediante una clase con coincidencia en la opción 93 |

Un nombre de archivo de arranque de más de 127 bytes nunca se trunca dentro del campo `file`.

## Control de acceso

- **Lista de bloqueo de MAC**: una MAC bloqueada no recibe respuesta a nada, y bloquearla
  libera su lease.
- **Relays de confianza**: sin relays en la lista = sin cambios. En cuanto se confía en un
  relay, los paquetes de otros relays se descartan; la opción 82 en paquetes directos
  (giaddr 0, insertada por switches con snooping) se sigue respondiendo y devolviendo, pero no
  puede seleccionar una clase ni un pool. Un relay marcado como *refused* siempre se descarta.
- **Límite de tasa**: un token bucket por MAC en el bucle de recepción, antes de la cola
  (ráfaga de 20, luego 2/s; `Dhcp:RateLimit:{Enabled,Burst,PerSecond}`). Una tabla fija de
  4096 entradas: una avalancha de MAC falsificadas desplaza entradas, nunca hace crecer la memoria.

## Nombres DNS

El daemon publica en Unbound los nombres de host de leases y reservas
(`/etc/unbound/unbound.conf.d/netfirewall-hosts.conf`), así `ping nas.home.lan` funciona
desde la LAN. El DNS dinámico hacia un servidor externo corre fuera de la ruta de los paquetes.

## Alertas e historial

- Banner de agotamiento del pool al 85 % / 95 %.
- Detección de **servidor DHCP intruso**: si se ven respuestas de otro servidor en una LAN, se
  levanta una alerta.
- El historial de leases se escribe con cada flush de leases y se conserva 90 días.
- Las tablas de leases se exportan a CSV / xlsx.

## El failover está desactivado

El protocolo entre peers no tiene listener; activarlo llegaba a detener el DHCP en ambos
equipos, así que está bloqueado. Se pueden registrar peers, pero se ignoran. Corre un solo
servidor DHCP.

## Rendimiento

Unos **0.85 µs y 2.4 KB** de trabajo de CPU por paquete en el pipeline completo (paquete crudo
→ respuesta). El servidor está limitado por sus escrituras a la base, que son write-behind por
conjuntos desde una caché de leases en memoria. Los paquetes pasan por un canal acotado (1024,
drop-oldest); el log periódico de estadísticas muestra la cantidad pendiente — valores cerca
de la capacidad significan que se están descartando paquetes.

## Estado frente a otros servidores

| Área | Estado |
|---|---|
| Intercambio básico RFC 2131/2132, validación, detección de conflictos | ✅ |
| Varias subredes/interfaces, pools, exclusiones, reservas | ✅ |
| Clases, pools por clase, opciones personalizadas, lease/opciones por host | ✅ |
| Relays, opción 82, relays de confianza | ✅ |
| PXE, iPXE, arranque HTTP UEFI, ARM64 | ✅ |
| Nombres DNS locales, DDNS RFC 2136 | ✅ |
| Historial de leases, alertas de agotamiento y de servidor intruso, límite de tasa, lista de bloqueo | ✅ |
| Client identifier (61) como clave del lease | 🟡 se devuelve; los leases se indexan por MAC |
| Option overload (52), FORCERENEW, LEASEQUERY, hooks de eventos | ❌ |
| Failover / HA | ⛔ desactivado a propósito |
| DHCPv6 / Router Advertisements | ❌ solo IPv4 |

## Solución de problemas

Empieza con **Diagnostics → DHCP doctor** ([Diagnóstico](Diagnostics-ES#doctor-de-dhcp)).
Desde una shell:

```bash
systemctl status netfirewall-dhcp
ss -ulpn 'sport = :67'
journalctl -u netfirewall-dhcp -n 100 --no-pager
```

Un cliente no recibe lease cuando: la subred no está asociada a una interfaz que realmente
tenga una dirección dentro de ella, el pool está lleno, la MAC está bloqueada, el relay no es
de confianza, o la cadena input no acepta udp/67.
