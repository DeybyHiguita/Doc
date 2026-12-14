# Guía: «Ver líderes» y copia al líder de cada persona en las alertas de cursos (API + Angular)

Usted pidió dos cosas: que las alertas de cursos copien al **líder de cada persona del grupo** (como «Nueva solicitud» muestra el suyo) y un **modal «Ver líderes»** para ver, de una vez, **nombre y correo de la persona y nombre y correo de su líder**.

> **Prefijo DOCCB:** representa el prefijo real de los proyectos y namespaces. Reemplácelo al pegar el código.

## Lo que encontré (léalo primero)

| Pregunta | Respuesta |
|---|---|
| ¿Las alertas ya copian al líder? | **Sí.** Ya existe la casilla **«Su líder»** en la configuración de las alertas (bienvenida, recordatorio y urgente). Esta guía **no la crea**. |
| ¿De dónde sale el líder de cada persona? | El servidor lo busca por cada persona asignada: primero en el **DataLake** (`LeaderEmail`) y, si allí no aparece, en el **directorio activo** (Entra ID, el «manager» de la persona). |
| ¿Por qué «Nueva solicitud» lo hace distinto? | Allí el **navegador** le pide al directorio activo *su* líder con *su* sesión (`me/manager`). Sirve porque quien llena la solicitud es quien está conectado. Las alertas se envían desde el **servidor, sin nadie conectado**, y necesitan el líder de **cada** persona del grupo, así que no se puede copiar esa forma: el API consulta por su cuenta. |
| ¿Entonces qué faltaba? | **Verlo.** Nadie podía saber a quién se copiaría. Esta guía agrega el modal **«Ver líderes»**, y hace que el modal y la copia real usen **exactamente la misma regla** (lo que ve es lo que se copia). |
| ¿Y la copia a gerencia/dirección? | **No está en esta guía.** Leí «dirección sugerencia» como gerencia/dirección. Sigue pendiente porque el DataLake trae el **nombre** de la gerencia y la dirección, pero no el **correo** de su responsable. Ver «Notas y límites». |

## Qué cambia

| | Antes | Después |
|---|---|---|
| Copia «Su líder» de los correos | DataLake → directorio activo, una consulta al directorio **por correo enviado**, sin memoria | La misma regla, en un solo servicio (`LeaderLookup`) con **memoria de 30 minutos** y de a **6 consultas** a la vez |
| Ver quién es el líder de cada persona | No había forma | **Modal «Ver líderes»** en dos lugares (abajo) |
| Grupos de usuarios | Editar / Eliminar por fila | Se suma el botón **«Ver líderes»** (ícono de organigrama) de cada fila |
| Alertas de un curso | Configuración y envío manual | Se suma la sección **«¿Quién es el líder de cada persona?»** con el botón **Ver líderes** (con la columna **Grupo**) |
| API | — | `GET api/leaders/groups/{groupId}` y `GET api/leaders/courses/{courseId}` (solo lectura) |
| Base de datos | — | **Sin cambios** (no hay SQL, migración ni llaves nuevas en `appsettings`) |

### Qué muestra el modal

- **Resumen:** personas, con líder, sin líder y cuántos líderes distintos.
- **Por persona:** persona (nombre y correo), grupo (solo en la vista del curso), **líder (nombre y correo)** y **origen**. Menú ⋯ por fila: copiar el correo de la persona o el del líder.
- **Por líder:** cada líder con cuántas personas tiene y quiénes son; al final, las personas **sin líder** («No recibirán copia»). Menú ⋯: copiar el correo del líder o los de todo su equipo.
- **Filtros:** búsqueda (sin importar tildes) por persona, líder o grupo, «Mostrar» (todas / solo con líder / solo sin líder) y, en un curso, **Grupo**.
- **Origen** de cada líder:

| Chip | Significa |
|---|---|
| **DataLake** | El maestro de empleados trae el correo del líder. |
| **Directorio activo** | El DataLake no lo trae; Entra ID sí. |
| **Sin líder** | No hay líder en ninguno de los dos: esa persona **no** recibirá copia. |
| **No se pudo consultar** | El directorio activo no respondió. Puede tener líder; el modal avisa y ofrece «Volver a consultar». No se guarda en memoria, así que el próximo intento vuelve a preguntar. |
| **Sin consultar** | El grupo es muy grande: el directorio activo se consulta, como máximo, para **300** personas sin líder en el DataLake por vez. |

## Decisiones

| Tema | Decisión |
|---|---|
| Una sola regla | `ILeaderLookup` la usan la copia real (`CourseAlertCopyResolver`) y el modal. Si mañana cambia la regla, cambia en los dos. |
| Dos vistas | **Del grupo** (Grupos de usuarios): todos los integrantes. **Del curso** (Alertas del curso): las personas **asignadas** al curso, con su grupo; es la más fiel a quién recibe correos, porque un integrante que solo existe en el directorio (no en la tabla de usuarios) no queda asignado al curso. |
| Cuidado con el directorio activo | De a 6 consultas a la vez, máximo 300 por pedido y memoria de 30 minutos (incluye «no tiene líder»). Las fallas no se guardan. |
| Permisos del endpoint | Solo `[Authorize]` (persona con sesión), igual que los controladores de grupos y de alertas. Ver «Notas y límites». |
| Persona que sale como su propio líder | Se ignora (cuenta como «sin líder»). |
| Dónde está el botón en Grupos | Es un botón de ícono junto a Editar y Eliminar, **sin cambiar la tabla** (no la pasé a tarjetas). En el modal, las acciones por fila van en el menú ⋯. |
| Estilo | Solo amarillos y grises del módulo de cursos. |

## Orden de despliegue

1. **API** (parte 1). Sin SQL, sin migración, sin llaves nuevas.
2. **Angular** (parte 2). Si publica Angular primero, el botón mostraría «No se pudieron cargar los líderes» hasta que el API esté arriba.

Antes de empezar haga un commit en ambos proyectos.

---

## Parte 1. API

| Archivo | Acción |
|---|---|
| `DOCCB.Application/Features/CourseAlerts/Application/Interfaces/ILeaderLookup.cs` | Nuevo |
| `DOCCB.Application/Features/CourseAlerts/Application/Services/LeaderLookup.cs` | Nuevo |
| `DOCCB.Application/Features/CourseAlerts/Application/Constants/LeadersConstants.cs` | Nuevo |
| `DOCCB.Application/Features/CourseAlerts/Application/Dtos/LeadersViewDtos.cs` | Nuevo |
| `DOCCB.Application/Features/CourseAlerts/Application/Interfaces/ILeadersViewService.cs` | Nuevo |
| `DOCCB.Application/Features/CourseAlerts/Application/Services/LeadersViewService.cs` | Nuevo |
| `WebApp/Controllers/LeadersController.cs` | Nuevo |
| `DOCCB.Application/Features/CourseAlerts/Application/Services/CourseAlertCopyResolver.cs` | 2 cambios |
| `DOCCB.Application/ApplicationServiceRegistration.cs` | 1 cambio |
| `WebApp/Common/ResponseConstants/ApiResponseConstants.cs` | 1 línea |
| `DOCCB.Infraestructure.Tests/Features/CourseAlerts/` (4 archivos) | Nuevos (opcional) |

No hace falta ningún paquete NuGet ni cambiar `Program.cs`: `IMemoryCache` y `TimeProvider` ya están registrados.


### 1.1 `DOCCB.Application/Features/CourseAlerts/Application/Interfaces/ILeaderLookup.cs` (nuevo)

La regla de «quién es el líder de esta persona», en un solo contrato. Siempre devuelve **una entrada por cada correo pedido** (con su origen), para que quien lo use no tenga que adivinar.

```csharp
namespace DOCCB.Application.Features.CourseAlerts.Application.Interfaces
{
    /// <summary>De dónde salió el líder de una persona.</summary>
    public enum LeaderSource
    {
        /// <summary>No tiene líder en ninguna de las dos fuentes.</summary>
        None = 0,
        /// <summary>Maestro de empleados del DataLake (la fuente principal).</summary>
        DataLake = 1,
        /// <summary>Directorio activo (Entra ID), cuando el DataLake no trae líder.</summary>
        Directory = 2,
        /// <summary>El directorio activo no respondió: no se sabe si tiene líder.</summary>
        Unavailable = 3,
        /// <summary>Se superó el tope de consultas al directorio activo en este pedido.</summary>
        NotChecked = 4,
    }

    /// <summary>El líder de una persona. Email null = no hay (ver Source para saber por qué).</summary>
    public sealed record PersonLeader(string? Email, string? Name, LeaderSource Source);

    /// <summary>
    /// Quién es el líder de cada persona. Es la ÚNICA regla: la usan la copia "Su líder" de los correos
    /// y la pantalla "Ver líderes", así lo que se ve es lo que se copia.
    /// </summary>
    public interface ILeaderLookup
    {
        /// <summary>
        /// Clave = correo pedido (minúsculas, sin espacios); siempre trae una entrada por cada correo.
        /// Primero el DataLake y, si no hay líder allí, el directorio activo. Nunca lanza por fallas del directorio.
        /// </summary>
        Task<IReadOnlyDictionary<string, PersonLeader>> FindAsync(IReadOnlyCollection<string> emails, CancellationToken ct);
    }
}
```

### 1.2 `DOCCB.Application/Features/CourseAlerts/Application/Services/LeaderLookup.cs` (nuevo)

Primero el DataLake (el maestro ya está en memoria, no es una llamada por persona). Para quien no tenga líder allí, el directorio activo: de a 6 a la vez, con tope de 300 por pedido y memoria de 30 minutos. Si el directorio falla, esa persona queda «No se pudo consultar» y **no** se guarda la falla. Los números están como constantes al inicio por si necesita ajustarlos.

```csharp
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Logging;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.Directory.Application.DTOs;
using DOCCB.Application.Features.Directory.Application.Exceptions;
using DOCCB.Application.Features.Directory.Application.Interfaces;

namespace DOCCB.Application.Features.CourseAlerts.Application.Services
{
    /// <summary>
    /// Primero el DataLake (el maestro ya está en memoria) y, para quien no tenga líder allí, el directorio activo
    /// (Entra ID), de a pocos a la vez y con memoria de 30 minutos para no repetir consultas.
    /// </summary>
    public class LeaderLookup(
        IOrganizationDirectory organization,
        IGraphDirectoryService directory,
        IMemoryCache cache,
        ILogger<LeaderLookup> logger) : ILeaderLookup
    {
        /// <summary>Consultas al directorio activo que se hacen al mismo tiempo.</summary>
        public const int DirectoryParallelism = 6;

        /// <summary>Tope de consultas al directorio activo por pedido; el resto queda como "no consultado".</summary>
        public const int MaxDirectoryLookups = 300;

        private const string CachePrefix = "leader-lookup:";
        private static readonly TimeSpan DirectoryCacheTime = TimeSpan.FromMinutes(30);

        private sealed record CachedManager(DirectoryUser? Manager);

        private readonly IOrganizationDirectory _organization = organization;
        private readonly IGraphDirectoryService _directory = directory;
        private readonly IMemoryCache _cache = cache;
        private readonly ILogger<LeaderLookup> _logger = logger;

        public async Task<IReadOnlyDictionary<string, PersonLeader>> FindAsync(IReadOnlyCollection<string> emails, CancellationToken ct)
        {
            var result = new Dictionary<string, PersonLeader>(StringComparer.OrdinalIgnoreCase);
            var requested = emails
                .Select(email => email?.Trim().ToLowerInvariant() ?? string.Empty)
                .Where(email => email.Length > 0)
                .Distinct()
                .ToList();

            if (requested.Count == 0)
            {
                return result;
            }

            // 1. DataLake.
            var people = await _organization.FindByEmailsAsync(requested, ct);
            var leaderEmails = people.Values
                .Select(person => person.LeaderEmail?.Trim().ToLowerInvariant())
                .Where(email => !string.IsNullOrEmpty(email))
                .Select(email => email!)
                .Distinct()
                .ToList();
            var leaderPeople = leaderEmails.Count > 0
                ? await _organization.FindByEmailsAsync(leaderEmails, ct)
                : new Dictionary<string, OrganizationPerson>();

            var withoutLeader = new List<string>();
            foreach (var email in requested)
            {
                var leaderEmail = people.TryGetValue(email, out var person) ? person.LeaderEmail?.Trim().ToLowerInvariant() : null;

                if (!string.IsNullOrEmpty(leaderEmail) && !leaderEmail.Equals(email, StringComparison.OrdinalIgnoreCase))
                {
                    leaderPeople.TryGetValue(leaderEmail, out var leaderPerson);
                    result[email] = new PersonLeader(leaderEmail, leaderPerson?.FullName, LeaderSource.DataLake);
                }
                else
                {
                    withoutLeader.Add(email);
                }
            }

            // 2. Directorio activo, solo para quien el DataLake no resolvió.
            foreach (var email in withoutLeader.Skip(MaxDirectoryLookups))
            {
                result[email] = new PersonLeader(null, null, LeaderSource.NotChecked);
            }

            using var gate = new SemaphoreSlim(DirectoryParallelism);
            var lookups = withoutLeader.Take(MaxDirectoryLookups).Select(async email =>
            {
                await gate.WaitAsync(ct);
                try
                {
                    return (Email: email, Leader: await FromDirectoryAsync(email, ct));
                }
                finally
                {
                    gate.Release();
                }
            });

            foreach (var (email, leader) in await Task.WhenAll(lookups))
            {
                result[email] = leader;
            }

            return result;
        }

        private async Task<PersonLeader> FromDirectoryAsync(string email, CancellationToken ct)
        {
            var key = CachePrefix + email;

            if (_cache.TryGetValue(key, out CachedManager? cached) && cached is not null)
            {
                return ToLeader(cached.Manager, email);
            }

            try
            {
                var manager = await _directory.GetManagerAsync(email, ct);
                _cache.Set(key, new CachedManager(manager), DirectoryCacheTime);
                return ToLeader(manager, email);
            }
            catch (DirectoryUnavailableException ex)
            {
                // No se guarda en memoria: el próximo pedido vuelve a intentarlo.
                _logger.LogWarning(ex, "No se pudo consultar el líder de {User}.", email);
                return new PersonLeader(null, null, LeaderSource.Unavailable);
            }
        }

        private static PersonLeader ToLeader(DirectoryUser? manager, string email) =>
            manager is null || manager.Email.Equals(email, StringComparison.OrdinalIgnoreCase)
                ? new PersonLeader(null, null, LeaderSource.None)
                : new PersonLeader(manager.Email, manager.DisplayName, LeaderSource.Directory);
    }
}
```

### 1.3 `DOCCB.Application/Features/CourseAlerts/Application/Constants/LeadersConstants.cs` (nuevo)

```csharp
namespace DOCCB.Application.Features.CourseAlerts.Application.Constants
{
    public static class LeadersConstants
    {
        public const string GroupNotFound = "El grupo no existe o fue eliminado.";

        /// <summary>Valores del campo "source" de cada persona (los mismos que usa Angular).</summary>
        public static class Source
        {
            public const string DataLake = "DATA_LAKE";
            public const string Directory = "DIRECTORY";
            public const string None = "NONE";
            public const string Unavailable = "UNAVAILABLE";
            public const string NotChecked = "NOT_CHECKED";
        }
    }
}
```

### 1.4 `DOCCB.Application/Features/CourseAlerts/Application/Dtos/LeadersViewDtos.cs` (nuevo)

Lo que recibe Angular. Los códigos de `Source` son los de la tabla «Origen».

```csharp
namespace DOCCB.Application.Features.CourseAlerts.Application.Dtos
{
    /// <summary>Una persona y su líder, tal como los vería la copia "Su líder" de las alertas.</summary>
    public sealed class PersonLeaderDto
    {
        public string Email { get; set; } = string.Empty;
        public string Name { get; set; } = string.Empty;

        /// <summary>Solo en la vista de un curso: el grupo por el que la persona está asignada.</summary>
        public string? GroupName { get; set; }

        public string? LeaderEmail { get; set; }
        public string? LeaderName { get; set; }

        /// <summary>DATA_LAKE, DIRECTORY, NONE, UNAVAILABLE o NOT_CHECKED (LeadersConstants.Source).</summary>
        public string Source { get; set; } = string.Empty;
    }

    public sealed class LeadersViewDto
    {
        /// <summary>Nombre del grupo. Vacío en la vista de un curso.</summary>
        public string Title { get; set; } = string.Empty;

        /// <summary>Personas distintas.</summary>
        public int Total { get; set; }
        public int WithLeader { get; set; }
        public int WithoutLeader { get; set; }

        /// <summary>Líderes distintos.</summary>
        public int LeadersCount { get; set; }

        /// <summary>El directorio activo no respondió para alguien: esa persona puede tener líder y no se ve.</summary>
        public bool DirectoryUnavailable { get; set; }

        /// <summary>Se superó el tope de consultas al directorio activo (ver LeaderLookup.MaxDirectoryLookups).</summary>
        public bool NotChecked { get; set; }

        public List<PersonLeaderDto> People { get; set; } = [];
    }
}
```

### 1.5 `DOCCB.Application/Features/CourseAlerts/Application/Interfaces/ILeadersViewService.cs` (nuevo)

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.CourseAlerts.Application.Dtos;

namespace DOCCB.Application.Features.CourseAlerts.Application.Interfaces
{
    /// <summary>La pantalla "Ver líderes": cada persona de un grupo o de un curso, con su líder. Solo lee.</summary>
    public interface ILeadersViewService
    {
        /// <summary>Los integrantes del grupo. Error si el grupo no existe.</summary>
        Task<ResponseDto<LeadersViewDto>> GetForGroupAsync(int groupId, CancellationToken ct = default);

