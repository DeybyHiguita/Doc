# Guía: datos de usuarios por el administrador (SQL + API + Angular)

Pantalla **Datos de usuarios** (`/datos-usuarios`), solo para administradores: llenar o corregir **los datos base de «Mis datos»** de otra persona cuando ella no puede (falla el directorio, no le carga el formulario, no sabe qué poner). Reutiliza todo lo que ya existe: la misma tabla de usuarios, las mismas reglas de «Mis datos» y sus mismos componentes de Angular. Si el directorio de Microsoft falla, **el administrador escribe los datos a mano**.

> **Prefijo DOCCB:** representa el prefijo real de los proyectos y namespaces; `DOCCbDbContext` es su DbContext (y `TestDOCCbDbContext` el de las pruebas). Reemplácelos al pegar el código.

## Qué hace

| Pregunta | Dónde se responde |
|---|---|
| ¿A quién le lleno los datos? | **Buscador**: por nombre o correo, entre quienes ya están en la aplicación **y** en el directorio de Microsoft |
| ¿Y si el directorio no responde? | La búsqueda sigue con quienes ya están en la aplicación, avisa que el directorio falló y ofrece **Abrir por correo**: escribe el correo corporativo y la ficha se abre igual |
| ¿Qué se llena? | **Ficha**: los mismos bloques de «Mis datos» (datos personales, hijos y contacto de emergencia, formación académica, información profesional), todos editables |
| ¿Se llena sola? | Si la persona es nueva y el directorio responde, se pre-llenan nombres, teléfono, fecha de nacimiento (si el directorio la trae) y documento (del maestro de usuarios). Cada dato pre-llenado lleva la etiqueta **Del directorio** para que el administrador lo revise |
| ¿Qué pasa si el directorio falla en la ficha? | Aviso «No se pudo consultar el directorio» con **Reintentar directorio**; todos los campos quedan vacíos y editables |
| ¿Y los términos y condiciones? | **Nunca los acepta el administrador.** Quedan *pendientes*; la persona los acepta la próxima vez que guarde en «Mis datos» |

Acciones: buscar, **⋯ → Completar / Editar datos** o **Copiar correo** (en cada fila), **Abrir por correo**, **Guardar datos** y **Cancelar**.

Quién la usa: los roles con el permiso `datos-usuarios` (el script se lo da a **SuperUsuario**; a otros roles se les asigna en *Roles y permisos*). El API responde 403 a los demás.

## Cómo funciona

### Flujo

1. **Buscar** (`GET /api/UserDataAdmin/search?q=`): junta las personas de la aplicación y las del directorio, sin repetir, y marca cuáles ya tienen datos (**Con datos / Sin datos**).
2. **Abrir la ficha** (`GET /api/UserDataAdmin/profile?email=`):
   - Si la persona **ya existe**, devuelve lo guardado (no consulta el directorio).
   - Si es **nueva**, consulta el directorio y el maestro de usuarios para pre-llenar, y dice qué pasó: `Ok`, `NotFound` (no está en el directorio) o `Unavailable` (Microsoft no respondió).
3. **Guardar** (`POST /api/UserDataAdmin/save`): valida las mismas reglas de «Mis datos», revisa que el correo personal no sea de otra persona y guarda con el mismo servicio de «Mis datos» (`SaveUserAsync` / `UpdateUserAsync`), así que crea o actualiza **las mismas tablas**: usuario, hijos, contacto de emergencia, estudios y experiencia.

### De dónde sale cada dato (persona nueva)

| Dato | Fuente | Si el directorio falla |
|---|---|---|
| Nombres, apellidos, nombre completo | Directorio (`givenName`, `surname`, `displayName`) | A mano |
| Teléfono | Directorio (`mobilePhone`), normalizado a 10 dígitos | A mano |
| Fecha de nacimiento | Directorio (`birthday`), si la trae | A mano |
| Lugar de nacimiento | Ciudad del directorio (`city`): revísela, puede no ser donde nació | A mano |
| Documento | **Maestro de usuarios** (si existe, queda bloqueado, igual que en «Mis datos») | A mano |
| Correo personal, dirección, hijos, contacto de emergencia, estudios, experiencia | Siempre a mano | A mano |

### Decisiones y reglas

| Tema | Decisión |
|---|---|
| Términos y condiciones (habeas data) | Los acepta **solo la persona**. El API fuerza `TermsAndConditions = false` al guardar como administrador. Para que la persona pueda aceptarlos después, `UpdateUserAsync` ahora los guarda **una sola vez** (acepta, nunca revoca): sin ese cambio «Mis datos» los pediría en cada guardado |
| Persona nueva | Se crea igual que en «Mis datos»: rol *Básico* (o *Compensación y Beneficios* según su configuración). Queda activa aunque los términos estén pendientes |
| Persona inactiva | No se edita: se muestra la ficha bloqueada con el aviso «Actívela en Administración de usuarios». Evita reactivar a alguien sin querer, porque `UpdateUserAsync` reactiva |
| Documento | Si el maestro de usuarios tiene el documento de esa persona, ese manda (como en «Mis datos»); si el maestro falla, se guarda el que escribió el administrador |
| Nombres al editar | «Mis datos» nunca actualizaba nombres (vienen del token). Como aquí se escriben a mano, el administrador **sí** los puede corregir (`updateNames: true`) |
| Reglas de datos | Las mismas que el formulario de «Mis datos» y se repiten en el servidor: teléfono de exactamente 10 dígitos, documento numérico, mayor de 18 años, correo personal obligatorio y con formato válido, largos de columna |
| Correo personal repetido | El índice único `IX_users_mail` ya lo impide; el API lo revisa antes y responde un mensaje claro |
| Auditoría | Ya registrada: la pantalla de auditoría muestra al **administrador** (el usuario del token) como quien hizo el cambio, módulo *Usuarios* |
| Correo corporativo | Se normaliza (minúsculas, sin espacios) y es la llave de la persona; en la ficha va bloqueado |

## Orden de despliegue

1. **SQL** (parte 1): crea la página **Datos de usuarios** y se la da a SuperUsuario. No crea tablas.
2. **API** (parte 2).
3. **Angular** (parte 3). No hay que instalar nada.

> Si publica Angular antes que el API, el buscador mostrará su error con el botón **Reintentar**.

No hay llaves nuevas en `appsettings`: el directorio usa el mismo `GraphServiceClient` que ya usan las demás pantallas.

Antes de empezar haga un commit en ambos proyectos.

---

## Parte 1. Base de datos

### 1.1 `DOCCB.Infraestructure/Persistence/Scripts SQL/Updates/DatosUsuariosAdmin.sql` (nuevo)

Se puede ejecutar varias veces y funciona igual si ya aplicó (o no) el script del menú administrable.

```sql
/* =====================================================================
   Datos de usuarios (administración): la página para llenar o corregir
   los datos de "Mis datos" de otra persona.
   Base de datos: DB · Esquema: dbo · Motor: SQL Server.
   Idempotente: se puede ejecutar varias veces sin duplicar nada.

   1. Crea la página "Datos de usuarios" (path datos-usuarios) en Administración.
   2. Se la da a SuperUsuario (los demás roles se asignan en Roles y permisos).

   No crea tablas ni cambia ninguna existente: los datos se guardan en las
   mismas tablas de "Mis datos". Funciona igual si ya aplicó (o no) el
   script del menú administrable.
   ===================================================================== */
SET NOCOUNT ON;
SET XACT_ABORT ON;
GO

BEGIN TRANSACTION;

IF NOT EXISTS (SELECT 1 FROM dbo.menu WHERE path IN (N'datos-usuarios', N'/datos-usuarios'))
BEGIN
    INSERT INTO dbo.menu (name, menu_group, path, icon, id_parent, sort_order)
    SELECT N'Datos de usuarios',
           N'Administración',
           N'datos-usuarios',
           N'fa-solid fa-address-card',
           NULL,
           ISNULL(MAX(sort_order), 0) + 10
    FROM dbo.menu
    WHERE id_parent IS NULL;

    /* Si ya usa el menú administrable, la página entra al grupo Administración. */
    IF COL_LENGTH('dbo.menu', 'id_menu_group') IS NOT NULL
        EXEC sp_executesql N'
            UPDATE m
            SET id_menu_group = (SELECT TOP 1 id_menu_group FROM dbo.menu_group WHERE name = N''Administración'')
            FROM dbo.menu m
            WHERE m.path = N''datos-usuarios'';';
END;

DECLARE @superRole INT = (SELECT id FROM dbo.roles WHERE name = N'SuperUsuario');
DECLARE @page INT = (SELECT id_menu FROM dbo.menu WHERE path IN (N'datos-usuarios', N'/datos-usuarios'));

IF @superRole IS NOT NULL AND @page IS NOT NULL
   AND NOT EXISTS (SELECT 1 FROM dbo.permissions
                   WHERE id_role = @superRole AND id_menu = @page AND is_active = 1)
BEGIN
    INSERT INTO dbo.permissions (id_menu, id_role, is_active, updated_by, updated_date)
    VALUES (@page, @superRole, 1, NULL, SYSDATETIME());
END;

COMMIT TRANSACTION;
GO

/* Verificación: debe salir SuperUsuario con datos-usuarios. */
SELECT r.name AS rol, m.name AS menu, m.path, p.is_active
FROM dbo.permissions p
JOIN dbo.roles r ON r.id = p.id_role
JOIN dbo.menu  m ON m.id_menu = p.id_menu
WHERE m.path IN (N'datos-usuarios', N'/datos-usuarios');
GO
```

Ejecútelo en la base. El resultado debe mostrar a `SuperUsuario` con `datos-usuarios`. La página queda al final de *Administración*.

---

## Parte 2. API

| Archivo | Acción |
|---|---|
| `DOCCB.Application/Features/UserDataAdmin/Application/` (7 archivos) | Nuevo |
| `WebApp/Controllers/UserDataAdminController.cs` | Nuevo |
| `DOCCB.Application/Features/Users/Application/Interfaces/IUserService.cs` | Agregar 1 línea |
| `DOCCB.Application/Features/Users/Application/Services/UserService.cs` | 1 método nuevo y 2 cambios pequeños |
| `DOCCB.Application/ApplicationServiceRegistration.cs` | Agregar 4 líneas |
| `WebApp/Common/ResponseConstants/ApiResponseConstants.cs` | Agregar 1 constante |
| `DOCCB.Infraestructure.Tests/Features/UserDataAdmin/` (3 archivos) | Nuevo (opcional) |

No hay migración de EF ni entidades nuevas: se usan las tablas de «Mis datos».

### 2.1 `DOCCB.Application/Features/UserDataAdmin/Application/Constants/UserDataAdminConstants.cs` (nuevo)

`PagePath` es la llave del permiso: debe ser igual al `path` que crea el script.

```csharp
namespace DOCCB.Application.Features.UserDataAdmin.Application.Constants
{
    public static class UserDataAdminConstants
    {
        /// <summary>Path de la página en dbo.menu: es la llave del permiso (RequirePermission).</summary>
        public const string PagePath = "datos-usuarios";

        public const int SearchMinLength = 2;
        public const int SearchMaxResults = 25;

        /// <summary>Qué pasó al consultar el directorio de Microsoft (Entra ID) para la persona.</summary>
        public const string DirectoryOk = "Ok";
        public const string DirectoryNotFound = "NotFound";
        public const string DirectoryUnavailable = "Unavailable";
        public const string DirectoryNotQueried = "NotQueried";

        /// <summary>Nombres de campo que el API pre-llena (los mismos de la ficha de Angular).</summary>
        public const string FieldDocumentId = "documentId";
        public const string FieldName = "name";
        public const string FieldFamilyName = "familyName";
        public const string FieldDisplayName = "displayName";
        public const string FieldPhone = "phone";
        public const string FieldBirthDate = "birthDate";
        public const string FieldPlaceOfBirth = "placeOfBirth";

        public const string InvalidEmail = "Escriba un correo corporativo válido.";
        public const string PersonalEmailInUse = "El correo personal ya está registrado para otra persona.";
        public const string MissingPersonalData = "Faltan los datos personales.";
    }
}
```

### 2.2 `DOCCB.Application/Features/UserDataAdmin/Application/DTOs/UserDataAdminDtos.cs` (nuevo)

La ficha devuelve la misma forma que ya usa «Mis datos» (hijos, contacto, estudios, experiencia) más lo que necesita esta pantalla: si existe, si está activa, si aceptó términos, qué pasó con el directorio y qué campos se pre-llenaron.

```csharp
using DOCCB.Application.Features.Users.Application.DTOs;

namespace DOCCB.Application.Features.UserDataAdmin.Application.DTOs
{
    /// <summary>Resultado del buscador: personas de la aplicación + personas del directorio.</summary>
    public sealed class UserDataAdminSearchDto
    {
        /// <summary>false si Microsoft no respondió: solo se muestran las personas que ya están en la aplicación.</summary>
        public bool DirectoryAvailable { get; set; } = true;

        public List<UserDataAdminSearchItemDto> Items { get; set; } = [];
    }

    public sealed class UserDataAdminSearchItemDto
    {
        public string Email { get; set; } = string.Empty;
        public string DisplayName { get; set; } = string.Empty;
        public string? JobTitle { get; set; }

        /// <summary>true si la persona ya tiene registro en dbo.users (ya llenó "Mis datos" o alguien lo hizo por ella).</summary>
        public bool InApp { get; set; }
    }

    /// <summary>Todo lo que la ficha necesita para una persona: lo guardado o, si es nueva, lo que se pudo pre-llenar.</summary>
    public sealed class UserDataAdminProfileDto
    {
        /// <summary>Correo corporativo normalizado (minúsculas).</summary>
        public string Email { get; set; } = string.Empty;

        /// <summary>true si ya existe en dbo.users.</summary>
        public bool Exists { get; set; }

        public bool IsActive { get; set; } = true;

        /// <summary>La persona aceptó los términos y condiciones. Solo ella puede aceptarlos.</summary>
        public bool TermsAccepted { get; set; }

        /// <summary>Ok | NotFound | Unavailable | NotQueried (las personas que ya existen no se consultan).</summary>
        public string DirectoryStatus { get; set; } = "NotQueried";

        /// <summary>El documento viene del maestro de usuarios: el API lo vuelve a poner al guardar.</summary>
        public bool DocumentFromMaster { get; set; }

        /// <summary>Campos que se llenaron desde el directorio o el maestro (para marcarlos en la ficha).</summary>
        public List<string> PrefilledFields { get; set; } = [];

        public UserDataAdminPersonalDto PersonalData { get; set; } = new();
        public List<RelativeDto> Relatives { get; set; } = [];
        public EmergencyContactDto EmergencyContact { get; set; } = new();
        public List<EducationDto> Education { get; set; } = [];
        public List<WorkExperienceDto> WorkExperience { get; set; } = [];
    }

    /// <summary>Igual que PersonalDataDto, pero la fecha puede venir vacía (no se supo de dónde sacarla).</summary>
    public sealed class UserDataAdminPersonalDto
    {
        public string DocumentId { get; set; } = string.Empty;
        public string Email { get; set; } = string.Empty;
        public string CorpEmail { get; set; } = string.Empty;
        public string Name { get; set; } = string.Empty;
        public string FamilyName { get; set; } = string.Empty;
        public string DisplayName { get; set; } = string.Empty;
        public string Phone { get; set; } = string.Empty;
        public string Address { get; set; } = string.Empty;
        public DateTime? BirthDate { get; set; }
        public string PlaceOfBirth { get; set; } = string.Empty;
    }
}
```

### 2.3 `DOCCB.Application/Features/UserDataAdmin/Application/Interfaces/IUserDataAdminService.cs` (nuevo)

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.UserDataAdmin.Application.DTOs;
using DOCCB.Application.Features.Users.Application.DTOs;

namespace DOCCB.Application.Features.UserDataAdmin.Application.Interfaces
{
    public interface IUserDataAdminService
    {
        /// <summary>Busca por nombre o correo en la aplicación y en el directorio. Si el directorio falla, avisa y sigue.</summary>
        Task<ResponseDto<UserDataAdminSearchDto>> SearchAsync(string? term, CancellationToken ct = default);

        /// <summary>La ficha de una persona: lo guardado, o si es nueva lo que se pudo pre-llenar (directorio + maestro).</summary>
        Task<ResponseDto<UserDataAdminProfileDto>> GetProfileAsync(string? email, CancellationToken ct = default);

        /// <summary>Crea o actualiza los datos de la persona. Los términos y condiciones no los acepta quien guarda.</summary>
        Task<ResponseDto<string>> SaveAsync(UserInfoRequestDto userInfo);
    }
}
```

### 2.4 `DOCCB.Application/Features/UserDataAdmin/Application/Interfaces/IDirectoryProfileReader.cs` (nuevo)

Lee **un** perfil del directorio. Es una interfaz aparte para poder probar el servicio sin llamar a Microsoft.

```csharp
namespace DOCCB.Application.Features.UserDataAdmin.Application.Interfaces
{
    /// <summary>Lo que Entra ID sabe de una persona y sirve para pre-llenar la ficha. Todo es opcional salvo el correo.</summary>
    public sealed record DirectoryProfile(
        string Email,
        string DisplayName,
        string? GivenName,
        string? Surname,
        string? JobTitle,
        string? MobilePhone,
        string? City,
        DateOnly? Birthday);

    public interface IDirectoryProfileReader
    {
        /// <summary>
        /// El perfil de la persona en Entra ID, o null si no existe allí.
        /// Lanza DirectoryUnavailableException si Microsoft falló, limitó las peticiones o no respondió.
        /// La fecha de nacimiento es de mejor esfuerzo: si no se puede leer, viene null y el resto sigue.
        /// </summary>
        Task<DirectoryProfile?> GetByEmailAsync(string email, CancellationToken ct);
    }
}
```

### 2.5 `DOCCB.Application/Features/UserDataAdmin/Application/Helpers/UserDataAdminRules.cs` (nuevo)

Normaliza correo y teléfono y valida los datos con las mismas reglas de «Mis datos». Es código puro, sin base de datos.

```csharp
using System.Net.Mail;
using DOCCB.Application.Features.UserDataAdmin.Application.Constants;
using DOCCB.Application.Features.Users.Application.DTOs;

namespace DOCCB.Application.Features.UserDataAdmin.Application.Helpers
{
    /// <summary>
    /// Reglas de los datos del usuario: las mismas que valida "Mis datos" en Angular (teléfono de 10 dígitos,
    /// documento numérico, mayor de edad) más los largos máximos de las columnas, para devolver un mensaje claro
    /// en vez de un error de SQL.
    /// </summary>
    public static class UserDataAdminRules
    {
        public const int MinAge = 18;
        private const int PhoneDigits = 10;

        /// <summary>minúsculas y sin espacios; null si no es un correo válido.</summary>
        public static string? NormalizeEmail(string? value)
        {
            return IsValidEmail(value) ? value!.Trim().ToLowerInvariant() : null;
        }

        public static bool IsValidEmail(string? value)
        {
            if (string.IsNullOrWhiteSpace(value))
            {
                return false;
            }

            var text = value.Trim();
            if (text.Length > 100 || !MailAddress.TryCreate(text, out var address) || address.Address != text)
            {
                return false;
            }

            // "juan@empresa" no sirve: el dominio necesita un punto en medio.
            var host = address.Host;
            return host.Contains('.') && !host.StartsWith('.') && !host.EndsWith('.');
        }

        /// <summary>
        /// El teléfono del directorio ("+57 300 123 4567") a 10 dígitos. Si no se puede dejar en 10 dígitos
        /// devuelve vacío: es mejor que la persona lo escriba a pre-llenar algo que la ficha va a rechazar.
        /// </summary>
        public static string NormalizePhone(string? raw)
        {
            var digits = new string((raw ?? string.Empty).Where(char.IsAsciiDigit).ToArray());

            if (digits.Length == PhoneDigits + 2 && digits.StartsWith("57", StringComparison.Ordinal))
            {
                digits = digits[2..];
            }

            return digits.Length == PhoneDigits ? digits : string.Empty;
        }

        public static int AgeOn(DateTime birthDate, DateTime today)
        {
            var age = today.Year - birthDate.Year;
            if (today.Month < birthDate.Month || (today.Month == birthDate.Month && today.Day < birthDate.Day))
            {
                age--;
            }

            return age;
        }

