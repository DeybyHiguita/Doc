# Parte 1 paso a paso: API y persistencia

.NET 10 · arquitectura hexagonal · SQLite. Para Windows, copiando y pegando en la terminal **PowerShell** de VS Code.

**Probado antes de entregarse:** estos mismos comandos y archivos se ejecutaron en limpio con el SDK 10.0.404 (en Linux): compila sin advertencias y pasan las **63 pruebas**. En Windows no se ha ejecutado.

## Cómo usar esta guía

- Siga los pasos en orden. Cada uno termina con una **comprobación** y un **commit** (la historia de commits se evalúa).
- Cuando un paso diga *crear archivos*, ejecute el bloque `New-Item` **una sola vez** (crea los archivos vacíos y los abre en VS Code), pegue en cada uno su contenido y guarde con `Ctrl+S` (o `Ctrl+K S` para guardar todos).
- Todos los comandos se ejecutan en la carpeta `asistencia` (la raíz del repositorio).

| Paso | Qué hace | Tiempo |
|---|---|---|
| 0 | Revisar herramientas | 2 min |
| 1 | Repositorio y solución | 4 min |
| 2 | Dominio + pruebas | 5 min |
| 3 | Aplicación + casos de validación | 5 min |
| 4 | Persistencia | 4 min |
| 5 | API | 4 min |
| 6 | Migración y primera ejecución | 3 min |
| 7 | Pruebas de API y privacidad | 3 min |
| 8 | Medición de rendimiento | 2 min |
| 9 | README, decisiones y cierre | 3 min |

---

## Paso 0. Revisar herramientas

```powershell
dotnet --version
git --version
code --version
```

- `dotnet --version` debe empezar por `10.0.`. Si no, cierre y abra la terminal después de instalar.
- **Visual Studio 2022 no compila .NET 10** (haría falta Visual Studio 2026): trabaje con VS Code y estos comandos.

---

## Paso 1. Repositorio y solución

**Qué hace:** crea un repositorio Git propio para la entrega, la solución con 4 proyectos (hexagonal) más el de pruebas, sus referencias y paquetes con versión fija.

Abra en VS Code la carpeta donde quiera el proyecto y ejecute, bloque por bloque:

```powershell
mkdir asistencia
cd asistencia
git init -b main
dotnet new globaljson --sdk-version 10.0.100 --roll-forward latestFeature
dotnet new gitignore
Add-Content .gitignore "`n# Base de datos local`n*.db`n*.db-shm`n*.db-wal"
```

```powershell
dotnet new sln -n Asistencia
dotnet new classlib -n Asistencia.Domain -o src/Asistencia.Domain -f net10.0
dotnet new classlib -n Asistencia.Application -o src/Asistencia.Application -f net10.0
dotnet new classlib -n Asistencia.Infrastructure -o src/Asistencia.Infrastructure -f net10.0
dotnet new web -n Asistencia.Api -o src/Asistencia.Api -f net10.0
dotnet new xunit -n Asistencia.Tests -o tests/Asistencia.Tests -f net10.0
dotnet sln add src/Asistencia.Domain src/Asistencia.Application src/Asistencia.Infrastructure src/Asistencia.Api tests/Asistencia.Tests
```

```powershell
dotnet add src/Asistencia.Application reference src/Asistencia.Domain
dotnet add src/Asistencia.Infrastructure reference src/Asistencia.Application
dotnet add src/Asistencia.Api reference src/Asistencia.Application src/Asistencia.Infrastructure
dotnet add tests/Asistencia.Tests reference src/Asistencia.Api
Remove-Item src/Asistencia.Domain/Class1.cs, src/Asistencia.Application/Class1.cs, src/Asistencia.Infrastructure/Class1.cs, tests/Asistencia.Tests/UnitTest1.cs
```

```powershell
dotnet add src/Asistencia.Infrastructure package Microsoft.EntityFrameworkCore.Sqlite --version 10.0.15
dotnet add src/Asistencia.Api package Microsoft.EntityFrameworkCore.Design --version 10.0.15
dotnet add tests/Asistencia.Tests package Microsoft.AspNetCore.Mvc.Testing --version 10.0.15
dotnet add tests/Asistencia.Tests package Microsoft.Extensions.TimeProvider.Testing --version 10.11.1
dotnet new tool-manifest
dotnet tool install dotnet-ef --version 10.0.15
dotnet build
```

**Comprobación:** `Build succeeded` con 0 errores.

Cree `DECISIONES.md` y pegue el contenido del `DECISIONES.md` que le entregué (escriba su hora de inicio). Luego:

```powershell
code DECISIONES.md
```

```powershell
git add .
git commit -m "chore: estructura inicial de la solucion hexagonal"
```

> **Para la sustentación:** las referencias entre proyectos hacen cumplir la hexagonal: el dominio no referencia a nadie, así que no puede conocer la base de datos ni HTTP.

---

## Paso 2. Dominio (reglas de negocio)

**Qué hace:** las entidades `Vuelo` y `SolicitudAsistencia`, la regla de 48 horas, la validación del pasajero y el enmascarado del documento. No depende de ningún paquete.

**Por qué así:**
- La regla de 48 h está en **un solo método** (`PlazoNotificacion`): se mide contra la salida programada (STD); con 48 h exactas es `CONFIRMADA`. Cambiar a la ETD sería una línea.
- `[0-9]` y `\z` en las expresiones: `\d` acepta dígitos de otros alfabetos y `$` deja pasar un salto de línea final.
- Los nombres se normalizan (apóstrofo de tableta y tildes compuestas); las observaciones **no** se tocan.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "src/Asistencia.Domain/Comun/HoraColombia.cs", "src/Asistencia.Domain/Vuelos/Vuelo.cs", "src/Asistencia.Domain/Solicitudes/Catalogos.cs", "src/Asistencia.Domain/Solicitudes/PlazoNotificacion.cs", "src/Asistencia.Domain/Solicitudes/ReglasPasajero.cs", "src/Asistencia.Domain/Solicitudes/SolicitudAsistencia.cs", "tests/Asistencia.Tests/Dominio/PlazoNotificacionTests.cs", "tests/Asistencia.Tests/Dominio/ReglasPasajeroTests.cs"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `src/Asistencia.Domain/Comun/HoraColombia.cs`

```csharp
namespace Asistencia.Domain.Comun;

/// <summary>El aeropuerto opera en hora de Colombia (UTC-5, sin horario de verano).</summary>
public static class HoraColombia
{
    public static readonly TimeSpan Desfase = TimeSpan.FromHours(-5);

    public static DateTimeOffset Convertir(DateTimeOffset instante) => instante.ToOffset(Desfase);
}
```

#### Archivo: `src/Asistencia.Domain/Vuelos/Vuelo.cs`

```csharp
namespace Asistencia.Domain.Vuelos;

public enum EstadoVuelo
{
    Programado,
    Demorado,
    Salio
}

public sealed class Vuelo
{
    private Vuelo()
    {
    }

    public Vuelo(
        string codigo,
        string aerolinea,
        string destino,
        DateTimeOffset salidaProgramada,
        DateTimeOffset? salidaEstimada,
        EstadoVuelo estado)
    {
        Codigo = codigo;
        Aerolinea = aerolinea;
        Destino = destino;
        SalidaProgramada = salidaProgramada;
        SalidaEstimada = salidaEstimada;
        Estado = estado;
    }

    public int Id { get; private set; }
    public string Codigo { get; private set; } = string.Empty;
    public string Aerolinea { get; private set; } = string.Empty;
    public string Destino { get; private set; } = string.Empty;

    /// <summary>STD: hora programada de salida.</summary>
    public DateTimeOffset SalidaProgramada { get; private set; }

    /// <summary>ETD: hora estimada, solo cuando el vuelo está demorado.</summary>
    public DateTimeOffset? SalidaEstimada { get; private set; }

    public EstadoVuelo Estado { get; private set; }

    /// <summary>Un vuelo que ya salió no admite solicitudes.</summary>
    public bool EstaCerrado => Estado == EstadoVuelo.Salio;

    public void MarcarSalida() => Estado = EstadoVuelo.Salio;
}
```

#### Archivo: `src/Asistencia.Domain/Solicitudes/Catalogos.cs`

```csharp
namespace Asistencia.Domain.Solicitudes;

public enum TipoDocumento
{
    CC, // Cédula de ciudadanía
    CE, // Cédula de extranjería
    PA  // Pasaporte
}

/// <summary>Códigos de servicio IATA.</summary>
public enum CodigoServicio
{
    WCHR, // No puede caminar distancias largas
    WCHS, // No puede usar escaleras
    WCHC, // Inmovilidad total
    BLND, // Persona ciega o con baja visión
    DEAF, // Persona sorda o con baja audición
    DPNA  // Discapacidad intelectual o del desarrollo
}

public enum EstadoSolicitud
{
    Confirmada,   // Notificada dentro del plazo: el operador garantiza el servicio
    MejorEsfuerzo // Notificada fuera del plazo: se registra igual
}
```

#### Archivo: `src/Asistencia.Domain/Solicitudes/PlazoNotificacion.cs`

```csharp
namespace Asistencia.Domain.Solicitudes;

/// <summary>Regla de las 48 horas. Una notificación tardía nunca se rechaza.</summary>
public static class PlazoNotificacion
{
    public static readonly TimeSpan Anticipacion = TimeSpan.FromHours(48);

    /// <summary>
    /// Se mide contra la salida PROGRAMADA (STD): es el horario publicado y no cambia con una demora.
    /// Exactamente 48 horas está dentro del plazo ("al menos 48 horas").
    /// </summary>
    public static EstadoSolicitud Evaluar(DateTimeOffset salidaProgramada, DateTimeOffset notificadaEn) =>
        salidaProgramada - notificadaEn >= Anticipacion
            ? EstadoSolicitud.Confirmada
            : EstadoSolicitud.MejorEsfuerzo;
}
```

#### Archivo: `src/Asistencia.Domain/Solicitudes/ReglasPasajero.cs`

```csharp
using System.Text;
using System.Text.RegularExpressions;

namespace Asistencia.Domain.Solicitudes;

/// <summary>Reglas de los datos del pasajero. El formulario debe aplicar estas mismas.</summary>
public static partial class ReglasPasajero
{
    public const int NombreMaximo = 60;
    public const int ObservacionesMaximo = 200;

    // [0-9] y no \d (que admite dígitos de otros alfabetos); \z y no $ (que admite un salto de línea final).
    [GeneratedRegex(@"\A[\p{L}\p{M} '\-]+\z")]
    private static partial Regex PatronNombre();

    [GeneratedRegex(@"\A[0-9]{6,10}\z")]
    private static partial Regex PatronCedula();

    [GeneratedRegex(@"\A[0-9]{6,7}\z")]
    private static partial Regex PatronExtranjeria();

    [GeneratedRegex(@"\A[A-Z0-9]{6,9}\z")]
    private static partial Regex PatronPasaporte();

    /// <summary>
    /// Quita espacios de los extremos, cambia el apóstrofo tipográfico de las tabletas (’) por el recto
    /// y compone las tildes (forma NFC).
    /// </summary>
    public static string NormalizarNombre(string? valor)
    {
        var texto = (valor ?? string.Empty).Trim().Replace('’', '\'');
        if (texto.Length > NombreMaximo * 4)
        {
            return string.Empty; // Ni se normaliza: con texto hostil muy largo es costosísimo.
        }

        try
        {
            return texto.Normalize(NormalizationForm.FormC);
        }
        catch (ArgumentException)
        {
            return string.Empty; // Texto Unicode inválido: lo rechaza la validación.
        }
    }

    public static bool EsNombreValido(string normalizado) =>
        normalizado.Length is >= 1 and <= NombreMaximo
        && PatronNombre().IsMatch(normalizado)
        && normalizado.Any(char.IsLetter);

    public static bool EsDocumentoValido(TipoDocumento tipo, string numero) => tipo switch
    {
        TipoDocumento.CC => PatronCedula().IsMatch(numero),
        TipoDocumento.CE => PatronExtranjeria().IsMatch(numero),
        TipoDocumento.PA => PatronPasaporte().IsMatch(numero),
        _ => false
    };

    public static string ReglaDocumento(TipoDocumento tipo) => tipo switch
    {
        TipoDocumento.CC => "La cédula de ciudadanía tiene de 6 a 10 dígitos, sin puntos.",
        TipoDocumento.CE => "La cédula de extranjería tiene de 6 a 7 dígitos.",
        _ => "El pasaporte tiene de 6 a 9 letras mayúsculas o dígitos."
    };

