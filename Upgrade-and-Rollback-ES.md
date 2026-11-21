[English](Upgrade-and-Rollback) · **Español**

# Actualización y rollback

## Actualizar

```bash
tar xzf netfirewall-1.5.0.tar.gz && cd netfirewall-1.5.0
./setup.sh --preflight
./setup.sh
```

No hace falta repetir opciones: las que difieren del valor por defecto están en
`/etc/netfirewall/setup.conf` y se reutilizan.

Una actualización corre en este **orden fijo**:

1. **Backup** de la base con `pg_dump` → `/var/backups/netfirewall/net_firewall-before-1.5.0-<date>.sql.gz`.
2. **Preparar** la release en `<prefix>/releases/1.5.0` (la activa sigue corriendo).
3. **Migrar** la base con el runner de la release **nueva**, *antes* de cambiar nada.
   Si falla, se detiene aquí y la release vieja sigue activa.
4. Actualizar archivos env (solo claves nuevas), unidades systemd y drop-ins.
5. **Cambiar** el symlink `current` → `releases/1.5.0` (`mv -T` atómico).
6. **Reiniciar** daemon → web (→ dhcp) y revisar la salud: unidad activa, la Web responde en
   `:5000`, el `/health` del daemon reporta la versión del bundle.
7. Daemon o Web **no sanos → rollback automático** a la release anterior.
8. Guardar opciones, podar releases viejas (se conservan 3), correr `netfirewall-doctor`.

```mermaid
flowchart LR
    A[pg_dump] --> B[preparar release] --> C{migrar<br/>runner nuevo}
    C -- falla --> X[detener · release vieja intacta]
    C -- ok --> D[env + unidades] --> E[cambiar current] --> F[reiniciar daemon → web → dhcp]
    F --> G{¿sano?}
    G -- no --> R[rollback automático]
    G -- sí --> H[podar + doctor]
```

Los binarios nunca corren por delante del esquema: migrar primero es lo que lo garantiza.
Reinstalar la **misma** versión también funciona (útil para cambiar opciones).

Con la aplicación al arranque habilitada, la unidad bootstrap es `PartOf=` del daemon, así
que **reiniciar el daemon vuelve a aplicar el estado de la base** — el mismo estado ya
aplicado, más lo que estuviera pendiente.

## Rollback

```bash
./setup.sh --list-releases          # ● active   ↩ previous
./setup.sh --rollback               # back to the previous one
./setup.sh --rollback 1.4.0         # back to a specific version on disk
```

Cambia el symlink y reinicia los servicios; tarda segundos. Volver a correr `--rollback`
desde ahí regresa a la release que dejaste. Ambos comandos funcionan desde **cualquier**
bundle extraído.

> **La base de datos NO se revierte.** Las migraciones son forward-only. Las migraciones
> aditivas (columnas/tablas nuevas) no molestan a los binarios viejos. Si la versión nueva
> borró o renombró algo, restaura primero el dump previo a la actualización:
>
> ```bash
> systemctl stop netfirewall-web netfirewall-daemon
> gunzip -c /var/backups/netfirewall/net_firewall-before-1.5.0-*.sql.gz \
>   | runuser -u postgres -- psql -d net_firewall
> ./setup.sh --rollback
> ```

## Cuando algo falla

| Falla en… | Resultado |
|---|---|
| Preflight / plan | No cambió nada. |
| `apt-get` | Se detiene; todavía no se tocó nada de la release. |
| `pg_dump` | Se detiene (usa `--skip-backup` solo sabiendo lo que haces). |
| Migraciones | Se detiene **antes** del cambio: la release vieja sigue activa y ni siquiera se reinicia. |
| Daemon o Web no levantan | **Rollback automático**; las migraciones quedan aplicadas; se muestra el final del journal. |
| DHCP no levanta | Aviso, sin rollback (el firewall en sí está arriba). |
| nginx rechaza la configuración | Se revierte el sitio, aviso. |
| Doctor reporta fallas | Aviso; la instalación se considera completa. |

Solo puede correr un `setup.sh` a la vez (lock en `/run/netfirewall-setup.lock`).

## Migrar desde el layout viejo de `install.sh`

Los hosts instalados con el ya eliminado `deploy/install.sh` tienen los binarios en
`<prefix>/{daemon,web,dhcp-server,Migrations,tui}`. Corre `./setup.sh --preflight`: el plan
dice **"Install … over an existing config (legacy layout)"**. Verifica que la base aparezca
como `existing` con el host/usuario correctos, que DHCP diga `yes` si lo usas, y que nginx
diga `leave untouched`. Luego `./setup.sh`:

- los archivos env se conservan (master key y contraseña intactas);
- las unidades systemd se **reemplazan** por las del bundle (compáralas antes si las editaste);
- los directorios legacy **no** se borran — el resumen imprime el `rm -rf` para después;
- se hace backup de la base antes de migrar.

## De dónde salen las releases

**Cada push a `master` publica una versión nueva.** El workflow de release toma el tag
`vX.Y.Z` más alto, calcula el siguiente, corre las pruebas, construye el bundle y crea el
tag más el GitHub Release (tar.gz, `.sha256`, changelog).

| En el mensaje del commit | Resultado |
|---|---|
| *(nada especial)* | patch: `v0.6.0` → `v0.6.1` |
| `[minor]` | minor: `v0.6.1` → `v0.7.0` |
| `[major]` | major: `v0.7.0` → `v1.0.0` |
| `[skip release]` | sin release; el bundle queda como artifact por 14 días |

Un tag `v*` manual publica exactamente esa versión. Si las pruebas fallan, no hay tag ni release.
