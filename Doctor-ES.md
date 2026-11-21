[English](Doctor) · **Español**

# netfirewall-doctor

Una herramienta de consola que valida un despliegue de NetFirewall de punta a punta y te dice,
en una sola tabla, qué está mal y cómo arreglarlo. Detecta las desviaciones silenciosas del
despliegue — las que "funcionan al iniciar sesión pero rompen la terminal" (un daemon al que le
falta su master key). Viene en cada bundle de release y `setup.sh` lo corre como último paso.

## Ejecución

```bash
netfirewall-doctor                     # everything
netfirewall-doctor --service daemon    # only daemon-relevant checks
netfirewall-doctor --json              # machine-readable
netfirewall-doctor --json | jq '.[] | select(.status != "pass")'
netfirewall-doctor --prefix /opt/tekium/current --etc /etc/netfirewall   # non-default layout
```

Desde el repositorio: `dotnet run --project NetFirewall.Doctor -- --service all`.

| Flag | Significado |
|---|---|
| `--service web\|daemon\|dhcp\|tui\|all` | Filtra las verificaciones (por defecto `all`) |
| `--json` | Arreglo JSON de `{category, name, status, message, remedy, detail}` |
| `--prefix <path>` | Release a inspeccionar (por defecto: la release en la que viene el doctor; si no, `/opt/tekium/current`) |
| `--etc <path>` | Directorio de configuración (por defecto `/etc/netfirewall`) |
| `--help` | Uso, códigos de salida, ejemplos |

**Código de salida**: `0` = sin fallas (se permiten avisos), `1` = al menos una falla.

## Verificaciones

| Categoría | Verifica |
|---|---|
| Env | `daemon.env` + `web.env` existen (daemon.env 0600); las claves obligatorias están presentes y no son placeholders |
| Master key | `NETFIREWALL_MASTER_KEY` en **ambos** archivos env y **idéntica byte a byte** |
| Release instalada | `VERSION` presente; avisa si el layout no es de un bundle |
| Rutas | Binarios bajo el prefix; directorios en `/etc` y `/var/lib` |
| systemd | Daemon y Web activos (Fail si no); DHCP opcional (Warn) |
| Daemon | El socket existe y responde a `/health` |
| Herramientas de diagnóstico | Los binarios que usa la sección Diagnostics (ping, conntrack, tcpdump…) están en el `PATH` (Warn si falta alguno) |
| DHCP | Desplegado, connection string definido, la interfaz configurada existe, algo escucha en UDP/67, su **propia** conexión a la base ve `dhcp_leases` |
| Base de datos | La conexión funciona, PostgreSQL ≥ 14, `__migrations` y las tablas principales presentes |
| Migraciones | Cada `.sql` incluido está aplicado (Warn si hay pendientes); ningún archivo aplicado cambió (Fail) |
| Framing de nginx | Avisa si el proxy envía `X-Frame-Options: DENY` (las tablas necesitan `SAMEORIGIN`) |

Estados: `✓` pass · `✗` fail · `⚠` warn · `–` skip.

El servidor DHCP es opcional (`setup.sh --with-dhcp`), así que su ausencia genera un aviso en
lugar de una falla.

## Comportamiento

- **Fail-soft**: una verificación nunca lanza excepciones — un archivo faltante, un daemon
  inalcanzable o un error de la base se convierten en un Fail o un Skip con un remedio.
- **Multiplataforma**: en macOS/Windows las verificaciones exclusivas de Linux reportan Skip
  en lugar de fallas falsas.

## Agregar una verificación

Implementa `ICheck` en `NetFirewall.Doctor/Checks/`, agrégala al arreglo `checks` en
`Program.cs` y devuelve un `CheckResult` (Pass/Warn/Fail/Skip) con un remedio de una línea.
Protege la lógica exclusiva de Linux con `ctx.IsLinux`. Las pruebas unitarias viven en
`NetFirewall.Tests/Doctor/`.