        /// <summary>Lista de errores legibles; vacía si los datos se pueden guardar.</summary>
        public static List<string> Validate(UserInfoRequestDto? info, DateTime utcNow)
        {
            var errors = new List<string>();
            var person = info?.PersonalData;

            if (info is null || person is null)
            {
                errors.Add(UserDataAdminConstants.MissingPersonalData);
                return errors;
            }

            if (!IsValidEmail(person.CorpEmail))
            {
                errors.Add(UserDataAdminConstants.InvalidEmail);
            }

            if (!IsValidEmail(person.Email))
            {
                errors.Add("Escriba un correo personal válido (máximo 100 caracteres).");
            }

            Required(person.Name, "El nombre", 100, errors);
            Required(person.DisplayName, "El nombre completo", 100, errors);
            MaxLength(person.FamilyName, "El apellido", 100, errors);
            Required(person.Address, "La dirección", 100, errors);
            Required(person.PlaceOfBirth, "El lugar de nacimiento", 100, errors);

            var document = person.DocumentId?.Trim() ?? string.Empty;
            if (document.Length == 0 || document.Length > 30 || !document.All(char.IsAsciiDigit))
            {
                errors.Add("El documento es obligatorio y solo lleva números (máximo 30).");
            }

            var phone = person.Phone?.Trim() ?? string.Empty;
            if (phone.Length != PhoneDigits || !phone.All(char.IsAsciiDigit))
            {
                errors.Add("El teléfono debe tener exactamente 10 dígitos.");
            }

            ValidateBirthDate(person.BirthDate, utcNow, errors);
            ValidateSections(info, utcNow, errors);

            return errors;
        }

        private static void ValidateBirthDate(DateTime birthDate, DateTime utcNow, List<string> errors)
        {
            var today = utcNow.Date;

            if (birthDate.Year < 1900)
            {
                errors.Add("La fecha de nacimiento es obligatoria.");
            }
            else if (birthDate.Date > today)
            {
                errors.Add("La fecha de nacimiento no puede ser futura.");
            }
            else if (AgeOn(birthDate.Date, today) < MinAge)
            {
                errors.Add($"La persona debe tener al menos {MinAge} años.");
            }
        }

        private static void ValidateSections(UserInfoRequestDto info, DateTime utcNow, List<string> errors)
        {
            if (info.EmergencyContact is { } emergency)
            {
                MaxLength(emergency.Name, "El nombre del contacto de emergencia", 200, errors);
                MaxLength(emergency.Phone, "El teléfono del contacto de emergencia", 50, errors);
                MaxLength(emergency.Relationship, "El parentesco del contacto de emergencia", 100, errors);
            }

            var row = 0;
            foreach (var relative in info.Relatives ?? [])
            {
                row++;
                Required(relative.Name, $"El nombre del hijo/a {row}", 200, errors);
                MaxLength(relative.Gender, $"El género del hijo/a {row}", 10, errors);

                if (relative.BirthDate.Date > utcNow.Date)
                {
                    errors.Add($"La fecha de nacimiento del hijo/a {row} no puede ser futura.");
                }
            }

            row = 0;
            foreach (var study in info.Education ?? [])
            {
                row++;
                Required(study.Institution, $"La institución del estudio {row}", 300, errors);
                Required(study.Degree, $"El título del estudio {row}", 200, errors);
                MaxLength(study.StudyType, $"El tipo del estudio {row}", 100, errors);
            }

            row = 0;
            foreach (var job in info.WorkExperience ?? [])
            {
                row++;
                Required(job.Company, $"La empresa de la experiencia {row}", 300, errors);
                Required(job.Position, $"El cargo de la experiencia {row}", 200, errors);
            }
        }

        private static void Required(string? value, string label, int max, List<string> errors)
        {
            var text = value?.Trim() ?? string.Empty;
            if (text.Length == 0)
            {
                errors.Add($"{label} es obligatorio.");
            }
            else if (text.Length > max)
            {
                errors.Add($"{label} no puede superar {max} caracteres.");
            }
        }

        private static void MaxLength(string? value, string label, int max, List<string> errors)
        {
            if ((value?.Trim().Length ?? 0) > max)
            {
                errors.Add($"{label} no puede superar {max} caracteres.");
            }
        }
    }
}
```

### 2.6 `DOCCB.Application/Features/UserDataAdmin/Application/Services/GraphDirectoryProfileReader.cs` (nuevo)

Busca a la persona por `mail` y luego por `userPrincipalName`. Si Microsoft falla lanza `DirectoryUnavailableException` (la misma que ya usa el resto del directorio). La fecha de nacimiento (`birthday`) se pide aparte y **sin hacer fallar** la consulta: si no hay permiso o no viene, simplemente no se pre-llena.

```csharp
using Microsoft.Graph;
using Microsoft.Graph.Models;
using Microsoft.Graph.Models.ODataErrors;
using DOCCB.Application.Features.Directory.Application.Exceptions;
using DOCCB.Application.Features.UserDataAdmin.Application.Interfaces;

namespace DOCCB.Application.Features.UserDataAdmin.Application.Services
{
    /// <summary>
    /// Lee el perfil de una persona en Entra ID con el mismo cliente de Graph que ya usa GraphDirectoryService.
    /// Busca por mail y luego por UPN (igual que FindByEmailsAsync). La fecha de nacimiento (la propiedad de
    /// Graph se llama "birthday") se pide aparte y solo para esa persona: es de mejor esfuerzo.
    /// </summary>
    public class GraphDirectoryProfileReader(GraphServiceClient graph) : IDirectoryProfileReader
    {
        private static readonly string[] ProfileFields =
            ["id", "displayName", "givenName", "surname", "mail", "userPrincipalName", "jobTitle", "mobilePhone", "city"];

        public async Task<DirectoryProfile?> GetByEmailAsync(string email, CancellationToken ct)
        {
            Microsoft.Graph.Models.User? user;

            try
            {
                var escaped = email.Replace("'", "''");
                user = await FindAsync($"mail eq '{escaped}'", ct)
                       ?? await FindAsync($"userPrincipalName eq '{escaped}'", ct);
            }
            catch (ODataError ex)
            {
                throw new DirectoryUnavailableException(ex);
            }
            catch (HttpRequestException ex)
            {
                throw new DirectoryUnavailableException(ex);
            }

            if (user is null)
            {
                return null;
            }

            var birthday = await ReadBirthdayAsync(user.Id, ct);

            return new DirectoryProfile(
                (user.Mail ?? user.UserPrincipalName ?? email).ToLowerInvariant(),
                user.DisplayName ?? string.Empty,
                user.GivenName,
                user.Surname,
                user.JobTitle,
                user.MobilePhone,
                user.City,
                birthday);
        }

        private async Task<Microsoft.Graph.Models.User?> FindAsync(string filter, CancellationToken ct)
        {
            var response = await graph.Users.GetAsync(request =>
            {
                request.QueryParameters.Filter = filter;
                request.QueryParameters.Select = ProfileFields;
                request.QueryParameters.Top = 1;
            }, ct);

            return response?.Value?.FirstOrDefault();
        }

        /// <summary>Sin permiso, sin dato o sin respuesta: null. La ficha deja el campo para que lo escriba el administrador.</summary>
        private async Task<DateOnly?> ReadBirthdayAsync(string? userId, CancellationToken ct)
        {
            if (string.IsNullOrWhiteSpace(userId))
            {
                return null;
            }

            try
            {
                var detail = await graph.Users[userId].GetAsync(
                    request => request.QueryParameters.Select = ["id", "birthday"], ct);

                // Graph devuelve 0001-01-01 cuando la persona no tiene fecha.
                return detail?.Birthday is { Year: >= 1900 } birthday
                    ? DateOnly.FromDateTime(birthday.UtcDateTime)
                    : null;
            }
            catch (ODataError)
            {
                return null;
            }
            catch (HttpRequestException)
            {
                return null;
            }
        }
    }
}
```

### 2.7 `DOCCB.Application/Features/UserDataAdmin/Application/Services/UserDataAdminService.cs` (nuevo)

La búsqueda, la ficha y el guardado. Si el directorio falla en la búsqueda, devuelve `DirectoryAvailable = false` y solo a quienes ya están en la aplicación; si falla en la ficha, devuelve `Unavailable` con todo vacío.

```csharp
using DOCCB.Application.Common;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.Directory.Application.Exceptions;
using DOCCB.Application.Features.Directory.Application.Interfaces;
using DOCCB.Application.Features.UserDataAdmin.Application.Constants;
using DOCCB.Application.Features.UserDataAdmin.Application.DTOs;
using DOCCB.Application.Features.UserDataAdmin.Application.Helpers;
using DOCCB.Application.Features.UserDataAdmin.Application.Interfaces;
using DOCCB.Application.Features.UserManagement.Application.Interfaces;
using DOCCB.Application.Features.Users.Application.DTOs;
using DOCCB.Application.Features.Users.Application.Interfaces;
using DOCCB.Domain.Entities;

namespace DOCCB.Application.Features.UserDataAdmin.Application.Services
{
    public class UserDataAdminService(ITransactionExecutorHelper transactionExecutor,
                                      IUserSearchRepository userSearchRepository,
                                      IGraphDirectoryService directory,
                                      IDirectoryProfileReader profileReader,
                                      IUserManagementService userManagementService,
                                      IUserService userService) : IUserDataAdminService
    {
        private readonly ITransactionExecutorHelper _transactionHelper = transactionExecutor;
        private readonly IUserSearchRepository _userSearchRepository = userSearchRepository;
        private readonly IGraphDirectoryService _directory = directory;
        private readonly IDirectoryProfileReader _profileReader = profileReader;
        private readonly IUserManagementService _userManagementService = userManagementService;
        private readonly IUserService _userService = userService;

        public async Task<ResponseDto<UserDataAdminSearchDto>> SearchAsync(string? term, CancellationToken ct = default)
        {
            var clean = term?.Trim() ?? string.Empty;
            var result = new UserDataAdminSearchDto();

            if (clean.Length < UserDataAdminConstants.SearchMinLength)
            {
                return ResponseDtoHelper.CreateSuccessResponseDto(result);
            }

            var items = new Dictionary<string, UserDataAdminSearchItemDto>(StringComparer.OrdinalIgnoreCase);

            var local = await _userSearchRepository.SearchAsync(clean, UserDataAdminConstants.SearchMaxResults, ct);
            foreach (var user in local.Where(u => !string.IsNullOrWhiteSpace(u.Email) && u.DisplayName != ConstantsValues.SystemUserName))
            {
                items[user.Email!.Trim()] = new UserDataAdminSearchItemDto
                {
                    Email = user.Email!.Trim().ToLowerInvariant(),
                    DisplayName = user.DisplayName,
                    JobTitle = user.JobTitle,
                    InApp = true,
                };
            }

            try
            {
                var found = await _directory.SearchAsync(clean, UserDataAdminConstants.SearchMaxResults, ct);
                foreach (var person in found)
                {
                    if (items.TryGetValue(person.Email, out var existing))
                    {
                        existing.JobTitle ??= person.JobTitle;
                        continue;
                    }

                    items[person.Email] = new UserDataAdminSearchItemDto
                    {
                        Email = person.Email,
                        DisplayName = person.DisplayName,
                        JobTitle = person.JobTitle,
                        InApp = false,
                    };
                }
            }
            catch (DirectoryUnavailableException)
            {
                // Microsoft no respondió: no es un error. Se sigue con las personas de la aplicación
                // y la pantalla avisa que puede escribir el correo a mano.
                result.DirectoryAvailable = false;
            }

            result.Items = [.. items.Values
                .OrderBy(i => i.DisplayName, StringComparer.CurrentCultureIgnoreCase)
                .Take(UserDataAdminConstants.SearchMaxResults)];

            return ResponseDtoHelper.CreateSuccessResponseDto(result);
        }

        public async Task<ResponseDto<UserDataAdminProfileDto>> GetProfileAsync(string? email, CancellationToken ct = default)
        {
            var normalized = UserDataAdminRules.NormalizeEmail(email);
            if (normalized is null)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<UserDataAdminProfileDto>(UserDataAdminConstants.InvalidEmail);
            }

            var profile = await FindLocalAsync(normalized);
            var masterDocument = await GetMasterDocumentAsync(normalized);

            if (profile is not null)
            {
                // La persona ya existe: se muestra lo guardado. Solo se completa el documento si falta y el maestro lo tiene.
                profile.DocumentFromMaster = masterDocument is not null;
                if (masterDocument is not null && string.IsNullOrWhiteSpace(profile.PersonalData.DocumentId))
                {
                    profile.PersonalData.DocumentId = masterDocument;
                    profile.PrefilledFields.Add(UserDataAdminConstants.FieldDocumentId);
                }

                return ResponseDtoHelper.CreateSuccessResponseDto(profile);
            }

            return ResponseDtoHelper.CreateSuccessResponseDto(await BuildNewProfileAsync(normalized, masterDocument, ct));
        }

        public async Task<ResponseDto<string>> SaveAsync(UserInfoRequestDto userInfo)
        {
            var errors = UserDataAdminRules.Validate(userInfo, DateTime.UtcNow);
            if (errors.Count > 0)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<string>(errors);
            }

            Normalize(userInfo);

            var emailTaken = await _transactionHelper.ExecuteQueryAsync<bool?>(
                async unitOfWork =>
                {
                    var other = await unitOfWork.Repository<User>().GetAsync(
                        expr: u => u.Email == userInfo.PersonalData.Email && u.CorportativeEmail != userInfo.PersonalData.CorpEmail);

                    return other is not null;
                });

            if (emailTaken == true)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<string>(UserDataAdminConstants.PersonalEmailInUse);
            }

            return await _userService.StoreUserDataAsAdminAsync(userInfo);
        }

        private async Task<UserDataAdminProfileDto?> FindLocalAsync(string email)
        {
            return await _transactionHelper.ExecuteQueryAsync<UserDataAdminProfileDto?>(
                async unitOfWork =>
                {
                    var user = await unitOfWork.Repository<User>().GetAsync(
                        expr: u => u.CorportativeEmail == email,
                        includeList: [i => i.Children, i => i.EmergencyContacts, i => i.Educations, i => i.Experiences]);

                    return user is null ? null : MapLocal(user);
                });
        }

        /// <summary>El maestro de usuarios puede faltar o estar dañado: eso nunca debe impedir abrir la ficha.</summary>
        private async Task<string?> GetMasterDocumentAsync(string email)
        {
            try
            {
                var response = await _userManagementService.GetUserDocumentFromUsersMaster(email);
                return response is { HasError: false } && !string.IsNullOrWhiteSpace(response.Response)
                    ? response.Response.Trim()
                    : null;
            }
            catch (Exception)
            {
                return null;
            }
        }

        private async Task<UserDataAdminProfileDto> BuildNewProfileAsync(string email, string? masterDocument, CancellationToken ct)
        {
            var profile = new UserDataAdminProfileDto
            {
                Email = email,
                Exists = false,
                IsActive = true,
                TermsAccepted = false,
                DirectoryStatus = UserDataAdminConstants.DirectoryNotFound,
                PersonalData = new UserDataAdminPersonalDto { CorpEmail = email },
            };

            DirectoryProfile? found = null;
            try
            {
                found = await _profileReader.GetByEmailAsync(email, ct);
            }
            catch (DirectoryUnavailableException)
            {
                profile.DirectoryStatus = UserDataAdminConstants.DirectoryUnavailable;
            }

            if (found is not null)
            {
                profile.DirectoryStatus = UserDataAdminConstants.DirectoryOk;
                ApplyDirectory(profile, found);
            }
            else if (profile.DirectoryStatus != UserDataAdminConstants.DirectoryUnavailable)
            {
                profile.DirectoryStatus = UserDataAdminConstants.DirectoryNotFound;
            }

            if (masterDocument is not null)
            {
                profile.PersonalData.DocumentId = masterDocument;
                profile.DocumentFromMaster = true;
                profile.PrefilledFields.Add(UserDataAdminConstants.FieldDocumentId);
            }

            return profile;
        }

        private static void ApplyDirectory(UserDataAdminProfileDto profile, DirectoryProfile found)
        {
            var person = profile.PersonalData;

            Fill(profile, UserDataAdminConstants.FieldName, found.GivenName, value => person.Name = value);
            Fill(profile, UserDataAdminConstants.FieldFamilyName, found.Surname, value => person.FamilyName = value);
            Fill(profile, UserDataAdminConstants.FieldDisplayName, found.DisplayName, value => person.DisplayName = value);
            Fill(profile, UserDataAdminConstants.FieldPhone, UserDataAdminRules.NormalizePhone(found.MobilePhone), value => person.Phone = value);
            Fill(profile, UserDataAdminConstants.FieldPlaceOfBirth, found.City, value => person.PlaceOfBirth = value);

            if (found.Birthday is { } birthday)
            {
                person.BirthDate = birthday.ToDateTime(TimeOnly.MinValue);
                profile.PrefilledFields.Add(UserDataAdminConstants.FieldBirthDate);
            }
        }

        private static void Fill(UserDataAdminProfileDto profile, string field, string? value, Action<string> assign)
        {
            if (string.IsNullOrWhiteSpace(value))
            {
                return;
            }

            assign(value.Trim());
            profile.PrefilledFields.Add(field);
        }

        private static UserDataAdminProfileDto MapLocal(User user)
        {
            var emergency = user.EmergencyContacts?.FirstOrDefault();

            return new UserDataAdminProfileDto
            {
                Email = user.CorportativeEmail.Trim().ToLowerInvariant(),
                Exists = true,
                IsActive = user.IsActive,
                TermsAccepted = user.TermsAndConditionsAccepted,
                DirectoryStatus = UserDataAdminConstants.DirectoryNotQueried,
                PersonalData = new UserDataAdminPersonalDto
                {
                    DocumentId = user.UserCode ?? string.Empty,
                    Email = user.Email,
                    CorpEmail = user.CorportativeEmail,
                    Name = user.Name,
                    FamilyName = user.FamilyName,
                    DisplayName = user.DisplayName,
                    Phone = user.Phone,
                    Address = user.Address ?? string.Empty,
                    BirthDate = user.DateOfBirth.Year < 1900 ? null : user.DateOfBirth,
                    PlaceOfBirth = user.PlaceOfBirth ?? string.Empty,
                },
                Relatives = [.. (user.Children ?? []).Select(c => new RelativeDto
                {
                    Name = c.Name,
                    BirthDate = c.BirthDate,
                    Gender = c.Gender,
                })],
                EmergencyContact = new EmergencyContactDto
                {
                    Name = emergency?.ContactName ?? string.Empty,
                    Phone = emergency?.PhonePrimary ?? string.Empty,
                    Relationship = emergency?.Relationship ?? string.Empty,
                },
                Education = [.. (user.Educations ?? []).Select(e => new EducationDto
                {
                    Institution = e.Institution,
                    Degree = e.Degree,
                    GraduationDate = e.EndDate,
                    StudyType = e.StydyType,
                })],
                WorkExperience = [.. (user.Experiences ?? []).Select(w => new WorkExperienceDto
                {
                    Company = w.Company,
                    Position = w.Position,
                    StartDate = w.StartDate ?? DateTime.MinValue,
                    EndDate = w.EndDate,
                })],
            };
        }

        /// <summary>Recorta los textos y garantiza que ninguna sección llegue nula al guardado.</summary>
        private static void Normalize(UserInfoRequestDto info)
        {
            var person = info.PersonalData;
            person.CorpEmail = person.CorpEmail.Trim().ToLowerInvariant();
            person.Email = person.Email.Trim();
            person.DocumentId = person.DocumentId.Trim();
            person.Phone = person.Phone.Trim();
            person.Name = person.Name.Trim();
            person.DisplayName = person.DisplayName?.Trim();
            person.FamilyName = person.FamilyName?.Trim() ?? string.Empty;
            person.Address = person.Address.Trim();
            person.PlaceOfBirth = person.PlaceOfBirth.Trim();

            info.EmergencyContact ??= new EmergencyContactDto();
            info.Relatives ??= [];
            info.Education ??= [];
            info.WorkExperience ??= [];
        }
    }
}
```

### 2.8 `WebApp/Controllers/UserDataAdminController.cs` (nuevo)

`[RequirePermission("datos-usuarios")]` en la clase: solo entra quien tenga la página. Tres acciones: `GET search`, `GET profile` y `POST save`, cada una con su `try/catch`.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using DOCCB.Application.Features.UserDataAdmin.Application.Constants;
using DOCCB.Application.Features.UserDataAdmin.Application.Interfaces;
using DOCCB.Application.Features.Users.Application.DTOs;
using DOCCB.WebApp.Authorization;
using DOCCB.WebApp.Common;
using DOCCB.WebApp.Common.Helper;

namespace DOCCB.WebApp.Controllers
{
    /// <summary>
    /// Datos de usuarios: el administrador llena o corrige "Mis datos" de otra persona.
    /// Solo entran los roles con la página "datos-usuarios" (el script se la da a SuperUsuario).
    /// </summary>
    [ApiController]
    [Route("api/[controller]")]
    [Authorize]
    [RequirePermission(UserDataAdminConstants.PagePath)]
    public class UserDataAdminController(IUserDataAdminService userDataAdminService) : ControllerBase
    {
        private readonly IUserDataAdminService _userDataAdminService = userDataAdminService;

        /// <summary>GET ?q=maria: personas de la aplicación y del directorio. Si Microsoft falla, directoryAvailable = false.</summary>
        [HttpGet("search")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> Search([FromQuery] string? q, CancellationToken ct)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _userDataAdminService.SearchAsync(q, ct);
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = ApiResponseConstants.UserDataAdminErrorMessage });
            }
        }

        /// <summary>GET ?email=ana@empresa.com: la ficha (lo guardado o, si es nueva, lo que se pudo pre-llenar).</summary>
        [HttpGet("profile")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetProfile([FromQuery] string? email, CancellationToken ct)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _userDataAdminService.GetProfileAsync(email, ct);
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = ApiResponseConstants.UserDataAdminErrorMessage });
            }
        }

        /// <summary>POST: crea o actualiza los datos de la persona indicada en personalData.corpEmail.</summary>
        [HttpPost("save")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> Save([FromBody] UserInfoRequestDto userInfo)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                // Quién guarda queda en la auditoría (módulo "Usuarios") con el correo del token.
                var result = await _userDataAdminService.SaveAsync(userInfo);
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = ApiResponseConstants.UserDataAdminErrorMessage });
            }
        }
    }
}
```

