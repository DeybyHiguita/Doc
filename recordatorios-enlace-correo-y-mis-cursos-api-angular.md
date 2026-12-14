# Guía: el botón del correo usa el enlace del recordatorio + enlace en «Mis cursos» (API + Angular)

Tres cambios sobre el módulo de **recordatorios**:

1. **Validación de lo que usted reportó.** El botón «Ir al curso» del correo **no** toma la URL que se configura en el recordatorio: manda al portal. Esta guía lo corrige.
2. **Texto del botón.** «Ir al curso» pasa a **«Abrir enlace del recordatorio»**, y el botón solo sale si el recordatorio tiene enlace.
3. **Página «Mis cursos»** (la que usted llama «mis recordatorios»). Junto al botón de finalizar aparece el mismo enlace.

> **Prefijo DOCCB:** representa el prefijo real de los proyectos y namespaces. Reemplácelo al pegar el código.

## ¿El correo toma la URL configurada? No

El botón del correo siempre llevaba al **portal** (la dirección del propio sistema), por eso al darle clic le abría la misma aplicación. La causa, en tres lugares del API:

| Archivo | Qué hacía |
|---|---|
| `CourseAssignedEmailComposer.cs` (correo «te asignaron un curso») | `["CURSO_URL"] = portalUrl` |
| `CourseReminderEmailComposer.cs` (recordatorio de fecha límite) | `["CURSO_URL"] = portalUrl` |
| `CourseReminderEmailComposer.cs` (envío manual «enviar ahora») | `["CURSO_URL"] = portalUrl` |

`portalUrl` sale de la llave `Frontend:FrontendApp` de la configuración (la dirección de la aplicación). El campo `Url` del recordatorio **nunca se leía** para armar el correo: los datos que usan las alertas (`AssignmentUserRow` y `CourseAlertAssignment`) ni siquiera lo traían. La propia plantilla decía «Enlace para tomar el curso. Si no hay, enviar el del portal», o sea que la intención era usar el del curso.

## Qué cambia

| | Antes | Después |
|---|---|---|
| Botón del correo | «Ir al curso» → portal. Solo en cursos virtuales | **«Abrir enlace del recordatorio»** → el enlace configurado. En virtuales **y** presenciales, **solo si hay un enlace válido** |
| Botón «Ya lo hice» del correo | Formulario del portal | Igual (no cambia) |
| «Mis cursos» (tarjeta pendiente) | Solo «Marcar como finalizado» | Además **«Abrir enlace del recordatorio»** (abre en otra pestaña) |
| Editor del recordatorio | Campo libre | Mismo campo, con ayuda y aviso si lo escrito no es un enlace web |
| Base de datos | — | **Sin cambios** (no hay SQL ni migración) |

## Decisiones

| Tema | Decisión |
|---|---|
| Texto del botón | **«Abrir enlace del recordatorio»**. Usted propuso «ir al recordatorio» o «ir a página»; elegí uno más descriptivo y lo dejé fácil de cambiar (ver «Cambiar el texto del botón» al final) |
| Recordatorio sin enlace | **No sale el botón** (en el correo ni en «Mis cursos»). No se manda al portal como reemplazo: el otro botón del correo («Ya lo hice») ya lleva al portal |
| Modalidad | Sale en virtual y en presencial si hay enlace (antes solo en virtual). Si quiere el comportamiento anterior, ver «Solo en virtuales» al final |
| Qué enlaces se aceptan | Solo `http://` o `https://` completos, sin espacios ni comillas y sin `usuario:clave@`. Lo demás (por ejemplo `javascript:` o texto suelto) se trata como «sin enlace» **al leer**: nunca llega un botón roto ni un esquema peligroso a un correo |
| `www.sitio.com` | Se completa como `https://www.sitio.com` al guardar el recordatorio |
| Guardar un enlace inválido | **El API no lo rechaza** (solo si pasa de 2048 caracteres). Es a propósito: las pantallas de agregar grupo y de grupos del curso reenvían el enlace ya guardado y no tienen campo de enlace, y no deben fallar por un dato viejo. Quien sí avisa es el **editor** de Angular |
| Enlaces viejos sin `https://` | Quedan guardados, pero **no se muestran** en el correo ni en «Mis cursos» hasta que alguien los corrija en el editor |
| Correos ya enviados | No cambian: conservan el enlace al portal |

## Orden de despliegue

1. **API** (parte 1). Sin SQL, sin migración, sin llaves nuevas en `appsettings`.
2. **Angular** (parte 2). Es seguro en cualquier orden: si publica Angular primero, el enlace simplemente no aparece hasta que el API lo envíe.

Antes de empezar haga un commit en ambos proyectos.

---

## Parte 1. API

| Archivo | Acción |
|---|---|
| `DOCCB.Application/Features/Courses/Application/Helpers/CourseLinkHelper.cs` | Nuevo |
| `DOCCB.Application/Contracts/Persistence/ICourseCompletionRepository.cs` | Agregar 1 campo |
| `DOCCB.Infraestructure/Repositories/CourseCompletionRepository.cs` | Agregar 1 línea |
| `DOCCB.Application/Features/Courses/Application/DTOs/CompletionDtos.cs` | Agregar 1 propiedad |
| `DOCCB.Application/Features/Courses/Application/Services/CourseCompletionService.cs` | Agregar 1 línea |
| `DOCCB.Application/Features/CourseAlerts/Application/Dtos/CourseAlertCandidates.cs` | Agregar 1 campo |
| `DOCCB.Application/Features/CourseAlerts/Application/Helpers/CourseAlertProjections.cs` | Agregar 1 línea |
| `DOCCB.Application/Features/CourseAlerts/Application/Composers/CourseAssignedEmailComposer.cs` | 3 cambios |
| `DOCCB.Application/Features/CourseAlerts/Application/Composers/CourseReminderEmailComposer.cs` | 3 cambios |
| `DOCCB.Application/Features/MailNotification/Application/Helpers/EmailNotificationHelper.cs` | 2 adiciones |
| `DOCCB.Application/Features/MailNotification/Application/Services/MailNotificationService.cs` | 1 adición |
| `DOCCB.Application/EmailsTemplate/TemplateCourseAssignedUser.html` | 2 cambios |
| `DOCCB.Application/EmailsTemplate/TemplateCourseReminderUser.html` | 2 cambios |
| `DOCCB.Application/Features/Courses/Application/Helpers/CourseValidationHelper.cs` | 2 cambios |
| `DOCCB.Infraestructure.Tests/Features/CourseAlerts/` (3 archivos) | 2 nuevos y 1 reemplazado (opcional) |

### 1.1 `DOCCB.Application/Features/Courses/Application/Helpers/CourseLinkHelper.cs` (nuevo)

Una sola regla para todo el sistema: qué es un enlace válido. La usan el correo, «Mis cursos» y el guardado.


```csharp
namespace DOCCB.Application.Features.Courses.Application.Helpers
{
    /// <summary>
    /// El enlace opcional de un recordatorio (curso). Lo usan el correo y "Mis cursos".
    /// Solo vale un enlace web completo (http o https). Si lo que se guardó no lo es, se trata como "sin enlace":
    /// nunca se envía un botón roto y nunca sale otro esquema (por ejemplo javascript:) en un correo.
    /// </summary>
    public static class CourseLinkHelper
    {
        /// <summary>Largo de la columna course.url.</summary>
        public const int MaxLength = 2048;

        /// <summary>
        /// El enlace listo para usar, o null si no hay o no es válido.
        /// "www.sitio.com" se completa como "https://www.sitio.com"; lo demás se respeta tal cual lo escribió quien lo configuró.
        /// </summary>
        public static string? Normalize(string? raw)
        {
            var text = raw?.Trim();

            if (string.IsNullOrEmpty(text))
            {
                return null;
            }

            if (text.StartsWith("www.", StringComparison.OrdinalIgnoreCase))
            {
                text = "https://" + text;
            }

            // Sin espacios ni comillas o signos de HTML: no son parte de un enlace y no deben llegar a un atributo href.
            if (text.Length > MaxLength || text.Any(char.IsWhiteSpace) || text.IndexOfAny(['"', '<', '>']) >= 0)
            {
                return null;
            }

            if (!Uri.TryCreate(text, UriKind.Absolute, out var uri))
            {
                return null;
            }

            var isWeb = uri.Scheme == Uri.UriSchemeHttp || uri.Scheme == Uri.UriSchemeHttps;

            // Sin usuario:clave en el enlace (https://empresa.com@otro-sitio.com engaña a quien lo lee).
            return isWeb && !string.IsNullOrEmpty(uri.Host) && string.IsNullOrEmpty(uri.UserInfo) ? text : null;
        }
    }
}
```

### 1.2 `DOCCB.Application/Contracts/Persistence/ICourseCompletionRepository.cs`

`AssignmentUserRow` es el registro que trae las asignaciones de una persona. Agregue el enlace al final de la lista:

**Antes**

```csharp
        bool CourseRemoved,
        string? RoomName)
    {
```

**Después**

```csharp
        bool CourseRemoved,
        string? RoomName,
        string? Url)
    {
```

### 1.3 `DOCCB.Infraestructure/Repositories/CourseCompletionRepository.cs`

En el método `ToRow`, al final de la proyección:

**Antes**

```csharp
                    u.Assignment.Course.Room != null ? u.Assignment.Course.Room.Name : null);
        }
```

**Después**

```csharp
                    u.Assignment.Course.Room != null ? u.Assignment.Course.Room.Name : null,
                    u.Assignment.Course.Url);
        }
```

### 1.4 `DOCCB.Application/Features/Courses/Application/DTOs/CompletionDtos.cs`

En `MyCourseDto` (lo que recibe «Mis cursos»):

**Antes**

```csharp
        public bool IsOverdue { get; set; }
    }

    /// <summary>Lo que muestra el formulario.
```

**Después**

```csharp
        public bool IsOverdue { get; set; }
        /// <summary>El enlace que se configuró en el recordatorio, listo para abrir. null si no hay o no es válido.</summary>
        public string? Url { get; set; }
    }

    /// <summary>Lo que muestra el formulario.
```

### 1.5 `DOCCB.Application/Features/Courses/Application/Services/CourseCompletionService.cs`

En `GetMyCoursesAsync`, dentro del `Select` que arma cada `MyCourseDto` (no hace falta ningún `using` nuevo):

**Antes**

```csharp
                    IsOverdue = IsOverdue(row, today),
                })
```

**Después**

```csharp
                    IsOverdue = IsOverdue(row, today),
                    Url = CourseLinkHelper.Normalize(row.Url),
                })
```