    /// <summary>Deja visibles solo los 4 últimos caracteres: "CC ••••••4821".</summary>
    public static string EnmascararDocumento(TipoDocumento tipo, string numero)
    {
        var ocultos = Math.Max(0, numero.Length - 4);
        return $"{tipo} {new string('•', ocultos)}{numero[ocultos..]}";
    }
}
```

#### Archivo: `src/Asistencia.Domain/Solicitudes/SolicitudAsistencia.cs`

```csharp
using Asistencia.Domain.Vuelos;

namespace Asistencia.Domain.Solicitudes;

/// <summary>Datos de una solicitud ya validados y normalizados.</summary>
public sealed record DatosSolicitud(
    string Nombres,
    string Apellidos,
    TipoDocumento TipoDocumento,
    string NumeroDocumento,
    CodigoServicio Servicio,
    bool Acompanante,
    string Observaciones)
{
    // Un record imprime todas sus propiedades: así los datos personales no terminan en un registro.
    public override string ToString() => nameof(DatosSolicitud);
}

public sealed class SolicitudAsistencia
{
    private SolicitudAsistencia()
    {
    }

    public int Id { get; private set; }
    public int VueloId { get; private set; }
    public string Nombres { get; private set; } = string.Empty;
    public string Apellidos { get; private set; } = string.Empty;
    public TipoDocumento TipoDocumento { get; private set; }
    public string NumeroDocumento { get; private set; } = string.Empty;
    public CodigoServicio Servicio { get; private set; }
    public bool Acompanante { get; private set; }
    public string Observaciones { get; private set; } = string.Empty;
    public EstadoSolicitud Estado { get; private set; }
    public DateTimeOffset RegistradaEn { get; private set; }

    public string Codigo => $"SA-{Id}";

    public static SolicitudAsistencia Registrar(Vuelo vuelo, DatosSolicitud datos, DateTimeOffset ahora)
    {
        if (vuelo.EstaCerrado)
        {
            throw new InvalidOperationException("El vuelo ya salió.");
        }

        return new SolicitudAsistencia
        {
            VueloId = vuelo.Id,
            Nombres = datos.Nombres,
            Apellidos = datos.Apellidos,
            TipoDocumento = datos.TipoDocumento,
            NumeroDocumento = datos.NumeroDocumento,
            Servicio = datos.Servicio,
            Acompanante = datos.Acompanante,
            Observaciones = datos.Observaciones,
            Estado = PlazoNotificacion.Evaluar(vuelo.SalidaProgramada, ahora),
            RegistradaEn = ahora
        };
    }

    /// <summary>Indica si un reenvío trae exactamente lo mismo que ya está registrado.</summary>
    public bool TieneLosMismosDatos(DatosSolicitud datos) => datos == new DatosSolicitud(
        Nombres, Apellidos, TipoDocumento, NumeroDocumento, Servicio, Acompanante, Observaciones);
}
```

#### Archivo: `tests/Asistencia.Tests/Dominio/PlazoNotificacionTests.cs`

```csharp
using Asistencia.Domain.Solicitudes;

namespace Asistencia.Tests.Dominio;

public sealed class PlazoNotificacionTests
{
    private static readonly DateTimeOffset Salida = new(2026, 12, 10, 12, 0, 0, TimeSpan.FromHours(-5));

    [Theory]
    [InlineData(60 * 3600, EstadoSolicitud.Confirmada)]
    [InlineData(48 * 3600, EstadoSolicitud.Confirmada)]        // exactamente 48 h
    [InlineData(48 * 3600 - 1, EstadoSolicitud.MejorEsfuerzo)] // un segundo tarde
    [InlineData(20 * 3600, EstadoSolicitud.MejorEsfuerzo)]
    [InlineData(-3600, EstadoSolicitud.MejorEsfuerzo)]         // la hora programada ya pasó
    public void El_estado_depende_de_la_anticipacion(int segundosDeAnticipacion, EstadoSolicitud esperado)
    {
        var estado = PlazoNotificacion.Evaluar(Salida, Salida.AddSeconds(-segundosDeAnticipacion));

        Assert.Equal(esperado, estado);
    }

    [Fact]
    public void Compara_instantes_aunque_las_zonas_horarias_sean_distintas()
    {
        var ahoraEnUtc = Salida.AddHours(-48).ToUniversalTime();

        Assert.Equal(EstadoSolicitud.Confirmada, PlazoNotificacion.Evaluar(Salida, ahoraEnUtc));
    }
}
```

#### Archivo: `tests/Asistencia.Tests/Dominio/ReglasPasajeroTests.cs`

```csharp
using Asistencia.Domain.Solicitudes;

namespace Asistencia.Tests.Dominio;

public sealed class ReglasPasajeroTests
{
    [Theory]
    [InlineData(TipoDocumento.CC, "1036654821", "CC ••••••4821")]
    [InlineData(TipoDocumento.CE, "482193", "CE ••2193")]
    [InlineData(TipoDocumento.PA, "XK4827731", "PA •••••7731")]
    public void El_documento_solo_muestra_los_4_ultimos_caracteres(TipoDocumento tipo, string numero, string esperado)
    {
        Assert.Equal(esperado, ReglasPasajero.EnmascararDocumento(tipo, numero));
    }

    [Theory]
    [InlineData("  O’Connor ", "O'Connor")]  // apóstrofo tipográfico y espacios
    [InlineData("José", "José")] // tilde descompuesta
    public void Los_nombres_se_normalizan(string escrito, string guardado)
    {
        var normalizado = ReglasPasajero.NormalizarNombre(escrito);

        Assert.Equal(guardado, normalizado);
        Assert.True(ReglasPasajero.EsNombreValido(normalizado));
    }

    [Fact]
    public void Los_datos_de_una_solicitud_no_se_imprimen()
    {
        var datos = new DatosSolicitud(
            "Liam", "O'Connor", TipoDocumento.PA, "XK4827731", CodigoServicio.BLND, false, "Nota");

        Assert.DoesNotContain("XK4827731", datos.ToString());
    }
}
```


**Comprobación:**

```powershell
dotnet test
```

Deben pasar **12** pruebas.

```powershell
git add .
git commit -m "feat(dominio): vuelos, reglas del pasajero y plazo de 48 horas"
```

---

## Paso 3. Aplicación (casos de uso y puertos)

**Qué hace:** los dos casos de uso (registrar y consultar), la validación con un error por campo, el resultado sin excepciones y los **puertos** (interfaces) que la base de datos implementará.

**Por qué así:**
- Los permisos y el orden de las comprobaciones viven aquí, no en HTTP: la futura mensajería de aerolíneas heredará las mismas reglas.
- Orden del registro: rol → vuelo existe → aerolínea → datos → **reenvío** → vuelo cerrado → guardar. Así, reenviar algo ya registrado sigue respondiendo bien aunque el vuelo haya salido.
- `contratos/casos-validacion.json` tiene 28 casos de validación; el cliente de la Parte 2 usará **el mismo archivo** para validar igual.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "src/Asistencia.Application/Comun/Usuario.cs", "src/Asistencia.Application/Comun/Resultado.cs", "src/Asistencia.Application/Puertos/IVueloRepositorio.cs", "src/Asistencia.Application/Puertos/ISolicitudRepositorio.cs", "src/Asistencia.Application/Solicitudes/Contratos.cs", "src/Asistencia.Application/Solicitudes/ValidadorSolicitud.cs", "src/Asistencia.Application/Solicitudes/RegistrarSolicitud.cs", "src/Asistencia.Application/Solicitudes/ConsultarSolicitudes.cs", "contratos/casos-validacion.json", "tests/Asistencia.Tests/Aplicacion/ValidacionCompartidaTests.cs"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `src/Asistencia.Application/Comun/Usuario.cs`

```csharp
namespace Asistencia.Application.Comun;

public enum Rol
{
    AgenteAerolinea,
    Coordinador
}

/// <summary>Quién hace la operación. La aplicación no sabe de HTTP ni de tokens.</summary>
public sealed record Usuario(string Nombre, Rol Rol, string? Aerolinea)
{
    /// <summary>El coordinador consulta, pero no registra.</summary>
    public bool PuedeRegistrar => Rol == Rol.AgenteAerolinea;

    /// <summary>El agente solo opera vuelos de su aerolínea; el coordinador consulta todos.</summary>
    public bool PuedeOperar(string aerolinea) =>
        Rol == Rol.Coordinador || string.Equals(Aerolinea, aerolinea, StringComparison.Ordinal);
}
```

#### Archivo: `src/Asistencia.Application/Comun/Resultado.cs`

```csharp
namespace Asistencia.Application.Comun;

public enum TipoFallo
{
    Validacion,
    SinPermiso,
    VueloNoExiste,
    VueloCerrado,
    SolicitudDuplicada
}

public sealed record ErrorCampo(string Campo, string Mensaje);

/// <summary>Fallo de negocio. El adaptador HTTP decide el código de estado.</summary>
public sealed record Fallo(TipoFallo Tipo, string Mensaje, IReadOnlyList<ErrorCampo> Campos)
{
    public static readonly Fallo SinPermiso =
        new(TipoFallo.SinPermiso, "No tienes permiso para esta operación.", []);

    public static readonly Fallo VueloNoExiste =
        new(TipoFallo.VueloNoExiste, "El vuelo no existe.", []);

    public static readonly Fallo VueloCerrado =
        new(TipoFallo.VueloCerrado, "El vuelo ya salió y no admite solicitudes.", []);

    public static readonly Fallo SolicitudDuplicada = new(
        TipoFallo.SolicitudDuplicada,
        "Ya hay una solicitud de este servicio para este pasajero en el vuelo, con datos distintos.",
        []);

    public static Fallo Validacion(IReadOnlyList<ErrorCampo> campos) =>
        new(TipoFallo.Validacion, "Revisa los campos marcados.", campos);
}

/// <summary>Un valor o un fallo: los errores de negocio no se manejan con excepciones.</summary>
public sealed class Resultado<T>
    where T : class
{
    private Resultado(T? valor, Fallo? fallo)
    {
        Valor = valor;
        Fallo = fallo;
    }

    public T? Valor { get; }
    public Fallo? Fallo { get; }

    public static implicit operator Resultado<T>(T valor) => new(valor, null);

    public static implicit operator Resultado<T>(Fallo fallo) => new(null, fallo);
}
```

#### Archivo: `src/Asistencia.Application/Puertos/IVueloRepositorio.cs`

```csharp
using Asistencia.Domain.Vuelos;

namespace Asistencia.Application.Puertos;

/// <summary>Puerto de salida: de dónde vienen los vuelos.</summary>
public interface IVueloRepositorio
{
    Task<Vuelo?> BuscarPorCodigoAsync(string codigo, CancellationToken cancelacion);
}
```

#### Archivo: `src/Asistencia.Application/Puertos/ISolicitudRepositorio.cs`

```csharp
using Asistencia.Domain.Solicitudes;

namespace Asistencia.Application.Puertos;

/// <summary>Puerto de salida: dónde se guardan las solicitudes.</summary>
public interface ISolicitudRepositorio
{
    Task<SolicitudAsistencia?> BuscarAsync(
        int vueloId,
        TipoDocumento tipoDocumento,
        string numeroDocumento,
        CodigoServicio servicio,
        CancellationToken cancelacion);

    /// <summary>
    /// Devuelve false si ya existe una solicitud con la misma clave (vuelo, documento y servicio),
    /// también cuando otra petición la guardó al mismo tiempo.
    /// </summary>
    Task<bool> IntentarAgregarAsync(SolicitudAsistencia solicitud, CancellationToken cancelacion);

    Task<IReadOnlyList<SolicitudAsistencia>> ListarPorVueloAsync(int vueloId, CancellationToken cancelacion);
}
```

#### Archivo: `src/Asistencia.Application/Solicitudes/Contratos.cs`

```csharp
using Asistencia.Domain.Comun;
using Asistencia.Domain.Solicitudes;

namespace Asistencia.Application.Solicitudes;

// Entrada: todo es opcional para poder responder con un error por cada campo que falte.
public sealed record PasajeroEntrada(string? Nombres, string? Apellidos, string? TipoDocumento, string? NumeroDocumento)
{
    public override string ToString() => nameof(PasajeroEntrada);
}

public sealed record SolicitudEntrada(
    PasajeroEntrada? Pasajero,
    string? CodigoServicio,
    bool? Acompanante,
    string? Observaciones)
{
    public override string ToString() => nameof(SolicitudEntrada);
}

// Salida: la forma exacta del contrato. El documento completo nunca sale.
public sealed record PasajeroSalida(string NombreCompleto, string DocumentoEnmascarado)
{
    public override string ToString() => nameof(PasajeroSalida);
}