### 2.9 `DOCCB.Application/Features/Users/Application/Interfaces/IUserService.cs`

Debajo de `Task<ResponseDto<string>> StoreUserDataAsync(UserInfoRequestDto userInfo);` agregue:

```csharp
        Task<ResponseDto<string>> StoreUserDataAsAdminAsync(UserInfoRequestDto userInfo);
```

### 2.10 `DOCCB.Application/Features/Users/Application/Services/UserService.cs`

Tres cambios. No hace falta ningún `using` nuevo: el método usa los mismos que `StoreUserDataAsync`.

**1. Método nuevo.** Péguelo justo encima de `public async Task<UserRole?> GetRoleInfoByUser(string userEmail)`:

```csharp
        /// <summary>
        /// Un administrador llena o corrige los datos de otra persona. Reglas:
        /// los términos y condiciones los acepta solo la persona (aquí nunca se aceptan), el documento del maestro
        /// manda igual que en "Mis datos", y una persona inactiva no se edita (se activa primero en Administración de usuarios).
        /// </summary>
        public async Task<ResponseDto<string>> StoreUserDataAsAdminAsync(UserInfoRequestDto userInfo)
        {
            try
            {
                using var unitOfWork = _unitOfWorkFactory.CreateUnitOfWork();
                var existing = await unitOfWork.Repository<User>()
                                .GetAsync(expr: u => u.CorportativeEmail == userInfo.PersonalData.CorpEmail);

                if (existing is not null && !existing.IsActive)
                {
                    return ResponseDtoHelper.CreateErrorResponseDto<string>(
                        "La persona está inactiva. Actívela en Administración de usuarios antes de editar sus datos.");
                }

                try
                {
                    var userFromMaster = await _userManagementService.GetUserDocumentFromUsersMaster(userInfo.PersonalData.CorpEmail);

                    if (userFromMaster is not null && !userFromMaster.HasError)
                        userInfo.PersonalData.DocumentId = userFromMaster.Response;
                }
                catch (Exception)
                {
                    // Sin maestro se guarda el documento que escribió el administrador.
                }

                userInfo.TermsAndConditions = false;

                return existing is null
                    ? await SaveUserAsync(userInfo)
                    : await UpdateUserAsync(userInfo, updateNames: true);
            }
            catch (Exception ex) when (ex is DbUpdateException or SqlException or TimeoutException or ArgumentException or InvalidOperationException)
            {
                var message = $"An error occurred while saving user data -> {ex.Message}\n" +
                              $"InnerException: {ex.InnerException}";
                return ResponseDtoHelper.CreateErrorResponseDto<string>(message);
            }
        }
```

**2. Parámetro nuevo en `UpdateUserAsync`.** Cambie la firma (la llamada que ya existe en `StoreUserDataAsync` sigue igual):

```csharp
// Antes
        private async Task<ResponseDto<string>> UpdateUserAsync(UserInfoRequestDto userInfo)
// Después
        private async Task<ResponseDto<string>> UpdateUserAsync(UserInfoRequestDto userInfo, bool updateNames = false)
```

**3. Dentro de `UpdateUserAsync`**, justo debajo de `userInBd.IsActive = true;`, agregue:

```csharp
                        // Los términos solo se aceptan, nunca se quitan (RB-04). Si un administrador creó la ficha,
                        // la persona los acepta aquí la primera vez que guarda.
                        if (userInfo.TermsAndConditions && !userInBd.TermsAndConditionsAccepted)
                        {
                            userInBd.TermsAndConditionsAccepted = true;
                        }

                        if (updateNames)
                        {
                            userInBd.Name = userInfo.PersonalData.Name;
                            userInBd.DisplayName = userInfo.PersonalData.DisplayName ?? string.Empty;
                            userInBd.FamilyName = userInfo.PersonalData.FamilyName ?? string.Empty;
                        }
```

Qué cambia para «Mis datos»: **nada**, salvo una cosa buena: hasta ahora `UpdateUserAsync` nunca guardaba los términos, y con este cambio una persona cuya ficha creó un administrador (términos pendientes) los acepta en su primer guardado y no se le vuelven a pedir.

### 2.11 `DOCCB.Application/ApplicationServiceRegistration.cs`

**1.** Debajo de `using DOCCB.Application.Features.Directory.Application.Services;` agregue:

```csharp
using DOCCB.Application.Features.UserDataAdmin.Application.Interfaces;
using DOCCB.Application.Features.UserDataAdmin.Application.Services;
```

**2.** Debajo de `services.AddScoped<IGraphDirectoryService, GraphDirectoryService>();` agregue:

```csharp
            services.AddScoped<IDirectoryProfileReader, GraphDirectoryProfileReader>();
            services.AddScoped<IUserDataAdminService, UserDataAdminService>();
```

### 2.12 `WebApp/Common/ResponseConstants/ApiResponseConstants.cs`

Debajo de `AuditLogsErrorMessage` agregue:

```csharp

        // ── Datos de usuarios (administración) ───────────────────────────
        public const string UserDataAdminErrorMessage = "No se pudo completar la operación con los datos del usuario.";
```

### 2.13 Pruebas (opcional) `DOCCB.Infraestructure.Tests/Features/UserDataAdmin/`

76 casos nuevos. Usan SQLite (archivo temporal) y un `HttpMessageHandler` falso para simular a Microsoft: **nunca llaman al directorio real**. Cubren, entre otras cosas, que el administrador nunca acepta los términos, que la persona los acepta después una sola vez, que una persona inactiva no se edita, que el documento del maestro manda y que cada fallo del directorio (caído, no encontrado, error de la fecha de nacimiento) deja la ficha utilizable a mano.

### 2.13.1 `DOCCB.Infraestructure.Tests/Features/UserDataAdmin/UserDataAdminRulesTests.cs`

```csharp
using DOCCB.Application.Features.UserDataAdmin.Application.Helpers;
using DOCCB.Application.Features.Users.Application.DTOs;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.UserDataAdmin
{
    public sealed class UserDataAdminRulesTests
    {
        private static readonly DateTime Now = new(2026, 12, 11, 15, 0, 0, DateTimeKind.Utc);

        private static UserInfoRequestDto ValidRequest() => new()
        {
            PersonalData = new PersonalDataDto
            {
                DocumentId = "1020304050",
                Email = "ana.personal@gmail.com",
                CorpEmail = "ana.perez@empresa.com",
                Name = "Ana",
                FamilyName = "Pérez",
                DisplayName = "Ana Pérez",
                Phone = "3001234567",
                Address = "Calle 1 # 2-3",
                BirthDate = new DateTime(1990, 5, 14),
                PlaceOfBirth = "Bogotá",
            },
            EmergencyContact = new EmergencyContactDto { Name = "Marta", Phone = "3109876543", Relationship = "Madre" },
        };

        [Theory]
        [InlineData("ana.perez@empresa.com", "ana.perez@empresa.com")]
        [InlineData("  Ana.Perez@Empresa.COM ", "ana.perez@empresa.com")]
        [InlineData("a@b.co", "a@b.co")]
        public void NormalizeEmail_accepts_and_lowercases(string input, string expected)
        {
            Assert.Equal(expected, UserDataAdminRules.NormalizeEmail(input));
        }

        [Theory]
        [InlineData(null)]
        [InlineData("")]
        [InlineData("   ")]
        [InlineData("sin-arroba")]
        [InlineData("ana@empresa")]
        [InlineData("Ana <ana@empresa.com>")]
        [InlineData("ana@.com")]
        public void NormalizeEmail_rejects_invalid(string? input)
        {
            Assert.Null(UserDataAdminRules.NormalizeEmail(input));
        }

        [Theory]
        [InlineData("3001234567", "3001234567")]
        [InlineData("+57 300 123 4567", "3001234567")]
        [InlineData("(300) 123-4567", "3001234567")]
        [InlineData("573001234567", "3001234567")]
        [InlineData("123456", "")]
        [InlineData("+1 415 555 0100", "")]
        [InlineData(null, "")]
        public void NormalizePhone_keeps_only_ten_digit_numbers(string? input, string expected)
        {
            Assert.Equal(expected, UserDataAdminRules.NormalizePhone(input));
        }

        [Fact]
        public void Validate_accepts_a_complete_request()
        {
            Assert.Empty(UserDataAdminRules.Validate(ValidRequest(), Now));
        }

        [Fact]
        public void Validate_rejects_null_request_or_personal_data()
        {
            Assert.Single(UserDataAdminRules.Validate(null, Now));
            Assert.Single(UserDataAdminRules.Validate(new UserInfoRequestDto { PersonalData = null! }, Now));
        }

        [Theory]
        [InlineData("CorpEmail", "no-es-correo", "correo corporativo")]
        [InlineData("Email", "sin-arroba", "correo personal")]
        [InlineData("Name", "  ", "nombre")]
        [InlineData("DisplayName", "", "nombre completo")]
        [InlineData("Address", "", "dirección")]
        [InlineData("PlaceOfBirth", "", "lugar de nacimiento")]
        [InlineData("DocumentId", "12A45", "documento")]
        [InlineData("DocumentId", "", "documento")]
        [InlineData("Phone", "300123456", "teléfono")]
        [InlineData("Phone", "30012345678", "teléfono")]
        [InlineData("Phone", "300-123-4567", "teléfono")]
        public void Validate_reports_each_bad_field(string field, string value, string expectedInMessage)
        {
            var request = ValidRequest();
            typeof(PersonalDataDto).GetProperty(field)!.SetValue(request.PersonalData, value);

            var errors = UserDataAdminRules.Validate(request, Now);

            var error = Assert.Single(errors);
            Assert.Contains(expectedInMessage, error, StringComparison.OrdinalIgnoreCase);
        }

        [Fact]
        public void Validate_checks_column_lengths_before_sql_does()
        {
            var request = ValidRequest();
            request.PersonalData.Address = new string('x', 101);
            request.PersonalData.FamilyName = new string('y', 101);

            Assert.Equal(2, UserDataAdminRules.Validate(request, Now).Count);
        }

        [Fact]
        public void Validate_birth_date_rules()
        {
            var empty = ValidRequest();
            empty.PersonalData.BirthDate = default;
            Assert.Contains("obligatoria", Assert.Single(UserDataAdminRules.Validate(empty, Now)));

            var future = ValidRequest();
            future.PersonalData.BirthDate = Now.AddDays(1);
            Assert.Contains("futura", Assert.Single(UserDataAdminRules.Validate(future, Now)));

            var underage = ValidRequest();
            underage.PersonalData.BirthDate = Now.AddYears(-18).AddDays(1);
            Assert.Contains("18", Assert.Single(UserDataAdminRules.Validate(underage, Now)));

            var exactlyEighteen = ValidRequest();
            exactlyEighteen.PersonalData.BirthDate = Now.Date.AddYears(-18);
            Assert.Empty(UserDataAdminRules.Validate(exactlyEighteen, Now));
        }

        [Fact]
        public void Validate_checks_the_optional_sections_only_when_rows_exist()
        {
            var request = ValidRequest();
            request.Relatives = [new RelativeDto { Name = "", BirthDate = Now.AddDays(5), Gender = "M" }];
            request.Education = [new EducationDto { Institution = "UN", Degree = "" }];
            request.WorkExperience = [new WorkExperienceDto { Company = "", Position = "Analista" }];

            var errors = UserDataAdminRules.Validate(request, Now);

            Assert.Equal(4, errors.Count);
            Assert.Contains(errors, e => e.Contains("hijo/a 1", StringComparison.Ordinal) && e.Contains("nombre", StringComparison.Ordinal));
            Assert.Contains(errors, e => e.Contains("futura", StringComparison.Ordinal));
            Assert.Contains(errors, e => e.Contains("título", StringComparison.Ordinal));
            Assert.Contains(errors, e => e.Contains("empresa", StringComparison.Ordinal));
        }

        [Fact]
        public void Validate_accepts_empty_optional_sections()
        {
            var request = ValidRequest();
            request.EmergencyContact = null!;
            request.Relatives = null!;
            request.Education = null!;
            request.WorkExperience = null!;

            Assert.Empty(UserDataAdminRules.Validate(request, Now));
        }

        [Theory]
        [InlineData(2026, 12, 11, 2008, 12, 11, 18)]
        [InlineData(2026, 12, 11, 2008, 12, 12, 17)]
        [InlineData(2026, 12, 11, 1990, 1, 1, 36)]
        public void AgeOn_counts_completed_years(int ty, int tm, int td, int by, int bm, int bd, int expected)
        {
            Assert.Equal(expected, UserDataAdminRules.AgeOn(new DateTime(by, bm, bd), new DateTime(ty, tm, td)));
        }
    }
}
```

### 2.13.2 `DOCCB.Infraestructure.Tests/Features/UserDataAdmin/GraphDirectoryProfileReaderTests.cs`

```csharp
using System.Net;
using System.Text;
using Microsoft.Graph;
using DOCCB.Application.Features.Directory.Application.Exceptions;
using DOCCB.Application.Features.UserDataAdmin.Application.Services;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.UserDataAdmin
{
    /// <summary>El lector contra un Graph simulado: cada prueba define qué responde Microsoft a cada consulta.</summary>
    public sealed class GraphDirectoryProfileReaderTests
    {
        private const string UserJson =
            """{"value":[{"id":"11111111-1111-1111-1111-111111111111","displayName":"Ana Pérez","givenName":"Ana","surname":"Pérez","mail":"Ana.Perez@empresa.com","userPrincipalName":"ana.perez@empresa.com","jobTitle":"Analista","mobilePhone":"+57 300 123 4567","city":"Bogotá"}]}""";

        private const string EmptyJson = """{"value":[]}""";

        private sealed class FakeGraph(Func<HttpRequestMessage, HttpResponseMessage> respond) : HttpMessageHandler
        {
            public List<string> Requests { get; } = [];

            protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
            {
                Requests.Add(Uri.UnescapeDataString(request.RequestUri!.PathAndQuery));
                return Task.FromResult(respond(request));
            }
        }

        private static HttpResponseMessage Json(HttpStatusCode status, string body) =>
            new(status) { Content = new StringContent(body, Encoding.UTF8, "application/json") };

        private static HttpResponseMessage Error(HttpStatusCode status, string code) =>
            Json(status, $$$"""{"error":{"code":"{{{code}}}","message":"simulado"}}""");

        private static GraphDirectoryProfileReader Reader(FakeGraph handler) =>
            new(new GraphServiceClient(new HttpClient(handler)));

        [Fact]
        public async Task Finds_by_mail_and_reads_the_birthday_from_the_single_user_endpoint()
        {
            var handler = new FakeGraph(request =>
            {
                var path = Uri.UnescapeDataString(request.RequestUri!.PathAndQuery);
                return path.Contains("/users/11111111", StringComparison.Ordinal)
                    ? Json(HttpStatusCode.OK, """{"id":"11111111-1111-1111-1111-111111111111","birthday":"1990-05-14T00:00:00Z"}""")
                    : Json(HttpStatusCode.OK, UserJson);
            });

            var profile = await Reader(handler).GetByEmailAsync("ana.perez@empresa.com", CancellationToken.None);

            Assert.NotNull(profile);
            Assert.Equal("ana.perez@empresa.com", profile.Email);
            Assert.Equal("Ana Pérez", profile.DisplayName);
            Assert.Equal("Ana", profile.GivenName);
            Assert.Equal("Pérez", profile.Surname);
            Assert.Equal("Analista", profile.JobTitle);
            Assert.Equal("+57 300 123 4567", profile.MobilePhone);
            Assert.Equal("Bogotá", profile.City);
            Assert.Equal(new DateOnly(1990, 5, 14), profile.Birthday);

            Assert.Contains(handler.Requests, r => r.Contains("mail eq 'ana.perez@empresa.com'", StringComparison.Ordinal));
            Assert.Contains(handler.Requests, r => r.Contains("$select=id,birthday", StringComparison.Ordinal));
            Assert.DoesNotContain(handler.Requests, r => r.Contains("userPrincipalName eq", StringComparison.Ordinal));
        }

        [Fact]
        public async Task Falls_back_to_the_user_principal_name_when_mail_does_not_match()
        {
            var handler = new FakeGraph(request =>
            {
                var path = Uri.UnescapeDataString(request.RequestUri!.PathAndQuery);
                if (path.Contains("mail eq", StringComparison.Ordinal))
                {
                    return Json(HttpStatusCode.OK, EmptyJson);
                }

                return path.Contains("userPrincipalName eq", StringComparison.Ordinal)
                    ? Json(HttpStatusCode.OK, UserJson)
                    : Json(HttpStatusCode.OK, """{"id":"11111111-1111-1111-1111-111111111111"}""");
            });

            var profile = await Reader(handler).GetByEmailAsync("ana.perez@empresa.com", CancellationToken.None);

            Assert.NotNull(profile);
            Assert.Null(profile.Birthday);
        }

        [Fact]
        public async Task Returns_null_when_the_person_is_not_in_the_directory()
        {
            var handler = new FakeGraph(_ => Json(HttpStatusCode.OK, EmptyJson));

            Assert.Null(await Reader(handler).GetByEmailAsync("nadie@empresa.com", CancellationToken.None));
            Assert.Equal(2, handler.Requests.Count);
        }

        [Fact]
        public async Task Escapes_single_quotes_in_the_filter()
        {
            var handler = new FakeGraph(_ => Json(HttpStatusCode.OK, EmptyJson));

            await Reader(handler).GetByEmailAsync("o'brien@empresa.com", CancellationToken.None);

            Assert.Contains(handler.Requests, r => r.Contains("mail eq 'o''brien@empresa.com'", StringComparison.Ordinal));
        }

        [Theory]
        [InlineData(HttpStatusCode.InternalServerError)]
        [InlineData(HttpStatusCode.TooManyRequests)]
        [InlineData(HttpStatusCode.ServiceUnavailable)]
        [InlineData(HttpStatusCode.Forbidden)]
        public async Task A_failing_lookup_is_reported_as_directory_unavailable(HttpStatusCode status)
        {
            var handler = new FakeGraph(_ => Error(status, "Simulated"));

            await Assert.ThrowsAsync<DirectoryUnavailableException>(
                () => Reader(handler).GetByEmailAsync("ana.perez@empresa.com", CancellationToken.None));
        }

        [Fact]
        public async Task A_network_failure_is_reported_as_directory_unavailable()
        {
            var handler = new FakeGraph(_ => throw new HttpRequestException("sin red"));

            await Assert.ThrowsAsync<DirectoryUnavailableException>(
                () => Reader(handler).GetByEmailAsync("ana.perez@empresa.com", CancellationToken.None));
        }

        [Theory]
        [InlineData(HttpStatusCode.Forbidden)]
        [InlineData(HttpStatusCode.BadRequest)]
        [InlineData(HttpStatusCode.InternalServerError)]
        public async Task A_failing_birthday_lookup_does_not_lose_the_rest_of_the_profile(HttpStatusCode status)
        {
            var handler = new FakeGraph(request =>
            {
                var path = Uri.UnescapeDataString(request.RequestUri!.PathAndQuery);
                return path.Contains("/users/11111111", StringComparison.Ordinal)
                    ? Error(status, "Simulated")
                    : Json(HttpStatusCode.OK, UserJson);
            });

            var profile = await Reader(handler).GetByEmailAsync("ana.perez@empresa.com", CancellationToken.None);

            Assert.NotNull(profile);
            Assert.Equal("Ana", profile.GivenName);
            Assert.Null(profile.Birthday);
        }

        [Fact]
        public async Task The_empty_birthday_graph_returns_for_people_without_one_is_ignored()
        {
            var handler = new FakeGraph(request =>
            {
                var path = Uri.UnescapeDataString(request.RequestUri!.PathAndQuery);
                return path.Contains("/users/11111111", StringComparison.Ordinal)
                    ? Json(HttpStatusCode.OK, """{"id":"11111111-1111-1111-1111-111111111111","birthday":"0001-01-01T00:00:00Z"}""")
                    : Json(HttpStatusCode.OK, UserJson);
            });

            var profile = await Reader(handler).GetByEmailAsync("ana.perez@empresa.com", CancellationToken.None);

            Assert.NotNull(profile);
            Assert.Null(profile.Birthday);
        }
    }
}
```

