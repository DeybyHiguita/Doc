# Parte 3 paso a paso: incidente, riesgos y extensión

Tiempo: unos 8 minutos. Todo en la terminal PowerShell, desde la raíz `asistencia`.

**Para copiar un documento:** abra esta guía con vista previa (`Ctrl+Shift+V`) y use el botón de copiar del bloque; pega el documento completo.

## Paso 1. Prueba de la actualización de la lista

Respalda lo que `INCIDENTE.md` afirma sobre el cliente: nunca dos consultas a la vez, espera creciente ante fallos y la lista no se borra.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/app/lista-solicitudes.spec.ts"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/app/lista-solicitudes.spec.ts`

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { vi } from 'vitest';
import { ListaSolicitudes } from './lista-solicitudes';

const URL = '/api/v1/vuelos/AN8120/solicitudes-asistencia';
const SOLICITUD = {
  id: 'SA-1', codigoVuelo: 'AN8120', estado: 'CONFIRMADA', registradaEn: '2026-11-28T10:00:00-05:00',
  pasajero: { nombreCompleto: 'Liam', documentoEnmascarado: 'PA •••••7731' },
  codigoServicio: 'BLND', acompanante: false, observaciones: '',
};

describe('Actualización de la lista (evita repetir el incidente)', () => {
  let http: HttpTestingController;
  let fixture: ComponentFixture<ListaSolicitudes>;
  const avanzar = (ms: number) => vi.advanceTimersByTimeAsync(ms);

  beforeEach(() => {
    vi.useFakeTimers();
    vi.spyOn(Math, 'random').mockReturnValue(0.5); // sin variación: esperas exactas
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
    http = TestBed.inject(HttpTestingController);
    fixture = TestBed.createComponent(ListaSolicitudes);
    fixture.componentRef.setInput('vuelo', 'AN8120');
    fixture.detectChanges();
  });

  afterEach(() => {
    fixture.destroy();
    vi.useRealTimers();
    vi.restoreAllMocks();
  });

  it('no consulta mientras hay una consulta en curso y espera 5 s después de terminar', async () => {
    const primera = http.expectOne(URL);
    await avanzar(60_000);
    http.expectNone(URL);

    primera.flush({ elementos: [] });
    await avanzar(4_999);
    http.expectNone(URL);
    await avanzar(1);
    expect(http.match(URL).length).toBe(1);
  });

  it('ante fallos espera cada vez más (hasta 30 s) y conserva la última lista', async () => {
    http.expectOne(URL).flush({ elementos: [SOLICITUD] });
    await avanzar(5_000);

    for (const espera of [10_000, 20_000, 30_000, 30_000]) {
      http.expectOne(URL).error(new ProgressEvent('error'));
      await avanzar(espera - 1);
      http.expectNone(URL);
      await avanzar(1);
    }

    fixture.detectChanges();
    const pantalla = fixture.nativeElement as HTMLElement;
    expect(pantalla.textContent).toContain('SA-1');
    expect(pantalla.textContent).toContain('Sin conexión');
    expect(http.match(URL).length).toBe(1);
  });
});
```


```powershell
npm --prefix web test
```

Deben pasar **37** pruebas.

```powershell
git add .
git commit -m "test(web): actualizacion de la lista sin solapar y con espera creciente"
```

## Paso 2. Análisis del incidente

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "INCIDENTE.md"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `INCIDENTE.md`

```markdown
# Incidente del 3 de noviembre — tablero piloto, vuelo AN8120

Los números de línea son los de los registros de la sección 4.1.

## 1. Resumen

- **Síntomas:** entre 05:40 y 06:05 las tabletas mostraron «No se pudo cargar» y quedaron solicitudes duplicadas.
- **Causa de la caída:** cada consulta devolvía 1,8–1,9 MB y, cuando la API se hizo lenta, las tabletas reintentaron de inmediato. La carga se alimentó a sí misma hasta saturar CPU y memoria.
- **Causa de los duplicados:** el `POST` no reconocía un reenvío; la tableta se rendía a los 3 s y decía que no se había guardado, cuando el servidor sí guardaba.
- **Capa:** causa raíz en la API (consulta pesada y registro no idempotente), amplificada y disparada por el cliente (reintento inmediato, límite de 3 s y mensaje erróneo). La base de datos no fue la causa.