public sealed record SolicitudSalida(
    string Id,
    string CodigoVuelo,
    string Estado,
    DateTimeOffset RegistradaEn,
    PasajeroSalida Pasajero,
    string CodigoServicio,
    bool Acompanante,
    string Observaciones)
{
    public override string ToString() => Id;

    public static SolicitudSalida Desde(SolicitudAsistencia solicitud, string codigoVuelo) => new(
        solicitud.Codigo,
        codigoVuelo,
        solicitud.Estado == EstadoSolicitud.Confirmada ? "CONFIRMADA" : "MEJOR_ESFUERZO",
        HoraColombia.Convertir(solicitud.RegistradaEn),
        new PasajeroSalida(
            $"{solicitud.Nombres} {solicitud.Apellidos}",
            ReglasPasajero.EnmascararDocumento(solicitud.TipoDocumento, solicitud.NumeroDocumento)),
        solicitud.Servicio.ToString(),
        solicitud.Acompanante,
        solicitud.Observaciones);
}

public sealed record ListaSolicitudes(IReadOnlyList<SolicitudSalida> Elementos);
```

#### Archivo: `src/Asistencia.Application/Solicitudes/ValidadorSolicitud.cs`

```csharp
using Asistencia.Application.Comun;
using Asistencia.Domain.Solicitudes;

namespace Asistencia.Application.Solicitudes;

/// <summary>Valida la entrada completa y acumula un error por campo, con la ruta del JSON.</summary>
public static class ValidadorSolicitud
{
    public static (DatosSolicitud? Datos, IReadOnlyList<ErrorCampo> Errores) Validar(SolicitudEntrada entrada)
    {
        var errores = new List<ErrorCampo>();
        var pasajero = entrada.Pasajero;

        var nombres = ReglasPasajero.NormalizarNombre(pasajero?.Nombres);
        if (!ReglasPasajero.EsNombreValido(nombres))
        {
            errores.Add(new("pasajero.nombres", "Usa de 1 a 60 letras, espacios, guion o apóstrofo."));
        }

        var apellidos = ReglasPasajero.NormalizarNombre(pasajero?.Apellidos);
        if (!ReglasPasajero.EsNombreValido(apellidos))
        {
            errores.Add(new("pasajero.apellidos", "Usa de 1 a 60 letras, espacios, guion o apóstrofo."));
        }

        var hayTipo = EsValorDe(pasajero?.TipoDocumento, out TipoDocumento tipo);
        if (!hayTipo)
        {
            errores.Add(new("pasajero.tipoDocumento", "Selecciona el tipo de documento: CC, CE o PA."));
        }

        var numero = pasajero?.NumeroDocumento ?? string.Empty;
        if (numero.Length == 0)
        {
            errores.Add(new("pasajero.numeroDocumento", "Escribe el número de documento."));
        }
        else if (hayTipo && !ReglasPasajero.EsDocumentoValido(tipo, numero))
        {
            errores.Add(new("pasajero.numeroDocumento", ReglasPasajero.ReglaDocumento(tipo)));
        }

        if (!EsValorDe(entrada.CodigoServicio, out CodigoServicio servicio))
        {
            errores.Add(new("codigoServicio", "Selecciona un código de servicio válido."));
        }

        if (entrada.Acompanante is null)
        {
            errores.Add(new("acompanante", "Indica si viaja con acompañante."));
        }

        // Las observaciones se guardan tal como se escribieron: no se recortan ni se alteran.
        var observaciones = entrada.Observaciones ?? string.Empty;
        if (observaciones.Length > ReglasPasajero.ObservacionesMaximo)
        {
            errores.Add(new("observaciones", "Las observaciones admiten hasta 200 caracteres."));
        }

        return errores.Count > 0
            ? (null, errores)
            : (new DatosSolicitud(nombres, apellidos, tipo, numero, servicio, entrada.Acompanante!.Value, observaciones),
                errores);
    }

    // Solo acepta el nombre exacto: Enum.TryParse por sí solo también aceptaría "0" o "1".
    private static bool EsValorDe<T>(string? valor, out T resultado)
        where T : struct, Enum
    {
        resultado = default;
        return valor is not null && Enum.GetNames<T>().Contains(valor) && Enum.TryParse(valor, out resultado);
    }
}
```

#### Archivo: `src/Asistencia.Application/Solicitudes/RegistrarSolicitud.cs`

```csharp
using Asistencia.Application.Comun;
using Asistencia.Application.Puertos;
using Asistencia.Domain.Solicitudes;
using Asistencia.Domain.Vuelos;

namespace Asistencia.Application.Solicitudes;

/// <summary>
/// Caso de uso de registro. Orden: permiso, vuelo, aerolínea, datos, reenvío, vuelo cerrado, guardar.
/// Cualquier canal (esta API o la futura mensajería) pasa por las mismas reglas.
/// </summary>
public sealed class RegistrarSolicitud(
    IVueloRepositorio vuelos,
    ISolicitudRepositorio solicitudes,
    TimeProvider reloj)
{
    public async Task<Resultado<SolicitudSalida>> EjecutarAsync(
        Usuario usuario,
        string codigoVuelo,
        SolicitudEntrada entrada,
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

        var (datos, errores) = ValidadorSolicitud.Validar(entrada);
        if (datos is null)
        {
            return Fallo.Validacion(errores);
        }

        // Un reenvío se reconoce antes de revisar si el vuelo salió: lo ya registrado sigue registrado.
        var existente = await BuscarAsync(vuelo, datos, cancelacion);
        if (existente is not null)
        {
            return ResponderReenvio(existente, datos, vuelo);
        }

        if (vuelo.EstaCerrado)
        {
            return Fallo.VueloCerrado;
        }

        var solicitud = SolicitudAsistencia.Registrar(vuelo, datos, reloj.GetUtcNow());
        if (await solicitudes.IntentarAgregarAsync(solicitud, cancelacion))
        {
            return SolicitudSalida.Desde(solicitud, vuelo.Codigo);
        }

        // Otra petición igual ganó la carrera entre la búsqueda y el guardado.
        existente = await BuscarAsync(vuelo, datos, cancelacion)
            ?? throw new InvalidOperationException("No fue posible registrar la solicitud.");

        return ResponderReenvio(existente, datos, vuelo);
    }

    private Task<SolicitudAsistencia?> BuscarAsync(Vuelo vuelo, DatosSolicitud datos, CancellationToken cancelacion) =>
        solicitudes.BuscarAsync(
            vuelo.Id, datos.TipoDocumento, datos.NumeroDocumento, datos.Servicio, cancelacion);

    // Igual a lo registrado: se devuelve la original. Distinto: se avisa, sin perder datos en silencio.
    private static Resultado<SolicitudSalida> ResponderReenvio(
        SolicitudAsistencia existente,
        DatosSolicitud datos,
        Vuelo vuelo) =>
        existente.TieneLosMismosDatos(datos)
            ? SolicitudSalida.Desde(existente, vuelo.Codigo)
            : Fallo.SolicitudDuplicada;
}
```

#### Archivo: `src/Asistencia.Application/Solicitudes/ConsultarSolicitudes.cs`

```csharp
using Asistencia.Application.Comun;
using Asistencia.Application.Puertos;

namespace Asistencia.Application.Solicitudes;

public sealed class ConsultarSolicitudes(IVueloRepositorio vuelos, ISolicitudRepositorio solicitudes)
{
    public async Task<Resultado<ListaSolicitudes>> EjecutarAsync(
        Usuario usuario,
        string codigoVuelo,
        CancellationToken cancelacion)
    {
        var vuelo = await vuelos.BuscarPorCodigoAsync(codigoVuelo, cancelacion);
        if (vuelo is null)
        {
            return Fallo.VueloNoExiste;
        }

        if (!usuario.PuedeOperar(vuelo.Aerolinea))
        {
            return Fallo.SinPermiso;
        }

        var encontradas = await solicitudes.ListarPorVueloAsync(vuelo.Id, cancelacion);

        return new ListaSolicitudes(
            [.. encontradas.Select(solicitud => SolicitudSalida.Desde(solicitud, vuelo.Codigo))]);
    }
}
```

#### Archivo: `contratos/casos-validacion.json`

```json
{
  "casos": [
    {
      "nombre": "ejemplo con cedula",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": []
    },
    {
      "nombre": "pasaporte, apostrofo y signos en observaciones",
      "solicitud": {
        "pasajero": {
          "nombres": "Liam",
          "apellidos": "O'Connor",
          "tipoDocumento": "PA",
          "numeroDocumento": "XK4827731"
        },
        "codigoServicio": "BLND",
        "acompanante": false,
        "observaciones": "Prefiere indicaciones verbales <sin perro guía>."
      },
      "camposConError": []
    },
    {
      "nombre": "cedula de extranjeria y guion",
      "solicitud": {
        "pasajero": {
          "nombres": "Rosa Elena",
          "apellidos": "Gómez-Patiño",
          "tipoDocumento": "CE",
          "numeroDocumento": "482193"
        },
        "codigoServicio": "WCHC",
        "acompanante": true,
        "observaciones": ""
      },
      "camposConError": []
    },
    {
      "nombre": "apostrofo tipografico de tableta",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "O’Connor",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": []
    },
    {
      "nombre": "tildes descompuestas",
      "solicitud": {
        "pasajero": {
          "nombres": "José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": []
    },
    {
      "nombre": "nombre de 60 caracteres",
      "solicitud": {
        "pasajero": {
          "nombres": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": []
    },
    {
      "nombre": "nombre de 61 caracteres",
      "solicitud": {
        "pasajero": {
          "nombres": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.nombres"
      ]
    },
    {
      "nombre": "nombre con digitos",
      "solicitud": {
        "pasajero": {
          "nombres": "Ana2",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.nombres"
      ]
    },
    {
      "nombre": "nombre en blanco",
      "solicitud": {
        "pasajero": {
          "nombres": "   ",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.nombres"
      ]
    },
    {
      "nombre": "apellido solo con guion",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "-",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.apellidos"
      ]
    },
    {
      "nombre": "sin pasajero",
      "solicitud": {
        "codigoServicio": "WCHR",
        "acompanante": false
      },
      "camposConError": [
        "pasajero.nombres",
        "pasajero.apellidos",
        "pasajero.tipoDocumento",
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "cedula de 6 digitos",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "123456"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": []
    },
    {
      "nombre": "cedula de 5 digitos",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "12345"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "cedula de 11 digitos",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "12345678901"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "cedula con puntos",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1.036.654.821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "cedula con salto de linea final",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821\n"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "cedula con digitos no latinos",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "١٢٣٤٥٦"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "extranjeria de 8 digitos",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CE",
          "numeroDocumento": "12345678"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "pasaporte en minusculas",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "PA",
          "numeroDocumento": "xk4827731"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "pasaporte de 10 caracteres",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "PA",
          "numeroDocumento": "XK48277310"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "tipo de documento desconocido",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "TI",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.tipoDocumento"
      ]
    },
    {
      "nombre": "tipo de documento numerico",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "0",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.tipoDocumento"
      ]
    },
    {
      "nombre": "sin numero de documento",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": ""
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "pasajero.numeroDocumento"
      ]
    },
    {
      "nombre": "servicio desconocido",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHX",
        "acompanante": true,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "codigoServicio"
      ]
    },
    {
      "nombre": "sin acompanante",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": null,
        "observaciones": "Viaja con silla propia plegable."
      },
      "camposConError": [
        "acompanante"
      ]
    },
    {
      "nombre": "observaciones de 200 caracteres",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
      },
      "camposConError": []
    },
    {
      "nombre": "observaciones de 201 caracteres",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
      },
      "camposConError": [
        "observaciones"
      ]
    },
    {
      "nombre": "sin observaciones",
      "solicitud": {
        "pasajero": {
          "nombres": "María José",
          "apellidos": "Ñañez Ortiz",
          "tipoDocumento": "CC",
          "numeroDocumento": "1036654821"
        },
        "codigoServicio": "WCHS",
        "acompanante": true,
        "observaciones": null
      },
      "camposConError": []
    }
  ]
}
```

#### Archivo: `tests/Asistencia.Tests/Aplicacion/ValidacionCompartidaTests.cs`

```csharp
using System.Text.Json;
using Asistencia.Application.Solicitudes;

namespace Asistencia.Tests.Aplicacion;

/// <summary>
/// Los casos viven en contratos/casos-validacion.json. El cliente web usará el mismo archivo,
/// así se comprueba que las dos capas aceptan y rechazan exactamente lo mismo.
/// </summary>
public sealed class ValidacionCompartidaTests
{
    private static readonly Dictionary<string, Caso> Casos = Cargar();

    public static TheoryData<string> Nombres => [.. Casos.Keys];