### 2.13.3 `DOCCB.Infraestructure.Tests/Features/UserDataAdmin/UserDataAdminServiceTests.cs`

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging.Abstractions;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.Common.Application.Services;
using DOCCB.Application.Features.Directory.Application.DTOs;
using DOCCB.Application.Features.Directory.Application.Exceptions;
using DOCCB.Application.Features.Directory.Application.Interfaces;
using DOCCB.Application.Features.RolesAndPermissions.Application.DTOs;
using DOCCB.Application.Features.RolesAndPermissions.Application.Interfaces;
using DOCCB.Application.Features.Requests.Application.DTOs.IncomeWithholding;
using DOCCB.Application.Features.UserDataAdmin.Application.Constants;
using DOCCB.Application.Features.UserDataAdmin.Application.Interfaces;
using DOCCB.Application.Features.UserDataAdmin.Application.Services;
using DOCCB.Application.Features.UserManagement.Application.DTOs;
using DOCCB.Application.Features.UserManagement.Application.Interfaces;
using DOCCB.Application.Features.Users.Application.DTOs;
using DOCCB.Application.Features.Users.Application.Interfaces;
using DOCCB.Application.Features.Users.Application.Services;
using DOCCB.Domain.Entities;
using DOCCB.Infraestructure.Auditing;
using DOCCB.Infraestructure.Persistence.Models;
using DOCCB.Infraestructure.Repositories;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.UserDataAdmin
{
    /// <summary>
    /// El flujo completo del administrador (buscador, ficha, guardado) con la base real sobre SQLite,
    /// el auditor activo y Microsoft / el maestro de usuarios simulados.
    /// </summary>
    public sealed class UserDataAdminServiceTests : IAsyncLifetime
    {
        private const string Admin = "admin@empresa.com";
        private const string Ana = "ana.perez@empresa.com";

        private readonly string _temp = Path.Combine(Path.GetTempPath(), "user-data-admin-" + Guid.NewGuid().ToString("N"));
        private readonly FakeDirectory _directory = new();
        private readonly FakeProfileReader _profiles = new();
        private readonly FakeMaster _master = new();
        private readonly FakeRoles _roles = new();
        private ServiceProvider _provider = null!;

        public async Task InitializeAsync()
        {
            Directory.CreateDirectory(_temp);

            var services = new ServiceCollection();
            services.AddLogging();
            services.AddSingleton<IConfiguration>(new ConfigurationBuilder().AddInMemoryCollection(new Dictionary<string, string?>
            {
                ["CompensationBeneficioTeam:0"] = "equipo.compensacion@empresa.com",
            }).Build());
            services.AddScoped<DOCCbDbContext>(_ => CreateContext());
            services.AddScoped<IUnitOfWork, UnitOfWork>();
            services.AddSingleton<IUnitOfWorkFactory, UnitOfWorkFactory>();
            services.AddScoped<ITransactionExecutorHelper, TransactionExecutorHelper>();
            services.AddScoped<IUserSearchRepository, UserSearchRepository>();
            services.AddSingleton<IGraphDirectoryService>(_directory);
            services.AddSingleton<IDirectoryProfileReader>(_profiles);
            services.AddSingleton<IUserManagementService>(_master);
            services.AddSingleton<IRoleService>(_roles);
            services.AddScoped<IUserService, UserService>();
            services.AddScoped<IUserDataAdminService, UserDataAdminService>();
            _provider = services.BuildServiceProvider();

            await using var context = CreateContext();
            await context.Database.EnsureCreatedAsync();
            await SeedSystemUserAsync();
        }

        public async Task DisposeAsync()
        {
            await _provider.DisposeAsync();
            if (Directory.Exists(_temp))
            {
                Directory.Delete(_temp, recursive: true);
            }
        }

        private DOCCbDbContext CreateContext() =>
            new TestDOCCbDbContext(
                new DbContextOptionsBuilder<DOCCbDbContext>()
                    .UseSqlite($"DataSource={Path.Combine(_temp, "test.db")};Pooling=False")
                    .AddInterceptors(new AuditSaveChangesInterceptor(new FakeCurrentUser(), NullLogger<AuditSaveChangesInterceptor>.Instance))
                    .Options,
                sqlite: true);

        private IUserDataAdminService Service(IServiceScope scope) => scope.ServiceProvider.GetRequiredService<IUserDataAdminService>();

        private async Task SeedSystemUserAsync() =>
            await SeedUserAsync("sistema@empresa.com", "Sistema", "sistema@personal.com");

        private async Task<int> SeedUserAsync(string corpEmail, string displayName, string personalEmail,
            bool active = true, bool terms = false, string? document = "999")
        {
            await using var context = CreateContext();
            var user = new User
            {
                UserCode = document,
                Email = personalEmail,
                CorportativeEmail = corpEmail,
                DateOfBirth = new DateTime(1985, 3, 2),
                PlaceOfBirth = "Cali",
                Phone = "3000000000",
                Address = "Carrera 5",
                DisplayName = displayName,
                Name = displayName.Split(' ')[0],
                FamilyName = "Apellido",
                IsActive = active,
                TermsAndConditionsAccepted = terms,
                EmergencyContacts = [new UserEmergencyContact { ContactName = "Pedro", PhonePrimary = "3111111111", Relationship = "Padre" }],
                Children = [new UserChildren { Name = "Sofía", BirthDate = new DateTime(2018, 1, 1), Gender = "F" }],
                Educations = [new UserEducation { Institution = "UN", Degree = "Ingeniería", StydyType = "Pregrado", EndDate = new DateTime(2010, 6, 1) }],
                Experiences = [new UserExperience { Company = "ACME", Position = "Analista", StartDate = new DateTime(2011, 1, 1) }],
            };
            context.Add(user);
            await context.SaveChangesAsync();
            return user.Id;
        }

        private static UserInfoRequestDto Request(string corp = Ana, string personal = "ana.personal@gmail.com") => new()
        {
            PersonalData = new PersonalDataDto
            {
                DocumentId = "1020304050",
                Email = personal,
                CorpEmail = corp,
                Name = "Ana",
                FamilyName = "Pérez",
                DisplayName = "Ana Pérez",
                Phone = "3001234567",
                Address = "Calle 1 # 2-3",
                BirthDate = new DateTime(1990, 5, 14),
                PlaceOfBirth = "Bogotá",
            },
            Relatives = [new RelativeDto { Name = "Luis", BirthDate = new DateTime(2015, 1, 1), Gender = "M" }],
            EmergencyContact = new EmergencyContactDto { Name = "Marta", Phone = "3109876543", Relationship = "Madre" },
            Education = [new EducationDto { Institution = "UN", Degree = "Ingeniera", StudyType = "Pregrado", GraduationDate = new DateTime(2012, 12, 1) }],
            WorkExperience = [new WorkExperienceDto { Company = "ACME", Position = "Analista", StartDate = new DateTime(2013, 1, 1) }],
        };

        // ── Buscador ─────────────────────────────────────────────────────

        [Fact]
        public async Task Search_ignores_terms_shorter_than_two_characters()
        {
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SearchAsync("a");

            Assert.False(result.HasError);
            Assert.Empty(result.Response.Items);
            Assert.Empty(_directory.Searches);
        }

        [Fact]
        public async Task Search_merges_app_users_and_directory_people_without_duplicates()
        {
            await SeedUserAsync("maria.lopez@empresa.com", "María López", "maria@personal.com");
            _directory.Found =
            [
                new DirectoryUser("maria.lopez@empresa.com", "María López", "Gerente", Guid.NewGuid(), true),
                new DirectoryUser("mario.gomez@empresa.com", "Mario Gómez", "Analista", Guid.NewGuid(), true),
            ];
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SearchAsync(" mar ");

            Assert.True(result.Response.DirectoryAvailable);
            Assert.Collection(result.Response.Items,
                maria =>
                {
                    Assert.Equal("maria.lopez@empresa.com", maria.Email);
                    Assert.True(maria.InApp);
                    Assert.Equal("Gerente", maria.JobTitle);
                },
                mario =>
                {
                    Assert.Equal("mario.gomez@empresa.com", mario.Email);
                    Assert.False(mario.InApp);
                });
            Assert.Equal("mar", Assert.Single(_directory.Searches));
        }

        [Fact]
        public async Task Search_keeps_working_with_app_users_when_the_directory_is_down()
        {
            await SeedUserAsync("maria.lopez@empresa.com", "María López", "maria@personal.com");
            _directory.Down = true;
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SearchAsync("mar");

            Assert.False(result.HasError);
            Assert.False(result.Response.DirectoryAvailable);
            Assert.Equal("maria.lopez@empresa.com", Assert.Single(result.Response.Items).Email);
        }

        [Fact]
        public async Task Search_never_lists_the_system_user()
        {
            _directory.Found = [];
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SearchAsync("sistema");

            Assert.Empty(result.Response.Items);
        }

        // ── Ficha ────────────────────────────────────────────────────────

        [Theory]
        [InlineData(null)]
        [InlineData("")]
        [InlineData("no-es-correo")]
        public async Task Profile_rejects_an_invalid_email(string? email)
        {
            using var scope = _provider.CreateScope();

            var result = await Service(scope).GetProfileAsync(email);

            Assert.True(result.HasError);
            Assert.Equal(UserDataAdminConstants.InvalidEmail, Assert.Single(result.Errors));
        }

        [Fact]
        public async Task Profile_of_a_new_person_is_prefilled_from_the_directory_and_the_master()
        {
            _profiles.Profile = new DirectoryProfile(Ana, "Ana Pérez", "Ana", "Pérez", "Analista", "+57 300 123 4567", "Bogotá", new DateOnly(1990, 5, 14));
            _master.Documents[Ana] = "1020304050";
            using var scope = _provider.CreateScope();

            var result = await Service(scope).GetProfileAsync("  Ana.Perez@EMPRESA.com ");
            var profile = result.Response;

            Assert.False(result.HasError);
            Assert.Equal(Ana, profile.Email);
            Assert.False(profile.Exists);
            Assert.False(profile.TermsAccepted);
            Assert.Equal(UserDataAdminConstants.DirectoryOk, profile.DirectoryStatus);
            Assert.True(profile.DocumentFromMaster);
            Assert.Equal("Ana", profile.PersonalData.Name);
            Assert.Equal("Pérez", profile.PersonalData.FamilyName);
            Assert.Equal("Ana Pérez", profile.PersonalData.DisplayName);
            Assert.Equal("3001234567", profile.PersonalData.Phone);
            Assert.Equal("Bogotá", profile.PersonalData.PlaceOfBirth);
            Assert.Equal(new DateTime(1990, 5, 14), profile.PersonalData.BirthDate);
            Assert.Equal("1020304050", profile.PersonalData.DocumentId);
            Assert.Equal(Ana, profile.PersonalData.CorpEmail);
            Assert.Equal(string.Empty, profile.PersonalData.Address);
            Assert.Equal(
                new[] { "birthDate", "displayName", "documentId", "familyName", "name", "phone", "placeOfBirth" },
                profile.PrefilledFields.Order().ToArray());
        }

        [Fact]
        public async Task Profile_of_a_new_person_opens_empty_when_the_directory_is_down()
        {
            _profiles.Down = true;
            using var scope = _provider.CreateScope();

            var result = await Service(scope).GetProfileAsync(Ana);
            var profile = result.Response;

            Assert.False(result.HasError);
            Assert.Equal(UserDataAdminConstants.DirectoryUnavailable, profile.DirectoryStatus);
            Assert.Equal(Ana, profile.PersonalData.CorpEmail);
            Assert.Equal(string.Empty, profile.PersonalData.Name);
            Assert.Null(profile.PersonalData.BirthDate);
            Assert.Empty(profile.PrefilledFields);
        }

        [Fact]
        public async Task Profile_reports_a_person_the_directory_does_not_know()
        {
            _profiles.Profile = null;
            using var scope = _provider.CreateScope();

            var profile = (await Service(scope).GetProfileAsync(Ana)).Response;

            Assert.Equal(UserDataAdminConstants.DirectoryNotFound, profile.DirectoryStatus);
            Assert.False(profile.Exists);
        }

        [Fact]
        public async Task Profile_ignores_a_broken_master()
        {
            _master.Throw = true;
            _profiles.Profile = new DirectoryProfile(Ana, "Ana Pérez", "Ana", "Pérez", null, null, null, null);
            using var scope = _provider.CreateScope();

            var result = await Service(scope).GetProfileAsync(Ana);

            Assert.False(result.HasError);
            Assert.False(result.Response.DocumentFromMaster);
            Assert.Equal(string.Empty, result.Response.PersonalData.DocumentId);
        }

        [Fact]
        public async Task Profile_of_an_existing_person_shows_what_is_saved_and_does_not_ask_the_directory()
        {
            await SeedUserAsync(Ana, "Ana Pérez", "ana.personal@gmail.com", terms: true);
            _profiles.Down = true;
            using var scope = _provider.CreateScope();

            var profile = (await Service(scope).GetProfileAsync(Ana)).Response;

            Assert.True(profile.Exists);
            Assert.True(profile.IsActive);
            Assert.True(profile.TermsAccepted);
            Assert.Equal(UserDataAdminConstants.DirectoryNotQueried, profile.DirectoryStatus);
            Assert.Equal(0, _profiles.Calls);
            Assert.Equal("ana.personal@gmail.com", profile.PersonalData.Email);
            Assert.Equal(new DateTime(1985, 3, 2), profile.PersonalData.BirthDate);
            Assert.Equal("999", profile.PersonalData.DocumentId);
            Assert.Equal("Sofía", Assert.Single(profile.Relatives).Name);
            Assert.Equal("Pedro", profile.EmergencyContact.Name);
            Assert.Equal("Ingeniería", Assert.Single(profile.Education).Degree);
            Assert.Equal("ACME", Assert.Single(profile.WorkExperience).Company);
        }

        [Fact]
        public async Task Profile_of_an_existing_person_without_document_takes_it_from_the_master()
        {
            await SeedUserAsync(Ana, "Ana Pérez", "ana.personal@gmail.com", document: null);
            _master.Documents[Ana] = "555";
            using var scope = _provider.CreateScope();

            var profile = (await Service(scope).GetProfileAsync(Ana)).Response;

            Assert.Equal("555", profile.PersonalData.DocumentId);
            Assert.True(profile.DocumentFromMaster);
            Assert.Contains("documentId", profile.PrefilledFields);
        }

        // ── Guardado ─────────────────────────────────────────────────────

        [Fact]
        public async Task Save_creates_the_person_without_accepting_the_terms_and_assigns_the_basic_role()
        {
            var request = Request();
            request.TermsAndConditions = true; // aunque el cliente lo mande, un administrador no acepta por la persona
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SaveAsync(request);

            Assert.False(result.HasError, string.Join(" | ", result.Errors));
            await using var context = CreateContext();
            var saved = await context.Set<User>()
                .Include(u => u.Children).Include(u => u.EmergencyContacts).Include(u => u.Educations).Include(u => u.Experiences)
                .SingleAsync(u => u.CorportativeEmail == Ana);
            Assert.False(saved.TermsAndConditionsAccepted);
            Assert.True(saved.IsActive);
            Assert.Equal("1020304050", saved.UserCode);
            Assert.Equal("Ana Pérez", saved.DisplayName);
            Assert.Equal(new DateTime(1990, 5, 14), saved.DateOfBirth);
            Assert.Equal("Luis", Assert.Single(saved.Children).Name);
            Assert.Equal("Marta", Assert.Single(saved.EmergencyContacts).ContactName);
            Assert.Single(saved.Educations);
            Assert.Single(saved.Experiences);
            var assignment = Assert.Single(_roles.Assigned);
            Assert.Equal(saved.Id, assignment.UserId);
            Assert.Equal(DOCCB.Application.Common.ConstantsValues.BasicUserRoleName, assignment.RoleName);
        }

        [Fact]
        public async Task Save_normalizes_the_corporate_email_and_trims_the_texts()
        {
            var request = Request(corp: "  ANA.Perez@Empresa.com ");
            request.PersonalData.Address = "  Calle 1 # 2-3  ";
            using var scope = _provider.CreateScope();

            Assert.False((await Service(scope).SaveAsync(request)).HasError);

            await using var context = CreateContext();
            var saved = await context.Set<User>().SingleAsync(u => u.DisplayName == "Ana Pérez");
            Assert.Equal(Ana, saved.CorportativeEmail);
            Assert.Equal("Calle 1 # 2-3", saved.Address);
        }

        [Fact]
        public async Task Save_the_master_document_wins_over_the_typed_one()
        {
            _master.Documents[Ana] = "777";
            using var scope = _provider.CreateScope();

            Assert.False((await Service(scope).SaveAsync(Request())).HasError);

            await using var context = CreateContext();
            Assert.Equal("777", (await context.Set<User>().SingleAsync(u => u.CorportativeEmail == Ana)).UserCode);
        }

        [Fact]
        public async Task Save_works_when_the_master_is_broken()
        {
            _master.Throw = true;
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SaveAsync(Request());

            Assert.False(result.HasError, string.Join(" | ", result.Errors));
            await using var context = CreateContext();
            Assert.Equal("1020304050", (await context.Set<User>().SingleAsync(u => u.CorportativeEmail == Ana)).UserCode);
        }

        [Fact]
        public async Task Save_returns_every_validation_error_and_saves_nothing()
        {
            var request = Request();
            request.PersonalData.Phone = "123";
            request.PersonalData.BirthDate = default;
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SaveAsync(request);

            Assert.True(result.HasError);
            Assert.Equal(2, result.Errors.Count);
            await using var context = CreateContext();
            Assert.False(await context.Set<User>().AnyAsync(u => u.CorportativeEmail == Ana));
        }

        [Fact]
        public async Task Save_rejects_a_personal_email_that_belongs_to_someone_else()
        {
            await SeedUserAsync("otra@empresa.com", "Otra Persona", "ana.personal@gmail.com");
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SaveAsync(Request());

            Assert.True(result.HasError);
            Assert.Equal(UserDataAdminConstants.PersonalEmailInUse, Assert.Single(result.Errors));
        }

        [Fact]
        public async Task Save_updates_an_existing_person_and_keeps_the_terms_as_they_were()
        {
            await SeedUserAsync(Ana, "Ana Vieja", "vieja@gmail.com", terms: true);
            var request = Request();
            request.TermsAndConditions = false;
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SaveAsync(request);

            Assert.False(result.HasError, string.Join(" | ", result.Errors));
            await using var context = CreateContext();
            var saved = await context.Set<User>()
                .Include(u => u.Children).Include(u => u.EmergencyContacts)
                .SingleAsync(u => u.CorportativeEmail == Ana);
            Assert.True(saved.TermsAndConditionsAccepted);
            Assert.Equal("Ana Pérez", saved.DisplayName);
            Assert.Equal("Ana", saved.Name);
            Assert.Equal("Pérez", saved.FamilyName);
            Assert.Equal("ana.personal@gmail.com", saved.Email);
            Assert.Equal("Luis", Assert.Single(saved.Children).Name);
            Assert.Equal("Marta", Assert.Single(saved.EmergencyContacts).ContactName);
            Assert.Empty(_roles.Assigned);
        }

        [Fact]
        public async Task Save_never_accepts_the_terms_for_an_existing_person()
        {
            await SeedUserAsync(Ana, "Ana Vieja", "vieja@gmail.com", terms: false);
            var request = Request();
            request.TermsAndConditions = true;
            using var scope = _provider.CreateScope();

            Assert.False((await Service(scope).SaveAsync(request)).HasError);

            await using var context = CreateContext();
            Assert.False((await context.Set<User>().SingleAsync(u => u.CorportativeEmail == Ana)).TermsAndConditionsAccepted);
        }

        [Fact]
        public async Task Save_refuses_to_edit_an_inactive_person()
        {
            await SeedUserAsync(Ana, "Ana Vieja", "vieja@gmail.com", active: false);
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SaveAsync(Request());

            Assert.True(result.HasError);
            Assert.Contains("inactiva", Assert.Single(result.Errors), StringComparison.Ordinal);
            await using var context = CreateContext();
            Assert.False((await context.Set<User>().SingleAsync(u => u.CorportativeEmail == Ana)).IsActive);
        }

        [Fact]
        public async Task Save_survives_missing_optional_sections()
        {
            var request = Request();
            request.Relatives = null!;
            request.Education = null!;
            request.WorkExperience = null!;
            request.EmergencyContact = null!;
            using var scope = _provider.CreateScope();

            var result = await Service(scope).SaveAsync(request);

            Assert.False(result.HasError, string.Join(" | ", result.Errors));
        }

        // ── Términos: la persona los acepta después ──────────────────────

        [Fact]
        public async Task The_person_accepts_the_terms_later_through_the_normal_my_data_save()
        {
            using (var scope = _provider.CreateScope())
            {
                Assert.False((await Service(scope).SaveAsync(Request())).HasError);
            }

            var own = Request();
            own.TermsAndConditions = true;
            using (var scope = _provider.CreateScope())
            {
                var result = await scope.ServiceProvider.GetRequiredService<IUserService>().StoreUserDataAsync(own);
                Assert.False(result.HasError, string.Join(" | ", result.Errors));
            }

            await using var context = CreateContext();
            Assert.True((await context.Set<User>().SingleAsync(u => u.CorportativeEmail == Ana)).TermsAndConditionsAccepted);
        }

        [Fact]
        public async Task Once_accepted_the_terms_cannot_be_taken_back()
        {
            await SeedUserAsync(Ana, "Ana Pérez", "ana.personal@gmail.com", terms: true);
            var own = Request();
            own.TermsAndConditions = false;
            using (var scope = _provider.CreateScope())
            {
                Assert.False((await scope.ServiceProvider.GetRequiredService<IUserService>().StoreUserDataAsync(own)).HasError);
            }

            await using var context = CreateContext();
            Assert.True((await context.Set<User>().SingleAsync(u => u.CorportativeEmail == Ana)).TermsAndConditionsAccepted);
        }

        [Fact]
        public async Task The_audit_log_records_the_administrator_as_the_author()
        {
            using var scope = _provider.CreateScope();
            Assert.False((await Service(scope).SaveAsync(Request())).HasError);

            await using var context = CreateContext();
            var logs = await context.AuditLogs.Where(l => l.Module == "Usuarios" && l.Operation == "Crear").ToListAsync();
            Assert.Contains(logs, l => l.UserEmail == Admin);
        }

        // ── Simulados ────────────────────────────────────────────────────

        private sealed class FakeCurrentUser : ICurrentUserService
        {
            public string? Email => Admin;
            public string? DisplayName => "Administrador";
            public string? CorrelationId => "trace-1";
            public string? RequestPath => "POST /api/UserDataAdmin/save";
            public string? IpAddress => "127.0.0.1";
        }

        private sealed class FakeDirectory : IGraphDirectoryService
        {
            public bool Down { get; set; }
            public IReadOnlyList<DirectoryUser> Found { get; set; } = [];
            public List<string> Searches { get; } = [];

            public Task<IReadOnlyList<DirectoryUser>> SearchAsync(string term, int top, CancellationToken ct)
            {
                Searches.Add(term);
                return Down ? throw new DirectoryUnavailableException(new HttpRequestException("simulado")) : Task.FromResult(Found);
            }

            public Task<IReadOnlyDictionary<string, DirectoryUser>> FindByEmailsAsync(IReadOnlyCollection<string> emails, CancellationToken ct) => throw new NotSupportedException();
            public Task<DirectoryTeam> GetTeamAsync(Guid managerId, bool includeAllLevels, int maxMembers, CancellationToken ct) => throw new NotSupportedException();
            public Task<IReadOnlyDictionary<Guid, DirectoryUser>> GetByIdsAsync(IReadOnlyCollection<Guid> ids, CancellationToken ct) => throw new NotSupportedException();
            public Task<DirectoryUser?> GetManagerAsync(string email, CancellationToken ct) => throw new NotSupportedException();
        }

        private sealed class FakeProfileReader : IDirectoryProfileReader
        {
            public bool Down { get; set; }
            public DirectoryProfile? Profile { get; set; }
            public int Calls { get; private set; }

            public Task<DirectoryProfile?> GetByEmailAsync(string email, CancellationToken ct)
            {
                Calls++;
                return Down ? throw new DirectoryUnavailableException(new HttpRequestException("simulado")) : Task.FromResult(Profile);
            }
        }

        private sealed class FakeMaster : IUserManagementService
        {
            public Dictionary<string, string> Documents { get; } = new(StringComparer.OrdinalIgnoreCase);
            public bool Throw { get; set; }

            public Task<ResponseDto<string>?> GetUserDocumentFromUsersMaster(string userEmail)
            {
                if (Throw)
                {
                    throw new FileNotFoundException("maestro dañado");
                }

                ResponseDto<string>? response = Documents.TryGetValue(userEmail, out var document)
                    ? new ResponseDto<string> { Response = document }
                    : new ResponseDto<string> { HasError = true, Errors = ["no está en el maestro"] };
                return Task.FromResult<ResponseDto<string>?>(response);
            }

            public Task<ResponseDto<string>> ProcessUserManagementMasterFile(IFormFile file, string userEmail) => throw new NotSupportedException();
            public Task<ResponseDto<string>?> GetRoleFromUsersMaster(string userEmail) => throw new NotSupportedException();
            public Task<ResponseDto<string>?> GetEntryDateFromUsers(string userEmail) => throw new NotSupportedException();
            public Task<ResponseDto<List<UserManagementDetailResponseDto>>?> GetUserManagementDetail() => throw new NotSupportedException();
            public Task<ResponseDto<string>?> ChangeUserStatus(ChangeStatusUserRequestDto dto) => throw new NotSupportedException();
            public Task<ResponseDto<UserManagementDetailResponseDto>> GetUserManagementDetailRoleAndEntryDateAsync(string userEmail) => throw new NotSupportedException();
            public Task<ResponseDto<TaxWorkerDto>> GetUserTaxIdentificationAsync(string userEmail) => throw new NotSupportedException();
        }

        private sealed class FakeRoles : IRoleService
        {
            public List<(int UserId, string RoleName)> Assigned { get; } = [];

            public Task<bool> ModifyRole(int userId, string roleName, int modifierUserId, UserRole? userRole = null)
            {
                Assigned.Add((userId, roleName));
                return Task.FromResult(true);
            }

            public Task<ResponseDto<string>?> CreateRole(RoleCreationRequestDto dto) => throw new NotSupportedException();
            public Task<ResponseDto<string>?> ValidateUserRequest(string userEmail) => throw new NotSupportedException();
            public Task<ResponseDto<List<UserRolesRequestDto>>?> GetUserRolesInfo() => throw new NotSupportedException();
            public Task<ResponseDto<string>?> ChangeRole(string userEmail, int newRoleId, string modifierUser) => throw new NotSupportedException();
        }
    }
}
```

### 2.14 Probar el API

1. `dotnet build` y `dotnet test` (con las pruebas opcionales: 76 casos nuevos).
2. Con un SuperUsuario, en Swagger:
   - `GET /api/UserDataAdmin/search?q=ana` → `directoryAvailable` y la lista de personas.
   - `GET /api/UserDataAdmin/profile?email=<correo corporativo>` de una persona **nueva**: revise `directoryStatus` (`Ok`, `NotFound` o `Unavailable`) y `prefilledFields`.
   - `POST /api/UserDataAdmin/save` con el cuerpo de la ficha (copie el de «Mis datos» y cambie `corpEmail`).
3. Con un usuario **sin** la página: las tres rutas responden 403.

> **Para simular que el directorio falla** sin tocar nada: en un ambiente de pruebas, ponga un secreto de cliente inválido en la configuración de Graph; el buscador debe avisar «El directorio de Microsoft no respondió» y la ficha debe abrir con todo editable. Devuelva el valor correcto después.

---

## Parte 3. Angular

Nada que instalar.

| Archivo | Acción |
|---|---|
| `src/app/features/user-data-admin/` (18 archivos) | Nuevo |
| `src/app/app.routes.ts` | Agregar dos rutas |

```text
src/app/features/user-data-admin/
├── domain/user-data-admin.models.ts
├── infraestructure/user-data-admin.service.ts
├── application/user-data-admin.fecade.ts
└── presentation/
    ├── ui/user-data-form.ts
    ├── ui/user-data-form.spec.ts                       (opcional)
    ├── user-data-admin-page/                           (.ts .html)  → la pantalla del buscador
    ├── user-data-admin-search/                         (.ts .html .scss)
    └── user-data-admin-form/
        ├── user-data-admin-form-page.component         (.ts .html)  → la pantalla de la ficha
        ├── user-data-admin-form.component              (.ts .html .scss)
        └── admin-personal-information/                 (.ts .html .scss)