        /// <summary>Las personas asignadas al curso, con el grupo de cada una. Vacío si no tiene.</summary>
        Task<ResponseDto<LeadersViewDto>> GetForCourseAsync(int courseId, CancellationToken ct = default);
    }
}
```

### 1.6 `DOCCB.Application/Features/CourseAlerts/Application/Services/LeadersViewService.cs` (nuevo)

No agrega consultas a la base: reutiliza `IUserGroupRepository.GetDetailAsync` (vista del grupo) y `ICourseCompletionRepository.GetResultsPeopleAsync` + `ICourseEmailQueueRepository.GetAssignmentsAsync` (vista del curso), los mismos que ya usan los resultados y las alertas.

```csharp
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.CourseAlerts.Application.Constants;
using DOCCB.Application.Features.CourseAlerts.Application.Dtos;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.Courses.Application.Helpers;

namespace DOCCB.Application.Features.CourseAlerts.Application.Services
{
    public class LeadersViewService(
        IUserGroupRepository groups,
        ICourseCompletionRepository completions,
        ICourseEmailQueueRepository queue,
        ILeaderLookup leaders,
        TimeProvider timeProvider) : ILeadersViewService
    {
        private const string NoGroupName = "Grupo sin nombre";

        private readonly IUserGroupRepository _groups = groups;
        private readonly ICourseCompletionRepository _completions = completions;
        private readonly ICourseEmailQueueRepository _queue = queue;
        private readonly ILeaderLookup _leaders = leaders;
        private readonly TimeProvider _timeProvider = timeProvider;

        private sealed record Person(string Email, string Name, string? GroupName);

        public async Task<ResponseDto<LeadersViewDto>> GetForGroupAsync(int groupId, CancellationToken ct = default)
        {
            var detail = await _groups.GetDetailAsync(groupId, ct);

            if (detail is null)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<LeadersViewDto>(LeadersConstants.GroupNotFound);
            }

            var people = detail.Members.Select(member => new Person(member.Email, member.DisplayName, null));
            return await BuildAsync(detail.Name, people, ct);
        }

        public async Task<ResponseDto<LeadersViewDto>> GetForCourseAsync(int courseId, CancellationToken ct = default)
        {
            var assignments = await _queue.GetAssignmentsAsync(courseId, ct);
            var groupNames = assignments.ToDictionary(a => a.AssignmentId, a => string.IsNullOrWhiteSpace(a.GroupName) ? NoGroupName : a.GroupName!);

            var rows = await _completions.GetResultsPeopleAsync(courseId, BusinessDate.Today(_timeProvider), ct);
            var people = rows.Select(row => new Person(row.Email, row.DisplayName, groupNames.GetValueOrDefault(row.AssignmentId, NoGroupName)));

            return await BuildAsync(string.Empty, people, ct);
        }

        private async Task<ResponseDto<LeadersViewDto>> BuildAsync(string title, IEnumerable<Person> source, CancellationToken ct)
        {
            var people = source
                .Where(person => !string.IsNullOrWhiteSpace(person.Email))
                .Select(person => person with { Email = person.Email.Trim().ToLowerInvariant() })
                .ToList();

            var found = await _leaders.FindAsync(people.Select(person => person.Email).Distinct().ToList(), ct);

            var items = people
                .Select(person =>
                {
                    var leader = found.GetValueOrDefault(person.Email) ?? new PersonLeader(null, null, LeaderSource.None);

                    return new PersonLeaderDto
                    {
                        Email = person.Email,
                        Name = string.IsNullOrWhiteSpace(person.Name) ? person.Email : person.Name.Trim(),
                        GroupName = person.GroupName,
                        LeaderEmail = leader.Email,
                        LeaderName = leader.Email is null ? null : leader.Name,
                        Source = SourceCode(leader.Source),
                    };
                })
                .OrderBy(item => item.Name, StringComparer.InvariantCultureIgnoreCase)
                .ThenBy(item => item.GroupName, StringComparer.InvariantCultureIgnoreCase)
                .ToList();

            var distinct = items.DistinctBy(item => item.Email).ToList();

            var view = new LeadersViewDto
            {
                Title = title,
                Total = distinct.Count,
                WithLeader = distinct.Count(item => item.LeaderEmail is not null),
                WithoutLeader = distinct.Count(item => item.LeaderEmail is null),
                LeadersCount = distinct.Where(item => item.LeaderEmail is not null).Select(item => item.LeaderEmail!).Distinct().Count(),
                DirectoryUnavailable = distinct.Any(item => item.Source == LeadersConstants.Source.Unavailable),
                NotChecked = distinct.Any(item => item.Source == LeadersConstants.Source.NotChecked),
                People = items,
            };

            return ResponseDtoHelper.CreateSuccessResponseDto(view);
        }

        private static string SourceCode(LeaderSource source) => source switch
        {
            LeaderSource.DataLake => LeadersConstants.Source.DataLake,
            LeaderSource.Directory => LeadersConstants.Source.Directory,
            LeaderSource.Unavailable => LeadersConstants.Source.Unavailable,
            LeaderSource.NotChecked => LeadersConstants.Source.NotChecked,
            _ => LeadersConstants.Source.None,
        };
    }
}
```

### 1.7 `WebApp/Controllers/LeadersController.cs` (nuevo)

Solo lectura. Cada acción lleva su propio `try/catch`, como el resto de controladores.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.WebApp.Common;
using DOCCB.WebApp.Common.Helper;

namespace DOCCB.WebApp.Controllers
{
    /// <summary>
    /// "Ver líderes": cada persona de un grupo o de un curso con su líder. Solo lectura.
    /// La ruta es explícita (api/leaders) para que Angular la consuma tal cual.
    /// </summary>
    [ApiController]
    [Route("api/leaders")]
    [Authorize]
    public class LeadersController(ILeadersViewService leadersViewService) : ControllerBase
    {
        private readonly ILeadersViewService _leadersViewService = leadersViewService;

        /// <summary>GET api/leaders/groups/5: los integrantes del grupo y el líder de cada uno.</summary>
        [HttpGet("groups/{groupId:int}")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetForGroup([FromRoute] int groupId, CancellationToken ct)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _leadersViewService.GetForGroupAsync(groupId, ct);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = ApiResponseConstants.GetLeadersErrorMessage, error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = ApiResponseConstants.GetLeadersErrorMessage });
            }
        }

        /// <summary>GET api/leaders/courses/12: las personas asignadas al curso (con su grupo) y el líder de cada una.</summary>
        [HttpGet("courses/{courseId:int}")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetForCourse([FromRoute] int courseId, CancellationToken ct)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _leadersViewService.GetForCourseAsync(courseId, ct);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = ApiResponseConstants.GetLeadersErrorMessage, error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = ApiResponseConstants.GetLeadersErrorMessage });
            }
        }
    }
}
```

### 1.8 `DOCCB.Application/Features/CourseAlerts/Application/Services/CourseAlertCopyResolver.cs`

Aquí se hace que la **copia real** use la misma regla que el modal. Dos cambios: el constructor y el método `GetLeaderAsync`. El resto del archivo no cambia (los `using` de `Directory` quedan sin usar; puede quitarlos o dejarlos, compila igual).

**1. El constructor.** Ya no consulta el DataLake ni el directorio por su cuenta: pide la regla compartida.

**Antes**

```csharp
        IOrganizationDirectory organization,
        IGraphDirectoryService directory,
        ILogger<CourseAlertCopyResolver> logger) : ICourseAlertCopyResolver
    {
        private readonly IOrganizationDirectory _organization = organization;
        private readonly IGraphDirectoryService _directory = directory;
        private readonly ILogger<CourseAlertCopyResolver> _logger = logger;
```

**Después**

```csharp
        ILeaderLookup leaders,
        ILogger<CourseAlertCopyResolver> logger) : ICourseAlertCopyResolver
    {
        private readonly ILeaderLookup _leaders = leaders;
        private readonly ILogger<CourseAlertCopyResolver> _logger = logger;
```

**2. El método `GetLeaderAsync`** (todo el método se reemplaza). Si el directorio falla, `LeaderLookup` ya lo maneja: el correo a la persona sale igual, solo sin la copia al líder (igual que antes).

**Antes**

```csharp
        /// <summary>El líder según el DataLake y, si no aparece, según Entra ID.</summary>
        private async Task<string?> GetLeaderAsync(string userEmail, CancellationToken ct)
        {
            var people = await _organization.FindByEmailsAsync([userEmail], ct);
            if (people.Values.FirstOrDefault()?.LeaderEmail is { } fromDataLake)
            {
                return fromDataLake;
            }

            try
            {
                return (await _directory.GetManagerAsync(userEmail, ct))?.Email;
            }
            catch (DirectoryUnavailableException ex)
            {
                // El correo a la persona igual sale; solo sin la copia al líder.
                _logger.LogWarning(ex, "No se pudo consultar el líder de {User}.", userEmail);
                return null;
            }
        }
```

**Después**

```csharp
        /// <summary>El líder de la persona: el DataLake y, si no aparece, el directorio activo (ver LeaderLookup).</summary>
        private async Task<string?> GetLeaderAsync(string userEmail, CancellationToken ct)
        {
            var found = await _leaders.FindAsync([userEmail], ct);
            return found.Values.FirstOrDefault()?.Email;
        }
```

> **Si ya aplicó antes la guía de gerencia/dirección** y su `CourseAlertCopyResolver` conserva el parámetro `IOrganizationDirectory organization` (porque lo usa para gerencia/dirección), **no lo quite**: cambie solo `IGraphDirectoryService directory` por `ILeaderLookup leaders` y reemplace `GetLeaderAsync` como arriba. Si algo más en su versión usa `_directory`, déjelo también.

### 1.9 `DOCCB.Application/ApplicationServiceRegistration.cs`

Junto al registro del resolver:

**Antes**

```csharp
            services.AddScoped<ICourseAlertCopyResolver, CourseAlertCopyResolver>();
```

**Después**

```csharp
            services.AddScoped<ICourseAlertCopyResolver, CourseAlertCopyResolver>();
            services.AddScoped<ILeaderLookup, LeaderLookup>();
            services.AddScoped<ILeadersViewService, LeadersViewService>();
```

### 1.10 `WebApp/Common/ResponseConstants/ApiResponseConstants.cs`

Debajo de `RunCourseAlertsErrorMessage`:

**Antes**

```csharp
        public const string RunCourseAlertsErrorMessage = "No se pudieron procesar las alertas de cursos.";
```

**Después**

```csharp
        public const string RunCourseAlertsErrorMessage = "No se pudieron procesar las alertas de cursos.";
        public const string GetLeadersErrorMessage = "No se pudieron cargar los líderes.";
```

### 1.11 Pruebas (opcional) `DOCCB.Infraestructure.Tests/Features/CourseAlerts/`

Cuatro archivos nuevos. Usan xUnit y fakes escritos a mano: **no llaman al DataLake, a Microsoft Graph ni envían correos**. Cubren, entre otras cosas: DataLake primero y directorio solo para quien no tiene líder; que **nunca se consulta más de 6 a la vez**; el tope de 300; que la memoria recuerda incluso «no tiene líder» y **no recuerda las fallas**; que nadie es su propio líder; y que la copia real (`CourseAlertCopyResolver`) agrega al líder solo si «Su líder» está activado, no se copia a sí misma y sigue funcionando si el directorio cae.


#### 1.11.1 `DOCCB.Infraestructure.Tests/Features/CourseAlerts/LeaderFakes.cs` (nuevo)

Los dos fakes que comparten las pruebas (el DataLake y el directorio activo).

```csharp
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.Directory.Application.DTOs;
using DOCCB.Application.Features.Directory.Application.Exceptions;
using DOCCB.Application.Features.Directory.Application.Interfaces;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts;

/// <summary>El maestro de empleados del DataLake, con las personas que se le den. Vacío = DataLake apagado.</summary>
internal sealed class FakeOrganizationDirectory(params OrganizationPerson[] people) : IOrganizationDirectory
{
    public int Calls { get; private set; }

    public Task<IReadOnlyDictionary<string, OrganizationPerson>> FindByEmailsAsync(IReadOnlyCollection<string> emails, CancellationToken ct)
    {
        Calls++;
        IReadOnlyDictionary<string, OrganizationPerson> found = people
            .Where(person => emails.Contains(person.Email, StringComparer.OrdinalIgnoreCase))
            .ToDictionary(person => person.Email, StringComparer.OrdinalIgnoreCase);
        return Task.FromResult(found);
    }

    public static OrganizationPerson Person(string email, string name, string? leaderEmail = null) =>
        new(email, name, leaderEmail, ManagementName: null, DirectionName: null);
}

/// <summary>El directorio activo (Entra ID): solo responde "¿quién es el líder de...?". Nunca llama a Microsoft.</summary>
internal sealed class FakeManagerDirectory : IGraphDirectoryService
{
    private readonly Dictionary<string, DirectoryUser?> _managers = new(StringComparer.OrdinalIgnoreCase);
    private readonly HashSet<string> _down = new(StringComparer.OrdinalIgnoreCase);
    private readonly List<string> _calls = [];
    private int _running;
    private int _maxRunning;

    /// <summary>Cuánto tarda cada consulta (para probar cuántas se hacen a la vez).</summary>
    public TimeSpan Delay { get; set; } = TimeSpan.Zero;

    public IReadOnlyList<string> Calls
    {
        get
        {
            lock (_calls)
            {
                return [.. _calls];
            }
        }
    }

    /// <summary>La mayor cantidad de consultas que estuvieron en curso al mismo tiempo.</summary>
    public int MaxConcurrent => _maxRunning;

    public FakeManagerDirectory ManagerOf(string email, string managerEmail, string managerName)
    {
        _managers[email] = Boss(managerEmail, managerName);
        return this;
    }

    public FakeManagerDirectory NoManager(string email)
    {
        _managers[email] = null;
        return this;
    }

    public FakeManagerDirectory Down(string email)
    {
        _down.Add(email);
        return this;
    }

    public static DirectoryUser Boss(string email, string name) => new(email, name, "Jefe", Guid.NewGuid(), true);

    public async Task<DirectoryUser?> GetManagerAsync(string email, CancellationToken ct)
    {
        lock (_calls)
        {
            _calls.Add(email);
        }

        var running = Interlocked.Increment(ref _running);
        int seen;
        while (running > (seen = Volatile.Read(ref _maxRunning)))
        {
            Interlocked.CompareExchange(ref _maxRunning, running, seen);
        }

        try
        {
            if (Delay > TimeSpan.Zero)
            {
                await Task.Delay(Delay, ct);
            }

            if (_down.Contains(email))
            {
                throw new DirectoryUnavailableException(new InvalidOperationException("Graph no respondió."));
            }

            return _managers.GetValueOrDefault(email);
        }
        finally
        {
            Interlocked.Decrement(ref _running);
        }
    }

    public Task<IReadOnlyDictionary<string, DirectoryUser>> FindByEmailsAsync(IReadOnlyCollection<string> emails, CancellationToken ct) =>
        throw new NotSupportedException();

    public Task<DirectoryTeam> GetTeamAsync(Guid managerId, bool includeAllLevels, int maxMembers, CancellationToken ct) =>
        throw new NotSupportedException();

    public Task<IReadOnlyList<DirectoryUser>> SearchAsync(string term, int top, CancellationToken ct) =>
        throw new NotSupportedException();

    public Task<IReadOnlyDictionary<Guid, DirectoryUser>> GetByIdsAsync(IReadOnlyCollection<Guid> ids, CancellationToken ct) =>
        throw new NotSupportedException();
}
```

#### 1.11.2 `DOCCB.Infraestructure.Tests/Features/CourseAlerts/LeaderLookupTests.cs` (nuevo)