### 1.6 `DOCCB.Application/Features/CourseAlerts/Application/Dtos/CourseAlertCandidates.cs`

`CourseAlertAssignment` es lo que usan los correos. Agregue el enlace al final:

**Antes**

```csharp
        string GroupName,
        DateOnly DueDate);
```

**Después**

```csharp
        string GroupName,
        DateOnly DueDate,
        string? Url);
```

### 1.7 `DOCCB.Application/Features/CourseAlerts/Application/Helpers/CourseAlertProjections.cs`

**Antes**

```csharp
                a.DueDate);
    }
```

**Después**

```csharp
                a.DueDate,
                a.Course.Url);
    }
```

> Si el compilador marca otro lugar que construya `AssignmentUserRow` o `CourseAlertAssignment` (por ejemplo, pruebas propias), agregue `null` como último argumento.

### 1.8 `DOCCB.Application/Features/CourseAlerts/Application/Composers/CourseAssignedEmailComposer.cs`

Es el correo «le asignaron un curso». Tres cambios.

**1. `using` nuevo** (arriba, junto a los demás):

**Antes**

```csharp
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.EmailAlertLog.Application.Constants;
```

**Después**

```csharp
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.Courses.Application.Helpers;
using DOCCB.Application.Features.EmailAlertLog.Application.Constants;
```

**2. El enlace del recordatorio.** Junto a `portalUrl`:

**Antes**

```csharp
            var portalUrl = _configuration["Frontend:FrontendApp"]?.TrimEnd('/') ?? string.Empty;

            // Solo los cursos presenciales muestran la sala.
```

**Después**

```csharp
            var portalUrl = _configuration["Frontend:FrontendApp"]?.TrimEnd('/') ?? string.Empty;
            // El enlace que se configuró en el recordatorio. Sin enlace válido, el correo no lleva ese botón.
            var courseUrl = CourseLinkHelper.Normalize(person.Url) ?? string.Empty;

            // Solo los cursos presenciales muestran la sala.
```

**3. El token del botón.** `CTA_URL` (el formulario) no cambia; `portalUrl` se sigue usando ahí:

**Antes**

```csharp
                ["CURSO_URL"] = portalUrl,
```

**Después**

```csharp
                ["CURSO_URL"] = WebUtility.HtmlEncode(courseUrl),
```

### 1.9 `DOCCB.Application/Features/CourseAlerts/Application/Composers/CourseReminderEmailComposer.cs`

Es el recordatorio de fecha límite. Tiene **dos** caminos que arman el correo: el envío normal y el envío manual («enviar ahora»). Hay que cambiar los dos. Este archivo ya tiene el `using` de `Courses.Application.Helpers`.

**1. Envío normal.** Busque la primera `var portalUrl` (la que va seguida directamente de `var tokens`):

**Antes**

```csharp
            var portalUrl = _configuration["Frontend:FrontendApp"]?.TrimEnd('/') ?? string.Empty;
            var tokens = new Dictionary<string, string>
```

**Después**

```csharp
            var portalUrl = _configuration["Frontend:FrontendApp"]?.TrimEnd('/') ?? string.Empty;
            // El enlace que se configuró en el recordatorio. Sin enlace válido, el correo no lleva ese botón.
            var courseUrl = CourseLinkHelper.Normalize(person.Url) ?? string.Empty;
            var tokens = new Dictionary<string, string>
```

**2. Envío manual** (el método `ComposeForRecipientAsync`; aquí la variable se llama `assignment`):

**Antes**

```csharp
            var portalUrl = _configuration["Frontend:FrontendApp"]?.TrimEnd('/') ?? string.Empty;

            var tokens = new Dictionary<string, string>
```

**Después**

```csharp
            var portalUrl = _configuration["Frontend:FrontendApp"]?.TrimEnd('/') ?? string.Empty;
            var courseUrl = CourseLinkHelper.Normalize(assignment.Url) ?? string.Empty;

            var tokens = new Dictionary<string, string>
```

**3. El token del botón: aparece dos veces** (una por cada camino). Cámbielo en **las dos**:

**Antes**

```csharp
                ["CURSO_URL"] = portalUrl,
```

**Después**

```csharp
                ["CURSO_URL"] = WebUtility.HtmlEncode(courseUrl),
```

### 1.10 `DOCCB.Application/Features/MailNotification/Application/Helpers/EmailNotificationHelper.cs`

Aquí viven los bloques por modalidad (`SOLO_VIRTUAL` / `SOLO_PRESENCIAL`). Se agrega un bloque nuevo, `SI_ENLACE`, que la plantilla usa para mostrar el botón **solo si hay enlace**. Una plantilla sin esos marcadores no cambia.

**1. Dos métodos nuevos**, justo encima del comentario de `IsPresencial`:

**Antes**

```csharp
        /// <summary>true si el token MODALIDAD de la plantilla dice "Presencial".
```

**Después**

```csharp
        /// <summary>
        /// Resuelve los bloques del enlace: <c>&lt;!--SI_ENLACE--&gt;...&lt;!--/SI_ENLACE--&gt;</c> se conserva solo
        /// si el correo trae un enlace (token CURSO_URL con valor). Una plantilla sin estos marcadores no cambia.
        /// </summary>
        public static string ApplyLinkBlocks(string html, bool hasLink) =>
            LinkBlock.Replace(html, match => hasLink ? match.Groups["content"].Value : string.Empty);

        /// <summary>true si el token CURSO_URL trae un enlace.</summary>
        public static bool HasLink(IDictionary<string, string> tokens) =>
            tokens.TryGetValue("CURSO_URL", out var url) && !string.IsNullOrWhiteSpace(url);

        /// <summary>true si el token MODALIDAD de la plantilla dice "Presencial".
```

**2. La expresión del bloque**, debajo de `ModalityBlock`:

**Antes**

```csharp
        private static readonly Regex ModalityBlock = new(
            @"<!--SOLO_(?<kind>VIRTUAL|PRESENCIAL)-->(?<content>.*?)<!--/SOLO_\k<kind>-->",
            RegexOptions.Singleline | RegexOptions.CultureInvariant);
```

**Después**

```csharp
        private static readonly Regex ModalityBlock = new(
            @"<!--SOLO_(?<kind>VIRTUAL|PRESENCIAL)-->(?<content>.*?)<!--/SOLO_\k<kind>-->",
            RegexOptions.Singleline | RegexOptions.CultureInvariant);

        private static readonly Regex LinkBlock = new(
            @"<!--SI_ENLACE-->(?<content>.*?)<!--/SI_ENLACE-->",
            RegexOptions.Singleline | RegexOptions.CultureInvariant);
```

### 1.11 `DOCCB.Application/Features/MailNotification/Application/Services/MailNotificationService.cs`

En `RenderHtmlTemplate`, después de resolver los bloques por modalidad y **antes** del ciclo que reemplaza los tokens. También se actualiza el comentario, que mencionaba el botón «Ir al curso»:

**Antes**

```csharp
            // Bloques por modalidad (p. ej. "Ir al curso" solo en virtuales). Sin marcadores no cambia nada.
            html = EmailNotificationHelper.ApplyModalityBlocks(html, EmailNotificationHelper.IsPresencial(tokens));
```

**Después**

```csharp
            // Bloques por modalidad (p. ej. la sala solo en presenciales). Sin marcadores no cambia nada.
            html = EmailNotificationHelper.ApplyModalityBlocks(html, EmailNotificationHelper.IsPresencial(tokens));

            // Bloques del enlace del recordatorio (el botón solo sale si el curso tiene enlace).
            html = EmailNotificationHelper.ApplyLinkBlocks(html, EmailNotificationHelper.HasLink(tokens));
```

### 1.12 Plantillas del correo

Dos cambios en cada plantilla: la documentación de la cabecera y el botón. Tenga presente que **dentro del comentario de la cabecera no se pueden escribir los marcadores completos** (el cierre del comentario terminaría la cabecera); por eso ahí solo se nombran.

#### 1.12.1 `DOCCB.Application/EmailsTemplate/TemplateCourseAssignedUser.html`

**Cabecera** (el comentario del inicio del archivo):

**Antes**

```html
      CURSO_URL      Enlace para tomar el curso. Si no hay, enviar el del portal.
      CTA_URL        Enlace al formulario: {portal}/mis-cursos?finalizar={assignmentUserId}.
      Bloques por modalidad (MailNotificationService los resuelve según el token MODALIDAD):
        Un comentario HTML de apertura SOLO_VIRTUAL y uno de cierre /SOLO_VIRTUAL encierran lo que
        solo se muestra en cursos virtuales. Igual con SOLO_PRESENCIAL para los presenciales.
        No escribir los marcadores completos aquí: el cierre de comentario terminaría esta cabecera.
```

**Después**

```html
      CURSO_URL      Enlace del recordatorio, el que se configuró en el curso (codificado para HTML). Vacío = el correo no lleva ese botón.
      CTA_URL        Enlace al formulario: {portal}/mis-cursos?finalizar={assignmentUserId}.
      Bloques por modalidad (MailNotificationService los resuelve según el token MODALIDAD):
        Un comentario HTML de apertura SOLO_VIRTUAL y uno de cierre /SOLO_VIRTUAL encierran lo que
        solo se muestra en cursos virtuales. Igual con SOLO_PRESENCIAL para los presenciales.
      Bloque del enlace: un comentario HTML de apertura SI_ENLACE y uno de cierre /SI_ENLACE encierran lo que
        solo se muestra cuando CURSO_URL trae un enlace (en cualquier modalidad).
        No escribir los marcadores completos aquí: el cierre de comentario terminaría esta cabecera.
```

**Botón.** Los marcadores `SOLO_VIRTUAL` que lo encerraban pasan a `SI_ENLACE`, y cambia el texto:

**Antes**

```html
<!--SOLO_VIRTUAL-->
                            <!-- Botón principal: ir al curso -->
                            <table role="presentation" cellpadding="0" cellspacing="0" border="0"
                                   style="margin-top:22px;">
                                <tr>
                                    <td bgcolor="#FFC107" style="border-radius:6px;">
                                        <a href="{CURSO_URL}" target="_blank"
                                           style="display:inline-block; padding:14px 22px; font-size:14px;
                                           font-weight:bold; color:#111111; text-decoration:none;">
                                            Ir al curso
                                        </a>
                                    </td>
                                </tr>
                            </table>
                            <!--/SOLO_VIRTUAL-->
```

**Después**

