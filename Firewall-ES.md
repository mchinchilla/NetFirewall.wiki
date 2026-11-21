[English](Firewall) · **Español**

# Firewall

Todo lo que está bajo **Firewall** en la interfaz se guarda en PostgreSQL. **Guardar no cambia
nada en el kernel**: la página **Apply / Live ruleset** regenera nftables, QoS y policy routing
a partir de la base de datos. Todas las páginas de Firewall requieren el rol **Admin** u
**Operator**.

## Reglas de filtrado

Campos: cadena (`input`, `forward`, `output`), acción (`accept`, `drop`, `reject`, `log`),
protocolo, interfaz de entrada/salida, origen y destino (direcciones literales u
[objetos de red](Network-and-WAN-ES#objetos-de-red-y-servicios)), puertos de destino (literales o
servicios con nombre), estado de la conexión, límite de tasa, prefijo de log, prioridad,
habilitada, un [horario](#horarios) opcional e *invert schedule*.

- El editor muestra una **vista previa en vivo de la línea nft exacta**, producida por el mismo
  generador que usa Apply.
- La lista se puede mostrar en orden de evaluación; las reglas que nunca pueden coincidir
  (tapadas por una anterior) se marcan.
- **Protección contra bypass**: una regla `accept` que coincidiría con todo el tráfico (por
  ejemplo tcp + un límite de tasa y nada más) se rechaza al guardar y el generador la omite —
  haría inalcanzable el `drop` por defecto.
- Una regla cuyos objetos no resuelven a nada se **omite, nunca se amplía** a "any".
- Las reglas usan `iifname`/`oifname`, así que una regla que nombra una interfaz caída (por
  ejemplo, un túnel) igual se carga.

## NAT y redirección de puertos

- **Reglas NAT**: `masquerade` o `snat`, red de origen, interfaz de salida, dirección SNAT, prioridad.
- **Redirecciones de puertos** (DNAT): protocolo, interfaz de entrada, orígenes permitidos,
  puerto o rango externo, IP y puerto internos, prioridad.

Una redirección de puertos en la WAN **secundaria** necesita que ambas WAN tengan un probe
fwmark, o las respuestas salen por la primaria — ver
[Red y WAN](Network-and-WAN-ES#dos-wan-y-failover).

## Marcas de tráfico y reglas mangle

- **Marcas de tráfico**: un valor de fwmark con nombre (y una descripción).
- **Reglas mangle**: cadena (`prerouting`/`postrouting`), marca a poner, protocolo,
  origen/destino, puertos. Las marcas controlan las clases de QoS y el policy routing.

Cada regla de marcado generada termina en `return`: `meta mark set` no es terminal, y sin él una
regla más amplia posterior sobrescribiría la marca de un host específico.

## QoS

Una configuración por interfaz (habilitada, ancho de banda total en Mbps), cada una con clases:
nombre, marca, Mbps garantizados, Mbps máximos, prioridad. Apply genera un script `tc` HTB; la
página de Apply lo muestra antes de que lo apliques.

## Horarios

Un horario es un nombre, días de la semana, hora de inicio y de fin, una zona horaria IANA y un
indicador de habilitado. Una ventana cuyo inicio es posterior a su fin cruza la medianoche.

Asocia un horario a una regla de filtrado, o usa **Time policy** en la página Filter rules:

- **Block during the window** — una regla drop activa dentro de la ventana ("bloquear los
  dispositivos de los niños después de las 22:00").
- **Allow during the window** — la misma regla con *invert*, activa fuera de la ventana.

Los horarios son lo único que se aplica **por sí solo**: un watcher en el daemon regenera
nftables al inicio y al fin de cada ventana, al arrancar el daemon y cuando cambia un horario o
una regla con horario. Como regenera todo el ruleset desde la base de datos, **cualquier otra
edición del firewall sin aplicar también entra en vigor en ese momento** — aplica o revierte
las ediciones pendientes antes del borde de una ventana.

## Apply / Live ruleset

Tres secciones, cada una con una vista previa y un botón **Apply** que requiere step-up TOTP:

| Sección | Vista previa | Apply |
|---|---|---|
| nftables | config generada junto al `nft list ruleset` en vivo | validación con `nft -c -f`, respaldo del ruleset actual, carga; rollback desde el respaldo si falla |
| QoS | el script `tc` | `tc qdisc / class / filter` |
| Policy routing | un dry run del daemon | `ip rule`, `ip route`, `/etc/iproute2/rt_tables` |

Cada Apply se registra en `fw_apply_history`. El panel muestra los **cambios pendientes** —
ediciones registradas en el log de auditoría desde el último Apply exitoso de ese tipo — para
que veas cuándo la base de datos y el kernel se separaron.

Borrar una fila de filtrado, NAT, redirección de puertos, marca, mangle o QoS también requiere
step-up TOTP.

## Log de auditoría

Tabla, registro, acción, valores anterior y nuevo, y usuario de cada cambio. Retención:
`audit.retention_days` (Settings).

## Asistente de configuración

`/setup/wizard` (Admin; también en la barra lateral) arma una primera configuración en cinco pasos:

1. **Red** — asigna a cada NIC un rol (`wan_primary`, `wan_secondary`, `lan`, `vpn`,
   `disabled`), direccionamiento DHCP o estático, MTU, MAC override. Los dispositivos que
   pertenecen a servicios (`wg*`, `tun*`, `docker*`, `br-*`, `veth*`, …) se ocultan.
2. **LAN** — IP y máscara del servidor, DHCP activado/desactivado con rango, dominio y tiempo
   de lease.
3. **Firewall** — o bien interruptores manuales (NAT, SSH, ICMP, DHCP, DNS, Web UI, LAN → WAN,
   descartar inválidos; siempre se agrega un drop de input por defecto) o un **conjunto de
   reglas inicial**:
   - arquetipo **Gateway** (NAT, WAN con default-deny), **Router** (sin NAT) o **Bastion**
     (solo input, sin forwarding);
   - interruptores para NAT, multi-WAN (2+ WAN), acceso de administración (SSH + 443 desde el
     objeto `MGMT_SOURCES`), ICMP, DHCP, DNS y una redirección de puertos de ejemplo
     deshabilitada;
   - crea objetos con nombre (`LAN_NETWORKS`, `RFC1918`, `BOGONS`, `MGMT_SOURCES`) y filas
     etiquetadas `[tpl]`. Volver a ejecutarlo reemplaza solo las filas etiquetadas; *Clear
     template* las elimina.
4. **Servicios** — upstreams del reenviador DNS, WireGuard (subred, puerto), QoS
   (descarga/subida).
5. **Revisar y aplicar** (TOTP) — escribe todo, aplica DNS, WireGuard y QoS. **No** aplica
   nftables (hazlo desde Firewall → Apply) y no reinicia la red (después aparece un botón
   *Restart networking*).

Un equipo sin ninguna regla de input habilitada nunca queda bloqueado al arrancar: la
aplicación al arranque y la de inicio lo omiten hasta que tengas una.