```

Reutiliza, **sin modificarlos**, los componentes de «Mis datos»: hijos (`FamiliarListComponent`), contacto de emergencia, formación académica y experiencia profesional. Solo los datos personales tienen componente propio, porque en «Mis datos» varios campos son de solo lectura y aquí todos se editan. Los estilos también salen de «Mis datos» (`user-form.component.scss`) y de los tokens de Puntos Dorados (`pd-user`).

### 3.1 `src/app/features/user-data-admin/domain/user-data-admin.models.ts` (nuevo)

```ts
import { Education, EmergencyContact, Relative, WorkExperience } from '@features/users/domain/user';

/** Qué pasó al consultar el directorio de Microsoft (Entra ID) para la persona. */
export type DirectoryStatus = 'Ok' | 'NotFound' | 'Unavailable' | 'NotQueried';

/** Nombres de campo que el API pre-llena (los mismos controles del formulario). */
export type PrefilledField =
  | 'documentId' | 'name' | 'familyName' | 'displayName' | 'phone' | 'birthDate' | 'placeOfBirth';

export interface UserDataAdminSearchItem {
  email: string;
  displayName: string;
  jobTitle: string | null;
  /** Ya tiene registro en la aplicación (llenó "Mis datos" o alguien lo hizo por ella). */
  inApp: boolean;
}

export interface UserDataAdminSearch {
  /** false si Microsoft no respondió: solo salen personas que ya están en la aplicación. */
  directoryAvailable: boolean;
  items: UserDataAdminSearchItem[];
}

export interface UserDataAdminPersonal {
  documentId: string;
  email: string;
  corpEmail: string;
  name: string;
  familyName: string;
  displayName: string;
  phone: string;
  address: string;
  /** yyyy-MM-ddTHH:mm:ss, o null si no se supo de dónde sacarla. */
  birthDate: string | null;
  placeOfBirth: string;
}

export interface UserDataAdminProfile {
  email: string;
  exists: boolean;
  isActive: boolean;
  termsAccepted: boolean;
  directoryStatus: DirectoryStatus;
  documentFromMaster: boolean;
  prefilledFields: PrefilledField[];
  personalData: UserDataAdminPersonal;
  relatives: Relative[];
  emergencyContact: EmergencyContact;
  education: Education[];
  workExperience: WorkExperience[];
}

/** Lo que recibe POST /UserDataAdmin/save (el mismo cuerpo que "Mis datos"). */
export interface UserDataAdminSaveRequest {
  personalData: {
    documentId: string;
    email: string;
    corpEmail: string;
    name: string;
    familyName: string;
    displayName: string;
    phone: string;
    address: string;
    birthDate: string;
    placeOfBirth: string;
  };
  relatives: { name: string; birthDate: string; gender: string }[];
  emergencyContact: EmergencyContact;
  education: { institution: string; degree: string; studyType: string; graduationDate: string | null }[];
  workExperience: { company: string; position: string; startDate: string; endDate: string | null }[];
  /** Siempre false: los términos solo los acepta la persona. */
  termsAndConditions: boolean;
}
```

### 3.2 `src/app/features/user-data-admin/infraestructure/user-data-admin.service.ts` (nuevo)

Nunca lanza: los errores (401, 403...) llegan en `errors` para mostrarlos en pantalla.

```ts
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { AuthService } from '@core/services/auth-msal.service';
import { ResponseDto } from '@shared/entities/general/request-dto';
import { environment } from 'enviroments/enviroment';
import { firstValueFrom } from 'rxjs';
import { UserDataAdminProfile, UserDataAdminSaveRequest, UserDataAdminSearch } from '../domain/user-data-admin.models';

@Injectable({ providedIn: 'root' })
export class UserDataAdminService {
  private readonly http = inject(HttpClient);
  private readonly authService = inject(AuthService);
  private readonly apiUrl = `${environment.api.baseUrl}/UserDataAdmin`;

  search(term: string): Promise<ResponseDto<UserDataAdminSearch | null>> {
    return this.send('GET', `/search?q=${encodeURIComponent(term)}`);
  }

  getProfile(email: string): Promise<ResponseDto<UserDataAdminProfile | null>> {
    return this.send('GET', `/profile?email=${encodeURIComponent(email)}`);
  }

  save(request: UserDataAdminSaveRequest): Promise<ResponseDto<string | null>> {
    return this.send('POST', '/save', request);
  }

  /** Nunca lanza: los errores (400, 401, 403...) llegan en errors[] para mostrarlos en pantalla. */
  private async send<T>(method: string, url: string, body?: unknown): Promise<ResponseDto<T | null>> {
    try {
      const token = await this.authService.getAccessToken(environment.api.apiScopes);
      const headers = { Authorization: `Bearer ${token}` };

      return await firstValueFrom(
        this.http.request<ResponseDto<T>>(method, `${this.apiUrl}${url}`, { body, headers })
      );
    } catch (error) {
      console.error(`Error en ${method} UserDataAdmin${url}:`, error);
      return { hasError: true, errors: [this.errorMessage(error)], response: null };
    }
  }

  private errorMessage(error: unknown): string {
    if (error instanceof HttpErrorResponse) {
      if (error.status === 403) return 'No tienes acceso a esta pantalla.';
      if (error.status === 401) return 'Tu sesión terminó. Vuelve a iniciar sesión.';
    }
    return 'No se pudo completar la operación. Intenta de nuevo.';
  }
}
```

### 3.3 `src/app/features/user-data-admin/application/user-data-admin.fecade.ts` (nuevo)

```ts
import { inject, Injectable } from '@angular/core';
import { ResponseDto } from '@shared/entities/general/request-dto';
import { UserDataAdminProfile, UserDataAdminSaveRequest, UserDataAdminSearch } from '../domain/user-data-admin.models';
import { UserDataAdminService } from '../infraestructure/user-data-admin.service';

@Injectable({ providedIn: 'root' })
export class UserDataAdminFacade {
  private readonly service = inject(UserDataAdminService);

  search(term: string): Promise<ResponseDto<UserDataAdminSearch | null>> {
    return this.service.search(term);
  }

  getProfile(email: string): Promise<ResponseDto<UserDataAdminProfile | null>> {
    return this.service.getProfile(email);
  }

  save(request: UserDataAdminSaveRequest): Promise<ResponseDto<string | null>> {
    return this.service.save(request);
  }
}
```

### 3.4 `src/app/features/user-data-admin/presentation/ui/user-data-form.ts` (nuevo)

El formulario de la ficha (los mismos grupos y validaciones de «Mis datos»), cómo se llena con lo que devuelve el API y cómo se arma el cuerpo para guardar. Sin Angular de por medio: se prueba sola.

```ts
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import {
  ageValidator, dateValidator, documentIdValidator, emailValidator, phoneValidator,
} from '@shared/utils/form-validator';
import { GeneralUtils } from '@shared/utils/general.utils';
import { UserDataAdminProfile, UserDataAdminSaveRequest } from '../../domain/user-data-admin.models';

/**
 * El formulario de la ficha: los mismos grupos y controles de "Mis datos" (así se reutilizan sus componentes
 * de hijos, contacto de emergencia, estudios y experiencia), pero con todos los campos editables.
 */
export function buildUserDataForm(fb: FormBuilder): FormGroup {
  return fb.group({
    personalData: fb.group({
      documentId: ['', [documentIdValidator(true), Validators.maxLength(30)]],
      email: ['', [emailValidator(), Validators.maxLength(100)]],
      corpEmail: [{ value: '', disabled: true }],
      name: ['', [Validators.required, Validators.maxLength(100)]],
      familyName: ['', [Validators.maxLength(100)]],
      displayName: ['', [Validators.required, Validators.maxLength(100)]],
      phone: ['', [phoneValidator(true)]],
      address: ['', [Validators.required, Validators.maxLength(100)]],
      birthDate: ['', [dateValidator(), ageValidator()]],
      placeOfBirth: ['', [Validators.required, Validators.maxLength(100)]],
    }),
    relatives: fb.array([]),
    emergencyContact: fb.group({
      name: [''],
      phone: [''],
      relationship: [''],
    }),
    education: fb.array([]),
    workExperience: fb.array([]),
  });
}

/** Pone en el formulario lo que devolvió el API (lo guardado, o lo pre-llenado si la persona es nueva). */
export function fillUserDataForm(fb: FormBuilder, form: FormGroup, profile: UserDataAdminProfile): void {
  const person = profile.personalData;

  form.get('personalData')!.patchValue({
    documentId: person.documentId ?? '',
    email: person.email ?? '',
    corpEmail: person.corpEmail || profile.email,
    name: person.name ?? '',
    familyName: person.familyName ?? '',
    displayName: person.displayName ?? '',
    phone: person.phone ?? '',
    address: person.address ?? '',
    birthDate: toDateInput(person.birthDate),
    placeOfBirth: person.placeOfBirth ?? '',
  });

  // El documento del maestro se vuelve a poner al guardar: se muestra bloqueado, como en "Mis datos".
  const documentId = form.get('personalData.documentId')!;
  if (profile.documentFromMaster) {
    documentId.disable({ emitEvent: false });
  } else {
    documentId.enable({ emitEvent: false });
  }

  form.get('emergencyContact')!.patchValue({
    name: profile.emergencyContact?.name ?? '',
    phone: profile.emergencyContact?.phone ?? '',
    relationship: profile.emergencyContact?.relationship ?? '',
  });

  const relatives = form.get('relatives') as FormArray;
  relatives.clear();
  for (const relative of profile.relatives ?? []) {
    const birthDate = toDateInput(relative.birthDate);
    relatives.push(fb.group({
      name: [relative.name ?? ''],
      gender: [relative.gender ?? ''],
      birthDate: [birthDate, [dateValidator()]],
      age: [{ value: birthDate ? GeneralUtils.calculateAge(birthDate) : '', disabled: true }],
    }));
  }

  const education = form.get('education') as FormArray;
  education.clear();
  for (const study of profile.education ?? []) {
    const graduationDate = toDateInput(study.graduationDate);
    education.push(fb.group({
      institution: [study.institution ?? ''],
      degree: [study.degree ?? ''],
      studyType: [study.studyType ?? ''],
      graduationDate: [graduationDate],
      isCurrentlyStudying: [graduationDate.length === 0],
    }));
  }

  const workExperience = form.get('workExperience') as FormArray;
  workExperience.clear();
  for (const job of profile.workExperience ?? []) {
    const endDate = toDateInput(job.endDate);
    workExperience.push(fb.group({
      company: [job.company ?? ''],
      position: [job.position ?? ''],
      startDate: [toDateInput(job.startDate)],
      endDate: [endDate],
      isCurrentJob: [endDate.length === 0],
    }));
  }

  form.markAsPristine();
  form.markAsUntouched();
}

/** El cuerpo de POST /UserDataAdmin/save. Las filas totalmente vacías no se envían. */
export function toSaveRequest(form: FormGroup): UserDataAdminSaveRequest {
  const raw = form.getRawValue();
  const person = raw.personalData;
  const blank = (...values: unknown[]) => values.every(value => String(value ?? '').trim().length === 0);

  return {
    personalData: {
      documentId: String(person.documentId ?? '').trim(),
      email: String(person.email ?? '').trim(),
      corpEmail: String(person.corpEmail ?? '').trim(),
      name: String(person.name ?? '').trim(),
      familyName: String(person.familyName ?? '').trim(),
      displayName: String(person.displayName ?? '').trim(),
      phone: String(person.phone ?? '').trim(),
      address: String(person.address ?? '').trim(),
      birthDate: person.birthDate,
      placeOfBirth: String(person.placeOfBirth ?? '').trim(),
    },
    relatives: (raw.relatives as Record<string, string>[])
      .filter(row => !blank(row['name'], row['birthDate'], row['gender']))
      .map(row => ({ name: row['name'], birthDate: row['birthDate'], gender: row['gender'] })),
    emergencyContact: {
      name: raw.emergencyContact.name ?? '',
      phone: raw.emergencyContact.phone ?? '',
      relationship: raw.emergencyContact.relationship ?? '',
    },
    education: (raw.education as Record<string, string | boolean>[])
      .filter(row => !blank(row['institution'], row['degree'], row['studyType'], row['graduationDate']))
      .map(row => ({
        institution: String(row['institution']),
        degree: String(row['degree']),
        studyType: String(row['studyType'] ?? ''),
        graduationDate: row['isCurrentlyStudying'] ? null : (String(row['graduationDate'] ?? '') || null),
      })),
    workExperience: (raw.workExperience as Record<string, string | boolean>[])
      .filter(row => !blank(row['company'], row['position'], row['startDate'], row['endDate']))
      .map(row => ({
        company: String(row['company']),
        position: String(row['position']),
        startDate: String(row['startDate']),
        endDate: row['isCurrentJob'] ? null : (String(row['endDate'] ?? '') || null),
      })),
    termsAndConditions: false,
  };
}

/**
 * yyyy-MM-dd para <input type="date">. Se toma del texto tal cual: pasar por Date correría el día
 * en computadores con zona horaria distinta a la del servidor. Vacío si no hay fecha real (año < 1900).
 */
export function toDateInput(value: string | Date | null | undefined): string {
  if (!value) {
    return '';
  }

  const text = value instanceof Date ? value.toISOString() : String(value);
  const match = /^(\d{4})-(\d{2})-(\d{2})/.exec(text);

  return match && Number(match[1]) >= 1900 ? `${match[1]}-${match[2]}-${match[3]}` : '';
}