```html
<!--SI_ENLACE-->
                            <!-- Botón principal: enlace del recordatorio (solo si se configuró) -->
                            <table role="presentation" cellpadding="0" cellspacing="0" border="0"
                                   style="margin-top:22px;">
                                <tr>
                                    <td bgcolor="#FFC107" style="border-radius:6px;">
                                        <a href="{CURSO_URL}" target="_blank"
                                           style="display:inline-block; padding:14px 22px; font-size:14px;
                                           font-weight:bold; color:#111111; text-decoration:none;">
                                            Abrir enlace del recordatorio
                                        </a>
                                    </td>
                                </tr>
                            </table>
                            <!--/SI_ENLACE-->
```

#### 1.12.2 `DOCCB.Application/EmailsTemplate/TemplateCourseReminderUser.html`

**Cabecera:**

**Antes**

```html
      CURSO_URL       Enlace para tomar el curso. Si no hay, enviar el del portal.
      CTA_URL         Enlace al formulario: {portal}/mis-cursos?finalizar={assignmentUserId}.
      Bloques por modalidad (MailNotificationService los resuelve según el token MODALIDAD):
        Un comentario HTML de apertura SOLO_VIRTUAL y uno de cierre /SOLO_VIRTUAL encierran lo que
        solo se muestra en cursos virtuales. Igual con SOLO_PRESENCIAL para los presenciales.
        No escribir los marcadores completos aquí: el cierre de comentario terminaría esta cabecera.
```

**Después**

```html
      CURSO_URL       Enlace del recordatorio, el que se configuró en el curso (codificado para HTML). Vacío = el correo no lleva ese botón.
      CTA_URL         Enlace al formulario: {portal}/mis-cursos?finalizar={assignmentUserId}.
      Bloques por modalidad (MailNotificationService los resuelve según el token MODALIDAD):
        Un comentario HTML de apertura SOLO_VIRTUAL y uno de cierre /SOLO_VIRTUAL encierran lo que
        solo se muestra en cursos virtuales. Igual con SOLO_PRESENCIAL para los presenciales.
      Bloque del enlace: un comentario HTML de apertura SI_ENLACE y uno de cierre /SI_ENLACE encierran lo que
        solo se muestra cuando CURSO_URL trae un enlace (en cualquier modalidad).
        No escribir los marcadores completos aquí: el cierre de comentario terminaría esta cabecera.
```

**Botón.** Aquí el botón y su espacio separador van dentro de la misma fila de la tabla; el bloque `SI_ENLACE` encierra los dos, así que sin enlace el botón «Ya lo hice» queda solo y sin hueco:

**Antes**

```html
<!--SOLO_VIRTUAL-->
                                    <td bgcolor="#FFC107" style="border-radius:6px;">
                                        <a href="{CURSO_URL}" target="_blank"
                                           style="display:inline-block; padding:14px 22px; font-size:14px;
                                           font-weight:bold; color:#111111; text-decoration:none;">
                                            Ir al curso
                                        </a>
                                    </td>
                                    <td width="12" style="font-size:0; line-height:0;">&nbsp;</td>
                                    <!--/SOLO_VIRTUAL-->
```

**Después**

```html
<!--SI_ENLACE-->
                                    <td bgcolor="#FFC107" style="border-radius:6px;">
                                        <a href="{CURSO_URL}" target="_blank"
                                           style="display:inline-block; padding:14px 22px; font-size:14px;
                                           font-weight:bold; color:#111111; text-decoration:none;">
                                            Abrir enlace del recordatorio
                                        </a>
                                    </td>
                                    <td width="12" style="font-size:0; line-height:0;">&nbsp;</td>
                                    <!--/SI_ENLACE-->
```

### 1.13 `DOCCB.Application/Features/Courses/Application/Helpers/CourseValidationHelper.cs`

Al guardar el recordatorio: `www.sitio.com` se completa como `https://www.sitio.com`, y el enlace no puede pasar de 2048 caracteres (el largo de la columna; antes un enlace más largo fallaba en la base de datos). Lo demás se guarda como se escribió.

**1.** Debajo de `var url = ...`:

**Antes**

```csharp
            var url = dto.Url?.Trim() ?? string.Empty;

            if (name.Length == 0)
```

**Después**

```csharp
            var url = dto.Url?.Trim() ?? string.Empty;
            // "www.sitio.com" se guarda como "https://www.sitio.com"; lo demás, como lo escribió.
            // En el correo y en "Mis cursos" solo sale si es un enlace web válido.
            url = CourseLinkHelper.Normalize(url) ?? url;

            if (name.Length == 0)
```

**2.** Encima de `errors.AddRange(ValidateExternalId(...))`:

**Antes**

```csharp
            errors.AddRange(ValidateExternalId(dto.ExternalId, out var externalId));
```

**Después**

```csharp
            if (url.Length > CourseLinkHelper.MaxLength)
                errors.Add($"El enlace no puede tener más de {CourseLinkHelper.MaxLength} caracteres.");

            errors.AddRange(ValidateExternalId(dto.ExternalId, out var externalId));
```

### 1.14 Pruebas (opcional) `DOCCB.Infraestructure.Tests/Features/CourseAlerts/`

Tres archivos. Usan SQLite (archivo temporal) y fakes escritos a mano: **no envían correos ni llaman a nada externo**. Cubren, entre otras cosas, que el correo de asignación, el recordatorio y el envío manual llevan **el enlace del recordatorio y no el del portal**, que sin enlace (o con uno inválido) no sale el botón, que los caracteres especiales se codifican, que el botón sale también en presenciales y que «Mis cursos» entrega el enlace ya validado.

> `TestDOCCbDbContext` representa el contexto de pruebas que ya usan sus otras pruebas de `CourseAlerts`; `DOCCbDbContext`, el contexto real.


#### 1.14.1 `DOCCB.Infraestructure.Tests/Features/CourseAlerts/CourseLinkHelperTests.cs` (nuevo)

```csharp
using DOCCB.Application.Features.Courses.Application.Helpers;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts;

/// <summary>El enlace del recordatorio: solo vale un enlace web completo; lo demás es "sin enlace".</summary>
public class CourseLinkHelperTests
{
    [Theory]
    [InlineData("https://cursos.ejemplo.com/seguridad", "https://cursos.ejemplo.com/seguridad")]
    [InlineData("http://intranet.ejemplo.com/curso?id=4&lang=es", "http://intranet.ejemplo.com/curso?id=4&lang=es")]
    [InlineData("  https://cursos.ejemplo.com/a#modulo-2  ", "https://cursos.ejemplo.com/a#modulo-2")]
    [InlineData("HTTPS://CURSOS.EJEMPLO.COM/A", "HTTPS://CURSOS.EJEMPLO.COM/A")]
    [InlineData("https://localhost:4200/x", "https://localhost:4200/x")]
    public void Normalize_KeepsAValidLinkAsTyped(string raw, string expected) =>
        Assert.Equal(expected, CourseLinkHelper.Normalize(raw));

    [Theory]
    [InlineData("www.cursos.ejemplo.com/seguridad", "https://www.cursos.ejemplo.com/seguridad")]
    [InlineData("WWW.Ejemplo.com", "https://WWW.Ejemplo.com")]
    public void Normalize_AddsHttpsToWww(string raw, string expected) =>
        Assert.Equal(expected, CourseLinkHelper.Normalize(raw));

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public void Normalize_WithoutAnything_IsNull(string? raw) =>
        Assert.Null(CourseLinkHelper.Normalize(raw));

    [Theory]
    [InlineData("cursos.ejemplo.com/seguridad")]                // sin https://
    [InlineData("javascript:alert(1)")]
    [InlineData("JAVASCRIPT:alert(document.cookie)")]
    [InlineData("data:text/html;base64,PHNjcmlwdD4=")]
    [InlineData("mailto:ana@empresa.com")]
    [InlineData("file:///C:/cursos/a.pdf")]
    [InlineData("ftp://servidor.ejemplo.com/a")]
    [InlineData("//cursos.ejemplo.com/a")]
    [InlineData("/mis-cursos")]
    [InlineData("https://")]
    [InlineData("https://empresa.com@otro-sitio.com/a")]        // usuario@ engaña a quien lo lee
    [InlineData("https://usuario:clave@sitio.com/a")]
    [InlineData("https://sitio.com/a b")]                       // espacios
    [InlineData("https://sitio.com/\"onmouseover=\"x")]
    public void Normalize_RejectsWhatIsNotAWebLink(string raw) =>
        Assert.Null(CourseLinkHelper.Normalize(raw));

    [Fact]
    public void Normalize_RejectsALinkLongerThanTheColumn()
    {
        var tooLong = "https://sitio.com/" + new string('a', CourseLinkHelper.MaxLength);
        var justRight = "https://sitio.com/" + new string('a', CourseLinkHelper.MaxLength - "https://sitio.com/".Length);

        Assert.Null(CourseLinkHelper.Normalize(tooLong));
        Assert.Equal(justRight, CourseLinkHelper.Normalize(justRight));
    }
}
```

#### 1.14.2 `DOCCB.Infraestructure.Tests/Features/CourseAlerts/CourseEmailLinkTests.cs` (nuevo)