    [Theory]
    [MemberData(nameof(Nombres))]
    public void Cada_caso_marca_los_campos_esperados(string nombre)
    {
        var caso = Casos[nombre];

        var (datos, errores) = ValidadorSolicitud.Validar(caso.Solicitud);

        Assert.Equal(caso.CamposConError.Order(), errores.Select(error => error.Campo).Order());
        Assert.Equal(caso.CamposConError.Count == 0, datos is not null);
    }

    private static Dictionary<string, Caso> Cargar()
    {
        var carpeta = new DirectoryInfo(AppContext.BaseDirectory);
        while (carpeta is not null && !File.Exists(Ruta(carpeta.FullName)))
        {
            carpeta = carpeta.Parent;
        }

        var json = File.ReadAllText(Ruta(carpeta?.FullName
            ?? throw new FileNotFoundException("No se encontró contratos/casos-validacion.json.")));

        return JsonSerializer.Deserialize<Archivo>(json, JsonSerializerOptions.Web)!
            .Casos.ToDictionary(caso => caso.Nombre);

        static string Ruta(string raiz) => Path.Combine(raiz, "contratos", "casos-validacion.json");
    }

    private sealed record Archivo(List<Caso> Casos);

    private sealed record Caso(string Nombre, SolicitudEntrada Solicitud, List<string> CamposConError);
}
```


**Comprobación:**

```powershell
dotnet test
```

Deben pasar **40** pruebas.

```powershell
git add .
git commit -m "feat(aplicacion): casos de uso de registro y consulta con validacion por campo"
```

---

## Paso 4. Persistencia (adaptador de salida)

**Qué hace:** EF Core con SQLite, el índice único contra duplicados, los repositorios, la semilla de la sección 4.1 y el registro de dependencias.

**Por qué así:**
- **Anti duplicados:** índice único (vuelo, tipo de documento, número, servicio). Decide la base de datos, incluso con dos peticiones al mismo tiempo; el repositorio traduce la violación a `false`.
- **`TurnoDeEscritura`:** SQLite admite un solo escritor. Medido con 14 registros simultáneos: sin turno, p95 de 157–306 ms con picos de 1 s; con turno, 21–53 ms.
- SQLite no ordena `DateTimeOffset`: se guarda en UTC como número.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "src/Asistencia.Infrastructure/Persistencia/AsistenciaDbContext.cs", "src/Asistencia.Infrastructure/Persistencia/Configuraciones.cs", "src/Asistencia.Infrastructure/Persistencia/VueloRepositorio.cs", "src/Asistencia.Infrastructure/Persistencia/SolicitudRepositorio.cs", "src/Asistencia.Infrastructure/Persistencia/TurnoDeEscritura.cs", "src/Asistencia.Infrastructure/Persistencia/Semilla.cs", "src/Asistencia.Infrastructure/RegistroInfraestructura.cs"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `src/Asistencia.Infrastructure/Persistencia/AsistenciaDbContext.cs`

```csharp
using Asistencia.Domain.Solicitudes;
using Asistencia.Domain.Vuelos;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage.ValueConversion;

namespace Asistencia.Infrastructure.Persistencia;

public sealed class AsistenciaDbContext(DbContextOptions<AsistenciaDbContext> opciones) : DbContext(opciones)
{
    public DbSet<Vuelo> Vuelos => Set<Vuelo>();
    public DbSet<SolicitudAsistencia> Solicitudes => Set<SolicitudAsistencia>();

    protected override void ConfigureConventions(ModelConfigurationBuilder configuracion)
    {
        // SQLite no ordena ni compara DateTimeOffset: cada instante se guarda en UTC como número.
        configuracion.Properties<DateTimeOffset>().HaveConversion<InstanteUtcConverter>();
    }

    protected override void OnModelCreating(ModelBuilder modelo) =>
        modelo.ApplyConfigurationsFromAssembly(typeof(AsistenciaDbContext).Assembly);
}

internal sealed class InstanteUtcConverter()
    : ValueConverter<DateTimeOffset, long>(
        instante => instante.UtcTicks,
        ticks => new DateTimeOffset(ticks, TimeSpan.Zero));
```

#### Archivo: `src/Asistencia.Infrastructure/Persistencia/Configuraciones.cs`

```csharp
using Asistencia.Domain.Solicitudes;
using Asistencia.Domain.Vuelos;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace Asistencia.Infrastructure.Persistencia;

internal sealed class VueloConfiguracion : IEntityTypeConfiguration<Vuelo>
{
    public void Configure(EntityTypeBuilder<Vuelo> vuelo)
    {
        vuelo.ToTable("vuelos");
        vuelo.HasKey(v => v.Id);
        vuelo.Property(v => v.Codigo).HasMaxLength(10).IsRequired();
        vuelo.HasIndex(v => v.Codigo).IsUnique();
        vuelo.Property(v => v.Aerolinea).HasMaxLength(2).IsRequired();
        vuelo.Property(v => v.Destino).HasMaxLength(60).IsRequired();
        vuelo.Property(v => v.Estado).HasConversion<string>().HasMaxLength(20);
    }
}

internal sealed class SolicitudConfiguracion : IEntityTypeConfiguration<SolicitudAsistencia>
{
    public void Configure(EntityTypeBuilder<SolicitudAsistencia> solicitud)
    {
        solicitud.ToTable("solicitudes_asistencia");
        solicitud.HasKey(s => s.Id);
        solicitud.HasOne<Vuelo>().WithMany().HasForeignKey(s => s.VueloId).OnDelete(DeleteBehavior.Restrict);
        solicitud.Property(s => s.Nombres).HasMaxLength(ReglasPasajero.NombreMaximo).IsRequired();
        solicitud.Property(s => s.Apellidos).HasMaxLength(ReglasPasajero.NombreMaximo).IsRequired();
        solicitud.Property(s => s.TipoDocumento).HasConversion<string>().HasMaxLength(2);
        solicitud.Property(s => s.NumeroDocumento).HasMaxLength(10).IsRequired();
        solicitud.Property(s => s.Servicio).HasConversion<string>().HasMaxLength(4);
        solicitud.Property(s => s.Estado).HasConversion<string>().HasMaxLength(20);
        solicitud.Property(s => s.Observaciones).HasMaxLength(ReglasPasajero.ObservacionesMaximo).IsRequired();

        // Contra duplicados decide la base de datos, también con dos peticiones al mismo tiempo.
        // Como empieza por VueloId, este índice sirve además para listar las solicitudes del vuelo.
        solicitud
            .HasIndex(s => new { s.VueloId, s.TipoDocumento, s.NumeroDocumento, s.Servicio })
            .IsUnique();
    }
}
```

#### Archivo: `src/Asistencia.Infrastructure/Persistencia/VueloRepositorio.cs`

```csharp
using Asistencia.Application.Puertos;
using Asistencia.Domain.Vuelos;
using Microsoft.EntityFrameworkCore;

namespace Asistencia.Infrastructure.Persistencia;

internal sealed class VueloRepositorio(AsistenciaDbContext db) : IVueloRepositorio
{
    public Task<Vuelo?> BuscarPorCodigoAsync(string codigo, CancellationToken cancelacion)
    {
        var normalizado = codigo.Trim().ToUpperInvariant();

        return db.Vuelos.AsNoTracking()
            .SingleOrDefaultAsync(vuelo => vuelo.Codigo == normalizado, cancelacion);
    }
}
```

#### Archivo: `src/Asistencia.Infrastructure/Persistencia/SolicitudRepositorio.cs`

```csharp
using Asistencia.Application.Puertos;
using Asistencia.Domain.Solicitudes;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

namespace Asistencia.Infrastructure.Persistencia;

internal sealed class SolicitudRepositorio(AsistenciaDbContext db, TurnoDeEscritura turno)
    : ISolicitudRepositorio
{
    private const int ViolacionDeUnicidad = 2067; // SQLITE_CONSTRAINT_UNIQUE

    public Task<SolicitudAsistencia?> BuscarAsync(
        int vueloId,
        TipoDocumento tipoDocumento,
        string numeroDocumento,
        CodigoServicio servicio,
        CancellationToken cancelacion) =>
        db.Solicitudes.AsNoTracking().SingleOrDefaultAsync(
            s => s.VueloId == vueloId
                && s.TipoDocumento == tipoDocumento
                && s.NumeroDocumento == numeroDocumento
                && s.Servicio == servicio,
            cancelacion);

    public async Task<bool> IntentarAgregarAsync(SolicitudAsistencia solicitud, CancellationToken cancelacion)
    {
        db.Solicitudes.Add(solicitud);
        await turno.Semaforo.WaitAsync(cancelacion);
        try
        {
            await db.SaveChangesAsync(cancelacion);
            return true;
        }
        catch (DbUpdateException error)
            when (error.InnerException is SqliteException { SqliteExtendedErrorCode: ViolacionDeUnicidad })
        {
            db.Entry(solicitud).State = EntityState.Detached;
            return false;
        }
        finally
        {
            turno.Semaforo.Release();
        }
    }

    public async Task<IReadOnlyList<SolicitudAsistencia>> ListarPorVueloAsync(
        int vueloId,
        CancellationToken cancelacion) =>
        await db.Solicitudes.AsNoTracking()
            .Where(s => s.VueloId == vueloId)
            .OrderByDescending(s => s.Id) // Lo más reciente primero
            .ToListAsync(cancelacion);
}
```

#### Archivo: `src/Asistencia.Infrastructure/Persistencia/TurnoDeEscritura.cs`

```csharp
namespace Asistencia.Infrastructure.Persistencia;

/// <summary>
/// SQLite admite un solo escritor a la vez. Sin este turno, las escrituras simultáneas chocan y el
/// proveedor reintenta con pausas, lo que dispara el tiempo de respuesta. Con él esperan en fila.
/// Vale para una sola instancia de la API; con otro motor de base de datos esta clase desaparece.
/// </summary>
internal sealed class TurnoDeEscritura : IDisposable
{
    public SemaphoreSlim Semaforo { get; } = new(1, 1);

    public void Dispose() => Semaforo.Dispose();
}
```

#### Archivo: `src/Asistencia.Infrastructure/Persistencia/Semilla.cs`

```csharp
using System.Globalization;
using Asistencia.Domain.Comun;
using Asistencia.Domain.Solicitudes;
using Asistencia.Domain.Vuelos;
using Microsoft.EntityFrameworkCore;

namespace Asistencia.Infrastructure.Persistencia;

/// <summary>Datos de la sección 4.1: las horas son relativas al momento de sembrar (T), en hora de Colombia.</summary>
internal static class Semilla
{
    public static async Task SembrarAsync(AsistenciaDbContext db, TimeProvider reloj, int solicitudesSinteticas)
    {
        if (await db.Vuelos.AnyAsync())
        {
            return;
        }

        var ahora = reloj.GetUtcNow();
        var t = HoraColombia.Convertir(ahora);

        var charter = new Vuelo("AN8120", "AN", "Lima (LIM)", t.AddHours(60), null, EstadoVuelo.Programado);
        db.Vuelos.AddRange(
            charter,
            new Vuelo("AN4512", "AN", "Bogotá (BOG)", t.AddHours(20), null, EstadoVuelo.Programado),
            new Vuelo("AN4518", "AN", "Cartagena (CTG)", t.AddHours(47), t.AddHours(50), EstadoVuelo.Demorado),
            new Vuelo("AN4501", "AN", "Medellín (MDE)", t.AddHours(-2), null, EstadoVuelo.Salio),
            new Vuelo("VP2207", "VP", "Panamá (PTY)", t.AddHours(72), null, EstadoVuelo.Programado));
        await db.SaveChangesAsync();

        // Solicitudes sintéticas del chárter para medir el rendimiento. No son datos reales.
        db.Solicitudes.AddRange(Enumerable.Range(1, solicitudesSinteticas)
            .Select(i => SolicitudAsistencia.Registrar(charter, Sintetica(i), ahora)));
        await db.SaveChangesAsync();
    }

    private static DatosSolicitud Sintetica(int i)
    {
        string[] nombres = ["María José", "Liam", "Rosa Elena", "Andrés Felipe", "Sofía"];
        string[] apellidos = ["Ñañez Ortiz", "O'Connor", "Gómez-Patiño", "Rodríguez Ríos"];
        var servicios = Enum.GetValues<CodigoServicio>();

        return new DatosSolicitud(
            nombres[i % nombres.Length],
            apellidos[i % apellidos.Length],
            TipoDocumento.CC,
            (1_000_000_000L + i).ToString(CultureInfo.InvariantCulture),
            servicios[i % servicios.Length],
            i % 2 == 0,
            $"Solicitud sintética {i} de la delegación deportiva.");
    }
}
```

#### Archivo: `src/Asistencia.Infrastructure/RegistroInfraestructura.cs`

```csharp
using Asistencia.Application.Puertos;
using Asistencia.Infrastructure.Persistencia;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

namespace Asistencia.Infrastructure;