```csharp
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Logging.Abstractions;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.CourseAlerts.Application.Services;
using Xunit;
using static DOCCB.Infraestructure.Tests.Features.CourseAlerts.FakeOrganizationDirectory;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts;

/// <summary>
/// Quién es el líder de cada persona: primero el DataLake y, si no hay líder allí, el directorio activo.
/// Es la regla que usan la copia "Su líder" y la pantalla "Ver líderes".
/// </summary>
public sealed class LeaderLookupTests
{
    private static LeaderLookup Create(FakeOrganizationDirectory organization, FakeManagerDirectory directory, IMemoryCache? cache = null) =>
        new(organization, directory, cache ?? new MemoryCache(new MemoryCacheOptions()), NullLogger<LeaderLookup>.Instance);

    // ── DataLake primero ─────────────────────────────────────────────

    [Fact]
    public async Task DataLakeLeader_Wins_AndTheDirectoryIsNotAsked()
    {
        var organization = new FakeOrganizationDirectory(Person("ana@empresa.com", "Ana", leaderEmail: "luis@empresa.com"));
        var directory = new FakeManagerDirectory().ManagerOf("ana@empresa.com", "otro@empresa.com", "Otro");

        var found = await Create(organization, directory).FindAsync(["ana@empresa.com"], default);

        var leader = found["ana@empresa.com"];
        Assert.Equal("luis@empresa.com", leader.Email);
        Assert.Equal(LeaderSource.DataLake, leader.Source);
        Assert.Empty(directory.Calls);
    }

    [Fact]
    public async Task DataLakeLeader_TakesTheNameFromTheMaster_WhenTheLeaderIsThereToo()
    {
        var organization = new FakeOrganizationDirectory(
            Person("ana@empresa.com", "Ana", leaderEmail: "luis@empresa.com"),
            Person("luis@empresa.com", "Luis Gómez"));

        var found = await Create(organization, new FakeManagerDirectory()).FindAsync(["ana@empresa.com"], default);

        Assert.Equal("Luis Gómez", found["ana@empresa.com"].Name);
    }

    [Fact]
    public async Task DataLakeLeader_WithoutRecordOfHisOwn_HasNoName()
    {
        var organization = new FakeOrganizationDirectory(Person("ana@empresa.com", "Ana", leaderEmail: "luis@empresa.com"));

        var found = await Create(organization, new FakeManagerDirectory()).FindAsync(["ana@empresa.com"], default);

        Assert.Equal("luis@empresa.com", found["ana@empresa.com"].Email);
        Assert.Null(found["ana@empresa.com"].Name);
    }

    // ── Directorio activo cuando el DataLake no trae líder ────────────

    [Fact]
    public async Task WithoutDataLakeLeader_TheDirectoryAnswers()
    {
        var organization = new FakeOrganizationDirectory(Person("ana@empresa.com", "Ana"));
        var directory = new FakeManagerDirectory().ManagerOf("ana@empresa.com", "Marta@Empresa.com", "Marta Ruiz");

        var found = await Create(organization, directory).FindAsync(["ana@empresa.com"], default);

        var leader = found["ana@empresa.com"];
        Assert.Equal(LeaderSource.Directory, leader.Source);
        Assert.Equal("Marta@Empresa.com", leader.Email);
        Assert.Equal("Marta Ruiz", leader.Name);
    }

    [Fact]
    public async Task DataLakeOff_EveryoneGoesToTheDirectory()
    {
        var directory = new FakeManagerDirectory()
            .ManagerOf("ana@empresa.com", "marta@empresa.com", "Marta")
            .ManagerOf("juan@empresa.com", "marta@empresa.com", "Marta");

        var found = await Create(new FakeOrganizationDirectory(), directory).FindAsync(["ana@empresa.com", "juan@empresa.com"], default);

        Assert.All(found.Values, leader => Assert.Equal(LeaderSource.Directory, leader.Source));
        Assert.Equal(2, directory.Calls.Count);
    }

    [Fact]
    public async Task NoLeaderAnywhere_IsNone()
    {
        var organization = new FakeOrganizationDirectory(Person("ana@empresa.com", "Ana"));
        var directory = new FakeManagerDirectory().NoManager("ana@empresa.com");

        var found = await Create(organization, directory).FindAsync(["ana@empresa.com"], default);

        Assert.Equal(new PersonLeader(null, null, LeaderSource.None), found["ana@empresa.com"]);
    }

    [Fact]
    public async Task TheOwnEmailIsNeverTheLeader()
    {
        // El DataLake la apunta a sí misma (por ejemplo, la presidencia) y el directorio también.
        var organization = new FakeOrganizationDirectory(Person("ana@empresa.com", "Ana", leaderEmail: "ANA@empresa.com"));
        var directory = new FakeManagerDirectory().ManagerOf("ana@empresa.com", "ana@empresa.com", "Ana");

        var found = await Create(organization, directory).FindAsync(["ana@empresa.com"], default);

        Assert.Equal(LeaderSource.None, found["ana@empresa.com"].Source);
        Assert.Null(found["ana@empresa.com"].Email);
    }

    // ── Cuando el directorio falla ────────────────────────────────────

    [Fact]
    public async Task DirectoryDown_IsUnavailable_AndTheOthersAreStillResolved()
    {
        var organization = new FakeOrganizationDirectory(Person("luis@empresa.com", "Luis", leaderEmail: "jefe@empresa.com"));
        var directory = new FakeManagerDirectory().Down("ana@empresa.com").ManagerOf("juan@empresa.com", "marta@empresa.com", "Marta");

        var found = await Create(organization, directory).FindAsync(["ana@empresa.com", "luis@empresa.com", "juan@empresa.com"], default);

        Assert.Equal(LeaderSource.Unavailable, found["ana@empresa.com"].Source);
        Assert.Null(found["ana@empresa.com"].Email);
        Assert.Equal(LeaderSource.DataLake, found["luis@empresa.com"].Source);
        Assert.Equal(LeaderSource.Directory, found["juan@empresa.com"].Source);
    }

    [Fact]
    public async Task AFailure_IsNotRemembered_TheNextRequestTriesAgain()
    {
        var directory = new FakeManagerDirectory().Down("ana@empresa.com");
        var lookup = Create(new FakeOrganizationDirectory(), directory);

        await lookup.FindAsync(["ana@empresa.com"], default);
        await lookup.FindAsync(["ana@empresa.com"], default);

        Assert.Equal(2, directory.Calls.Count);
    }

    // ── Memoria ───────────────────────────────────────────────────────

    [Fact]
    public async Task DirectoryAnswers_AreRemembered_IncludingNoLeader()
    {
        var directory = new FakeManagerDirectory().ManagerOf("ana@empresa.com", "marta@empresa.com", "Marta").NoManager("juan@empresa.com");
        var lookup = Create(new FakeOrganizationDirectory(), directory);

        await lookup.FindAsync(["ana@empresa.com", "juan@empresa.com"], default);
        var again = await lookup.FindAsync(["ana@empresa.com", "juan@empresa.com"], default);

        Assert.Equal(2, directory.Calls.Count);
        Assert.Equal("marta@empresa.com", again["ana@empresa.com"].Email);
        Assert.Equal(LeaderSource.None, again["juan@empresa.com"].Source);
    }

    // ── Correos ───────────────────────────────────────────────────────

    [Fact]
    public async Task Emails_AreNormalized_AndAskedOnlyOnce()
    {
        var directory = new FakeManagerDirectory().ManagerOf("ana@empresa.com", "marta@empresa.com", "Marta");

        var found = await Create(new FakeOrganizationDirectory(), directory)
            .FindAsync([" ANA@empresa.com ", "ana@empresa.com", "", "   "], default);

        Assert.Single(found);
        Assert.Equal("marta@empresa.com", found["ana@empresa.com"].Email);
        Assert.Single(directory.Calls);
    }

    [Fact]
    public async Task EveryRequestedEmail_HasAnEntry()
    {
        var found = await Create(new FakeOrganizationDirectory(), new FakeManagerDirectory())
            .FindAsync(["ana@empresa.com", "juan@empresa.com"], default);

        Assert.Equal(2, found.Count);
        Assert.All(found.Values, leader => Assert.Equal(LeaderSource.None, leader.Source));
    }

    [Fact]
    public async Task NothingRequested_AsksNobody()
    {
        var organization = new FakeOrganizationDirectory();
        var directory = new FakeManagerDirectory();

        var found = await Create(organization, directory).FindAsync([], default);

        Assert.Empty(found);
        Assert.Equal(0, organization.Calls);
        Assert.Empty(directory.Calls);
    }

    // ── Límites ───────────────────────────────────────────────────────

    [Fact]
    public async Task TheDirectory_IsAskedFewAtATime()
    {
        var directory = new FakeManagerDirectory { Delay = TimeSpan.FromMilliseconds(15) };
        var emails = Enumerable.Range(1, 40).Select(n => $"persona{n}@empresa.com").ToList();

        await Create(new FakeOrganizationDirectory(), directory).FindAsync(emails, default);

        Assert.Equal(40, directory.Calls.Count);
        Assert.InRange(directory.MaxConcurrent, 2, LeaderLookup.DirectoryParallelism);
    }

    [Fact]
    public async Task PastTheCap_TheRestIsNotChecked()
    {
        var directory = new FakeManagerDirectory();
        var emails = Enumerable.Range(1, LeaderLookup.MaxDirectoryLookups + 5).Select(n => $"persona{n}@empresa.com").ToList();

        var found = await Create(new FakeOrganizationDirectory(), directory).FindAsync(emails, default);

        Assert.Equal(LeaderLookup.MaxDirectoryLookups, directory.Calls.Count);
        Assert.Equal(5, found.Values.Count(leader => leader.Source == LeaderSource.NotChecked));
        Assert.Equal(LeaderLookup.MaxDirectoryLookups, found.Values.Count(leader => leader.Source == LeaderSource.None));
    }
}
```

#### 1.11.3 `DOCCB.Infraestructure.Tests/Features/CourseAlerts/CourseAlertCopyResolverTests.cs` (nuevo)

```csharp
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Logging.Abstractions;
using DOCCB.Application.Features.CourseAlerts.Application.Services;
using Xunit;
using static DOCCB.Application.Features.CourseAlerts.Application.Helpers.CourseAlertSettingsRules;
using static DOCCB.Infraestructure.Tests.Features.CourseAlerts.FakeOrganizationDirectory;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts;

/// <summary>La copia de una alerta: "Su líder" (DataLake y, si no, directorio activo) más los correos fijos, sin la persona misma.</summary>
public sealed class CourseAlertCopyResolverTests
{
    private static CourseAlertCopyResolver Create(FakeOrganizationDirectory organization, FakeManagerDirectory directory) =>
        new(new LeaderLookup(organization, directory, new MemoryCache(new MemoryCacheOptions()), NullLogger<LeaderLookup>.Instance),
            NullLogger<CourseAlertCopyResolver>.Instance);

    private static CourseAlertRecipients Copy(bool leader = false, params string[] emails) => new(leader, false, false, emails);

    [Fact]
    public async Task Leader_FromTheDataLake_IsCopied()
    {
        var organization = new FakeOrganizationDirectory(Person("ana@empresa.com", "Ana", leaderEmail: "Luis@Empresa.com"));

        var copies = await Create(organization, new FakeManagerDirectory()).ResolveAsync(Copy(leader: true), "ana@empresa.com", default);

        Assert.Equal(["luis@empresa.com"], copies);
    }

    [Fact]
    public async Task Leader_FromTheDirectory_IsCopied_WhenTheDataLakeHasNone()
    {
        var directory = new FakeManagerDirectory().ManagerOf("ana@empresa.com", "marta@empresa.com", "Marta");

        var copies = await Create(new FakeOrganizationDirectory(), directory).ResolveAsync(Copy(leader: true), "ana@empresa.com", default);

        Assert.Equal(["marta@empresa.com"], copies);
    }

    [Fact]
    public async Task LeaderOff_NobodyIsAsked()
    {
        var directory = new FakeManagerDirectory();

        var copies = await Create(new FakeOrganizationDirectory(), directory).ResolveAsync(Copy(leader: false), "ana@empresa.com", default);

        Assert.Empty(copies);
        Assert.Empty(directory.Calls);
    }

    [Fact]
    public async Task FixedEmails_AndLeader_AreCopied_WithoutRepeatsOrThePersonHerself()
    {
        var organization = new FakeOrganizationDirectory(Person("ana@empresa.com", "Ana", leaderEmail: "luis@empresa.com"));

        var copies = await Create(organization, new FakeManagerDirectory())
            .ResolveAsync(Copy(true, "LUIS@empresa.com", " rrhh@empresa.com ", "ana@empresa.com"), "ana@empresa.com", default);

        Assert.Equal(["luis@empresa.com", "rrhh@empresa.com"], copies.OrderBy(email => email));
    }

    [Fact]
    public async Task DirectoryDown_TheFixedEmailsStillGo_WithoutLeader()
    {
        var directory = new FakeManagerDirectory().Down("ana@empresa.com");

        var copies = await Create(new FakeOrganizationDirectory(), directory)
            .ResolveAsync(Copy(true, "rrhh@empresa.com"), "ana@empresa.com", default);

        Assert.Equal(["rrhh@empresa.com"], copies);
    }

    [Fact]
    public async Task PersonWithoutLeader_GetsOnlyTheFixedEmails()
    {
        var directory = new FakeManagerDirectory().NoManager("ana@empresa.com");

        var copies = await Create(new FakeOrganizationDirectory(), directory)
            .ResolveAsync(Copy(true, "rrhh@empresa.com"), "ana@empresa.com", default);

        Assert.Equal(["rrhh@empresa.com"], copies);
    }
}
```

#### 1.11.4 `DOCCB.Infraestructure.Tests/Features/CourseAlerts/LeadersViewServiceTests.cs` (nuevo)