```csharp
using System.Reflection;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Abstractions;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.Common.Application.Services;
using DOCCB.Application.Features.CourseAlerts.Application.Composers;
using DOCCB.Application.Features.CourseAlerts.Application.Dtos;
using DOCCB.Application.Features.CourseAlerts.Application.Helpers;
using DOCCB.Application.Features.CourseAlerts.Application.Interfaces;
using DOCCB.Application.Features.Courses.Application.DTOs;
using DOCCB.Application.Features.Courses.Application.Interfaces;
using DOCCB.Application.Features.Courses.Application.Services;
using DOCCB.Application.Features.EmailAlertLog.Application.Constants;
using DOCCB.Application.Features.MailNotification.Application.Services;
using DOCCB.Application.Features.Users.Application.DTOs;
using DOCCB.Domain.Entities;
using DOCCB.Domain.Enum;
using DOCCB.Infraestructure.Persistence.Models;
using DOCCB.Infraestructure.Repositories;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts;

/// <summary>
/// El botón de los correos de recordatorios y el enlace de "Mis cursos" salen del enlace que se configuró
/// en el recordatorio, no del portal. Se prueba desde el dato guardado hasta el HTML del correo.
/// </summary>
public sealed class CourseEmailLinkTests : IAsyncLifetime
{
    private const string CourseUrl = "https://cursos.ejemplo.com/seguridad?id=1&lang=es";
    private const string Portal = "https://portal.empresa.com";

    private readonly string _temp = Path.Combine(Path.GetTempPath(), "course-link-" + Guid.NewGuid().ToString("N"));

    public Task InitializeAsync()
    {
        Directory.CreateDirectory(_temp);
        return Task.CompletedTask;
    }

    public Task DisposeAsync()
    {
        SqliteConnection.ClearAllPools();
        if (Directory.Exists(_temp))
        {
            Directory.Delete(_temp, recursive: true);
        }

        return Task.CompletedTask;
    }

    // ── Correo "Tienes un curso asignado" ────────────────────────────

    [Fact]
    public async Task Assigned_UsesTheLinkOfTheReminder_NotThePortal()
    {
        var tokens = await ComposeAssignedAsync(Row(url: CourseUrl));

        Assert.Equal("https://cursos.ejemplo.com/seguridad?id=1&amp;lang=es", tokens["CURSO_URL"]);
        Assert.DoesNotContain(Portal, tokens["CURSO_URL"]);
    }

    [Fact]
    public async Task Assigned_TheFormButtonStillGoesToThePortal()
    {
        var tokens = await ComposeAssignedAsync(Row(url: CourseUrl));

        Assert.Equal($"{Portal}/mis-cursos?finalizar=7", tokens["CTA_URL"]);
    }

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("cursos.ejemplo.com/seguridad")]          // sin https://
    [InlineData("javascript:alert(1)")]
    public async Task Assigned_WithoutAUsableLink_LeavesTheTokenEmpty(string? url)
    {
        var tokens = await ComposeAssignedAsync(Row(url: url));

        Assert.Equal(string.Empty, tokens["CURSO_URL"]);
    }

    [Fact]
    public async Task Assigned_CompletesWwwLinks()
    {
        var tokens = await ComposeAssignedAsync(Row(url: "www.cursos.ejemplo.com/a"));

        Assert.Equal("https://www.cursos.ejemplo.com/a", tokens["CURSO_URL"]);
    }

    [Fact]
    public async Task Assigned_IsTheSameInOnsiteCourses()
    {
        var tokens = await ComposeAssignedAsync(Row(url: CourseUrl, modality: CourseModality.Presencial));

        Assert.Equal("Presencial", tokens["MODALIDAD"]);
        Assert.StartsWith("https://cursos.ejemplo.com/", tokens["CURSO_URL"]);
    }

    // ── Correo de recordatorio ───────────────────────────────────────

    [Theory]
    [InlineData(EmailAlertTypes.CourseDueReminder)]
    [InlineData(EmailAlertTypes.CourseDueUrgent)]
    public async Task Reminder_UsesTheLinkOfTheReminder_NotThePortal(string alertType)
    {
        var tokens = await ComposeReminderAsync(Row(url: CourseUrl), alertType);

        Assert.Equal("https://cursos.ejemplo.com/seguridad?id=1&amp;lang=es", tokens["CURSO_URL"]);
        Assert.Equal($"{Portal}/mis-cursos?finalizar=7", tokens["CTA_URL"]);
    }

    [Fact]
    public async Task Reminder_WithoutLink_LeavesTheTokenEmpty()
    {
        var tokens = await ComposeReminderAsync(Row(url: null), EmailAlertTypes.CourseDueReminder);

        Assert.Equal(string.Empty, tokens["CURSO_URL"]);
    }

    [Fact]
    public async Task Reminder_SentByHand_UsesTheLinkOfTheReminder()
    {
        await using (var seed = await CreateContextAsync())
        {
            await SeedAsync(seed, CourseUrl);
        }

        var services = new ServiceCollection();
        services.AddSingleton(typeof(ILogger<>), typeof(NullLogger<>));
        services.AddScoped<DOCCbDbContext>(_ => NewContext());
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddSingleton<IUnitOfWorkFactory, UnitOfWorkFactory>();
        services.AddScoped<ITransactionExecutorHelper, TransactionExecutorHelper>();
        await using var provider = services.BuildServiceProvider();
        await using var scope = provider.CreateAsyncScope();

        var composer = new CourseReminderEmailComposer(
            new FakeAssignments(Row(url: null)), new FakeSettings(), new FakeCopies(),
            scope.ServiceProvider.GetRequiredService<ITransactionExecutorHelper>(), Configuration(),
            new FixedTime(new DateTimeOffset(2026, 12, 20, 15, 0, 0, TimeSpan.Zero)));

        // Envío manual: a un correo fijo, sin persona de la asignación (AssignmentUserId null).
        var result = await composer.ComposeAsync(
            new CourseEmailQueueItem { AlertType = EmailAlertTypes.CourseDueReminder, AssignmentId = 1, RecipientEmail = "jefe@empresa.com" },
            CancellationToken.None);
        var tokens = Assert.IsType<ComposedEmail>(result.Email).Tokens;

        Assert.Equal("https://cursos.ejemplo.com/seguridad?id=1&amp;lang=es", tokens["CURSO_URL"]);
        Assert.Equal($"{Portal}/mis-cursos", tokens["CTA_URL"]);
    }

    // ── El HTML que recibe la persona ────────────────────────────────

    [Theory]
    [InlineData("TemplateCourseAssignedUser.html", "Virtual")]
    [InlineData("TemplateCourseAssignedUser.html", "Presencial")]
    [InlineData("TemplateCourseReminderUser.html", "Virtual")]
    [InlineData("TemplateCourseReminderUser.html", "Presencial")]
    public async Task Email_ButtonPointsToTheLinkOfTheReminder(string template, string modality)
    {
        var composer = template.Contains("Assigned") ? await ComposeAssignedAsync(Row(url: CourseUrl, modality: ToModality(modality)))
                                                     : await ComposeReminderAsync(Row(url: CourseUrl, modality: ToModality(modality)), EmailAlertTypes.CourseDueReminder);

        var html = RenderEmail(template, composer);

        Assert.Contains("href=\"https://cursos.ejemplo.com/seguridad?id=1&amp;lang=es\"", html);
        Assert.Contains("Abrir enlace del recordatorio", html);
        Assert.DoesNotContain("Ir al curso", html);
        // El botón del formulario sigue apuntando al portal.
        Assert.Contains($"href=\"{Portal}/mis-cursos?finalizar=7\"", html);
        Assert.DoesNotContain($"href=\"{Portal}\"", html);
    }

    [Theory]
    [InlineData("TemplateCourseAssignedUser.html")]
    [InlineData("TemplateCourseReminderUser.html")]
    public async Task Email_WithoutLink_HasNoLinkButton_AndNoBrokenHref(string template)
    {
        var tokens = template.Contains("Assigned") ? await ComposeAssignedAsync(Row(url: null))
                                                   : await ComposeReminderAsync(Row(url: null), EmailAlertTypes.CourseDueReminder);

        var html = RenderEmail(template, tokens);

        Assert.DoesNotContain("Abrir enlace del recordatorio", html);
        Assert.DoesNotContain("href=\"\"", html);
        Assert.Contains($"href=\"{Portal}/mis-cursos?finalizar=7\"", html);
    }

    [Fact]
    public async Task Email_ALinkWithQuotesCannotBreakOutOfTheHref()
    {
        // Normalize ya lo rechaza; esto prueba además que el HTML queda codificado si algún día se relaja.
        var tokens = await ComposeAssignedAsync(Row(url: "https://sitio.com/a\" onclick=\"x"));

        Assert.Equal(string.Empty, tokens["CURSO_URL"]);
        Assert.DoesNotContain("onclick", RenderEmail("TemplateCourseAssignedUser.html", tokens));
    }

    // ── Del dato guardado a las filas ────────────────────────────────

    [Fact]
    public async Task MyAssignments_CarryTheLinkOfTheCourse()
    {
        await using var context = await CreateContextAsync();
        var userId = await SeedAsync(context, CourseUrl);
        var repository = new CourseCompletionRepository(context);

        var rows = await repository.GetMyAssignmentsAsync(userId, CancellationToken.None);

        Assert.Equal(CourseUrl, Assert.Single(rows).Url);
    }

    [Fact]
    public async Task AssignmentUser_CarriesTheLinkOfTheCourse()
    {
        await using var context = await CreateContextAsync();
        await SeedAsync(context, CourseUrl);
        var assignmentUserId = await context.CourseAssignmentUser.Select(u => u.Id).SingleAsync();

        var row = await new CourseCompletionRepository(context).GetAssignmentUserAsync(assignmentUserId, CancellationToken.None);

        Assert.Equal(CourseUrl, row!.Url);
    }

    [Fact]
    public async Task AlertProjection_CarriesTheLinkOfTheCourse()
    {
        await using var context = await CreateContextAsync();
        await SeedAsync(context, CourseUrl);

        var assignment = await context.CourseAssignment.Select(CourseAlertProjections.Assignment).SingleAsync();

        Assert.Equal(CourseUrl, assignment.Url);
    }

    [Fact]
    public async Task AlertProjection_WithoutLink_IsNull()
    {
        await using var context = await CreateContextAsync();
        await SeedAsync(context, url: null);

        var assignment = await context.CourseAssignment.Select(CourseAlertProjections.Assignment).SingleAsync();

        Assert.Null(assignment.Url);
    }

    // ── "Mis cursos" ─────────────────────────────────────────────────

    [Theory]
    [InlineData("https://cursos.ejemplo.com/seguridad", "https://cursos.ejemplo.com/seguridad")]
    [InlineData("www.cursos.ejemplo.com/a", "https://www.cursos.ejemplo.com/a")]
    [InlineData(null, null)]
    [InlineData("", null)]
    [InlineData("cursos.ejemplo.com/a", null)]
    [InlineData("javascript:alert(1)", null)]
    public async Task MyCourses_ReturnTheLinkReadyToOpen(string? stored, string? expected)
    {
        var service = new CourseCompletionService(
            new FakeAssignments(Row(url: stored)),
            new FakeLocalUsers(new LocalUserMatch { UserId = 1, Email = "ana@empresa.com", DisplayName = "Ana" }),
            new FakeManagement(),
            TimeProvider.System);

        var result = await service.GetMyCoursesAsync(new CurrentUserIdentity(null, ["ana@empresa.com"]), CancellationToken.None);

        Assert.Equal(expected, Assert.Single(result.Response.Response!).Url);
    }

    // ── Apoyo ────────────────────────────────────────────────────────

    private static IConfiguration Configuration() => new ConfigurationBuilder().AddInMemoryCollection(new Dictionary<string, string?>
    {
        ["Frontend:FrontendApp"] = Portal + "/",
    }).Build();

    private static AssignmentUserRow Row(string? url, CourseModality modality = CourseModality.Virtual) =>
        new(7, 1, 3, 9, "Seguridad de la información", modality, "Grupo A", new DateOnly(2026, 12, 31), "Ana Pérez",
            "ana@empresa.com", null, false, modality == CourseModality.Presencial ? "Sala 2" : null, url);

    private static async Task<IDictionary<string, string>> ComposeAssignedAsync(AssignmentUserRow row)
    {
        var composer = new CourseAssignedEmailComposer(new FakeAssignments(row), new FakeSettings(), new FakeCopies(), Configuration());
        var result = await composer.ComposeAsync(new CourseEmailQueueItem { AlertType = EmailAlertTypes.CourseAssigned, AssignmentUserId = 7 }, CancellationToken.None);

        return Assert.IsType<ComposedEmail>(result.Email).Tokens;
    }

    private static async Task<IDictionary<string, string>> ComposeReminderAsync(AssignmentUserRow row, string alertType)
    {
        var composer = new CourseReminderEmailComposer(
            new FakeAssignments(row), new FakeSettings(), new FakeCopies(), transactionHelper: null!, Configuration(), new FixedTime(new DateTimeOffset(2026, 12, 20, 15, 0, 0, TimeSpan.Zero)));
        var result = await composer.ComposeAsync(new CourseEmailQueueItem { AlertType = alertType, AssignmentUserId = 7 }, CancellationToken.None);

        return Assert.IsType<ComposedEmail>(result.Email).Tokens;
    }

    private static CourseModality ToModality(string value) => value == "Presencial" ? CourseModality.Presencial : CourseModality.Virtual;

    /// <summary>Lo mismo que hace MailNotificationService al armar el HTML (RenderHtmlTemplate), con la plantilla real.</summary>
    private static string RenderEmail(string template, IDictionary<string, string> tokens)
    {
        var method = typeof(MailNotificationService).GetMethod("RenderHtmlTemplate", BindingFlags.NonPublic | BindingFlags.Static)
            ?? throw new MissingMethodException(nameof(MailNotificationService), "RenderHtmlTemplate");

        return (string)method.Invoke(null, [TemplatePath(template), tokens])!;
    }

    private static string TemplatePath(string name)
    {
        for (var dir = new DirectoryInfo(AppContext.BaseDirectory); dir is not null; dir = dir.Parent)
        {
            var path = Path.Combine(dir.FullName, "DOCCB.Application", "EmailsTemplate", name);
            if (File.Exists(path))
            {
                return path;
            }
        }

        throw new FileNotFoundException($"No se encontró la plantilla {name} subiendo desde {AppContext.BaseDirectory}.");
    }

    private DOCCbDbContext NewContext() =>
        new TestDOCCbDbContext(
            new DbContextOptionsBuilder<DOCCbDbContext>().UseSqlite($"DataSource={Path.Combine(_temp, "test.db")};Pooling=False").Options,
            sqlite: true);

    private async Task<DOCCbDbContext> CreateContextAsync()
    {
        var context = NewContext();
        await context.Database.EnsureCreatedAsync();
        return context;
    }

    private static async Task<int> SeedAsync(DOCCbDbContext context, string? url)
    {
        var user = new User
        {
            UserCode = "1001", Email = "ana@personal.com", CorportativeEmail = "ana@empresa.com", DisplayName = "Ana Pérez",
            Name = "Ana", FamilyName = "Pérez", Phone = "3000000000", Address = "Calle 1", PlaceOfBirth = "Cali",
            DateOfBirth = new DateTime(1990, 1, 1), IsActive = true,
        };
        var group = new UserGroup { Name = "Grupo A", CreatedBy = "test", CreatedDate = DateTime.UtcNow };
        var course = new Course { Name = "Seguridad", Modality = CourseModality.Virtual, Url = url, CreatedBy = "test", CreatedDate = DateTime.UtcNow };
        context.AddRange(user, group, course);
        await context.SaveChangesAsync();

        var assignment = new CourseAssignment { CourseId = course.Id, UserGroupId = group.Id, DueDate = new DateOnly(2026, 12, 31), CreatedBy = "test", CreatedDate = DateTime.UtcNow };
        context.Add(assignment);
        await context.SaveChangesAsync();

        context.Add(new CourseAssignmentUser { AssignmentId = assignment.Id, CourseId = course.Id, UserId = user.Id, CreatedDate = DateTime.UtcNow });
        await context.SaveChangesAsync();
        return user.Id;
    }

    private sealed class FixedTime(DateTimeOffset now) : TimeProvider
    {
        public override DateTimeOffset GetUtcNow() => now;
    }

    private sealed class FakeAssignments(AssignmentUserRow row) : ICourseCompletionRepository
    {
        public Task<IReadOnlyList<AssignmentUserRow>> GetMyAssignmentsAsync(int userId, CancellationToken ct) =>
            Task.FromResult<IReadOnlyList<AssignmentUserRow>>([row]);

        public Task<AssignmentUserRow?> GetAssignmentUserAsync(int assignmentUserId, CancellationToken ct) =>
            Task.FromResult<AssignmentUserRow?>(row);

        public Task<bool> TryCompleteAsync(CourseAssignmentCompletion completion, CourseRating rating, CancellationToken ct) => throw new NotSupportedException();
        public Task<CourseProgressDto?> GetProgressAsync(int courseId, DateOnly today, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<RatingBucket>> GetRatingBucketsAsync(int courseId, CancellationToken ct) => throw new NotSupportedException();
        public Task<AssignedUsersPageDto> GetAssignmentUsersAsync(int courseId, int assignmentId, AssignedUsersQuery query, DateOnly today, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<string>> GetRequiredQuestionsAsync(int courseId, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<string>> GetRatingCommentsAsync(int courseId, int take, CancellationToken ct) => throw new NotSupportedException();
        public Task<(IReadOnlyList<AnonymousResponseRow> Items, int Total)> GetResponsesAsync(int courseId, int? assignmentId, bool withComments, int skip, int take, CancellationToken ct) => throw new NotSupportedException();
        public Task<IReadOnlyList<ResultsPersonRow>> GetResultsPeopleAsync(int courseId, DateOnly today, CancellationToken ct) => throw new NotSupportedException();
    }

    private sealed class FakeSettings : ICourseAlertSettingsService
    {
        public Task<CourseAlertSettingsSet> LoadAllAsync() =>
            Task.FromResult(new CourseAlertSettingsSet(CourseAlertSettingsRules.Defaults(), new Dictionary<int, CourseAlertSettings>()));

        public Task<ResponseDto<CourseAlertSettingsDto>> GetGeneralAsync() => throw new NotSupportedException();
        public Task<ResponseDto<CourseAlertSettingsDto>> SaveGeneralAsync(CourseAlertSettingsDto dto, string userEmail) => throw new NotSupportedException();
        public Task<ResponseDto<CourseAlertCourseSettingsDto>> GetForCourseAsync(int courseId) => throw new NotSupportedException();
        public Task<ResponseDto<CourseAlertCourseSettingsDto>> SaveForCourseAsync(int courseId, CourseAlertSettingsDto dto, string userEmail) => throw new NotSupportedException();
        public Task<ResponseDto<CourseAlertCourseSettingsDto>> ResetCourseAsync(int courseId) => throw new NotSupportedException();
    }

    private sealed class FakeCopies : ICourseAlertCopyResolver
    {
        public Task<IReadOnlyList<string>> ResolveAsync(CourseAlertSettingsRules.CourseAlertRecipients copy, string userEmail, CancellationToken ct) =>
            Task.FromResult<IReadOnlyList<string>>([]);
    }

    private sealed class FakeLocalUsers(params LocalUserMatch[] users) : IUserSearchRepository
    {
        public Task<List<UserSearchResultDto>> SearchAsync(string term, int top, CancellationToken ct) => Task.FromResult(new List<UserSearchResultDto>());

        public Task<IReadOnlyList<LocalUserMatch>> FindByEmailsAsync(IReadOnlyCollection<string> emails, CancellationToken ct) =>
            Task.FromResult<IReadOnlyList<LocalUserMatch>>(users.Where(u => emails.Contains(u.Email, StringComparer.OrdinalIgnoreCase)).ToList());

        public Task<IReadOnlyList<LocalUserMatch>> FindByIdsAsync(IReadOnlyCollection<int> userIds, CancellationToken ct) =>
            Task.FromResult<IReadOnlyList<LocalUserMatch>>(users.Where(u => userIds.Contains(u.UserId)).ToList());

        public Task<IReadOnlyList<LocalUserMatch>> SearchMatchesAsync(string term, int top, CancellationToken ct) =>
            Task.FromResult<IReadOnlyList<LocalUserMatch>>([]);
    }

    private sealed class FakeManagement : IManagementDirectory
    {
        public Task<string?> GetManagementAsync(CurrentUserIdentity user, CancellationToken ct) => Task.FromResult<string?>(null);
    }
}
```