## 2. Línea de tiempo

| Hora | Líneas | Hecho |
|---|---|---|
| 05:38–05:39 | 01–03 | Normal: consulta en 124 ms, 2 en curso, CPU 21 %. |
| 05:40:00 | 04–05 | 14 tabletas abiertas (el día anterior, 4). |
| 05:40:10 | 06 | Ya hay degradación: 1 310 ms, 12 en curso, CPU 74 %. |
| 05:40:15 | 07–10 | Las tabletas agotan 3 s y reintentan en 3 ms. |
| 05:40:18 | 11–12 | 3 460 ms, 27 en curso, CPU 97 %, pausa de memoria de 420 ms. |
| 05:40:24–05:41:02 | 13–16 | «No se pudo cargar»; 21,4 peticiones/s; el *gateway* responde 504. |
| 05:42:30 | 17 | Un vuelo con 3 solicitudes tarda 2 950 ms. |
| 05:44 | 18–23 | Un mismo registro queda dos veces (SA-21007 y SA-21008). |
| 05:46 | 24–25 | CPU 99 %, reinicio por falta de memoria. |
| 05:52 | 26–27 | Sigue el reintento inmediato. |
| 05:58–06:05 | 28–30 | Coordinación pide cerrar el tablero en 10 tabletas (28). Después: 4 peticiones/s, CPU 31 %, consulta en 131 ms. |

## 3. Cifras calculadas desde los registros

- Peso por solicitud: **≈ 4,6 KB** (1 801 204 ÷ 388, línea 01; 1 918 006 ÷ 412, línea 30).
- Carga esperada por las tabletas: 14 ÷ 5 s = **2,8 consultas/s**. Medida: 21,4/s (línea 15) y 23,1/s (línea 24), **unas 8 veces más** (incluye todo el tráfico de la API).
- Salida: 21,4 × 1,86 MB ≈ **40 MB/s**, coherente con los 38 MB/s medidos (línea 15): se infiere que casi todo el tráfico de salida eran esas respuestas.
- Con la misma base de datos (36–40 ms), la consulta pasa de 124–176 ms con 2–5 en curso (01, 04) a 3 460 ms con 27 (línea 11).

## 4. Hipótesis

### Descartadas

| # | Hipótesis | Evidencia en contra |
|---|---|---|
| H1 | Base de datos lenta o sin índice | `db_ms` 36–40 estable (01, 04, 06, 11, 30); usa el índice y tarda 36 ms (14); CPU de base 9 % (15). |
| H2 | Conexiones de base agotadas | 7 de 50 (15). |
| H3 | El wifi de la sala como causa | La lentitud se mide en el servidor (11: 3 460 ms; 20: 3 776 ms) y afecta a otro vuelo (17); se recupera tras la orden de cerrar tabletas (28–30). Los registros no informan cambios de red, aunque tampoco hay telemetría de red. |
| H4 | Un problema de los datos de AN8120 | AN4512, con 3 solicitudes y 4 ms de base, tarda 2 950 ms (17). Con 412 solicitudes y 2 en curso, AN8120 responde en 131 ms (30). |
| H5 | El *gateway* como origen | El 504 aparece a los 8 s porque la API no responde (16); la API ya estaba lenta antes (06, 11). |
| H6 | El volumen de solicitudes por sí solo | Con 396–412 solicitudes y pocas peticiones en curso responde en 131–176 ms (04, 30). |

### No descartadas (faltan datos)

- **Fuga de memoria:** el consumo sube de 1,6 a 2 GB (12, 25). Los registros no distinguen una fuga de la presión por muchas respuestas grandes a la vez; haría falta un perfil de memoria.
- **Cortes de wifi puntuales** además de la saturación: no hay registros de red de las tabletas.
- La línea 24 informa `reinicios_pod=1` a las 05:46:00, antes del reinicio de la línea 25 (05:46:40): otro reinicio o relojes distintos.

## 5. Causa raíz

### A. «No se pudo cargar»