```csharp
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.CourseAlerts.Application.Constants;
using DOCCB.Application.Features.CourseAlerts.Application.Dtos;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.CourseAlerts.Application.Services;
using DOCCB.Application.Features.Courses.Application.DTOs;
using DOCCB.Application.Features.UserGroups.Application.DTOs;
using DOCCB.Domain.Entities;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts;

/// <summary>"Ver líderes": cada persona de un grupo o de un curso con su líder y de dónde salió.</summary>
public sealed class LeadersViewServiceTests
{
    private static readonly PersonLeader None = new(null, null, LeaderSource.None);

    private static PersonLeader FromDataLake(string email, string? name = null) => new(email, name, LeaderSource.DataLake);

    private static LeadersViewService Create(
        UserGroupDetailDto? group = null,
        ResultsPersonRow[]? coursePeople = null,
        CourseEmailAssignmentRow[]? assignments = null,
        Dictionary<string, PersonLeader>? leaders = null,
        FakeCompletions? completions = null,
        TimeProvider? time = null) =>
        new(new FakeGroups(group),
            completions ?? new FakeCompletions(coursePeople ?? []),
            new FakeQueue(assignments ?? []),
            new FakeLeaders(leaders ?? []),
            time ?? new FixedTime(new DateTimeOffset(2026, 12, 14, 15, 0, 0, TimeSpan.Zero)));

    private static GroupMemberDto Member(string email, string name) => new() { Email = email, DisplayName = name };

    private static UserGroupDetailDto Group(string name, params GroupMemberDto[] members) =>
        new() { GroupId = 7, Name = name, Members = [.. members] };

    private static ResultsPersonRow Row(int assignmentId, string name, string email) =>
        new(assignmentId, name, email, Completed: false, IsOverdue: false, CompletedDate: null, Management: null);

    // ── Grupo ─────────────────────────────────────────────────────────

    [Fact]
    public async Task Group_ShowsEveryMemberWithTheirLeader()
    {
        var service = Create(
            Group("Compensación", Member("juan@empresa.com", "Juan Pérez"), Member("ana@empresa.com", "Ana Gómez")),
            leaders: new()
            {
                ["ana@empresa.com"] = FromDataLake("luis@empresa.com", "Luis Rojas"),
                ["juan@empresa.com"] = None,
            });

        var response = await service.GetForGroupAsync(7);

        Assert.False(response.HasError);
        var view = response.Response!;
        Assert.Equal("Compensación", view.Title);
        Assert.Equal([2, 1, 1, 1], [view.Total, view.WithLeader, view.WithoutLeader, view.LeadersCount]);

        // Ordenados por nombre.
        Assert.Equal(["Ana Gómez", "Juan Pérez"], view.People.Select(p => p.Name));

        var ana = view.People[0];
        Assert.Equal("luis@empresa.com", ana.LeaderEmail);
        Assert.Equal("Luis Rojas", ana.LeaderName);
        Assert.Equal(LeadersConstants.Source.DataLake, ana.Source);
        Assert.Null(ana.GroupName);

        var juan = view.People[1];
        Assert.Null(juan.LeaderEmail);
        Assert.Null(juan.LeaderName);
        Assert.Equal(LeadersConstants.Source.None, juan.Source);
    }

    [Fact]
    public async Task Group_CountsEachLeaderOnce()
    {
        var service = Create(
            Group("G", Member("a@empresa.com", "A"), Member("b@empresa.com", "B"), Member("c@empresa.com", "C")),
            leaders: new()
            {
                ["a@empresa.com"] = FromDataLake("jefe1@empresa.com"),
                ["b@empresa.com"] = FromDataLake("jefe1@empresa.com"),
                ["c@empresa.com"] = FromDataLake("jefe2@empresa.com"),
            });

        var view = (await service.GetForGroupAsync(7)).Response!;

        Assert.Equal(3, view.WithLeader);
        Assert.Equal(2, view.LeadersCount);
    }

    [Fact]
    public async Task UnknownGroup_IsAnError()
    {
        var response = await Create(group: null).GetForGroupAsync(99);

        Assert.True(response.HasError);
        Assert.Contains(LeadersConstants.GroupNotFound, response.Errors!);
    }

    [Fact]
    public async Task EmptyGroup_IsAnEmptyView()
    {
        var view = (await Create(Group("Vacío")).GetForGroupAsync(7)).Response!;

        Assert.Equal(0, view.Total);
        Assert.Empty(view.People);
    }

    [Fact]
    public async Task Members_AreCleaned_BlankEmailsAreSkipped_BlankNamesUseTheEmail()
    {
        var service = Create(Group("G", Member("  ANA@Empresa.com ", " "), Member(" ", "Sin correo")));

        var view = (await service.GetForGroupAsync(7)).Response!;

        var only = Assert.Single(view.People);
        Assert.Equal("ana@empresa.com", only.Email);
        Assert.Equal("ana@empresa.com", only.Name);
    }

    [Fact]
    public async Task DirectoryProblems_AreFlagged_SoNoOneThinksTheyHaveNoLeader()
    {
        var service = Create(
            Group("G", Member("a@empresa.com", "A"), Member("b@empresa.com", "B"), Member("c@empresa.com", "C")),
            leaders: new()
            {
                ["a@empresa.com"] = new PersonLeader(null, null, LeaderSource.Unavailable),
                ["b@empresa.com"] = new PersonLeader(null, null, LeaderSource.NotChecked),
                ["c@empresa.com"] = new PersonLeader("jefe@empresa.com", "Jefe", LeaderSource.Directory),
            });

        var view = (await service.GetForGroupAsync(7)).Response!;

        Assert.True(view.DirectoryUnavailable);
        Assert.True(view.NotChecked);
        Assert.Equal(LeadersConstants.Source.Directory, view.People.Single(p => p.Email == "c@empresa.com").Source);
        Assert.Equal(LeadersConstants.Source.Unavailable, view.People.Single(p => p.Email == "a@empresa.com").Source);
        Assert.Equal(LeadersConstants.Source.NotChecked, view.People.Single(p => p.Email == "b@empresa.com").Source);
    }

    [Fact]
    public async Task WithoutProblems_NothingIsFlagged()
    {
        var view = (await Create(Group("G", Member("a@empresa.com", "A"))).GetForGroupAsync(7)).Response!;

        Assert.False(view.DirectoryUnavailable);
        Assert.False(view.NotChecked);
    }

    // ── Curso ─────────────────────────────────────────────────────────

    [Fact]
    public async Task Course_PeopleCarryTheirGroupName()
    {
        var service = Create(
            coursePeople: [Row(1, "Ana", "ana@empresa.com"), Row(2, "Juan", "juan@empresa.com"), Row(3, "Eva", "eva@empresa.com"), Row(9, "Zoe", "zoe@empresa.com")],
            assignments:
            [
                new CourseEmailAssignmentRow(1, "Compensación", new DateOnly(2026, 12, 30)),
                new CourseEmailAssignmentRow(2, "Nómina", new DateOnly(2026, 12, 30)),
                new CourseEmailAssignmentRow(3, null, new DateOnly(2026, 12, 30)),
            ]);

        var view = (await service.GetForCourseAsync(12)).Response!;

        Assert.Equal(string.Empty, view.Title);
        Assert.Equal("Compensación", view.People.Single(p => p.Email == "ana@empresa.com").GroupName);
        Assert.Equal("Nómina", view.People.Single(p => p.Email == "juan@empresa.com").GroupName);
        Assert.Equal("Grupo sin nombre", view.People.Single(p => p.Email == "eva@empresa.com").GroupName);
        Assert.Equal("Grupo sin nombre", view.People.Single(p => p.Email == "zoe@empresa.com").GroupName);
    }

    [Fact]
    public async Task Course_PersonInTwoGroups_AppearsTwice_ButCountsOnce()
    {
        var service = Create(
            coursePeople: [Row(1, "Ana", "ana@empresa.com"), Row(2, "Ana", "ana@empresa.com")],
            assignments: [new CourseEmailAssignmentRow(1, "A", new DateOnly(2026, 12, 30)), new CourseEmailAssignmentRow(2, "B", new DateOnly(2026, 12, 30))],
            leaders: new() { ["ana@empresa.com"] = FromDataLake("luis@empresa.com") });

        var view = (await service.GetForCourseAsync(12)).Response!;

        Assert.Equal(2, view.People.Count);
        Assert.Equal([1, 1, 1], [view.Total, view.WithLeader, view.LeadersCount]);
    }

    [Fact]
    public async Task CourseWithoutPeople_IsAnEmptyView_NotAnError()
    {
        var response = await Create().GetForCourseAsync(12);

        Assert.False(response.HasError);
        Assert.Equal(0, response.Response!.Total);
    }

    [Fact]
    public async Task Course_UsesTheBusinessDayOfColombia()
    {
        // 03:00 UTC del 14 de diciembre = 22:00 del 13 en Colombia.
        var completions = new FakeCompletions();
        var service = Create(completions: completions, time: new FixedTime(new DateTimeOffset(2026, 12, 14, 3, 0, 0, TimeSpan.Zero)));

        await service.GetForCourseAsync(12);

        Assert.Equal(new DateOnly(2026, 12, 13), completions.Today);
    }

    // ── Fakes ─────────────────────────────────────────────────────────

    private sealed class FixedTime(DateTimeOffset now) : TimeProvider
    {
        public override DateTimeOffset GetUtcNow() => now;
    }

    private sealed class FakeLeaders(Dictionary<string, PersonLeader> leaders) : ILeaderLookup
    {
        public Task<IReadOnlyDictionary<string, PersonLeader>> FindAsync(IReadOnlyCollection<string> emails, CancellationToken ct)
        {
            IReadOnlyDictionary<string, PersonLeader> found = emails.ToDictionary(
                email => email, email => leaders.GetValueOrDefault(email) ?? new PersonLeader(null, null, LeaderSource.None), StringComparer.OrdinalIgnoreCase);
            return Task.FromResult(found);
        }
    }

    private sealed class FakeGroups(UserGroupDetailDto? detail) : IUserGroupRepository
    {
        public Task<UserGroupDetailDto?> GetDetailAsync(int groupId, CancellationToken ct) => Task.FromResult(detail);

        public Task<List<UserGroupDropdownItemDto>> GetDropdownAsync(CancellationToken ct) => throw new NotSupportedException();
        public Task<UserGroupPageDto> GetPageAsync(UserGroupListQuery query, CancellationToken ct) => throw new NotSupportedException();
        public Task<bool> NameExistsAsync(string name, int? excludeGroupId, CancellationToken ct) => throw new NotSupportedException();
        public Task<UserGroup?> GetForUpdateAsync(int groupId, CancellationToken ct) => throw new NotSupportedException();
        public void Add(UserGroup group) => throw new NotSupportedException();
        public void Remove<TEntity>(TEntity entity) where TEntity : class => throw new NotSupportedException();
        public Task SaveChangesAsync(CancellationToken ct) => throw new NotSupportedException();
    }

    private sealed class FakeQueue(CourseEmailAssignmentRow[] assignments) : ICourseEmailQueueRepository
    {
        public Task<IReadOnlyList<CourseEmailAssignmentRow>> GetAssignmentsAsync(int courseId, CancellationToken ct) =>
            Task.FromResult<IReadOnlyList<CourseEmailAssignmentRow>>(assignments);

        public Task<CourseEmailQueueItem?> ClaimNextAsync(DateTime now, DateTime lockedUntil, CancellationToken ct) => throw new NotSupportedException();
        public Task MarkSentAsync(long id, DateTime now, CancellationToken ct) => throw new NotSupportedException();
        public Task MarkSkippedAsync(long id, string reason, DateTime now, CancellationToken ct) => throw new NotSupportedException();
        public Task MarkRetryAsync(long id, DateTime nextAttempt, string error, CancellationToken ct) => throw new NotSupportedException();
        public Task MarkFailedAsync(long id, string error, DateTime now, CancellationToken ct) => throw new NotSupportedException();
        public Task<int> DeleteProcessedBeforeAsync(DateTime before, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<int>> GetPendingAssignmentUserIdsAsync(IReadOnlyCollection<int> assignmentIds, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<CourseEmailCountRow>> CountByAssignmentAsync(int courseId, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<CourseEmailFailedItemDto>> GetFailedAsync(int courseId, int take, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<CourseEmailActivityDto>> GetActiveCoursesAsync(CancellationToken ct) => throw new NotSupportedException();
        public Task<int> CountPendingAsync(CancellationToken ct) => throw new NotSupportedException();
        public Task<int> RetryFailedAsync(int courseId, DateTime now, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlySet<string>> GetExistingKeysAsync(IReadOnlyCollection<string> keys, CancellationToken ct) => throw new NotSupportedException();
        public Task<int> EnqueueAsync(IReadOnlyCollection<CourseEmailQueueItem> items, CancellationToken ct) => throw new NotSupportedException();
    }

    internal sealed class FakeCompletions(params ResultsPersonRow[] people) : ICourseCompletionRepository
    {
        public DateOnly? Today { get; private set; }

        public Task<IReadOnlyList<ResultsPersonRow>> GetResultsPeopleAsync(int courseId, DateOnly today, CancellationToken ct)
        {
            Today = today;
            return Task.FromResult<IReadOnlyList<ResultsPersonRow>>(people);
        }

        public Task<IReadOnlyList<AssignmentUserRow>> GetMyAssignmentsAsync(int userId, CancellationToken ct) => throw new NotSupportedException();
        public Task<AssignmentUserRow?> GetAssignmentUserAsync(int assignmentUserId, CancellationToken ct) => throw new NotSupportedException();
        public Task<bool> TryCompleteAsync(CourseAssignmentCompletion completion, CourseRating rating, CancellationToken ct) => throw new NotSupportedException();
        public Task<CourseProgressDto?> GetProgressAsync(int courseId, DateOnly today, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<RatingBucket>> GetRatingBucketsAsync(int courseId, CancellationToken ct) => throw new NotSupportedException();
        public Task<AssignedUsersPageDto> GetAssignmentUsersAsync(int courseId, int assignmentId, AssignedUsersQuery query, DateOnly today, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<string>> GetRequiredQuestionsAsync(int courseId, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<string>> GetRatingCommentsAsync(int courseId, int take, CancellationToken ct) => throw new NotSupportedException();
        public Task<(IReadOnlyList<AnonymousResponseRow> Items, int Total)> GetResponsesAsync(int courseId, int? assignmentId, bool withComments, int skip, int take, CancellationToken ct) => throw new NotSupportedException();
    }
}
```

### 1.12 Probar el API

1. `dotnet build` y `dotnet test` (con las pruebas opcionales).
2. En Swagger (con su sesión): `GET /api/leaders/groups/{id}` con el id de un grupo de usuarios. Debe responder así (ejemplo):

```json
{
  "hasError": false,
  "errors": [],
  "response": {
    "title": "Brigada de emergencias",
    "total": 2,
    "withLeader": 1,
    "withoutLeader": 1,
    "leadersCount": 1,
    "directoryUnavailable": false,
    "notChecked": false,
    "people": [
      { "email": "ana@ejemplo.com", "name": "Ana María Pérez", "groupName": null,
        "leaderEmail": "juan.jefe@ejemplo.com", "leaderName": "Juan Carlos Jefe Ramírez", "source": "DATA_LAKE" },
      { "email": "beto@ejemplo.com", "name": "Beto Gómez", "groupName": null,
        "leaderEmail": null, "leaderName": null, "source": "NONE" }
    ]
  }
}
```

3. `GET /api/leaders/courses/{id}` con el id de un curso que tenga grupos asignados: igual, pero `title` va vacío y cada persona trae su `groupName`.
4. Un id de grupo que no existe responde con `hasError: true` y el mensaje «El grupo no existe o fue eliminado.»

---

## Parte 2. Angular

Nada que instalar (usa `@angular/cdk/menu`, que el proyecto ya tiene).

| Archivo | Acción |
|---|---|
| `src/app/features/leaders/domain/leaders.model.ts` | Nuevo |
| `src/app/features/leaders/domain/leaders.repository.ts` | Nuevo |
| `src/app/features/leaders/infraestructure/leaders.dto.ts` | Nuevo |
| `src/app/features/leaders/infraestructure/leaders.mapper.ts` | Nuevo |
| `src/app/features/leaders/infraestructure/leaders.service.ts` | Nuevo |
| `src/app/features/leaders/infraestructure/leaders.providers.ts` | Nuevo |
| `src/app/features/leaders/application/leaders.facade.ts` | Nuevo |
| `src/app/features/leaders/presentation/leaders-modal/leaders-modal.component.{ts,html,scss}` | Nuevo (3 archivos) |
| `src/app/features/user-groups/presentation/user-groups-list-page/user-groups-list.page.{ts,html,scss}` | Cambios |
| `src/app/features/course-alerts/presentation/course-alerts-course-page/course-alerts-course.page.{ts,html}` | Cambios |
| `src/styles.scss` | 1 regla al final |
| 4 archivos `*.spec.ts` | Nuevos (opcional) |


### 2.1 `src/app/features/leaders/domain/leaders.model.ts` (nuevo)

El modelo, los textos de cada origen (`LEADER_SOURCE_VIEW`: etiqueta, ícono y ayuda) y las funciones puras de búsqueda y de agrupar por líder.

```ts
/** De dónde salió el líder (los mismos códigos del API). */
export type LeaderSource = 'DATA_LAKE' | 'DIRECTORY' | 'NONE' | 'UNAVAILABLE' | 'NOT_CHECKED';

/** Qué se consulta: los integrantes de un grupo o todas las personas asignadas a un curso. */
export interface LeadersTarget {
  readonly kind: 'group' | 'course';
  readonly id: number;
}

export interface PersonLeader {
  readonly email: string;
  readonly name: string;
  /** Solo en la vista de un curso: el grupo por el que la persona está asignada. */
  readonly groupName: string | null;
  readonly leaderEmail: string | null;
  readonly leaderName: string | null;
  readonly source: LeaderSource;
}

export interface LeadersView {
  /** Nombre del grupo. Vacío en la vista de un curso. */
  readonly title: string;
  readonly total: number;
  readonly withLeader: number;
  readonly withoutLeader: number;
  readonly leadersCount: number;
  /** El directorio activo no respondió para alguien. */
  readonly directoryUnavailable: boolean;
  /** Se superó el tope de consultas al directorio activo. */
  readonly notChecked: boolean;
  readonly people: readonly PersonLeader[];
}

/** Un líder con las personas que lo tienen. leaderEmail null = las personas sin líder. */
export interface LeaderTeam {
  readonly leaderEmail: string | null;
  readonly leaderName: string | null;
  readonly people: readonly PersonLeader[];
}

export type LeadersTab = 'people' | 'teams';
export type LeadersFilter = 'all' | 'with' | 'without';

/** Cómo se presenta cada origen. Solo amarillos y grises, como el resto del módulo. */
export const LEADER_SOURCE_VIEW: Readonly<Record<LeaderSource, { label: string; icon: string; tone: 'accent' | 'neutral' | 'muted' | 'alert'; hint: string }>> = {
  DATA_LAKE: {
    label: 'DataLake',
    icon: 'fa-database',
    tone: 'accent',
    hint: 'El líder sale del maestro de empleados (Gestión Humana).',
  },
  DIRECTORY: {
    label: 'Directorio activo',
    icon: 'fa-address-book',
    tone: 'neutral',
    hint: 'El DataLake no trae líder para esta persona; se tomó del directorio activo.',
  },
  NONE: {
    label: 'Sin líder',
    icon: 'fa-user-slash',
    tone: 'muted',
    hint: 'No tiene líder en el DataLake ni en el directorio activo: no habrá copia.',
  },
  UNAVAILABLE: {
    label: 'No se pudo consultar',
    icon: 'fa-triangle-exclamation',
    tone: 'alert',
    hint: 'El directorio activo no respondió. Puede tener líder: vuelva a intentar en unos minutos.',
  },
  NOT_CHECKED: {
    label: 'Sin consultar',
    icon: 'fa-hourglass-half',
    tone: 'alert',
    hint: 'El grupo es grande: el directorio activo solo se consultó para las primeras 300 personas sin líder en el DataLake.',
  },
};

export const FILTER_LABELS: Readonly<Record<LeadersFilter, string>> = {
  all: 'Todas las personas',
  with: 'Solo con líder',
  without: 'Solo sin líder',
};

/** Minúsculas y sin tildes: "perez" encuentra "Pérez". */
export function fold(text: string): string {
  return text.normalize('NFD').replace(/\p{M}/gu, '').toLowerCase();
}

export function matchesSearch(person: PersonLeader, term: string): boolean {
  const needle = fold(term.trim());
  if (!needle) return true;

  return [person.name, person.email, person.leaderName ?? '', person.leaderEmail ?? '', person.groupName ?? '']
    .some((text) => fold(text).includes(needle));
}

/**
 * Agrupa por líder. El de más personas primero y, al final, "sin líder".
 * Una persona que está en dos grupos cuenta una sola vez por líder.
 */
export function toTeams(people: readonly PersonLeader[]): LeaderTeam[] {
  const byLeader = new Map<string, { leaderEmail: string | null; leaderName: string | null; people: Map<string, PersonLeader> }>();

  for (const person of people) {
    const key = person.leaderEmail ?? '';
    const team = byLeader.get(key) ?? { leaderEmail: person.leaderEmail, leaderName: person.leaderName, people: new Map() };
    if (!team.leaderName && person.leaderName) team.leaderName = person.leaderName;
    if (!team.people.has(person.email)) team.people.set(person.email, person);
    byLeader.set(key, team);
  }

  const collator = new Intl.Collator('es', { sensitivity: 'base' });
  return [...byLeader.values()]
    .map((team) => ({ leaderEmail: team.leaderEmail, leaderName: team.leaderName, people: [...team.people.values()] }))
    .sort((a, b) => {
      if (!a.leaderEmail !== !b.leaderEmail) return a.leaderEmail ? -1 : 1;
      return b.people.length - a.people.length || collator.compare(a.leaderName ?? a.leaderEmail ?? '', b.leaderName ?? b.leaderEmail ?? '');
    });
}
```

### 2.2 `src/app/features/leaders/domain/leaders.repository.ts` (nuevo)

```ts
import { Observable } from 'rxjs';
import { LeadersView } from './leaders.model';

export abstract class LeadersRepository {
  /** Los integrantes del grupo y el líder de cada uno. */
  abstract getForGroup(groupId: number): Observable<LeadersView>;
  /** Las personas asignadas al curso (con su grupo) y el líder de cada una. */
  abstract getForCourse(courseId: number): Observable<LeadersView>;
}
```

### 2.3 `src/app/features/leaders/infraestructure/leaders.dto.ts` (nuevo)

```ts
export interface PersonLeaderDto {
  email: string;
  name: string;
  groupName: string | null;
  leaderEmail: string | null;
  leaderName: string | null;
  source: string;
}

export interface LeadersViewDto {
  title: string;
  total: number;
  withLeader: number;
  withoutLeader: number;
  leadersCount: number;
  directoryUnavailable: boolean;
  notChecked: boolean;
  people: PersonLeaderDto[] | null;
}
```

### 2.4 `src/app/features/leaders/infraestructure/leaders.mapper.ts` (nuevo)

Un origen que Angular no conoce se trata como «Sin líder»: nunca se inventa un líder.