#### 1.14.3 `DOCCB.Infraestructure.Tests/Features/CourseAlerts/CourseEmailModalityTemplateTests.cs` (reemplazar el archivo completo)

Ya existía (probaba que «Ir al curso» no saliera en presenciales). Se reemplaza completo por esta versión, que prueba el botón nuevo y los bloques `SI_ENLACE`:

```csharp
using DOCCB.Application.Features.MailNotification.Application.Helpers;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.CourseAlerts;

/// <summary>
/// Correos de cursos: el botón del enlace del recordatorio sale solo si se configuró un enlace (en virtuales
/// y presenciales) y en los presenciales la pregunta es "¿Ya asististe?".
/// Se prueba con las plantillas reales de DOCCB.Application\EmailsTemplate.
/// </summary>
public class CourseEmailModalityTemplateTests
{
    private const string OpenLink = "Abrir enlace del recordatorio";
    private const string OldButton = "Ir al curso";
    private const string AskVirtual = "¿Ya lo terminaste?";
    private const string AskOnsite = "¿Ya asististe?";

    private static readonly IDictionary<string, string> Virtual = new Dictionary<string, string> { ["MODALIDAD"] = "Virtual" };
    private static readonly IDictionary<string, string> Onsite = new Dictionary<string, string> { ["MODALIDAD"] = "Presencial" };

    // ── Bloques por modalidad ────────────────────────────────────────

    [Fact]
    public void Blocks_KeepOnlyTheOnesForTheModality()
    {
        const string html = "A<!--SOLO_VIRTUAL-->V<!--/SOLO_VIRTUAL-->B<!--SOLO_PRESENCIAL-->P<!--/SOLO_PRESENCIAL-->C";

        Assert.Equal("AVBC", EmailNotificationHelper.ApplyModalityBlocks(html, isPresencial: false));
        Assert.Equal("ABPC", EmailNotificationHelper.ApplyModalityBlocks(html, isPresencial: true));
    }

    [Fact]
    public void Blocks_CanSpanSeveralLines()
    {
        const string html = "<!--SOLO_VIRTUAL-->\n<a>Ir</a>\n<!--/SOLO_VIRTUAL-->fin";

        Assert.Equal("fin", EmailNotificationHelper.ApplyModalityBlocks(html, isPresencial: true));
        Assert.Contains("<a>Ir</a>", EmailNotificationHelper.ApplyModalityBlocks(html, isPresencial: false));
    }

    [Fact]
    public void TemplateWithoutMarkers_DoesNotChange()
    {
        const string html = "<p>Hola {NOMBRE}</p>";

        Assert.Equal(html, EmailNotificationHelper.ApplyModalityBlocks(html, isPresencial: true));
        Assert.Equal(html, EmailNotificationHelper.ApplyModalityBlocks(html, isPresencial: false));
        Assert.Equal(html, EmailNotificationHelper.ApplyLinkBlocks(html, hasLink: true));
        Assert.Equal(html, EmailNotificationHelper.ApplyLinkBlocks(html, hasLink: false));
    }

    [Theory]
    [InlineData("Presencial", true)]
    [InlineData("presencial", true)]
    [InlineData(" Presencial ", true)]
    [InlineData("Virtual", false)]
    [InlineData("", false)]
    public void IsPresencial_ReadsTheModalityToken(string modality, bool expected) =>
        Assert.Equal(expected, EmailNotificationHelper.IsPresencial(new Dictionary<string, string> { ["MODALIDAD"] = modality }));

    [Fact]
    public void IsPresencial_WithoutToken_IsFalse() =>
        Assert.False(EmailNotificationHelper.IsPresencial(new Dictionary<string, string>()));

    // ── Bloques del enlace ───────────────────────────────────────────

    [Fact]
    public void LinkBlocks_AreKeptOnlyWhenThereIsALink()
    {
        const string html = "A<!--SI_ENLACE-->\n<a href=\"{CURSO_URL}\">Ir</a>\n<!--/SI_ENLACE-->B";

        Assert.Equal("AB", EmailNotificationHelper.ApplyLinkBlocks(html, hasLink: false));
        Assert.Contains("<a href=\"{CURSO_URL}\">Ir</a>", EmailNotificationHelper.ApplyLinkBlocks(html, hasLink: true));
        Assert.DoesNotContain("SI_ENLACE", EmailNotificationHelper.ApplyLinkBlocks(html, hasLink: true));
    }

    [Theory]
    [InlineData("https://cursos.ejemplo.com/a", true)]
    [InlineData("", false)]
    [InlineData("   ", false)]
    public void HasLink_ReadsTheCourseUrlToken(string url, bool expected) =>
        Assert.Equal(expected, EmailNotificationHelper.HasLink(new Dictionary<string, string> { ["CURSO_URL"] = url }));

    [Fact]
    public void HasLink_WithoutToken_IsFalse() =>
        Assert.False(EmailNotificationHelper.HasLink(new Dictionary<string, string>()));

    // ── Plantilla "Tienes un curso asignado" ─────────────────────────

    [Fact]
    public void Assigned_Onsite_AsksIfAttended_AndKeepsTheFormLink()
    {
        var html = Render("TemplateCourseAssignedUser.html", Onsite, withLink: false);

        Assert.DoesNotContain(AskVirtual, html);
        Assert.Contains(AskOnsite, html);
        // El formulario de finalización sigue disponible.
        Assert.Contains("{CTA_URL}", html);
        Assert.Contains("Diligenciar el formulario de finalización", html);
    }

    [Fact]
    public void Assigned_Virtual_KeepsTheOriginalQuestion()
    {
        var html = Render("TemplateCourseAssignedUser.html", Virtual, withLink: false);

        Assert.Contains(AskVirtual, html);
        Assert.DoesNotContain(AskOnsite, html);
    }

    [Theory]
    [InlineData("Virtual")]
    [InlineData("Presencial")]
    public void Assigned_WithLink_ShowsTheButton_InAnyModality(string modality)
    {
        var html = Render("TemplateCourseAssignedUser.html", Modality(modality), withLink: true);

        Assert.Contains(OpenLink, html);
        Assert.Contains("href=\"{CURSO_URL}\"", html);
        Assert.DoesNotContain(OldButton, html);
    }

    [Theory]
    [InlineData("Virtual")]
    [InlineData("Presencial")]
    public void Assigned_WithoutLink_HasNoLinkButton(string modality)
    {
        var html = Render("TemplateCourseAssignedUser.html", Modality(modality), withLink: false);

        Assert.DoesNotContain(OpenLink, html);
        Assert.DoesNotContain("{CURSO_URL}", html);
        Assert.DoesNotContain(OldButton, html);
    }

    // ── Plantilla de recordatorio ────────────────────────────────────

    [Theory]
    [InlineData("Virtual")]
    [InlineData("Presencial")]
    public void Reminder_WithLink_ShowsBothButtons_InAnyModality(string modality)
    {
        var html = Render("TemplateCourseReminderUser.html", Modality(modality), withLink: true);

        Assert.Contains(OpenLink, html);
        Assert.Contains("href=\"{CURSO_URL}\"", html);
        Assert.Contains("Ya lo hice: diligenciar formulario", html);
        Assert.DoesNotContain(OldButton, html);
    }

    [Theory]
    [InlineData("Virtual")]
    [InlineData("Presencial")]
    public void Reminder_WithoutLink_KeepsOnlyTheFormButton(string modality)
    {
        var html = Render("TemplateCourseReminderUser.html", Modality(modality), withLink: false);

        Assert.DoesNotContain(OpenLink, html);
        Assert.DoesNotContain("{CURSO_URL}", html);
        Assert.Contains("Ya lo hice: diligenciar formulario", html);
        Assert.Contains("{CTA_URL}", html);
    }

    [Theory]
    [InlineData("TemplateCourseAssignedUser.html")]
    [InlineData("TemplateCourseReminderUser.html")]
    public void Templates_NeverLeaveMarkersInTheEmail(string template)
    {
        foreach (var tokens in new[] { Virtual, Onsite })
        {
            foreach (var withLink in new[] { true, false })
            {
                var html = Render(template, tokens, withLink);

                Assert.DoesNotContain("<!--SOLO_", html);
                Assert.DoesNotContain("<!--/SOLO_", html);
                Assert.DoesNotContain("<!--SI_ENLACE", html);
                Assert.DoesNotContain("<!--/SI_ENLACE", html);
            }
        }
    }

    [Theory]
    [InlineData("TemplateCourseAssignedUser.html")]
    [InlineData("TemplateCourseReminderUser.html")]
    public void Templates_HeaderCommentClosesBeforeHead(string template)
    {
        // Un "-->" dentro de la cabecera la cerraría antes de tiempo y mostraría texto suelto en el correo.
        var html = ReadTemplate(template);
        var start = html.IndexOf("<!--", StringComparison.Ordinal);
        var end = html.IndexOf("-->", start, StringComparison.Ordinal);

        Assert.True(end < html.IndexOf("<head>", StringComparison.Ordinal));
        Assert.DoesNotContain("<!--SOLO_", html[start..end]);
        Assert.DoesNotContain("<!--SI_ENLACE", html[start..end]);
    }

    // ── Apoyo ────────────────────────────────────────────────────────

    private static IDictionary<string, string> Modality(string modality) => modality == "Presencial" ? Onsite : Virtual;

    private static string Render(string template, IDictionary<string, string> tokens, bool withLink) =>
        EmailNotificationHelper.ApplyLinkBlocks(
            EmailNotificationHelper.ApplyModalityBlocks(ReadTemplate(template), EmailNotificationHelper.IsPresencial(tokens)),
            withLink);

    private static string ReadTemplate(string name)
    {
        for (var dir = new DirectoryInfo(AppContext.BaseDirectory); dir is not null; dir = dir.Parent)
        {
            var path = Path.Combine(dir.FullName, "DOCCB.Application", "EmailsTemplate", name);
            if (File.Exists(path))
            {
                return File.ReadAllText(path);
            }
        }

        throw new FileNotFoundException($"No se encontró la plantilla {name} subiendo desde {AppContext.BaseDirectory}.");
    }
}
```