1. **Condición:** vuelo chárter con unas 400 solicitudes y 14 tabletas (05).
2. Cada consulta cuesta mucho: 1,8–1,9 MB (01, 04). Con 14 tabletas la latencia ya sube antes del primer reintento registrado (06).
3. La latencia supera los 3 s del cliente (07, 09; el servidor llega a 3,46 s en la línea 11).
4. El cliente reintenta de inmediato hasta completar 4 intentos, es decir, 3 reintentos (07–10, 13, 26–27). El servidor sigue trabajando en respuestas que ya nadie espera (inferencia: toda respuesta de más de 3 s fue abandonada).
5. CPU 97–99 %, pausas y reinicio por memoria, 504 y todos los vuelos afectados (11, 12, 16, 17, 24, 25).
6. Tras pedirse el cierre del tablero en 10 tabletas, se recupera (28–30).

**Causa raíz:** una consulta desproporcionadamente pesada combinada con reintento inmediato sin límite de carga.

Es una inferencia: con menos tabletas la misma consulta pesada funcionaba (29–30, CPU 31 %), y el reintento agravó la saturación. Los registros no permiten saber si 14 tabletas sin reintento habrían bastado para provocar la caída.

### B. Solicitudes duplicadas

Línea 18: la tableta envía (05:44:02). Línea 19: agota 3 s y muestra «No se pudo guardar». Línea 20: el servidor **sí guardó** (201 a los 3,8 s, SA-21007). Línea 21: el agente vuelve a guardar. Líneas 22–23: se crea SA-21008.

**Causa raíz:** el `POST` no es idempotente (API). **Disparadores:** límite del cliente menor que la latencia y un mensaje que afirma lo que no sabe.

## 6. Hallazgo de privacidad

La telemetría de las tabletas registra los últimos dígitos del documento y el código de servicio, que revela una condición de salud (líneas 18 y 21). Va contra la sección 6.

## 7. Cómo lo previene mi corte

| Causa | Prevención | Dónde | Verificación |
|---|---|---|---|
| Consulta pesada | Solo los campos del contrato: ≈ 326 bytes por solicitud (134 KB las 412; 20 KB con Brotli) | `Contratos.cs`, `Program.cs` | `RendimientoTests`: 412 elementos y p95 ≤ 300 ms |
| Reintento que amplifica | Una consulta a la vez, 5 s después de terminar; ante fallos espera 10, 20 y 30 s con variación; nada con la pestaña oculta | `lista-solicitudes.ts` | `lista-solicitudes.spec.ts` |
| Trabajo ya abandonado | La consulta se cancela si el cliente desiste (`CancellationToken`) | `ConsultarSolicitudes.cs` | Solo revisión de código |
| Registro duplicado | Índice único; un reenvío idéntico devuelve el mismo `id` | `Configuraciones.cs`, `RegistrarSolicitud.cs` | Pruebas de reenvío y de 10 envíos simultáneos |
| Límite de 3 s | 10 s en el cliente, muy por encima del p95 | `solicitudes-api.ts` | Solo revisión de código |
| Mensaje erróneo y doble envío | «No sabemos si se guardó… puede reintentar sin duplicarla»; no hay dos envíos a la vez | `formulario-solicitud.ts` | Prueba «si la red falla…» |
| Pantalla vacía al fallar | Se conserva la última lista y se avisa | `lista-solicitudes.ts` | `lista-solicitudes.spec.ts` |
| Datos en registros | El servidor no registra datos del pasajero | `SolicitudesEndpoints.cs`, `ManejadorExcepciones.cs` | `PrivacidadTests` |

**No cubierto:** no hay límite de peticiones en el servidor, métricas ni alertas (ver `RIESGOS.md`).
```


```powershell
git add INCIDENTE.md
git commit -m "docs: analisis del incidente del tablero piloto"
```

## Paso 3. Riesgos

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "RIESGOS.md"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `RIESGOS.md`

```markdown
# Riesgos técnicos del corte

**Probabilidad** e **impacto:** A (alto), M (medio), B (bajo). «Pendiente» = aún no hecho.