```ts
import { LeaderSource, LeadersView, PersonLeader } from '../domain/leaders.model';
import { LeadersViewDto, PersonLeaderDto } from './leaders.dto';

const SOURCES: readonly LeaderSource[] = ['DATA_LAKE', 'DIRECTORY', 'NONE', 'UNAVAILABLE', 'NOT_CHECKED'];

/** Un origen que Angular no conoce se trata como "sin líder": nunca se inventa un líder. */
const toSource = (value: string): LeaderSource => (SOURCES as readonly string[]).includes(value) ? (value as LeaderSource) : 'NONE';

const clean = (value: string | null | undefined): string | null => value?.trim() || null;

export function toPersonLeader(dto: PersonLeaderDto): PersonLeader {
  const leaderEmail = clean(dto.leaderEmail);

  return {
    email: dto.email,
    name: dto.name?.trim() || dto.email,
    groupName: clean(dto.groupName),
    leaderEmail,
    leaderName: leaderEmail ? clean(dto.leaderName) : null,
    source: toSource(dto.source),
  };
}

export function toLeadersView(dto: LeadersViewDto): LeadersView {
  return { ...dto, people: (dto.people ?? []).map(toPersonLeader) };
}
```

### 2.5 `src/app/features/leaders/infraestructure/leaders.service.ts` (nuevo)

```ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, map } from 'rxjs';
import { environment } from '../../../../enviroments/enviroment';
import { ApiResponse, unwrap } from '@shared/utils/api-response';
import { LeadersView } from '../domain/leaders.model';
import { LeadersRepository } from '../domain/leaders.repository';
import { LeadersViewDto } from './leaders.dto';
import { toLeadersView } from './leaders.mapper';

@Injectable({ providedIn: 'root' })
export class LeadersService implements LeadersRepository {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = `${environment.api.baseUrl}/leaders`;

  getForGroup(groupId: number): Observable<LeadersView> {
    return this.get(`${this.baseUrl}/groups/${groupId}`);
  }

  getForCourse(courseId: number): Observable<LeadersView> {
    return this.get(`${this.baseUrl}/courses/${courseId}`);
  }

  private get(url: string): Observable<LeadersView> {
    return this.http.get<ApiResponse<LeadersViewDto>>(url).pipe(map(unwrap), map(toLeadersView));
  }
}
```

### 2.6 `src/app/features/leaders/infraestructure/leaders.providers.ts` (nuevo)

```ts
import { Provider } from '@angular/core';
import { LeadersRepository } from '../domain/leaders.repository';
import { LeadersService } from './leaders.service';

export const LEADERS_INFRASTRUCTURE_PROVIDERS: Provider[] = [
  { provide: LeadersRepository, useExisting: LeadersService },
];
```

### 2.7 `src/app/features/leaders/application/leaders.facade.ts` (nuevo)

El estado del modal (carga, filtros, pestaña). Si se abre otra consulta mientras una carga, la respuesta vieja se descarta.

```ts
import { Injectable, computed, inject, signal } from '@angular/core';
import { firstValueFrom } from 'rxjs';
import { toErrorMessage } from '@shared/utils/api-response';
import {
  LeadersFilter, LeadersTab, LeadersTarget, LeadersView, PersonLeader, matchesSearch, toTeams,
} from '../domain/leaders.model';
import { LeadersRepository } from '../domain/leaders.repository';

export type LeadersLoad = 'idle' | 'loading' | 'ready' | 'error';

/** Estado de la pantalla "Ver líderes": lo que se cargó y cómo se está mirando. */
@Injectable()
export class LeadersFacade {
  private readonly repository = inject(LeadersRepository);
  private target: LeadersTarget | null = null;
  /** Si se abre otra consulta mientras una carga, la respuesta vieja se descarta. */
  private ticket = 0;

  private readonly _view = signal<LeadersView | null>(null);
  private readonly _load = signal<LeadersLoad>('idle');
  private readonly _error = signal<string | null>(null);
  private readonly _tab = signal<LeadersTab>('people');
  private readonly _search = signal('');
  private readonly _filter = signal<LeadersFilter>('all');
  private readonly _group = signal('');

  readonly view = this._view.asReadonly();
  readonly load = this._load.asReadonly();
  readonly error = this._error.asReadonly();
  readonly tab = this._tab.asReadonly();
  readonly search = this._search.asReadonly();
  readonly filter = this._filter.asReadonly();
  /** '' = todos los grupos. */
  readonly group = this._group.asReadonly();

  /** Los grupos que aparecen en la vista de un curso (para el filtro). */
  readonly groups = computed(() => {
    const names = new Set<string>();
    for (const person of this._view()?.people ?? []) {
      if (person.groupName) names.add(person.groupName);
    }
    return [...names].sort((a, b) => a.localeCompare(b, 'es', { sensitivity: 'base' }));
  });

  /** Las personas que pasan la búsqueda y los filtros. */
  readonly people = computed<readonly PersonLeader[]>(() => {
    const term = this._search();
    const filter = this._filter();
    const group = this._group();

    return (this._view()?.people ?? []).filter(
      (person) =>
        (!group || person.groupName === group) &&
        (filter === 'all' || (filter === 'with') === (person.leaderEmail !== null)) &&
        matchesSearch(person, term),
    );
  });

  readonly teams = computed(() => toTeams(this.people()));

  /** Personas distintas que se están mostrando. */
  readonly shownCount = computed(() => new Set(this.people().map((person) => person.email)).size);

  readonly hasFilters = computed(() => !!this._search().trim() || this._filter() !== 'all' || !!this._group());

  async open(target: LeadersTarget): Promise<void> {
    this.target = target;
    this._view.set(null);
    this._tab.set('people');
    this.clearFilters();
    await this.fetch();
  }

  reload(): Promise<void> {
    return this.fetch();
  }

  close(): void {
    this.ticket++;
    this.target = null;
    this._view.set(null);
    this._error.set(null);
    this._load.set('idle');
    this.clearFilters();
  }

  setTab(tab: LeadersTab): void {
    this._tab.set(tab);
  }

  setSearch(value: string): void {
    this._search.set(value);
  }

  setFilter(value: LeadersFilter): void {
    this._filter.set(value);
  }

  setGroup(value: string): void {
    this._group.set(value);
  }

  clearFilters(): void {
    this._search.set('');
    this._filter.set('all');
    this._group.set('');
  }

  private async fetch(): Promise<void> {
    const target = this.target;
    if (!target) return;

    const ticket = ++this.ticket;
    this._load.set('loading');
    this._error.set(null);

    try {
      const view = await firstValueFrom(
        target.kind === 'group' ? this.repository.getForGroup(target.id) : this.repository.getForCourse(target.id),
      );
      if (ticket !== this.ticket) return;
      this._view.set(view);
      this._load.set('ready');
    } catch (e) {
      if (ticket !== this.ticket) return;
      this._error.set(toErrorMessage(e, 'No se pudieron cargar los líderes.'));
      this._load.set('error');
    }
  }
}
```

### 2.8 El modal `src/app/features/leaders/presentation/leaders-modal/` (3 archivos nuevos)

Es un solo componente (`app-leaders-modal`). Lo abre quien lo use pasándole `target` (qué consultar) y `title`; con `target = null` está cerrado. Escape, el fondo y la X lo cierran. Con un menú ⋯ abierto, Escape cierra **solo el menú**.

#### 2.8.1 `leaders-modal.component.ts`

```ts
import { NgTemplateOutlet } from '@angular/common';
import { CdkMenu, CdkMenuItem, CdkMenuTrigger } from '@angular/cdk/menu';
import { ConnectedPosition } from '@angular/cdk/overlay';
import {
  ChangeDetectionStrategy, Component, HostListener, computed, effect, inject, input, output, untracked,
} from '@angular/core';
import { NotificationService } from '@shared/services/notification.service';
import { LeadersFacade } from '../../application/leaders.facade';
import {
  FILTER_LABELS, LEADER_SOURCE_VIEW, LeaderTeam, LeadersFilter, LeadersTab, LeadersTarget, PersonLeader,
} from '../../domain/leaders.model';
import { LEADERS_INFRASTRUCTURE_PROVIDERS } from '../../infraestructure/leaders.providers';

/**
 * "Ver líderes": cada persona de un grupo o de un curso con su líder y de dónde sale ese dato.
 * Muestra lo mismo que usa la copia "Su líder" de las alertas. Solo lee: no cambia nada.
 */
@Component({
  selector: 'app-leaders-modal',
  imports: [CdkMenu, CdkMenuItem, CdkMenuTrigger, NgTemplateOutlet],
  providers: [...LEADERS_INFRASTRUCTURE_PROVIDERS, LeadersFacade],
  templateUrl: './leaders-modal.component.html',
  styleUrl: './leaders-modal.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class LeadersModalComponent {
  protected readonly facade = inject(LeadersFacade);
  private readonly notifications = inject(NotificationService);

  /** Qué consultar. null = el modal está cerrado. */
  readonly target = input<LeadersTarget | null>(null);
  /** Nombre del grupo o del curso, para el subtítulo mientras carga. */
  readonly title = input('');
  readonly close = output<void>();

  readonly isOpen = computed(() => this.target() !== null);
  readonly heading = computed(() => this.facade.view()?.title || this.title());
  /** La columna "Grupo" solo existe en la vista de un curso. */
  readonly showGroup = computed(() => this.facade.groups().length > 0);

  /** Cómo se dibuja el origen del líder de una persona. */
  sourceOf(person: PersonLeader) {
    return LEADER_SOURCE_VIEW[person.source];
  }
  readonly filterOptions = (Object.keys(FILTER_LABELS) as LeadersFilter[]).map((value) => ({ value, label: FILTER_LABELS[value] }));
  readonly tabs: readonly { value: LeadersTab; label: string; icon: string }[] = [
    { value: 'people', label: 'Por persona', icon: 'fa-user' },
    { value: 'teams', label: 'Por líder', icon: 'fa-people-group' },
  ];

  readonly menuPosition: ConnectedPosition[] = [
    { originX: 'end', originY: 'bottom', overlayX: 'end', overlayY: 'top', offsetY: 4 },
    { originX: 'end', originY: 'top', overlayX: 'end', overlayY: 'bottom', offsetY: -4 },
  ];

  constructor() {
    effect(() => {
      const target = this.target();
      untracked(() => (target ? void this.facade.open(target) : this.facade.close()));
    });
  }

  @HostListener('document:keydown.escape', ['$event'])
  onEscape(event: Event): void {
    // Con un menú ⋯ abierto, Escape solo cierra el menú: el CDK ya marcó el evento como atendido (preventDefault).
    if (this.isOpen() && !event.defaultPrevented) this.close.emit();
  }

  onBackdropClick(event: MouseEvent): void {
    if ((event.target as HTMLElement).classList.contains('lm-backdrop')) this.close.emit();
  }

  teamNames(team: LeaderTeam): string {
    return team.people.map((person) => person.name).join(', ');
  }

  teamEmails(team: LeaderTeam): string {
    return team.people.map((person) => person.email).join('; ');
  }

  async copy(text: string, what: string): Promise<void> {
    try {
      await navigator.clipboard.writeText(text);
      this.notifications.success(`${what} copiado.`, 'toast');
    } catch {
      this.notifications.warning(`No se pudo copiar: ${what.toLowerCase()}.`, 'toast');
    }
  }

  /** El menú se dibuja fuera del modal: si el cuerpo se desplaza, se cierra para no quedar flotando. */
  closeMenuOnScroll(trigger: CdkMenuTrigger): void {
    document.addEventListener('scroll', () => trigger.close(), { capture: true, once: true });
  }

  trackPerson = (_: number, person: PersonLeader) => `${person.email}|${person.groupName ?? ''}`;
}
```

#### 2.8.2 `leaders-modal.component.html`