/** Hoy (hora local) en yyyy-MM-dd, para el atributo max de las fechas de nacimiento. */
export function todayInput(now: Date = new Date()): string {
  const month = String(now.getMonth() + 1).padStart(2, '0');
  const day = String(now.getDate()).padStart(2, '0');
  return `${now.getFullYear()}-${month}-${day}`;
}
```

### 3.5 `src/app/features/user-data-admin/presentation/ui/user-data-form.spec.ts` (nuevo, opcional)

```ts
import { FormArray, FormBuilder, FormGroup } from '@angular/forms';
import { UserDataAdminProfile } from '../../domain/user-data-admin.models';
import { buildUserDataForm, fillUserDataForm, toDateInput, todayInput, toSaveRequest } from './user-data-form';

function aProfile(overrides: Partial<UserDataAdminProfile> = {}): UserDataAdminProfile {
  return {
    email: 'ana.perez@empresa.com',
    exists: false,
    isActive: true,
    termsAccepted: false,
    directoryStatus: 'Ok',
    documentFromMaster: false,
    prefilledFields: ['name', 'familyName', 'displayName'],
    personalData: {
      documentId: '',
      email: '',
      corpEmail: 'ana.perez@empresa.com',
      name: 'Ana',
      familyName: 'Pérez',
      displayName: 'Ana Pérez',
      phone: '',
      address: '',
      birthDate: null,
      placeOfBirth: '',
    },
    relatives: [],
    emergencyContact: { name: '', phone: '', relationship: '' },
    education: [],
    workExperience: [],
    ...overrides,
  };
}

/** Nombres de los controles inválidos, para que un fallo diga cuál es. */
function invalidControls(group: FormGroup, prefix = ''): string {
  return Object.entries(group.controls)
    .flatMap(([name, control]) => {
      const path = `${prefix}${name}`;
      if (control instanceof FormGroup) {
        return invalidControls(control, `${path}.`).split(', ').filter(Boolean);
      }
      return control.invalid ? [path] : [];
    })
    .join(', ');
}

describe('user-data-form', () => {
  const fb = new FormBuilder();
  let form: FormGroup;

  beforeEach(() => {
    form = buildUserDataForm(fb);
  });

  describe('toDateInput', () => {
    it('toma la fecha del texto sin pasar por la zona horaria', () => {
      expect(toDateInput('2000-05-17T00:00:00')).toBe('2000-05-17');
      expect(toDateInput('2000-05-17')).toBe('2000-05-17');
    });

    it('devuelve vacío si no hay fecha real', () => {
      expect(toDateInput(null)).toBe('');
      expect(toDateInput(undefined)).toBe('');
      expect(toDateInput('')).toBe('');
      expect(toDateInput('0001-01-01T00:00:00')).toBe('');
      expect(toDateInput('no es una fecha')).toBe('');
    });
  });

  it('todayInput da la fecha local con ceros a la izquierda', () => {
    expect(todayInput(new Date(2026, 0, 5))).toBe('2026-01-05');
    expect(todayInput(new Date(2026, 11, 25))).toBe('2026-12-25');
  });

  describe('validaciones', () => {
    it('el formulario vacío no es válido', () => {
      fillUserDataForm(fb, form, aProfile({ personalData: { ...aProfile().personalData, name: '', displayName: '' } }));
      expect(form.valid).toBeFalse();
    });

    it('con los datos obligatorios completos es válido', () => {
      fillUserDataForm(fb, form, aProfile());
      form.get('personalData')!.patchValue({
        documentId: '1020304050',
        email: 'ana.personal@correo.com',
        phone: '3001234567',
        address: 'Calle 1 # 2-3',
        birthDate: '1990-03-20',
        placeOfBirth: 'Medellín',
      });
      expect(form.valid).withContext(`Controles inválidos: ${invalidControls(form)}`).toBeTrue();
    });

    it('el correo personal es obligatorio, como en "Mis datos"', () => {
      fillUserDataForm(fb, form, aProfile());
      form.get('personalData.email')!.setValue('');
      expect(form.get('personalData.email')!.invalid).toBeTrue();
    });

    it('un teléfono de 9 dígitos no es válido', () => {
      fillUserDataForm(fb, form, aProfile());
      form.get('personalData.phone')!.setValue('300123456');
      expect(form.get('personalData.phone')!.invalid).toBeTrue();
    });

    it('una persona menor de 18 años no es válida', () => {
      fillUserDataForm(fb, form, aProfile());
      const young = new Date();
      young.setFullYear(young.getFullYear() - 10);
      form.get('personalData.birthDate')!.setValue(todayInput(young));
      expect(form.get('personalData.birthDate')!.invalid).toBeTrue();
    });
  });

  describe('fillUserDataForm', () => {
    it('pone el correo corporativo aunque el API no lo traiga y lo deja bloqueado', () => {
      fillUserDataForm(fb, form, aProfile({ personalData: { ...aProfile().personalData, corpEmail: '' } }));
      const control = form.get('personalData.corpEmail')!;
      expect(control.value).toBe('ana.perez@empresa.com');
      expect(control.disabled).toBeTrue();
    });

    it('bloquea el documento si viene del maestro y lo habilita si no', () => {
      fillUserDataForm(fb, form, aProfile({ documentFromMaster: true, personalData: { ...aProfile().personalData, documentId: '123' } }));
      expect(form.get('personalData.documentId')!.disabled).toBeTrue();

      fillUserDataForm(fb, form, aProfile({ documentFromMaster: false }));
      expect(form.get('personalData.documentId')!.enabled).toBeTrue();
    });

    it('el documento bloqueado igual viaja en la solicitud', () => {
      fillUserDataForm(fb, form, aProfile({ documentFromMaster: true, personalData: { ...aProfile().personalData, documentId: '123' } }));
      expect(toSaveRequest(form).personalData.documentId).toBe('123');
    });

    it('no acumula filas al llenar dos veces', () => {
      const profile = aProfile({
        relatives: [{ name: 'Luis', birthDate: '2015-02-01T00:00:00' as unknown as Date, gender: 'M', age: '' }],
        education: [{ institution: 'U', degree: 'Ing', studyType: 'Pregrado', graduationDate: '2012-12-01T00:00:00' }],
        workExperience: [{ company: 'Acme', position: 'Dev', startDate: '2013-01-01T00:00:00', endDate: null }],
      });
      fillUserDataForm(fb, form, profile);
      fillUserDataForm(fb, form, profile);

      expect((form.get('relatives') as FormArray).length).toBe(1);
      expect((form.get('education') as FormArray).length).toBe(1);
      expect((form.get('workExperience') as FormArray).length).toBe(1);
    });

    it('marca "trabajando actualmente" y "estudiando actualmente" cuando no hay fecha final', () => {
      fillUserDataForm(fb, form, aProfile({
        education: [{ institution: 'U', degree: 'Ing', studyType: 'Pregrado', graduationDate: null }],
        workExperience: [{ company: 'Acme', position: 'Dev', startDate: '2013-01-01T00:00:00', endDate: null }],
      }));
      expect(form.get('education.0.isCurrentlyStudying')!.value).toBeTrue();
      expect(form.get('workExperience.0.isCurrentJob')!.value).toBeTrue();
    });
  });

  describe('toSaveRequest', () => {
    it('nunca envía los términos como aceptados', () => {
      fillUserDataForm(fb, form, aProfile());
      expect(toSaveRequest(form).termsAndConditions).toBeFalse();
    });

    it('recorta los espacios de los textos', () => {
      fillUserDataForm(fb, form, aProfile());
      form.get('personalData')!.patchValue({ name: '  Ana  ', address: ' Calle 1 ' });
      const request = toSaveRequest(form);
      expect(request.personalData.name).toBe('Ana');
      expect(request.personalData.address).toBe('Calle 1');
    });

    it('descarta las filas totalmente vacías y conserva las llenas', () => {
      fillUserDataForm(fb, form, aProfile({
        relatives: [
          { name: '', birthDate: '' as unknown as Date, gender: '', age: '' },
          { name: 'Luis', birthDate: '2015-02-01T00:00:00' as unknown as Date, gender: 'M', age: '' },
        ],
        education: [
          { institution: '', degree: '', studyType: '', graduationDate: null },
          { institution: 'U', degree: 'Ing', studyType: 'Pregrado', graduationDate: '2012-12-01T00:00:00' },
        ],
        workExperience: [
          { company: '', position: '', startDate: '', endDate: null },
          { company: 'Acme', position: 'Dev', startDate: '2013-01-01T00:00:00', endDate: '2016-06-30T00:00:00' },
        ],
      }));

      const request = toSaveRequest(form);
      expect(request.relatives).toEqual([{ name: 'Luis', birthDate: '2015-02-01', gender: 'M' }]);
      expect(request.education).toEqual([
        { institution: 'U', degree: 'Ing', studyType: 'Pregrado', graduationDate: '2012-12-01' },
      ]);
      expect(request.workExperience).toEqual([
        { company: 'Acme', position: 'Dev', startDate: '2013-01-01', endDate: '2016-06-30' },
      ]);
    });

    it('un empleo actual y un estudio en curso van sin fecha final', () => {
      fillUserDataForm(fb, form, aProfile({
        education: [{ institution: 'U', degree: 'Ing', studyType: 'Pregrado', graduationDate: '2012-12-01T00:00:00' }],
        workExperience: [{ company: 'Acme', position: 'Dev', startDate: '2013-01-01T00:00:00', endDate: '2016-06-30T00:00:00' }],
      }));
      form.get('education.0.isCurrentlyStudying')!.setValue(true);
      form.get('workExperience.0.isCurrentJob')!.setValue(true);

      const request = toSaveRequest(form);
      expect(request.education[0].graduationDate).toBeNull();
      expect(request.workExperience[0].endDate).toBeNull();
    });

    it('envía el contacto de emergencia tal cual', () => {
      fillUserDataForm(fb, form, aProfile({ emergencyContact: { name: 'Marta', phone: '3110000000', relationship: 'Madre' } }));
      expect(toSaveRequest(form).emergencyContact).toEqual({ name: 'Marta', phone: '3110000000', relationship: 'Madre' });
    });
  });
});
```

### 3.6 `user-data-admin-page` (nuevo)

La pantalla del buscador: layout, encabezado y permisos, igual que las demás pantallas de administración.

#### 3.6.1 `src/app/features/user-data-admin/presentation/user-data-admin-page/user-data-admin-page.component.ts`

```ts
import { isPlatformServer } from '@angular/common';
import { Component, effect, inject, PLATFORM_ID, signal } from '@angular/core';
import { LayoutComponent } from '@core/layout/layout.component';
import { GlobalPermissionsService } from '@core/services/global-permissions.service';
import { UserInfoService } from '@core/services/user-info-msal.service';
import { HeaderComponent } from '@shared/components/header/header.component';
import { SkeletonRequests } from '@shared/components/skeleton-loader/skeleton-request/skeleton-requests/skeleton-requests.component';
import { MenuPermission } from '@shared/entities/general/menu-permissions-service';
import { GlobalNotificationService } from '@shared/services/global-notification-alerts.service';
import { UserDataAdminSearchComponent } from '../user-data-admin-search/user-data-admin-search.component';

/** Ruta /datos-usuarios: solo la ven los roles con el permiso "datos-usuarios" (SuperUsuario). */
@Component({
  selector: 'app-user-data-admin-page',
  imports: [LayoutComponent, HeaderComponent, SkeletonRequests, UserDataAdminSearchComponent],
  templateUrl: './user-data-admin-page.component.html',
})
export class UserDataAdminPageComponent {
  private readonly userInfoService = inject(UserInfoService);
  private readonly globalNotificationService = inject(GlobalNotificationService);
  private readonly permissionsService = inject(GlobalPermissionsService);
  private readonly platformId = inject(PLATFORM_ID);

  notificationCount = signal<number>(0);
  userName = signal<string>('');
  userEmail = signal<string>('');
  userRole = signal<string>('');
  permissions = signal<MenuPermission[]>([]);
  isLoadingPermissions = signal<boolean>(true);

  constructor() {
    if (isPlatformServer(this.platformId)) {
      return;
    }

    this.userInfoService.loadUserInfo().then(user => {
      if (!user?.mail) {
        return;
      }

      this.userEmail.set(user.mail);
      this.userName.set(user.displayName);
      this.userRole.set(user.jobTitle || '');
      this.globalNotificationService.refreshNotifications(user.mail);

      this.permissionsService.loadPermissions(user.mail)
        .then(result => {
          if (!result.hasError) {
            this.permissions.set(result.response);
          }
        })
        .finally(() => this.isLoadingPermissions.set(false));
    });

    effect(() => {
      this.notificationCount.set(this.globalNotificationService.notificationCount());
    });
  }
}
```

#### 3.6.2 `src/app/features/user-data-admin/presentation/user-data-admin-page/user-data-admin-page.component.html`

```html
@if (isLoadingPermissions()) {
  <app-requests-page-skeleton></app-requests-page-skeleton>
} @else {
  <app-layout [permissions]="permissions()">
    <app-header
      [title]="'Datos de usuarios'"
      [userName]="userName()"
      [userEmail]="userEmail()"
      [userRole]="userRole()"
      [notificationCount]="notificationCount()"
      [subText]="'Llene o corrija los datos de «Mis datos» de otra persona'">
    </app-header>

    <app-user-data-admin-search />
  </app-layout>
}
```

### 3.7 `user-data-admin-search` (nuevo)

El buscador: caja de búsqueda con espera de 350 ms, aviso si el directorio no respondió, **tabla** de resultados con menú ⋯ por fila y la caja **Abrir por correo** (siempre disponible, aunque el directorio esté caído).

#### 3.7.1 `src/app/features/user-data-admin/presentation/user-data-admin-search/user-data-admin-search.component.ts`

```ts
import { CdkMenu, CdkMenuItem, CdkMenuTrigger } from '@angular/cdk/menu';
import { ConnectedPosition } from '@angular/cdk/overlay';
import { Component, computed, inject, OnDestroy, signal } from '@angular/core';
import { FormControl } from '@angular/forms';
import { Router } from '@angular/router';
import { NotificationService } from '@shared/services/notification.service';
import { emailValidator } from '@shared/utils/form-validator';
import { UserDataAdminFacade } from '../../application/user-data-admin.fecade';
import { UserDataAdminSearchItem } from '../../domain/user-data-admin.models';

const MIN_TERM_LENGTH = 2;
const SEARCH_DELAY_MS = 350;

/**
 * Buscador: personas de la aplicación y del directorio. Si Microsoft no responde, el buscador sigue con las
 * personas de la aplicación y siempre queda el cuadro para abrir la ficha escribiendo el correo a mano.
 */
@Component({
  selector: 'app-user-data-admin-search',
  imports: [CdkMenu, CdkMenuItem, CdkMenuTrigger],
  templateUrl: './user-data-admin-search.component.html',
  styleUrls: ['./user-data-admin-search.component.scss'],
})
export class UserDataAdminSearchComponent implements OnDestroy {
  private readonly facade = inject(UserDataAdminFacade);
  private readonly router = inject(Router);
  private readonly notifications = inject(NotificationService);

  readonly menuPosition: ConnectedPosition[] = [
    { originX: 'end', originY: 'bottom', overlayX: 'end', overlayY: 'top', offsetY: 4 },
    { originX: 'end', originY: 'top', overlayX: 'end', overlayY: 'bottom', offsetY: -4 },
  ];

  term = signal('');
  items = signal<UserDataAdminSearchItem[]>([]);
  directoryAvailable = signal(true);
  loading = signal(false);
  searched = signal(false);
  errorText = signal<string | null>(null);

  manualEmail = signal('');
  manualTouched = signal(false);
  manualError = computed(() => {
    const value = this.manualEmail().trim();
    if (!value) {
      return 'Escriba el correo corporativo de la persona.';
    }
    const errors = emailValidator()(new FormControl(value));
    return errors ? String(Object.values(errors)[0]) : null;
  });

  private timer: ReturnType<typeof setTimeout> | undefined;
  private requestId = 0;

  ngOnDestroy(): void {
    clearTimeout(this.timer);
  }

  onTermInput(value: string): void {
    this.term.set(value);
    clearTimeout(this.timer);
    this.requestId++;

    if (value.trim().length < MIN_TERM_LENGTH) {
      this.items.set([]);
      this.searched.set(false);
      this.loading.set(false);
      this.errorText.set(null);
      this.directoryAvailable.set(true);
      return;
    }

    this.loading.set(true);
    this.timer = setTimeout(() => void this.search(), SEARCH_DELAY_MS);
  }

  async search(): Promise<void> {
    const term = this.term().trim();
    if (term.length < MIN_TERM_LENGTH) {
      return;
    }

    const requestId = ++this.requestId;
    this.loading.set(true);
    const result = await this.facade.search(term);

    if (requestId !== this.requestId) {
      return; // el usuario siguió escribiendo: esta respuesta ya no sirve
    }

    this.loading.set(false);
    this.searched.set(true);

    if (result.hasError || !result.response) {
      this.items.set([]);
      this.errorText.set(result.errors[0] ?? 'No se pudo buscar. Intenta de nuevo.');
      return;
    }

    this.errorText.set(null);
    this.directoryAvailable.set(result.response.directoryAvailable);
    this.items.set(result.response.items);
  }

  open(email: string): void {
    void this.router.navigate(['/datos-usuarios/ficha'], { queryParams: { e: email } });
  }

  openManual(): void {
    this.manualTouched.set(true);
    if (this.manualError()) {
      return;
    }
    this.open(this.manualEmail().trim().toLowerCase());
  }

  async copyEmail(email: string): Promise<void> {
    try {
      await navigator.clipboard.writeText(email);
      this.notifications.success('Correo copiado.', 'toast');
    } catch {
      this.notifications.warning('No se pudo copiar el correo.', 'toast');
    }
  }

  closeMenuOnScroll(trigger: CdkMenuTrigger): void {
    document.addEventListener('scroll', () => trigger.close(), { capture: true, once: true });
  }
}
```

#### 3.7.2 `src/app/features/user-data-admin/presentation/user-data-admin-search/user-data-admin-search.component.html`

```html
<div class="da">

  <section class="da-card">
    <h2 class="da-card__title"><i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i> Buscar a la persona</h2>
    <p class="da-card__hint">
      Escriba al menos 2 letras del nombre o del correo. Se busca entre quienes ya están en la aplicación y en el directorio de Microsoft.
    </p>

    <label class="da-label" for="da-term">Nombre o correo</label>
    <div class="da-input">
      <i class="fa-solid fa-user" aria-hidden="true"></i>
      <input id="da-term" type="search" autocomplete="off" placeholder="Ej. maria.lopez o María López"
        [value]="term()" (input)="onTermInput($any($event.target).value)" (keydown.enter)="search()">
      @if (loading()) {
        <span class="da-spinner" role="status" aria-label="Buscando"></span>
      }
    </div>

    @if (!directoryAvailable()) {
      <div class="da-notice da-notice--warn" role="alert">
        <i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i>
        <div>
          <strong>El directorio de Microsoft no respondió.</strong>
          Solo aparecen las personas que ya están en la aplicación. Si no está la que busca,
          escriba su correo corporativo abajo y complete sus datos a mano.
        </div>
      </div>
    }

    @if (errorText()) {
      <div class="da-notice da-notice--error" role="alert">
        <i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i>
        <div>{{ errorText() }} <button type="button" class="da-link" (click)="search()">Reintentar</button></div>
      </div>
    }
  </section>

  @if (searched() && !errorText()) {
    <section class="da-card">
      <h2 class="da-card__title">
        <i class="fa-solid fa-list" aria-hidden="true"></i> Resultados
        <span class="da-count">{{ items().length }}</span>
      </h2>

      <div class="da-table-wrap">
        <table class="da-table">
          <thead>
            <tr>
              <th>Nombre</th>
              <th>Correo</th>
              <th class="col-job">Cargo</th>
              <th class="col-state">Datos</th>
              <th class="col-actions"><span class="visually-hidden">Acciones</span></th>
            </tr>
          </thead>
          <tbody>
            @for (person of items(); track person.email) {
              <tr>
                <td><strong>{{ person.displayName }}</strong></td>
                <td>{{ person.email }}</td>
                <td class="col-job">{{ person.jobTitle || '—' }}</td>
                <td class="col-state">
                  @if (person.inApp) {
                    <span class="da-tag">Con datos</span>
                  } @else {
                    <span class="da-tag da-tag--warn">Sin datos</span>
                  }
                </td>
                <td class="is-center">
                  <button type="button" class="da-more" title="Opciones" #trigger="cdkMenuTriggerFor"
                    [attr.aria-label]="'Opciones de ' + person.displayName" [cdkMenuTriggerFor]="personMenu"
                    [cdkMenuTriggerData]="{ $implicit: person }" [cdkMenuPosition]="menuPosition"
                    (cdkMenuOpened)="closeMenuOnScroll(trigger)">
                    <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                  </button>
                </td>
              </tr>
            } @empty {
              <tr>
                <td colspan="5" class="da-table__empty">
                  No se encontró a nadie con ese nombre. Pruebe con el correo o use «Abrir por correo» abajo.
                </td>
              </tr>
            }
          </tbody>
        </table>
      </div>
    </section>
  }

  <section class="da-card">
    <h2 class="da-card__title"><i class="fa-solid fa-envelope" aria-hidden="true"></i> Abrir por correo</h2>
    <p class="da-card__hint">
      ¿No aparece o el directorio falla? Escriba el correo corporativo y la ficha se abre igual: los datos se llenan a mano.
    </p>

    <label class="da-label" for="da-manual">Correo corporativo</label>
    <div class="da-row">
      <div class="da-input da-input--grow" [class.is-invalid]="manualTouched() && manualError()">
        <i class="fa-solid fa-at" aria-hidden="true"></i>
        <input id="da-manual" type="email" autocomplete="off" placeholder="nombre.apellido@empresa.com"
          [value]="manualEmail()" (input)="manualEmail.set($any($event.target).value)" (keydown.enter)="openManual()">
      </div>
      <button type="button" class="da-btn da-btn--gold" (click)="openManual()">
        <i class="fa-solid fa-id-card" aria-hidden="true"></i> Abrir ficha
      </button>
    </div>
    @if (manualTouched() && manualError()) {
      <div class="da-field-error" role="alert">{{ manualError() }}</div>
    }
  </section>