| # | Riesgo | P | I | Mitigación | Verificación |
|---|---|---|---|---|---|
| R-01 | Más tabletas o un vuelo mayor saturan la consulta (sin paginación: el peso crece con las filas) | B | A | Respuesta ligera y comprimida, consulta cada 5 s sin solapar. Pendiente: ETag o paginación | `RendimientoTests` (p95 ≤ 300 ms). Pendiente: alerta si el p95 supera 300 ms |
| R-02 | Un cliente defectuoso o externo inunda la API: no hay límite de peticiones | M | A | Pendiente: limitador por usuario y de concurrencia en el `GET` (sin rechazar registros) | Prueba de carga con más de 14 clientes; revisar que el registro siga respondiendo |
| R-03 | Registro lento si el disco es lento: SQLite tiene un escritor (medido p95 750 ms con 14 registros sin pausa y disco lento) | B | M | Turno de escritura; el ritmo real es mucho menor. Pendiente: servidor de base de datos | Medición de registro en el equipo de producción (p95 ≤ 400 ms) |
| R-04 | Con varias instancias, cada una con su archivo, se duplican registros y el turno no sirve | M | A | Desplegar una sola instancia; antes de escalar, base de datos compartida con el mismo índice único | Lista de despliegue; prueba de envíos simultáneos contra dos instancias |
| R-05 | Pérdida de solicitudes: un solo archivo, sin respaldo | B | A | Volumen persistente y respaldos. No se bajó la durabilidad de SQLite | Restaurar un respaldo y comparar conteos |
| R-06 | Datos personales en claro en la base | M | A | Permisos del archivo y cifrado de disco. Pendiente: cifrar documento y observaciones | Revisión del despliegue |
| R-07 | Llevar a producción la autenticación simulada (tokens fijos, sin vencimiento) | M | A | Los tokens solo están en la configuración de desarrollo; reemplazar el `AuthenticationHandler` por un proveedor real | Arrancar en `Production`: toda petición responde 401 (manual) |
| R-08 | Tableta compartida sin cerrar el turno: el siguiente ve la lista y lo digitado | M | A | «Cerrar turno» borra sesión y borradores. Un borrador de más de 30 min se descarta solo al volver a leerlo (recarga o cambio de vuelo); lo que está en pantalla no vence. Pendiente: cierre y borrado por inactividad | Prueba de cambio de turno en la tableta |
| R-09 | El navegador restaura la sesión (y el borrador) al reabrirse | B | M | `sessionStorage`, borrado al guardar o cerrar turno; configurar las tabletas sin restaurar sesión | Cerrar y reabrir el navegador en una tableta |
| R-10 | Sin wifi cerca de las 48 h, la solicitud llega tarde y queda en mejor esfuerzo | M | A | Conservar lo digitado, reintento seguro y avisar al agente; definir canal alterno | Cortar la red cerca del límite y revisar el estado |
| R-11 | Un dato mal escrito no se puede corregir: si es nombre, acompañante u observaciones, el reenvío responde 409; si es tipo o número de documento o servicio, se crea otra solicitud y la errónea permanece | M | M | Cancelación (ver `GUIA-EXTENSION.md`) | Prueba de cancelar y volver a registrar |
| R-12 | La máscara muestra 4 de 6 dígitos en una cédula de extranjería corta y revela la longitud | A | B | Cumple el enunciado; validar con protección de datos | Prueba de enmascarado |
| R-13 | Las reglas de las dos capas se separan | M | B | Archivo de casos compartido | Fallan `ValidacionCompartidaTests` o `validacion.spec.ts` |
| R-14 | Accesibilidad no comprobada en navegadores reales (contraste, lector de pantalla, Chrome, Edge, Firefox) | M | M | Revisión manual. Pendiente: Playwright con axe | Lista manual a 1280×800 y axe en el navegador |
| R-15 | Sin métricas ni alertas: la falla se detecta cuando un agente avisa | A | M | Registros sin datos personales. Pendiente: p95, errores, memoria y reinicios con alertas | Simular lentitud y comprobar la alerta |
| R-16 | En producción sin HTTPS el token y los datos viajan en claro | B | A | Terminar TLS en el despliegue y redirigir a HTTPS | Revisar que HTTP no responda |
```


```powershell
git add RIESGOS.md
git commit -m "docs: riesgos tecnicos del corte"
```

## Paso 4. Guía de extensión

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "GUIA-EXTENSION.md"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `GUIA-EXTENSION.md`

````markdown
# Guía de extensión: cancelar una solicitud

Para quien llega al proyecto. Tiempo estimado: 1 hora. Siga el orden (de adentro hacia afuera) y haga un commit en cada paso, con sus pruebas.

## 0. Reglas que no se pueden romper

| Regla | Cómo aplica a cancelar |
|---|---|
| El agente opera solo vuelos de su aerolínea; el coordinador consulta y no modifica | Coordinador u otra aerolínea: 403 |
| Un vuelo cerrado no admite cambios (supuesto) | 422 `VUELO_CERRADO` |
| Nada se borra | La solicitud queda en estado `CANCELADA`, con quién y cuándo |
| Reintentar es seguro | Cancelar lo ya cancelado responde 200 igual |
| Una cancelada no impide registrar de nuevo | Sacarla del índice único y de la búsqueda de reenvíos |
| Datos personales | En la URL solo van vuelo e `id`; nada de pasajeros en registros ni mensajes; respuesta enmascarada |

**Contrato nuevo:** `POST /api/v1/vuelos/{codigoVuelo}/solicitudes-asistencia/{id}/cancelacion`, sin cuerpo.
Respuestas: `200` con la solicitud (`estado: "CANCELADA"`) · 401 · 403 · 404 `VUELO_NO_EXISTE` o `SOLICITUD_NO_EXISTE` · 422.
(No es `DELETE` porque no se elimina nada.)

## 1. Dominio

En `Catalogos.cs`, agregue `Cancelada` a `EstadoSolicitud`. En `SolicitudAsistencia.cs`:

```csharp
public DateTimeOffset? CanceladaEn { get; private set; }
public string? CanceladaPor { get; private set; }

