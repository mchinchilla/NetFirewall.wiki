[English](Operations) · **Español**

# Operación

NetFirewall en el día a día: cómo llega el estado al kernel, cómo decide el failover de dos
WAN, y los comandos de shell que responden a "está configurado pero no funciona". Las
herramientas propias de la interfaz están en [Diagnóstico](Diagnostics-ES).

## Requisitos del kernel

El forwarding IPv4 debe estar encendido, y el panel de top-talkers del dashboard necesita la
contabilidad de bytes de conntrack. `setup.sh` instala `/etc/sysctl.d/netfirewall.conf` más los
drop-ins de modprobe / modules-load que hacen que `nf_conntrack_acct` sobreviva a los
reinicios, pero **el forwarding lo decides tú**:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-netfirewall-router.conf
sysctl --system
sysctl net.ipv4.ip_forward net.netfilter.nf_conntrack_acct
```

> **Policy routing + `rp_filter`:** el filtrado estricto de ruta inversa (`rp_filter=1`)
> descarta en silencio el tráfico enrutado por fwmark cuya ruta de respuesta difiere de su
> interfaz de entrada. Si el tráfico marcado se niega a salir por la WAN/VPN prevista aunque
> `ip rule` y la tabla se vean bien, usa el modo flexible:
> `sysctl -w net.ipv4.conf.all.rp_filter=2`.

## Aplicación al arranque

El kernel olvida todo al reiniciar; la base de datos no. `netfirewall-bootstrap` (una unidad
oneshot, `PartOf=` del daemon) vuelve a empujar el estado de la base:

```mermaid
sequenceDiagram
    participant systemd
    participant Daemon as netfirewall-daemon
    participant Bootstrap as netfirewall-bootstrap
    participant Kernel
    systemd->>Daemon: arranque (READY=1)
    systemd->>Bootstrap: arranque (After=daemon)
    Bootstrap->>Daemon: POST /v1/firewall/apply?onlyIfConfigured=true
    Daemon->>Kernel: nftables
    Bootstrap->>Daemon: POST /v1/firewall/apply-qos
    Daemon->>Kernel: tc qdisc / class / filter
    Bootstrap->>Daemon: POST /v1/firewall/apply-policy-routing
    Daemon->>Kernel: ip rule + ip route
    Bootstrap->>Daemon: POST /v1/wireguard/apply
    Daemon->>Kernel: cada interfaz WireGuard habilitada
```

`onlyIfConfigured=true` significa que un equipo que nunca se configuró **no** queda bloqueado
por un ruleset default-deny vacío al arrancar. Como la unidad es `PartOf=` del daemon, un
reinicio del daemon también vuelve a aplicar el estado de la base.

## Aplicar a mano

Como root, por el socket del daemon (un peer root no necesita sesión):

```bash
SOCK=/run/netfirewall/control.sock
curl --unix-socket "$SOCK" -X POST http://daemon/v1/firewall/apply
curl --unix-socket "$SOCK" -X POST http://daemon/v1/firewall/apply-qos
curl --unix-socket "$SOCK" -X POST http://daemon/v1/firewall/apply-policy-routing
curl --unix-socket "$SOCK" -X POST http://daemon/v1/wireguard/apply             # every enabled interface
curl --unix-socket "$SOCK" -X POST "http://daemon/v1/wireguard/apply?name=wg0"  # just one
```

## Failover de dos WAN

El monitor de salud de WAN del daemon corre cada 30 s por defecto. Para cada fila habilitada
de `wan_health_config`:

1. **Sondeo**: `ping -m <fwmark>` a cada destino monitoreado. La marca hace que el kernel
   respete `ip rule fwmark X lookup wanN`, así la sonda sale por la WAN que se está probando.
2. **Histéresis**: 3 fallas consecutivas marcan la WAN como caída; 5 éxitos consecutivos la
   marcan como arriba.
3. **Reconciliación**: gana la WAN sana con la prioridad más baja; si el ganador cambió,
   `ip route replace default via <gw> dev <iface>` en la tabla main.
4. **Auditoría**: `wan_health_events` registra cada transición; `fw_apply_history`, cada failover.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Degrading: falla el ping
    Degrading --> Healthy: ping ok
    Degrading --> Down: 3 fallas consecutivas
    Down --> Recovering: ping ok
    Recovering --> Down: falla el ping
    Recovering --> Healthy: 5 éxitos consecutivos
```

Un servicio con DNAT en la WAN secundaria también necesita dirigir por marca de conexión, o sus
respuestas salen por la primaria y mueren aguas arriba: dale un `probe_fwmark` a **ambas** WAN.

## Solución de problemas desde una shell

Todo lo de aquí es de solo lectura y seguro en un equipo en producción.

**Servicios y sockets**

