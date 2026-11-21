[English](VPN) · **Español**

# VPN (WireGuard)

NetFirewall usa **una interfaz WireGuard por rol**:

| Rol | Interfaz web | Interfaz | Quién se conecta a quién |
|---|---|---|---|
| **Servidor VPN** | VPN → VPN server | `wg0` | laptops, teléfonos y sucursales se conectan al firewall |
| **Conexión saliente** | VPN → Outbound connections | `wgc1`, `wgc2`… | el firewall se conecta a un proveedor de VPN o a una oficina remota |

El daemon levanta cada interfaz habilitada (sin unidades `wg-quick@`), también al arrancar.
Todas las páginas de VPN requieren **Admin** u **Operator**.

## Servidor VPN

Campos: nombre de la interfaz (fijo después de crearla), puerto de escucha, dirección (CIDR),
DNS para los clientes, MTU, `Table=off`, habilitada. El daemon genera el par de llaves en el
primer guardado.

Se requiere step-up TOTP para **Apply** (una interfaz), **Apply all** (nftables → WireGuard →
policy routing), **Stop**, **Regenerate keys**, **Import** de un `/etc/wireguard/*.conf`
existente y **Delete** (que además te pide escribir el nombre de la interfaz).

### Peers

- **Client** — una laptop o un teléfono. Recibe la siguiente dirección libre del túnel; el
  acceso es *split* (toda la LAN), *restricted* (subredes elegidas) o *none*, más un indicador
  aparte de *Internet through the tunnel*. El daemon genera las llaves del cliente; la config y
  el **código QR se muestran una sola vez** y la llave privada nunca se guarda.
- **Site** — otro firewall que se conecta a este. Sus subredes remotas van en AllowedIPs y
  reciben rutas de este lado.

Guardar un peer solo escribe la base de datos — haz clic en **Apply**.

El endpoint público y el DNS que llevan las configs de los clientes se definen en
**Settings → VPN**.

## Conexiones salientes

Pega la config de wg-quick que te dio tu proveedor o el sitio remoto, ponle una etiqueta y se
convierte en una interfaz nueva (`wgc1`, …):

- exactamente un `[Peer]` con un `Endpoint`;
- los hooks `PreUp`/`PostUp`/`PreDown`/`PostDown` y `SaveConfig` se **rechazan** — una config
  pegada nunca ejecuta comandos como root;
- siempre `Table=off`, para que el túnel nunca se robe la ruta por defecto del propio firewall.
  El tráfico se envía por él solo mediante policy routing.

Crear una requiere TOTP y escribe la base de datos; aplícala como cualquier interfaz.

## Enviar equipos de la LAN por un túnel

El panel de **egress** en las páginas de VPN te deja elegir equipos de la LAN (de los leases de
DHCP) o subredes que deben salir por un túnel saliente ("mandar la TV por el proveedor de VPN").
Convierte la selección en una marca de tráfico, reglas mangle, una tabla de enrutamiento con
`default dev wgcN` y un masquerade por origen que sale solo por ese túnel. Luego **Apply**
(Firewall → Apply o el *Apply all* de VPN).

Verifícalo con el oráculo de rutas (Diagnostics) o desde una shell:

```bash
ip route get 8.8.8.8 from 192.168.1.50 mark 0x500   # expect: dev wgc1
```

## Separar un wg0 heredado de doble rol

Las instalaciones más viejas pueden tener un solo `wg0` que a la vez atiende clientes y se
conecta hacia afuera. **Split** lo separa: `wg0` queda como la conexión saliente y el servidor
pasa a `wg1` con la misma llave y el mismo puerto.

- primero muestra un dry run, y te pide escribir el nombre de la interfaz y un código TOTP;
- debes **confirmar en menos de 10 minutos**, o un watchdog revierte todo — un split que te
  dejó sin acceso se deshace solo.

El rol de una interfaz se lee de sus datos (listener y peers entrantes frente a un upstream al
que se conecta), nunca de un indicador de "modo" guardado.

## Alertas de salud

Un monitor del daemon consulta `wg show` cada 30 s. Un handshake de más de 180 s está vencido;
dos ciclos vencidos marcan el peer como caído, dos ciclos frescos lo marcan arriba. Los peers
que nunca hicieron handshake reciben un período de gracia. **Alerta** — punto de estado, banner
en la interfaz y correo opcional — pero nunca hace failover.

El correo está desactivado por defecto. Se configura en la configuración del daemon bajo
`Notifications:Smtp` (`Enabled`, `Host`, `Port` 587, `UseTls`, `From`, `To`, `SubjectPrefix`);
pon `Username` y `Password` en `/etc/netfirewall/daemon.env`, por ejemplo
`Notifications__Smtp__Password=…`.

## Solución de problemas

**Diagnostics → VPN doctor** verifica la config, la interfaz, los handshakes, la ruta, el policy
routing, el firewall en vivo y el kernel, y tiene una **sonda del plano de datos** y una
herramienta para **comparar con la config emitida** — ver
[Diagnóstico](Diagnostics-ES#doctor-de-vpn).

```bash
wg show
ip -br link show type wireguard
```
