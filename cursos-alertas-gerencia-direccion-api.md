# Guía API: copia a gerencia y dirección en las alertas de cursos

> **Prefijo DOCCB:** representa el prefijo real de proyectos y namespaces. Reemplázalo al pegar el código.
> Pantalla: [cursos-alertas-gerencia-direccion-angular.md](cursos-alertas-gerencia-direccion-angular.md).
> Nada de este código está compilado ni probado.

## 0. Qué cambia

| Opción | Comportamiento nuevo |
|---|---|
| Copia **Su gerencia** (bienvenida, recordatorio, urgente) | En copia van **todas las personas de la misma gerencia** del destinatario |
| Copia **Su dirección** | En copia van **todas las personas de la misma dirección** |
| Reporte a **Gerencia** / **Dirección** | Reciben el reporte todas las personas de las gerencias o direcciones presentes en el grupo; cada una ve **solo la gente de su unidad** (igual que el líder con su equipo) |

No hay que llamar más veces al Data Lake: `DataLakeOrganizationDirectory` ya tiene el maestro completo en memoria 60 minutos. Se compara por `ManagementCode` / `DirectionCode` y, si falta el código, por el nombre. No hay cambios de base de datos.

De paso se corrige un error: el **envío manual** del reporte a líderes encola el texto `LEADER` como correo y no llega a nadie.

---

## 1. Antes de desplegar (importante)

Las casillas marcadas como "Pronto" **ya se guardaban**. Al desplegar empiezan a enviar. Revisa cuáles están activas:

```sql
SELECT course_id,
       welcome_copy_management,  welcome_copy_direction,
       reminder_copy_management, reminder_copy_direction,
       urgent_copy_management,   urgent_copy_direction,
       report_to_management,     report_to_direction
FROM dbo.course_alert_settings
WHERE 1 IN (welcome_copy_management,  welcome_copy_direction,
            reminder_copy_management, reminder_copy_direction,
            urgent_copy_management,   urgent_copy_direction,
            report_to_management,     report_to_direction);
```

Si aparecen filas que nadie quiere activar todavía:

```sql
UPDATE dbo.course_alert_settings
SET welcome_copy_management = 0,  welcome_copy_direction = 0,
    reminder_copy_management = 0, reminder_copy_direction = 0,
    urgent_copy_management = 0,   urgent_copy_direction = 0,
    report_to_management = 0,     report_to_direction = 0;
```

Una configuración de reporte que solo tenga gerencia o dirección quedaría sin destinatarios después de este `UPDATE`.

### Volumen y privacidad

- **Volumen:** las copias son por cada correo. 150 pendientes con una dirección de 80 personas son unos 12.000 destinatarios, y un buzón de Exchange Online admite 10.000 al día. Cada persona de la unidad recibe un correo por cada compañero pendiente.
- **Límite por mensaje:** Exchange admite 500 destinatarios. Si las copias superan `MaxCopiesPerEmail`, el correo sale **sin la copia de gerencia/dirección** (conserva líder y correos manuales) y queda un aviso en el log.
- **Privacidad:** toda la unidad ve quién tiene el curso pendiente; el reporte lista nombres y estado.

---

## 2. `IOrganizationDirectory`

`DOCCB.Application/Features/CourseAlerts/Application/Interfaces/IOrganizationDirectory.cs`

Reemplaza el record (los dos parámetros nuevos van al final y son opcionales, así no se rompe quien ya lo construye):

```csharp
/// <summary>Una persona en el maestro de empleados: su líder, su gerencia y su dirección.</summary>
public sealed record OrganizationPerson(
    string Email,
    string FullName,
    string? LeaderEmail,
    string? ManagementName,
    string? DirectionName,
    string? ManagementCode = null,
    string? DirectionCode = null);
```

Agrega a la interfaz:

```csharp
/// <summary>Todo el maestro (personas con correo corporativo). Vacío si el DataLake está apagado o no responde. Nunca lanza.</summary>
Task<IReadOnlyCollection<OrganizationPerson>> GetAllAsync(CancellationToken ct);
```

### `DataLakeOrganizationDirectory`

Agrega el método, debajo de `FindByEmailsAsync`:

```csharp
public async Task<IReadOnlyCollection<OrganizationPerson>> GetAllAsync(CancellationToken ct) =>
    [.. (await GetEveryoneAsync(ct)).Values];
```

Y al final de `LoadAsync`, cambia la creación del record:

```csharp
return new OrganizationPerson(
    g.Key.ToLowerInvariant(), e.FullName, leaderEmail,
    e.ManagementName, e.DirectionName,
    e.ManagementCode, e.DirectionCode);
```