```bash
systemctl status netfirewall-daemon netfirewall-web netfirewall-dhcp
journalctl -u netfirewall-daemon -n 100 --no-pager
ls -l /run/netfirewall/control.sock                      # 0660 root:netfirewall
curl --unix-socket /run/netfirewall/control.sock http://daemon/health
netfirewall-doctor
```

**nftables**

```bash
nft list ruleset
nft -c -f /etc/nftables.conf           # validate the generated file WITHOUT applying
```

> Trampa de mangle: `meta mark set` **no** es terminal. Cada regla que marca debe terminar en
> `return`, o una regla amplia posterior sobrescribe la marca de un host específico de más
> arriba y ese host sale en silencio por el enlace equivocado.

**Policy routing**

```bash
ip rule show
ip route show table all
cat /etc/iproute2/rt_tables
ip route get 8.8.8.8 from 192.168.99.66 mark 0x500   # which device would this marked packet use?
```

**Conntrack (panel de top-talkers vacío)**

```bash
sysctl net.netfilter.nf_conntrack_acct              # MUST be 1, or bytes= is missing
sysctl -w net.netfilter.nf_conntrack_acct=1
conntrack -L -o extended 2>/dev/null | head -3 | grep -o "bytes=[0-9]*"
```

**WireGuard**

```bash
wg show
ip -br link show type wireguard
```

**WAN**

```bash
sysctl net.ipv4.ip_forward
ping -m 256 -c2 1.1.1.1         # test a WAN by its fwmark; -I is ignored by policy routing
ip route show default
```

## Migraciones y esquema

```bash
netfirewall-migrate status   # applied / pending / drifted
netfirewall-migrate up       # apply pending (setup.sh does this on every upgrade, before switching)
```

Forward-only: para deshacer un cambio, escribe una migración nueva. `__migrations` guarda el
SHA-256 de cada archivo aplicado; el runner se niega a continuar si alguno fue editado.

| Rango | Dominio |
|---|---|
| `00001–00004` | Extensiones + núcleo del firewall (interfaces, filter/NAT/mangle, marcas, rutas estáticas, QoS, auditoría) |
| `00005–00010` | DHCP (subredes, pools, opciones, relay, failover, DDNS) + asistente de configuración |
| `00011` | Autenticación (usuarios, sesiones, secretos TOTP, log de auditoría de autenticación) |
| `00012–00013` | Métricas del sistema + ajustes de la aplicación |
| `00014, 00021` | WireGuard (servidores, peers, modos) |
| `00015–00020` | Objetos de red, conjuntos FQDN, perfil de usuario, búsqueda, horarios, servicios |
| `00022` | Historial de Apply (detección de diferencias por tipo) |
| `00023` | Policy routing (tablas con nombre + reglas fwmark) |
| `00024` | Muestras de tráfico LAN (top talkers) |
| `00025–00026` | Salud de WAN + probe fwmark |
| `00027–00029` | Tráfico por destino, caché de ASN, métricas de red |
| `00030–00031` | Índice de búsqueda global |
| `00032–00033, 00036–00037` | Modos de ruta de WireGuard, monitor de salud de VPN, roles de peers |
| `00034–00035` | Auto-seed de salud de WAN + override manual de la WAN activa |
| `00038–00040` | Notify al borrar leases DHCP, inversión de horarios, limpieza de huérfanos |
| `00041` | Historial de ejecuciones de diagnóstico |
| `00042` | Dispositivos Wake-on-LAN |
| `00043–00044` | Alertas del sistema descartables, notify de reservas DHCP |
| `00045` | Una interfaz WireGuard por rol |
| `00046–00049` | DHCP: archivo de arranque iPXE, opciones personalizadas, nombres de host en reservas, historial de leases |
| `00050` | Journal de división de WireGuard (confirmar o revertir) |
| `00051–00054` | DHCP: tiempo de lease por reserva, arranque HTTP/ARM64, lista de bloqueo de MAC, relay agents |

## Auditoría e historial de Apply

```sql
SELECT event_type, username, ip, occurred_at FROM auth_audit_log ORDER BY occurred_at DESC LIMIT 20;
SELECT kind, success, applied_at, applied_by, message FROM fw_apply_history ORDER BY applied_at DESC LIMIT 20;
```

## Piezas obsoletas

| Elemento | Reemplazado por |
|---|---|
| `Bash/firewall.sh` | `netfirewall-bootstrap.service` + tablas de policy routing en la base |
| `NetFirewall.WanMonitor` / `netfirewall-wanmonitor.service` | Monitor de salud de WAN dentro del daemon — desactiva la unidad vieja al actualizar |
| `wg-quick@wg0.service` | Interfaces WireGuard administradas por el daemon |
| Failover de DHCP | Desactivado (protocolo entre peers no implementado) |
| `deploy/install.sh`, `.deb` + ISO del appliance | Bundle de release + `setup.sh` |