```html
@if (isOpen()) {
  <div class="lm-backdrop" (click)="onBackdropClick($event)">
    <div class="lm" role="dialog" aria-modal="true" aria-labelledby="lm-title">
      <header class="lm__head">
        <div class="lm__title-wrap">
          <span class="lm__icon"><i class="fa-solid fa-sitemap" aria-hidden="true"></i></span>
          <div>
            <h3 id="lm-title" class="lm__title">Líderes</h3>
            @if (heading()) {
              <p class="lm__subtitle">{{ heading() }}</p>
            }
          </div>
        </div>
        <button type="button" class="lm__close" aria-label="Cerrar" (click)="close.emit()">
          <i class="fa-solid fa-xmark" aria-hidden="true"></i>
        </button>
      </header>

      <div class="lm__body">
        @switch (facade.load()) {
          @case ('loading') {
            <div class="lm__state" role="status">
              <div class="spinner-border" aria-hidden="true"></div>
              <p>Buscando el líder de cada persona…</p>
            </div>
          }

          @case ('error') {
            <div class="lm__state">
              <i class="fa-solid fa-circle-exclamation lm__state-icon" aria-hidden="true"></i>
              <p>{{ facade.error() }}</p>
              <button type="button" class="btn btn-yellow btn-sm" (click)="facade.reload()">
                <i class="fa-solid fa-rotate-right me-1" aria-hidden="true"></i> Reintentar
              </button>
            </div>
          }

          @default {
            @if (facade.view(); as view) {
              @if (!view.total) {
                <div class="lm__state">
                  <i class="fa-solid fa-user-group lm__state-icon" aria-hidden="true"></i>
                  <p>No hay personas para mostrar.</p>
                </div>
              } @else {
                <!-- ── Resumen ─────────────────────────────────────────── -->
                <div class="lm-chips" role="group" aria-label="Resumen">
                  <span class="lm-chip"><i class="fa-solid fa-user" aria-hidden="true"></i> {{ view.total }} {{ view.total === 1 ? 'persona' : 'personas' }}</span>
                  <span class="lm-chip" data-tone="accent"><i class="fa-solid fa-user-check" aria-hidden="true"></i> {{ view.withLeader }} con líder</span>
                  <span class="lm-chip" data-tone="muted"><i class="fa-solid fa-user-slash" aria-hidden="true"></i> {{ view.withoutLeader }} sin líder</span>
                  <span class="lm-chip"><i class="fa-solid fa-sitemap" aria-hidden="true"></i> {{ view.leadersCount }} {{ view.leadersCount === 1 ? 'líder' : 'líderes' }}</span>
                </div>

                @if (view.directoryUnavailable) {
                  <div class="lm-notice" role="alert">
                    <i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i>
                    <p class="mb-0">
                      El directorio activo no respondió para algunas personas: aparecen como «No se pudo consultar» y pueden tener líder.
                      <button type="button" class="lm-link" (click)="facade.reload()">Volver a consultar</button>
                    </p>
                  </div>
                }
                @if (view.notChecked) {
                  <div class="lm-notice" role="status">
                    <i class="fa-solid fa-hourglass-half" aria-hidden="true"></i>
                    <p class="mb-0">El grupo es grande: el directorio activo solo se consultó para las primeras 300 personas sin líder en el DataLake. Las demás aparecen como «Sin consultar».</p>
                  </div>
                }

                <!-- ── Filtros ─────────────────────────────────────────── -->
                <div class="lm-toolbar">
                  <div class="lm-field lm-field--grow">
                    <label class="form-label small fw-semibold" for="lm-search">Buscar</label>
                    <input id="lm-search" type="search" class="form-control" autocomplete="off"
                      placeholder="Nombre o correo de la persona o del líder"
                      [value]="facade.search()" (input)="facade.setSearch($any($event.target).value)" />
                  </div>

                  <div class="lm-field">
                    <label class="form-label small fw-semibold" for="lm-filter">Mostrar</label>
                    <select id="lm-filter" class="form-select" (change)="facade.setFilter($any($event.target).value)">
                      @for (option of filterOptions; track option.value) {
                        <option [value]="option.value" [selected]="facade.filter() === option.value">{{ option.label }}</option>
                      }
                    </select>
                  </div>

                  @if (facade.groups().length > 1) {
                    <div class="lm-field">
                      <label class="form-label small fw-semibold" for="lm-group">Grupo</label>
                      <select id="lm-group" class="form-select" (change)="facade.setGroup($any($event.target).value)">
                        <option value="" [selected]="!facade.group()">Todos los grupos</option>
                        @for (name of facade.groups(); track name) {
                          <option [value]="name" [selected]="facade.group() === name">{{ name }}</option>
                        }
                      </select>
                    </div>
                  }
                </div>

                <div class="lm-tabs" role="tablist" aria-label="Forma de ver los líderes">
                  @for (tab of tabs; track tab.value) {
                    <button type="button" role="tab" class="lm-tab" [class.is-active]="facade.tab() === tab.value"
                      [attr.aria-selected]="facade.tab() === tab.value" (click)="facade.setTab(tab.value)">
                      <i class="fa-solid" [class]="tab.icon" aria-hidden="true"></i> {{ tab.label }}
                    </button>
                  }
                </div>

                @if (!facade.people().length) {
                  <div class="lm__state lm__state--small">
                    <p class="mb-2">Ninguna persona coincide con lo que buscaste.</p>
                    <button type="button" class="btn btn-outline-secondary btn-sm" (click)="facade.clearFilters()">Quitar filtros</button>
                  </div>
                } @else if (facade.tab() === 'people') {
                  <!-- ── Por persona ───────────────────────────────────── -->
                  <div class="lm-wrap">
                    <table class="lm-table">
                      <caption class="visually-hidden">Cada persona con su líder</caption>
                      <thead>
                        <tr>
                          <th scope="col">Persona</th>
                          @if (showGroup()) { <th scope="col" class="lm-col-group">Grupo</th> }
                          <th scope="col">Líder</th>
                          <th scope="col" class="lm-col-source">Origen</th>
                          <th scope="col" class="lm-col-actions"><span class="visually-hidden">Opciones</span></th>
                        </tr>
                      </thead>
                      <tbody>
                        @for (person of facade.people(); track trackPerson($index, person)) {
                          <tr>
                            <td>
                              <strong class="lm-name">{{ person.name }}</strong>
                              <span class="lm-mail">{{ person.email }}</span>
                              @if (showGroup() && person.groupName) { <span class="lm-inline lm-sub">{{ person.groupName }}</span> }
                            </td>
                            @if (showGroup()) { <td class="lm-col-group">{{ person.groupName || '—' }}</td> }
                            <td>
                              @if (person.leaderEmail) {
                                <strong class="lm-name">{{ person.leaderName || person.leaderEmail }}</strong>
                                @if (person.leaderName) { <span class="lm-mail">{{ person.leaderEmail }}</span> }
                              } @else {
                                <span class="lm-none">—</span>
                              }
                              <ng-container [ngTemplateOutlet]="sourceChip" [ngTemplateOutletContext]="{ $implicit: person, inline: true }" />
                            </td>
                            <td class="lm-col-source">
                              <ng-container [ngTemplateOutlet]="sourceChip" [ngTemplateOutletContext]="{ $implicit: person, inline: false }" />
                            </td>
                            <td class="lm-col-actions">
                              <button type="button" class="lm-more" title="Opciones" #trigger="cdkMenuTriggerFor"
                                [attr.aria-label]="'Opciones de ' + person.name" [cdkMenuTriggerFor]="personMenu"
                                [cdkMenuTriggerData]="{ $implicit: person }" [cdkMenuPosition]="menuPosition"
                                (cdkMenuOpened)="closeMenuOnScroll(trigger)">
                                <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                              </button>
                            </td>
                          </tr>
                        }
                      </tbody>
                    </table>
                  </div>
                } @else {
                  <!-- ── Por líder ─────────────────────────────────────── -->
                  <div class="lm-wrap">
                    <table class="lm-table">
                      <caption class="visually-hidden">Cada líder con las personas que tiene en la lista</caption>
                      <thead>
                        <tr>
                          <th scope="col">Líder</th>
                          <th scope="col" class="lm-col-count">Personas</th>
                          <th scope="col" class="lm-col-team">Su equipo</th>
                          <th scope="col" class="lm-col-actions"><span class="visually-hidden">Opciones</span></th>
                        </tr>
                      </thead>
                      <tbody>
                        @for (team of facade.teams(); track team.leaderEmail ?? '') {
                          <tr>
                            <td>
                              @if (team.leaderEmail) {
                                <strong class="lm-name">{{ team.leaderName || team.leaderEmail }}</strong>
                                @if (team.leaderName) { <span class="lm-mail">{{ team.leaderEmail }}</span> }
                              } @else {
                                <strong class="lm-name lm-name--muted">Sin líder</strong>
                                <span class="lm-mail">No recibirán copia</span>
                              }
                              <span class="lm-inline lm-team" [title]="teamNames(team)">{{ teamNames(team) }}</span>
                            </td>
                            <td class="lm-col-count">{{ team.people.length }}</td>
                            <td class="lm-col-team"><span class="lm-team" [title]="teamNames(team)">{{ teamNames(team) }}</span></td>
                            <td class="lm-col-actions">
                              @if (team.leaderEmail) {
                                <button type="button" class="lm-more" title="Opciones" #teamTrigger="cdkMenuTriggerFor"
                                  [attr.aria-label]="'Opciones de ' + (team.leaderName || team.leaderEmail)" [cdkMenuTriggerFor]="teamMenu"
                                  [cdkMenuTriggerData]="{ $implicit: team }" [cdkMenuPosition]="menuPosition"
                                  (cdkMenuOpened)="closeMenuOnScroll(teamTrigger)">
                                  <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                                </button>
                              }
                            </td>
                          </tr>
                        }
                      </tbody>
                    </table>
                  </div>
                }

                <p class="lm__hint">
                  <i class="fa-solid fa-circle-info me-1" aria-hidden="true"></i>
                  Con <strong>Su líder</strong> activado en las alertas, cada correo a la persona sale con copia a su líder. Se busca primero en el
                  DataLake y, si no aparece allí, en el directorio activo. El reporte de resultados para líderes usa solo el DataLake.
                </p>
              }
            }
          }
        }
      </div>

      <footer class="lm__foot">
        <span class="lm__count" aria-live="polite">
          @if (facade.view(); as view) {
            @if (view.total) { Mostrando {{ facade.shownCount() }} de {{ view.total }} }
          }
        </span>
        <button type="button" class="btn btn-outline-secondary" (click)="close.emit()">Cerrar</button>
      </footer>
    </div>
  </div>
}

<!-- Chip de origen: en pantallas angostas va dentro de la celda del líder (inline) y no en su propia columna -->
<ng-template #sourceChip let-person let-inline="inline">
  @let view = sourceOf(person);
  <span class="lm-source" [class.lm-inline]="inline" [attr.data-tone]="view.tone" [title]="view.hint">
    <i class="fa-solid" [class]="view.icon" aria-hidden="true"></i>
    {{ view.label }}
  </span>
</ng-template>

<!-- Menú ⋯ de cada persona -->
<ng-template #personMenu let-person>
  <div class="lm-menu" cdkMenu>
    <button type="button" class="lm-menu__item" cdkMenuItem (cdkMenuItemTriggered)="copy(person.email, 'Correo de la persona')">
      <i class="fa-solid fa-copy" aria-hidden="true"></i> Copiar correo de la persona
    </button>
    <button type="button" class="lm-menu__item" cdkMenuItem [cdkMenuItemDisabled]="!person.leaderEmail"
      (cdkMenuItemTriggered)="copy(person.leaderEmail, 'Correo del líder')">
      <i class="fa-solid fa-copy" aria-hidden="true"></i> Copiar correo del líder
    </button>
  </div>
</ng-template>

<!-- Menú ⋯ de cada líder -->
<ng-template #teamMenu let-team>
  <div class="lm-menu" cdkMenu>
    <button type="button" class="lm-menu__item" cdkMenuItem (cdkMenuItemTriggered)="copy(team.leaderEmail, 'Correo del líder')">
      <i class="fa-solid fa-copy" aria-hidden="true"></i> Copiar correo del líder
    </button>
    <button type="button" class="lm-menu__item" cdkMenuItem (cdkMenuItemTriggered)="copy(teamEmails(team), 'Correos del equipo')">
      <i class="fa-solid fa-copy" aria-hidden="true"></i> Copiar correos del equipo
    </button>
  </div>
</ng-template>
```

#### 2.8.3 `leaders-modal.component.scss`

Usa los tokens `--cu-*` del módulo de cursos. En pantallas angostas (celular) la tabla pasa «Origen», «Grupo» y «Su equipo» a líneas dentro de la celda y la columna ⋯ queda fija a la derecha, para no tener que desplazarse de lado.

```scss
@use '../../../../../styles/courses-tokens' as tokens;

:host {
  @include tokens.courses-tokens;
}

// ── Contenedor (mismo lenguaje que los demás modales de cursos) ───────
.lm-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1050;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(4px);
}

.lm {
  display: flex;
  flex-direction: column;
  width: 100%;
  max-width: 980px;
  max-height: 90vh;
  overflow: hidden;
  border-radius: 16px;
  background: var(--cu-surface);
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
  color: var(--cu-text);
}

.lm__head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.25rem 1.5rem;
  border-bottom: 2px solid var(--cu-gray-100);
}

.lm__title-wrap {
  display: flex;
  gap: 0.75rem;
  align-items: center;
  min-width: 0;
}

.lm__icon {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 2.5rem;
  height: 2.5rem;
  border-radius: var(--cu-radius);
  background: var(--cu-accent-subtle-bg);
  color: var(--cu-accent-text);
}

.lm__title { margin: 0; font-size: 1.15rem; font-weight: 700; }

.lm__subtitle {
  margin: 0;
  overflow: hidden;
  color: var(--cu-muted);
  font-size: 0.875rem;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.lm__close {
  border: 0;
  background: transparent;
  color: var(--cu-gray-500);
  font-size: 1.25rem;

  &:hover { color: var(--cu-gray-900); }
}

.lm__body {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 1.25rem 1.5rem;
}

.lm__foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border-top: 1px solid var(--cu-gray-100);
}

.lm__count { color: var(--cu-muted); font-size: 0.8125rem; }

.lm__state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  padding: 2rem 1rem;
  color: var(--cu-muted);
  text-align: center;

  &--small { padding: 1.5rem 1rem; }
}

.lm__state-icon { font-size: 2rem; color: var(--cu-gray-400); }

.lm__hint {
  margin: 1rem 0 0;
  color: var(--cu-muted);
  font-size: 0.8125rem;
  line-height: 1.5;
}

// ── Resumen ───────────────────────────────────────────────────────────
.lm-chips { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-bottom: 1rem; }

.lm-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.25rem 0.65rem;
  border-radius: 999px;
  background: var(--cu-gray-100);
  color: var(--cu-gray-700);
  font-size: 0.8125rem;
  font-weight: 600;

  &[data-tone='accent'] { background: var(--cu-accent-subtle-bg); color: var(--cu-accent-text); }
  &[data-tone='muted'] { background: var(--cu-gray-200); color: var(--cu-gray-600); }
}

.lm-notice {
  display: flex;
  gap: 0.6rem;
  align-items: flex-start;
  margin-bottom: 1rem;
  padding: 0.65rem 0.85rem;
  border: 1px solid var(--cu-accent-border);
  border-radius: var(--cu-radius-sm);
  background: var(--cu-accent-subtle-bg);
  color: var(--cu-accent-text);
  font-size: 0.8125rem;

  i { margin-top: 0.15rem; }
}

.lm-link {
  padding: 0;
  border: 0;
  background: none;
  color: inherit;
  font-weight: 700;
  text-decoration: underline;
}

// ── Filtros ───────────────────────────────────────────────────────────
.lm-toolbar { display: flex; flex-wrap: wrap; gap: 0.75rem; align-items: flex-end; }
.lm-field { min-width: 11rem; &--grow { flex: 1 1 16rem; } .form-label { margin-bottom: 0.25rem; } }

.lm-tabs {
  display: flex;
  gap: 0.25rem;
  margin: 1rem 0 0.75rem;
  border-bottom: 2px solid var(--cu-gray-100);
}

.lm-tab {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  margin-bottom: -2px;
  padding: 0.5rem 0.9rem;
  border: 0;
  border-bottom: 2px solid transparent;
  background: transparent;
  color: var(--cu-muted);
  font-size: 0.875rem;
  font-weight: 600;

  &:hover { color: var(--cu-text); }

  &.is-active {
    border-bottom-color: var(--cu-accent);
    color: var(--cu-text);
  }
}

// ── Tabla ─────────────────────────────────────────────────────────────
.lm-wrap { overflow-x: auto; border: 1px solid var(--cu-border); border-radius: var(--cu-radius-sm); }

.lm-table {
  width: 100%;
  min-width: 600px;
  border-collapse: collapse;
  font-size: 0.875rem;

  th {
    padding: 0.6rem 0.85rem;
    background: var(--cu-gray-50);
    color: var(--cu-gray-600);
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.02em;
    text-align: left;
    text-transform: uppercase;
    white-space: nowrap;
  }

  td {
    padding: 0.6rem 0.85rem;
    border-top: 1px solid var(--cu-gray-100);
    vertical-align: middle;
  }

  tbody tr { background: var(--cu-surface); }
  tbody tr:hover { background: var(--cu-gray-50); }
}

// La columna de ⋯ se queda a la vista cuando la tabla se desplaza de lado (pantallas angostas).
.lm-col-actions {
  position: sticky;
  right: 0;
  width: 3.2rem;
  background: inherit;
  text-align: center !important;
  box-shadow: -6px 0 6px -6px rgba(0, 0, 0, 0.12);
}

thead .lm-col-actions { background: var(--cu-gray-50); }
.lm-col-count { width: 6rem; text-align: center !important; }

// Datos que en pantallas anchas tienen su propia columna y en las angostas van dentro de la celda.
.lm-inline { display: none; }
.lm-sub { color: var(--cu-gray-600); font-size: 0.78rem; font-weight: 600; }

.lm-name { display: block; font-weight: 600; &--muted { color: var(--cu-gray-500); } }
.lm-mail { display: block; color: var(--cu-muted); font-size: 0.78rem; overflow-wrap: anywhere; }
.lm-none { color: var(--cu-gray-400); }

.lm-team {
  display: -webkit-box;
  overflow: hidden;
  color: var(--cu-gray-700);
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;
}

.lm-source {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: var(--cu-gray-100);
  color: var(--cu-gray-700);
  font-size: 0.75rem;
  font-weight: 600;
  white-space: nowrap;

  &[data-tone='accent'] { background: var(--cu-accent-subtle-bg); color: var(--cu-accent-text); }
  &[data-tone='muted'] { background: transparent; box-shadow: inset 0 0 0 1px var(--cu-gray-300); color: var(--cu-gray-500); }
  &[data-tone='alert'] { background: var(--cu-gray-800); color: #fff; }

  // La copia que va dentro de la celda del líder solo se ve en pantallas angostas (ver el @media de abajo).
  &.lm-inline { display: none; }
}

.lm-more {
  display: inline-grid;
  place-items: center;
  width: 2rem;
  height: 2rem;
  border: 1px solid var(--cu-border);
  border-radius: var(--cu-radius-sm);
  background: var(--cu-surface);
  color: var(--cu-gray-700);
  cursor: pointer;
  transition: background-color 0.18s ease, border-color 0.18s ease;

  &:hover,
  &[aria-expanded='true'] {
    border-color: var(--cu-accent);
    background: var(--cu-accent-subtle-bg);
  }

  &:focus-visible { outline: 2px solid var(--cu-gray-800); outline-offset: 2px; }
}

// El menú se dibuja fuera del modal: necesita sus propios colores y fuente.
.lm-menu {
  @include tokens.courses-tokens;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  min-width: 14rem;
  padding: 0.4rem;
  border: 1px solid var(--cu-border);
  border-radius: var(--cu-radius);
  background: var(--cu-surface);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.18);
  font-family: 'Montserrat', 'Segoe UI', sans-serif;

  &__item {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    width: 100%;
    padding: 0.5rem 0.7rem;
    border: 0;
    border-radius: var(--cu-radius-sm);
    background: transparent;
    color: var(--cu-text);
    font-family: inherit;
    font-size: 0.82rem;
    font-weight: 600;
    text-align: left;
    cursor: pointer;

    i { width: 1.1rem; color: var(--cu-accent-text); text-align: center; }

    &:hover,
    &:focus-visible { background: var(--cu-accent-subtle-bg); outline: none; }

    &[aria-disabled='true'] { color: var(--cu-gray-400); cursor: not-allowed; pointer-events: none; i { color: var(--cu-gray-300); } }
  }
}

@media (max-width: 640px) {
  .lm-backdrop { padding: 0; align-items: stretch; }
  .lm { max-height: none; border-radius: 0; }
  .lm__head, .lm__body, .lm__foot { padding-left: 1rem; padding-right: 1rem; }
  .lm-field { flex: 1 1 100%; }

  // La tabla cabe en el ancho: Origen, Grupo y Su equipo pasan a líneas dentro de la celda.
  .lm-table { min-width: 0; }
  .lm-col-source, .lm-col-group, .lm-col-team { display: none; }
  .lm-inline { display: block; margin-top: 0.3rem; }
  .lm-source.lm-inline { display: inline-flex; }
  .lm-table th, .lm-table td { padding-left: 0.6rem; padding-right: 0.6rem; }
}
```

### 2.9 Grupos de usuarios: `src/app/features/user-groups/presentation/user-groups-list-page/user-groups-list.page.ts`

**1.** Los imports:

**Antes**

```ts
import { USER_GROUPS_INFRASTRUCTURE_PROVIDERS } from '../../infraestructure/user-groups.providers';
```

**Después**

```ts
import { USER_GROUPS_INFRASTRUCTURE_PROVIDERS } from '../../infraestructure/user-groups.providers';
import { LeadersTarget } from '@features/leaders/domain/leaders.model';
import { LeadersModalComponent } from '@features/leaders/presentation/leaders-modal/leaders-modal.component';
```

**2.** El modal en `imports`:

**Antes**

```ts
  imports: [RouterLink, DatePipe, LayoutComponent, HeaderComponent],
```

**Después**

```ts
  imports: [RouterLink, DatePipe, LayoutComponent, HeaderComponent, LeadersModalComponent],
```

**3.** Las señales, debajo de `skeletonRows`:

**Antes**

```ts
  readonly skeletonRows = [0, 1, 2, 3, 4];
```

**Después**

```ts
  readonly skeletonRows = [0, 1, 2, 3, 4];

  /** Grupo cuyos líderes se están viendo (null = modal cerrado). */
  readonly leadersTarget = signal<LeadersTarget | null>(null);
  readonly leadersTitle = signal('');
```

**4.** Los métodos, encima de `remove`:

**Antes**

```ts
  async remove(group: UserGroupSummary): Promise<void> {
```

**Después**

```ts
  openLeaders(group: UserGroupSummary): void {
    this.leadersTitle.set(group.name);
    this.leadersTarget.set({ kind: 'group', id: group.id });
  }

  closeLeaders(): void {
    this.leadersTarget.set(null);
  }

  async remove(group: UserGroupSummary): Promise<void> {
```

### 2.10 Grupos de usuarios: `src/app/features/user-groups/presentation/user-groups-list-page/user-groups-list.page.html`

El botón de cada fila (entre Editar y Eliminar) y el modal al final de la página. La tabla no cambia.