</div>

<!-- Menú ⋯ de cada persona -->
<ng-template #personMenu let-person>
  <div class="da-menu" cdkMenu>
    <button type="button" class="da-menu__item" cdkMenuItem (cdkMenuItemTriggered)="open(person.email)">
      <i class="fa-solid fa-pen-to-square" aria-hidden="true"></i>
      {{ person.inApp ? 'Editar datos' : 'Completar datos' }}
    </button>
    <button type="button" class="da-menu__item" cdkMenuItem (cdkMenuItemTriggered)="copyEmail(person.email)">
      <i class="fa-solid fa-copy" aria-hidden="true"></i> Copiar correo
    </button>
  </div>
</ng-template>
```

#### 3.7.3 `src/app/features/user-data-admin/presentation/user-data-admin-search/user-data-admin-search.component.scss`

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;

@mixin host {
  @include pd.pd-tokens;
  font-family: 'Montserrat', 'Segoe UI', sans-serif;
  color: var(--pd-ink);
}

@mixin focus-ring {
  &:focus-visible {
    outline: 2px solid var(--pd-navy);
    outline-offset: 2px;
  }
}

:host {
  @include host;
  display: block;
  padding: 0.9rem 1.5rem 5.5rem;
  background: var(--pd-bg);
}

.da {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1.1rem;
  max-width: 1100px;
  margin: 0 auto;
}

// ── Tarjetas ─────────────────────────────────────────────────────────
.da-card {
  padding: 1.2rem 1.4rem;
  border-radius: var(--pd-radius);
  background: var(--pd-surface);
  box-shadow: var(--pd-shadow);

  &__title {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    margin: 0 0 0.35rem;
    color: var(--pd-navy);
    font-size: 1.05rem;
    font-weight: 800;

    i {
      color: var(--pd-gold-deep);
    }
  }

  &__hint {
    margin: 0 0 0.9rem;
    color: var(--pd-muted);
    font-size: 0.84rem;
  }
}

.da-count {
  padding: 0.1rem 0.55rem;
  border-radius: 999px;
  background: var(--pd-gold-soft);
  color: var(--pd-navy);
  font-size: 0.75rem;
}

.da-label {
  display: block;
  margin-bottom: 0.3rem;
  color: var(--pd-navy);
  font-size: 0.78rem;
  font-weight: 800;
}

// ── Campos y botones ─────────────────────────────────────────────────
.da-input {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0 0.9rem;
  border: 1px solid var(--pd-line);
  border-radius: 12px;
  background: #fff;
  transition: border-color 0.18s ease, box-shadow 0.18s ease;

  &:focus-within {
    border-color: var(--pd-gold);
    box-shadow: 0 0 0 3px rgb(255 198 26 / 0.3);
  }

  &.is-invalid {
    border-color: #dc2626;
  }

  &--grow {
    flex: 1 1 18rem;
  }

  > i {
    color: var(--pd-gold-deep);
  }

  input {
    flex: 1;
    min-width: 0;
    padding: 0.7rem 0;
    border: 0;
    background: transparent;
    color: var(--pd-ink);
    font: inherit;
    font-size: 0.9rem;

    &:focus {
      outline: none;
    }
  }
}

.da-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.7rem;
}

.da-btn {
  @include pd.pd-btn-outline;
  padding: 0.6rem 1.1rem;
  font-size: 0.84rem;
  white-space: nowrap;

  &--gold {
    @include pd.pd-btn-gold;
    padding: 0.6rem 1.2rem;
  }
}

.da-field-error {
  margin-top: 0.35rem;
  color: #b91c1c;
  font-size: 0.78rem;
  font-weight: 600;
}

.da-spinner {
  width: 1.1rem;
  height: 1.1rem;
  border: 2px solid var(--pd-line);
  border-top-color: var(--pd-gold-deep);
  border-radius: 50%;
  animation: da-spin 0.7s linear infinite;
}

.da-link {
  padding: 0;
  border: 0;
  background: none;
  color: var(--pd-navy);
  font: inherit;
  font-weight: 800;
  text-decoration: underline;
  cursor: pointer;

  @include focus-ring;
}

// ── Avisos ───────────────────────────────────────────────────────────
.da-notice {
  display: flex;
  gap: 0.75rem;
  margin-top: 0.9rem;
  padding: 0.75rem 1rem;
  border-radius: var(--pd-radius-sm);
  font-size: 0.84rem;
  line-height: 1.45;

  i {
    margin-top: 0.15rem;
  }

  &--warn {
    background: #fffbeb;
    color: #92400e;
    border: 1px solid #fcd34d;
  }

  &--error {
    background: #fef2f2;
    color: #b91c1c;
  }
}

// ── Tabla ────────────────────────────────────────────────────────────
.da-table-wrap {
  // position: relative evita que el texto oculto de «Acciones» (position: absolute) escape del scroll
  // de la tabla y ensanche toda la página en el celular.
  position: relative;
  overflow-x: auto;
  margin-top: 0.7rem;
  border: 1px solid var(--pd-line);
  border-radius: 16px;
  box-shadow: var(--pd-shadow-sm);
}

.da-table {
  width: 100%;
  min-width: 40rem;
  border-collapse: separate;
  border-spacing: 0;
  font-size: 0.82rem;

  .col-state {
    width: 8rem;
  }

  .col-actions {
    width: 5rem;
  }

  th,
  td {
    padding: 0.65rem 0.7rem;
    text-align: left;
    vertical-align: middle;
    overflow-wrap: anywhere;

    &:first-child {
      padding-left: 1rem;
    }

    &:last-child {
      padding-right: 1rem;
    }
  }

  th {
    border-bottom: 2px solid var(--pd-gold);
    background: var(--pd-gold-soft);
    color: var(--pd-navy);
    font-size: 0.66rem;
    font-weight: 800;
    letter-spacing: 0.03em;
    text-transform: uppercase;
  }

  tbody tr + tr td {
    border-top: 1px solid var(--pd-line);
  }

  .is-center {
    text-align: center;
  }

  &__empty {
    padding: 1.6rem 1rem;
    color: var(--pd-muted);
    text-align: center;
  }
}

.da-tag {
  display: inline-block;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: #e8f7ee;
  color: #15803d;
  font-size: 0.7rem;
  font-weight: 800;

  &--warn {
    background: #fff4d6;
    color: #92400e;
  }
}

// ── Botón ⋯ y su menú ────────────────────────────────────────────────
.da-more {
  @include focus-ring;
  display: inline-grid;
  place-items: center;
  width: 2.1rem;
  height: 2.1rem;
  border: 1px solid var(--pd-line);
  border-radius: 10px;
  background: #fff;
  color: var(--pd-navy);
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;

  &:hover {
    border-color: var(--pd-gold);
    background: var(--pd-gold-soft);
  }

  &[aria-expanded='true'] {
    border-color: var(--pd-gold);
    background: var(--pd-gold);
    box-shadow: 0 6px 16px rgb(255 198 26 / 0.45);
  }
}

// El menú se dibuja fuera del componente: necesita sus propias variables y fuente.
.da-menu {
  @include host;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  min-width: 13rem;
  padding: 0.4rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: var(--pd-surface);
  box-shadow: 0 18px 40px rgb(15 30 68 / 0.22);
  animation: da-menu-in 0.16s var(--pd-ease) both;

  &__item {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    width: 100%;
    padding: 0.55rem 0.75rem;
    border: 0;
    border-radius: 10px;
    background: transparent;
    color: var(--pd-ink);
    font-family: inherit;
    font-size: 0.82rem;
    font-weight: 700;
    text-align: left;
    cursor: pointer;

    i {
      width: 1.1rem;
      color: var(--pd-gold-deep);
      text-align: center;
    }

    &:hover,
    &:focus-visible {
      background: var(--pd-gold-soft);
      outline: none;
    }
  }
}

@keyframes da-spin {
  to {
    transform: rotate(360deg);
  }
}

@keyframes da-menu-in {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
}

@include pd.pd-reduced-motion {
  .da-spinner,
  .da-menu {
    animation: none;
    transition: none;
  }
}
```

### 3.8 `user-data-admin-form` (nuevo)

La ficha de la persona. Lee el correo de `?e=` en la URL, carga la ficha, muestra el aviso según lo que pasó con el directorio y guarda. Tras guardar vuelve a cargar la ficha.

#### 3.8.1 `src/app/features/user-data-admin/presentation/user-data-admin-form/user-data-admin-form-page.component.ts`

```ts
import { isPlatformServer } from '@angular/common';
import { Component, effect, inject, PLATFORM_ID, signal } from '@angular/core';
import { LayoutComponent } from '@core/layout/layout.component';
import { GlobalPermissionsService } from '@core/services/global-permissions.service';
import { UserInfoService } from '@core/services/user-info-msal.service';
import { HeaderComponent } from '@shared/components/header/header.component';
import { SkeletonRequests } from '@shared/components/skeleton-loader/skeleton-request/skeleton-requests/skeleton-requests.component';
import { MenuPermission } from '@shared/entities/general/menu-permissions-service';
import { GlobalNotificationService } from '@shared/services/global-notification-alerts.service';
import { UserDataAdminFormComponent } from './user-data-admin-form.component';

/** Ruta /datos-usuarios/ficha?e=correo: la ficha de una persona. Mismo permiso que el buscador. */
@Component({
  selector: 'app-user-data-admin-form-page',
  imports: [LayoutComponent, HeaderComponent, SkeletonRequests, UserDataAdminFormComponent],
  templateUrl: './user-data-admin-form-page.component.html',
})
export class UserDataAdminFormPageComponent {
  private readonly userInfoService = inject(UserInfoService);
  private readonly globalNotificationService = inject(GlobalNotificationService);
  private readonly permissionsService = inject(GlobalPermissionsService);
  private readonly platformId = inject(PLATFORM_ID);

  notificationCount = signal<number>(0);
  userName = signal<string>('');
  userEmail = signal<string>('');
  userRole = signal<string>('');
  permissions = signal<MenuPermission[]>([]);
  isLoadingPermissions = signal<boolean>(true);

  constructor() {
    if (isPlatformServer(this.platformId)) {
      return;
    }

    this.userInfoService.loadUserInfo().then(user => {
      if (!user?.mail) {
        return;
      }

      this.userEmail.set(user.mail);
      this.userName.set(user.displayName);
      this.userRole.set(user.jobTitle || '');
      this.globalNotificationService.refreshNotifications(user.mail);

      this.permissionsService.loadPermissions(user.mail)
        .then(result => {
          if (!result.hasError) {
            this.permissions.set(result.response);
          }
        })
        .finally(() => this.isLoadingPermissions.set(false));
    });

    effect(() => {
      this.notificationCount.set(this.globalNotificationService.notificationCount());
    });
  }
}
```

#### 3.8.2 `src/app/features/user-data-admin/presentation/user-data-admin-form/user-data-admin-form-page.component.html`

```html
@if (isLoadingPermissions()) {
  <app-requests-page-skeleton></app-requests-page-skeleton>
} @else {
  <app-layout [permissions]="permissions()">
    <app-header
      [title]="'Datos de usuarios'"
      [userName]="userName()"
      [userEmail]="userEmail()"
      [userRole]="userRole()"
      [notificationCount]="notificationCount()"
      [subText]="'Ficha de la persona: complete lo que falte y guarde'">
    </app-header>

    <app-user-data-admin-form />
  </app-layout>
}
```

#### 3.8.3 `src/app/features/user-data-admin/presentation/user-data-admin-form/user-data-admin-form.component.ts`

```ts
import { isPlatformServer } from '@angular/common';
import { Component, computed, effect, inject, PLATFORM_ID, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormArray, FormBuilder, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { ActivatedRoute, Router, RouterLink } from '@angular/router';
import { AcademyListComponent } from '@features/users/presentation/user-form-component/academy-info/Academy-list-component/academy-list.component';
import { EmergencyContactComponent } from '@features/users/presentation/user-form-component/familiar-info/emergency-contact-component/emergency-contact.component';
import { FamiliarListComponent } from '@features/users/presentation/user-form-component/familiar-info/familiar-list-component/familiar-list.component';
import { ProfesionalExperienceList } from '@features/users/presentation/user-form-component/profesional-experience/profesional-experience-list/profesional-experience-list.component';
import { NotificationService } from '@shared/services/notification.service';
import { map } from 'rxjs';
import { UserDataAdminFacade } from '../../application/user-data-admin.fecade';
import { UserDataAdminProfile } from '../../domain/user-data-admin.models';
import { buildUserDataForm, fillUserDataForm, todayInput, toSaveRequest } from '../ui/user-data-form';
import { AdminPersonalInformationComponent } from './admin-personal-information/admin-personal-information.component';

type Tone = 'ok' | 'warn' | 'info';

interface Notice {
  tone: Tone;
  icon: string;
  title: string;
  text: string;
  /** Muestra «Reintentar directorio». */
  retry?: boolean;
}

/**
 * La ficha de una persona: el mismo formulario de «Mis datos» (con sus mismos componentes de hijos,
 * estudios y experiencia) para que un administrador lo llene por ella. Si el directorio falla, todo
 * se escribe a mano; los términos y condiciones los acepta solo la persona.
 */
@Component({
  selector: 'app-user-data-admin-form',
  imports: [
    ReactiveFormsModule, RouterLink,
    AdminPersonalInformationComponent, FamiliarListComponent, EmergencyContactComponent,
    AcademyListComponent, ProfesionalExperienceList,
  ],
  templateUrl: './user-data-admin-form.component.html',
  styleUrls: [
    '../../../users/presentation/user-form-component/user-form.component.scss',
    './user-data-admin-form.component.scss',
  ],
})
export class UserDataAdminFormComponent {
  private readonly fb = inject(FormBuilder);
  private readonly route = inject(ActivatedRoute);
  private readonly router = inject(Router);
  private readonly facade = inject(UserDataAdminFacade);
  private readonly notifications = inject(NotificationService);
  private readonly platformId = inject(PLATFORM_ID);

  readonly form: FormGroup = buildUserDataForm(this.fb);
  readonly today = todayInput();

  readonly email = toSignal(this.route.queryParamMap.pipe(map(params => (params.get('e') ?? '').trim())), { initialValue: '' });
  profile = signal<UserDataAdminProfile | null>(null);
  state = signal<'loading' | 'error' | 'ready'>('loading');
  loadError = signal('');
  saving = signal(false);
  saveErrors = signal<string[]>([]);

  readonly personalData = computed(() => this.form.get('personalData') as FormGroup);
  get relatives(): FormArray { return this.form.get('relatives') as FormArray; }
  get emergencyContact(): FormGroup { return this.form.get('emergencyContact') as FormGroup; }
  get education(): FormArray { return this.form.get('education') as FormArray; }
  get workExperience(): FormArray { return this.form.get('workExperience') as FormArray; }

  readonly title = computed(() => {
    const person = this.profile();
    return person?.personalData.displayName?.trim() || person?.email || this.email();
  });

  readonly notice = computed<Notice | null>(() => {
    const person = this.profile();
    if (!person) {
      return null;
    }

    switch (person.directoryStatus) {
      case 'Ok':
        return person.prefilledFields.includes('birthDate')
          ? {
            tone: 'ok', icon: 'fa-circle-check', title: 'Datos del directorio',
            text: 'Los campos marcados «Del directorio» se llenaron solos. Revíselos y complete lo que falte.',
          }
          : {
            tone: 'warn', icon: 'fa-triangle-exclamation', title: 'El directorio no trajo la fecha de nacimiento',
            text: 'Escríbala a mano en «Datos personales»; los demás datos que había se llenaron solos.',
          };
      case 'NotFound':
        return {
          tone: 'warn', icon: 'fa-triangle-exclamation', title: 'No está en el directorio',
          text: 'No se encontró esa cuenta en Microsoft. Escriba los datos de la persona a mano.',
        };
      case 'Unavailable':
        return {
          tone: 'warn', icon: 'fa-triangle-exclamation', title: 'No se pudo consultar el directorio',
          text: 'Microsoft no respondió. Puede escribir los datos a mano o intentar de nuevo.', retry: true,
        };
      default:
        return person.exists
          ? {
            tone: 'info', icon: 'fa-circle-info', title: 'Datos guardados',
            text: 'Estos son los datos registrados. Al guardar se reemplazan por lo que vea aquí.',
          }
          : null;
    }
  });

  constructor() {
    effect(() => {
      const email = this.email();
      if (isPlatformServer(this.platformId)) {
        return;
      }

      if (!email) {
        this.fail('Falta el correo de la persona. Vuelva al buscador y elíjala.');
        return;
      }

      void this.load(email);
    });
  }

  async load(email: string = this.email()): Promise<void> {
    this.state.set('loading');
    this.saveErrors.set([]);

    const result = await this.facade.getProfile(email);

    if (result.hasError || !result.response) {
      this.fail(result.errors[0] ?? 'No se pudo cargar la ficha. Intenta de nuevo.');
      return;
    }

    fillUserDataForm(this.fb, this.form, result.response);
    if (!result.response.isActive) {
      this.form.disable({ emitEvent: false });
    }

    this.profile.set(result.response);
    this.state.set('ready');
  }

  async save(): Promise<void> {
    const person = this.profile();
    if (!person || this.saving()) {
      return;
    }

    if (this.form.invalid) {
      this.form.markAllAsTouched();
      this.notifications.warning('Revise los campos marcados en rojo.', 'toast');
      return;
    }

    this.saving.set(true);
    this.saveErrors.set([]);
    const result = await this.facade.save(toSaveRequest(this.form));
    this.saving.set(false);

    if (result.hasError) {
      this.saveErrors.set(result.errors);
      this.notifications.warning(result.errors[0] ?? 'No se pudieron guardar los datos.', 'toast');
      return;
    }

    this.notifications.success(
      person.termsAccepted
        ? 'Datos guardados.'
        : 'Datos guardados. La persona debe aceptar los términos y condiciones al ingresar a «Mis datos».',
      'toast');
    await this.load(person.email);
  }

  back(): void {
    void this.router.navigate(['/datos-usuarios']);
  }

  private fail(message: string): void {
    this.loadError.set(message);
    this.state.set('error');
  }
}
```

#### 3.8.4 `src/app/features/user-data-admin/presentation/user-data-admin-form/user-data-admin-form.component.html`

