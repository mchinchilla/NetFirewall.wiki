[English](Monitoring) · **Español**

# Monitoreo

Todos los roles, incluido Viewer, pueden ver el panel y las páginas de Monitoring.

![Panel](https://raw.githubusercontent.com/mchinchilla/NetFirewall/master/docs/images/dashboard.png)

## Panel

- **Throughput de WAN en vivo** (cada ~5 s) con un sparkline de 60 minutos, y un gráfico de 24 horas.
- **Where traffic is going** — los destinos principales de toda la LAN (cada ~30 s), con la
  organización (ASN) y el país detrás de cada dirección.
- **Tarjeta de salud de WAN** — estado, enlace activo, latencia por enlace.
- Peers de WireGuard, subredes y pools de DHCP, servicios, horarios activos.
- Cantidad de reglas de firewall, **cambios pendientes** y el estado del último Apply, acciones rápidas.

## Monitoring → Overview

Pestañas en vivo e historial:

- series de tráfico de WAN y tráfico por hora por interfaz;
- **top talkers** en 1 h / 6 h / 24 h / 7 d — expande un host para ver sus destinos;
- coincidencias de reglas drop, horarios activos, interfaces WAN, peers de WireGuard.

Los top talkers vienen de un muestreador de conntrack en el daemon (cada 30 s). Necesita la
contabilidad de bytes de conntrack — si el panel está vacío:

```bash
sysctl net.netfilter.nf_conntrack_acct    # must be 1
```

`setup.sh` instala los drop-ins que la mantienen activa entre reinicios.

## Monitoring → Server

CPU, memoria y carga, ancho de banda de red, discos y sistemas de archivos, procesos e
interfaces del propio firewall, más una franja de 5 mosaicos con los últimos cinco minutos
(también en el panel). Se muestrea en memoria — no se escribe nada en la base de datos.

## Enriquecimiento de destinos (ip.guide)

La organización y el país de un destino vienen de [ip.guide](https://ip.guide), consultados en
segundo plano y **en caché por prefijo** (`ip_asn_cache`). Solo se envían direcciones de
destino públicas — nunca direcciones de la LAN ni de origen. Desactívalo con
`IpAsnResolver:Enabled=false` (configuración del daemon y de la Web — el mismo interruptor gobierna ambos).

## Retención

| Ajuste | Por defecto |
|---|---|
| `monitoring.raw_retention_hours` | 48 |
| `monitoring.hourly_retention_days` | ver Settings |

## Alertas

Las alertas del sistema (túnel VPN caído, pool de DHCP casi lleno, servidor DHCP
intruso…) aparecen como un banner y en el menú de la campana, con historial. Admin y Operator
pueden descartarlas; el banner puede reproducir un sonido cuando una alerta aparece o se despeja.