### 1.15 Probar el API

1. `dotnet build` y `dotnet test` (con las pruebas opcionales).
2. Cree un recordatorio con enlace `https://example.org/curso`, asígnelo a un grupo con su usuario y espere el correo (o use «enviar ahora»): el botón amarillo dice **Abrir enlace del recordatorio** y abre `https://example.org/curso`; el botón «Ya lo hice» sigue llevando al formulario del portal.
3. `GET /api/my-courses` (la lista de «Mis cursos», con su usuario): cada elemento trae `url` (el enlace, o `null`).

---

## Parte 2. Angular

Nada que instalar.

| Archivo | Acción |
|---|---|
| `src/app/features/my-courses/infraestructure/my-course.dto.ts` | 2 cambios |
| `src/app/features/my-courses/domain/my-course.model.ts` | 2 cambios |
| `src/app/features/my-courses/infraestructure/my-course.mapper.ts` | 1 cambio |
| `src/app/features/my-courses/presentation/my-courses-page/my-courses.page.ts` | 2 cambios |
| `src/app/features/my-courses/presentation/my-courses-page/my-courses.page.html` | 1 cambio |
| `src/app/features/my-courses/presentation/my-courses-page/my-courses.page.scss` | 3 cambios |
| `src/app/features/courses/application/course-form.ts` | 3 cambios |
| `src/app/features/courses/presentation/course-editor/course-editor.component.html` | 1 cambio |
| 3 archivos `*.spec.ts` | Nuevos (opcional) |

### 2.1 `src/app/features/my-courses/infraestructure/my-course.dto.ts`

**1.** En `MyCourseDto`, al final:

**Antes**

```ts
  isOverdue: boolean;
}
```

**Después**

```ts
  isOverdue: boolean;
  /** Enlace que se configuró en el recordatorio, ya validado por el API. null = no tiene. */
  url: string | null;
}
```

**2.** El formulario de finalización no lleva enlace, así que se excluye:

**Antes**

```ts
export interface CompletionFormDto extends Omit<MyCourseDto, 'courseId'> {
```

**Después**

```ts
export interface CompletionFormDto extends Omit<MyCourseDto, 'courseId' | 'url'> {
```

### 2.2 `src/app/features/my-courses/domain/my-course.model.ts`

**1.** En `MyCourse`:

**Antes**

```ts
  readonly isOverdue: boolean;
}

export interface CompletionForm {
```

**Después**

```ts
  readonly isOverdue: boolean;
  /** Enlace que se configuró en el recordatorio (el mismo del botón del correo). null = no tiene. */
  readonly url: string | null;
}

export interface CompletionForm {
```

**2.** El texto del botón, en un solo lugar. Encima de `MODALITY_VIEW`:

**Antes**

