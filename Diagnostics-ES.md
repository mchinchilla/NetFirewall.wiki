[English](Diagnostics) · **Español**

# Diagnóstico

La sección **Diagnostics** responde dos preguntas que el resto de la interfaz no puede:
*¿a dónde iría este paquete?* y *¿dónde murió?*

Cada herramienta corre **en el daemon** (necesita root, `CAP_NET_ADMIN` para `ping -m`, y el
journal del kernel). La Web valida el formulario, el daemon lo vuelve a validar, lo ejecuta
dentro de un presupuesto de tiempo y lo registra en el historial. La mayoría de las
herramientas son de **solo lectura**; los remedios junto a una verificación fallida enlazan a
las páginas que aplican cambios.

## Herramientas

| Herramienta | Qué ejecuta | Por qué existe |
|---|---|---|
| Ping | `ping -n -c N -W T [-m mark \| -I iface]` | Una WAN o un túnel se debe probar por su **fwmark**, no con `-I`: el policy routing ignora el bind, así que una falla con `-I` no prueba nada. |
| Traceroute | `traceroute -n -q 1`, o `ping -t <ttl> -m <mark>` por salto cuando hay una marca | traceroute no tiene opción de fwmark. |
| Oráculo de rutas | `ip -j route get <dst> [from] [iif] [mark]` | Qué tabla y qué dispositivo elige el kernel, incluidas las tablas de policy routing. |
| Búsqueda en conntrack | `conntrack -L -o extended` con filtros del lado del kernel | La **tupla de respuesta** muestra a qué se hizo NAT un flujo — dirección del túnel = salió por el túnel. |
| Log de descartes | `journalctl -k` | Decodifica las líneas `log prefix` de nftables (INPUT_DROP, FORWARD_DROP, SPOOFED_SRC…), martians y mensajes de WireGuard, con los prefijos/orígenes/puertos más frecuentes. |
| Interfaces y vecinos | `/sys/class/net`, `ip -j addr`, `ip -j neigh` | Estado del enlace, MTU, contadores, errores, ARP. |
| Parámetros del kernel | `/proc/sys` + métricas de conntrack | `ip_forward`, `rp_filter` **efectivo** (el modo estricto descarta en silencio las respuestas con policy routing), `log_martians`, margen de conntrack. |

## Doctores

Cuatro checklists sobre un mismo motor: las verificaciones corren en paralelo con un límite de
concurrencia, cada una con su propio plazo; una verificación que se pasa del tiempo o lanza una
excepción se vuelve **Skip** en lugar de hundir el reporte. Cada ejecución se guarda en el historial.

| Doctor | Responde |
|---|---|
| **VPN** | ¿Por qué el túnel aparece conectado pero no pasa nada? |
| **WAN** | ¿Por qué el tráfico va por el enlace equivocado, o por qué no saltó el failover? |
| **DHCP** | ¿Por qué este cliente no recibe un lease? |
| **DNS** | ¿Por qué la LAN no resuelve? |

### Doctor de VPN

~24 verificaciones sobre un contexto memoizado (veinte verificaciones cuestan un solo
`nft list ruleset` y un solo `wg show dump`):

- **Config** — interfaz habilitada, CIDR de host válido, `Table=off` cuando existe un peer
  upstream, roles de peers coherentes, MTU razonable.
- **Interfaz** — presente, arriba, dirección en vivo == dirección configurada, MTU, puerto de escucha.
- **Handshake** — por peer; un handshake reciente con `rx = 0` se marca ("el otro extremo nos descarta").
- **Ruta** — `ip route get <endpoint>` no debe hacer bucle hacia el túnel.
- **Policy routing** — la regla para la marca del túnel existe, su tabla no está vacía y tiene
  `default dev <iface>`, y una sonda marcada realmente selecciona el túnel.
- **Firewall** (ruleset en vivo) — masquerade saliendo por el túnel, forwarding LAN ↔ túnel,
  listener aceptado, ningún `meta mark set` comodín sin restricciones.
- **Kernel** y **Journal** — sysctls y descartes/martians recientes de la interfaz.

Junto a la checklist:

- **Sonda del plano de datos** — lee `wg show transfer`, hace ping, vuelve a leer y clasifica:
  `ok` · `remote-drops` (tx crece, rx plano → nuestro origen no está en sus AllowedIPs) ·
  `local-routing` (nada entró al túnel) · `replies-dropped` (rp_filter o INPUT) ·
  `no-interface` · `inconclusive`.
- **Comparar con la config emitida** — pega la config de wg-quick que te mandó el administrador
  remoto; compara Address, llaves, endpoint, AllowedIPs y MTU. Las llaves privadas y
  precompartidas se eliminan en la Web **y** en el daemon, y nunca se guardan.

### Doctor de WAN

