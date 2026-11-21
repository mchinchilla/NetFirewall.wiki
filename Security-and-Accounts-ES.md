[English](Security-and-Accounts) · **Español**

# Seguridad y cuentas

## Roles

| Rol | Puede |
|---|---|
| **Viewer** | Panel, Monitoring, leases de DHCP en vivo, alertas (lectura), búsqueda, su propia cuenta y apariencia |
| **Operator** | Viewer + Firewall (incluido Apply), rutas estáticas, objetos y servicios, VPN, DHCP, Wake-on-LAN, diagnósticos de solo lectura, descartar alertas |
| **Admin** | Operator + Settings, asistente de configuración, terminal web, diagnósticos invasivos (inspector de flujos, captura, prueba de velocidad) |

Los roles deciden **qué** puedes hacer. Además, el **step-up TOTP** decide **cuándo**: cada
acción que toca el kernel (Apply, cambios de interfaces/rutas, operaciones con llaves de VPN) y
la mayoría de los borrados piden un código TOTP fresco. Un step-up dura 15 minutos; después se
te vuelve a pedir.

## Inicio de sesión

- Contraseña (Argon2), luego un **código TOTP o un código de recuperación**. Toda cuenta debe
  enrolar TOTP; un usuario sin él es enviado al enrolamiento (código QR + 10 códigos de
  recuperación).
- **Bloqueo**: 5 fallas (contraseña o TOTP) bloquean la cuenta por 15 minutos.
- Las sesiones se extienden por 8 horas (expiración deslizante).
- **Account → Security**: códigos de recuperación restantes, regenerarlos (los anteriores dejan
  de funcionar de inmediato), sesiones activas con opción de revocar.
- **Account → Profile**: nombre, teléfono, zona horaria, idioma.

Cada inicio de sesión, falla, step-up y acción sensible se escribe en el log de auditoría de
autenticación.

## El primer admin

Cuando no existe ningún usuario, la Web escribe en el log un enlace de bootstrap de un solo uso:

```bash
journalctl -u netfirewall-web | grep -i bootstrap
```

Crea el primer admin y pasa directo al enrolamiento TOTP. Una vez usado, la página devuelve 404.

## La master key

`NETFIREWALL_MASTER_KEY` es la llave AES-256-GCM que cifra en reposo el secreto TOTP de cada
usuario.

> **El daemon y la Web deben tener exactamente la misma llave, byte por byte.** Si difieren,
> todo código válido se rechaza con "Invalid TOTP code" — sin ningún otro error.

| Archivo | Modo | Lo usa |
|---|---|---|
| `/etc/netfirewall/daemon.env` | `0600 root:root` | el daemon: criptografía para la Web, la puerta TOTP del terminal web |
| `/etc/netfirewall/web.env` | `0640 root:netfirewall` | la Web, solo cuando `Daemon:UseForTotp=false` |

- Con `Daemon:UseForTotp=true` (el valor por defecto en producción) la Web le pide al daemon
  cifrar/descifrar por el socket, así que un proceso Web comprometido no puede copiar la llave.
  Si el daemon está caído, el enrolamiento y la verificación TOTP fallan de forma visible.
- `setup.sh` resuelve la llave **una vez** y la escribe en ambos archivos; una actualización
  **nunca** la rota. Si los dos archivos tienen llaves distintas, setup se detiene y te deja
  elegir.
- **Respáldala** fuera del host. Perderla significa que todos los usuarios vuelven a enrolar TOTP.
- **Rotarla** = llave nueva en ambos archivos, reiniciar ambos servicios, todos vuelven a
  enrolar. No existe un re-cifrado en el lugar.
- Nunca la incluyas en una plantilla o imagen de VM — todos los clones la compartirían.

Verificar un host en vivo (compara hashes, no el secreto):

```bash
grep '^NETFIREWALL_MASTER_KEY=' /etc/netfirewall/daemon.env | sha256sum
grep '^NETFIREWALL_MASTER_KEY=' /etc/netfirewall/web.env    | sha256sum
tr '\0' '\n' < /proc/$(pgrep -x netfirewall-daemon)/environ | grep -c NETFIREWALL_MASTER_KEY  # → 1
```

`netfirewall-doctor` hace la misma comparación.

## Sin acceso: la TUI de consola

`netfirewall-tui`, ejecutada como root en la consola (o por SSH), habla directamente con el
socket del daemon. Su pantalla **Recovery** no necesita una sesión web — solo un peer root — y
puede:

- restablecer la contraseña de un usuario,
- desactivar el TOTP de un usuario (lo vuelve a enrolar en el siguiente inicio de sesión),
- quitar un bloqueo.

La TUI también inicia sesión normalmente (usuario + contraseña + TOTP en una sola pantalla) para
editar las interfaces de red cuando una dirección equivocada te dejó sin acceso a la interfaz web.

## Terminal web

**System → Terminal** (solo Admin) abre una shell root en el navegador. Cada apertura pide un
**código TOTP fresco** (el step-up de 15 minutos no cuenta), el daemon entrega un ticket de un
solo uso para el WebSocket y se rechazan los upgrades de otro origen. Detrás de tu propio proxy,
reenvía los encabezados `Upgrade` del WebSocket.

## Ajustes

**System → Settings** (Admin; cada guardado necesita TOTP): valores por defecto de apariencia,
nombre del firewall, valores por defecto de DHCP, retención de monitoreo y auditoría, endpoint
público y DNS de clientes de VPN, diagnósticos, TTL de FQDN de los objetos de red.

**Apariencia** (cualquier usuario, el selector de tema en el encabezado): claro / oscuro /
sistema, preset de acento, barra lateral y densidad — se guarda en una cookie por navegador.

## Hardening de un vistazo

- La Web **no tiene capabilities de Linux**; solo el daemon toca el kernel, y verifica el UID de
  quien llama en su socket (ver [Arquitectura](Architecture-ES#el-socket-del-daemon)).
- Sandboxing de systemd en cada unidad; el daemon está limitado a
  `CAP_NET_ADMIN CAP_NET_RAW CAP_DAC_OVERRIDE CAP_CHOWN`.
- Las herramientas de diagnóstico lanzan procesos solo con vectores de argumentos, y validan la
  entrada en la Web y de nuevo en el daemon.
- No hay secretos en el bundle de release; las plantillas env llevan placeholders.
- La interfaz no carga nada desde Internet.

## Pendientes conocidos

- Todavía no hay una página de gestión de usuarios (crear usuarios, cambiar roles) ni un
  formulario para cambiar la contraseña en la interfaz web; las contraseñas se pueden
  restablecer desde la TUI.