---

## 3. Helper de unidades (nuevo)

`.../CourseAlerts/Application/Helpers/OrganizationUnits.cs`

```csharp
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;

namespace DOCCB.Application.Features.CourseAlerts.Application.Helpers
{
    public enum OrganizationUnit
    {
        Management,
        Direction,
    }

    public static class OrganizationUnits
    {
        /// <summary>Código de la gerencia o dirección de la persona y, si falta, el nombre. null si no tiene.</summary>
        public static string? KeyOf(OrganizationPerson person, OrganizationUnit unit)
        {
            var (code, name) = unit == OrganizationUnit.Management
                ? (person.ManagementCode, person.ManagementName)
                : (person.DirectionCode, person.DirectionName);
            var key = string.IsNullOrWhiteSpace(code) ? name : code;

            return string.IsNullOrWhiteSpace(key) ? null : key.Trim().ToUpperInvariant();
        }

        /// <summary>Correos de quienes comparten la unidad con la persona (incluida ella).</summary>
        public static IReadOnlyList<string> EmailsInSameUnit(
            IEnumerable<OrganizationPerson> everyone, OrganizationPerson person, OrganizationUnit unit)
        {
            if (KeyOf(person, unit) is not { } key)
            {
                return [];
            }

            return everyone.Where(other => KeyOf(other, unit) == key).Select(other => other.Email).ToList();
        }
    }
}
```

---

## 4. Copias de las alertas

Reemplaza `.../CourseAlerts/Application/Services/CourseAlertCopyResolver.cs`:

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using DOCCB.Application.Features.CourseAlerts.Application.Helpers;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.Directory.Application.Exceptions;
using DOCCB.Application.Features.Directory.Application.Interfaces;
using static DOCCB.Application.Features.CourseAlerts.Application.Helpers.CourseAlertSettingsRules;

namespace DOCCB.Application.Features.CourseAlerts.Application.Services
{
    /// <summary>Scoped: lo usan los composers, que corren en el scope de cada correo.</summary>
    public class CourseAlertCopyResolver(
        IOrganizationDirectory organization,
        IGraphDirectoryService directory,
        IConfiguration configuration,
        ILogger<CourseAlertCopyResolver> logger) : ICourseAlertCopyResolver
    {
        private const int DefaultMaxCopies = 450;
        /// <summary>Exchange Online: 500 destinatarios por mensaje, contando el "Para".</summary>
        private const int HardMaxCopies = 499;

        private readonly IOrganizationDirectory _organization = organization;
        private readonly IGraphDirectoryService _directory = directory;
        private readonly IConfiguration _configuration = configuration;
        private readonly ILogger<CourseAlertCopyResolver> _logger = logger;

        private int MaxCopies =>
            int.TryParse(_configuration["CourseAlerts:MaxCopiesPerEmail"], out var value)
                ? Math.Clamp(value, 0, HardMaxCopies)
                : DefaultMaxCopies;

        public async Task<IReadOnlyList<string>> ResolveAsync(CourseAlertRecipients copy, string userEmail, CancellationToken ct)
        {
            var copies = new List<string>(copy.Emails);

            if (copy.Leader && await GetLeaderAsync(userEmail, ct) is { } leader)
            {
                copies.Add(leader);
            }

            if (copy.Management || copy.Direction)
            {
                var withUnits = Clean(copies.Concat(await GetUnitEmailsAsync(copy, userEmail, ct)), userEmail);
                if (withUnits.Count <= MaxCopies)
                {
                    return withUnits;
                }

                // Un mensaje que pasa el límite se rechaza completo: mejor sin la unidad que sin correo.
                _logger.LogWarning(
                    "Copias de {User}: {Count} superan el máximo de {Max}; se envía sin gerencia ni dirección.",
                    userEmail, withUnits.Count, MaxCopies);
            }

            return Clean(copies, userEmail);
        }

        private static List<string> Clean(IEnumerable<string> emails, string userEmail) =>
            emails
                .Select(email => email.Trim().ToLowerInvariant())
                .Where(email => email.Length > 0 && !email.Equals(userEmail, StringComparison.OrdinalIgnoreCase))
                .Distinct()
                .ToList();

        private async Task<List<string>> GetUnitEmailsAsync(CourseAlertRecipients copy, string userEmail, CancellationToken ct)
        {
            var person = (await _organization.FindByEmailsAsync([userEmail], ct)).Values.FirstOrDefault();
            if (person is null)
            {
                _logger.LogWarning("{User} no está en el maestro: sin copia a gerencia ni dirección.", userEmail);
                return [];
            }

            var everyone = await _organization.GetAllAsync(ct);
            var emails = new List<string>();

            if (copy.Management)
            {
                emails.AddRange(OrganizationUnits.EmailsInSameUnit(everyone, person, OrganizationUnit.Management));
            }

            if (copy.Direction)
            {
                emails.AddRange(OrganizationUnits.EmailsInSameUnit(everyone, person, OrganizationUnit.Direction));
            }

            return emails;
        }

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
    }
}
```

Configuración (`appsettings.json` o la de cada ambiente), dentro de `CourseAlerts`:

```json
"MaxCopiesPerEmail": 450
```

Con `0` se apagan las copias de gerencia y dirección sin tocar la base; líder y correos manuales se siguen enviando.

---

## 5. Destinatarios del reporte

### 5.1 Constantes

`CourseAlertConstants`:

```csharp
public const string RoleManagement = "MANAGEMENT";
public const string RoleDirection = "DIRECTION";
public const string UnitWithoutPeople = "Ninguna persona del grupo pertenece a la unidad de este destinatario.";
```

### 5.2 Interfaz (nueva)

`.../Interfaces/ICourseReportRecipientResolver.cs`

```csharp
using static DOCCB.Application.Features.CourseAlerts.Application.Helpers.CourseAlertSettingsRules;

