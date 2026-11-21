[English](Development) · **Español**

# Desarrollo

## Requisitos previos

- SDK de .NET 11
- El binario **standalone** de [`tailwindcss`](https://github.com/tailwindlabs/tailwindcss/releases)
  en el `PATH` (la compilación de la Web compila `Styles/site.css` con él — nunca npm)
- PostgreSQL (14+, se recomienda 19) para la base de desarrollo y las pruebas que usan base de datos

## Comandos de todos los días

```bash
dotnet build                                          # also compiles Tailwind
dotnet test                                           # ~1900 tests; the DB ones need a local PostgreSQL
dotnet test --filter "FullyQualifiedName~SomeTest"
dotnet run --project NetFirewall.Migrations -- status # applied / pending / drifted
dotnet run --project NetFirewall.Migrations -- up     # migrate the dev database
dotnet run --project NetFirewall.Migrations -- reset  # DROP SCHEMA public CASCADE + up — DEV ONLY
dotnet run --project NetFirewall.AppHost              # Aspire: Web + ApiService + DHCP server
tailwindcss -i NetFirewall.Web/Styles/site.css -o NetFirewall.Web/wwwroot/css/site.css --watch
```

El connection string del runner de migraciones: `--connection "Host=…"` > `NETFIREWALL_CONN` >
`ConnectionStrings:DefaultConnection` en `NetFirewall.Web/appsettings.json`.

Bajo Aspire solo levantan la Web, ApiService y el servidor DHCP; el daemon necesita Linux y root
para casi todo lo que hace. Con `Daemon:UseForTotp=false` la Web guarda ella misma la llave de
TOTP, así que el inicio de sesión funciona sin daemon.

## Reglas del proyecto

No son negociables — el texto completo está en
[CLAUDE.md](https://github.com/mchinchilla/NetFirewall/blob/master/CLAUDE.md):

1. **Nada de npm / herramientas de Node.** HTMX y Alpine.js están vendorizados en
   `wwwroot/lib/`; Tailwind es el binario standalone.
2. **Async/await en todas partes** — sin `.Result`, `.Wait()` ni cadenas `.then()` en JS.
3. **Un archivo CSS, un archivo JS**: `Styles/site.css` y `wwwroot/js/site.js`. Sin bloques
   `<style>`, sin CSS con scope.
4. **Validar cada entrada en ambos lados** (HTML5 + Alpine en el cliente, `ModelState` y guardas
   de servicio en el servidor).
5. **Contratos tipados**: lo que el backend devuelve a la UI es `ServiceResponse<T>`
   (`Success`, `Message`, `Data`, `Timestamp`).
6. **Siempre mostrar feedback al usuario** — toast, alerta, error en línea o status pill, tanto
   en éxito como en falla (`HX-Trigger: showToast`).
7. **Descomponer en partials** (`_PartialName.cshtml`); `_Layout` solo compone.
8. **Cada proceso es un servicio registrado en DI** detrás de una interfaz — sin managers
   estáticos, sin `Process.Start` fuera de un runner inyectado.
9. **Todo el estilo pasa por tokens del tema** (`--surface-*`, `--accent*`, `--feedback-*`): sin
   literales hex ni clases crudas de la paleta de Tailwind en las vistas.
10. **Nada de SQL ni IO en los controllers** — los controllers componen, los servicios hacen.

Varias se hacen cumplir con pruebas: `CheckboxPostContractTests`, `RawJsonInAttributeTests`,
`NoInterpolatedProcessArgsTest` (los procesos solo se lanzan con vectores de argumentos),
`ServiceRegistrationTests`.

## Migraciones

Los archivos viven en `NetFirewall.Services/sql/migrations/`, con nombre
`NNNNN_description.sql` (prefijo de 5 dígitos, aplicados en orden, cada uno en su propia transacción).

- **Forward-only.** Para revertir, escribe una migración nueva.
- **Nunca edites una migración ya aplicada**: el runner verifica el SHA-256 y se niega a continuar.
- Entrega la migración junto con el código que la necesita — `setup.sh` migra antes de cambiar
  los binarios.

## Pruebas y benchmarks

- `NetFirewall.Tests` — xUnit + Moq. Las pruebas contra un PostgreSQL real usan
  `[Collection("Postgres")]` y `PostgresFixture`, y leen el connection string del
  `appsettings.json` del proyecto de pruebas.
- `NetFirewall.Benchmarks` — BenchmarkDotNet: pipeline DHCP completo, un solo paquete, flush de
  leases. Córrelos con `DOTNET_gcServer=0` y `-c Release`; en .NET 11 usa `--inProcess`.
  `Allocated: -` en la ruta crítica es la barrera contra regresiones. Lee
  `docs/PerformanceAnalysis.md` antes de tocar la ruta de paquetes del DHCP.

## Bundle de release

```bash
deploy/build-bundle.sh                     # version = git describe
deploy/build-bundle.sh --version 1.5.0-rc1
deploy/build-bundle.sh --rid linux-arm64   # ARM build (file name gets -linux-arm64)
deploy/build-bundle.sh --output /tmp/dist  # default dist/
```

Publica daemon, web, dhcp-server, migrations, tui y doctor **self-contained**, y crea hard links
entre los archivos de runtime idénticos de los seis componentes (~125 MB por release en disco en
lugar de ~600 MB; ~50 MB el tar.gz). No viaja ningún secreto: las plantillas env llevan
placeholders `__REPLACE__` y la compilación falla si se cuela una master key real.

Nunca escribas *a través de* un archivo en el directorio de una release instalada — los hard
links cambiarían todos los componentes. Borra el archivo y crea uno nuevo.

### Versiones

| Estado del repositorio | Versión |
|---|---|
| En el tag `v1.4.0` | `1.4.0` |
| 3 commits después, `dotnet build` normal | `1.4.1-dev.3` (siguiente patch previsto) |
| Con cambios sin commit | `…-dirty` |
| Sin tag | `0.0.0-dev` |

La misma cadena aparece en el nombre del tar.gz, `VERSION`, `releases/<version>`, el
`InformationalVersion` de los assemblies (tarjeta System info, `/health` del daemon) y `BUILD_INFO`.

## CI

- `ci.yml` — compilación + pruebas en cada push y PR, más `bash -n` sobre los scripts de deploy.
- `release.yml` — cada push a `master` publica la siguiente versión (ver
  [Actualización y rollback](Upgrade-and-Rollback-ES#de-dónde-salen-las-releases)). Toda la
  suite debe pasar.

## Tablas de datos

Las páginas de listas usan [NetOpenGrid](https://github.com/mchinchilla/NetOpenGrid) en un
iframe del mismo origen (`_Grid.cshtml` → `/netgrid/{id}?embed=1`), así el htmx/Alpine de la
tabla queda separado del de la página anfitriona. Las definiciones de tablas están en
`Grids/<Area>/<Feature>Grid.cs`; las celdas crudas pasan solo por `Grids/GridCell.cs` (codifica
el HTML); las acciones de fila son botones `[data-nf-action]` que se reproducen en la página
anfitriona, así el antiforgery, el step-up TOTP y los toasts siguen funcionando. Los roles por
tabla usan `GridAccessPolicy` (el `[Authorize]` de MVC no cubre `/netgrid/*`).

## Agregar una herramienta de diagnóstico o una verificación de doctor

Sigue las reglas de seguridad de [Diagnóstico](Diagnostics-ES): solo vectores de argumentos,
validar en la Web **y** en el daemon, ejecutar a través de `IDiagnosticRunner`, fallar con
suavidad (Skip, nunca lanzar excepciones), limpiar en un `finally` y barrer al arrancar. Una
verificación de doctor implementa `IDoctorCheck<TContext>` y lee el estado a través del contexto
memoizado del doctor.