```html
@switch (state()) {
  @case ('loading') {
    <div class="ud-page">
      <div class="ud">
        <div class="da-skeleton" aria-busy="true" aria-label="Cargando la ficha">
          <span></span><span></span><span></span>
        </div>
      </div>
    </div>
  }

  @case ('error') {
    <div class="ud-page">
      <div class="ud">
        <div class="da-error" role="alert">
          <i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i>
          <div>
            <strong>No se pudo abrir la ficha.</strong>
            <p>{{ loadError() }}</p>
            <div class="da-error__actions">
              @if (email()) {
                <button type="button" class="da-btn da-btn--gold" (click)="load()">Reintentar</button>
              }
              <a class="da-btn" routerLink="/datos-usuarios">Volver al buscador</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  }

  @default {
    @if (profile(); as person) {
      <div class="ud-page">
        <div class="ud">

          <header class="da-person">
            <div class="da-person__text">
              <a class="da-back" routerLink="/datos-usuarios"><i class="fa-solid fa-arrow-left" aria-hidden="true"></i> Volver al buscador</a>
              <h1>{{ title() }}</h1>
              <p>{{ person.email }}</p>
            </div>
            <div class="da-person__tags">
              @if (person.exists) {
                <span class="da-tag">Ya registrada</span>
              } @else {
                <span class="da-tag da-tag--warn">Persona nueva</span>
              }
              @if (!person.isActive) {
                <span class="da-tag da-tag--danger">Inactiva</span>
              }
              @if (person.exists || person.termsAccepted) {
                @if (person.termsAccepted) {
                  <span class="da-tag">Términos aceptados</span>
                } @else {
                  <span class="da-tag da-tag--warn">Términos pendientes</span>
                }
              }
            </div>
          </header>

          @if (!person.isActive) {
            <div class="da-notice da-notice--error" role="alert">
              <i class="fa-solid fa-user-slash" aria-hidden="true"></i>
              <div>
                <strong>La persona está inactiva.</strong>
                Actívela en «Administración de usuarios» y vuelva aquí para editar sus datos.
              </div>
            </div>
          }

          @if (notice(); as info) {
            <div class="da-notice da-notice--{{ info.tone }}" [attr.role]="info.tone === 'warn' ? 'alert' : 'status'">
              <i class="fa-solid {{ info.icon }}" aria-hidden="true"></i>
              <div>
                <strong>{{ info.title }}.</strong> {{ info.text }}
                @if (info.retry) {
                  <button type="button" class="da-link" (click)="load()">Reintentar directorio</button>
                }
              </div>
            </div>
          }

          <form [formGroup]="form" (ngSubmit)="save()" class="user-data-form">
            <div class="accordion" id="accordionAdminUsuario">

              <div class="accordion-item">
                <h2 class="accordion-header">
                  <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#adminDatosPersonales" aria-expanded="true">
                    <span class="accordion-title-wrap">
                      <span class="accordion-title-icon"><i class="fa-solid fa-id-card" aria-hidden="true"></i></span>
                      <span>Datos Personales</span>
                    </span>
                  </button>
                </h2>
                <div id="adminDatosPersonales" class="accordion-collapse collapse show">
                  <div class="accordion-body">
                    <app-admin-personal-information
                      [group]="personalData()"
                      [prefilled]="person.prefilledFields"
                      [documentFromMaster]="person.documentFromMaster"
                      [today]="today" />
                  </div>
                </div>
              </div>

              <div class="accordion-item">
                <h2 class="accordion-header">
                  <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#adminInfoFamiliar" aria-expanded="false">
                    <span class="accordion-title-wrap">
                      <span class="accordion-title-icon accordion-title-icon--rose"><i class="fa-solid fa-people-roof" aria-hidden="true"></i></span>
                      <span>Información de los Hijos</span>
                    </span>
                  </button>
                </h2>
                <div id="adminInfoFamiliar" class="accordion-collapse collapse">
                  <div class="accordion-body">
                    <app-familiar-list-component [relatives]="relatives"></app-familiar-list-component>
                    <hr class="ud-divider">
                    <h3 class="ud-subtitle">Contacto de emergencia</h3>
                    <app-emergency-contact [group]="emergencyContact"></app-emergency-contact>
                  </div>
                </div>
              </div>

              <div class="accordion-item">
                <h2 class="accordion-header">
                  <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#adminEstudios" aria-expanded="false">
                    <span class="accordion-title-wrap">
                      <span class="accordion-title-icon accordion-title-icon--blue"><i class="fa-solid fa-graduation-cap" aria-hidden="true"></i></span>
                      <span>Formación Académica</span>
                    </span>
                  </button>
                </h2>
                <div id="adminEstudios" class="accordion-collapse collapse">
                  <div class="accordion-body">
                    <app-academy-list-component [groups]="education"></app-academy-list-component>
                  </div>
                </div>
              </div>

              <div class="accordion-item">
                <h2 class="accordion-header">
                  <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#adminInfoProfesional" aria-expanded="false">
                    <span class="accordion-title-wrap">
                      <span class="accordion-title-icon accordion-title-icon--violet"><i class="fa-solid fa-briefcase" aria-hidden="true"></i></span>
                      <span>Información Profesional</span>
                    </span>
                  </button>
                </h2>
                <div id="adminInfoProfesional" class="accordion-collapse collapse">
                  <div class="accordion-body">
                    <app-profesional-experience-list [groups]="workExperience"></app-profesional-experience-list>
                  </div>
                </div>
              </div>
            </div>

            <div class="da-terms" [class.is-accepted]="person.termsAccepted">
              <i class="fa-solid" [class.fa-circle-check]="person.termsAccepted" [class.fa-hourglass-half]="!person.termsAccepted" aria-hidden="true"></i>
              <div>
                <strong>Términos y condiciones: {{ person.termsAccepted ? 'aceptados' : 'pendientes' }}.</strong>
                @if (person.termsAccepted) {
                  La persona ya los aceptó; guardar aquí no los cambia.
                } @else {
                  Solo la persona puede aceptarlos: se le piden al ingresar a «Mis datos». Quien guarda aquí no los acepta por ella.
                }
              </div>
            </div>

            @if (saveErrors().length > 0) {
              <div class="da-notice da-notice--error" role="alert">
                <i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i>
                <div>
                  <strong>No se guardó:</strong>
                  <ul class="da-errors">
                    @for (error of saveErrors(); track error) {
                      <li>{{ error }}</li>
                    }
                  </ul>
                </div>
              </div>
            }

            <div class="form-submit-bar d-flex justify-content-end gap-2 mt-4">
              <button type="button" class="da-btn" (click)="back()">Cancelar</button>
              <button type="submit" class="form-submit-btn" [disabled]="saving() || !person.isActive">
                <i class="fa-solid fa-floppy-disk" aria-hidden="true"></i>
                {{ saving() ? 'Guardando…' : 'Guardar datos' }}
              </button>
            </div>
          </form>

        </div>
      </div>
    }
  }
}
```

#### 3.8.5 `src/app/features/user-data-admin/presentation/user-data-admin-form/user-data-admin-form.component.scss`

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;

// Los estilos de la página, los acordeones y los campos llegan de user-form.component.scss («Mis datos»).
// Aquí solo va lo propio de la ficha del administrador.

.da-person {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1.1rem 1.6rem;
  border-radius: var(--pd-radius);
  background: linear-gradient(135deg, #fffbeb 0%, #ffffff 100%);
  box-shadow: var(--pd-shadow);

  h1 {
    margin: 0.35rem 0 0;
    color: var(--pd-navy);
    font-size: clamp(1.4rem, 2.6vw, 1.9rem);
    font-weight: 800;
    line-height: 1.15;
  }

  p {
    margin: 0.2rem 0 0;
    color: #34476f;
    font-size: 0.92rem;
  }

  &__tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
  }
}

.da-back {
  color: var(--pd-navy);
  font-size: 0.8rem;
  font-weight: 800;
  text-decoration: none;

  &:hover {
    text-decoration: underline;
  }
}

.da-tag {
  display: inline-block;
  padding: 0.25rem 0.7rem;
  border-radius: 999px;
  background: #e8f7ee;
  color: #15803d;
  font-size: 0.72rem;
  font-weight: 800;

  &--warn {
    background: #fff4d6;
    color: #92400e;
  }

  &--danger {
    background: #fee2e2;
    color: #b91c1c;
  }
}

.da-notice {
  display: flex;
  gap: 0.75rem;
  padding: 0.8rem 1rem;
  border-radius: var(--pd-radius-sm);
  font-size: 0.86rem;
  line-height: 1.45;

  i {
    margin-top: 0.15rem;
  }

  &--ok {
    background: #ecfdf3;
    color: #166534;
    border: 1px solid #86efac;
  }

  &--info {
    background: #eff6ff;
    color: #1e3a8a;
    border: 1px solid #bfdbfe;
  }

  &--warn {
    background: #fffbeb;
    color: #92400e;
    border: 1px solid #fcd34d;
  }

  &--error {
    background: #fef2f2;
    color: #b91c1c;
    border: 1px solid #fecaca;
  }
}

.da-errors {
  margin: 0.3rem 0 0;
  padding-left: 1.1rem;
}

.da-link {
  padding: 0;
  border: 0;
  background: none;
  color: var(--pd-navy);
  font: inherit;
  font-weight: 800;
  text-decoration: underline;
  cursor: pointer;
}

.da-terms {
  display: flex;
  gap: 0.75rem;
  margin-top: 1.1rem;
  padding: 0.85rem 1.1rem;
  border-radius: var(--pd-radius-sm);
  background: #fffbeb;
  color: #92400e;
  font-size: 0.86rem;
  line-height: 1.45;

  i {
    margin-top: 0.15rem;
  }

  &.is-accepted {
    background: #ecfdf3;
    color: #166534;
  }
}

.da-btn {
  @include pd.pd-btn-outline;
  padding: 0.6rem 1.2rem;
  font-size: 0.84rem;
  text-decoration: none;
  white-space: nowrap;

  &--gold {
    @include pd.pd-btn-gold;
    padding: 0.6rem 1.2rem;
  }
}

.da-error {
  display: flex;
  gap: 0.9rem;
  padding: 1.1rem 1.3rem;
  border-radius: var(--pd-radius);
  background: #fef2f2;
  color: #b91c1c;

  p {
    margin: 0.3rem 0 0.8rem;
  }

  &__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
  }
}

.da-skeleton {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;

  span {
    display: block;
    height: 6rem;
    border-radius: 16px;
    background: linear-gradient(90deg, #eef2fa 25%, #f8faff 50%, #eef2fa 75%);
    background-size: 200% 100%;
    animation: da-shimmer 1.2s linear infinite;
  }
}

@keyframes da-shimmer {
  to {
    background-position: -200% 0;
  }
}
```

### 3.9 `admin-personal-information` (nuevo)

Los 10 campos de datos personales, todos editables (el correo corporativo va bloqueado), con la etiqueta **Del directorio** / **Del maestro de usuarios** en los que se pre-llenaron.

#### 3.9.1 `src/app/features/user-data-admin/presentation/user-data-admin-form/admin-personal-information/admin-personal-information.component.ts`

```ts
import { Component, Input } from '@angular/core';
import { AbstractControl, FormGroup, ReactiveFormsModule } from '@angular/forms';

interface PersonalField {
  name: string;
  label: string;
  type: 'text' | 'email' | 'date';
  /** digits: solo números (se quita todo lo demás al escribir). */
  digits?: boolean;
  maxLength?: number;
  hint?: string;
}

/**
 * Datos personales con todos los campos editables. A diferencia de «Mis datos», la fecha de nacimiento
 * y el documento se pueden escribir a mano (salvo el documento que viene del maestro de usuarios).
 */
@Component({
  selector: 'app-admin-personal-information',
  imports: [ReactiveFormsModule],
  templateUrl: './admin-personal-information.component.html',
  styleUrls: [
    '../../../../users/presentation/user-form-component/personal-information/personal-information.component.scss',
    './admin-personal-information.component.scss',
  ],
})
export class AdminPersonalInformationComponent {
  @Input({ required: true }) group!: FormGroup;
  /** Campos que el API llenó desde el directorio o el maestro. */
  @Input() prefilled: readonly string[] = [];
  @Input() documentFromMaster = false;
  /** yyyy-MM-dd: tope de la fecha de nacimiento. */
  @Input() today = '';

  readonly fields: PersonalField[] = [
    { name: 'documentId', label: 'Documento de identidad', type: 'text', digits: true, maxLength: 30, hint: 'Solo números.' },
    { name: 'corpEmail', label: 'Correo corporativo', type: 'email' },
    { name: 'name', label: 'Nombres', type: 'text', maxLength: 100 },
    { name: 'familyName', label: 'Apellidos', type: 'text', maxLength: 100 },
    { name: 'displayName', label: 'Nombre completo', type: 'text', maxLength: 100, hint: 'Como se verá en la aplicación.' },
    { name: 'email', label: 'Correo personal', type: 'email', maxLength: 100 },
    { name: 'phone', label: 'Teléfono', type: 'text', digits: true, maxLength: 10, hint: '10 dígitos, sin espacios.' },
    { name: 'address', label: 'Dirección', type: 'text', maxLength: 100 },
    { name: 'birthDate', label: 'Fecha de nacimiento', type: 'date' },
    { name: 'placeOfBirth', label: 'Lugar de nacimiento', type: 'text', maxLength: 100 },
  ];

  isPrefilled(name: string): boolean {
    return this.prefilled.includes(name);
  }

  sourceLabel(name: string): string {
    return name === 'documentId' && this.documentFromMaster ? 'Del maestro de usuarios' : 'Del directorio';
  }

  isInvalid(name: string): boolean {
    const control = this.group.get(name);
    return !!control && control.invalid && (control.touched || control.dirty);
  }

  /** El primer mensaje de error: los validadores del proyecto ya traen su texto; los de Angular se traducen aquí. */
  errorText(name: string): string | null {
    const control: AbstractControl | null = this.group.get(name);
    const errors = control?.errors;
    if (!errors) {
      return null;
    }

    for (const [key, value] of Object.entries(errors)) {
      if (typeof value === 'string') {
        return value;
      }
      if (key === 'required') {
        return 'Este dato es obligatorio.';
      }
      if (key === 'maxlength') {
        return `Máximo ${(value as { requiredLength: number }).requiredLength} caracteres.`;
      }
    }

    return 'El valor no es válido.';
  }

  onInput(event: Event, field: PersonalField): void {
    if (!field.digits) {
      return;
    }

    const input = event.target as HTMLInputElement;
    const digits = input.value.replace(/[^0-9]/g, '');
    if (digits !== input.value) {
      input.value = digits;
      this.group.get(field.name)?.setValue(digits);
    }
  }
}
```

#### 3.9.2 `src/app/features/user-data-admin/presentation/user-data-admin-form/admin-personal-information/admin-personal-information.component.html`

```html
<div [formGroup]="group" class="row mb-3">
  @for (field of fields; track field.name) {
    <div class="col-md-6">
      <label [for]="'da-' + field.name" class="form-label">
        {{ field.label }}
        @if (isPrefilled(field.name)) {
          <span class="da-chip" [title]="'Este dato se llenó automáticamente: revíselo'">{{ sourceLabel(field.name) }}</span>
        }
      </label>

      <div class="field-wrap">
        <input class="form-control" [id]="'da-' + field.name" [formControlName]="field.name"
          [type]="field.type" [attr.maxlength]="field.maxLength ?? null"
          [attr.max]="field.type === 'date' ? today : null"
          [attr.inputmode]="field.digits ? 'numeric' : null"
          [attr.autocomplete]="'off'"
          (input)="onInput($event, field)"
          [class.is-invalid]="isInvalid(field.name)">
        <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
      </div>

      @if (isInvalid(field.name)) {
        <div class="field-error">{{ errorText(field.name) }}</div>
      } @else if (field.hint) {
        <div class="da-hint">{{ field.hint }}</div>
      }
    </div>
  }
</div>
```

#### 3.9.3 `src/app/features/user-data-admin/presentation/user-data-admin-form/admin-personal-information/admin-personal-information.component.scss`

```scss
// Los estilos de campos (.form-control, .field-wrap, .field-error) llegan del @use de personal-information.component.scss.
.da-chip {
  display: inline-block;
  margin-left: 0.4rem;
  padding: 0.1rem 0.5rem;
  border-radius: 999px;
  background: #fff4d6;
  color: #92400e;
  font-size: 0.64rem;
  font-weight: 800;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  vertical-align: middle;
}

.da-hint {
  margin-top: 0.25rem;
  color: #6b7488;
  font-size: 0.74rem;
}
```

### 3.10 `src/app/app.routes.ts`

Agregue estas dos rutas justo antes de la de `user-administration` (o de `roles-permissions`; el orden entre rutas distintas no importa). `permissionGuard` manda al inicio a quien no tenga la página **Datos de usuarios**; la ficha usa el mismo permiso mediante `data.permissionPath`:

```ts
  {
    // Datos de usuarios: el administrador llena «Mis datos» de otra persona (permiso datos-usuarios).
    path: 'datos-usuarios',
    canActivate: [permissionGuard],
    loadComponent: () =>
      import('@features/user-data-admin/presentation/user-data-admin-page/user-data-admin-page.component').then(m => m.UserDataAdminPageComponent)
  },
  {
    path: 'datos-usuarios/ficha',
    canActivate: [permissionGuard],
    data: { permissionPath: 'datos-usuarios' },
    loadComponent: () =>
      import('@features/user-data-admin/presentation/user-data-admin-form/user-data-admin-form-page.component').then(m => m.UserDataAdminFormPageComponent)
  },
```

El menú lateral no necesita cambios: la página sale de `dbo.menu` (la creó el script) y se ve en *Administración*. Si ya usa el menú administrable, puede moverla desde **Menús**.

### 3.11 Probar

1. `ng build` sin errores. La prueba opcional del paso 3.5: `ng test --include 'src/app/features/user-data-admin/**/*.spec.ts'` (18 casos; si `ng test` del proyecto completo no compila por specs viejos ajenos, use un `tsconfig.spec` temporal que incluya solo ese archivo).
2. Entre con un SuperUsuario: en el sidebar, **Administración → Datos de usuarios**.
3. **Buscar:** escriba 2 letras. Salen personas de la aplicación y del directorio; la columna **Datos** dice *Con datos* o *Sin datos*. En ⋯: **Completar datos** (o **Editar datos**) y **Copiar correo**.
4. **Persona nueva con el directorio bien:** abra la ficha de alguien sin datos. Debe salir el aviso verde «Datos del directorio» y las etiquetas **Del directorio** en lo que se llenó solo. Complete lo que falta (documento si no hay maestro, correo personal, dirección, lugar de nacimiento) y **Guardar datos**. Sale «Datos guardados. La persona debe aceptar los términos…» y la ficha se recarga como *Ya registrada* con *Términos pendientes*.
5. **Directorio caído:** simúlelo como en 2.14. El buscador avisa que Microsoft no respondió y deja **Abrir por correo**; escriba un correo corporativo, abra la ficha (aviso «No se pudo consultar el directorio» con **Reintentar directorio**), escriba todo a mano y guarde.
6. **Persona que ya tiene datos:** la ficha trae lo guardado (aviso azul «Datos guardados»); cambie la dirección y guarde. Revise que hijos, estudios y experiencia siguen ahí.
7. **Persona inactiva:** la ficha sale bloqueada con el aviso rojo y **Guardar** deshabilitado.
8. **La persona acepta después:** entre como esa persona a **Mis datos**: sus datos ya están y le pide aceptar los términos; al guardar quedan aceptados. Vuelva a la ficha del administrador: ahora dice *Términos aceptados*.
9. **Auditoría:** en la pantalla de auditoría el cambio aparece a nombre del administrador, módulo *Usuarios*.
10. Entre con un usuario sin la página: `/datos-usuarios` lo devuelve al inicio.

---

## Notas y límites

- **El administrador no acepta términos por nadie.** La ficha lo dice siempre («Términos y condiciones: pendientes») y avisa al guardar. Si el área jurídica exige otra cosa (por ejemplo, un consentimiento firmado), este es el único punto de política que tendría que cambiar.
- **La persona nueva queda activa y con rol desde el primer guardado**, aunque los términos estén pendientes (así funciona hoy `SaveUserAsync`). No verifiqué si la aplicación obliga a esa persona a pasar por «Mis datos» al ingresar; la ficha avisa que los términos están pendientes para que el administrador se lo diga.
- **Fecha de nacimiento del directorio.** La propiedad de Microsoft Graph para el cumpleaños de un usuario es **`birthday`** (hay que pedirla con `$select`). Es opcional y suele venir vacía; por eso el módulo la pide aparte y no falla si no llega. Qué contiene la de su organización lo confirma el Explorador de Graph. **«Mis datos» hoy toma la fecha de `employeeId`** (no de `birthday`): este módulo **no depende** de ese campo ni lo toca.
- **Lo que no se probó contra Microsoft real:** el módulo se probó con un directorio simulado (respuestas, errores y códigos HTTP de Graph). Pruebe el primer caso real con una persona que sí esté en el directorio.
- **El documento viene del maestro de usuarios** si existe; si el maestro no tiene a la persona (o falla), el administrador lo escribe.
- **Correos en distinto formato.** El correo corporativo se guarda en minúsculas y sin espacios. Si en su base hay correos corporativos con mayúsculas, la comparación depende de la colación de la columna (en SQL Server suele ser insensible a mayúsculas).
- **Usuario «Sistema».** Para crear personas nuevas, `SaveUserAsync` necesita el usuario con nombre «Sistema» (ya lo usa «Mis datos»); no se crea nada nuevo.
- **Cero llamadas desde el navegador al directorio:** las hace el API con el cliente de Graph que ya existe, así que el administrador no necesita permisos en Microsoft.

## Volver atrás (opcional)

Retire las dos rutas de `app.routes.ts` y la carpeta `features/user-data-admin` (Angular); la carpeta `Features/UserDataAdmin`, el controlador, el método `StoreUserDataAsAdminAsync`, la línea de `IUserService`, los dos registros y la constante (API). En `UpdateUserAsync` puede dejar el parámetro `updateNames` y el bloque de términos: no afectan a «Mis datos». En SQL:

```sql
DELETE p FROM dbo.permissions p JOIN dbo.menu m ON m.id_menu = p.id_menu WHERE m.path = N'datos-usuarios';
DELETE FROM dbo.menu WHERE path = N'datos-usuarios';
```

Los datos que los administradores ya guardaron quedan: son filas normales de «Mis datos».