/// <summary>
/// Único punto donde se elige la base de datos. Cambiarla es cambiar este proyecto (adaptador de salida).
/// </summary>
public static class RegistroInfraestructura
{
    public static IServiceCollection AddInfraestructura(
        this IServiceCollection servicios,
        Func<IServiceProvider, string> cadenaDeConexion)
    {
        servicios.AddDbContext<AsistenciaDbContext>((proveedor, opciones) =>
            opciones.UseSqlite(cadenaDeConexion(proveedor)));
        servicios.AddSingleton<TurnoDeEscritura>();
        servicios.AddScoped<IVueloRepositorio, VueloRepositorio>();
        servicios.AddScoped<ISolicitudRepositorio, SolicitudRepositorio>();

        return servicios;
    }

    /// <summary>Aplica las migraciones y siembra los datos de ejemplo si la base está vacía.</summary>
    public static async Task PrepararBaseDeDatosAsync(
        this IServiceProvider servicios,
        bool reiniciar,
        int solicitudesSinteticas)
    {
        await using var alcance = servicios.CreateAsyncScope();
        var db = alcance.ServiceProvider.GetRequiredService<AsistenciaDbContext>();

        if (reiniciar)
        {
            await db.Database.EnsureDeletedAsync();
        }

        await db.Database.MigrateAsync();
        await Semilla.SembrarAsync(
            db, alcance.ServiceProvider.GetRequiredService<TimeProvider>(), solicitudesSinteticas);
    }
}
```


**Comprobación:**

```powershell
dotnet build
```

```powershell
git add .
git commit -m "feat(infraestructura): persistencia SQLite, indice anti duplicados y semilla"
```

---

## Paso 5. API (adaptador de entrada)

**Qué hace:** los dos endpoints, la autenticación simulada con tokens, los errores con la forma del contrato y la protección de datos en las respuestas.

**Por qué así:**
- El cuerpo se lee dentro del endpoint para que un JSON mal formado también responda `{codigo, mensaje, campos}`.
- `Cache-Control: no-store`: el navegador no guarda datos personales en la tableta compartida.
- Compresión de respuestas: la lista de 412 pasa de 134 KB a 20 KB.
- Los tokens solo están en `appsettings.Development.json`: fuera de desarrollo no entra nadie.
- Los registros no llevan datos del pasajero (hay una prueba que lo comprueba en el paso 7).

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "src/Asistencia.Api/Seguridad/TokenFijoHandler.cs", "src/Asistencia.Api/Errores/RespuestasError.cs", "src/Asistencia.Api/Errores/ManejadorExcepciones.cs", "src/Asistencia.Api/Endpoints/SolicitudesEndpoints.cs", "src/Asistencia.Api/Program.cs", "src/Asistencia.Api/appsettings.json", "src/Asistencia.Api/appsettings.Development.json", "src/Asistencia.Api/Properties/launchSettings.json"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `src/Asistencia.Api/Seguridad/TokenFijoHandler.cs`

```csharp
using System.Security.Claims;
using System.Security.Cryptography;
using System.Text;
using System.Text.Encodings.Web;
using Asistencia.Api.Errores;
using Asistencia.Application.Comun;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Options;

namespace Asistencia.Api.Seguridad;

public static class Roles
{
    public const string AgenteAerolinea = "AGENTE_AEROLINEA";
    public const string Coordinador = "COORDINADOR";
}

public static class Politicas
{
    public const string Registrar = "RegistrarSolicitudes";
}

public sealed class OpcionesAutenticacion
{
    public List<UsuarioConfigurado> Usuarios { get; set; } = [];
}

public sealed class UsuarioConfigurado
{
    public string Token { get; set; } = string.Empty;
    public string Nombre { get; set; } = string.Empty;
    public string Rol { get; set; } = string.Empty;
    public string? Aerolinea { get; set; }
}

/// <summary>
/// Autenticación simulada: "Authorization: Bearer &lt;token&gt;" contra los usuarios de la configuración.
/// Se reemplaza por un proveedor real (JWT) sin tocar los casos de uso.
/// </summary>
public sealed class TokenFijoHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> opciones,
    ILoggerFactory registros,
    UrlEncoder codificador,
    IOptions<OpcionesAutenticacion> autenticacion)
    : AuthenticationHandler<AuthenticationSchemeOptions>(opciones, registros, codificador)
{
    public const string Esquema = "TokenFijo";
    public const string ClaimAerolinea = "aerolinea";
    private const string Prefijo = "Bearer ";

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        var encabezado = Request.Headers.Authorization.ToString();
        if (!encabezado.StartsWith(Prefijo, StringComparison.OrdinalIgnoreCase))
        {
            return Task.FromResult(AuthenticateResult.NoResult());
        }

        var recibido = Encoding.UTF8.GetBytes(encabezado[Prefijo.Length..].Trim());

        // Comparación en tiempo constante: el tiempo de respuesta no revela cuánto acertó el token.
        var usuario = autenticacion.Value.Usuarios.FirstOrDefault(u =>
            u.Token.Length > 0
            && CryptographicOperations.FixedTimeEquals(recibido, Encoding.UTF8.GetBytes(u.Token)));

        if (usuario is null)
        {
            return Task.FromResult(AuthenticateResult.Fail("Token no válido."));
        }

        List<Claim> claims = [new(ClaimTypes.Name, usuario.Nombre), new(ClaimTypes.Role, usuario.Rol)];
        if (!string.IsNullOrEmpty(usuario.Aerolinea))
        {
            claims.Add(new(ClaimAerolinea, usuario.Aerolinea));
        }

        var principal = new ClaimsPrincipal(new ClaimsIdentity(claims, Esquema));

        return Task.FromResult(AuthenticateResult.Success(new AuthenticationTicket(principal, Esquema)));
    }

    protected override Task HandleChallengeAsync(AuthenticationProperties propiedades) =>
        RespuestasError.EscribirAsync(
            Context, StatusCodes.Status401Unauthorized, "NO_AUTENTICADO", "Falta un token válido.");

    protected override Task HandleForbiddenAsync(AuthenticationProperties propiedades) =>
        RespuestasError.EscribirAsync(
            Context, StatusCodes.Status403Forbidden, "SIN_PERMISO", "No tienes permiso para esta operación.");
}

public static class UsuarioActual
{
    // La aerolínea solo se entrega al rol de agente: un rol desconocido no puede operar ningún vuelo.
    public static Usuario AUsuario(this ClaimsPrincipal principal) => new(
        principal.Identity?.Name ?? string.Empty,
        principal.IsInRole(Roles.Coordinador) ? Rol.Coordinador : Rol.AgenteAerolinea,
        principal.IsInRole(Roles.AgenteAerolinea)
            ? principal.FindFirstValue(TokenFijoHandler.ClaimAerolinea)
            : null);
}
```

#### Archivo: `src/Asistencia.Api/Errores/RespuestasError.cs`

```csharp
using Asistencia.Application.Comun;

namespace Asistencia.Api.Errores;

/// <summary>El cuerpo de error del contrato.</summary>
public sealed record ErrorRespuesta(string Codigo, string Mensaje, IReadOnlyList<ErrorCampo> Campos);

/// <summary>Único lugar que traduce fallos a HTTP. Los mensajes nunca repiten lo que se envió.</summary>
public static class RespuestasError
{
    public static IResult Desde(Fallo fallo)
    {
        var (estado, codigo) = fallo.Tipo switch
        {
            TipoFallo.Validacion => (StatusCodes.Status400BadRequest, "VALIDACION"),
            TipoFallo.SinPermiso => (StatusCodes.Status403Forbidden, "SIN_PERMISO"),
            TipoFallo.VueloNoExiste => (StatusCodes.Status404NotFound, "VUELO_NO_EXISTE"),
            TipoFallo.VueloCerrado => (StatusCodes.Status422UnprocessableEntity, "VUELO_CERRADO"),
            TipoFallo.SolicitudDuplicada => (StatusCodes.Status409Conflict, "SOLICITUD_DUPLICADA"),
            _ => throw new ArgumentOutOfRangeException(nameof(fallo))
        };

        return Results.Json(new ErrorRespuesta(codigo, fallo.Mensaje, fallo.Campos), statusCode: estado);
    }

    /// <summary>JSON mal formado o con un tipo equivocado (por ejemplo "acompanante": "si").</summary>
    public static IResult CuerpoIlegible(string? rutaJson)
    {
        var campo = rutaJson?.TrimStart('$').TrimStart('.');
        ErrorCampo[] campos = string.IsNullOrEmpty(campo)
            ? []
            : [new ErrorCampo(campo, "El valor no tiene el formato esperado.")];

        return Results.Json(
            new ErrorRespuesta("VALIDACION", "El cuerpo de la petición no es un JSON válido.", campos),
            statusCode: StatusCodes.Status400BadRequest);
    }

    public static Task EscribirAsync(HttpContext contexto, int estado, string codigo, string mensaje)
    {
        contexto.Response.StatusCode = estado;

        return contexto.Response.WriteAsJsonAsync(new ErrorRespuesta(codigo, mensaje, []));
    }
}
```

#### Archivo: `src/Asistencia.Api/Errores/ManejadorExcepciones.cs`

```csharp
using Microsoft.AspNetCore.Diagnostics;

namespace Asistencia.Api.Errores;

public sealed class ManejadorExcepciones(ILogger<ManejadorExcepciones> registro) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext contexto, Exception error, CancellationToken cancelacion)
    {
        // Error del cliente que detecta el servidor, como un cuerpo demasiado grande.
        if (error is BadHttpRequestException peticion)
        {
            registro.LogWarning("Petición rechazada con estado {Estado}", peticion.StatusCode);
            await RespuestasError.EscribirAsync(
                contexto, peticion.StatusCode, "VALIDACION", "La petición no es válida.");
            return true;
        }

        // Solo el tipo y la traza: el mensaje de una excepción podría traer datos del pasajero.
        registro.LogError("Error no controlado {Tipo}\n{Traza}", error.GetType().FullName, error.StackTrace);

        await RespuestasError.EscribirAsync(
            contexto, StatusCodes.Status500InternalServerError, "ERROR_INTERNO",
            "No pudimos atender la petición. Inténtalo de nuevo.");

        return true;
    }
}
```

#### Archivo: `src/Asistencia.Api/Endpoints/SolicitudesEndpoints.cs`

```csharp
using System.Security.Claims;
using System.Text.Json;
using Asistencia.Api.Errores;
using Asistencia.Api.Seguridad;
using Asistencia.Application.Solicitudes;

namespace Asistencia.Api.Endpoints;

/// <summary>Adaptador de entrada HTTP: traduce la petición, llama al caso de uso y traduce la respuesta.</summary>
public static class SolicitudesEndpoints
{
    public static void MapSolicitudes(this IEndpointRouteBuilder rutas)
    {
        var grupo = rutas.MapGroup("/api/v1/vuelos/{codigoVuelo}/solicitudes-asistencia");

        grupo.MapPost("", RegistrarAsync).RequireAuthorization(Politicas.Registrar);
        grupo.MapGet("", ConsultarAsync);
    }

    private static async Task<IResult> RegistrarAsync(
        string codigoVuelo,
        HttpRequest peticion,
        ClaimsPrincipal principal,
        RegistrarSolicitud casoDeUso,
        ILoggerFactory registros,
        CancellationToken cancelacion)
    {
        // El cuerpo se lee aquí para responder los errores de formato con la forma del contrato.
        SolicitudEntrada? entrada;
        try
        {
            entrada = await peticion.ReadFromJsonAsync<SolicitudEntrada>(cancelacion);
        }
        catch (JsonException error)
        {
            return RespuestasError.CuerpoIlegible(error.Path);
        }
        catch (InvalidOperationException)
        {
            return RespuestasError.CuerpoIlegible(null); // Content-Type distinto de JSON
        }

        if (entrada is null)
        {
            return RespuestasError.CuerpoIlegible(null);
        }

        var resultado = await casoDeUso.EjecutarAsync(principal.AUsuario(), codigoVuelo, entrada, cancelacion);
        if (resultado.Fallo is { } fallo)
        {
            return RespuestasError.Desde(fallo);
        }

        var solicitud = resultado.Valor!;

        // Registro operativo sin datos del pasajero.
        registros.CreateLogger("Solicitudes").LogInformation(
            "Solicitud {Id} del vuelo {Vuelo} atendida para {Usuario}",
            solicitud.Id, solicitud.CodigoVuelo, principal.Identity?.Name);

        return Results.Json(solicitud, statusCode: StatusCodes.Status201Created);
    }

