[English](Installation) · **Español**

# Instalación

NetFirewall se distribuye como un **bundle de release**: un `tar.gz` con todos los binarios
ya compilados (self-contained, sin .NET en el host), las migraciones SQL, las unidades
systemd, las plantillas de configuración y `setup.sh`. El mismo script **instala** un
firewall nuevo y **actualiza** uno que ya está corriendo (ver
[Actualización y rollback](Upgrade-and-Rollback-ES)).

## Requisitos del host

| Requisito | Detalle |
|---|---|
| SO | Debian 12/13 o Ubuntu 22.04+ (otros con `--skip-packages`, sin probar) |
| Arquitectura | x86_64 (el bundle de GitHub Releases). arm64: compílalo con `deploy/build-bundle.sh --rid linux-arm64` (ver [Desarrollo](Development-ES#bundle-de-release)) |
| Init | systemd como PID 1 |
| Usuario | `root` (sin `sudo`; el script exige root) |
| Disco | ~125 MB por release bajo `--prefix` (se guardan 3 por defecto); el bundle pesa ~50 MB |
| Red | Repos apt (y `apt.postgresql.org`) **solo** si faltan paquetes |

`setup.sh` instala con `apt-get` lo que falte de:
`ca-certificates curl openssl nftables iproute2 conntrack iputils-ping tcpdump traceroute wireguard-tools libicuNN`,
más `postgresql-client-19`, `postgresql-19` cuando la base es local y **todavía no hay
ningún PostgreSQL instalado**, y `nginx` cuando configura el proxy.

### PostgreSQL 19 (repositorio oficial PGDG)

Las distribuciones traen versiones más viejas de PostgreSQL, así que `setup.sh` agrega el
repositorio oficial `apt.postgresql.org` e instala `--pg-version` (por defecto **19**).

- La llave de firma del repositorio **viaja en el bundle**; antes de instalarla se verifica
  su huella (`B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8`).
- Si el host ya tiene una fuente PGDG, se reutiliza; no se duplica.
- El cliente (`pg_dump`) siempre es ≥ al servidor local, para que el backup previo a la
  actualización funcione.
- `--no-pgdg` usa en su lugar los paquetes de la distribución.

**Un PostgreSQL ya instalado nunca se toca.** Instalar `postgresql-19` junto a un cluster 17
crearía un segundo cluster vacío en el puerto 5433. Para pasar un servidor existente a la
19, a mano y después de un backup:

```bash
pg_dump -U netfirewall -h 127.0.0.1 net_firewall | gzip > /root/net_firewall-pre-pg19.sql.gz
systemctl stop netfirewall-web netfirewall-daemon netfirewall-dhcp
apt-get install -y postgresql-19
pg_lsclusters                             # an empty 19/main? pg_dropcluster --stop 19 main
pg_upgradecluster -v 19 17 main           # 17 → 19/main on 5432; 17 stays down on 5433
systemctl start netfirewall-daemon netfirewall-web netfirewall-dhcp
netfirewall-doctor                        # "PostgreSQL 19", migrations up to date
pg_dropcluster 17 main                    # once you're satisfied
```

## Instalación nueva

Descarga el bundle de [GitHub Releases](https://github.com/mchinchilla/NetFirewall/releases)
(verifícalo contra su `.sha256`), cópialo al firewall y, como root:

```bash
tar xzf netfirewall-1.4.0.tar.gz
cd netfirewall-1.4.0
./setup.sh --preflight     # checks host, bundle, disk and DB; changes nothing
./setup.sh                 # installs, then runs netfirewall-doctor
```

Con los valores por defecto, una instalación nueva:

- instala PostgreSQL localmente y crea el rol `netfirewall` y la base `net_firewall` con una
  contraseña aleatoria;
- genera la **master key** AES-256 y escribe el mismo valor en `daemon.env` y `web.env`
  (ver [Seguridad y cuentas](Security-and-Accounts-ES#la-master-key));
- habilita la **aplicación al arranque** (`netfirewall-bootstrap.service`);
- configura nginx con TLS (autofirmado) en `:443` → `127.0.0.1:5000`;
- arranca daemon + web y corre `netfirewall-doctor`.

Al final imprime la master key nueva en un recuadro: **guárdala en un lugar seguro** —
perderla invalida todos los enrolamientos TOTP.

### Primer inicio de sesión

```bash
journalctl -u netfirewall-web | grep -i bootstrap   # one-time link for the first admin
```

Abre el enlace, crea el primer administrador y enrola TOTP. Luego el
[asistente de configuración](Firewall-ES#asistente-de-configuración) te guía por las
interfaces y un conjunto inicial de reglas default-deny.

### Requisito del kernel: forwarding

El firewall es un router, pero **el forwarding IPv4 lo decides tú** — `setup.sh` no lo activa:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-netfirewall-router.conf
sysctl --system
```

### Variantes comunes

```bash
# DHCP server on ens256
./setup.sh --with-dhcp --dhcp-iface ens256

# Remote database (password required the first time)
./setup.sh --db-host 10.0.0.5 --db-password 'S3cr3t0' --db-name net_firewall

# Your own certificate instead of the self-signed one
./setup.sh --tls-cert /etc/letsencrypt/live/fw.example.com/fullchain.pem \
           --tls-key  /etc/letsencrypt/live/fw.example.com/privkey.pem

# Leave nginx alone (you have your own proxy) and don't install packages
./setup.sh --skip-nginx --skip-packages

# Unattended (CI / Ansible): no confirmation prompt
./setup.sh --yes
```

> **¿Tienes tu propio reverse proxy?** Las tablas de datos corren en iframes del mismo
> origen, así que el proxy debe enviar `X-Frame-Options: SAMEORIGIN` (no `DENY`).
> `netfirewall-doctor` avisa cuando no lo hace. La terminal web también necesita los
> encabezados de upgrade a WebSocket.

## Opciones de `setup.sh`

**Guardada** = se escribe en `/etc/netfirewall/setup.conf` cuando difiere del valor por
defecto y la siguiente ejecución la reutiliza. Línea de comandos > `setup.conf` > valor por defecto.

### Modos

| Opción | Descripción |
|---|---|
| *(ninguna)* | Instala, o actualiza la release instalada. |
| `--preflight` | Revisa bundle, host, disco y conexión a la base, y muestra el plan. **No cambia nada.** Sale con código distinto de cero si hay problemas. |
| `--rollback [VERSION]` | Activa la release anterior (o `VERSION`) y reinicia. |
| `--list-releases` | Releases en disco, cuál está activa y cuál es la anterior. |
| `-h`, `--help` | Ayuda breve. |

### Layout

| Opción | Por defecto | Guardada | Descripción |
|---|---|---|---|
| `--prefix DIR` | `/opt/tekium` | ✓ | Raíz de instalación: `DIR/releases/<version>`, la activa en `DIR/current`. |
| `--keep-releases N` | `3` | ✓ | Releases que se conservan tras una actualización (mínimo 2; la activa y la anterior nunca se borran). |

### Base de datos

| Opción | Por defecto | Guardada | Descripción |
|---|---|---|---|
| `--db-host HOST` | `127.0.0.1` | ✓ | `127.0.0.1`/`localhost`/`::1` = **local**: instala PostgreSQL si falta, crea rol + base. Cualquier otro = remota, solo se conecta. |
| `--db-port PORT` | `5432` | ✓ | |
| `--db-name NAME` | `net_firewall` | ✓ | Identificador simple. |
| `--db-user USER` | `netfirewall` | ✓ | Identificador simple. |
| `--pg-version N` | `19` | ✓ | Versión mayor para un servidor local **nuevo** y para el cliente. |
| `--no-pgdg` | — | ✓ | Paquetes PostgreSQL de la distribución en lugar de PGDG. |
| `--db-password PASS` | — | ✗ | Local nueva: se genera si se omite. Remota nueva: **obligatoria**. Actualización: se lee de los archivos env. Sin `;`, comillas, `\` ni espacios. |

Pasar **cualquier** `--db-*` reescribe `ConnectionStrings__DefaultConnection` en los
archivos env (conservando opciones extra como `Pooling`). Sin ellas, en una actualización
mandan los archivos env.

### Servicios

| Opción | Por defecto | Guardada | Descripción |
|---|---|---|---|
| `--with-dhcp` | auto | ✓ | Instala y habilita `netfirewall-dhcp.service` (UDP/67). |
| `--without-dhcp` | auto | ✓ | Detiene y quita la unidad DHCP. |
| `--dhcp-iface IF` | primera NIC | ✓ | Interfaz de respaldo (`DHCP__Interface`); en ejecución mandan las subredes habilitadas en la base. |
| `--with-boot-apply` | auto | ✓ | Instala `netfirewall-bootstrap.service` (empuja el estado de la base al kernel en cada arranque). |
| `--without-boot-apply` | auto | ✓ | La quita. |

**auto** = conservar lo instalado: el DHCP nunca se quita a menos que lo pidas; la
aplicación al arranque se activa en instalaciones nuevas y se deja como está en las
actualizaciones.

### Reverse proxy

| Opción | Por defecto | Descripción |
|---|---|---|
| `--configure-nginx` | auto | Escribe y habilita el sitio de nginx (TLS en `:443`, redirección desde `:80`, WebSocket para la terminal). |
| `--skip-nginx` | | Nunca toca nginx. |
| `--tls-cert FILE` | autofirmado | Certificado para nginx. Implica `--configure-nginx`. |
| `--tls-key FILE` | | Su llave (obligatoria con `--tls-cert`). |

**auto** = solo en una instalación nueva y si el sitio no existe. Si `nginx -t` rechaza la
configuración, se revierte todo. El certificado autofirmado vive en `/etc/netfirewall/tls/`,
cubre el hostname, `localhost` y cada IPv4 global del equipo, y dura 10 años.

### Otras

| Opción | Por defecto | Guardada | Descripción |
|---|---|---|---|
| `--skip-packages` | off | ✓ | Nunca corre `apt-get`; solo informa lo que falta. |
| `--apply-seeds` | off | ✗ | Aplica `deploy/seeds/*.sql` (idempotentes, valores por defecto propios del host). |
| `--skip-backup` | off | ✗ | Actualiza sin el `pg_dump`. |
| `--backup-dir DIR` | `/var/backups/netfirewall` | ✓ | Destino de los dumps (0700, archivos 0600). |
| `--backup-keep N` | `10` | ✓ | Dumps que se conservan. |
| `--skip-doctor` | off | ✗ | No corre `netfirewall-doctor` al final. |
| `--forget-options` | | ✗ | Ignora `setup.conf` en esta ejecución (y lo reescribe). |
| `-y`, `--yes` | | ✗ | Sin pedir confirmación (también implícito cuando stdin no es una terminal). |

`NO_COLOR=1` desactiva colores, spinner y recuadros.

## Qué hace cada paso

| # | Paso | Qué hace |
|---|---|---|
| 1 | Host y bundle | Bundle completo, systemd, arquitectura, SO, disco. Determina el estado (nueva / actualización / legacy), muestra el **plan** y pide confirmación. |
| 2 | Paquetes | `apt-get install` de lo que falte. |
| 3 | Cuentas y directorios | Grupo `netfirewall`, usuario de sistema `netfirewall-web`, directorios bajo `/etc`, `/var/lib`, `/var/log`; `/run/netfirewall` vía tmpfiles.d. |
| 4 | PostgreSQL | Local: arranca el cluster, crea rol + base si faltan. Remota: nada. |
| 5 | Backup de la base | `pg_dump` comprimido (no en instalaciones nuevas). |
| 6 | Release | Copia a `releases/<version>`, escribe `appsettings.Production.json`. |
| 7 | Migraciones de la base | `netfirewall-migrate up` desde la release **nueva**. |
| 8 | Configuración y secretos | Archivos env (crear o completar), master key idéntica en daemon y web. |
| 9 | systemd y archivos del sistema | Unidades, drop-ins de sysctl/modprobe/modules-load, enlaces en `/usr/local/bin`, página man, autocompletado de bash. |
| 10 | Reverse proxy | nginx, cuando corresponde. |
| 11 | Cambio y reinicio | Symlink `current`, reinicio, health checks; rollback automático si falla. |
| 12 | Limpieza | Guarda `setup.conf`, poda releases viejas. |
| 13 | Verificación | `netfirewall-doctor` (las fallas se reportan, no provocan rollback). |

## Layout en disco

```
/opt/tekium/                         ← --prefix
├── current -> releases/1.5.0        ← what the units run
├── .previous                        ← "1.4.0" (target of --rollback)
└── releases/1.4.0/  releases/1.5.0/
        daemon/ web/ dhcp-server/ tui/ doctor/ migrations/ bin/  VERSION  BUILD_INFO

/etc/netfirewall/
├── daemon.env   0600 root:root          DB + master key + peer UIDs
├── web.env      0640 root:netfirewall   DB + master key
├── dhcp.env     0640 root:root          (with --with-dhcp)
├── setup.conf                           saved options (parsed, never executed; no password)
└── tls/                                 self-signed certificate

/etc/systemd/system/netfirewall-{daemon,web[,dhcp][,bootstrap]}.service
/usr/local/bin/netfirewall-{tui,doctor,migrate} -> /opt/tekium/current/...
/var/lib/netfirewall/       state (web, daemon, captures, speed tests)
/var/log/netfirewall/       logs + setup-<date>.log of every run
/var/backups/netfirewall/   pre-upgrade dumps
```

## Archivos env

- **Archivo inexistente** → se genera desde su plantilla.
- **Archivo existente** → **se conserva tal cual**; solo se agregan al final las claves que
  tiene la plantilla y le faltan al archivo. Las ediciones a mano sobreviven a las actualizaciones.
- Con `--db-*` solo se reescribe la línea `ConnectionStrings__DefaultConnection`.

## Lo que `setup.sh` nunca toca

- El **ruleset de nftables en vivo**, las rutas, `ip rule`, WireGuard ni la configuración de
  red (`/etc/network`, netplan, NetworkManager). Solo reinicia los servicios de NetFirewall.
- Una master key o contraseña de base de datos existente.
- Un sitio de nginx existente en una actualización.
- La base de datos fuera de las migraciones forward-only (nunca un `DROP`).
- Archivos de otros productos bajo `--prefix`.

## Desinstalar

```bash
./uninstall.sh            # stop and remove units, releases and links; keep config, state and DB
./uninstall.sh --purge    # also delete /etc/netfirewall, state, logs and users (asks you to type "purge")
```

La base de datos **nunca** se borra automáticamente; el script imprime los comandos.

## Logs

```bash
ls /var/log/netfirewall/setup-*.log        # full log of every run
journalctl -u netfirewall-daemon -u netfirewall-web -e
netfirewall-doctor
cat /opt/tekium/current/BUILD_INFO         # exact version + commit in production
```