/// <summary>Cancelar dos veces no cambia nada: el reintento es seguro.</summary>
public void Cancelar(string usuario, DateTimeOffset ahora)
{
    if (Estado == EstadoSolicitud.Cancelada)
    {
        return;
    }

    Estado = EstadoSolicitud.Cancelada;
    CanceladaEn = ahora;
    CanceladaPor = usuario;
}
```

## 2. Aplicación

**Cuidado:** en `Contratos.cs` el estado se calcula con un `? :`, que mostraría una cancelada como `MEJOR_ESFUERZO`. Cámbielo:

```csharp
solicitud.Estado switch
{
    EstadoSolicitud.Confirmada => "CONFIRMADA",
    EstadoSolicitud.MejorEsfuerzo => "MEJOR_ESFUERZO",
    EstadoSolicitud.Cancelada => "CANCELADA",
    _ => throw new ArgumentOutOfRangeException(nameof(solicitud))
},
```

En `Resultado.cs`: agregue `SolicitudNoExiste` a `TipoFallo` y, en `Fallo`:

```csharp
public static readonly Fallo SolicitudNoExiste =
    new(TipoFallo.SolicitudNoExiste, "La solicitud no existe en este vuelo.", []);
```

En `ISolicitudRepositorio.cs`:

```csharp
Task<SolicitudAsistencia?> BuscarPorIdAsync(int vueloId, int id, CancellationToken cancelacion);

Task GuardarCambiosAsync(CancellationToken cancelacion);
```

Archivo nuevo `Solicitudes/CancelarSolicitud.cs`:

```csharp
using System.Globalization;
using Asistencia.Application.Comun;
using Asistencia.Application.Puertos;
using Asistencia.Domain.Solicitudes;

namespace Asistencia.Application.Solicitudes;