    private static async Task<IResult> ConsultarAsync(
        string codigoVuelo,
        ClaimsPrincipal principal,
        ConsultarSolicitudes casoDeUso,
        CancellationToken cancelacion)
    {
        var resultado = await casoDeUso.EjecutarAsync(principal.AUsuario(), codigoVuelo, cancelacion);

        return resultado.Fallo is { } fallo
            ? RespuestasError.Desde(fallo)
            : Results.Json(resultado.Valor);
    }
}
```

#### Archivo: `src/Asistencia.Api/Program.cs`

```csharp
using Asistencia.Api.Endpoints;
using Asistencia.Api.Errores;
using Asistencia.Api.Seguridad;
using Asistencia.Application.Solicitudes;
using Asistencia.Infrastructure;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authorization;

var builder = WebApplication.CreateBuilder(args);

// Una solicitud válida pesa menos de 2 KB: no se aceptan cuerpos grandes.
builder.WebHost.ConfigureKestrel(opciones => opciones.Limits.MaxRequestBodySize = 16 * 1024);

// Núcleo: casos de uso.
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddScoped<RegistrarSolicitud>();
builder.Services.AddScoped<ConsultarSolicitudes>();

// Adaptador de salida: base de datos.
builder.Services.AddInfraestructura(proveedor =>
    proveedor.GetRequiredService<IConfiguration>().GetConnectionString("Asistencia")
    ?? throw new InvalidOperationException("Falta la cadena de conexión 'Asistencia'."));

// Adaptador de entrada: HTTP. Toda ruta exige un usuario autenticado.
builder.Services.Configure<OpcionesAutenticacion>(builder.Configuration.GetSection("Autenticacion"));
builder.Services.AddAuthentication(TokenFijoHandler.Esquema)
    .AddScheme<AuthenticationSchemeOptions, TokenFijoHandler>(TokenFijoHandler.Esquema, null);
builder.Services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build())
    .AddPolicy(Politicas.Registrar, politica => politica.RequireRole(Roles.AgenteAerolinea));
builder.Services.AddExceptionHandler<ManejadorExcepciones>();

// La lista del chárter viaja comprimida. También en HTTPS: la sesión va en un encabezado, no en cookies.
builder.Services.AddResponseCompression(opciones => opciones.EnableForHttps = true);

var app = builder.Build();

app.UseResponseCompression();
app.UseExceptionHandler(_ => { });
app.Use((contexto, siguiente) =>
{
    // Respuestas con datos personales: el navegador no debe guardarlas en la tableta.
    contexto.Response.Headers.CacheControl = "no-store";
    return siguiente(contexto);
});
app.UseAuthentication();
app.UseAuthorization();
app.MapSolicitudes();

// "dotnet run -- sembrar" borra la base local, la vuelve a sembrar con la hora actual y termina.
// La base solo se prepara (o se borra) en desarrollo.
var reiniciar = args.Contains("sembrar");
if (app.Environment.IsDevelopment())
{
    await app.Services.PrepararBaseDeDatosAsync(
        reiniciar, app.Configuration.GetValue("Semilla:SolicitudesAN8120", 0));
}

if (reiniciar)
{
    return;
}