namespace DOCCB.Application.Features.CourseAlerts.Application.Interfaces
{
    public interface ICourseReportRecipientResolver
    {
        /// <summary>Quién recibe el reporte de una asignación y por qué (rol, correo). No falla si el DataLake no responde.</summary>
        Task<List<(string Role, string Email)>> ResolveAsync(int assignmentId, CourseAlertRecipients to, CancellationToken ct);
    }
}
```

### 5.3 Servicio (nuevo)

`.../Services/CourseReportRecipientResolver.cs`

```csharp
using Microsoft.Extensions.Logging;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.CourseAlerts.Application.Constants;
using DOCCB.Application.Features.CourseAlerts.Application.Helpers;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Domain.Entities;
using static DOCCB.Application.Features.CourseAlerts.Application.Helpers.CourseAlertSettingsRules;

namespace DOCCB.Application.Features.CourseAlerts.Application.Services
{
    public class CourseReportRecipientResolver(
        ITransactionExecutorHelper transactionHelper,
        IOrganizationDirectory organization,
        ILogger<CourseReportRecipientResolver> logger) : ICourseReportRecipientResolver
    {
        private readonly ITransactionExecutorHelper _transactionHelper = transactionHelper;
        private readonly IOrganizationDirectory _organization = organization;
        private readonly ILogger<CourseReportRecipientResolver> _logger = logger;

        /// <summary>
        /// Los "otros correos" reciben el grupo completo. Cada líder recibe su equipo.
        /// Gerencia y dirección: todas las personas de las unidades presentes en el grupo.
        /// </summary>
        public async Task<List<(string Role, string Email)>> ResolveAsync(
            int assignmentId, CourseAlertRecipients to, CancellationToken ct)
        {
            var recipients = to.Emails.Select(email => (Role: CourseAlertConstants.RoleEmail, Email: email)).ToList();
            if (!to.Leader && !to.Management && !to.Direction)
            {
                return recipients;
            }

            var members = await GetMemberEmailsAsync(assignmentId);
            var people = (await _organization.FindByEmailsAsync(members, ct)).Values.ToList();
            if (people.Count == 0)
            {
                _logger.LogWarning(
                    "Reporte de la asignación {AssignmentId}: el DataLake no respondió o no encontró a nadie del grupo.",
                    assignmentId);
                return recipients;
            }

            if (to.Leader)
            {
                recipients.AddRange(people
                    .Select(person => person.LeaderEmail)
                    .Where(leader => !string.IsNullOrWhiteSpace(leader))
                    .Distinct(StringComparer.OrdinalIgnoreCase)
                    .Select(leader => (CourseAlertConstants.RoleLeader, leader!)));
            }

            if (to.Management || to.Direction)
            {
                var everyone = await _organization.GetAllAsync(ct);

                if (to.Management)
                {
                    AddUnit(OrganizationUnit.Management, CourseAlertConstants.RoleManagement);
                }

                if (to.Direction)
                {
                    AddUnit(OrganizationUnit.Direction, CourseAlertConstants.RoleDirection);
                }

                void AddUnit(OrganizationUnit unit, string role)
                {
                    var keys = people.Select(p => OrganizationUnits.KeyOf(p, unit)).OfType<string>().ToHashSet();
                    recipients.AddRange(everyone
                        .Where(p => OrganizationUnits.KeyOf(p, unit) is { } key && keys.Contains(key))
                        .Select(p => (role, p.Email)));
                }
            }

            return recipients;
        }

        /// <summary>Correos de las personas de una asignación.</summary>
        private async Task<IReadOnlyList<string>> GetMemberEmailsAsync(int assignmentId) =>
            await _transactionHelper.ExecuteQueryAsync<IReadOnlyList<string>>(async unitOfWork =>
                await unitOfWork.Repository<CourseAssignmentUser>().GetListAsync(
                    u => u.AssignmentId == assignmentId && u.User.CorportativeEmail != "",
                    selector: q => q.Select(u => u.User.CorportativeEmail))) ?? [];
    }
}
```

Registro en `ApplicationServiceRegistration`, junto a `ICourseAlertCopyResolver`:

```csharp
services.AddScoped<ICourseReportRecipientResolver, CourseReportRecipientResolver>();
```

### 5.4 `CourseAlertJobService`

1. En el constructor cambia `IOrganizationDirectory organization,` por `ICourseReportRecipientResolver reportRecipients,` y su campo:

```csharp
private readonly ICourseReportRecipientResolver _reportRecipients = reportRecipients;
```

2. Cambia el `foreach` de destinatarios:

```csharp
foreach (var (role, email) in await _reportRecipients.ResolveAsync(assignment.AssignmentId, to, ct))
```

3. En la vista previa de ese mismo bloque, cambia `To = ...`:

```csharp
To = role switch
{
    CourseAlertConstants.RoleLeader => $"{email} (líder: su equipo)",
    CourseAlertConstants.RoleManagement => $"{email} (su gerencia)",
    CourseAlertConstants.RoleDirection => $"{email} (su dirección)",
    _ => email,
},
```

4. **Borra** los métodos `GetReportRecipientsAsync` y `GetMemberEmailsAsync`.

### 5.5 `CourseAlertSendNowService`

1. Constructor: agrega `ICourseReportRecipientResolver reportRecipients,`.

2. Reemplaza desde el `if (recipients.Count == 0 && pendingUserIds.Count == 0)` hasta antes de `var queued = ...`:

```csharp
var now = timeProvider.GetUtcNow().UtcDateTime;
var stamp = now.Ticks;
var items = new List<CourseEmailQueueItem>();
foreach (var assignmentId in requestedIds)
{
    // En el reporte, líder, gerencia y dirección dependen de la gente de cada grupo.
    var forAssignment = recipients;
    if (request.UseConfiguredRecipients && alertType == EmailAlertTypes.CourseResultsReport)
    {
        var configured = await reportRecipients.ResolveAsync(assignmentId, ReportTo(settings), ct);
        forAssignment = configured.Concat(recipients).Distinct(StringComparerTuple).ToList();
    }

    foreach (var (role, email) in forAssignment)
    {
        var key = $"MANUAL:{alertType}:{assignmentId}:{role}:{email}:{stamp}";
        items.Add(CourseEmailQueueFactory.ForRecipient(alertType, assignmentId, email, role, key, now, requestedBy));
    }
}

