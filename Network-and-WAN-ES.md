[English](Network-and-WAN) · **Español**

# Red y WAN

## Interfaces

**Network → Interfaces**: nombre, tipo (`WAN`, `LAN`, `VPN`…), rol, direccionamiento DHCP o
estático, IP, máscara, gateway, DNS, MTU, id y padre de VLAN, MAC override, descripción,
arranque automático, habilitada.

- **Re-detect** concilia la lista con las NIC que ve el kernel.
- **Preview** muestra el archivo que se escribiría; **Apply** (TOTP) lo escribe con el writer
  que corresponde a la distribución:

| El host usa | Se escribe en | Después |
|---|---|---|
| ifupdown (Debian) | `/etc/network/interfaces.d/` (se respalda el archivo anterior) | `ifdown`/`ifup`, con `ip` como respaldo |
| netplan (Ubuntu) | `/etc/netplan/<prefix>-<iface>.yaml` | `netplan apply` |
| NetworkManager | perfil de conexión | `nmcli` reload/up |

La TUI de consola (`netfirewall-tui`) también puede editar y aplicar interfaces — útil cuando
una dirección equivocada te dejó sin acceso a la interfaz web.

## Rutas estáticas

**Network → Static routes**: interfaz, destino, gateway, métrica, descripción, habilitada y una
tabla de policy opcional. **Apply** (TOTP) reescribe la config persistente de la interfaz y
ejecuta `ip route replace` de inmediato; **Delete** ejecuta `ip route del`. Editar requiere
Admin u Operator.

## Objetos de red y servicios

Las reglas se refieren a **nombres**, no a direcciones o puertos crudos — cambia un objeto una
vez y todas las reglas que lo usan lo siguen en el siguiente Apply.

- **Objetos** (Network → Objects): `host` (una lista, se permiten rangos), `network`, `range`,
  `group` y `fqdn`. El panel de edición muestra todos los lugares donde se usa un objeto.
- Los **objetos FQDN** se resuelven al momento de aplicar, con una caché con TTL
  (`network_objects.fqdn_ttl_seconds`); si el DNS falla, se reutilizan las últimas direcciones
  conocidas.
- **Servicios** (Network → Services): protocolo (`tcp`, `udp`, `tcp+udp`, `icmp`), puerto o
  rango, categoría; se admiten grupos; los servicios comunes vienen incluidos.

Los objetos se expanden cuando se aplica el firewall, no en vivo.

## Dos WAN y failover

**Network → WAN failover** configura la sonda de salud de cada enlace:

| Campo | Significado |
|---|---|
| Priority | Gana el menor mientras esté sano |
| Ping targets | Hosts a sondear (vacío = el gateway) |
| Probe fwmark | La marca que lleva la sonda (`ping -m`), para que salga por la policy rule de **esta** WAN |
| Failover / recovery threshold | Fallas consecutivas para marcarla caída (3 por defecto) / éxitos para marcarla arriba (5 por defecto) |
| Enabled | |

El daemon sondea cada 30 s aproximadamente y, cuando cambia la ganadora, reemplaza la ruta por
defecto en la tabla main. Los cambios entran en vigor en el siguiente ciclo. Si todas las WAN
están caídas, se conserva la ruta por defecto actual. La lógica de decisión completa está en
[Operación](Operations-ES#failover-de-dos-wan).

- **Prueba una WAN por su marca, nunca con `-I`**: `ping -m 256 1.1.1.1`. El policy routing
  ignora `ping -I`, así que una falla con `-I` no prueba nada.
- **Override manual** (TOTP): fija una WAN como activa. La fijación se mantiene solo mientras
  esa WAN esté sana; si se cae, la fijación se borra. Mientras está fijada, el failover
  automático queda congelado (el doctor de WAN avisa).
- Los **servicios entrantes en la WAN secundaria** necesitan un probe fwmark en **ambas** WAN,
  para que las respuestas se dirijan de vuelta por el enlace por el que entraron.

El throughput, la latencia y la salud por WAN están en el panel y en la tarjeta de salud de
WAN; una prueba de velocidad fijada a un enlace está en
[Diagnóstico](Diagnostics-ES#prueba-de-velocidad-de-wan).

## Policy routing

Las tablas de enrutamiento con nombre y las reglas `fwmark → table` viven en la base de datos y
se aplican desde **Firewall → Apply** (sección de policy routing) o con el *Apply all* de VPN.
Normalmente no las editas a mano: las crean el panel de egress de VPN, el asistente de
configuración y las plantillas. Ver
[VPN → Enviar equipos de la LAN por un túnel](VPN-ES#enviar-equipos-de-la-lan-por-un-túnel).

`rp_filter=1` (estricto) descarta en silencio las respuestas con policy routing; usa `2`
(loose) — ver [Operación](Operations-ES#requisitos-del-kernel).

## Wake-on-LAN

Dispositivos guardados y botones Wake en las filas de DHCP — ver [Wake-on-LAN](Wake-on-LAN-ES).