public sealed class CancelarSolicitud(
    IVueloRepositorio vuelos,
    ISolicitudRepositorio solicitudes,
    TimeProvider reloj)
{
    public async Task<Resultado<SolicitudSalida>> EjecutarAsync(
        Usuario usuario,
        string codigoVuelo,
        string id,
        CancellationToken cancelacion)
    {
        if (!usuario.PuedeRegistrar)
        {
            return Fallo.SinPermiso;
        }

        var vuelo = await vuelos.BuscarPorCodigoAsync(codigoVuelo, cancelacion);
        if (vuelo is null)
        {
            return Fallo.VueloNoExiste;
        }

        if (!usuario.PuedeOperar(vuelo.Aerolinea))
        {
            return Fallo.SinPermiso;
        }

        var solicitud = id.StartsWith("SA-", StringComparison.Ordinal)
            && int.TryParse(id.AsSpan(3), NumberStyles.None, CultureInfo.InvariantCulture, out var numero)
                ? await solicitudes.BuscarPorIdAsync(vuelo.Id, numero, cancelacion)
                : null;
        if (solicitud is null)
        {
            return Fallo.SolicitudNoExiste;
        }

        if (solicitud.Estado != EstadoSolicitud.Cancelada)
        {
            if (vuelo.EstaCerrado)
            {
                return Fallo.VueloCerrado;
            }

            solicitud.Cancelar(usuario.Nombre, reloj.GetUtcNow());
            await solicitudes.GuardarCambiosAsync(cancelacion);
        }

        return SolicitudSalida.Desde(solicitud, vuelo.Codigo);
    }
}
```

## 3. Persistencia

En `SolicitudRepositorio.cs`, agregue a la condición de `BuscarAsync` (si no, volver a registrar devolvería la cancelada):

```csharp
&& s.Estado != EstadoSolicitud.Cancelada
```

y los dos métodos nuevos:

```csharp
// Con seguimiento: la solicitud se va a modificar.
public Task<SolicitudAsistencia?> BuscarPorIdAsync(int vueloId, int id, CancellationToken cancelacion) =>
    db.Solicitudes.SingleOrDefaultAsync(s => s.Id == id && s.VueloId == vueloId, cancelacion);

public async Task GuardarCambiosAsync(CancellationToken cancelacion)
{
    await turno.Semaforo.WaitAsync(cancelacion);
    try
    {
        await db.SaveChangesAsync(cancelacion);
    }
    finally
    {
        turno.Semaforo.Release();
    }
}
```

En `Configuraciones.cs`, agregue la columna y el filtro del índice:

```csharp
solicitud.Property(s => s.CanceladaPor).HasMaxLength(150);

solicitud
    .HasIndex(s => new { s.VueloId, s.TipoDocumento, s.NumeroDocumento, s.Servicio })
    .IsUnique()
    .HasFilter("Estado <> 'Cancelada'");
```

Genere la migración y **léala**: debe crear dos columnas y recrear el índice con el filtro. Sin ella la API no arranca (hay cambios del modelo sin migrar) y fallan las pruebas de la API.

```powershell
dotnet ef migrations add Cancelacion --project src/Asistencia.Infrastructure --startup-project src/Asistencia.Api --output-dir Persistencia/Migraciones
```

## 4. API

En `Program.cs`: `builder.Services.AddScoped<CancelarSolicitud>();`

En `RespuestasError.Desde`, agregue al `switch` (si falta, responde 500):

```csharp
TipoFallo.SolicitudNoExiste => (StatusCodes.Status404NotFound, "SOLICITUD_NO_EXISTE"),
```

En `SolicitudesEndpoints.cs`:

```csharp
grupo.MapPost("/{id}/cancelacion", CancelarAsync).RequireAuthorization(Politicas.Registrar);

private static async Task<IResult> CancelarAsync(
    string codigoVuelo,
    string id,
    ClaimsPrincipal principal,
    CancelarSolicitud casoDeUso,
    ILoggerFactory registros,
    CancellationToken cancelacion)
{
    var resultado = await casoDeUso.EjecutarAsync(principal.AUsuario(), codigoVuelo, id, cancelacion);
    if (resultado.Fallo is { } fallo)
    {
        return RespuestasError.Desde(fallo);
    }

    // Se registra el id ya verificado, nunca datos del pasajero.
    registros.CreateLogger("Solicitudes").LogInformation(
        "Solicitud {Id} cancelada por {Usuario}", resultado.Valor!.Id, principal.Identity?.Name);

    return Results.Json(resultado.Valor);
}
```

## 5. Pantalla

`modelo.ts`: `estado: 'CONFIRMADA' | 'MEJOR_ESFUERZO' | 'CANCELADA';`

`solicitudes-api.ts`:

```ts
cancelar(vuelo: string, id: string) {
  return this.http.post<Solicitud>(`${this.ruta(vuelo)}/${encodeURIComponent(id)}/cancelacion`, null, {
    timeout: TIEMPO_LIMITE_MS,
  });
}
```

`lista-solicitudes.ts` (importe además `firstValueFrom` de `rxjs`):

```ts
protected readonly cancelando = signal<string | null>(null);
protected readonly aviso = signal('');