// Un correo por persona pendiente (con AssignmentUserId): el composer por-persona arma el
// correo y el dispatcher genera la notificación in-app al enviarse.
foreach (var assignmentUserId in pendingUserIds)
{
    var key = $"MANUAL:{alertType}:PERSON:{assignmentUserId}:{stamp}";
    items.Add(CourseEmailQueueFactory.ForPersonId(alertType, assignmentUserId, key, now, requestedBy));
}

if (items.Count == 0)
    return Error(CourseAlertConstants.SendNowNoRecipients);
```

3. En `ResolveRecipients` **borra** estas líneas (el error del texto `LEADER`):

```csharp
// El líder tiene composer propio solo en el reporte (arma el equipo del líder).
if (alertType == EmailAlertTypes.CourseResultsReport && configured.Leader)
    result.Add((CourseAlertConstants.RoleLeader, CourseAlertConstants.RoleLeader));
```

### 5.6 `CourseReportEmailComposer`

Reemplaza desde `var recipient = item.RecipientEmail;` hasta el cierre del `if (forLeader) { ... }`:

```csharp
var recipient = item.RecipientEmail;
var forLeader = item.RecipientRole == CourseAlertConstants.RoleLeader;
OrganizationUnit? unit = item.RecipientRole switch
{
    CourseAlertConstants.RoleManagement => OrganizationUnit.Management,
    CourseAlertConstants.RoleDirection => OrganizationUnit.Direction,
    _ => null,
};

