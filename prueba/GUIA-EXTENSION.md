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

## 5. Pantalla (de adentro hacia afuera)

`domain/solicitud.ts`: `estado: 'CONFIRMADA' | 'MEJOR_ESFUERZO' | 'CANCELADA';`

`domain/puertos.ts`, dentro de `SolicitudesRepositorio`:

```ts
abstract cancelar(vuelo: string, id: string): Observable<Solicitud>;
```

`infrastructure/solicitudes-http.ts`:

```ts
cancelar(vuelo: string, id: string): Observable<Solicitud> {
  return this.http
    .post<Solicitud>(`${this.ruta(vuelo)}/${encodeURIComponent(id)}/cancelacion`, null, { timeout: TIEMPO_LIMITE_MS })
    .pipe(catchError((error: unknown) => throwError(() => aFallo(error))));
}
```

`application/seguimiento-vuelo.ts` (importe además `firstValueFrom` de `rxjs`):

```ts
readonly cancelando = signal<string | null>(null);
readonly aviso = signal('');

/** Cancela y refresca. Repetirlo es seguro. */
async cancelar(vuelo: string, id: string): Promise<void> {
  if (this.cancelando()) {
    return;
  }

  this.cancelando.set(id);
  try {
    await firstValueFrom(this.solicitudes.cancelar(vuelo, id));
    this.aviso.set(`Solicitud ${id} cancelada.`);
    this.actualizar();
  } catch (error) {
    const fallo = error instanceof FalloSolicitudes ? error : null;
    if (fallo?.tipo === 'sinSesion') {
      this.turno.vencer();
      return;
    }
    this.aviso.set(
      !fallo || fallo.tipo === 'incierto' ? `No sabemos si ${id} se canceló. Puede reintentar.` : fallo.message,
    );
  } finally {
    this.cancelando.set(null);
  }
}
```

`presentation/lista-solicitudes.ts`:

```ts
protected readonly cancelando = this.seguimiento.cancelando;
protected readonly aviso = this.seguimiento.aviso;

protected async cancelar(id: string, mensaje: HTMLElement): Promise<void> {
  if (confirm(`¿Cancelar la solicitud ${id}?`)) {
    await this.seguimiento.cancelar(this.vuelo(), id);
    mensaje.focus(); // el botón desaparece: el foco no puede perderse
  }
}
```

`presentation/lista-solicitudes.html`:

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
      [attr.aria-disabled]="cancelando() === s.id" (click)="cancelar(s.id, mensaje)">Cancelar</button>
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