**1.** Dentro de `<div class="ugl__actions">`, **encima** del botón Eliminar (`ugl__action--danger`):

**Antes**

```html
                        <button
                          type="button"
                          class="ugl__action ugl__action--danger"
```

**Después**

```html
                        <button
                          type="button"
                          class="ugl__action ugl__action--leaders"
                          [attr.aria-label]="'Ver líderes de ' + group.name"
                          title="Ver líderes"
                          (click)="openLeaders(group)">
                          <i class="fa-solid fa-sitemap" aria-hidden="true"></i>
                        </button>
                        <button
                          type="button"
                          class="ugl__action ugl__action--danger"
```

**2.** Al final del archivo:

**Antes**

```html
  </section>
</app-layout>
```

**Después**

```html
  </section>

  <app-leaders-modal [target]="leadersTarget()" [title]="leadersTitle()" (close)="closeLeaders()" />
</app-layout>
```

### 2.11 Grupos de usuarios: `src/app/features/user-groups/presentation/user-groups-list-page/user-groups-list.page.scss`

El botón nuevo se pinta de amarillo al pasar el mouse, igual que Editar:

**Antes**

```scss
  &--edit:hover {
    background: var(--ug-accent);
    color: var(--ug-on-accent);
  }
```

**Después**

```scss
  &--edit:hover,
  &--leaders:hover {
    background: var(--ug-accent);
    color: var(--ug-on-accent);
  }
```

### 2.12 Alertas de un curso: `src/app/features/course-alerts/presentation/course-alerts-course-page/course-alerts-course.page.ts`

**1.** Los imports:

**Antes**

```ts
import { AlertSettingsFormComponent } from '../alert-settings-form/alert-settings-form.component';
```

**Después**

```ts
import { AlertSettingsFormComponent } from '../alert-settings-form/alert-settings-form.component';
import { LeadersTarget } from '@features/leaders/domain/leaders.model';
import { LeadersModalComponent } from '@features/leaders/presentation/leaders-modal/leaders-modal.component';
```

**2.** El modal en `imports`:

**Antes**

```ts
  imports: [DatePipe, FormsModule, RouterLink, LayoutComponent, HeaderComponent, AlertSettingsFormComponent],
```

**Después**

```ts
  imports: [DatePipe, FormsModule, RouterLink, LayoutComponent, HeaderComponent, AlertSettingsFormComponent, LeadersModalComponent],
```

**3.** Debajo de `courseId` (encima del comentario de `customizing`):

**Antes**

```ts
  /** Usa la general y se está armando una propia (el formulario arranca con los valores de la general). */
```

**Después**

```ts
  /** El modal «Ver líderes» está abierto. */
  readonly leadersOpen = signal(false);
  readonly leadersTarget = computed<LeadersTarget | null>(() => {
    const id = this.courseId();
    return this.leadersOpen() && id ? { kind: 'course', id } : null;
  });

  /** Usa la general y se está armando una propia (el formulario arranca con los valores de la general). */
```

**4.** Los métodos, encima de `hasUnsavedChanges`:

**Antes**

```ts
  hasUnsavedChanges(): boolean {
```

**Después**

```ts
  openLeaders(): void {
    this.leadersOpen.set(true);
  }

  closeLeaders(): void {
    this.leadersOpen.set(false);
  }

  hasUnsavedChanges(): boolean {
```

### 2.13 Alertas de un curso: `src/app/features/course-alerts/presentation/course-alerts-course-page/course-alerts-course.page.html`

Una sección nueva entre la configuración y «Enviar alertas manualmente» (solo si el curso tiene grupos asignados) y el modal al final:

**1.** Encima del comentario `Envío manual inmediato`:

**Antes**

```html
            <!-- ── Envío manual inmediato ──────────────────────────── -->
```

**Después**

```html
            <!-- ── Líderes de las personas ─────────────────────────── -->
            @if (facade.courseGroups().length) {
              <section class="cap-card cap-preview" aria-labelledby="cap-leaders-title">
                <div class="cap-preview__head">
                  <div class="cap-preview__heading">
                    <span class="cap-preview__icon"><i class="fa-solid fa-sitemap" aria-hidden="true"></i></span>
                    <div>
                      <h2 id="cap-leaders-title" class="cap-card__title mb-1">¿Quién es el líder de cada persona?</h2>
                      <p class="cap__meta mb-0">Vea el líder de cada persona del curso y de dónde sale ese dato. Es el líder al que se copia en los correos cuando <strong>Su líder</strong> está activado.</p>
                    </div>
                  </div>
                  <div class="cap-preview__actions">
                    <button type="button" class="btn btn-outline-secondary" (click)="openLeaders()">
                      <i class="fa-solid fa-sitemap me-1" aria-hidden="true"></i> Ver líderes
                    </button>
                  </div>
                </div>
              </section>
            }

            <!-- ── Envío manual inmediato ──────────────────────────── -->
```

**2.** Al final del archivo:

**Antes**

```html
  </section>
</app-layout>
```

**Después**

```html
  </section>

  <app-leaders-modal [target]="leadersTarget()" [title]="facade.course()?.courseName ?? ''" (close)="closeLeaders()" />
</app-layout>
```

### 2.14 `src/styles.scss`

Los menús ⋯ se dibujan fuera del modal (en la capa de superposición del CDK, que por defecto queda **debajo** del modal). Sin esta regla, el menú se abre pero queda tapado. Agréguela **al final** del archivo:

```scss
/* Los menús ⋯ (CDK) se dibujan fuera del modal: deben quedar por encima de él (modal = 1050). */
.cdk-overlay-container {
  z-index: 2000;
}
```

> Si ya tiene otra regla para `.cdk-overlay-container`, deje solo una y asegúrese de que su `z-index` sea mayor que 1050.

### 2.15 Pruebas (opcional)

Cuatro archivos nuevos (49 casos). Cubren: búsqueda sin tildes y agrupar por líder; el mapper (un origen desconocido se trata como «Sin líder»); el estado del modal (filtros, pestañas, respuesta tardía descartada, reintento tras un error); y el modal ya dibujado (nombre/correo de persona y líder, resumen, avisos del directorio, «Por líder», cierre con Escape/fondo/X, Escape que ya atendió un menú no cierra el modal, copiar correos y «Copiar correo del líder» deshabilitado si no hay líder). No llaman a ningún servicio real.

#### 2.15.1 `src/app/features/leaders/domain/leaders.model.spec.ts`

```ts
import { PersonLeader, fold, matchesSearch, toTeams } from './leaders.model';

const person = (over: Partial<PersonLeader> = {}): PersonLeader => ({
  email: 'ana@ejemplo.com', name: 'Ana Pérez', groupName: null,
  leaderEmail: 'jefe@ejemplo.com', leaderName: 'Juan Jefe', source: 'DATA_LAKE', ...over,
});

describe('leaders.model', () => {
  describe('fold', () => {
    it('pasa a minúsculas y quita tildes', () => {
      expect(fold('PÉREZ Núñez')).toBe('perez nunez');
    });
  });

  describe('matchesSearch', () => {
    it('sin texto deja pasar a todos', () => {
      expect(matchesSearch(person(), '   ')).toBeTrue();
    });

    it('encuentra por nombre sin importar tildes ni mayúsculas', () => {
      expect(matchesSearch(person(), 'perez')).toBeTrue();
      expect(matchesSearch(person(), 'PÉREZ')).toBeTrue();
    });

    it('encuentra por el correo o el nombre del líder', () => {
      expect(matchesSearch(person(), 'jefe@')).toBeTrue();
      expect(matchesSearch(person(), 'juan')).toBeTrue();
    });

    it('encuentra por el grupo', () => {
      expect(matchesSearch(person({ groupName: 'Seguridad vial' }), 'vial')).toBeTrue();
    });

    it('no encuentra lo que no está', () => {
      expect(matchesSearch(person(), 'zzz')).toBeFalse();
    });

    it('una persona sin líder no revienta con la búsqueda', () => {
      expect(matchesSearch(person({ leaderEmail: null, leaderName: null }), 'jefe')).toBeFalse();
    });
  });

  describe('toTeams', () => {
    it('agrupa por líder, el equipo más grande primero', () => {
      const teams = toTeams([
        person({ email: 'a@x.com', name: 'A', leaderEmail: 'l1@x.com', leaderName: 'Líder Uno' }),
        person({ email: 'b@x.com', name: 'B', leaderEmail: 'l2@x.com', leaderName: 'Líder Dos' }),
        person({ email: 'c@x.com', name: 'C', leaderEmail: 'l2@x.com', leaderName: 'Líder Dos' }),
      ]);

      expect(teams.map((t) => t.leaderEmail)).toEqual(['l2@x.com', 'l1@x.com']);
      expect(teams[0].people.map((p) => p.email)).toEqual(['b@x.com', 'c@x.com']);
    });

    it('las personas sin líder van juntas y al final, aunque sean más', () => {
      const teams = toTeams([
        person({ email: 'a@x.com', leaderEmail: null, leaderName: null, source: 'NONE' }),
        person({ email: 'b@x.com', leaderEmail: null, leaderName: null, source: 'NONE' }),
        person({ email: 'c@x.com', leaderEmail: 'l1@x.com' }),
      ]);

      expect(teams.map((t) => t.leaderEmail)).toEqual(['l1@x.com', null]);
      expect(teams[1].people.length).toBe(2);
    });

    it('una persona que está en dos grupos cuenta una sola vez por líder', () => {
      const teams = toTeams([
        person({ email: 'a@x.com', groupName: 'G1', leaderEmail: 'l1@x.com' }),
        person({ email: 'a@x.com', groupName: 'G2', leaderEmail: 'l1@x.com' }),
      ]);

      expect(teams.length).toBe(1);
      expect(teams[0].people.length).toBe(1);
    });

    it('toma el nombre del líder de quien lo traiga si el primero no lo tenía', () => {
      const teams = toTeams([
        person({ email: 'a@x.com', leaderEmail: 'l1@x.com', leaderName: null }),
        person({ email: 'b@x.com', leaderEmail: 'l1@x.com', leaderName: 'Líder Uno' }),
      ]);

      expect(teams[0].leaderName).toBe('Líder Uno');
    });

    it('con la lista vacía no hay equipos', () => {
      expect(toTeams([])).toEqual([]);
    });
  });
});
```

#### 2.15.2 `src/app/features/leaders/infraestructure/leaders.mapper.spec.ts`

```ts
import { PersonLeaderDto } from './leaders.dto';
import { toLeadersView, toPersonLeader } from './leaders.mapper';

const dto = (over: Partial<PersonLeaderDto> = {}): PersonLeaderDto => ({
  email: 'ana@ejemplo.com', name: 'Ana', groupName: null, leaderEmail: 'jefe@ejemplo.com', leaderName: 'Jefe', source: 'DATA_LAKE', ...over,
});

describe('leaders.mapper', () => {
  it('conserva el origen conocido', () => {
    expect(toPersonLeader(dto({ source: 'DIRECTORY' })).source).toBe('DIRECTORY');
  });

  it('un origen desconocido se trata como «sin líder»: nunca se inventa un líder', () => {
    expect(toPersonLeader(dto({ source: 'ALGO_NUEVO' })).source).toBe('NONE');
  });

  it('sin nombre usa el correo', () => {
    expect(toPersonLeader(dto({ name: '  ' })).name).toBe('ana@ejemplo.com');
  });

  it('un líder en blanco es «sin líder» y no arrastra nombre', () => {
    const mapped = toPersonLeader(dto({ leaderEmail: '   ', leaderName: 'Fantasma' }));
    expect(mapped.leaderEmail).toBeNull();
    expect(mapped.leaderName).toBeNull();
  });

  it('el grupo vacío queda en null', () => {
    expect(toPersonLeader(dto({ groupName: ' ' })).groupName).toBeNull();
  });

  it('toLeadersView tolera una lista nula', () => {
    const view = toLeadersView({
      title: 'G', total: 0, withLeader: 0, withoutLeader: 0, leadersCount: 0, directoryUnavailable: false, notChecked: false, people: null,
    });
    expect(view.people).toEqual([]);
  });
});
```

#### 2.15.3 `src/app/features/leaders/application/leaders.facade.spec.ts`

```ts
import { TestBed } from '@angular/core/testing';
import { Observable, Subject, of, throwError } from 'rxjs';
import { LeadersView, PersonLeader } from '../domain/leaders.model';
import { LeadersRepository } from '../domain/leaders.repository';
import { LeadersFacade } from './leaders.facade';

const person = (email: string, over: Partial<PersonLeader> = {}): PersonLeader => ({
  email, name: email.split('@')[0], groupName: null, leaderEmail: 'jefe@x.com', leaderName: 'Jefe', source: 'DATA_LAKE', ...over,
});

const view = (people: PersonLeader[], title = 'Grupo'): LeadersView => ({
  title, total: new Set(people.map((p) => p.email)).size,
  withLeader: 0, withoutLeader: 0, leadersCount: 0, directoryUnavailable: false, notChecked: false, people,
});

class FakeRepo extends LeadersRepository {
  group: () => Observable<LeadersView> = () => of(view([]));
  course: () => Observable<LeadersView> = () => of(view([]));
  calls: string[] = [];
  getForGroup(id: number) { this.calls.push(`group:${id}`); return this.group(); }
  getForCourse(id: number) { this.calls.push(`course:${id}`); return this.course(); }
}

describe('LeadersFacade', () => {
  let repo: FakeRepo;
  let facade: LeadersFacade;

  beforeEach(() => {
    repo = new FakeRepo();
    TestBed.configureTestingModule({ providers: [LeadersFacade, { provide: LeadersRepository, useValue: repo }] });
    facade = TestBed.inject(LeadersFacade);
  });

  it('un grupo consulta el endpoint del grupo y un curso el del curso', async () => {
    await facade.open({ kind: 'group', id: 7 });
    await facade.open({ kind: 'course', id: 9 });
    expect(repo.calls).toEqual(['group:7', 'course:9']);
  });

  it('carga y deja la vista lista', async () => {
    repo.group = () => of(view([person('a@x.com')]));
    await facade.open({ kind: 'group', id: 1 });

    expect(facade.load()).toBe('ready');
    expect(facade.people().length).toBe(1);
  });

  it('un error del API deja el mensaje y se puede reintentar', async () => {
    repo.group = () => throwError(() => new Error('boom'));
    await facade.open({ kind: 'group', id: 1 });
    expect(facade.load()).toBe('error');
    expect(facade.error()).toBeTruthy();

    repo.group = () => of(view([person('a@x.com')]));
    await facade.reload();
    expect(facade.load()).toBe('ready');
    expect(facade.error()).toBeNull();
  });

  describe('filtros', () => {
    beforeEach(async () => {
      repo.course = () => of(view([
        person('ana@x.com', { name: 'Ana', groupName: 'G1' }),
        person('beto@x.com', { name: 'Beto', groupName: 'G2', leaderEmail: null, leaderName: null, source: 'NONE' }),
        person('caro@x.com', { name: 'Caro', groupName: 'G2' }),
      ]));
      await facade.open({ kind: 'course', id: 1 });
    });

    it('lista los grupos para el filtro', () => {
      expect(facade.groups()).toEqual(['G1', 'G2']);
    });

    it('«Solo con líder» y «Solo sin líder»', () => {
      facade.setFilter('with');
      expect(facade.people().map((p) => p.email)).toEqual(['ana@x.com', 'caro@x.com']);
      facade.setFilter('without');
      expect(facade.people().map((p) => p.email)).toEqual(['beto@x.com']);
    });

    it('por grupo y por búsqueda, juntos', () => {
      facade.setGroup('G2');
      facade.setSearch('caro');
      expect(facade.people().map((p) => p.email)).toEqual(['caro@x.com']);
      expect(facade.hasFilters()).toBeTrue();
    });

    it('los equipos siguen los mismos filtros', () => {
      facade.setFilter('without');
      expect(facade.teams().length).toBe(1);
      expect(facade.teams()[0].leaderEmail).toBeNull();
    });

    it('quitar filtros los limpia todos', () => {
      facade.setFilter('with'); facade.setGroup('G1'); facade.setSearch('x');
      facade.clearFilters();
      expect(facade.hasFilters()).toBeFalse();
      expect(facade.people().length).toBe(3);
    });

    it('abrir otra consulta no hereda filtros ni pestaña', async () => {
      facade.setFilter('with'); facade.setTab('teams'); facade.setSearch('ana');
      await facade.open({ kind: 'course', id: 2 });
      expect(facade.filter()).toBe('all');
      expect(facade.tab()).toBe('people');
      expect(facade.search()).toBe('');
    });

    it('«personas mostradas» cuenta personas distintas aunque estén en dos grupos', async () => {
      repo.course = () => of(view([person('a@x.com', { groupName: 'G1' }), person('a@x.com', { groupName: 'G2' })]));
      await facade.open({ kind: 'course', id: 3 });
      expect(facade.people().length).toBe(2);
      expect(facade.shownCount()).toBe(1);
    });
  });

  describe('respuestas tardías', () => {
    it('la respuesta de una consulta anterior no pisa a la nueva', async () => {
      const slow = new Subject<LeadersView>();
      repo.group = () => slow;
      repo.course = () => of(view([person('nuevo@x.com')], 'Curso'));

      const first = facade.open({ kind: 'group', id: 1 });
      await facade.open({ kind: 'course', id: 2 });
      slow.next(view([person('viejo@x.com')], 'Viejo'));
      slow.complete();
      await first;

      expect(facade.view()?.title).toBe('Curso');
      expect(facade.people().map((p) => p.email)).toEqual(['nuevo@x.com']);
    });

    it('cerrar mientras carga descarta la respuesta', async () => {
      const slow = new Subject<LeadersView>();
      repo.group = () => slow;

      const pending = facade.open({ kind: 'group', id: 1 });
      facade.close();
      slow.next(view([person('a@x.com')]));
      slow.complete();
      await pending;

      expect(facade.view()).toBeNull();
      expect(facade.load()).toBe('idle');
    });
  });
});
```