app.Run();
```

#### Archivo: `src/Asistencia.Api/appsettings.json`

```json
{
  "ConnectionStrings": {
    "Asistencia": "Data Source=asistencia.db"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

#### Archivo: `src/Asistencia.Api/appsettings.Development.json`

```json
{
  "Autenticacion": {
    "Usuarios": [
      {
        "Token": "token-agente-andina-desarrollo",
        "Nombre": "agente.andina",
        "Rol": "AGENTE_AEROLINEA",
        "Aerolinea": "AN"
      },
      {
        "Token": "token-coordinador-desarrollo",
        "Nombre": "coordinador",
        "Rol": "COORDINADOR"
      }
    ]
  },
  "Semilla": {
    "SolicitudesAN8120": 412
  }
}
```

#### Archivo: `src/Asistencia.Api/Properties/launchSettings.json`

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5080",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```


**Comprobación:**

```powershell
dotnet build
```

```powershell
git add .
git commit -m "feat(api): endpoints v1, autenticacion por token y errores del contrato"
```

---

## Paso 6. Migración y primera ejecución

La migración la genera EF Core a partir del modelo (no se escribe a mano):

```powershell
dotnet ef migrations add Inicial --project src/Asistencia.Infrastructure --startup-project src/Asistencia.Api --output-dir Persistencia/Migraciones
```

```powershell
git add .
git commit -m "feat(infraestructura): migracion inicial"
```

Arranque la API (deje esta terminal ocupada):

<!-- manual -->
```powershell
dotnet run --project src/Asistencia.Api
```

Abra **otra terminal** (`+` en el panel de terminal), entre a `asistencia` y pruebe:

<!-- manual -->
```powershell
$agente = @{ Authorization = "Bearer token-agente-andina-desarrollo" }
$url = "http://localhost:5080/api/v1/vuelos/AN8120/solicitudes-asistencia"
(Invoke-RestMethod $url -Headers $agente).elementos.Count
$cuerpo = @{
  pasajero = @{ nombres = "Liam"; apellidos = "O'Connor"; tipoDocumento = "PA"; numeroDocumento = "XK4827731" }
  codigoServicio = "BLND"; acompanante = $false
  observaciones = "Prefiere indicaciones verbales <sin perro guía>."
} | ConvertTo-Json
Invoke-RestMethod -Method Post $url -Headers $agente -ContentType "application/json; charset=utf-8" -Body ([Text.Encoding]::UTF8.GetBytes($cuerpo))
```

**Comprobación:** primero muestra `412`; luego la solicitud creada, con `estado: CONFIRMADA` y `PA •••••7731` (en consolas antiguas los puntos pueden verse como `?`). Detenga la API con `Ctrl+C`.

---

## Paso 7. Pruebas de la API y de privacidad

**Qué hace:** levanta la API real en memoria, con una base SQLite temporal y un **reloj controlado**. Comprueba permisos, códigos de error, estados (incluido AN4518), duplicados (también 10 envíos simultáneos) y que los registros no contengan datos personales.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "tests/Asistencia.Tests/Api/ApiFactory.cs", "tests/Asistencia.Tests/Api/SolicitudesApiTests.cs", "tests/Asistencia.Tests/Api/PrivacidadTests.cs"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `tests/Asistencia.Tests/Api/ApiFactory.cs`

```csharp
using System.Collections.Concurrent;
using System.Net.Http.Headers;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Data.Sqlite;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Time.Testing;

namespace Asistencia.Tests.Api;

/// <summary>Levanta la API real con una base SQLite temporal y un reloj controlado.</summary>
public sealed class ApiFactory : WebApplicationFactory<Program>
{
    public const string TokenAgente = "token-agente-andina-desarrollo";
    public const string TokenCoordinador = "token-coordinador-desarrollo";

    private readonly string _base = Path.Combine(Path.GetTempPath(), $"asistencia-{Guid.NewGuid():N}.db");

    private string Cadena => $"Data Source={_base}"; // con grupo de conexiones, igual que la API

    public FakeTimeProvider Reloj { get; } = new(new DateTimeOffset(2026, 11, 28, 15, 0, 0, TimeSpan.Zero));

    public int SolicitudesSinteticas { get; init; }

    public CapturaRegistros? Registros { get; init; }

    public HttpClient Cliente(string? token = TokenAgente)
    {
        var cliente = CreateClient();
        if (token is not null)
        {
            cliente.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);
        }

        return cliente;
    }

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureAppConfiguration((_, configuracion) => configuracion.AddInMemoryCollection(
            new Dictionary<string, string?>
            {
                ["ConnectionStrings:Asistencia"] = Cadena,
                ["Semilla:SolicitudesAN8120"] = SolicitudesSinteticas.ToString()
            }));

        if (Registros is not null)
        {
            builder.ConfigureLogging(registro => registro
                .AddProvider(Registros)
                .AddFilter<CapturaRegistros>(null, LogLevel.Trace));
        }

        builder.ConfigureTestServices(servicios => servicios.AddSingleton<TimeProvider>(Reloj));
    }

    protected override void Dispose(bool disposing)
    {
        base.Dispose(disposing);
        using (var conexion = new SqliteConnection(Cadena))
        {
            SqliteConnection.ClearPool(conexion); // suelta el archivo antes de borrarlo (necesario en Windows)
        }

        foreach (var archivo in new[] { _base, $"{_base}-wal", $"{_base}-shm" })
        {
            File.Delete(archivo);
        }
    }
}

/// <summary>Guarda todo lo que la aplicación registra, para revisar que no haya datos personales.</summary>
public sealed class CapturaRegistros : ILoggerProvider
{
    private readonly ConcurrentQueue<string> _lineas = new();

    public IReadOnlyCollection<string> Lineas => _lineas;

    public ILogger CreateLogger(string categoryName) => new Registrador(_lineas, categoryName);

    public void Dispose()
    {
    }

    private sealed class Registrador(ConcurrentQueue<string> lineas, string categoria) : ILogger
    {
        public IDisposable? BeginScope<TState>(TState state)
            where TState : notnull => null;

        public bool IsEnabled(LogLevel logLevel) => true;

        public void Log<TState>(
            LogLevel logLevel,
            EventId eventId,
            TState state,
            Exception? exception,
            Func<TState, Exception?, string> formatter) =>
            lineas.Enqueue($"{categoria}: {formatter(state, exception)} {exception}");
    }
}
```

#### Archivo: `tests/Asistencia.Tests/Api/SolicitudesApiTests.cs`

```csharp
using System.Net;
using System.Net.Http.Json;
using System.Text;
using System.Text.Json;
using Asistencia.Infrastructure.Persistencia;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

namespace Asistencia.Tests.Api;

public sealed class SolicitudesApiTests
{
    private const string Charter = "AN8120";

    private static string Ruta(string vuelo) => $"/api/v1/vuelos/{vuelo}/solicitudes-asistencia";

    private static object Solicitud(
        string documento = "1036654821",
        string servicio = "WCHS",
        string observaciones = "Viaja con silla propia plegable.") => new
    {
        pasajero = new
        {
            nombres = "María José",
            apellidos = "Ñañez Ortiz",
            tipoDocumento = "CC",
            numeroDocumento = documento
        },
        codigoServicio = servicio,
        acompanante = true,
        observaciones
    };

    // Se lee como texto para poder revisar el mismo cuerpo más de una vez.
    private static async Task<JsonElement> Cuerpo(HttpResponseMessage respuesta) =>
        JsonSerializer.Deserialize<JsonElement>(await respuesta.Content.ReadAsStringAsync());

    private static async Task<int> Total(HttpClient cliente, string vuelo) =>
        (await cliente.GetFromJsonAsync<JsonElement>(Ruta(vuelo))).GetProperty("elementos").GetArrayLength();

    private static async Task Esperar(HttpResponseMessage respuesta, HttpStatusCode estado, string codigo)
    {
        Assert.Equal(estado, respuesta.StatusCode);
        Assert.Equal(codigo, (await Cuerpo(respuesta)).GetProperty("codigo").GetString());
    }

    [Theory]
    [InlineData(null)]
    [InlineData("token-inventado")]
    public async Task Sin_un_token_valido_responde_401(string? token)
    {
        using var api = new ApiFactory();

        var respuesta = await api.Cliente(token).GetAsync(Ruta(Charter));

        await Esperar(respuesta, HttpStatusCode.Unauthorized, "NO_AUTENTICADO");
    }

    [Fact]
    public async Task El_coordinador_consulta_todos_los_vuelos_pero_no_registra()
    {
        using var api = new ApiFactory();
        var coordinador = api.Cliente(ApiFactory.TokenCoordinador);

        var consulta = await coordinador.GetAsync(Ruta("VP2207"));
        var registro = await coordinador.PostAsJsonAsync(Ruta(Charter), Solicitud());

        Assert.Equal(HttpStatusCode.OK, consulta.StatusCode);
        await Esperar(registro, HttpStatusCode.Forbidden, "SIN_PERMISO");
    }

    [Fact]
    public async Task El_agente_no_opera_vuelos_de_otra_aerolinea()
    {
        using var api = new ApiFactory();
        var agente = api.Cliente();

        var consulta = await agente.GetAsync(Ruta("VP2207"));
        var registro = await agente.PostAsJsonAsync(Ruta("VP2207"), Solicitud());

        await Esperar(consulta, HttpStatusCode.Forbidden, "SIN_PERMISO");
        await Esperar(registro, HttpStatusCode.Forbidden, "SIN_PERMISO");
    }

    [Fact]
    public async Task Un_vuelo_que_no_existe_responde_404()
    {
        using var api = new ApiFactory();
        var agente = api.Cliente();

        await Esperar(await agente.GetAsync(Ruta("AN0000")), HttpStatusCode.NotFound, "VUELO_NO_EXISTE");
        await Esperar(
            await agente.PostAsJsonAsync(Ruta("AN0000"), Solicitud()),
            HttpStatusCode.NotFound,
            "VUELO_NO_EXISTE");
    }

    [Fact]
    public async Task Un_vuelo_cerrado_no_admite_solicitudes()
    {
        using var api = new ApiFactory();

        var respuesta = await api.Cliente().PostAsJsonAsync(Ruta("AN4501"), Solicitud());

        await Esperar(respuesta, HttpStatusCode.UnprocessableEntity, "VUELO_CERRADO");
    }

    [Fact]
    public async Task Registrar_responde_201_con_documento_enmascarado_y_observaciones_literales()
    {
        using var api = new ApiFactory();
        var solicitud = new
        {
            pasajero = new { nombres = "Liam", apellidos = "O'Connor", tipoDocumento = "PA", numeroDocumento = "XK4827731" },
            codigoServicio = "BLND",
            acompanante = false,
            observaciones = "Prefiere indicaciones verbales <sin perro guía>."
        };

        var respuesta = await api.Cliente().PostAsJsonAsync(Ruta(Charter), solicitud);

        Assert.Equal(HttpStatusCode.Created, respuesta.StatusCode);
        var texto = await respuesta.Content.ReadAsStringAsync();
        Assert.DoesNotContain("XK4827731", texto);

        var creada = JsonDocument.Parse(texto).RootElement;
        Assert.StartsWith("SA-", creada.GetProperty("id").GetString());
        Assert.Equal(Charter, creada.GetProperty("codigoVuelo").GetString());
        Assert.Equal("CONFIRMADA", creada.GetProperty("estado").GetString());
        Assert.Equal("2026-11-28T10:00:00-05:00", creada.GetProperty("registradaEn").GetString());
        Assert.Equal("Liam O'Connor", creada.GetProperty("pasajero").GetProperty("nombreCompleto").GetString());
        Assert.Equal("PA •••••7731", creada.GetProperty("pasajero").GetProperty("documentoEnmascarado").GetString());
        Assert.Equal(solicitud.observaciones, creada.GetProperty("observaciones").GetString());
    }

    [Theory]
    [InlineData("AN8120", "CONFIRMADA")]     // STD T+60 h
    [InlineData("AN4512", "MEJOR_ESFUERZO")] // STD T+20 h
    [InlineData("AN4518", "MEJOR_ESFUERZO")] // STD T+47 h aunque la ETD sea T+50 h
    public async Task El_estado_se_calcula_contra_la_salida_programada(string vuelo, string estado)
    {
        using var api = new ApiFactory();

        var respuesta = await api.Cliente().PostAsJsonAsync(Ruta(vuelo), Solicitud());

        Assert.Equal(HttpStatusCode.Created, respuesta.StatusCode);
        Assert.Equal(estado, (await Cuerpo(respuesta)).GetProperty("estado").GetString());
    }

    [Fact]
    public async Task Los_datos_invalidos_se_informan_campo_por_campo()
    {
        using var api = new ApiFactory();

        var respuesta = await api.Cliente().PostAsJsonAsync(
            Ruta(Charter),
            new { pasajero = new { nombres = "Ana2", tipoDocumento = "CC", numeroDocumento = "12" } });

        await Esperar(respuesta, HttpStatusCode.BadRequest, "VALIDACION");
        var campos = (await Cuerpo(respuesta)).GetProperty("campos").EnumerateArray()
            .Select(campo => campo.GetProperty("campo").GetString());
        Assert.Equal(
            ["acompanante", "codigoServicio", "pasajero.apellidos", "pasajero.nombres", "pasajero.numeroDocumento"],
            campos.Order());
    }

    [Theory]
    [InlineData("{", "application/json", null)]
    [InlineData("""{"acompanante":"si"}""", "application/json", "acompanante")]
    [InlineData("hola", "text/plain", null)]
    public async Task Un_cuerpo_ilegible_responde_400_con_la_forma_del_contrato(
        string cuerpo, string tipo, string? campo)
    {
        using var api = new ApiFactory();

        var respuesta = await api.Cliente().PostAsync(Ruta(Charter), new StringContent(cuerpo, Encoding.UTF8, tipo));

        await Esperar(respuesta, HttpStatusCode.BadRequest, "VALIDACION");
        var campos = (await Cuerpo(respuesta)).GetProperty("campos").EnumerateArray()
            .Select(c => c.GetProperty("campo").GetString());
        Assert.Equal(campo is null ? [] : [campo], campos);
    }

    [Fact]
    public async Task Reenviar_lo_mismo_devuelve_la_solicitud_original_sin_duplicarla()
    {
        using var api = new ApiFactory();
        var agente = api.Cliente();

        var primera = await Cuerpo(await agente.PostAsJsonAsync(Ruta(Charter), Solicitud()));
        api.Reloj.Advance(TimeSpan.FromSeconds(10));
        var reenvio = await agente.PostAsJsonAsync(Ruta(Charter), Solicitud());

        Assert.Equal(HttpStatusCode.Created, reenvio.StatusCode);
        var segunda = await Cuerpo(reenvio);
        Assert.Equal(primera.GetProperty("id").GetString(), segunda.GetProperty("id").GetString());
        Assert.Equal(
            primera.GetProperty("registradaEn").GetString(),
            segunda.GetProperty("registradaEn").GetString());
        Assert.Equal(1, await Total(agente, Charter));
    }

    [Fact]
    public async Task El_mismo_pasajero_y_servicio_con_otros_datos_responde_409()
    {
        using var api = new ApiFactory();
        var agente = api.Cliente();
        await agente.PostAsJsonAsync(Ruta(Charter), Solicitud());

        var respuesta = await agente.PostAsJsonAsync(Ruta(Charter), Solicitud(observaciones: "Otra nota"));

        await Esperar(respuesta, HttpStatusCode.Conflict, "SOLICITUD_DUPLICADA");
        Assert.Equal(1, await Total(agente, Charter));
    }

    [Fact]
    public async Task El_mismo_pasajero_puede_pedir_otro_servicio()
    {
        using var api = new ApiFactory();
        var agente = api.Cliente();
        await agente.PostAsJsonAsync(Ruta(Charter), Solicitud(servicio: "WCHR"));

        var respuesta = await agente.PostAsJsonAsync(Ruta(Charter), Solicitud(servicio: "DEAF"));

        Assert.Equal(HttpStatusCode.Created, respuesta.StatusCode);
        Assert.Equal(2, await Total(agente, Charter));
    }

    [Fact]
    public async Task Diez_envios_simultaneos_crean_una_sola_solicitud()
    {
        using var api = new ApiFactory();
        var agente = api.Cliente();

        var respuestas = await Task.WhenAll(
            Enumerable.Range(0, 10).Select(_ => agente.PostAsJsonAsync(Ruta(Charter), Solicitud())));

        Assert.All(respuestas, r => Assert.Equal(HttpStatusCode.Created, r.StatusCode));
        var ids = await Task.WhenAll(respuestas.Select(async r => (await Cuerpo(r)).GetProperty("id").GetString()));
        Assert.Single(ids.Distinct());
        Assert.Equal(1, await Total(agente, Charter));
    }

    [Fact]
    public async Task Tras_la_salida_se_reconoce_el_reenvio_y_se_rechaza_lo_nuevo()
    {
        using var api = new ApiFactory();
        var agente = api.Cliente();
        await agente.PostAsJsonAsync(Ruta(Charter), Solicitud());
        using (var alcance = api.Services.CreateScope())
        {
            var db = alcance.ServiceProvider.GetRequiredService<AsistenciaDbContext>();
            (await db.Vuelos.SingleAsync(v => v.Codigo == Charter)).MarcarSalida();
            await db.SaveChangesAsync();
        }

        var reenvio = await agente.PostAsJsonAsync(Ruta(Charter), Solicitud());
        var nueva = await agente.PostAsJsonAsync(Ruta(Charter), Solicitud(documento: "99999999"));

        Assert.Equal(HttpStatusCode.Created, reenvio.StatusCode);
        await Esperar(nueva, HttpStatusCode.UnprocessableEntity, "VUELO_CERRADO");
    }

    [Fact]
    public async Task La_consulta_muestra_primero_lo_mas_reciente_y_no_se_guarda_en_cache()
    {
        using var api = new ApiFactory { SolicitudesSinteticas = 3 };
        var agente = api.Cliente();
        await agente.PostAsJsonAsync(Ruta(Charter), Solicitud());

        var respuesta = await agente.GetAsync(Ruta("an8120")); // el código no distingue mayúsculas

        Assert.True(respuesta.Headers.CacheControl!.NoStore);
        var elementos = (await Cuerpo(respuesta)).GetProperty("elementos");
        Assert.Equal(4, elementos.GetArrayLength());
        Assert.Equal(
            "María José Ñañez Ortiz",
            elementos[0].GetProperty("pasajero").GetProperty("nombreCompleto").GetString());
        Assert.DoesNotContain("1036654821", elementos.GetRawText());
    }
}
```

#### Archivo: `tests/Asistencia.Tests/Api/PrivacidadTests.cs`

```csharp
using System.Net.Http.Json;

namespace Asistencia.Tests.Api;

/// <summary>Ni los nombres, ni el documento, ni las observaciones, ni el token aparecen en los registros.</summary>
public sealed class PrivacidadTests
{
    [Fact]
    public async Task Los_registros_no_contienen_datos_personales()
    {
        var registros = new CapturaRegistros();
        using var api = new ApiFactory { Registros = registros };
        var agente = api.Cliente();
        const string ruta = "/api/v1/vuelos/AN8120/solicitudes-asistencia";
        object Solicitud(string observaciones, string documento = "1234509876") => new
        {
            pasajero = new
            {
                nombres = "Zoraida",
                apellidos = "Quintanilla",
                tipoDocumento = "CC",
                numeroDocumento = documento
            },
            codigoServicio = "WCHR",
            acompanante = false,
            observaciones
        };

        // Registro, envíos simultáneos (provocan la violación de unicidad), conflicto, error y consulta.
        await Task.WhenAll(Enumerable.Range(0, 5)
            .Select(_ => agente.PostAsJsonAsync(ruta, Solicitud("Diabetes tipo uno"))));
        await agente.PostAsJsonAsync(ruta, Solicitud("Marcapasos reciente"));
        await agente.PostAsJsonAsync(ruta, Solicitud("Diabetes tipo uno", documento: "12.345"));
        await agente.GetAsync(ruta);

        var texto = string.Join('\n', registros.Lineas);
        Assert.NotEmpty(registros.Lineas);
        string[] datos = ["Zoraida", "Quintanilla", "1234509876", "Diabetes", "Marcapasos", "12.345", ApiFactory.TokenAgente];
        Assert.All(datos, dato => Assert.DoesNotContain(dato, texto, StringComparison.OrdinalIgnoreCase));
    }
}
```


**Comprobación:**

```powershell
dotnet test
```

Deben pasar **61** pruebas.

```powershell
git add .
git commit -m "test(api): contrato, permisos, duplicados y privacidad"
```

---

## Paso 8. Medición de rendimiento

**Qué hace:** mide el p95 contra los límites de la sección 6 con un servidor Kestrel real y sin contar el calentamiento:
- **Consulta** de 412 solicitudes (≤ 300 ms) con 14 clientes **sin pausa** (en operación es una vez cada 5 s).
- **Registro** (≤ 400 ms) mientras las 14 tabletas consultan; cada una registra cada 0,5 s (10 veces el ritmo de consulta real).

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "tests/Asistencia.Tests/Rendimiento/RendimientoTests.cs"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `tests/Asistencia.Tests/Rendimiento/RendimientoTests.cs`

```csharp
using System.Collections.Concurrent;
using System.Diagnostics;
using System.Net;
using System.Net.Http.Headers;
using System.Net.Http.Json;
using System.Text.Json;
using Asistencia.Tests.Api;
using Microsoft.AspNetCore.Hosting.Server;
using Microsoft.AspNetCore.Hosting.Server.Features;
using Microsoft.Extensions.DependencyInjection;
using Xunit.Abstractions;

namespace Asistencia.Tests.Rendimiento;

// Las mediciones corren solas, sin otras pruebas al tiempo.
[CollectionDefinition(Nombre, DisableParallelization = true)]
public sealed class ColeccionRendimiento
{
    public const string Nombre = "Rendimiento";
}

/// <summary>
/// Sección 6: consulta de 412 solicitudes en p95 ≤ 300 ms con 14 tabletas; registro en p95 ≤ 400 ms.
/// Usa un servidor Kestrel real en esta máquina y no mide el calentamiento.
/// Consulta: las 14 piden sin pausa (en operación es una vez cada 5 s).
/// Registro: las 14 consultan y registran cada 0,5 s (10 veces el ritmo de consulta real).
/// </summary>
[Collection(ColeccionRendimiento.Nombre)]
[Trait("Categoria", "Rendimiento")]
public sealed class RendimientoTests(ITestOutputHelper salida)
{
    private const int Tabletas = 14;
    private const string Ruta = "/api/v1/vuelos/AN8120/solicitudes-asistencia";

    [Fact]
    public async Task La_consulta_de_412_solicitudes_cumple_el_p95()
    {
        using var api = new ApiFactory { SolicitudesSinteticas = 412 };
        using var navegador = Iniciar(api);
        // Calentamiento (no se mide): compila el código y prepara los hilos para 14 peticiones a la vez.
        await Medir(Tabletas, repeticiones: 2, async (_, _) => await navegador.GetByteArrayAsync(Ruta));
        using (var lista = JsonDocument.Parse(await navegador.GetByteArrayAsync(Ruta)))
        {
            Assert.Equal(412, lista.RootElement.GetProperty("elementos").GetArrayLength());
        }

        var tiempos = await Medir(Tabletas, repeticiones: 20, async (_, _) =>
            await navegador.GetByteArrayAsync(Ruta));

        var sinComprimir = await Bytes(api, comprimido: false);
        var comprimido = await Bytes(api, comprimido: true);
        Informar("GET con 412 solicitudes", tiempos, $"{sinComprimir} bytes, {comprimido} con Brotli");
        Assert.True(Percentil(tiempos, 0.95) <= 300, "El p95 de la consulta supera 300 ms.");
    }

    [Fact]
    public async Task El_registro_cumple_el_p95_mientras_las_tabletas_consultan()
    {
        using var api = new ApiFactory { SolicitudesSinteticas = 412 };
        using var navegador = Iniciar(api);
        var ritmo = TimeSpan.FromMilliseconds(500);

        async Task Registrar(int tableta, int i)
        {
            var respuesta = await navegador.PostAsJsonAsync(Ruta, new
            {
                pasajero = new
                {
                    nombres = "Prueba",
                    apellidos = "Carga",
                    tipoDocumento = "CC",
                    numeroDocumento = $"{2_000_000_000L + tableta * 100 + i}"
                },
                codigoServicio = "WCHR",
                acompanante = false,
                observaciones = "Medición de rendimiento"
            });
            Assert.Equal(HttpStatusCode.Created, respuesta.StatusCode);
        }

        // Calentamiento (no se mide): una tanda de registros y de consultas.
        await Medir(Tabletas, repeticiones: 1, (tableta, _) => Registrar(tableta, 99));
        await Medir(Tabletas, repeticiones: 1, async (_, _) => await navegador.GetByteArrayAsync(Ruta));

        using var fin = new CancellationTokenSource();
        var consultas = Task.WhenAll(Enumerable.Range(0, Tabletas)
            .Select(tableta => Consultar(navegador, ritmo * tableta / Tabletas, ritmo, fin.Token)));

        var tiempos = await Medir(Tabletas, repeticiones: 10, Registrar, ritmo);

        await fin.CancelAsync();
        await consultas;
        Informar("POST de registro", tiempos, "con las 14 tabletas consultando");
        Assert.True(Percentil(tiempos, 0.95) <= 400, "El p95 del registro supera 400 ms.");
    }

    private static async Task Consultar(HttpClient navegador, TimeSpan desfase, TimeSpan ritmo, CancellationToken fin)
    {
        try
        {
            await Task.Delay(desfase, fin);
            while (!fin.IsCancellationRequested)
            {
                await navegador.GetByteArrayAsync(Ruta, fin);
                await Task.Delay(ritmo, fin);
            }
        }
        catch (OperationCanceledException)
        {
            // Terminó la medición.
        }
    }

    private static HttpClient Iniciar(ApiFactory api)
    {
        api.UseKestrel(0); // servidor real en un puerto libre (novedad de .NET 10)
        api.StartServer();

        return Cliente(api, DecompressionMethods.Brotli);
    }

    private static HttpClient Cliente(ApiFactory api, DecompressionMethods descompresion)
    {
        var direccion = api.Services.GetRequiredService<IServer>()
            .Features.Get<IServerAddressesFeature>()!.Addresses.First();
        var cliente = new HttpClient(new SocketsHttpHandler { AutomaticDecompression = descompresion })
        {
            BaseAddress = new Uri(direccion)
        };
        cliente.DefaultRequestHeaders.Authorization =
            new AuthenticationHeaderValue("Bearer", ApiFactory.TokenAgente);

        return cliente;
    }

    // Sin descompresión automática se mide lo que viaja por la red.
    private static async Task<int> Bytes(ApiFactory api, bool comprimido)
    {
        using var cliente = Cliente(api, DecompressionMethods.None);
        if (comprimido)
        {
            cliente.DefaultRequestHeaders.AcceptEncoding.Add(new StringWithQualityHeaderValue("br"));
        }

        return (await cliente.GetByteArrayAsync(Ruta)).Length;
    }

    // Cada tableta repite la operación; con ritmo, empiezan escalonadas y esperan entre una y otra.
    private static async Task<double[]> Medir(
        int concurrencia,
        int repeticiones,
        Func<int, int, Task> operacion,
        TimeSpan ritmo = default)
    {
        var tiempos = new ConcurrentBag<double>();
        await Task.WhenAll(Enumerable.Range(0, concurrencia).Select(async tableta =>
        {
            await Task.Delay(ritmo * tableta / concurrencia);
            for (var i = 0; i < repeticiones; i++)
            {
                var cronometro = Stopwatch.StartNew();
                await operacion(tableta, i);
                tiempos.Add(cronometro.Elapsed.TotalMilliseconds);
                await Task.Delay(ritmo);
            }
        }));

        return [.. tiempos.Order()];
    }

    private static double Percentil(double[] ordenados, double percentil) =>
        ordenados[(int)Math.Ceiling(percentil * ordenados.Length) - 1];

    private void Informar(string titulo, double[] tiempos, string detalle) => salida.WriteLine(
        $"{titulo}: {tiempos.Length} peticiones, {Tabletas} simultáneas | p50 {Percentil(tiempos, 0.50):F1} ms | " +
        $"p95 {Percentil(tiempos, 0.95):F1} ms | máx {tiempos[^1]:F1} ms | {detalle}");
}
```


**Comprobación:**

```powershell
dotnet test -c Release --filter Categoria=Rendimiento --logger "console;verbosity=detailed"
```

Pasan las 2 mediciones. **Anote en `DECISIONES.md` (D-15) los dos p95 de su equipo** (en la prueba previa: menos de 110 ms la consulta y de 20 ms el registro). Si Windows pregunta por el firewall, permita el acceso.

```powershell
git add .
git commit -m "test(rendimiento): p95 de consulta y registro con 14 clientes"
```

---

## Paso 9. README y cierre

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "README.md"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `README.md`

````markdown
# Asistencia a pasajeros — corte vertical

API para registrar y consultar las solicitudes de asistencia de un vuelo, en .NET 10 con arquitectura hexagonal y SQLite.

## Requisitos

- SDK de .NET 10 (`dotnet --version` muestra `10.0.x`)
- Git

## Instalar y ejecutar

```powershell
dotnet tool restore
dotnet run --project src/Asistencia.Api
```

La API queda en `http://localhost:5080`. En desarrollo, al arrancar crea la base `src/Asistencia.Api/asistencia.db`, aplica las migraciones y, si está vacía, siembra los vuelos de ejemplo y 412 solicitudes sintéticas en AN8120.

Las horas de los vuelos son relativas al momento de sembrar. Para sembrar de nuevo con la hora actual (con la API detenida):

```powershell
dotnet run --project src/Asistencia.Api -- sembrar
```

## Usuarios simulados (solo desarrollo)

| Token | Rol | Puede |
|---|---|---|
| `token-agente-andina-desarrollo` | `AGENTE_AEROLINEA` (AN) | registrar y consultar vuelos AN |
| `token-coordinador-desarrollo` | `COORDINADOR` | consultar todos los vuelos; no registra |

Están en `src/Asistencia.Api/appsettings.Development.json`. Fuera de desarrollo no hay usuarios configurados, así que todo responde 401.

## Probar a mano (PowerShell)

```powershell
$agente = @{ Authorization = "Bearer token-agente-andina-desarrollo" }
$url = "http://localhost:5080/api/v1/vuelos/AN8120/solicitudes-asistencia"

# Consultar
(Invoke-RestMethod $url -Headers $agente).elementos.Count

# Registrar
$cuerpo = @{
  pasajero = @{ nombres = "Liam"; apellidos = "O'Connor"; tipoDocumento = "PA"; numeroDocumento = "XK4827731" }
  codigoServicio = "BLND"; acompanante = $false
  observaciones = "Prefiere indicaciones verbales <sin perro guía>."
} | ConvertTo-Json
Invoke-RestMethod -Method Post $url -Headers $agente -ContentType "application/json; charset=utf-8" `
  -Body ([Text.Encoding]::UTF8.GetBytes($cuerpo))
```

## Contrato

Base `/api/v1`.

| Método y ruta | Respuesta |
|---|---|
| `POST /vuelos/{codigoVuelo}/solicitudes-asistencia` | `201` con la solicitud |
| `GET /vuelos/{codigoVuelo}/solicitudes-asistencia` | `200 {"elementos": [...]}`, lo más reciente primero |

Errores: `{"codigo": "...", "mensaje": "...", "campos": [{"campo": "pasajero.numeroDocumento", "mensaje": "..."}]}`

| Estado | `codigo` | Cuándo |
|---|---|---|
| 400 | `VALIDACION` | datos inválidos o JSON ilegible |
| 401 | `NO_AUTENTICADO` | sin token válido |
| 403 | `SIN_PERMISO` | el coordinador registra, o el vuelo es de otra aerolínea |
| 404 | `VUELO_NO_EXISTE` | |
| 409 | `SOLICITUD_DUPLICADA` | ya existe ese pasajero y servicio en el vuelo, con datos distintos (extensión) |
| 413 | `VALIDACION` | cuerpo de más de 16 KB |
| 422 | `VUELO_CERRADO` | el vuelo salió |
| 500 | `ERROR_INTERNO` | sin detalles internos (extensión) |

Reenvíos: repetir un `POST` idéntico devuelve `201` con la solicitud original (mismo `id`), sin duplicarla.

## Pruebas

Todas, con un solo comando:

```powershell
dotnet test
```

Medición de rendimiento con las cifras a la vista (p95 con 412 solicitudes y 14 clientes simultáneos):

```powershell
dotnet test -c Release --filter Categoria=Rendimiento --logger "console;verbosity=detailed"
```

## Estructura

```text
src/Asistencia.Domain          reglas de negocio, sin dependencias
src/Asistencia.Application     casos de uso y puertos
src/Asistencia.Infrastructure  adaptador de salida: EF Core + SQLite, migraciones y semilla
src/Asistencia.Api             adaptador de entrada: HTTP, autenticación y errores
tests/Asistencia.Tests         dominio, validación compartida, API, privacidad y rendimiento
contratos/                     casos de validación que comparten servidor y cliente
```

## Migraciones

```powershell
dotnet ef migrations add NombreDelCambio --project src/Asistencia.Infrastructure --startup-project src/Asistencia.Api --output-dir Persistencia/Migraciones
```
````


```powershell
dotnet test
```

Deben pasar las **63** pruebas. Escriba en `DECISIONES.md` la hora de fin de la Parte 1 y:

<!-- manual -->
```powershell
git add .
git commit -m "docs: README y decisiones de la parte 1"
git tag parte-1
git log --oneline
```

---

## Si algo falla

| Síntoma | Causa y solución |
|---|---|
| `A compatible .NET SDK was not found` | Falta el SDK 10, o la terminal se abrió antes de instalarlo. |
| `no such table: vuelos` | Falta la migración (paso 6) antes de ejecutar. |
| `dotnet ef` no se reconoce | Ejecute `dotnet tool restore` en la carpeta `asistencia`. |
| `address already in use` (puerto 5080) | Cierre la otra terminal con la API, o cambie el puerto en `launchSettings.json`. |
| La semilla quedó vieja (vuelos fuera de plazo) | Detenga la API y ejecute `dotnet run --project src/Asistencia.Api -- sembrar`. |
| Error al compilar un archivo | Revise que lo pegó completo y en la ruta indicada. Pegue aquí el error. |
| `Author identity unknown` al hacer commit | `git config user.name "Su nombre"` y `git config user.email "su@correo"`. |

## Qué queda para las partes 2 y 3

La interfaz Angular 22 (formulario, lista, borrador que sobrevive a recargas, accesibilidad), y `INCIDENTE.md`, `RIESGOS.md` y `GUIA-EXTENSION.md`.