protected async cancelar(solicitud: Solicitud, mensaje: HTMLElement): Promise<void> {
  if (this.cancelando() || !confirm(`¿Cancelar la solicitud ${solicitud.id}?`)) {
    return;
  }

  this.cancelando.set(solicitud.id);
  try {
    await firstValueFrom(this.api.cancelar(this.vuelo(), solicitud.id));
    this.aviso.set(`Solicitud ${solicitud.id} cancelada.`);
    this.actualizar();
  } catch (error) {
    const respuesta = error instanceof HttpErrorResponse ? error : null;
    if (respuesta?.status === 401) {
      this.sesion.vencer();
      return;
    }
    this.aviso.set(
      !respuesta || respuesta.status === 0 || respuesta.status >= 500
        ? `No sabemos si ${solicitud.id} se canceló. Puede reintentar.`
        : (respuesta.error as ErrorApi).mensaje,
    );
  } finally {
    this.cancelando.set(null);
  }
  mensaje.focus(); // el botón desaparece: el foco no puede perderse
}
```

`lista-solicitudes.html`:

1. Antes de la tabla: `<p #mensaje role="status" tabindex="-1">{{ aviso() }}</p>`
2. **Cuidado:** la columna Estado usa un `? :`. Cámbiela:

```html
<span class="estado" [class.estado-tarde]="s.estado !== 'CONFIRMADA'">
  @switch (s.estado) {
    @case ('CONFIRMADA') { Confirmada }
    @case ('MEJOR_ESFUERZO') { Mejor esfuerzo }
    @case ('CANCELADA') { Cancelada }
  }
</span>
```

3. Columna nueva `<th scope="col">Acciones</th>` y su celda:

```html
<td>
  @if (s.estado !== 'CANCELADA') {
    <button type="button" class="secundario" [attr.aria-label]="'Cancelar solicitud ' + s.id"
      [attr.aria-disabled]="cancelando() === s.id" (click)="cancelar(s, mensaje)">Cancelar</button>
  }
</td>
```

## 6. Pruebas mínimas

| Dónde | Caso |
|---|---|
| Dominio | Cancelar dos veces conserva la primera fecha y usuario |
| API | 401; coordinador y otra aerolínea 403; `id` inexistente o de otro vuelo 404; vuelo salido 422 |
| API | Cancelar dos veces: 200; después se puede registrar de nuevo (nuevo `id`); la lista muestra `CANCELADA` |
| Privacidad | Los registros no contienen datos del pasajero al cancelar |
| Cliente | El botón tiene nombre accesible; error de red muestra el mensaje; axe sin fallos |

## 7. Antes de entregar

- [ ] `npm test` pasa completo.
- [ ] `README.md`: endpoint, estado y código nuevos.
- [ ] `DECISIONES.md`: la extensión del contrato y el supuesto del vuelo cerrado.
- [ ] Ningún registro, URL ni mensaje de error contiene datos del pasajero.
````


```powershell
git add GUIA-EXTENSION.md
git commit -m "docs: guia para agregar la cancelacion"
```

## Paso 5. Decisiones

Copie de nuevo el `DECISIONES.md` que le entregué (ahora incluye D-22). Complete:

- **Inicio**, **Fin de la Parte 1** y **Fin** (primera línea).
- En D-15, el p95 de su equipo: `dotnet test -c Release --filter Categoria=Rendimiento --logger "console;verbosity=detailed"`.

```powershell
git add DECISIONES.md
git commit -m "docs: registro de decisiones final"
```

## Paso 6. Verificar desde un clon limpio (como lo hará quien evalúa)

<!-- manual -->
```powershell
cd ..
git clone asistencia verificacion
cd verificacion
dotnet tool restore
npm --prefix web ci
npm test
```

Deben pasar **63** pruebas del servidor y **37** del cliente. Si `npm ci` falla con `edgesOut`, use `npx -y npm@11 ci` dentro de `web`.

<!-- manual -->
```powershell
cd ..
Remove-Item -Recurse -Force verificacion
cd asistencia
git status
git ls-files | Select-String "\.db$|node_modules"
Get-ChildItem README.md, DECISIONES.md, INCIDENTE.md, RIESGOS.md, GUIA-EXTENSION.md
git tag entrega
git log --oneline
```

- `git status` debe decir que no hay cambios.
- El comando `Select-String` no debe mostrar nada (ni bases de datos ni `node_modules`).
- Deben aparecer los **5 archivos obligatorios**.