#### 2.15.4 `src/app/features/leaders/presentation/leaders-modal/leaders-modal.component.spec.ts`

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { NEVER, Observable, of, throwError } from 'rxjs';
import { NotificationService } from '@shared/services/notification.service';
import { LeadersView, PersonLeader } from '../../domain/leaders.model';
import { LeadersService } from '../../infraestructure/leaders.service';
import { LeadersModalComponent } from './leaders-modal.component';

const person = (email: string, over: Partial<PersonLeader> = {}): PersonLeader => ({
  email, name: email.split('@')[0], groupName: null, leaderEmail: 'jefe@x.com', leaderName: 'Juan Jefe', source: 'DATA_LAKE', ...over,
});

const view = (people: PersonLeader[], over: Partial<LeadersView> = {}): LeadersView => ({
  title: 'Brigada', total: new Set(people.map((p) => p.email)).size,
  withLeader: people.filter((p) => p.leaderEmail).length, withoutLeader: people.filter((p) => !p.leaderEmail).length,
  leadersCount: 1, directoryUnavailable: false, notChecked: false, people, ...over,
});

describe('LeadersModalComponent', () => {
  let fixture: ComponentFixture<LeadersModalComponent>;
  let answer: () => Observable<LeadersView>;
  let notifications: jasmine.SpyObj<NotificationService>;
  const el = () => fixture.nativeElement as HTMLElement;
  const q = (sel: string) => el().querySelector<HTMLElement>(sel);
  const qa = (sel: string) => Array.from(el().querySelectorAll<HTMLElement>(sel));
  const rows = () => qa('tbody tr');

  async function open(people: PersonLeader[] | null, over: Partial<LeadersView> = {}) {
    answer = people ? () => of(view(people, over)) : () => NEVER;
    fixture.componentRef.setInput('target', { kind: 'group', id: 1 });
    fixture.componentRef.setInput('title', 'Brigada');
    await settle();
  }

  async function settle() {
    fixture.detectChanges();
    await fixture.whenStable();
    fixture.detectChanges();
  }

  beforeEach(async () => {
    notifications = jasmine.createSpyObj<NotificationService>('NotificationService', ['success', 'warning', 'error']);
    await TestBed.configureTestingModule({
      imports: [LeadersModalComponent],
      providers: [
        { provide: NotificationService, useValue: notifications },
        { provide: LeadersService, useValue: { getForGroup: () => answer(), getForCourse: () => answer() } },
      ],
    }).compileComponents();
    fixture = TestBed.createComponent(LeadersModalComponent);
  });

  afterEach(() => document.querySelectorAll('.cdk-overlay-container').forEach((o) => (o.innerHTML = '')));

  it('cerrado (sin objetivo) no dibuja nada', async () => {
    await settle();
    expect(q('.lm')).toBeNull();
  });

  it('muestra nombre y correo de la persona y nombre y correo del líder', async () => {
    await open([person('ana@x.com', { name: 'Ana Pérez' })]);

    const [row] = rows();
    expect(row.textContent).toContain('Ana Pérez');
    expect(row.textContent).toContain('ana@x.com');
    expect(row.textContent).toContain('Juan Jefe');
    expect(row.textContent).toContain('jefe@x.com');
    expect(row.textContent).toContain('DataLake');
  });

  it('mientras carga muestra el aviso de carga', async () => {
    await open(null);
    expect(q('.lm__state[role=status]')?.textContent).toContain('Buscando el líder');
  });

  it('el resumen cuenta personas, con líder, sin líder y líderes', async () => {
    await open([person('a@x.com'), person('b@x.com', { leaderEmail: null, leaderName: null, source: 'NONE' })], { leadersCount: 1 });
    const chips = qa('.lm-chip').map((c) => c.textContent!.replace(/\s+/g, ' ').trim());
    expect(chips).toEqual(['2 personas', '1 con líder', '1 sin líder', '1 líder']);
  });

  it('una persona sin líder se ve como tal y no tiene correo de líder', async () => {
    await open([person('b@x.com', { leaderEmail: null, leaderName: null, source: 'NONE' })]);
    const row = rows()[0];
    expect(row.textContent).toContain('Sin líder');
    expect(row.textContent).not.toContain('jefe@x.com');
  });

  it('un grupo vacío dice que no hay personas', async () => {
    await open([], { total: 0 });
    expect(q('.lm__state')?.textContent).toContain('No hay personas');
  });

  it('un error muestra el mensaje y «Reintentar» vuelve a consultar', async () => {
    // Es el mensaje que el API devuelve cuando el grupo ya no existe; el modal lo muestra tal cual.
    answer = () => throwError(() => new Error('El grupo no existe o fue eliminado.'));
    fixture.componentRef.setInput('target', { kind: 'group', id: 1 });
    await settle();
    expect(q('.lm__state')?.textContent).toContain('El grupo no existe o fue eliminado.');

    answer = () => of(view([person('a@x.com')]));
    q('.lm__state button')!.click();
    await settle();
    expect(rows().length).toBe(1);
  });

  it('avisa si el directorio activo no respondió para alguien', async () => {
    await open([person('a@x.com', { leaderEmail: null, leaderName: null, source: 'UNAVAILABLE' })], { directoryUnavailable: true });
    expect(q('.lm-notice[role=alert]')?.textContent).toContain('no respondió');
    expect(rows()[0].textContent).toContain('No se pudo consultar');
  });

  it('avisa si hubo personas sin consultar por el tope', async () => {
    await open([person('a@x.com', { leaderEmail: null, leaderName: null, source: 'NOT_CHECKED' })], { notChecked: true });
    expect(q('.lm-notice[role=status]')?.textContent).toContain('300');
  });

  it('el filtro «Solo sin líder» deja solo a quien no tiene', async () => {
    await open([person('a@x.com'), person('b@x.com', { leaderEmail: null, leaderName: null, source: 'NONE' })]);
    const select = q('#lm-filter') as HTMLSelectElement;
    select.value = 'without';
    select.dispatchEvent(new Event('change'));
    await settle();

    expect(rows().length).toBe(1);
    expect(rows()[0].textContent).toContain('b@x.com');
    expect(q('.lm__count')?.textContent).toContain('Mostrando 1 de 2');
  });

  it('la búsqueda filtra y, si nada coincide, ofrece quitar los filtros', async () => {
    await open([person('ana@x.com'), person('beto@x.com')]);
    const input = q('#lm-search') as HTMLInputElement;
    input.value = 'zzz';
    input.dispatchEvent(new Event('input'));
    await settle();

    expect(rows().length).toBe(0);
    expect(q('.lm__state--small')?.textContent).toContain('Ninguna persona coincide');

    q('.lm__state--small button')!.click();
    await settle();
    expect(rows().length).toBe(2);
  });

  it('el filtro de grupo solo aparece si hay más de un grupo', async () => {
    await open([person('a@x.com', { groupName: 'G1' })]);
    expect(q('#lm-group')).toBeNull();

    answer = () => of(view([person('a@x.com', { groupName: 'G1' }), person('b@x.com', { groupName: 'G2' })]));
    fixture.componentRef.setInput('target', { kind: 'course', id: 5 });
    await settle();
    expect(q('#lm-group')).toBeTruthy();
    expect(qa('thead th').map((th) => th.textContent!.trim())).toContain('Grupo');
  });

  it('«Por líder» agrupa el equipo de cada líder', async () => {
    await open([person('a@x.com'), person('b@x.com'), person('c@x.com', { leaderEmail: 'otro@x.com', leaderName: 'Otro' })]);
    qa('.lm-tab')[1].click();
    await settle();

    expect(rows().length).toBe(2);
    expect(rows()[0].textContent).toContain('Juan Jefe');
    expect(rows()[0].querySelector('.lm-col-count')?.textContent?.trim()).toBe('2');
  });

  it('Escape y el fondo cierran; hacer clic dentro no', async () => {
    await open([person('a@x.com')]);
    const closed = jasmine.createSpy('close');
    fixture.componentInstance.close.subscribe(closed);

    q('.lm')!.click();
    expect(closed).not.toHaveBeenCalled();

    q('.lm-backdrop')!.click();
    expect(closed).toHaveBeenCalledTimes(1);

    document.dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape' }));
    expect(closed).toHaveBeenCalledTimes(2);

    q('.lm__close')!.click();
    expect(closed).toHaveBeenCalledTimes(3);
  });

  it('Escape que ya atendió un menú ⋯ no cierra además el modal', async () => {
    await open([person('a@x.com')]);
    const closed = jasmine.createSpy('close');
    fixture.componentInstance.close.subscribe(closed);

    // El menú del CDK atiende Escape con preventDefault antes de que el evento llegue al documento.
    const menu = document.createElement('div');
    menu.addEventListener('keydown', (e) => e.preventDefault());
    document.body.appendChild(menu);
    menu.dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape', bubbles: true, cancelable: true }));
    menu.remove();

    expect(closed).not.toHaveBeenCalled();
  });

  it('el menú ⋯ copia el correo del líder', async () => {
    const write = spyOn(navigator.clipboard, 'writeText').and.resolveTo();
    await open([person('ana@x.com')]);

    q('.lm-more')!.click();
    await settle();
    const items = Array.from(document.querySelectorAll<HTMLElement>('.lm-menu__item'));
    expect(items.map((i) => i.textContent!.trim())).toEqual(['Copiar correo de la persona', 'Copiar correo del líder']);

    items[1].click();
    await settle();
    expect(write).toHaveBeenCalledOnceWith('jefe@x.com');
    expect(notifications.success).toHaveBeenCalled();
  });

  it('sin líder, «Copiar correo del líder» queda deshabilitado', async () => {
    await open([person('b@x.com', { leaderEmail: null, leaderName: null, source: 'NONE' })]);
    q('.lm-more')!.click();
    await settle();

    const leaderItem = Array.from(document.querySelectorAll<HTMLElement>('.lm-menu__item'))[1];
    expect(leaderItem.getAttribute('aria-disabled')).toBe('true');
  });

  it('en «Por líder», el menú copia los correos de todo el equipo', async () => {
    const write = spyOn(navigator.clipboard, 'writeText').and.resolveTo();
    await open([person('a@x.com'), person('b@x.com')]);
    qa('.lm-tab')[1].click();
    await settle();

    q('.lm-more')!.click();
    await settle();
    Array.from(document.querySelectorAll<HTMLElement>('.lm-menu__item'))[1].click();
    await settle();
    expect(write).toHaveBeenCalledOnceWith('a@x.com; b@x.com');
  });

  it('si el navegador no deja copiar, avisa en vez de callar', async () => {
    spyOn(navigator.clipboard, 'writeText').and.rejectWith(new Error('denied'));
    await open([person('ana@x.com')]);
    q('.lm-more')!.click();
    await settle();
    Array.from(document.querySelectorAll<HTMLElement>('.lm-menu__item'))[0].click();
    await settle();
    expect(notifications.warning).toHaveBeenCalled();
  });
});
```

### 2.16 Probar Angular

1. `ng build` sin errores. Pruebas opcionales: `ng test --include 'src/app/features/leaders/**/*.spec.ts'`. Si `ng test` del proyecto completo no compila por specs viejos ajenos, use un `tsconfig.spec` temporal que incluya solo esa carpeta.
2. **Grupos de usuarios:** en cada fila aparece, junto a Editar y Eliminar, el botón del organigrama **«Ver líderes»**. Al darle clic se abre el modal con el nombre del grupo.
3. **Alertas de un curso** (Módulo de Recordatorio → un curso → Alertas): aparece la sección **«¿Quién es el líder de cada persona?»** (solo si el curso tiene grupos asignados) con el botón **Ver líderes**.

---

## Probar de punta a punta

| # | Haga esto | Debe pasar |
|---|---|---|
| 1 | **Grupos de usuarios** → fila de un grupo → **Ver líderes** | Se abre el modal: cada persona con su nombre y correo y el nombre y correo de su líder. El resumen cuadra con la tabla |
| 2 | Compare 3 personas que usted conozca con su líder real | El líder mostrado es el correcto, con el origen **DataLake** o **Directorio activo** |
| 3 | Busque una persona sin líder en el DataLake pero con jefe en el directorio activo | Aparece con origen **Directorio activo** (en «Nueva solicitud» ese mismo jefe sale del directorio) |
| 4 | Busque una persona sin líder en ninguno | **Sin líder**, y en «Por líder» queda al final con «No recibirán copia» |
| 5 | Escriba «perez» en Buscar | Encuentra «Pérez» (sin importar tildes); también por correo o por nombre del líder |
| 6 | Pestaña **Por líder** → ⋯ de un líder → **Copiar correos del equipo** | Pega los correos separados por `;` |
| 7 | **Alertas de un curso** → **Ver líderes** | Igual, con la columna **Grupo** y el filtro por grupo |
| 8 | En el curso, deje activada **Su líder** en «Recordatorio» y use **Enviar alertas manualmente** con un grupo de **prueba** | El correo llega con copia al líder que mostraba el modal |

> **Ojo con la prueba 8:** el envío es **real**. Hágalo con un grupo de prueba cuyo líder sea usted o alguien avisado.

---

## Notas y límites

- **El reporte de resultados para líderes no usa esta regla.** Hoy el reporte («cada líder recibe solo a su equipo») busca a los líderes **solo en el DataLake** (así está en `CourseAlertJobService` y `CourseReportEmailComposer`, a propósito: el DataLake está en memoria y evita una consulta por persona). Consecuencia: una persona cuyo líder sale como **«Directorio activo»** sí le copia a su líder en los recordatorios, pero **ese líder no recibe el reporte de su equipo**. El modal lo dice en su nota al pie. Si quiere que el reporte use la misma regla, es un cambio aparte en esos dos archivos (y en sus pruebas); pídamelo y lo preparo.
- **Gerencia y dirección** siguen sin copiarse (ver la tabla del inicio). No cambié nada de eso.
- **Memoria de 30 minutos:** si alguien cambia de líder en el directorio activo, el cambio puede tardar hasta 30 minutos en verse (y hasta 60 si viene del DataLake, por la memoria que ya tenía). **«Volver a consultar»** ayuda cuando el directorio **falló**; no salta las memorias.
- **Grupos grandes:** la primera apertura puede tardar unos segundos (consultas al directorio de a 6 a la vez). Pasando de **300** personas sin líder en el DataLake, el resto sale **«Sin consultar»**. Las constantes `DirectoryParallelism` y `MaxDirectoryLookups` están al inicio de `LeaderLookup.cs`.
- **Vista del grupo vs. vista del curso:** en el grupo aparecen todos los integrantes, incluidos los que solo existen en el directorio (no en la tabla de usuarios); esos **no** quedan asignados a un curso, así que no aparecen en la vista del curso ni reciben sus correos. La vista del curso muestra a **todas** las personas asignadas (también quienes ya finalizaron, aunque a ellas no les lleguen recordatorios).
- **Permisos:** `GET api/leaders/...` pide solo sesión (`[Authorize]`), como los controladores de grupos y alertas. Cualquier persona con sesión que conozca un id puede ver nombres y correos de ese grupo o curso. Si quiere restringirlo, aplique al controlador el mismo control de permisos que use en otros módulos de administración.
- **Una persona que sale como su propio líder** (dato raro del directorio) se muestra como «Sin líder».
- **Qué se probó y qué no:**
  - API: compilación en .NET 10 (Docker, sin red), **146 pruebas en verde** (32 nuevas) y 4 «mutaciones» (romper a propósito la regla de nadie-es-su-propio-líder, la memoria, el tope de 300 y la copia al líder) que las pruebas detectaron.
  - Angular: `ng build` de producción sin errores, **49 pruebas en verde** y 4 mutaciones detectadas; además, las páginas reales de Grupos y de Alertas del curso en un navegador, con un API **falso**, en escritorio y celular (100 comprobaciones: modal, filtros, pestañas, menús ⋯ por encima del modal, copiar, estados de carga/error/vacío/directorio caído/sin consultar).
  - **No se probó** contra el DataLake ni contra Microsoft Graph reales, ni con su inicio de sesión, ni se envió ningún correo. Revise con 2 o 3 personas conocidas (pruebas 2 y 3) antes de confiar en el modal para un grupo grande.
- **Error ajeno al compilar:** al compilar el espejo del API apareció un error que no es de esta guía, en `DataLakeController.cs` (cerca de la línea 309: se usa `dataLakeFileClient` donde el parámetro se llama `fileClient`). Solo lo corregí en mi copia de prueba. Si su proyecto lo tiene, corríjalo igual.

## Volver atrás (opcional)

No hay base de datos que revertir.

- **API:** en `CourseAlertCopyResolver` devuelva el constructor y `GetLeaderAsync` a su versión anterior (DataLake y, si no, `GetManagerAsync`), quite las dos líneas de `ApplicationServiceRegistration`, y borre `LeadersController.cs` y los archivos nuevos de `CourseAlerts/Application` (`ILeaderLookup`, `LeaderLookup`, `LeadersConstants`, `LeadersViewDtos`, `ILeadersViewService`, `LeadersViewService`) junto con sus pruebas.
- **Angular:** quite el botón y el modal de `user-groups-list.page.html`, la sección y el modal de `course-alerts-course.page.html` (y lo que agregó en los dos `.ts`); borre la carpeta `features/leaders`. La regla de `.cdk-overlay-container` en `styles.scss` puede quedarse.