```ts
/** Etiqueta e ícono por modalidad.
```

**Después**

```ts
/** Texto del botón que abre el enlace del recordatorio (el mismo del correo). */
export const REMINDER_LINK_LABEL = 'Abrir enlace del recordatorio';

/** Etiqueta e ícono por modalidad.
```

### 2.3 `src/app/features/my-courses/infraestructure/my-course.mapper.ts`

La función `toMyCourse` (limpia espacios y convierte vacío en `null`):

**Antes**

```ts
  return { ...dto, modality: toModality(dto.modality), status: toStatus(dto.status), dueDate: dto.dueDate.slice(0, 10) };
```

**Después**

```ts
  return {
    ...dto,
    modality: toModality(dto.modality),
    status: toStatus(dto.status),
    dueDate: dto.dueDate.slice(0, 10),
    url: dto.url?.trim() || null,
  };
```

### 2.4 `src/app/features/my-courses/presentation/my-courses-page/my-courses.page.ts`

**1.** El import:

**Antes**

```ts
import { COMPLETION_COPY, MODALITY_VIEW, MyCourse } from '../../domain/my-course.model';
```

**Después**

```ts
import { COMPLETION_COPY, MODALITY_VIEW, MyCourse, REMINDER_LINK_LABEL } from '../../domain/my-course.model';
```

**2.** Debajo de `copy`:

**Antes**

```ts
  readonly copy = COMPLETION_COPY;
```

**Después**

```ts
  readonly copy = COMPLETION_COPY;
  readonly linkLabel = REMINDER_LINK_LABEL;
```

### 2.5 `src/app/features/my-courses/presentation/my-courses-page/my-courses.page.html`

En la tarjeta **pendiente**, el botón de finalizar pasa a un contenedor y el enlace va a su lado. Solo se dibuja si el recordatorio tiene enlace; abre en otra pestaña y con `rel` seguro:

**Antes**

```html
                <button type="button" class="btn btn-yellow mc-card__cta" (click)="openCompletion(course.assignmentUserId)">
                  <i class="fa-solid fa-check me-1" aria-hidden="true"></i> {{ copy[course.modality].action }}
                </button>
```

**Después**

```html
                <div class="mc-card__actions">
                  <button type="button" class="btn btn-yellow mc-card__cta" (click)="openCompletion(course.assignmentUserId)">
                    <i class="fa-solid fa-check me-1" aria-hidden="true"></i> {{ copy[course.modality].action }}
                  </button>
                  @if (course.url) {
                    <!-- El enlace que se configuró en el recordatorio (el mismo botón del correo). -->
                    <a class="btn mc-card__link" [href]="course.url" target="_blank" rel="noopener noreferrer"
                       [attr.aria-label]="linkLabel + ': ' + course.courseName">
                      <i class="fa-solid fa-arrow-up-right-from-square me-1" aria-hidden="true"></i> {{ linkLabel }}
                    </a>
                  }
                </div>
```

### 2.6 `src/app/features/my-courses/presentation/my-courses-page/my-courses.page.scss`

El enlace es el botón **secundario** (blanco con borde): el amarillo queda para la acción principal. Mismo tamaño que el botón de finalizar. Dos cambios:

**1.** Reemplace la línea de `.mc-card__cta` (el margen superior pasa al contenedor):

**Antes**

```scss
.mc-card__cta { align-self: flex-start; margin-top: 0.5rem; }
```

**Después**

```scss
// Las acciones de una tarjeta pendiente: finalizar y, si el recordatorio tiene enlace, abrirlo.
.mc-card__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.mc-card__cta { align-self: flex-start; }

// Secundario: el amarillo queda para la acción principal (finalizar). Mismo tamaño que ese botón.
.mc-card__link {
  border: 1px solid var(--cu-border);
  border-radius: var(--border-radius);
  background: var(--cu-surface);
  color: var(--cu-text);
  padding: 6px 14px;
  font-size: 14px;
  font-weight: 600;

  &:hover,
  &:focus-visible {
    border-color: var(--cu-accent);
    background: color-mix(in srgb, var(--cu-accent) 12%, var(--cu-surface));
    color: var(--cu-text);
  }
}
```

**2.** En el bloque `@media` de pantallas pequeñas (celular), los dos botones se apilan a todo el ancho:

**Antes**

```scss
  .mc-card__cta {
    align-self: stretch;
    width: 100%;
    text-align: center;
  }
```

**Después**

```scss
  .mc-card__actions { flex-direction: column; }

  .mc-card__cta,
  .mc-card__link {
    align-self: stretch;
    width: 100%;
    text-align: center;
  }
```

### 2.7 `src/app/features/courses/application/course-form.ts`

El formulario del editor de recordatorios. Tres cambios: la constante del largo, un validador nuevo y su uso en el campo `url`.

**1.** Debajo de `EXTERNAL_ID_MAX`:

**Antes**

```ts
export const EXTERNAL_ID_MAX = 50;
```

**Después**

```ts
export const EXTERNAL_ID_MAX = 50;
/** Largo de la columna course.url del API. */
export const URL_MAX = 2048;
```

**2.** El validador, encima de `atLeastOneUserGroup`:

**Antes**

```ts
export const atLeastOneUserGroup: ValidatorFn =
```

**Después**

```ts
/**
 * Enlace opcional del recordatorio: vacío vale; si hay algo debe ser un enlace web completo (https://...)
 * o empezar con "www." (el API lo completa). Es lo mismo que exige el API para mostrar el botón en el correo.
 */
export const webLink: ValidatorFn = (control) => {
  const value = typeof control.value === 'string' ? control.value.trim() : '';
  if (!value) return null;
  if (/\s/.test(value)) return { webLink: true };

  try {
    const url = new URL(/^www\./i.test(value) ? `https://${value}` : value);
    const isWeb = url.protocol === 'http:' || url.protocol === 'https:';
    return isWeb && url.hostname && !url.username && !url.password ? null : { webLink: true };
  } catch {
    return { webLink: true };
  }
};

export const atLeastOneUserGroup: ValidatorFn =
```

**3.** En `createCourseForm`, el campo `url`:

**Antes**

```ts
      url: fb.control(''),
```

**Después**

```ts
      url: fb.control('', [webLink, Validators.maxLength(URL_MAX)]),
```

### 2.8 `src/app/features/courses/presentation/course-editor/course-editor.component.html`

El campo del enlace: sugerencia `https://`, una ayuda que explica para qué sirve y, si lo escrito no es un enlace web, el aviso en rojo (la plantilla ya muestra `is-invalid` con `hasError`):

**Antes**

```html
        <input #urlInput id="course-url" type="text" class="form-control" formControlName="url" autocomplete="off"
          [class.is-invalid]="hasError(form.controls.url)" />
```

**Después**

```html
        <input #urlInput id="course-url" type="text" class="form-control" formControlName="url" autocomplete="off"
          placeholder="https://" [class.is-invalid]="hasError(form.controls.url)" aria-describedby="course-url-help" />
        @if (hasError(form.controls.url)) {
          <div id="course-url-help" class="invalid-feedback d-block">
            Escribe el enlace completo, por ejemplo https://sitio.com/curso (sin espacios).
          </div>
        } @else {
          <div id="course-url-help" class="form-text">
            Es el botón «Abrir enlace del recordatorio» del correo y de Mis cursos. Si lo dejas vacío, no se muestra.
          </div>
        }
```

### 2.9 Pruebas (opcional)

Tres archivos nuevos. Cubren: el validador `webLink` (acepta vacío, `https://`, `http://` y `www.`; rechaza texto suelto, espacios, `javascript:`, `ftp:` y `usuario:clave@`), el mapper (el enlace llega limpio o `null`) y la página «Mis cursos» (el enlace sale solo en tarjetas pendientes con enlace, con su `href`, `target` y `rel`). La página se prueba con el menú y el encabezado reemplazados por sustitutos simples.

#### 2.9.1 `src/app/features/courses/application/course-form.spec.ts`

```ts
import { FormControl } from '@angular/forms';
import { URL_MAX, webLink } from './course-form';

/** El enlace del recordatorio es opcional; si se escribe, debe ser un enlace web completo. */
describe('course-form · webLink', () => {
  const check = (value: string) => webLink(new FormControl(value));

  it('acepta vacío (es opcional)', () => {
    expect(check('')).toBeNull();
    expect(check('   ')).toBeNull();
  });

  it('acepta enlaces http y https', () => {
    expect(check('https://cursos.ejemplo.com/seguridad')).toBeNull();
    expect(check('http://intranet.ejemplo.com/curso?id=4&lang=es')).toBeNull();
    expect(check('  https://cursos.ejemplo.com/a#modulo-2  ')).toBeNull();
  });

  it('acepta "www." (el API lo completa con https://)', () => {
    expect(check('www.cursos.ejemplo.com/seguridad')).toBeNull();
  });

  it('rechaza lo que no es un enlace web', () => {
    for (const value of [
      'cursos.ejemplo.com/seguridad',
      'javascript:alert(1)',
      'mailto:ana@empresa.com',
      'ftp://servidor.ejemplo.com/a',
      '//cursos.ejemplo.com/a',
      '/mis-cursos',
      'https://',
      'https://empresa.com@otro-sitio.com/a',
      'https://sitio.com/a b',
    ]) {
      expect(check(value)).withContext(value).toEqual({ webLink: true });
    }
  });

  it('el largo máximo es el de la columna del API', () => {
    expect(URL_MAX).toBe(2048);
  });
});
```

#### 2.9.2 `src/app/features/my-courses/infraestructure/my-course.mapper.spec.ts`

```ts
import { MyCourseDto } from './my-course.dto';
import { toMyCourse } from './my-course.mapper';

const dto = (url: string | null): MyCourseDto => ({
  assignmentUserId: 7, courseId: 9, courseName: 'Seguridad', modality: 'VIRTUAL', groupName: 'Grupo A',
  dueDate: '2026-12-31T00:00:00', status: 'PENDING', completedDate: null, isOverdue: false, url,
});

describe('toMyCourse · enlace del recordatorio', () => {
  it('conserva el enlace que manda el API', () => {
    expect(toMyCourse(dto('https://cursos.ejemplo.com/a')).url).toBe('https://cursos.ejemplo.com/a');
  });

  it('sin enlace queda en null (también vacío o con espacios)', () => {
    expect(toMyCourse(dto(null)).url).toBeNull();
    expect(toMyCourse(dto('')).url).toBeNull();
    expect(toMyCourse(dto('   ')).url).toBeNull();
  });

  it('un API anterior que no manda el campo no rompe la pantalla', () => {
    const old = { ...dto(null) } as Partial<MyCourseDto>;
    delete old.url;
    expect(toMyCourse(old as MyCourseDto).url).toBeNull();
  });
});
```

