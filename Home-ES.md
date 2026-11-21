[English](Home) · **Español**

# NetFirewall

**Un firewall Linux que manejas desde el navegador, donde la base de datos es la configuración.**

Reglas de firewall, DHCP, WireGuard, dos enlaces a Internet, QoS y policy routing, todo
guardado en una base PostgreSQL y convertido en nftables, rutas y túneles por un pequeño
daemon privilegiado. Se administra desde una interfaz web, una TUI de consola o la shell.
Corre en un Debian o Ubuntu normal y se instala desde un solo tarball.

![Panel de NetFirewall](https://raw.githubusercontent.com/mchinchilla/NetFirewall/master/docs/images/dashboard.png)

> La documentación de referencia vive en [`docs/`](https://github.com/mchinchilla/NetFirewall/tree/master/docs)
> en el repositorio y es la fuente canónica. Esta wiki explica, da contexto y profundiza.

## La idea

- **La base de datos es la configuración.** Cada regla, lease, peer y ruta vive en
  PostgreSQL. El kernel tiene una copia derivada de ella: *Apply* la regenera, el equipo la
  vuelve a aplicar en cada arranque y la interfaz avisa cuando las dos se separan. Respaldar
  la base es respaldar el firewall.
- **Un solo proceso puede tocar el kernel.** La interfaz web corre como un usuario sin
  privilegios ni capabilities. Cada cambio a nftables, rutas, `tc` o WireGuard pasa por un
  daemon en un socket Unix que verifica quién llama (`SO_PEERCRED`) y con qué sesión.
- **Todo cambio se puede deshacer.** Las acciones destructivas vuelven a pedir tu código
  TOTP, cada Apply guarda un respaldo, una actualización que no queda sana hace rollback
  sola, y una regla cuyos objetos no resuelven a nada se omite, nunca se amplía a "any".
- **Nada se descarga en tiempo de ejecución.** Scripts, estilos, fuentes y la llave del
  repositorio de PostgreSQL viajan en el bundle.

## Por dónde empezar

| Quiero… | Lee |
|---|---|
| Instalarlo en un equipo nuevo | [Instalación](Installation-ES) |
| Actualizar o hacer rollback | [Actualización y rollback](Upgrade-and-Rollback-ES) |
| Entender las piezas | [Arquitectura](Architecture-ES) |
| Escribir reglas, NAT, QoS, horarios | [Firewall](Firewall-ES) |
| Configurar interfaces, dos WAN, rutas, objetos | [Red y WAN](Network-and-WAN-ES) |
| Dar DHCP a la LAN | [Servidor DHCP](DHCP-Server-ES) |
| Acceso remoto y túneles salientes | [VPN](VPN-ES) |
| Vigilar el tráfico y el equipo | [Monitoreo](Monitoring-ES) |
| Averiguar por qué algo no funciona | [Diagnóstico](Diagnostics-ES) · [Operación](Operations-ES) · [Doctor](Doctor-ES) |
| Usuarios, TOTP, la master key, recuperación | [Seguridad y cuentas](Security-and-Accounts-ES) |
| Encender equipos de la LAN | [Wake-on-LAN](Wake-on-LAN-ES) |
| Compilar, probar, contribuir | [Desarrollo](Development-ES) |

## Límites

Conviene saberlos antes de ponerlo frente a tu red:

- **Solo IPv4.** Todavía no hay DHCPv6, router advertisements ni reglas IPv6.
- **Un solo equipo.** El failover de DHCP entre dos firewalls está desactivado: el protocolo
  entre peers no está implementado, y activarlo llegaba a detener el DHCP en ambos.
- **Debian y Ubuntu** con systemd son los únicos hosts probados.
- **Dos funciones salen a Internet a propósito:** la organización/país de un destino viene de
  [ip.guide](https://ip.guide) (con caché por prefijo), y la prueba de velocidad descarga
  archivos de prueba.

## Licencia

MIT — ver [LICENSE.txt](https://github.com/mchinchilla/NetFirewall/blob/master/LICENSE.txt).