Compara la base de datos, el policy routing del kernel y lo que cree el monitor de salud:
inventario y estado del enlace; config de failover (`wan_health_config` debe cubrir cada WAN
con destinos y un probe fwmark — una tabla vacía es un **Fail**); veredicto del monitor y qué
tan viejo es; regla por WAN + `ip route get … mark` saliendo por esa WAN; dueño de la ruta por
defecto frente a la WAN activa (un override manual es un Warn); ping en vivo por WAN usando su marca.

### Doctor de DHCP

Unidad activa y habilitada, UDP/67 enlazado; cada subred habilitada asociada a una interfaz que
tenga una dirección dentro de ella; pools razonables, la presión del pool avisa al 80 % y falla
al 95 %; actividad reciente de leases; la cadena input acepta udp/67. DHCP no instalado = Skip.

### Doctor de DNS

Consultas DNS crudas desde el daemon (sin depender de `dig`): unidad del resolver activa; algo
escucha en el 53 (solo loopback = Fail); una consulta A respondida localmente **y en cada
dirección de la LAN tal como lo haría un cliente**; reglas de firewall para el 53; alcance a los
upstreams (apunta al doctor de WAN cuando falla).

## Herramientas invasivas

Estas cambian el equipo (o llenan un enlace) mientras corren: **solo Admin, step-up TOTP**,
auditadas, y **una a la vez en todo el equipo**. Corren como trabajos del daemon; la página
consulta hasta que terminan.

### Inspector de flujos

"¿Qué regla decidió el destino de este paquete?" Crea una tabla propia, `ip netfw_diag`, con
cadenas en prioridad **-300** (hook raw, antes de conntrack) cuya única regla pone `nftrace` en
los paquetes que describes, y luego transmite `nft monitor trace`. Tu ruleset nunca se edita;
la limpieza es un único `nft delete table` atómico en un `finally`, que se repite al arrancar el
daemon. Se requiere al menos un criterio de coincidencia. Si alguna vez la encuentras olvidada:

```bash
nft delete table ip netfw_diag
```

### Captura de paquetes

`timeout --signal=INT <sec> tcpdump … -w <file> <filter>` — acotada **y** un pcap válido.
Los filtros pasan por una lista de caracteres permitidos y una compilación real con
`tcpdump -d`. Los archivos se nombran por id de trabajo bajo
`/var/lib/netfirewall/daemon/captures` y expiran tras `diagnostics.capture_retention_hours`
(24 por defecto). Snaplen 64 = solo encabezados. Necesita `AF_PACKET` en la unidad del daemon
(ya está; quítalo para desactivar las capturas).

### Prueba de velocidad de WAN

Descarga a través de **un** enlace y reporta Mbps promedio y pico, tiempo hasta el primer byte
y una curva en vivo por segundo.

- **Dirigida por fwmark, nunca por interfaz**: cada socket recibe `SO_MARK` = el
  `probe_fwmark` de la WAN. Una WAN sin probe mark se rechaza.
- **Ráfaga de velocidad** (5–30 s, 1–8 conexiones HTTP/1.1 en paralelo, tope de 10–2000 MB) o
  **descarga completa** (un archivo entero, como la ISO de una distro, hasta 180 min, por
  partes y reanudable cuando el servidor soporta rangos; reporta el segundo más lento, los
  segundos detenidos y las reconexiones).
- **Orígenes**: una lista curada (ISOs de Cloudflare, Hetzner, OVH, openSUSE y AlmaLinux) o una
  URL http/https propia cuya dirección debe ser **pública** al momento de conectar.
- El resto del tráfico en la WAN durante la prueba se mide y se muestra aparte.
- **Conservar el archivo** (opcional): descargable por 24 h, luego se borra; cuota de 20 GB y
  una reserva de 1 GB de espacio libre por defecto. *Measure to this browser* da la velocidad
  firewall → cliente.

## Quién puede hacer qué

| Acción | Rol | Step-up |
|---|---|---|
| Herramientas de solo lectura y doctores | Admin, Operator | no |
| Purgar el historial | Admin | TOTP |
| Inspector de flujos, captura de paquetes, iniciar una prueba de velocidad | Admin | TOTP |
| Listar / descargar / borrar archivos conservados de pruebas de velocidad | Admin | no |

## Historial

Cada ejecución (quién, parámetros, resultado, duración) se guarda en `diag_runs`.
**Diagnostics → History** filtra por herramienta, estado, fecha y "solo mis ejecuciones", y
muestra el mismo panel que la ejecución en vivo. Retención `diagnostics.history_retention_days`
(30 por defecto, `0` = para siempre).

`ok` / `warn` / `fail` = la herramienta corrió y ese es su veredicto (100 % de pérdida en el
ping es `fail`); `error` / `timeout` / `busy` = no terminó.

## Ajustes

`diagnostics.history_retention_days`, `diagnostics.doctor_budget_seconds` (10–25),
`diagnostics.probe_default_target`, `diagnostics.journal_max_lines`,
`diagnostics.capture_retention_hours`.