#### 2.9.3 `src/app/features/my-courses/presentation/my-courses-page/my-courses.page.spec.ts`

```ts
import { Component, input, signal } from '@angular/core';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { of } from 'rxjs';
import { LayoutComponent } from '@core/layout/layout.component';
import { GlobalPermissionsService } from '@core/services/global-permissions.service';
import { UserInfoService } from '@core/services/user-info-msal.service';
import { HeaderComponent } from '@shared/components/header/header.component';
import { GlobalNotificationService } from '@shared/services/global-notification-alerts.service';
import { MyCourse } from '../../domain/my-course.model';
import { MyCoursesService } from '../../infraestructure/my-courses.service';
import { CompletionFormModalComponent } from '../completion-form-modal/completion-form-modal.component';
import { MyCoursesPage } from './my-courses.page';

// Sustitutos mínimos: aquí solo importan las tarjetas, no el menú lateral ni el encabezado.
@Component({ selector: 'app-layout', template: '<ng-content />' })
class StubLayout {
  readonly permissions = input<unknown>();
}

@Component({ selector: 'app-header', template: '' })
class StubHeader {
  readonly userName = input<string>();
  readonly userRole = input<string>();
  readonly userEmail = input<string>();
  readonly notificationCount = input<number>();
}

@Component({ selector: 'app-completion-form-modal', template: '' })
class StubModal {
  readonly assignmentUserId = input<number | null>();
}

const course = (id: number, url: string | null, over: Partial<MyCourse> = {}): MyCourse => ({
  assignmentUserId: id, courseId: id, courseName: `Curso ${id}`, modality: 'VIRTUAL', groupName: 'Grupo A',
  dueDate: '2099-12-31', status: 'PENDING', completedDate: null, isOverdue: false, url, ...over,
});

describe('MyCoursesPage · enlace del recordatorio', () => {
  let fixture: ComponentFixture<MyCoursesPage>;

  async function render(items: MyCourse[]) {
    await TestBed.configureTestingModule({
      imports: [MyCoursesPage],
      providers: [
        provideRouter([]),
        { provide: MyCoursesService, useValue: { list: () => of(items) } },
        { provide: UserInfoService, useValue: { loadUserInfo: () => Promise.resolve(null) } },
        { provide: GlobalPermissionsService, useValue: { loadPermissions: () => Promise.resolve({ hasError: true, response: [] }) } },
        { provide: GlobalNotificationService, useValue: { refreshNotifications: () => undefined, notificationCount: signal(0) } },
      ],
    })
      .overrideComponent(MyCoursesPage, {
        remove: { imports: [LayoutComponent, HeaderComponent, CompletionFormModalComponent] },
        add: { imports: [StubLayout, StubHeader, StubModal] },
      })
      .compileComponents();

    fixture = TestBed.createComponent(MyCoursesPage);
    fixture.detectChanges();
    await fixture.whenStable();
    fixture.detectChanges();
  }

  const cards = () => Array.from<HTMLElement>(fixture.nativeElement.querySelectorAll('.mc-card'));
  const link = (card: HTMLElement) => card.querySelector<HTMLAnchorElement>('a.mc-card__link');

  it('muestra el enlace junto al botón de finalización cuando el recordatorio lo tiene', async () => {
    await render([course(1, 'https://cursos.ejemplo.com/seguridad')]);

    const [card] = cards();
    const anchor = link(card)!;
    expect(anchor).withContext('enlace').toBeTruthy();
    expect(anchor.getAttribute('href')).toBe('https://cursos.ejemplo.com/seguridad');
    expect(anchor.textContent).toContain('Abrir enlace del recordatorio');
    expect(card.querySelector('button.mc-card__cta')).withContext('botón de finalización').toBeTruthy();
    // los dos van juntos en la misma fila de acciones
    expect(anchor.closest('.mc-card__actions')).toBe(card.querySelector('button.mc-card__cta')!.closest('.mc-card__actions'));
  });

  it('abre en otra pestaña y sin darle acceso a la ventana de origen', async () => {
    await render([course(1, 'https://cursos.ejemplo.com/seguridad')]);

    const anchor = link(cards()[0])!;
    expect(anchor.getAttribute('target')).toBe('_blank');
    expect(anchor.getAttribute('rel')).toContain('noopener');
    expect(anchor.getAttribute('rel')).toContain('noreferrer');
  });

  it('sin enlace no muestra nada extra (queda solo el botón de finalización)', async () => {
    await render([course(1, null)]);

    expect(link(cards()[0])).toBeNull();
    expect(cards()[0].querySelector('button.mc-card__cta')).toBeTruthy();
  });

  it('cada tarjeta usa el enlace de su propio recordatorio', async () => {
    await render([course(1, 'https://uno.ejemplo.com/a'), course(2, null), course(3, 'https://tres.ejemplo.com/c')]);

    expect(cards().map((card) => link(card)?.getAttribute('href') ?? null)).toEqual([
      'https://uno.ejemplo.com/a', null, 'https://tres.ejemplo.com/c',
    ]);
  });

  it('los cursos ya finalizados no llevan botones', async () => {
    await render([course(1, 'https://cursos.ejemplo.com/a', { status: 'COMPLETED', completedDate: '2026-12-01T10:00:00' })]);
    fixture.componentInstance['facade'].selectTab('COMPLETED');
    fixture.detectChanges();

    expect(cards().length).toBe(1);
    expect(link(cards()[0])).toBeNull();
  });
});
```

### 2.10 Probar Angular

1. `ng build` sin errores. Pruebas opcionales: `ng test --include 'src/app/features/courses/application/course-form.spec.ts' --include 'src/app/features/my-courses/**/*.spec.ts'` (13 casos). Si `ng test` del proyecto completo no compila por specs viejos ajenos, use un `tsconfig.spec` temporal que incluya solo esos archivos.
2. **Editor** (Módulo de Recordatorio → **Nuevo recordatorio**): en «Enlace del recordatorio (Opcional)» escriba `sitio.com` → sale el aviso en rojo; `https://sitio.com/curso` o `www.sitio.com` → sin aviso; vacío → sin aviso.
3. **Mis cursos** con una persona asignada a dos recordatorios, uno con enlace y otro sin él: la tarjeta con enlace muestra el botón blanco **Abrir enlace del recordatorio** junto al amarillo de finalizar (debajo, si la tarjeta es angosta); la otra solo el amarillo. Las tarjetas de la pestaña **Finalizados** no llevan enlace. En celular los dos botones se apilan a todo el ancho.

---

## Probar de punta a punta

| # | Haga esto | Debe pasar |
|---|---|---|
| 1 | Cree un recordatorio con enlace `https://example.org/curso` y asígnelo a un grupo donde esté usted | Llega el correo de asignación con el botón **Abrir enlace del recordatorio** → abre `https://example.org/curso`. El botón «Ya lo hice» abre el formulario del portal |
| 2 | Lo mismo con un recordatorio **sin** enlace | El correo no trae el botón del enlace; queda solo «Ya lo hice», sin hueco raro |
| 3 | Escriba `www.example.org` y guarde | Se guarda como `https://www.example.org` (reabra el recordatorio para verlo) |
| 4 | Intente guardar `example.org` (sin `https://`) | El editor lo marca en rojo y no deja guardar |
| 5 | Recordatorio **presencial** con enlace | El correo también trae el botón (antes los presenciales nunca lo tenían) |
| 6 | Envío manual del recordatorio («enviar ahora») | El correo lleva el mismo enlace |
| 7 | Entre a **Mis cursos** | La tarjeta pendiente con enlace muestra el botón junto al de finalizar y abre el enlace en otra pestaña |

---

## Notas y límites

- **Correos ya enviados** conservan el enlace al portal. Solo cambian los que se envíen después de publicar.
- **Enlaces viejos sin `https://`** (por ejemplo `sitio.com/curso`) no se muestran en el correo ni en «Mis cursos» hasta que se corrijan en el editor. Para verlos: `SELECT id, name, url FROM dbo.course WHERE url IS NOT NULL AND url <> '' AND url NOT LIKE 'http%' AND url NOT LIKE 'www.%'`.
- **Ícono de enlace en la lista de recordatorios** (Módulo de Recordatorio, la tarjeta de cada recordatorio): usa el valor guardado tal cual. Un enlace viejo sin `https://` allí se abriría como una ruta relativa. No lo cambié porque no era parte de lo pedido.
- **Tarjetas finalizadas** en «Mis cursos» no muestran el enlace (tampoco tienen botones).
- **Qué no se probó:** el envío real de correos (SMTP / Graph) ni cómo lo dibuja Outlook: las pruebas generan el HTML del correo y revisan el botón y su enlace, pero no se envió ninguno. Revise el primer correo real en su bandeja y en el celular.
- **Otras plantillas de correo** no cambian.
- **Llave `Frontend:FrontendApp`:** se sigue usando para el botón «Ya lo hice»; no la modifique.

## Cambiar el texto del botón

El texto está en estos lugares; cámbielos juntos:

1. `TemplateCourseAssignedUser.html` y `TemplateCourseReminderUser.html` (el texto del `<a>` dentro del bloque `SI_ENLACE`).
2. `REMINDER_LINK_LABEL` en `my-course.model.ts` (el botón de «Mis cursos»).
3. El texto de ayuda del editor (`course-editor.component.html`), que menciona el nombre del botón.
4. Las pruebas, que buscan el texto (`CourseEmailModalityTemplateTests.cs`, `CourseEmailLinkTests.cs` y `my-courses.page.spec.ts`).

## Solo en virtuales (opcional)

Si prefiere que el botón siga saliendo únicamente en cursos virtuales, encierre el bloque `SI_ENLACE` de cada plantilla con los marcadores `SOLO_VIRTUAL` (abra uno antes de `SI_ENLACE` y ciérrelo después de `/SI_ENLACE`; los bloques por modalidad se resuelven primero y quedan anidados sin problema). **No probé este cambio**, y la prueba «el botón sale también en presenciales» de `CourseEmailModalityTemplateTests.cs` tendría que invertirse.

## Volver atrás (opcional)

No hay base de datos que revertir. En el API, devuelva `["CURSO_URL"] = portalUrl,` en los tres lugares de los compositores y los marcadores `SOLO_VIRTUAL` y el texto «Ir al curso» en las plantillas; el resto (campo `Url` en los registros, `CourseLinkHelper`, `ApplyLinkBlocks`) puede quedarse sin efecto. En Angular, retire el `@if (course.url)` del HTML de «Mis cursos»; el validador del editor puede quedarse.