if (forLeader)
{
    people = people
        .Where(p => string.Equals(organization.GetValueOrDefault(p.Email)?.LeaderEmail, recipient, StringComparison.OrdinalIgnoreCase))
        .ToList();

    if (people.Count == 0)
    {
        return CourseEmailComposition.Skip(CourseAlertConstants.LeaderWithoutTeam);
    }
}
else if (unit is { } scope)
{
    var owner = (await _organization.FindByEmailsAsync([recipient], ct)).Values.FirstOrDefault();
    var key = owner is null ? null : OrganizationUnits.KeyOf(owner, scope);
    people = key is null
        ? []
        : people
            .Where(p => organization.GetValueOrDefault(p.Email) is { } member && OrganizationUnits.KeyOf(member, scope) == key)
            .ToList();

    if (people.Count == 0)
    {
        return CourseEmailComposition.Skip(CourseAlertConstants.UnitWithoutPeople);
    }
}
```

Más abajo, reemplaza la línea de `groupName`:

```csharp
var scopeLabel = unit switch
{
    OrganizationUnit.Management => "tu gerencia",
    OrganizationUnit.Direction => "tu dirección",
    _ => forLeader ? "tu equipo" : null,
};
var groupName = scopeLabel is null ? assignment.GroupName : $"{assignment.GroupName} · {scopeLabel}";
```

y la de `subject`:

```csharp
var subject = scopeLabel is null
    ? $"Avance del curso {assignment.CourseName} · {assignment.GroupName}"
    : $"Avance de {scopeLabel} en el curso {assignment.CourseName}";
```

(`using DOCCB.Application.Features.CourseAlerts.Application.Helpers;` ya está.)

---

## 6. Pruebas

En `UserGroupsDataLakeValidationTests`, dentro de `FakeOrganization` (si no, no compila):

```csharp
public Task<IReadOnlyCollection<OrganizationPerson>> GetAllAsync(CancellationToken ct) =>
    Task.FromResult<IReadOnlyCollection<OrganizationPerson>>([.. everyone.Values]);
```

`DOCCB.Infraestructure.Tests/Features/CourseAlerts/OrganizationUnitsTests.cs`

```csharp
using DOCCB.Application.Features.CourseAlerts.Application.Helpers;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts
{
    public class OrganizationUnitsTests
    {
        private static readonly OrganizationPerson[] Everyone =
        [
            new("a@x.co", "A", null, "TI", "Finanzas", "G1", "D1"),
            new("b@x.co", "B", null, "TI", "Operaciones", "G1", "D2"),
            new("c@x.co", "C", null, "Compras", "Finanzas", "G2", "D1"),
            new("d@x.co", "D", null, null, null),
        ];

        [Fact]
        public void Agrupa_por_gerencia_y_por_direccion()
        {
            Assert.Equal(new[] { "a@x.co", "b@x.co" },
                OrganizationUnits.EmailsInSameUnit(Everyone, Everyone[0], OrganizationUnit.Management));
            Assert.Equal(new[] { "a@x.co", "c@x.co" },
                OrganizationUnits.EmailsInSameUnit(Everyone, Everyone[0], OrganizationUnit.Direction));
        }

        [Fact]
        public void Sin_unidad_no_copia_a_nadie()
        {
            Assert.Empty(OrganizationUnits.EmailsInSameUnit(Everyone, Everyone[3], OrganizationUnit.Management));
        }
    }
}
```

---

## 7. Verificación

> Con datos reales, las copias van a personas reales. Prueba en un ambiente con un maestro de prueba o con el envío controlado.

1. Ejecuta la consulta de la sección 1.
2. `dotnet build` y `dotnet test`.
3. Vista previa (dry run) de las alertas: cada destinatario del reporte aparece con `(su gerencia)` o `(su dirección)`. Las copias de recordatorios se muestran solo como "Gerencia" / "Dirección".
4. Envía a un grupo pequeño: el correo lleva en copia a los de la unidad, sin repetir al destinatario.
5. Con `MaxCopiesPerEmail: 1`, el correo sale sin la unidad y el log avisa.
6. Envío manual del reporte a líderes: ahora sí llega a cada líder.
7. Reporte a gerencia: el destinatario solo ve a la gente de su gerencia.

En el envío manual de recordatorio o urgente, las copias de cada persona pendiente se aplican **aunque** desmarques "Incluir los destinatarios configurados" (ya pasaba con el líder; ahora el volumen puede ser mucho mayor).
