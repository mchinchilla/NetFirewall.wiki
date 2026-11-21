[English](Architecture) · **Español**

# Arquitectura

```mermaid
graph LR
    B[Navegador] -->|HTTPS · nginx| W[Web UI<br/>sin privilegios]
    T[TUI / curl como root] --> D
    W -->|Socket Unix<br/>verificación del peer + sesión| D[Daemon<br/>CAP_NET_ADMIN]
    W --- P[(PostgreSQL)]
    D --- P
    H[Servidor DHCP<br/>UDP/67] --- P
    D --> K[nftables · ip rule/route · tc<br/>WireGuard · Unbound]
```

## Los procesos

| Proceso | Corre como | Qué hace |
|---|---|---|
| `netfirewall-web` | `netfirewall-web`, **cero capabilities** | Interfaz ASP.NET Core MVC (HTMX, Alpine.js, Tailwind). Lee y escribe la base de datos; le pide al daemon todo lo que toca el kernel. |
| `netfirewall-daemon` | root, limitado a `CAP_NET_ADMIN CAP_NET_RAW CAP_DAC_OVERRIDE CAP_CHOWN` | El único proceso privilegiado. Aplica el estado (nftables, `tc`, policy routing, WireGuard, nombres de host en Unbound), corre los monitores de salud de WAN y VPN, el muestreador de tráfico de conntrack y las herramientas de diagnóstico. Escucha en `/run/netfirewall/control.sock`. |
| `netfirewall-dhcp` | `CAP_NET_BIND_SERVICE CAP_NET_RAW` | El servidor DHCPv4, opcional (`setup.sh --with-dhcp`). Ver [Servidor DHCP](DHCP-Server-ES). |
| `netfirewall-bootstrap` | oneshot, `PartOf=` del daemon | Vuelve a empujar el estado de la base al kernel en el arranque. Ver [Operación](Operations-ES#aplicación-al-arranque). |
| `netfirewall-tui` | root, en la consola | Administración con Spectre.Console: inicio de sesión, interfaces de red, recuperación de emergencia. |
| `netfirewall-doctor` | cualquiera | Valida un despliegue en una sola tabla. Ver [Doctor](Doctor-ES). |
| `netfirewall-migrate` | cualquiera | Migraciones de esquema forward-only. Ver [Operación](Operations-ES#migraciones-y-esquema). |

## El socket del daemon

`/run/netfirewall/control.sock` es `0660 root:netfirewall`. El usuario de la Web es miembro
del grupo `netfirewall`. En cada conexión el daemon lee las credenciales del peer
(`SO_PEERCRED` en Linux) y acepta solo los UID de `Daemon__AcceptedPeerUids` — el UID de la
Web y `0` (para que herramientas de root como la TUI o `curl` lleguen). Las peticiones de la
Web además llevan la sesión del usuario; los endpoints destructivos exigen un step-up TOTP
reciente.

Un peer root no necesita sesión, y eso es lo que permite que la aplicación al arranque y la
pantalla de recuperación de la TUI funcionen cuando nadie ha iniciado sesión.

## Flujo de datos de un cambio

1. Editas una regla en la Web. Se escribe en PostgreSQL — en el kernel todavía no cambia nada.
2. La página Apply muestra que la base y el ruleset en vivo difieren (por tipo: firewall,
   QoS, policy routing, VPN).
3. **Apply** (con TOTP) le pide al daemon que regenere: lee la base, escribe el archivo de
   nftables, lo valida (`nft -c`), lo carga y registra el resultado en `fw_apply_history`.
4. En cada arranque la unidad bootstrap repite el paso 3, así el kernel siempre coincide con
   la base.

## Sandboxing

Cada unidad corre bajo un sandbox estricto de systemd: `ProtectSystem=strict` con
`ReadWritePaths` acotados, `NoNewPrivileges`, `PrivateTmp`, `PrivateDevices`, `ProtectHome`,
`ProtectKernelTunables/Modules/Logs/ControlGroups/Clock/Hostname`, `LockPersonality`,
`RestrictNamespaces`, `RestrictAddressFamilies`, y un `SystemCallFilter` que niega
`@mount @swap @reboot @raw-io @cpu-emulation @privileged`.

`MemoryDenyWriteExecute` está **apagado** a propósito: tumbaría el JIT de .NET.

La única ruta escribible de la Web es `/var/lib/netfirewall/web`. Entrar al proceso web no te
da root ni la master key de TOTP (con `Daemon:UseForTotp=true` la llave vive solo en el
daemon — ver [Seguridad y cuentas](Security-and-Accounts-ES#la-master-key)).

## Proyectos del repositorio

| Proyecto | Rol |
|---|---|
| `NetFirewall.Web` | Interfaz MVC; tablas de datos de [NetOpenGrid](https://github.com/mchinchilla/NetOpenGrid) en iframes del mismo origen |
| `NetFirewall.Daemon` | Daemon privilegiado (minimal APIs sobre el socket Unix) |
| `NetFirewall.DhcpServer` | Host del servidor DHCP |
| `NetFirewall.Services` | Lógica de negocio y acceso a datos (Npgsql + RepoDb), compartidos por todos los hosts |
| `NetFirewall.Models` | POCOs, DTOs y helpers puros; el sobre `ServiceResponse<T>` |
| `NetFirewall.Tui` · `NetFirewall.Doctor` · `NetFirewall.Migrations` | Administración de consola, verificador del despliegue, runner de migraciones |
| `NetFirewall.AppHost` · `NetFirewall.ServiceDefaults` · `NetFirewall.ApiService` | Orquestación de desarrollo con .NET Aspire |
| `NetFirewall.Tests` · `NetFirewall.Benchmarks` | Suite xUnit (~1900 pruebas), BenchmarkDotNet |
| `NetFirewall.WanMonitor` | Monitor de WAN independiente, obsoleto (absorbido por el daemon) |
| `deploy/` | `build-bundle.sh`, `setup.sh`, `uninstall.sh`, unidades, nginx, plantillas |

## Base de datos

Una sola base PostgreSQL, `net_firewall`. El esquema se construye con migraciones numeradas
y forward-only en `NetFirewall.Services/sql/migrations/`. Varios servicios escuchan
`NOTIFY` de PostgreSQL, así un cambio hecho en la Web (una reserva, una MAC bloqueada, un
horario) llega al daemon o al servidor DHCP sin reiniciar.
