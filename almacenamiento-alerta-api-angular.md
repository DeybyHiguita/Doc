# Guía: alerta por correo del almacenamiento (SQL + API + Angular)

Se agrega a la pantalla **Almacenamiento** (`/almacenamiento`) un botón **Configurar alerta**. Abre una ventana (modal) donde el administrador define **a partir de qué porcentaje de uso** se avisa y **a qué correos**. Todo se guarda en la base y se cambia desde la pantalla, sin tocar `appsettings` ni publicar de nuevo.

> **Prefijo DOCCB:** representa el prefijo real de los proyectos y namespaces; `DOCCbDbContext` es su DbContext (y `TestDOCCbDbContext` el de las pruebas). Reemplácelos al pegar el código.

> **Requisito:** el monitor de almacenamiento ya aplicado (guía `almacenamiento-dashboard-api-angular.md`). Esta guía solo le agrega la alerta.

## Respuesta corta a su pregunta

**Sí: basta con un solo valor, «mayor que».** Se define un porcentaje (por ejemplo 85) y se avisa cuando el uso del disco es **mayor** a ese porcentaje. No hace falta un segundo valor (ni «advertencia» y «crítico» por separado). Lo que sí hace la alerta, para no llenar los correos:

- Avisa **una sola vez** al pasar el porcentaje. Mientras el uso siga por encima no vuelve a escribir.
- Cuando el uso baja otra vez al porcentaje o menos, se **rearma**: la próxima vez que lo pase, avisa de nuevo.
- Los **correos son varios** (hasta 20) y se cambian cuando quiera: cada persona recibe su propio correo.

## Qué hace

| Pregunta | Dónde se responde |
|---|---|
| ¿A partir de qué porcentaje se avisa? | Modal **Alerta de almacenamiento**: campo numérico y control deslizante (1 a 99). Se avisa cuando el uso es **mayor** a ese valor |
| ¿A quién se avisa? | El mismo modal: escriba o pegue uno o varios correos (Enter, coma, punto y coma o espacio). Pegar una columna de Excel o los destinatarios de Outlook agrega todos |
| ¿Cómo queda el uso frente al porcentaje? | En el modal, una barra con el uso actual y una marca en el porcentaje, más «Con 85 % ya estaría en alerta» o «Por debajo de 85 %» mientras escribe |
| ¿Cuál es el porcentaje configurado? | En la pantalla: el botón dice **Alerta al 85 %** y la barra de **Espacio disponible** muestra una marca en ese punto |
| ¿Funciona el correo? | **Enviar correo de prueba**: llega a los correos guardados, marcado como prueba, y no cambia el estado de la alerta |
| ¿Qué se envió y a quién? | **Registro de correos** (ya existe): cada aviso queda con el tipo «Alerta de almacenamiento» |
| ¿Se puede apagar? | Sí: el interruptor **Enviar la alerta por correo**. Apagada no sale nada |

La alerta nace **apagada** y sin correos: hasta que el administrador la active no sale ningún correo.

Quién la usa: los roles con el permiso `almacenamiento` (el mismo de la pantalla). El API responde 403 a los demás.

## Cómo funciona

### Con qué número se compara

Con **el mismo que muestra la pantalla** en «Espacio disponible»: el porcentaje usado del disco (o del cupo `StorageMonitor:QuotaGb` si lo configuró). Siempre sale del **último análisis completado**, no se mide el disco en cada comparación.

### Cuándo se compara

1. **Después de cada análisis** (el de la noche y el botón **Analizar ahora**), cuando el análisis ya se guardó.
2. **Al guardar la alerta**, contra el último análisis (no lanza uno nuevo). Si lo que guardó ya está por encima del porcentaje, el aviso sale en ese momento: el modal lo anuncia antes de guardar («al guardar, el aviso sale ahora»).

### Reglas

| Situación | Qué pasa |
|---|---|
| Uso **mayor** al porcentaje y todavía no se avisó | Se envía un correo a cada destinatario y queda «ya avisó» |
| Uso **igual** al porcentaje | No avisa (es «mayor que», no «mayor o igual») |
| Ya avisó y el uso sigue arriba | No repite |
| Ya avisó y el uso bajó al porcentaje o menos | Se rearma (en silencio). La próxima vez que lo pase, avisa |
| Se **enciende** la alerta o se **cambia el porcentaje** | Se evalúa desde cero: si el uso ya está por encima, avisa ahora |
| Solo se cambian los **correos** | No reenvía nada (no hay un aviso nuevo que dar) |
| El envío falla para **todos** | No queda como «ya avisó»: se reintenta con el siguiente análisis. Cada fallo queda en el Registro de correos |
| El envío llega a **algunos** | Queda como «ya avisó» (no se vuelve a escribir a quienes sí llegó) y el modal lo informa: «a 1 correo no se pudo enviar» |
| No hay análisis, o no se pudo leer la capacidad | No hay nada que comparar: no avisa |
| Alerta apagada o sin correos | No avisa |

Un error en la alerta **nunca** estropea el análisis: ya terminó y está guardado cuando se compara.

### El correo

Un correo **por persona** (no se ven entre sí). Usa el mismo remitente y el mismo mecanismo que los demás avisos del portal: asunto con el porcentaje, una barra con el uso, cuánto queda libre, la proyección («alcanza para N meses») y el botón **Ver almacenamiento**. Cada envío queda en **Registro de correos**.

## Lo que hay que saber (límites)

- **Un solo porcentaje.** Si más adelante quiere un segundo nivel (por ejemplo, «crítico» al 95 %), se agrega una segunda fila con la misma lógica; hoy no hace falta.
- **No repite recordatorios.** Mientras el uso siga arriba, el aviso ya se mandó. Si quiere que vuelva a avisar cada cierto tiempo, es un cambio aparte («repetir cada N días»).
- **La plantilla del correo es un archivo** (`TemplateStorageAlert.html`) que debe estar en la carpeta que indica `AzureAd:TemplatesDir`, junto a las demás plantillas, **en cada ambiente**. Sin ella el envío falla y queda «Fallido» en el Registro de correos con el motivo.
- **El envío real por Microsoft Graph depende de la configuración de su ambiente** (la misma que usan los avisos de cursos): remitente `AzureAd:SenderEmail` y enlace del portal `Frontend:FrontendApp`. Pruebe con **Enviar correo de prueba** antes de confiar en la alerta.
- **Una sola configuración para todo el sistema** (una fila). El estado «ya avisó» está en la base, así que todas las instancias del API lo comparten. El candado que evita avisos dobles es **por instancia**: tras el análisis evalúa la instancia que lo ejecutó (el análisis tiene su propio candado en la base). Un guardado de la alerta hecho justo en ese instante en *otra* instancia podría, en teoría, repetir un aviso; es muy improbable.
- **El porcentaje es un número entero de 1 a 99.**

## Orden de despliegue

1. **SQL** (parte 1): crea `storage_alert_setting` con la fila única apagada.
2. **API** (parte 2).
3. **Copiar la plantilla** `TemplateStorageAlert.html` a la carpeta `AzureAd:TemplatesDir` de cada ambiente.
4. **Angular** (parte 3). No hay que instalar nada.
5. **Configurar:** entre a **Almacenamiento → Configurar alerta**, escriba los correos, elija el porcentaje, pulse **Enviar correo de prueba** (con la configuración ya guardada) y active la alerta.

> Si publica Angular antes que el API, el botón **Configurar alerta** abre el modal con el error de carga y el botón **Reintentar**; el resto de la pantalla sigue funcionando.

Antes de empezar haga un commit en ambos proyectos.

---

## Parte 1. Base de datos

### 1.1 `DOCCB.Infraestructure/Persistence/Scripts SQL/Updates/AlmacenamientoAlerta.sql` (nuevo)

Se puede ejecutar varias veces sin duplicar nada. Va **después** de `AlmacenamientoDashboard.sql`. Deja una sola fila (la tabla no admite otra), apagada, con 85 % y sin correos.

```sql
/* =====================================================================
   Almacenamiento: alerta por correo cuando el uso pasa de un porcentaje
   Base de datos: DB · Esquema: dbo · Motor: SQL Server.
   Idempotente: se puede ejecutar varias veces sin duplicar nada.

   Crea dbo.storage_alert_setting con UNA sola fila (id 1): el porcentaje
   a partir del cual se avisa, los correos que reciben el aviso y el estado
   de la última alerta. La fila nace APAGADA: no sale ningún correo hasta
   que el administrador la active desde la pantalla Almacenamiento.

   Va después de AlmacenamientoDashboard.sql (la alerta se evalúa con sus
   análisis). No cambia ninguna tabla existente.
   ===================================================================== */
SET NOCOUNT ON;
SET XACT_ABORT ON;
GO

IF OBJECT_ID(N'dbo.storage_alert_setting', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.storage_alert_setting (
        id_storage_alert_setting INT           NOT NULL CONSTRAINT pk_storage_alert_setting PRIMARY KEY,
        enabled                  BIT           NOT NULL CONSTRAINT df_storage_alert_enabled DEFAULT (0),
        threshold_percent        INT           NOT NULL CONSTRAINT df_storage_alert_threshold DEFAULT (85),
        emails                   NVARCHAR(MAX) NOT NULL CONSTRAINT df_storage_alert_emails DEFAULT (N'[]'),
        alert_active             BIT           NOT NULL CONSTRAINT df_storage_alert_active DEFAULT (0),
        last_alert_at            DATETIME2(0)  NULL,
        last_alert_percent       DECIMAL(5, 1) NULL,
        updated_at               DATETIME2(0)  NULL,
        updated_by               NVARCHAR(150) NULL,
        CONSTRAINT ck_storage_alert_single    CHECK (id_storage_alert_setting = 1),
        CONSTRAINT ck_storage_alert_threshold CHECK (threshold_percent BETWEEN 1 AND 99),
        CONSTRAINT ck_storage_alert_emails    CHECK (ISJSON(emails) = 1)
    );
END;
GO

/* La fila única, apagada y sin correos. */
IF NOT EXISTS (SELECT 1 FROM dbo.storage_alert_setting WHERE id_storage_alert_setting = 1)
BEGIN
    INSERT INTO dbo.storage_alert_setting (id_storage_alert_setting) VALUES (1);
END;
GO
```

Ejecútelo en la base y compruebe:

```sql
SELECT * FROM dbo.storage_alert_setting;
```

Debe verse **una fila**: `id_storage_alert_setting = 1`, `enabled = 0`, `threshold_percent = 85`, `emails = []`, `alert_active = 0`.

Las restricciones (`CHECK`) impiden guardar otra fila, un porcentaje fuera de 1 a 99 o un `emails` que no sea JSON. Los correos se guardan como un arreglo JSON, igual que los correos de `course_alert_setting`.

---

## Parte 2. API

| Archivo | Acción |
|---|---|
| `DOCCB.Domain/Entities/StorageAlertSetting.cs` | Nuevo |
| `DOCCB.Infraestructure/Configurations/StorageAlertSettingConfiguration.cs` | Nuevo |
| `DOCCB.Infraestructure/Persistence/Models/DOCCbDbContext.cs` | Agregar 1 línea |
| `DOCCB.Infraestructure/Auditing/AuditCatalog.cs` | Agregar 1 línea |
| `DOCCB.Application/Features/StorageMonitor/Application/` (6 archivos) | Nuevo |
| `DOCCB.Application/Features/StorageMonitor/Application/Services/StorageScanRunner.cs` | Editar (evalúa la alerta al terminar el análisis) |
| `DOCCB.Application/Features/EmailAlertLog/Application/Constants/EmailAlertTypes.cs` | Agregar 2 tipos |
| `DOCCB.Application/ApplicationServiceRegistration.cs` | Agregar 1 línea |
| `DOCCB.Application/EmailsTemplate/TemplateStorageAlert.html` | Nuevo (y copiarlo a `AzureAd:TemplatesDir`) |
| `WebApp/Controllers/StorageAlertController.cs` | Nuevo |
| `DOCCB.Infraestructure.Tests/Features/StorageMonitor/` (3 archivos) | Nuevo (opcional) |

No hay migración de EF: la tabla la crea el script de la parte 1. No hay `Program.cs` que tocar: la alerta no tiene proceso propio, se evalúa al terminar cada análisis.

### 2.1 `DOCCB.Domain/Entities/StorageAlertSetting.cs` (nuevo)

Una sola fila (`Id = 1`). `AlertActive` es la memoria de «ya avisé y sigue arriba».

```csharp
namespace DOCCB.Domain.Entities
{
    /// <summary>
    /// Alerta de almacenamiento: a qué porcentaje de uso se avisa y a qué correos.
    /// Siempre hay una sola fila (Id = 1): es la configuración de toda la aplicación.
    /// </summary>
    public class StorageAlertSetting
    {
        public const int SingleId = 1;

        public int Id { get; set; } = SingleId;

        /// <summary>false = no se envía nada (aunque haya correos guardados).</summary>
        public bool Enabled { get; set; }

        /// <summary>Se avisa cuando el uso es MAYOR a este porcentaje (1 a 99).</summary>
        public int ThresholdPercent { get; set; } = 85;

        /// <summary>Correos que reciben la alerta (en minúscula, sin repetidos).</summary>
        public List<string> Emails { get; set; } = [];

        /// <summary>
        /// true = ya se avisó y el uso sigue por encima del umbral: no se vuelve a avisar hasta que baje.
        /// </summary>
        public bool AlertActive { get; set; }

        /// <summary>Cuándo salió la última alerta (UTC).</summary>
        public DateTime? LastAlertAt { get; set; }

        /// <summary>Porcentaje de uso con el que salió la última alerta.</summary>
        public decimal? LastAlertPercent { get; set; }

        /// <summary>Último cambio de la configuración (UTC) y quién lo hizo.</summary>
        public DateTime? UpdatedAt { get; set; }
        public string? UpdatedBy { get; set; }
    }
}
```

### 2.2 `DOCCB.Infraestructure/Configurations/StorageAlertSettingConfiguration.cs` (nuevo)

Los correos se guardan como JSON (colección primitiva de EF), igual que `CourseAlertSettings`.

```csharp
using DOCCB.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace DOCCB.Infraestructure.Configurations
{
    public class StorageAlertSettingConfiguration : IEntityTypeConfiguration<StorageAlertSetting>
    {
        public void Configure(EntityTypeBuilder<StorageAlertSetting> builder)
        {
            builder.ToTable("storage_alert_setting");
            builder.HasKey(s => s.Id);
            builder.Property(s => s.Id).HasColumnName("id_storage_alert_setting").ValueGeneratedNever();
            builder.Property(s => s.Enabled).HasColumnName("enabled");
            builder.Property(s => s.ThresholdPercent).HasColumnName("threshold_percent");
            builder.Property(s => s.Emails).HasColumnName("emails");
            builder.Property(s => s.AlertActive).HasColumnName("alert_active");
            builder.Property(s => s.LastAlertAt).HasColumnName("last_alert_at").HasColumnType("datetime2(0)");
            builder.Property(s => s.LastAlertPercent).HasColumnName("last_alert_percent").HasColumnType("decimal(5,1)");
            builder.Property(s => s.UpdatedAt).HasColumnName("updated_at").HasColumnType("datetime2(0)");
            builder.Property(s => s.UpdatedBy).HasColumnName("updated_by").HasMaxLength(150);
        }
    }
}
```

### 2.3 `DOCCbDbContext.cs`


**Antes:**

```csharp
        public DbSet<StorageScan> StorageScans { get; set; }
```

**Después:**

```csharp
        public DbSet<StorageScan> StorageScans { get; set; }
        public DbSet<StorageAlertSetting> StorageAlertSettings { get; set; }
```

### 2.4 `DOCCB.Infraestructure/Auditing/AuditCatalog.cs`

La configuración se guarda con frecuencia baja pero no hace falta auditarla fila a fila (el aviso ya queda en el Registro de correos). En el arreglo `NotAudited`:


**Antes:**

```csharp
            nameof(StorageScan),
```

**Después:**

```csharp
            nameof(StorageScan),
            nameof(StorageAlertSetting),
```

### 2.5 `DOCCB.Application/Features/StorageMonitor/Application/Constants/StorageAlertConstants.cs` (nuevo)

Límites (1 a 99, hasta 20 correos), el nombre de la plantilla y los mensajes.

```csharp
namespace DOCCB.Application.Features.StorageMonitor.Application.Constants
{
    public static class StorageAlertConstants
    {
        public const int MinThreshold = 1;
        public const int MaxThreshold = 99;
        public const int DefaultThreshold = 85;
        public const int MaxEmails = 20;
        public const int MaxEmailLength = 320;

        /// <summary>Plantilla del correo: debe estar en AzureAd:TemplatesDir, junto a las demás.</summary>
        public const string TemplateFile = "TemplateStorageAlert.html";

        /// <summary>Ruta de la pantalla dentro del portal (botón "Ver almacenamiento" del correo).</summary>
        public const string PortalRoute = "/almacenamiento";

        // Qué pasó al evaluar la alerta (lo ve el frontend).
        public const string OutcomeNotConfigured = "not-configured";
        public const string OutcomeNoData = "no-data";
        public const string OutcomeBelow = "below";
        public const string OutcomeStillAbove = "still-above";
        public const string OutcomeSent = "sent";
        public const string OutcomeFailed = "failed";
        public const string OutcomeRearmed = "rearmed";

        // Mensajes
        public const string InvalidThreshold = "El porcentaje debe ser un número entero entre 1 y 99.";
        public const string EmailsRequired = "Agregue al menos un correo para activar la alerta.";
        public const string InvalidEmails = "Estos correos no son válidos: {0}.";
        public const string TooManyEmails = "Puede agregar hasta 20 correos.";
        public const string NoEmailsForTest = "Guarde al menos un correo para poder enviar la prueba.";
        public const string SendFailed = "No se pudo enviar el correo.";
        public const string UnexpectedError = "Ocurrió un error inesperado en la alerta de almacenamiento.";
    }
}
```

### 2.6 `DOCCB.Application/Features/StorageMonitor/Application/DTOs/StorageAlertDtos.cs` (nuevo)

```csharp
namespace DOCCB.Application.Features.StorageMonitor.Application.DTOs
{
    /// <summary>La configuración de la alerta tal como se muestra en el modal.</summary>
    public class StorageAlertSettingsDto
    {
        public bool Enabled { get; set; }

        /// <summary>Se avisa cuando el uso es mayor a este porcentaje.</summary>
        public int ThresholdPercent { get; set; }

        public List<string> Emails { get; set; } = [];

        /// <summary>true = ya se avisó y el uso sigue por encima: no se repite hasta que baje.</summary>
        public bool AlertActive { get; set; }

        public DateTime? LastAlertAt { get; set; }
        public double? LastAlertPercent { get; set; }
        public DateTime? UpdatedAt { get; set; }
        public string? UpdatedBy { get; set; }
    }

    public class SaveStorageAlertSettingsRequest
    {
        public bool Enabled { get; set; }
        public int ThresholdPercent { get; set; }
        public List<string>? Emails { get; set; }
    }

    /// <summary>Lo que pasó al comparar el uso con el umbral.</summary>
    public class StorageAlertEvaluationDto
    {
        /// <summary>not-configured, no-data, below, still-above, sent, failed o rearmed.</summary>
        public string Outcome { get; set; } = string.Empty;

        /// <summary>Uso (%) con el que se comparó. Nulo si no hay análisis o no se conoce la capacidad.</summary>
        public double? UsedPercent { get; set; }

        /// <summary>Correos a los que sí llegó el aviso / a los que no.</summary>
        public int Sent { get; set; }
        public int Failed { get; set; }
    }

    public class StorageAlertSaveResultDto
    {
        public StorageAlertSettingsDto Settings { get; set; } = new();

        /// <summary>Al guardar se compara de una vez con el último análisis: si ya está por encima, el aviso sale ahora.</summary>
        public StorageAlertEvaluationDto Evaluation { get; set; } = new();
    }

    public class StorageAlertTestResultDto
    {
        public int Sent { get; set; }
        public int Failed { get; set; }

        /// <summary>Primer motivo de fallo, si lo hubo.</summary>
        public string? Error { get; set; }
    }
}
```

### 2.7 `DOCCB.Application/Features/StorageMonitor/Application/Interfaces/IStorageAlertService.cs` (nuevo)

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;

namespace DOCCB.Application.Features.StorageMonitor.Application.Interfaces
{
    /// <summary>Alerta por correo cuando el uso del disco pasa de un porcentaje.</summary>
    public interface IStorageAlertService
    {
        /// <summary>La configuración guardada. Si nunca se guardó, devuelve la de fábrica (apagada, 85 %, sin correos).</summary>
        Task<ResponseDto<StorageAlertSettingsDto>> GetSettingsAsync();

        /// <summary>Valida y guarda; después compara con el último análisis (si ya está por encima, avisa de una vez).</summary>
        Task<ResponseDto<StorageAlertSaveResultDto>> SaveSettingsAsync(SaveStorageAlertSettingsRequest? request, string userEmail);

        /// <summary>Envía un correo de prueba a los correos guardados. No cambia el estado de la alerta.</summary>
        Task<ResponseDto<StorageAlertTestResultDto>> SendTestAsync();

        /// <summary>
        /// Compara el uso del último análisis con el umbral y avisa solo al cruzarlo. Nunca lanza
        /// (salvo cancelación): lo llama el lanzador de análisis y no puede romperlo.
        /// </summary>
        Task<StorageAlertEvaluationDto> EvaluateAsync(CancellationToken cancellationToken = default);
    }
}
```

### 2.8 `DOCCB.Application/Features/StorageMonitor/Application/Helpers/StorageAlertRules.cs` (nuevo)

Las reglas, sin base de datos ni correo: **cuándo avisar** (`Decide`: solo si el uso es mayor, no repite, rearma al bajar), normalizar y validar los correos. Es código puro y se prueba solo.

```csharp
using System.Net.Mail;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;

namespace DOCCB.Application.Features.StorageMonitor.Application.Helpers
{
    public enum StorageAlertAction
    {
        /// <summary>Nada que hacer.</summary>
        None,

        /// <summary>El uso cruzó el umbral y todavía no se avisó: enviar.</summary>
        Send,

        /// <summary>El uso volvió a quedar por debajo: la alerta se arma de nuevo para el próximo cruce.</summary>
        Rearm
    }

    /// <summary>Las reglas de la alerta, sin base de datos ni correo: se prueban solas.</summary>
    public static class StorageAlertRules
    {
        /// <summary>
        /// Avisa UNA vez al pasar del umbral (uso MAYOR al porcentaje) y no repite mientras siga arriba.
        /// Cuando el uso vuelve a quedar en el umbral o por debajo, la alerta se arma de nuevo.
        /// </summary>
        public static StorageAlertAction Decide(bool enabled, int emailCount, bool alertActive, double? usedPercent, int thresholdPercent)
        {
            if (!enabled || emailCount == 0 || usedPercent is null)
            {
                return StorageAlertAction.None;
            }

            if (usedPercent.Value > thresholdPercent)
            {
                return alertActive ? StorageAlertAction.None : StorageAlertAction.Send;
            }

            return alertActive ? StorageAlertAction.Rearm : StorageAlertAction.None;
        }

        /// <summary>Sin espacios, en minúscula, sin vacíos y sin repetidos.</summary>
        public static List<string> NormalizeEmails(IEnumerable<string?>? emails) =>
            (emails ?? [])
                .Select(email => email?.Trim().ToLowerInvariant() ?? string.Empty)
                .Where(email => email.Length > 0)
                .Distinct()
                .ToList();

        public static bool IsValidEmail(string email)
        {
            if (email.Length > StorageAlertConstants.MaxEmailLength)
            {
                return false;
            }

            // Address == email descarta formas como "Ana <ana@dominio.com>" o varios correos juntos.
            if (!MailAddress.TryCreate(email, out var address) || address.Address != email)
            {
                return false;
            }

            var at = email.IndexOf('@');
            return at > 0 && email.IndexOf('.', at) > at + 1 && !email.EndsWith('.');
        }

        /// <summary>Errores de la configuración (lista vacía = es válida).</summary>
        public static List<string> Validate(bool enabled, int thresholdPercent, IReadOnlyList<string> emails)
        {
            var errors = new List<string>();

            if (thresholdPercent < StorageAlertConstants.MinThreshold || thresholdPercent > StorageAlertConstants.MaxThreshold)
            {
                errors.Add(StorageAlertConstants.InvalidThreshold);
            }

            var invalid = emails.Where(email => !IsValidEmail(email)).ToList();
            if (invalid.Count > 0)
            {
                errors.Add(string.Format(StorageAlertConstants.InvalidEmails, string.Join(", ", invalid)));
            }

            if (emails.Count > StorageAlertConstants.MaxEmails)
            {
                errors.Add(StorageAlertConstants.TooManyEmails);
            }

            if (enabled && emails.Count == 0)
            {
                errors.Add(StorageAlertConstants.EmailsRequired);
            }

            return errors;
        }
    }
}
```

### 2.9 `DOCCB.Application/Features/StorageMonitor/Application/Helpers/StorageAlertEmail.cs` (nuevo)

Arma el asunto y los textos del correo (porcentaje con coma «86,3 %», tamaños «13,5 GB», meses en español). Todo el texto del correo sale de aquí; la plantilla solo trae el diseño.

```csharp
using System.Globalization;
using System.Net;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;

namespace DOCCB.Application.Features.StorageMonitor.Application.Helpers
{
    /// <summary>
    /// Asunto y datos del correo de la alerta. El formato es manual (coma decimal, meses en español) para que
    /// salga igual en cualquier servidor, tenga o no los datos de cultura instalados.
    /// </summary>
    public static class StorageAlertEmail
    {
        private static readonly string[] MonthNames =
            ["enero", "febrero", "marzo", "abril", "mayo", "junio", "julio", "agosto", "septiembre", "octubre", "noviembre", "diciembre"];

        private static readonly string[] Units = ["B", "KB", "MB", "GB", "TB"];

        private const string Dash = "—";

        public static string Subject(double? usedPercent, bool isTest) =>
            isTest
                ? "Prueba: alerta de almacenamiento"
                : $"Alerta de almacenamiento: el servidor está al {Percent(usedPercent)} de uso";

        /// <summary>
        /// Los datos que reemplazan cada {TOKEN} de la plantilla. <paramref name="overview"/> puede ser nulo (aún sin análisis).
        /// Todo son cifras y textos fijos de la aplicación (nada que escriba una persona); solo el nombre de la fuente se codifica.
        /// </summary>
        public static Dictionary<string, string> BuildTokens(StorageOverviewDto? overview, int thresholdPercent, bool isTest)
        {
            var capacity = overview is { HasScan: true } ? overview.Capacity : null;
            var used = capacity?.UsedPercent;

            var finished = overview?.Scan is { } scan ? scan.FinishedAt ?? scan.StartedAt : (DateTime?)null;

            return new Dictionary<string, string>
            {
                ["ENCABEZADO"] = isTest
                    ? "Así se verá la alerta de almacenamiento"
                    : "El uso del almacenamiento superó el umbral",
                ["AVISO_PRUEBA"] = isTest
                    ? "Este es un correo de prueba: no significa que el espacio esté en riesgo. Se envía para comprobar que la alerta llega a este buzón."
                    : string.Empty,
                ["USADO"] = Percent(used),
                ["USADO_ANCHO"] = Math.Clamp((int)Math.Round(used ?? 0), 0, 100).ToString(CultureInfo.InvariantCulture),
                ["UMBRAL"] = $"{thresholdPercent} %",
                ["FUENTE"] = Encode(capacity?.Source ?? Dash),
                ["LIBRE"] = Bytes(capacity?.FreeBytes),
                ["TOTAL"] = Bytes(capacity?.TotalBytes),
                ["APLICACION"] = overview is { HasScan: true } && capacity is not null
                    ? $"{Bytes(overview.TotalBytes)} ({Percent(capacity.AppPercent)} de la capacidad)"
                    : Dash,
                ["PROYECCION"] = Projection(overview?.Projection),
                ["FECHA_ANALISIS"] = finished is null ? Dash : DateLabel(finished.Value + StorageMonitorConstants.ColombiaOffset)
            };
        }

        /// <summary>"86,3 %", "85 %" o "—".</summary>
        public static string Percent(double? value) =>
            value is null ? Dash : value.Value.ToString("0.#", CultureInfo.InvariantCulture).Replace('.', ',') + " %";

        /// <summary>"12,4 GB", "320 KB" o "—". Mismas unidades que la pantalla.</summary>
        public static string Bytes(long? bytes)
        {
            if (bytes is null)
            {
                return Dash;
            }

            var value = Math.Abs((double)bytes.Value);
            var unit = 0;
            while (value >= 1024 && unit < Units.Length - 1)
            {
                value /= 1024;
                unit++;
            }

            var format = unit == 0 || value >= 100 ? "0" : "0.#";
            return value.ToString(format, CultureInfo.InvariantCulture).Replace('.', ',') + " " + Units[unit];
        }

        /// <summary>"Al ritmo de los últimos meses, el espacio libre alcanzaría para unos 4 meses (hasta abril de 2027)."</summary>
        public static string Projection(StorageProjectionDto? projection)
        {
            if (projection?.MonthsToFull is not { } months)
            {
                return string.Empty;
            }

            var span = months < 1
                ? "menos de un mes"
                : Math.Round(months) == 1 ? "1 mes" : $"unos {Math.Round(months).ToString("0", CultureInfo.InvariantCulture)} meses";

            var until = MonthLabel(projection.EstimatedFullMonth);
            return until.Length == 0
                ? $"Al ritmo de los últimos meses, el espacio libre alcanzaría para {span}."
                : $"Al ritmo de los últimos meses, el espacio libre alcanzaría para {span} (hasta {until}).";
        }

        /// <summary>"2027-04" → "abril de 2027". Vacío si no se entiende.</summary>
        public static string MonthLabel(string? yearMonth)
        {
            var parts = (yearMonth ?? string.Empty).Split('-');
            return parts.Length == 2
                   && int.TryParse(parts[0], NumberStyles.None, CultureInfo.InvariantCulture, out var year)
                   && int.TryParse(parts[1], NumberStyles.None, CultureInfo.InvariantCulture, out var month)
                   && month is >= 1 and <= 12
                ? $"{MonthNames[month - 1]} de {year}"
                : string.Empty;
        }

        /// <summary>"15 de diciembre de 2026, 02:05".</summary>
        public static string DateLabel(DateTime value) =>
            $"{value.Day} de {MonthNames[value.Month - 1]} de {value.Year}, {value.ToString("HH:mm", CultureInfo.InvariantCulture)}";

        private static string Encode(string value) => WebUtility.HtmlEncode(value);
    }
}
```

### 2.10 `DOCCB.Application/Features/StorageMonitor/Application/Services/StorageAlertService.cs` (nuevo)

Lee y guarda la configuración, compara con el último análisis, envía un correo por persona, registra cada envío en el Registro de correos y envía la prueba. Un candado evita que dos evaluaciones a la vez manden el aviso dos veces. Nunca lanza: el resultado dice qué pasó.

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.EmailAlertLog.Application.Constants;
using DOCCB.Application.Features.EmailAlertLog.Application.Dtos;
using DOCCB.Application.Features.EmailAlertLog.Application.Interfaces;
using DOCCB.Application.Features.MailNotification.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Domain.Entities;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;

namespace DOCCB.Application.Features.StorageMonitor.Application.Services
{
    /// <summary>
    /// Alerta de almacenamiento: guarda el umbral y los correos, y avisa UNA vez cuando el uso del disco lo pasa.
    /// El número que se compara es el mismo que muestra la pantalla (Capacity.UsedPercent del último análisis).
    /// </summary>
    public class StorageAlertService(
        ITransactionExecutorHelper transactionHelper,
        IStorageMonitorService storageMonitorService,
        IMailNotificationService mailNotificationService,
        IEmailAlertLogService emailAlertLogService,
        IConfiguration configuration,
        ILogger<StorageAlertService> logger) : IStorageAlertService
    {
        /// <summary>Evita dos avisos iguales si un análisis termina justo mientras alguien guarda la configuración.</summary>
        private static readonly SemaphoreSlim Gate = new(1, 1);

        private readonly ITransactionExecutorHelper _transactionHelper = transactionHelper;
        private readonly IStorageMonitorService _storageMonitorService = storageMonitorService;
        private readonly IMailNotificationService _mailNotificationService = mailNotificationService;
        private readonly IEmailAlertLogService _emailAlertLogService = emailAlertLogService;
        private readonly IConfiguration _configuration = configuration;
        private readonly ILogger<StorageAlertService> _logger = logger;

        public async Task<ResponseDto<StorageAlertSettingsDto>> GetSettingsAsync()
        {
            var row = await ReadRowAsync();
            return ResponseDtoHelper.CreateSuccessResponseDto(ToDto(row ?? new StorageAlertSetting()));
        }

        public async Task<ResponseDto<StorageAlertSaveResultDto>> SaveSettingsAsync(SaveStorageAlertSettingsRequest? request, string userEmail)
        {
            var enabled = request?.Enabled ?? false;
            var threshold = request?.ThresholdPercent ?? 0;
            var emails = StorageAlertRules.NormalizeEmails(request?.Emails);

            // Se valida antes de tocar la base: el helper guarda aunque la lambda devuelva un error.
            var errors = StorageAlertRules.Validate(enabled, threshold, emails);
            if (errors.Count > 0)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<StorageAlertSaveResultDto>(errors);
            }

            var saved = await _transactionHelper.ExecuteWithTransactionAsync<bool>(async unitOfWork =>
            {
                var repository = unitOfWork.Repository<StorageAlertSetting>();
                var row = await repository.GetAsync(s => s.Id == StorageAlertSetting.SingleId, disableTracking: false);
                var isNew = row is null;
                row ??= new StorageAlertSetting();

                // Una configuración nueva (se enciende o cambia el umbral) se evalúa desde cero: puede avisar de inmediato.
                if (isNew || (enabled && !row.Enabled) || threshold != row.ThresholdPercent)
                {
                    row.AlertActive = false;
                }

                row.Enabled = enabled;
                row.ThresholdPercent = threshold;
                row.Emails = emails;
                row.UpdatedAt = DateTime.UtcNow;
                row.UpdatedBy = Truncate(userEmail, 150);

                if (isNew)
                {
                    await repository.AddAsync(row);
                }

                return true;
            });

            if (!saved)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<StorageAlertSaveResultDto>(StorageAlertConstants.UnexpectedError);
            }

            var evaluation = await EvaluateAsync();
            var fresh = await ReadRowAsync();

            return ResponseDtoHelper.CreateSuccessResponseDto(new StorageAlertSaveResultDto
            {
                Settings = ToDto(fresh ?? new StorageAlertSetting()),
                Evaluation = evaluation
            });
        }

        public async Task<ResponseDto<StorageAlertTestResultDto>> SendTestAsync()
        {
            var row = await ReadRowAsync();
            if (row is null || row.Emails.Count == 0)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<StorageAlertTestResultDto>(StorageAlertConstants.NoEmailsForTest);
            }

            var overview = (await _storageMonitorService.GetOverviewAsync()).Response;
            var result = await SendAsync(row.Emails, overview, row.ThresholdPercent, isTest: true);

            return ResponseDtoHelper.CreateSuccessResponseDto(new StorageAlertTestResultDto
            {
                Sent = result.Sent,
                Failed = result.Failed,
                Error = result.FirstError
            });
        }

        public async Task<StorageAlertEvaluationDto> EvaluateAsync(CancellationToken cancellationToken = default)
        {
            await Gate.WaitAsync(cancellationToken);
            try
            {
                var row = await ReadRowAsync();
                if (row is null || !row.Enabled || row.Emails.Count == 0)
                {
                    return new StorageAlertEvaluationDto { Outcome = StorageAlertConstants.OutcomeNotConfigured };
                }

                var overview = (await _storageMonitorService.GetOverviewAsync()).Response;
                var used = overview is { HasScan: true } ? overview.Capacity.UsedPercent : null;
                if (used is null)
                {
                    return new StorageAlertEvaluationDto { Outcome = StorageAlertConstants.OutcomeNoData };
                }

                var action = StorageAlertRules.Decide(row.Enabled, row.Emails.Count, row.AlertActive, used, row.ThresholdPercent);
                switch (action)
                {
                    case StorageAlertAction.Rearm:
                        await SaveStateAsync(active: false, sentAt: null, percent: null);
                        return new StorageAlertEvaluationDto { Outcome = StorageAlertConstants.OutcomeRearmed, UsedPercent = used };

                    case StorageAlertAction.Send:
                        var sent = await SendAsync(row.Emails, overview, row.ThresholdPercent, isTest: false);

                        // Si no llegó a nadie no se marca como avisada: el próximo análisis lo reintenta.
                        if (sent.Sent > 0)
                        {
                            await SaveStateAsync(active: true, sentAt: DateTime.UtcNow, percent: (decimal)used.Value);
                        }

                        return new StorageAlertEvaluationDto
                        {
                            Outcome = sent.Sent > 0 ? StorageAlertConstants.OutcomeSent : StorageAlertConstants.OutcomeFailed,
                            UsedPercent = used,
                            Sent = sent.Sent,
                            Failed = sent.Failed
                        };

                    default:
                        return new StorageAlertEvaluationDto
                        {
                            Outcome = used > row.ThresholdPercent ? StorageAlertConstants.OutcomeStillAbove : StorageAlertConstants.OutcomeBelow,
                            UsedPercent = used
                        };
                }
            }
            catch (OperationCanceledException)
            {
                throw;
            }
            catch (Exception ex)
            {
                // La alerta nunca debe romper el análisis que la dispara.
                _logger.LogError(ex, "No se pudo evaluar la alerta de almacenamiento.");
                return new StorageAlertEvaluationDto { Outcome = StorageAlertConstants.OutcomeFailed };
            }
            finally
            {
                Gate.Release();
            }
        }

        // ── Privados ────────────────────────────────────────────────────

        private sealed record SendResult(int Sent, int Failed, string? FirstError);

        /// <summary>Un correo por persona: cada una queda en "Registro de correos" y nadie ve las direcciones de las demás.</summary>
        private async Task<SendResult> SendAsync(IReadOnlyList<string> emails, StorageOverviewDto? overview, int threshold, bool isTest)
        {
            var used = overview is { HasScan: true } ? overview.Capacity.UsedPercent : null;
            var subject = StorageAlertEmail.Subject(used, isTest);
            var alertType = isTest ? EmailAlertTypes.StorageThresholdTest : EmailAlertTypes.StorageThreshold;
            var portalUrl = PortalUrl();

            var sent = 0;
            var failed = 0;
            string? firstError = null;

            foreach (var email in emails)
            {
                string? error = null;
                try
                {
                    // SendTemplatedEmailAsync agrega datos al diccionario: cada correo lleva el suyo.
                    var tokens = StorageAlertEmail.BuildTokens(overview, threshold, isTest);
                    var response = await _mailNotificationService.SendTemplatedEmailAsync(
                        email, subject, StorageAlertConstants.TemplateFile, tokens, portalUrl);

                    if (response is not { HasError: false })
                    {
                        error = response?.Errors.FirstOrDefault() ?? StorageAlertConstants.SendFailed;
                    }
                }
                catch (Exception ex) when (ex is not OperationCanceledException)
                {
                    _logger.LogError(ex, "Falló el envío de la alerta de almacenamiento.");
                    error = StorageAlertConstants.SendFailed;
                }

                if (error is null)
                {
                    sent++;
                }
                else
                {
                    failed++;
                    firstError ??= error;
                }

                await _emailAlertLogService.RegisterAsync(
                    new EmailAlertSend(alertType, null, [email]),
                    error is null ? EmailAlertStatus.Sent : EmailAlertStatus.Failed,
                    error);
            }

            return new SendResult(sent, failed, firstError);
        }

        private string? PortalUrl()
        {
            var baseUrl = _configuration["Frontend:FrontendApp"]?.TrimEnd('/');
            return string.IsNullOrWhiteSpace(baseUrl) ? null : baseUrl + StorageAlertConstants.PortalRoute;
        }

        private async Task<StorageAlertSetting?> ReadRowAsync() =>
            await _transactionHelper.ExecuteQueryAsync<StorageAlertSetting?>(unitOfWork =>
                unitOfWork.Repository<StorageAlertSetting>().GetAsync(s => s.Id == StorageAlertSetting.SingleId));

        private async Task SaveStateAsync(bool active, DateTime? sentAt, decimal? percent)
        {
            await _transactionHelper.ExecuteWithTransactionAsync<bool>(async unitOfWork =>
            {
                var row = await unitOfWork.Repository<StorageAlertSetting>()
                    .GetAsync(s => s.Id == StorageAlertSetting.SingleId, disableTracking: false);
                if (row is null)
                {
                    return false;
                }

                row.AlertActive = active;
                if (sentAt is not null)
                {
                    row.LastAlertAt = sentAt;
                    row.LastAlertPercent = percent is null ? null : Math.Round(percent.Value, 1);
                }

                return true;
            });
        }

        private static StorageAlertSettingsDto ToDto(StorageAlertSetting row) => new()
        {
            Enabled = row.Enabled,
            ThresholdPercent = row.ThresholdPercent,
            Emails = [.. row.Emails],
            AlertActive = row.AlertActive,
            LastAlertAt = row.LastAlertAt is null ? null : DateTime.SpecifyKind(row.LastAlertAt.Value, DateTimeKind.Utc),
            LastAlertPercent = row.LastAlertPercent is null ? null : (double)row.LastAlertPercent.Value,
            UpdatedAt = row.UpdatedAt is null ? null : DateTime.SpecifyKind(row.UpdatedAt.Value, DateTimeKind.Utc),
            UpdatedBy = row.UpdatedBy
        };

        private static string Truncate(string value, int max) => value.Length <= max ? value : value[..max];
    }
}
```

### 2.11 `DOCCB.Application/ApplicationServiceRegistration.cs`

Debajo de la línea de `IStorageMonitorService` agregue (los `using` ya están desde la guía del monitor):


**Antes:**

```csharp
            services.AddScoped<IStorageMonitorService, StorageMonitorService>();
```

**Después:**

```csharp
            services.AddScoped<IStorageMonitorService, StorageMonitorService>();
            services.AddScoped<IStorageAlertService, StorageAlertService>();
```

### 2.12 `DOCCB.Application/Features/EmailAlertLog/Application/Constants/EmailAlertTypes.cs`

Dos tipos nuevos para que los avisos se vean (y se puedan filtrar) en **Registro de correos**:

**1.** Debajo de `CourseResultsReport`:


**Antes:**

```csharp
        public const string CourseResultsReport = "COURSE_RESULTS_REPORT";
```

**Después:**

```csharp
        public const string CourseResultsReport = "COURSE_RESULTS_REPORT";
        public const string StorageThreshold = "STORAGE_THRESHOLD";
        public const string StorageThresholdTest = "STORAGE_THRESHOLD_TEST";
```

**2.** En el arreglo `All`, agregue los dos al final:

**Antes:**

```csharp
        public static readonly string[] All = [CourseAssigned, CourseDueReminder, CourseDueUrgent, CourseOverdue, CourseResultsReport];
```

**Después:**

```csharp
        public static readonly string[] All = [CourseAssigned, CourseDueReminder, CourseDueUrgent, CourseOverdue, CourseResultsReport, StorageThreshold, StorageThresholdTest];
```

### 2.13 `Services/StorageScanRunner.cs` (el lanzador del monitor)

Para que la alerta se evalúe **cuando termina cada análisis** (el de la noche y «Analizar ahora»). Un fallo aquí se registra pero no afecta al análisis.


**Antes:**

```csharp
                var executor = scope.ServiceProvider.GetRequiredService<IStorageScanExecutor>();
                await executor.RunAsync(scanId, cancellationToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error ejecutando el análisis de almacenamiento {ScanId}.", scanId);
            }
        }
```

**Después:**

```csharp
                var executor = scope.ServiceProvider.GetRequiredService<IStorageScanExecutor>();
                await executor.RunAsync(scanId, cancellationToken);

                // Con el análisis ya guardado, se compara el uso con el umbral de la alerta.
                await EvaluateAlertAsync(scope.ServiceProvider, scanId, cancellationToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error ejecutando el análisis de almacenamiento {ScanId}.", scanId);
            }
        }

        /// <summary>Un fallo de la alerta nunca debe afectar al análisis, que ya terminó.</summary>
        private async Task EvaluateAlertAsync(IServiceProvider services, int scanId, CancellationToken cancellationToken)
        {
            try
            {
                var alerts = services.GetService<IStorageAlertService>();
                if (alerts is null)
                {
                    _logger.LogWarning("La alerta de almacenamiento no está registrada: no se evaluó tras el análisis {ScanId}.", scanId);
                    return;
                }

                var result = await alerts.EvaluateAsync(cancellationToken);
                _logger.LogInformation("Alerta de almacenamiento tras el análisis {ScanId}: {Outcome}.", scanId, result.Outcome);
            }
            catch (OperationCanceledException)
            {
                // La aplicación se está deteniendo: no hay nada que hacer.
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error evaluando la alerta de almacenamiento tras el análisis {ScanId}.", scanId);
            }
        }
```

### 2.14 `DOCCB.Application/EmailsTemplate/TemplateStorageAlert.html` (nuevo)

Mismo estilo dorado de las plantillas de cursos. Usa `{USADO}`, `{UMBRAL}`, `{LIBRE}`, `{TOTAL}`, `{FUENTE}`, `{APLICACION}`, `{PROYECCION}`, `{FECHA_ANALISIS}`, `{ENCABEZADO}`, `{AVISO_PRUEBA}` y `{USADO_ANCHO}` (el ancho de la barra), además de `cid:banner` y `CTA_URL` como las demás. **Copie este archivo también a la carpeta de `AzureAd:TemplatesDir` de cada ambiente.**


```html
<!DOCTYPE html>
<html lang="es">

<!--
    Plantilla: alerta de almacenamiento (el uso del disco pasó el porcentaje configurado).
    Tokens (MailNotificationService reemplaza cada token entre llaves; los que no se envían quedan vacíos):
      ENCABEZADO      Título del aviso.
      AVISO_PRUEBA    Texto de "correo de prueba". Vacío en una alerta real.
      USADO           Uso actual, ej. "86,3 %".
      USADO_ANCHO     Entero de 0 a 100 para dibujar la barra.
      UMBRAL          Porcentaje configurado, ej. "85 %".
      FUENTE          "Disco del servidor" o "Cupo configurado".
      LIBRE, TOTAL    Espacio libre y capacidad, ej. "12,4 GB".
      APLICACION      Lo que ocupan los archivos de la aplicación.
      PROYECCION      Cuándo se llenaría al ritmo actual (puede venir vacío).
      FECHA_ANALISIS  Fecha del análisis del que sale el dato.
      CTA_URL         Enlace a la pantalla Almacenamiento del portal.
-->

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width">
    <meta http-equiv="x-ua-compatible" content="ie=edge">
    <title>Alerta de almacenamiento</title>
</head>

<body style="margin:0; padding:0; background-color:#f4f4f4; font-family:Arial, Helvetica, sans-serif;">

    <!-- Texto de vista previa (bandeja de entrada) -->
    <div style="display:none; max-height:0; overflow:hidden; mso-hide:all;">
        El almacenamiento está al {USADO} (umbral: {UMBRAL}).
    </div>

    <!-- Wrapper general -->
    <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"
           style="background-color:#f4f4f4;">
        <tr>
            <td align="center" style="padding:24px 12px;">

                <!-- Contenedor principal -->
                <table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0"
                       style="width:600px; max-width:600px; background-color:#ffffff; border-radius:12px; overflow:hidden;">

                    <!-- Banner -->
                    <tr>
                        <td style="padding:0;">
                            <img src="cid:banner" alt="Alerta de almacenamiento" width="600"
                                 style="display:block; width:100%; max-width:600px; height:auto; border:0;">
                        </td>
                    </tr>

                    <!-- Contenido -->
                    <tr>
                        <td style="padding:28px; color:#111111; font-size:14px; line-height:22px;">

                            <div style="font-size:18px; font-weight:bold; margin-bottom:16px;">
                                {ENCABEZADO}
                            </div>

                            <!-- Aviso de prueba (solo en el correo de prueba) -->
                            <div style="color:#666666; font-size:13px; line-height:20px; margin-bottom:14px;">
                                {AVISO_PRUEBA}
                            </div>

                            <!-- Alerta -->
                            <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"
                                   style="margin-bottom:18px; background-color:#FFF8E1; border-left:4px solid #B45309; border-radius:6px;">
                                <tr>
                                    <td style="padding:14px 16px; font-size:15px; line-height:22px; color:#111111;">
                                        <strong style="color:#B45309;">&#9888; El almacenamiento está al {USADO}</strong>
                                        y el aviso está configurado para cuando pase de {UMBRAL}.
                                    </td>
                                </tr>
                            </table>

                            <!-- Barra de uso -->
                            <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"
                                   style="margin-bottom:6px; border-radius:6px; overflow:hidden; background-color:#E5E7EB;">
                                <tr>
                                    <td width="{USADO_ANCHO}%" height="14" bgcolor="#FFC107" style="font-size:0; line-height:0;">&nbsp;</td>
                                    <td height="14" style="font-size:0; line-height:0;">&nbsp;</td>
                                </tr>
                            </table>
                            <div style="font-size:12px; color:#666666; margin-bottom:18px;">
                                Usado: {USADO} &middot; Libre: {LIBRE} de {TOTAL}
                            </div>

                            <!-- Datos -->
                            <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"
                                   style="border:1px solid #FFC107; border-radius:10px;">
                                <tr>
                                    <td style="padding:18px; font-size:14px; line-height:22px; color:#111111;">
                                        <div style="margin-bottom:6px;"><strong>Medido en:</strong> {FUENTE}</div>
                                        <div style="margin-bottom:6px;"><strong>Archivos de la aplicación:</strong> {APLICACION}</div>
                                        <div><strong>Último análisis:</strong> {FECHA_ANALISIS}</div>
                                    </td>
                                </tr>
                            </table>

                            <!-- Proyección (opcional) -->
                            <div style="padding-top:16px; color:#333333;">
                                {PROYECCION}
                            </div>

                            <!-- Botón -->
                            <table role="presentation" cellpadding="0" cellspacing="0" border="0"
                                   style="margin-top:22px;">
                                <tr>
                                    <td bgcolor="#FFC107" style="border-radius:6px;">
                                        <a href="{CTA_URL}" target="_blank"
                                           style="display:inline-block; padding:14px 22px; font-size:14px;
                                           font-weight:bold; color:#111111; text-decoration:none;">
                                            Ver almacenamiento
                                        </a>
                                    </td>
                                </tr>
                            </table>

                            <!-- Mensaje final -->
                            <div style="padding-top:24px; font-size:12px; color:#666666;">
                                Recibes este aviso porque tu correo está en la lista de la alerta de almacenamiento.
                                Solo se envía cuando el uso pasa del porcentaje configurado; si sigue por encima no se repite.
                                Este es un mensaje automático generado por el sistema. Por favor, no respondas a este correo.
                            </div>

                        </td>
                    </tr>

                    <!-- Footer -->
                    <tr>
                        <td style="padding:20px 24px; background-color:#111111; font-size:12px; color:#FFC107;">
                            Portal Colaboradores &mdash; Almacenamiento
                        </td>
                    </tr>

                </table>
            </td>
        </tr>
    </table>

</body>

</html>
```

### 2.15 `WebApp/Controllers/StorageAlertController.cs` (nuevo)

Mismo permiso que `StorageController` (`almacenamiento`). Tres acciones: `GET api/StorageAlert` (configuración), `PUT api/StorageAlert` (guardar y comparar) y `POST api/StorageAlert/test` (correo de prueba). Un porcentaje o un correo inválido responde 400 con el motivo.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.WebApp.Authorization;
using DOCCB.WebApp.Common;
using DOCCB.WebApp.Common.Helper;

namespace DOCCB.WebApp.Controllers
{
    /// <summary>Alerta por correo del almacenamiento: solo para roles con la página "almacenamiento".</summary>
    [ApiController]
    [Route("api/[controller]")]
    [Authorize]
    [RequirePermission(StorageMonitorConstants.PagePath)]
    public class StorageAlertController(IStorageAlertService storageAlertService) : ControllerBase
    {
        private readonly IStorageAlertService _storageAlertService = storageAlertService;

        /// <summary>Porcentaje, correos y estado de la alerta.</summary>
        [HttpGet]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetSettings()
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageAlertService.GetSettingsAsync();
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al cargar la alerta de almacenamiento" });
            }
        }

        /// <summary>
        /// Guarda el porcentaje y los correos. Después compara con el último análisis:
        /// si el uso ya está por encima, el aviso sale en ese momento.
        /// </summary>
        [HttpPut]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> SaveSettings([FromBody] SaveStorageAlertSettingsRequest request)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageAlertService.SaveSettingsAsync(request, authenticatedUserInfo.Email);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al guardar la alerta de almacenamiento" });
            }
        }

        /// <summary>Envía un correo de prueba a los correos guardados. No cambia el estado de la alerta.</summary>
        [HttpPost("test")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> SendTest()
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageAlertService.SendTestAsync();
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al enviar el correo de prueba" });
            }
        }
    }
}
```

### 2.16 Pruebas (opcional) `DOCCB.Infraestructure.Tests/Features/StorageMonitor/`

76 casos nuevos. Usan SQLite (un archivo temporal, porque el lanzador y la prueba usan conexiones distintas a la vez) y un correo falso: no sale ningún correo real. Cubren, entre otras cosas: mayor y no igual, no repetir, rearmar al bajar, cambio de porcentaje o de encendido, fallo total y parcial, excepción al enviar, apagada, sin análisis, **que compare con el mismo número que muestra la pantalla**, la prueba, y que el lanzador evalúe al terminar el análisis.

### 2.16.1 `DOCCB.Infraestructure.Tests/Features/StorageMonitor/StorageAlertRulesTests.cs` (nuevo)

```csharp
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.StorageMonitor;

public class StorageAlertRulesTests
{
    [Theory]
    [InlineData(85.1, false, StorageAlertAction.Send)]    // pasó el umbral y aún no avisó
    [InlineData(100, false, StorageAlertAction.Send)]
    [InlineData(85.0, false, StorageAlertAction.None)]    // igual al umbral NO es "mayor"
    [InlineData(40, false, StorageAlertAction.None)]      // por debajo y sin alerta pendiente
    [InlineData(90, true, StorageAlertAction.None)]       // sigue arriba y ya avisó: no repite
    [InlineData(85.0, true, StorageAlertAction.Rearm)]    // volvió al umbral: se arma de nuevo
    [InlineData(60, true, StorageAlertAction.Rearm)]
    public void Decide_AlertsOnlyWhenCrossingAboveTheThreshold(double used, bool alreadyAlerted, StorageAlertAction expected)
    {
        Assert.Equal(expected, StorageAlertRules.Decide(true, 2, alreadyAlerted, used, 85));
    }

    [Fact]
    public void Decide_DoesNothingWhenOffWithoutEmailsOrWithoutReading()
    {
        Assert.Equal(StorageAlertAction.None, StorageAlertRules.Decide(false, 2, false, 99, 85));
        Assert.Equal(StorageAlertAction.None, StorageAlertRules.Decide(true, 0, false, 99, 85));
        Assert.Equal(StorageAlertAction.None, StorageAlertRules.Decide(true, 2, false, null, 85));
        Assert.Equal(StorageAlertAction.None, StorageAlertRules.Decide(true, 2, true, null, 85));
    }

    [Fact]
    public void NormalizeEmails_TrimsLowercasesAndRemovesBlanksAndRepeats()
    {
        var result = StorageAlertRules.NormalizeEmails(["  Ana@Example.com ", "ana@example.com", "", "   ", null, "luis@example.com"]);

        Assert.Equal(["ana@example.com", "luis@example.com"], result);
        Assert.Empty(StorageAlertRules.NormalizeEmails(null));
    }

    [Theory]
    [InlineData("ana@example.com", true)]
    [InlineData("ana.perez+ti@sub.example.co", true)]
    [InlineData("ana", false)]
    [InlineData("ana@", false)]
    [InlineData("@example.com", false)]
    [InlineData("ana@example", false)]
    [InlineData("ana@example.", false)]
    [InlineData("ana@example.com, luis@example.com", false)]
    [InlineData("Ana <ana@example.com>", false)]
    public void IsValidEmail_AcceptsOnlyASingleAddress(string email, bool expected)
    {
        Assert.Equal(expected, StorageAlertRules.IsValidEmail(email));
    }

    [Fact]
    public void IsValidEmail_RejectsTooLongAddresses()
    {
        var tooLong = new string('a', StorageAlertConstants.MaxEmailLength) + "@example.com";

        Assert.False(StorageAlertRules.IsValidEmail(tooLong));
    }

    [Theory]
    [InlineData(0)]
    [InlineData(100)]
    [InlineData(-5)]
    public void Validate_RejectsAThresholdOutsideOneToNinetyNine(int threshold)
    {
        var errors = StorageAlertRules.Validate(false, threshold, []);

        Assert.Equal([StorageAlertConstants.InvalidThreshold], errors);
    }

    [Fact]
    public void Validate_ListsEveryInvalidEmail()
    {
        var errors = StorageAlertRules.Validate(false, 85, ["ana@example.com", "mala", "otra@"]);

        var error = Assert.Single(errors);
        Assert.Contains("mala", error);
        Assert.Contains("otra@", error);
        Assert.DoesNotContain("ana@example.com", error);
    }

    [Fact]
    public void Validate_RequiresEmailsOnlyWhenTheAlertIsOn()
    {
        Assert.Empty(StorageAlertRules.Validate(false, 85, []));
        Assert.Equal([StorageAlertConstants.EmailsRequired], StorageAlertRules.Validate(true, 85, []));
    }

    [Fact]
    public void Validate_AllowsUpToTwentyEmails()
    {
        var twenty = Enumerable.Range(1, 20).Select(i => $"p{i}@example.com").ToList();
        var twentyOne = Enumerable.Range(1, 21).Select(i => $"p{i}@example.com").ToList();

        Assert.Empty(StorageAlertRules.Validate(true, 85, twenty));
        Assert.Equal([StorageAlertConstants.TooManyEmails], StorageAlertRules.Validate(true, 85, twentyOne));
    }

    [Theory]
    [InlineData(1)]
    [InlineData(85)]
    [InlineData(99)]
    public void Validate_AcceptsTheWholeRange(int threshold)
    {
        Assert.Empty(StorageAlertRules.Validate(true, threshold, ["ana@example.com"]));
    }
}
```

### 2.16.2 `DOCCB.Infraestructure.Tests/Features/StorageMonitor/StorageAlertEmailTests.cs` (nuevo)

```csharp
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.StorageMonitor;

public class StorageAlertEmailTests
{
    private const long Gb = 1024L * 1024 * 1024;

    private static StorageOverviewDto Overview(double used = 86.3) => new()
    {
        HasScan = true,
        TotalBytes = 34 * Gb,
        Scan = new StorageScanStatusDto
        {
            StartedAt = new DateTime(2026, 12, 15, 7, 0, 0, DateTimeKind.Utc),
            FinishedAt = new DateTime(2026, 12, 15, 7, 5, 0, DateTimeKind.Utc)
        },
        Capacity = new StorageCapacityDto
        {
            Source = "Disco del servidor",
            TotalBytes = 100 * Gb,
            FreeBytes = 13 * Gb + Gb / 2,
            UsedPercent = used,
            AppPercent = 34
        },
        Projection = new StorageProjectionDto { MonthsToFull = 3.6, EstimatedFullMonth = "2027-04" }
    };

    [Theory]
    [InlineData(86.3, "86,3 %")]
    [InlineData(85.0, "85 %")]
    [InlineData(0.0, "0 %")]
    [InlineData(100.0, "100 %")]
    [InlineData(null, "—")]
    public void Percent_UsesACommaAndDropsAZeroDecimal(double? value, string expected)
    {
        Assert.Equal(expected, StorageAlertEmail.Percent(value));
    }

    [Theory]
    [InlineData(0L, "0 B")]
    [InlineData(1536L, "1,5 KB")]
    [InlineData(320L * 1024, "320 KB")]
    [InlineData(13L * 1024 * 1024 * 1024 + 512L * 1024 * 1024, "13,5 GB")]
    [InlineData(150L * 1024 * 1024 * 1024, "150 GB")]
    [InlineData(2L * 1024 * 1024 * 1024 * 1024, "2 TB")]
    public void Bytes_UsesTheSameUnitsAsTheScreen(long bytes, string expected)
    {
        Assert.Equal(expected, StorageAlertEmail.Bytes(bytes));
        Assert.Equal("—", StorageAlertEmail.Bytes(null));
    }

    [Theory]
    [InlineData("2027-04", "abril de 2027")]
    [InlineData("2026-12", "diciembre de 2026")]
    [InlineData("2027-13", "")]
    [InlineData("nada", "")]
    [InlineData(null, "")]
    public void MonthLabel_WritesTheMonthInSpanish(string? value, string expected)
    {
        Assert.Equal(expected, StorageAlertEmail.MonthLabel(value));
    }

    [Fact]
    public void Projection_SaysHowLongTheFreeSpaceLasts()
    {
        Assert.Equal(
            "Al ritmo de los últimos meses, el espacio libre alcanzaría para unos 4 meses (hasta abril de 2027).",
            StorageAlertEmail.Projection(new StorageProjectionDto { MonthsToFull = 3.6, EstimatedFullMonth = "2027-04" }));
        Assert.Contains("menos de un mes", StorageAlertEmail.Projection(new StorageProjectionDto { MonthsToFull = 0.4 }));
        Assert.Contains("para 1 mes", StorageAlertEmail.Projection(new StorageProjectionDto { MonthsToFull = 1.2 }));
        Assert.Equal(string.Empty, StorageAlertEmail.Projection(new StorageProjectionDto { MonthsToFull = null }));
        Assert.Equal(string.Empty, StorageAlertEmail.Projection(null));
    }

    [Fact]
    public void Subject_ShowsTheUsageOrMarksATest()
    {
        Assert.Equal("Alerta de almacenamiento: el servidor está al 86,3 % de uso", StorageAlertEmail.Subject(86.3, isTest: false));
        Assert.Equal("Prueba: alerta de almacenamiento", StorageAlertEmail.Subject(86.3, isTest: true));
    }

    [Fact]
    public void BuildTokens_FillsEveryDataTheTemplateNeeds()
    {
        var tokens = StorageAlertEmail.BuildTokens(Overview(), 85, isTest: false);

        Assert.Equal("86,3 %", tokens["USADO"]);
        Assert.Equal("86", tokens["USADO_ANCHO"]);
        Assert.Equal("85 %", tokens["UMBRAL"]);
        Assert.Equal("Disco del servidor", tokens["FUENTE"]);
        Assert.Equal("13,5 GB", tokens["LIBRE"]);
        Assert.Equal("100 GB", tokens["TOTAL"]);
        Assert.Equal("34 GB (34 % de la capacidad)", tokens["APLICACION"]);
        Assert.Contains("abril de 2027", tokens["PROYECCION"]);
        // 07:05 UTC = 02:05 en Colombia
        Assert.Equal("15 de diciembre de 2026, 02:05", tokens["FECHA_ANALISIS"]);
        Assert.Equal(string.Empty, tokens["AVISO_PRUEBA"]);
        Assert.Equal("El uso del almacenamiento superó el umbral", tokens["ENCABEZADO"]);
    }

    [Fact]
    public void BuildTokens_ForATestExplainsItIsATest()
    {
        var tokens = StorageAlertEmail.BuildTokens(Overview(), 85, isTest: true);

        Assert.Contains("correo de prueba", tokens["AVISO_PRUEBA"]);
        Assert.Contains("Así se verá", tokens["ENCABEZADO"]);
    }

    [Fact]
    public void BuildTokens_WithoutAnyScanUsesDashes()
    {
        var tokens = StorageAlertEmail.BuildTokens(null, 85, isTest: true);

        Assert.Equal("—", tokens["USADO"]);
        Assert.Equal("0", tokens["USADO_ANCHO"]);
        Assert.Equal("—", tokens["LIBRE"]);
        Assert.Equal("—", tokens["APLICACION"]);
        Assert.Equal("—", tokens["FECHA_ANALISIS"]);
        Assert.Equal(string.Empty, tokens["PROYECCION"]);
    }

    [Fact]
    public void BuildTokens_ClampsTheBarToTheEnds()
    {
        Assert.Equal("100", StorageAlertEmail.BuildTokens(Overview(100), 85, false)["USADO_ANCHO"]);
        Assert.Equal("0", StorageAlertEmail.BuildTokens(Overview(0), 85, false)["USADO_ANCHO"]);
    }
}
```

### 2.16.3 `DOCCB.Infraestructure.Tests/Features/StorageMonitor/StorageAlertServiceTests.cs` (nuevo)

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.Common.Application.Services;
using DOCCB.Application.Features.EmailAlertLog.Application.Constants;
using DOCCB.Application.Features.EmailAlertLog.Application.Dtos;
using DOCCB.Application.Features.EmailAlertLog.Application.Interfaces;
using DOCCB.Application.Features.MailNotification.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Services;
using DOCCB.Domain.Entities;
using DOCCB.Infraestructure.Persistence.Models;
using DOCCB.Infraestructure.Repositories;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.StorageMonitor;

/// <summary>La alerta completa (servicio + lanzador) con la base real sobre SQLite y un correo falso.</summary>
public sealed class StorageAlertServiceTests : IAsyncLifetime
{
    private const long Disk = 1_000_000;

    private readonly string _temp = Path.Combine(Path.GetTempPath(), "storage-alert-" + Guid.NewGuid().ToString("N"));
    private readonly FakeMail _mail = new();
    private readonly FakeEmailLog _log = new();
    private int _scanSeed;

    public async Task InitializeAsync()
    {
        Directory.CreateDirectory(_temp);
        await using var context = CreateContext();
        await context.Database.EnsureCreatedAsync();
    }

    public Task DisposeAsync()
    {
        if (Directory.Exists(_temp))
        {
            Directory.Delete(_temp, recursive: true);
        }

        return Task.CompletedTask;
    }

    private DOCCbDbContext CreateContext() =>
        new TestDOCCbDbContext(
            new DbContextOptionsBuilder<DOCCbDbContext>().UseSqlite($"DataSource={Path.Combine(_temp, "test.db")};Pooling=False").Options,
            sqlite: true);

    private ServiceProvider BuildProvider(Dictionary<string, string?>? settings = null, bool withAlert = true, bool throwingAlert = false)
    {
        var values = new Dictionary<string, string?> { ["Frontend:FrontendApp"] = "https://portal.example.com/" };
        foreach (var pair in settings ?? [])
        {
            values[pair.Key] = pair.Value;
        }

        var services = new ServiceCollection();
        services.AddLogging();
        services.AddSingleton<IConfiguration>(new ConfigurationBuilder().AddInMemoryCollection(values).Build());
        services.AddScoped<DOCCbDbContext>(_ => CreateContext());
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddSingleton<IUnitOfWorkFactory, UnitOfWorkFactory>();
        services.AddScoped<ITransactionExecutorHelper, TransactionExecutorHelper>();
        services.AddScoped<IStorageMonitorService, StorageMonitorService>();
        services.AddScoped<IStorageScanExecutor, StorageScanExecutor>();
        services.AddSingleton<IStorageScanRunner, StorageScanRunner>();
        services.AddSingleton<IMailNotificationService>(_mail);
        services.AddSingleton<IEmailAlertLogService>(_log);

        if (throwingAlert)
        {
            services.AddScoped<IStorageAlertService, ThrowingAlertService>();
        }
        else if (withAlert)
        {
            services.AddScoped<IStorageAlertService, StorageAlertService>();
        }

        return services.BuildServiceProvider();
    }

    private static IStorageAlertService Alerts(ServiceProvider provider) =>
        provider.CreateScope().ServiceProvider.GetRequiredService<IStorageAlertService>();

    /// <summary>Un análisis completado en el que el disco está usado al <paramref name="usedPercent"/> % (cada llamada es más nueva).</summary>
    private async Task SeedScanAsync(double usedPercent, bool unknownCapacity = false, long totalBytes = 100_000)
    {
        await using var context = CreateContext();
        var started = new DateTime(2026, 12, 1, 7, 0, 0, DateTimeKind.Utc).AddDays(_scanSeed++);
        context.Add(new StorageScan
        {
            StartedAt = started,
            FinishedAt = started.AddMinutes(5),
            Status = StorageMonitorConstants.StatusCompleted,
            TriggeredBy = "automático",
            TotalFiles = 10,
            TotalBytes = totalBytes,
            DiskTotalBytes = unknownCapacity ? null : Disk,
            DiskFreeBytes = unknownCapacity ? null : Disk - (long)Math.Round(usedPercent * Disk / 100)
        });
        await context.SaveChangesAsync();
    }

    private static SaveStorageAlertSettingsRequest Request(bool enabled = true, int threshold = 85, params string[] emails) =>
        new() { Enabled = enabled, ThresholdPercent = threshold, Emails = [.. emails] };

    private async Task<StorageAlertSetting?> RowAsync()
    {
        await using var context = CreateContext();
        return await context.Set<StorageAlertSetting>().AsNoTracking().SingleOrDefaultAsync();
    }

    // ── Guardar ───────────────────────────────────────────────────────

    [Fact]
    public async Task Get_WithoutASavedRow_ReturnsTheFactorySettings()
    {
        using var provider = BuildProvider();

        var result = await Alerts(provider).GetSettingsAsync();

        Assert.False(result.HasError);
        Assert.False(result.Response.Enabled);
        Assert.Equal(StorageAlertConstants.DefaultThreshold, result.Response.ThresholdPercent);
        Assert.Empty(result.Response.Emails);
        Assert.Null(result.Response.LastAlertAt);
        Assert.Null(await RowAsync());
    }

    [Theory]
    [InlineData(0)]
    [InlineData(100)]
    public async Task Save_WithAnInvalidThreshold_IsRejectedAndStoresNothing(int threshold)
    {
        using var provider = BuildProvider();

        var result = await Alerts(provider).SaveSettingsAsync(Request(true, threshold, "ana@example.com"), "admin@example.com");

        Assert.True(result.HasError);
        Assert.Contains(StorageAlertConstants.InvalidThreshold, result.Errors);
        Assert.Null(await RowAsync());
    }

    [Fact]
    public async Task Save_WithInvalidEmails_NamesThemAndStoresNothing()
    {
        using var provider = BuildProvider();

        var result = await Alerts(provider).SaveSettingsAsync(Request(true, 85, "ana@example.com", "mala"), "admin@example.com");

        Assert.True(result.HasError);
        Assert.Contains(result.Errors, error => error.Contains("mala"));
        Assert.Null(await RowAsync());
    }

    [Fact]
    public async Task Save_TurnedOnWithoutEmails_IsRejected_ButOffWithoutEmailsIsFine()
    {
        using var provider = BuildProvider();
        var service = Alerts(provider);

        var on = await service.SaveSettingsAsync(Request(true, 85), "admin@example.com");
        var off = await service.SaveSettingsAsync(Request(false, 85), "admin@example.com");

        Assert.True(on.HasError);
        Assert.Contains(StorageAlertConstants.EmailsRequired, on.Errors);
        Assert.False(off.HasError);
    }

    [Fact]
    public async Task Save_NormalizesTheEmailsAndRemembersWhoChangedIt()
    {
        using var provider = BuildProvider();

        var result = await Alerts(provider).SaveSettingsAsync(
            Request(false, 90, " Ana@Example.com ", "ana@example.com", "luis@example.com"), "admin@example.com");

        Assert.False(result.HasError);
        Assert.Equal(["ana@example.com", "luis@example.com"], result.Response.Settings.Emails);
        Assert.Equal(90, result.Response.Settings.ThresholdPercent);
        Assert.Equal("admin@example.com", result.Response.Settings.UpdatedBy);
        Assert.NotNull(result.Response.Settings.UpdatedAt);

        var stored = await RowAsync();
        Assert.Equal(["ana@example.com", "luis@example.com"], stored!.Emails);
    }

    [Fact]
    public async Task Save_TwiceKeepsASingleRow()
    {
        using var provider = BuildProvider();
        var service = Alerts(provider);

        await service.SaveSettingsAsync(Request(false, 80, "ana@example.com"), "a@example.com");
        await service.SaveSettingsAsync(Request(false, 70, "luis@example.com"), "b@example.com");

        await using var context = CreateContext();
        var rows = await context.Set<StorageAlertSetting>().AsNoTracking().ToListAsync();
        var row = Assert.Single(rows);
        Assert.Equal(70, row.ThresholdPercent);
        Assert.Equal(["luis@example.com"], row.Emails);
        Assert.Equal("b@example.com", row.UpdatedBy);
    }

    // ── Avisar ────────────────────────────────────────────────────────

    [Fact]
    public async Task Save_WhenUsageIsAlreadyAboveTheThreshold_SendsOneMailPerPersonRightAway()
    {
        await SeedScanAsync(86.3);
        using var provider = BuildProvider();

        var result = await Alerts(provider).SaveSettingsAsync(
            Request(true, 85, "ana@example.com", "luis@example.com"), "admin@example.com");

        Assert.False(result.HasError);
        Assert.Equal(StorageAlertConstants.OutcomeSent, result.Response.Evaluation.Outcome);
        Assert.Equal(2, result.Response.Evaluation.Sent);
        Assert.Equal(86.3, result.Response.Evaluation.UsedPercent);

        Assert.Equal(["ana@example.com", "luis@example.com"], _mail.Attempts.Select(m => m.To));
        var first = _mail.Attempts[0];
        Assert.Equal("Alerta de almacenamiento: el servidor está al 86,3 % de uso", first.Subject);
        Assert.Equal(StorageAlertConstants.TemplateFile, first.Template);
        Assert.Equal("https://portal.example.com/almacenamiento", first.PortalUrl);
        Assert.Equal("86,3 %", first.Tokens["USADO"]);
        Assert.Equal("85 %", first.Tokens["UMBRAL"]);

        // Cada persona queda en "Registro de correos" y nadie ve las direcciones de las demás.
        Assert.Equal(2, _log.Entries.Count);
        Assert.All(_log.Entries, entry =>
        {
            Assert.Equal(EmailAlertTypes.StorageThreshold, entry.Alert.AlertType);
            Assert.Equal(EmailAlertStatus.Sent, entry.Status);
            Assert.Single(entry.Alert.Recipients);
        });

        var settings = result.Response.Settings;
        Assert.True(settings.AlertActive);
        Assert.NotNull(settings.LastAlertAt);
        Assert.Equal(86.3, settings.LastAlertPercent);
    }

    [Fact]
    public async Task Evaluate_WhileStillAbove_DoesNotRepeatTheAlert()
    {
        await SeedScanAsync(90);
        using var provider = BuildProvider();
        var service = Alerts(provider);
        await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");
        await SeedScanAsync(93);

        var again = await service.EvaluateAsync();
        var save = await service.SaveSettingsAsync(Request(true, 85, "ana@example.com", "luis@example.com"), "admin@example.com");

        Assert.Equal(StorageAlertConstants.OutcomeStillAbove, again.Outcome);
        Assert.Equal(StorageAlertConstants.OutcomeStillAbove, save.Response.Evaluation.Outcome);
        Assert.Single(_mail.Attempts);
    }

    [Fact]
    public async Task Evaluate_AfterDroppingBackBelow_RearmsAndAlertsAgainOnTheNextCrossing()
    {
        await SeedScanAsync(90);
        using var provider = BuildProvider();
        var service = Alerts(provider);
        await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");
        Assert.Single(_mail.Attempts);

        await SeedScanAsync(70);
        var rearmed = await service.EvaluateAsync();
        Assert.Equal(StorageAlertConstants.OutcomeRearmed, rearmed.Outcome);
        Assert.False((await service.GetSettingsAsync()).Response.AlertActive);

        await SeedScanAsync(60);
        Assert.Equal(StorageAlertConstants.OutcomeBelow, (await service.EvaluateAsync()).Outcome);

        await SeedScanAsync(92);
        var again = await service.EvaluateAsync();

        Assert.Equal(StorageAlertConstants.OutcomeSent, again.Outcome);
        Assert.Equal(2, _mail.Attempts.Count);
    }

    [Fact]
    public async Task Evaluate_AtExactlyTheThreshold_DoesNotAlert()
    {
        await SeedScanAsync(85);
        using var provider = BuildProvider();

        var result = await Alerts(provider).SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");

        Assert.Equal(StorageAlertConstants.OutcomeBelow, result.Response.Evaluation.Outcome);
        Assert.Empty(_mail.Attempts);
    }

    [Fact]
    public async Task Evaluate_WhenNobodyIsReached_IsNotMarkedAsAlerted_AndTheNextTryRetries()
    {
        await SeedScanAsync(90);
        using var provider = BuildProvider();
        var service = Alerts(provider);
        _mail.FailFor.Add("ana@example.com");

        var first = await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");

        Assert.Equal(StorageAlertConstants.OutcomeFailed, first.Response.Evaluation.Outcome);
        Assert.Equal(1, first.Response.Evaluation.Failed);
        Assert.False(first.Response.Settings.AlertActive);
        Assert.Null(first.Response.Settings.LastAlertAt);
        Assert.Equal(EmailAlertStatus.Failed, Assert.Single(_log.Entries).Status);
        Assert.False(string.IsNullOrWhiteSpace(_log.Entries[0].Error));

        _mail.FailFor.Clear();
        var retry = await service.EvaluateAsync();

        Assert.Equal(StorageAlertConstants.OutcomeSent, retry.Outcome);
        Assert.True((await service.GetSettingsAsync()).Response.AlertActive);
    }

    [Fact]
    public async Task Evaluate_WhenOnlySomeFail_CountsAsAlerted_AndLogsEachResult()
    {
        await SeedScanAsync(90);
        using var provider = BuildProvider();
        var service = Alerts(provider);
        _mail.FailFor.Add("luis@example.com");

        var result = await service.SaveSettingsAsync(Request(true, 85, "ana@example.com", "luis@example.com"), "admin@example.com");

        Assert.Equal(StorageAlertConstants.OutcomeSent, result.Response.Evaluation.Outcome);
        Assert.Equal(1, result.Response.Evaluation.Sent);
        Assert.Equal(1, result.Response.Evaluation.Failed);
        Assert.True(result.Response.Settings.AlertActive);
        Assert.Equal([EmailAlertStatus.Sent, EmailAlertStatus.Failed], _log.Entries.Select(e => e.Status));

        // Ya avisó: ni siquiera se reintenta a quien falló (se vería en el Registro de correos).
        await service.EvaluateAsync();
        Assert.Equal(2, _mail.Attempts.Count);
    }

    [Fact]
    public async Task Evaluate_WhenTheMailServiceThrows_StillCountsItAsFailed()
    {
        await SeedScanAsync(90);
        using var provider = BuildProvider();
        _mail.ThrowFor.Add("ana@example.com");

        var result = await Alerts(provider).SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");

        Assert.False(result.HasError);
        Assert.Equal(StorageAlertConstants.OutcomeFailed, result.Response.Evaluation.Outcome);
        Assert.False(result.Response.Settings.AlertActive);
    }

    [Fact]
    public async Task Evaluate_WhenOff_SendsNothingEvenIfAboveTheThreshold()
    {
        await SeedScanAsync(99);
        using var provider = BuildProvider();
        var service = Alerts(provider);

        var save = await service.SaveSettingsAsync(Request(false, 85, "ana@example.com"), "admin@example.com");
        var evaluation = await service.EvaluateAsync();

        Assert.Equal(StorageAlertConstants.OutcomeNotConfigured, save.Response.Evaluation.Outcome);
        Assert.Equal(StorageAlertConstants.OutcomeNotConfigured, evaluation.Outcome);
        Assert.Empty(_mail.Attempts);
    }

    [Fact]
    public async Task Evaluate_WithoutAnyConfigurationOrAnyScan_DoesNothing()
    {
        using var provider = BuildProvider();
        var service = Alerts(provider);

        Assert.Equal(StorageAlertConstants.OutcomeNotConfigured, (await service.EvaluateAsync()).Outcome);

        await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");
        Assert.Equal(StorageAlertConstants.OutcomeNoData, (await service.EvaluateAsync()).Outcome);
        Assert.Empty(_mail.Attempts);
    }

    [Fact]
    public async Task Evaluate_WhenTheCapacityIsUnknown_HasNothingToCompare()
    {
        await SeedScanAsync(0, unknownCapacity: true);
        using var provider = BuildProvider();

        var result = await Alerts(provider).SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");

        Assert.Equal(StorageAlertConstants.OutcomeNoData, result.Response.Evaluation.Outcome);
        Assert.Empty(_mail.Attempts);
    }

    [Fact]
    public async Task Save_ChangingTheThreshold_EvaluatesFromScratch()
    {
        await SeedScanAsync(88);
        using var provider = BuildProvider();
        var service = Alerts(provider);

        await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");
        Assert.Single(_mail.Attempts);

        var higher = await service.SaveSettingsAsync(Request(true, 90, "ana@example.com"), "admin@example.com");
        Assert.Equal(StorageAlertConstants.OutcomeBelow, higher.Response.Evaluation.Outcome);
        Assert.False(higher.Response.Settings.AlertActive);

        var lower = await service.SaveSettingsAsync(Request(true, 80, "ana@example.com"), "admin@example.com");
        Assert.Equal(StorageAlertConstants.OutcomeSent, lower.Response.Evaluation.Outcome);
        Assert.Equal(2, _mail.Attempts.Count);
    }

    [Fact]
    public async Task Save_ChangingOnlyTheEmails_DoesNotAlertAgain()
    {
        await SeedScanAsync(88);
        using var provider = BuildProvider();
        var service = Alerts(provider);

        await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");
        var more = await service.SaveSettingsAsync(Request(true, 85, "ana@example.com", "luis@example.com"), "admin@example.com");

        Assert.Equal(StorageAlertConstants.OutcomeStillAbove, more.Response.Evaluation.Outcome);
        Assert.Single(_mail.Attempts);
    }

    [Fact]
    public async Task Save_TurningItOffAndBackOn_AlertsAgainIfUsageIsStillAbove()
    {
        await SeedScanAsync(88);
        using var provider = BuildProvider();
        var service = Alerts(provider);

        await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");
        await service.SaveSettingsAsync(Request(false, 85, "ana@example.com"), "admin@example.com");
        Assert.Single(_mail.Attempts);

        var on = await service.SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");

        Assert.Equal(StorageAlertConstants.OutcomeSent, on.Response.Evaluation.Outcome);
        Assert.Equal(2, _mail.Attempts.Count);
    }

    [Fact]
    public async Task Evaluate_UsesTheSameNumberAsTheScreen_EvenWithAQuota()
    {
        const long gb = 1024L * 1024 * 1024;
        await SeedScanAsync(10, totalBytes: 9 * gb);
        using var provider = BuildProvider(new Dictionary<string, string?> { ["StorageMonitor:QuotaGb"] = "10" });

        var result = await Alerts(provider).SaveSettingsAsync(Request(true, 85, "ana@example.com"), "admin@example.com");

        var onScreen = (await provider.CreateScope().ServiceProvider.GetRequiredService<IStorageMonitorService>().GetOverviewAsync())
            .Response.Capacity.UsedPercent;
        Assert.Equal(90, onScreen);
        Assert.Equal(onScreen, result.Response.Evaluation.UsedPercent);
        Assert.Equal("90 %", _mail.Attempts[0].Tokens["USADO"]);
        Assert.Equal("Cupo configurado", _mail.Attempts[0].Tokens["FUENTE"]);
    }

    // ── Prueba ────────────────────────────────────────────────────────

    [Fact]
    public async Task SendTest_WithoutSavedEmails_Explains()
    {
        using var provider = BuildProvider();

        var result = await Alerts(provider).SendTestAsync();

        Assert.True(result.HasError);
        Assert.Contains(StorageAlertConstants.NoEmailsForTest, result.Errors);
        Assert.Empty(_mail.Attempts);
    }

    [Fact]
    public async Task SendTest_SendsToEveryEmailMarkedAsATest_AndKeepsTheAlertState()
    {
        await SeedScanAsync(50);
        using var provider = BuildProvider();
        var service = Alerts(provider);
        await service.SaveSettingsAsync(Request(true, 85, "ana@example.com", "luis@example.com"), "admin@example.com");

        var result = await service.SendTestAsync();

        Assert.False(result.HasError);
        Assert.Equal(2, result.Response.Sent);
        Assert.Equal(0, result.Response.Failed);
        Assert.Equal(["ana@example.com", "luis@example.com"], _mail.Attempts.Select(m => m.To));
        Assert.All(_mail.Attempts, mail =>
        {
            Assert.Equal("Prueba: alerta de almacenamiento", mail.Subject);
            Assert.Contains("correo de prueba", mail.Tokens["AVISO_PRUEBA"]);
            Assert.Equal("50 %", mail.Tokens["USADO"]);
        });
        Assert.All(_log.Entries, entry => Assert.Equal(EmailAlertTypes.StorageThresholdTest, entry.Alert.AlertType));

        var settings = (await service.GetSettingsAsync()).Response;
        Assert.False(settings.AlertActive);
        Assert.Null(settings.LastAlertAt);
    }

    [Fact]
    public async Task SendTest_WorksEvenBeforeTheFirstScan_AndReportsFailures()
    {
        using var provider = BuildProvider();
        var service = Alerts(provider);
        await service.SaveSettingsAsync(Request(false, 85, "ana@example.com", "luis@example.com"), "admin@example.com");
        _mail.FailFor.Add("luis@example.com");

        var result = await service.SendTestAsync();

        Assert.Equal(1, result.Response.Sent);
        Assert.Equal(1, result.Response.Failed);
        Assert.False(string.IsNullOrWhiteSpace(result.Response.Error));
        Assert.Equal("—", _mail.Attempts[0].Tokens["USADO"]);
    }

    // ── Lanzador ──────────────────────────────────────────────────────

    [Fact]
    public async Task Runner_WhenAScanEnds_ComparesTheUsageWithTheThreshold()
    {
        var folder = Directory.CreateDirectory(Path.Combine(_temp, "extra")).FullName;
        var path = Path.Combine(folder, "grande.bin");
        using (var stream = new FileStream(path, FileMode.Create))
        {
            stream.SetLength(900_000);
        }

        File.SetLastWriteTimeUtc(path, DateTime.UtcNow.AddDays(-3));

        // Cupo de ~1 MB: 900 000 bytes son casi el 84 %.
        using var provider = BuildProvider(new Dictionary<string, string?>
        {
            ["StorageMonitor:ExtraRoots:0:Key"] = "reportes",
            ["StorageMonitor:ExtraRoots:0:Label"] = "Reportes",
            ["StorageMonitor:ExtraRoots:0:Path"] = folder,
            ["StorageMonitor:QuotaGb"] = (1_000_000d / (1024 * 1024 * 1024)).ToString(System.Globalization.CultureInfo.InvariantCulture)
        });
        await Alerts(provider).SaveSettingsAsync(Request(true, 50, "ana@example.com"), "admin@example.com");
        Assert.Empty(_mail.Attempts); // aún no hay análisis

        var started = await provider.GetRequiredService<IStorageScanRunner>().RunAndWaitAsync("test", CancellationToken.None);

        Assert.NotNull(started);
        var mail = Assert.Single(_mail.Attempts);
        Assert.Equal("ana@example.com", mail.To);
        Assert.StartsWith("Alerta de almacenamiento: el servidor está al 90 %", mail.Subject);
        Assert.True((await Alerts(provider).GetSettingsAsync()).Response.AlertActive);
    }

    [Fact]
    public async Task Runner_WhenTheAlertFails_TheScanStaysCompleted()
    {
        var folder = Directory.CreateDirectory(Path.Combine(_temp, "extra")).FullName;
        File.WriteAllText(Path.Combine(folder, "a.txt"), "x");
        using var provider = BuildProvider(new Dictionary<string, string?>
        {
            ["StorageMonitor:ExtraRoots:0:Key"] = "reportes",
            ["StorageMonitor:ExtraRoots:0:Label"] = "Reportes",
            ["StorageMonitor:ExtraRoots:0:Path"] = folder
        }, throwingAlert: true);

        var started = await provider.GetRequiredService<IStorageScanRunner>().RunAndWaitAsync("test", CancellationToken.None);

        var status = (await provider.CreateScope().ServiceProvider.GetRequiredService<IStorageMonitorService>().GetStatusAsync()).Response;
        Assert.Equal(started!.ScanId, status!.ScanId);
        Assert.Equal(StorageMonitorConstants.StatusCompleted, status.Status);
    }

    // ── Dobles ────────────────────────────────────────────────────────

    private sealed record Attempt(string To, string Subject, string Template, Dictionary<string, string> Tokens, string? PortalUrl);

    private sealed class FakeMail : IMailNotificationService
    {
        public List<Attempt> Attempts { get; } = [];
        public HashSet<string> FailFor { get; } = [];
        public HashSet<string> ThrowFor { get; } = [];

        public Task<ResponseDto<string>?> SendTemplatedEmailAsync(
            string to, string subject, string templateFileName, IDictionary<string, string> tokens, string? portalUrl = null,
            byte[]? pdfAttachment = null, string? pdfAttachmentName = null, IReadOnlyCollection<string>? cc = null, string? senderEmail = null)
        {
            Attempts.Add(new Attempt(to, subject, templateFileName, new Dictionary<string, string>(tokens), portalUrl));

            if (ThrowFor.Contains(to))
            {
                throw new InvalidOperationException("Falló el servidor de correo.");
            }

            return Task.FromResult<ResponseDto<string>?>(FailFor.Contains(to)
                ? ResponseDtoHelper.CreateErrorResponseDto<string>("Graph rechazó el envío.")
                : ResponseDtoHelper.CreateSuccessResponseDto("Correo enviado exitosamente."));
        }
    }

    private sealed record LogEntry(EmailAlertSend Alert, string Status, string? Error);

    private sealed class FakeEmailLog : IEmailAlertLogService
    {
        public List<LogEntry> Entries { get; } = [];

        public Task RegisterAsync(EmailAlertSend alert, string status, string? errorMessage = null)
        {
            Entries.Add(new LogEntry(alert, status, errorMessage));
            return Task.CompletedTask;
        }

        public Task<bool> SendAndLogAsync(EmailAlertSend alert, Func<IReadOnlyList<string>, Task> send) => throw new NotSupportedException();

        public Task<bool> WasSentAsync(string alertType, int assignmentId) => throw new NotSupportedException();
    }

    private sealed class ThrowingAlertService : IStorageAlertService
    {
        public Task<ResponseDto<StorageAlertSettingsDto>> GetSettingsAsync() => throw new NotSupportedException();

        public Task<ResponseDto<StorageAlertSaveResultDto>> SaveSettingsAsync(SaveStorageAlertSettingsRequest? request, string userEmail) =>
            throw new NotSupportedException();

        public Task<ResponseDto<StorageAlertTestResultDto>> SendTestAsync() => throw new NotSupportedException();

        public Task<StorageAlertEvaluationDto> EvaluateAsync(CancellationToken cancellationToken = default) =>
            throw new InvalidOperationException("La alerta se rompió.");
    }
}
```

### 2.17 Probar el API

1. `dotnet build` y `dotnet test` (con las pruebas opcionales: 76 casos nuevos).
2. Copie `TemplateStorageAlert.html` a `AzureAd:TemplatesDir`.
3. Con un SuperUsuario, en Swagger:
   - `GET /api/StorageAlert` → `enabled: false`, `thresholdPercent: 85`, `emails: []`.
   - `PUT /api/StorageAlert` con `{ "enabled": true, "thresholdPercent": 1, "emails": ["su.correo@dominio.com"] }` → (hace falta un análisis previo, pulse **Analizar ahora** en la pantalla si no hay) el uso real es mayor que 1 %, así que `evaluation.outcome` es `"sent"` y llega el correo.
   - El mismo `PUT` otra vez → `"still-above"`: **no** llega otro correo.
   - `PUT` con `"thresholdPercent": 99` → `"below"`: ya no está en alerta.
   - `PUT` otra vez con `1` → `"sent"`: cambiar el porcentaje la evalúa de nuevo.
   - `POST /api/StorageAlert/test` → `sent: 1`, llega un correo marcado como prueba.
   - `PUT` con `"thresholdPercent": 100` → 400 «El porcentaje debe ser un número entero entre 1 y 99.»; con `enabled: true` y `emails: []` → 400 «Agregue al menos un correo…».
4. En **Registro de correos**: aparecen los envíos como «Alerta de almacenamiento» y «Prueba de alerta de almacenamiento».
5. **Deje el valor real** (por ejemplo 85 %) y apague la alerta si todavía no quiere avisos.

---

## Parte 3. Angular

Nada que instalar.

| Archivo | Acción |
|---|---|
| `src/app/features/storage-monitor/presentation/ui/storage-alert.ts` (+ `.spec.ts`) | Nuevo |
| `src/app/features/storage-monitor/presentation/storage-email-list/` (4 archivos) | Nuevo |
| `src/app/features/storage-monitor/presentation/storage-alert-modal/` (4 archivos) | Nuevo |
| `src/app/features/storage-monitor/domain/storage-monitor.models.ts` | Agregar al final |
| `src/app/features/storage-monitor/infraestructure/storage-monitor.service.ts` | Editar |
| `src/app/features/storage-monitor/application/storage-monitor.fecade.ts` | Editar |
| `src/app/features/storage-monitor/presentation/storage-board/` (`.ts`, `.html`, `.scss`) | Editar |
| `src/app/features/email-logs/domain/email-log.model.ts` | Agregar 2 etiquetas |

```text
src/app/features/storage-monitor/presentation/
├── ui/storage-alert.ts, storage-alert.spec.ts
├── storage-email-list/        (.ts .html .scss .spec.ts)
└── storage-alert-modal/       (.ts .html .scss .spec.ts)
```

> **Importante:** el selector de correos de este módulo es **propio** (`storage-email-list`) y lo único que se importa de fuera son cosas que el módulo ya usaba. No importe el selector de correos de cursos ni `@shared/utils/email-list` desde esta pantalla: en la copia donde se probó, hacerlo provocaba errores de tipos de `chart.js` (TS2322/TS2345) en otros dashboards del proyecto. Si al compilar ve esos errores, revise que no se hayan agregado esos imports.

### 3.1 `domain/storage-monitor.models.ts` (agregar al final)

Agregue **al final del archivo**, después de la última interfaz:

```ts
// ── Alerta por correo ────────────────────────────────────────────────

/** La alerta tal como se guardó: a qué porcentaje avisa y a quiénes. */
export interface StorageAlertSettings {
  enabled: boolean;
  /** Se avisa cuando el uso es MAYOR a este porcentaje (1 a 99). */
  thresholdPercent: number;
  emails: string[];
  /** true = ya se avisó y el uso sigue por encima: no se repite hasta que baje. */
  alertActive: boolean;
  lastAlertAt: string | null;
  lastAlertPercent: number | null;
  updatedAt: string | null;
  updatedBy: string | null;
}

export interface SaveStorageAlertRequest {
  enabled: boolean;
  thresholdPercent: number;
  emails: string[];
}

export type StorageAlertOutcome =
  | 'not-configured'
  | 'no-data'
  | 'below'
  | 'still-above'
  | 'sent'
  | 'failed'
  | 'rearmed';

/** Lo que pasó al comparar el uso con el umbral (al guardar sale en la respuesta). */
export interface StorageAlertEvaluation {
  outcome: StorageAlertOutcome;
  usedPercent: number | null;
  /** Correos a los que sí llegó el aviso y a los que no. */
  sent: number;
  failed: number;
}

export interface StorageAlertSaveResult {
  settings: StorageAlertSettings;
  evaluation: StorageAlertEvaluation;
}

export interface StorageAlertTestResult {
  sent: number;
  failed: number;
  error: string | null;
}
```

### 3.2 `infraestructure/storage-monitor.service.ts`

El servicio ya tiene `send()`; ahora acepta otra URL base para el controlador de la alerta. Cuatro cambios:

**Cambio 1 de 4**

**Antes:**

```ts
  LargeFilesFilter, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageFile, StorageScanStatus,
} from '../domain/storage-monitor.models';
```

**Después:**

```ts
  LargeFilesFilter, SaveStorageAlertRequest, StorageAlertSaveResult, StorageAlertSettings, StorageAlertTestResult,
  StorageHistoryPoint, StorageOrphan, StorageOverview, StorageFile, StorageScanStatus,
} from '../domain/storage-monitor.models';
```

**Cambio 2 de 4**

**Antes:**

```ts
  private readonly apiUrl = `${environment.api.baseUrl}/Storage`;
```

**Después:**

```ts
  private readonly apiUrl = `${environment.api.baseUrl}/Storage`;
  private readonly alertUrl = `${environment.api.baseUrl}/StorageAlert`;
```

**Cambio 3 de 4**

**Antes:**

```ts
  /** Nunca lanza: los errores (400, 401, 403...) llegan en errors[] para mostrarlos en pantalla. */
  private async send<T>(method: string, url: string, body?: unknown): Promise<ResponseDto<T | null>> {
```

**Después:**

```ts
  getAlertSettings(): Promise<ResponseDto<StorageAlertSettings | null>> {
    return this.send('GET', '', undefined, this.alertUrl);
  }

  saveAlertSettings(request: SaveStorageAlertRequest): Promise<ResponseDto<StorageAlertSaveResult | null>> {
    return this.send('PUT', '', request, this.alertUrl);
  }

  sendAlertTest(): Promise<ResponseDto<StorageAlertTestResult | null>> {
    return this.send('POST', '/test', undefined, this.alertUrl);
  }

  /** Nunca lanza: los errores (400, 401, 403...) llegan en errors[] para mostrarlos en pantalla. */
  private async send<T>(method: string, url: string, body?: unknown, baseUrl = this.apiUrl): Promise<ResponseDto<T | null>> {
```

**Cambio 4 de 4**

**Antes:**

```ts
        this.http.request<ResponseDto<T>>(method, `${this.apiUrl}${url}`, { body, headers })
      );
    } catch (error) {
      console.error(`Error en ${method} Storage${url}:`, error);
```

**Después:**

```ts
        this.http.request<ResponseDto<T>>(method, `${baseUrl}${url}`, { body, headers })
      );
    } catch (error) {
      console.error(`Error en ${method} ${baseUrl}${url}:`, error);
```


### 3.3 `application/storage-monitor.fecade.ts`

Dos cambios:

**Cambio 1 de 2**

**Antes:**

```ts
  LargeFilesFilter, StorageFile, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageScanStatus,
} from '../domain/storage-monitor.models';
```

**Después:**

```ts
  LargeFilesFilter, SaveStorageAlertRequest, StorageAlertSaveResult, StorageAlertSettings, StorageAlertTestResult,
  StorageFile, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageScanStatus,
} from '../domain/storage-monitor.models';
```

**Cambio 2 de 2**

**Antes:**

```ts
    return this.service.startScan();
  }
}
```

**Después:**

```ts
    return this.service.startScan();
  }

  getAlertSettings(): Promise<ResponseDto<StorageAlertSettings | null>> {
    return this.service.getAlertSettings();
  }

  saveAlertSettings(request: SaveStorageAlertRequest): Promise<ResponseDto<StorageAlertSaveResult | null>> {
    return this.service.saveAlertSettings(request);
  }

  sendAlertTest(): Promise<ResponseDto<StorageAlertTestResult | null>> {
    return this.service.sendAlertTest();
  }
}
```

### 3.4 `src/app/features/storage-monitor/presentation/ui/storage-alert.ts` (nuevo)

Las reglas del modal, sin Angular: validar el porcentaje, detectar cambios sin guardar, saber si guardar hará salir el aviso ahora, extraer correos de un texto pegado. Repiten las del API.

```ts
import { SaveStorageAlertRequest, StorageAlertEvaluation, StorageAlertSettings } from '../../domain/storage-monitor.models';
import { formatPercent } from './storage-format';

// Reglas de la alerta que usa el modal. Sin Angular: se prueban solas y repiten las del API.

export const MIN_THRESHOLD = 1;
export const MAX_THRESHOLD = 99;
export const DEFAULT_THRESHOLD = 85;
export const MAX_ALERT_EMAILS = 20;

const EMAIL_PATTERN = /[a-z0-9._%+'-]+@[a-z0-9-]+(?:\.[a-z0-9-]+)*\.[a-z]{2,}/gi;

/**
 * Los correos que hay en un texto: uno escrito, una columna de Excel o los destinatarios de Outlook
 * ("Ana Pérez <ana@dominio.com>; Luis <luis@dominio.com>"). Sin repetidos y en minúscula.
 */
export function extractEmails(text: string): string[] {
  return [...new Set((text.match(EMAIL_PATTERN) ?? []).map(email => email.toLowerCase()))];
}

/** ¿Es un porcentaje que el API acepta? Entero de 1 a 99. */
export function isValidThreshold(value: number | null): value is number {
  return value !== null && Number.isInteger(value) && value >= MIN_THRESHOLD && value <= MAX_THRESHOLD;
}

/** Lo que escribe la persona ("85", "", "abc") convertido a número; vacío o no numérico = null. */
export function parseThreshold(raw: string): number | null {
  const text = raw.trim();
  if (text === '') {
    return null;
  }

  const value = Number(text);
  return Number.isFinite(value) ? value : null;
}

export type AlertPreview = 'no-data' | 'above' | 'below';

/** Cómo quedaría el uso actual frente a ese umbral. Igual que el API: solo "mayor" cuenta. */
export function previewOf(used: number | null, threshold: number | null): AlertPreview {
  if (used === null || threshold === null) {
    return 'no-data';
  }

  return used > threshold ? 'above' : 'below';
}

export interface AlertForm {
  enabled: boolean;
  threshold: number | null;
  emails: readonly string[];
}

/** ¿Hay cambios sin guardar? */
export function isDirty(form: AlertForm, saved: StorageAlertSettings | null): boolean {
  if (!saved) {
    return false;
  }

  return (
    form.enabled !== saved.enabled ||
    form.threshold !== saved.thresholdPercent ||
    form.emails.length !== saved.emails.length ||
    form.emails.some((email, index) => email !== saved.emails[index])
  );
}

/** ¿Se puede guardar? Mismas validaciones del API (y evita el viaje si se sabe que fallaría). */
export function canSave(form: AlertForm): boolean {
  if (!isValidThreshold(form.threshold) || form.emails.length > MAX_ALERT_EMAILS) {
    return false;
  }

  return !form.enabled || form.emails.length > 0;
}

/**
 * ¿Guardar esto hace salir el aviso ahora mismo? Es la regla del API: al guardar se compara con el último
 * análisis, y una configuración nueva (se enciende o cambia el umbral) se evalúa desde cero.
 */
export function willAlertOnSave(form: AlertForm, saved: StorageAlertSettings | null, used: number | null): boolean {
  if (!form.enabled || form.emails.length === 0 || previewOf(used, form.threshold) !== 'above') {
    return false;
  }

  if (!saved) {
    return true;
  }

  return !saved.alertActive || !saved.enabled || saved.thresholdPercent !== form.threshold;
}

export function toRequest(form: AlertForm): SaveStorageAlertRequest {
  return { enabled: form.enabled, thresholdPercent: form.threshold ?? DEFAULT_THRESHOLD, emails: [...form.emails] };
}

export function emailsLabel(count: number): string {
  return `${count} ${count === 1 ? 'correo' : 'correos'}`;
}

export interface AlertToast {
  type: 'success' | 'warning';
  text: string;
}

/** Qué se le dice a la persona después de guardar, según lo que hizo el API al comparar. */
export function saveToast(evaluation: StorageAlertEvaluation): AlertToast {
  if (evaluation.outcome === 'sent') {
    const failed = evaluation.failed > 0 ? ` (a ${emailsLabel(evaluation.failed)} no se pudo enviar)` : '';
    return {
      type: evaluation.failed > 0 ? 'warning' : 'success',
      text: `Alerta guardada. El uso (${formatPercent(evaluation.usedPercent)}) ya pasa el umbral: el aviso salió a ${emailsLabel(evaluation.sent)}${failed}.`,
    };
  }

  if (evaluation.outcome === 'failed') {
    return {
      type: 'warning',
      text: 'Alerta guardada, pero no se pudo enviar el aviso. Se reintentará con el próximo análisis.',
    };
  }

  return { type: 'success', text: 'Alerta guardada.' };
}
```

### 3.5 `src/app/features/storage-monitor/presentation/ui/storage-alert.spec.ts` (nuevo, opcional)

```ts
import { StorageAlertEvaluation, StorageAlertSettings } from '../../domain/storage-monitor.models';
import {
  AlertForm, canSave, extractEmails, isDirty, isValidThreshold, parseThreshold, previewOf, saveToast, toRequest, willAlertOnSave,
} from './storage-alert';

const saved = (patch: Partial<StorageAlertSettings> = {}): StorageAlertSettings => ({
  enabled: true,
  thresholdPercent: 85,
  emails: ['ana@example.com'],
  alertActive: false,
  lastAlertAt: null,
  lastAlertPercent: null,
  updatedAt: null,
  updatedBy: null,
  ...patch,
});

const form = (patch: Partial<AlertForm> = {}): AlertForm => ({
  enabled: true,
  threshold: 85,
  emails: ['ana@example.com'],
  ...patch,
});

const evaluation = (patch: Partial<StorageAlertEvaluation>): StorageAlertEvaluation => ({
  outcome: 'below',
  usedPercent: 86.3,
  sent: 0,
  failed: 0,
  ...patch,
});

describe('storage-alert', () => {
  describe('isValidThreshold / parseThreshold', () => {
    it('acepta enteros de 1 a 99', () => {
      expect([1, 50, 99].every(isValidThreshold)).toBeTrue();
    });

    it('rechaza vacío, 0, 100, decimales y negativos', () => {
      expect([null, 0, 100, 85.5, -3].some(value => isValidThreshold(value))).toBeFalse();
    });

    it('convierte lo escrito: vacío y texto no numérico quedan en null', () => {
      expect(parseThreshold(' 85 ')).toBe(85);
      expect(parseThreshold('85.5')).toBe(85.5);
      expect(parseThreshold('')).toBeNull();
      expect(parseThreshold('abc')).toBeNull();
    });
  });

  describe('extractEmails', () => {
    it('saca los correos de cualquier texto, sin repetidos y en minúscula', () => {
      expect(extractEmails('Ana Pérez <Ana@Dominio.com>; luis@dominio.com, ana@dominio.com')).toEqual(['ana@dominio.com', 'luis@dominio.com']);
      expect(extractEmails('uno@a.co\ndos@b.co\r\ntres@c.co')).toEqual(['uno@a.co', 'dos@b.co', 'tres@c.co']);
    });

    it('un texto sin correos da una lista vacía', () => {
      expect(extractEmails('hola')).toEqual([]);
      expect(extractEmails('ana@')).toEqual([]);
      expect(extractEmails('')).toEqual([]);
    });
  });

  describe('previewOf', () => {
    it('solo "mayor" cuenta como alerta', () => {
      expect(previewOf(85.1, 85)).toBe('above');
      expect(previewOf(85, 85)).toBe('below');
      expect(previewOf(40, 85)).toBe('below');
    });

    it('sin uso o sin umbral no hay con qué comparar', () => {
      expect(previewOf(null, 85)).toBe('no-data');
      expect(previewOf(90, null)).toBe('no-data');
    });
  });

  describe('isDirty', () => {
    it('sin cambios no está sucio', () => {
      expect(isDirty(form(), saved())).toBeFalse();
    });

    it('cualquier cambio lo ensucia: encendido, umbral o correos', () => {
      expect(isDirty(form({ enabled: false }), saved())).toBeTrue();
      expect(isDirty(form({ threshold: 90 }), saved())).toBeTrue();
      expect(isDirty(form({ emails: ['ana@example.com', 'luis@example.com'] }), saved())).toBeTrue();
      expect(isDirty(form({ emails: ['otro@example.com'] }), saved())).toBeTrue();
    });

    it('aún sin lo guardado no se considera sucio', () => {
      expect(isDirty(form(), null)).toBeFalse();
    });
  });

  describe('canSave', () => {
    it('apagada se puede guardar sin correos; encendida los exige', () => {
      expect(canSave(form({ enabled: false, emails: [] }))).toBeTrue();
      expect(canSave(form({ enabled: true, emails: [] }))).toBeFalse();
    });

    it('exige un porcentaje válido y no más de 20 correos', () => {
      expect(canSave(form({ threshold: null }))).toBeFalse();
      expect(canSave(form({ threshold: 100 }))).toBeFalse();
      const many = Array.from({ length: 21 }, (_, i) => `p${i}@example.com`);
      expect(canSave(form({ emails: many }))).toBeFalse();
      expect(canSave(form({ emails: many.slice(0, 20) }))).toBeTrue();
    });
  });

  describe('willAlertOnSave (misma regla del API)', () => {
    it('avisa si ya está por encima y nunca se avisó', () => {
      expect(willAlertOnSave(form(), saved(), 90)).toBeTrue();
      expect(willAlertOnSave(form(), null, 90)).toBeTrue();
    });

    it('no avisa si no pasa el umbral, si está apagada o sin correos', () => {
      expect(willAlertOnSave(form(), saved(), 85)).toBeFalse();
      expect(willAlertOnSave(form({ enabled: false }), saved(), 99)).toBeFalse();
      expect(willAlertOnSave(form({ emails: [] }), saved(), 99)).toBeFalse();
      expect(willAlertOnSave(form(), saved(), null)).toBeFalse();
    });

    it('si ya avisó y nada cambió, no repite; si cambia el umbral o se enciende, sí', () => {
      const alerted = saved({ alertActive: true });
      expect(willAlertOnSave(form(), alerted, 90)).toBeFalse();
      expect(willAlertOnSave(form({ emails: ['ana@example.com', 'luis@example.com'] }), alerted, 90)).toBeFalse();
      expect(willAlertOnSave(form({ threshold: 80 }), alerted, 90)).toBeTrue();
      expect(willAlertOnSave(form(), saved({ alertActive: true, enabled: false }), 90)).toBeTrue();
    });
  });

  describe('toRequest', () => {
    it('copia los correos (no comparte el arreglo)', () => {
      const original = form();
      const request = toRequest(original);

      expect(request).toEqual({ enabled: true, thresholdPercent: 85, emails: ['ana@example.com'] });
      expect(request.emails).not.toBe(original.emails as string[]);
    });
  });

  describe('saveToast', () => {
    it('cuando el aviso salió lo dice con el uso y los correos', () => {
      const toast = saveToast(evaluation({ outcome: 'sent', sent: 2 }));

      expect(toast.type).toBe('success');
      expect(toast.text).toContain('86,3 %');
      expect(toast.text).toContain('2 correos');
    });

    it('si a alguno no llegó, lo advierte', () => {
      const toast = saveToast(evaluation({ outcome: 'sent', sent: 1, failed: 1 }));

      expect(toast.type).toBe('warning');
      expect(toast.text).toContain('a 1 correo no se pudo enviar');
    });

    it('si no llegó a nadie, explica que se reintenta', () => {
      const toast = saveToast(evaluation({ outcome: 'failed', failed: 2 }));

      expect(toast.type).toBe('warning');
      expect(toast.text).toContain('próximo análisis');
    });

    it('en cualquier otro caso solo confirma el guardado', () => {
      for (const outcome of ['below', 'still-above', 'not-configured', 'no-data', 'rearmed'] as const) {
        expect(saveToast(evaluation({ outcome }))).toEqual({ type: 'success', text: 'Alerta guardada.' });
      }
    });
  });
});
```

### 3.6 `storage-email-list` (nuevo)

El campo de correos con «chips». Es propio del módulo (ver el aviso de arriba). Enter, coma, punto y coma o espacio confirman un correo; pegar una lista agrega todos; sale del campo y se confirma; Escape con texto lo borra **sin cerrar el modal**; Backspace con el campo vacío quita el último.

#### 3.6.1 `src/app/features/storage-monitor/presentation/storage-email-list/storage-email-list.component.ts`

```ts
import { ChangeDetectionStrategy, Component, input, output, signal } from '@angular/core';
import { extractEmails } from '../ui/storage-alert';

/**
 * Lista de correos con "chips": se escribe o se pega uno o varios (separados por coma, punto y coma, espacio o línea)
 * y cada uno queda como una etiqueta que se quita con la X. No guarda nada: avisa el cambio con emailsChange.
 */
@Component({
  selector: 'app-storage-email-list',
  templateUrl: './storage-email-list.component.html',
  styleUrls: ['./storage-email-list.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class StorageEmailListComponent {
  readonly inputId = input.required<string>();
  readonly emails = input<readonly string[]>([]);
  readonly max = input(20);
  readonly emailsChange = output<string[]>();

  readonly text = signal('');
  readonly message = signal('');

  onInput(value: string): void {
    this.text.set(value);
    this.message.set('');
  }

  onKeydown(event: KeyboardEvent): void {
    switch (event.key) {
      case 'Enter':
      case ',':
      case ';':
      case ' ':
        // Un correo no lleva espacios ni comas: son la señal de "listo, este ya está".
        event.preventDefault();
        this.commit(this.text());
        break;
      case 'Backspace':
        if (!this.text() && this.emails().length) {
          this.remove(this.emails()[this.emails().length - 1]);
        }
        break;
      case 'Escape':
        // Con texto escrito, Escape solo lo borra: el modal no se cierra.
        if (this.text()) {
          event.preventDefault();
          this.text.set('');
          this.message.set('');
        }
        break;
    }
  }

  /** Pegar una columna de Excel o los destinatarios de Outlook agrega todos los correos de una vez. */
  onPaste(event: ClipboardEvent): void {
    event.preventDefault();
    this.commit(`${this.text()} ${event.clipboardData?.getData('text') ?? ''}`);
  }

  onBlur(): void {
    this.commit(this.text());
  }

  remove(email: string): void {
    this.emailsChange.emit(this.emails().filter(item => item !== email));
  }

  private commit(source: string): void {
    const raw = source.trim();
    if (!raw) {
      return;
    }

    const found = extractEmails(raw);
    if (found.length === 0) {
      // Se deja lo escrito para que se pueda corregir.
      this.text.set(raw);
      this.message.set(`«${raw}» no parece un correo válido.`);
      return;
    }

    const merged = [...new Set([...this.emails(), ...found])];
    if (merged.length > this.max()) {
      this.message.set(`Puede agregar hasta ${this.max()} correos.`);
      return;
    }

    this.text.set('');
    this.message.set('');
    if (merged.length !== this.emails().length) {
      this.emailsChange.emit(merged);
    }
  }
}
```

#### 3.6.2 `src/app/features/storage-monitor/presentation/storage-email-list/storage-email-list.component.html`

```html
<div class="sel" [class.is-invalid]="message()">
  <ul class="sel__chips" aria-label="Correos agregados">
    @for (email of emails(); track email) {
      <li class="sel__chip">
        <span>{{ email }}</span>
        <button type="button" class="sel__remove" [attr.aria-label]="'Quitar ' + email" (click)="remove(email)">
          <i class="fa-solid fa-xmark" aria-hidden="true"></i>
        </button>
      </li>
    }
  </ul>

  <input
    class="sel__input"
    type="text"
    inputmode="email"
    autocomplete="off"
    autocapitalize="off"
    spellcheck="false"
    [id]="inputId()"
    [attr.aria-invalid]="message() ? true : null"
    [attr.aria-describedby]="message() ? inputId() + '-message' : null"
    [placeholder]="emails().length ? 'Agregar otro correo' : 'nombre@dominio.com'"
    [value]="text()"
    (input)="onInput($any($event.target).value)"
    (keydown)="onKeydown($event)"
    (paste)="onPaste($event)"
    (blur)="onBlur()" />
</div>

@if (message()) {
  <p class="sel__message" role="alert" [id]="inputId() + '-message'">{{ message() }}</p>
}
```

#### 3.6.3 `src/app/features/storage-monitor/presentation/storage-email-list/storage-email-list.component.scss`

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;

:host {
  @include pd.pd-tokens;
  display: block;
}

.sel {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
  padding: 0.4rem 0.55rem;
  border: 1px solid var(--pd-line);
  border-radius: var(--pd-radius-sm);
  background: #fff;

  &:focus-within {
    border-color: var(--pd-gold-deep);
    box-shadow: 0 0 0 3px rgb(255 198 26 / 0.3);
  }

  &.is-invalid {
    border-color: var(--pd-bad);
  }
}

.sel__chips {
  display: contents;
  margin: 0;
  padding: 0;
  list-style: none;
}

.sel__chip {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  max-width: 100%;
  padding: 0.18rem 0.3rem 0.18rem 0.65rem;
  border-radius: 999px;
  background: var(--pd-gold-soft);
  color: var(--pd-navy);
  font-size: 0.8rem;
  font-weight: 600;

  span {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
}

.sel__remove {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 1.3rem;
  height: 1.3rem;
  border: 0;
  border-radius: 50%;
  background: transparent;
  color: var(--pd-navy);
  font-size: 0.7rem;
  cursor: pointer;

  &:hover {
    background: rgb(15 30 68 / 0.12);
  }

  &:focus-visible {
    outline: 2px solid var(--pd-navy);
    outline-offset: 1px;
  }
}

.sel__input {
  flex: 1 1 11rem;
  min-width: 8rem;
  padding: 0.3rem 0.25rem;
  border: 0;
  outline: 0;
  background: transparent;
  color: var(--pd-ink);
  font: inherit;
  font-size: 0.88rem;
}

.sel__message {
  margin: 0.4rem 0 0;
  color: var(--pd-bad);
  font-size: 0.78rem;
  font-weight: 600;
}
```

#### 3.6.4 `src/app/features/storage-monitor/presentation/storage-email-list/storage-email-list.component.spec.ts` (opcional)

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { StorageEmailListComponent } from './storage-email-list.component';

describe('StorageEmailListComponent', () => {
  let fixture: ComponentFixture<StorageEmailListComponent>;
  let emitted: string[][];

  const input = () => fixture.nativeElement.querySelector('input') as HTMLInputElement;
  const chips = () => Array.from(fixture.nativeElement.querySelectorAll('.sel__chip span')).map(el => (el as HTMLElement).textContent?.trim());
  const message = () => (fixture.nativeElement.querySelector('.sel__message') as HTMLElement | null)?.textContent?.trim() ?? '';

  function type(value: string): void {
    input().value = value;
    input().dispatchEvent(new Event('input'));
    fixture.detectChanges();
  }

  function press(key: string): KeyboardEvent {
    const event = new KeyboardEvent('keydown', { key, bubbles: true, cancelable: true });
    input().dispatchEvent(event);
    fixture.detectChanges();
    return event;
  }

  function paste(text: string): void {
    const event = new Event('paste', { bubbles: true, cancelable: true }) as ClipboardEvent;
    Object.defineProperty(event, 'clipboardData', { value: { getData: () => text } });
    input().dispatchEvent(event);
    fixture.detectChanges();
  }

  /** El padre es quien guarda la lista: aquí se simula devolviéndola por el input. */
  function create(emails: string[] = [], max = 20): void {
    emitted = [];
    fixture = TestBed.createComponent(StorageEmailListComponent);
    fixture.componentRef.setInput('inputId', 'emails');
    fixture.componentRef.setInput('emails', emails);
    fixture.componentRef.setInput('max', max);
    fixture.componentInstance.emailsChange.subscribe(list => {
      emitted.push(list);
      fixture.componentRef.setInput('emails', list);
    });
    fixture.detectChanges();
  }

  beforeEach(() => TestBed.configureTestingModule({ imports: [StorageEmailListComponent] }));

  it('muestra los correos como etiquetas', () => {
    create(['ana@example.com', 'luis@example.com']);

    expect(chips()).toEqual(['ana@example.com', 'luis@example.com']);
  });

  it('Enter, coma, punto y coma y espacio agregan el correo escrito', () => {
    for (const key of ['Enter', ',', ';', ' ']) {
      create();

      type('ana@example.com');
      const event = press(key);

      expect(event.defaultPrevented).withContext(`tecla "${key}"`).toBeTrue();
      expect(emitted).withContext(`tecla "${key}"`).toEqual([['ana@example.com']]);
    }
  });

  it('agrega en minúscula y limpia el campo', () => {
    create();

    type('Ana@Example.COM');
    press('Enter');

    expect(emitted).toEqual([['ana@example.com']]);
    expect(input().value).toBe('');
    expect(message()).toBe('');
  });

  it('pegar una lista agrega todos los correos de una vez (también los de Outlook)', () => {
    create();

    paste('Ana Pérez <ana@example.com>; Luis <luis@example.com>\nana@example.com');

    expect(emitted).toEqual([['ana@example.com', 'luis@example.com']]);
  });

  it('un texto que no es un correo se deja escrito y explica el problema', () => {
    create();

    type('ana@');
    press('Enter');

    expect(emitted).toEqual([]);
    expect(input().value).toBe('ana@');
    expect(message()).toContain('«ana@» no parece un correo válido');
    expect(input().getAttribute('aria-invalid')).toBe('true');

    type('ana@example.com');
    expect(message()).toBe('');
  });

  it('un correo repetido no se duplica ni avisa cambios', () => {
    create(['ana@example.com']);

    type('ana@example.com');
    press('Enter');

    expect(emitted).toEqual([]);
    expect(input().value).toBe('');
    expect(chips()).toEqual(['ana@example.com']);
  });

  it('respeta el máximo', () => {
    create(['a@example.com', 'b@example.com'], 2);

    type('c@example.com');
    press('Enter');

    expect(emitted).toEqual([]);
    expect(message()).toBe('Puede agregar hasta 2 correos.');
  });

  it('al salir del campo agrega lo que quedó escrito', () => {
    create();

    type('ana@example.com');
    input().dispatchEvent(new Event('blur'));

    expect(emitted).toEqual([['ana@example.com']]);
  });

  it('la X quita el correo', () => {
    create(['ana@example.com', 'luis@example.com']);

    (fixture.nativeElement.querySelector('[aria-label="Quitar ana@example.com"]') as HTMLButtonElement).click();

    expect(emitted).toEqual([['luis@example.com']]);
  });

  it('Retroceso con el campo vacío quita el último; con texto no quita nada', () => {
    create(['ana@example.com', 'luis@example.com']);

    type('x');
    press('Backspace');
    expect(emitted).toEqual([]);

    type('');
    press('Backspace');
    expect(emitted).toEqual([['ana@example.com']]);
  });

  it('Escape con texto solo lo borra y marca el evento como atendido (el modal no se cierra)', () => {
    create();

    type('ana@');
    const withText = press('Escape');
    expect(withText.defaultPrevented).toBeTrue();
    expect(input().value).toBe('');

    const empty = press('Escape');
    expect(empty.defaultPrevented).toBeFalse();
  });
});
```

### 3.7 `storage-alert-modal` (nuevo)

El modal: el uso actual contra el porcentaje, el interruptor, el porcentaje (número + deslizador), los correos, el estado («Ya se avisó el…», «Todavía no se ha enviado ningún aviso») y los botones **Enviar correo de prueba**, **Cancelar** y **Guardar**. Un clic fuera del cuadro lo cierra solo si no hay cambios sin guardar; Escape lo cierra (salvo cuando está borrando el texto del campo de correos).

#### 3.7.1 `src/app/features/storage-monitor/presentation/storage-alert-modal/storage-alert-modal.component.ts`

```ts
import { DatePipe } from '@angular/common';
import {
  ChangeDetectionStrategy, Component, ElementRef, HostListener, computed, effect, inject, input, output, signal, untracked, viewChild,
} from '@angular/core';
import { NotificationService } from '@shared/services/notification.service';
import { StorageMonitorFacade } from '../../application/storage-monitor.fecade';
import { StorageAlertSettings } from '../../domain/storage-monitor.models';
import {
  AlertForm, DEFAULT_THRESHOLD, MAX_ALERT_EMAILS, MAX_THRESHOLD, MIN_THRESHOLD, canSave, emailsLabel, isDirty, isValidThreshold,
  parseThreshold, previewOf, saveToast, toRequest, willAlertOnSave,
} from '../ui/storage-alert';
import { formatPercent } from '../ui/storage-format';
import { StorageEmailListComponent } from '../storage-email-list/storage-email-list.component';

type LoadState = 'idle' | 'loading' | 'ready' | 'error';

/**
 * Modal "Alerta": a qué porcentaje de uso se avisa y a qué correos. Se avisa una sola vez al pasar del porcentaje.
 * El uso que se compara es el mismo que muestra la pantalla (llega en "usedPercent").
 */
@Component({
  selector: 'app-storage-alert-modal',
  imports: [DatePipe, StorageEmailListComponent],
  templateUrl: './storage-alert-modal.component.html',
  styleUrls: ['./storage-alert-modal.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class StorageAlertModalComponent {
  private readonly facade = inject(StorageMonitorFacade);
  private readonly notifications = inject(NotificationService);
  private readonly dialog = viewChild<ElementRef<HTMLElement>>('dialog');

  readonly open = input(false);
  /** Uso actual (%) tal como lo muestra la pantalla; nulo si todavía no hay análisis o no se conoce la capacidad. */
  readonly usedPercent = input<number | null>(null);
  readonly close = output<void>();
  readonly saved = output<StorageAlertSettings>();

  protected readonly percent = formatPercent;
  protected readonly min = MIN_THRESHOLD;
  protected readonly max = MAX_THRESHOLD;
  protected readonly maxEmails = MAX_ALERT_EMAILS;
  protected readonly emailsLabel = emailsLabel;

  readonly load = signal<LoadState>('idle');
  readonly loadError = signal('');
  /** Lo que hay guardado en el servidor. */
  readonly settings = signal<StorageAlertSettings | null>(null);

  // El formulario
  readonly enabled = signal(false);
  /** null = el campo está vacío o no es un número. */
  readonly threshold = signal<number | null>(DEFAULT_THRESHOLD);
  readonly emails = signal<readonly string[]>([]);

  readonly saving = signal(false);
  readonly testing = signal(false);
  readonly formErrors = signal<readonly string[]>([]);

  private readonly form = computed<AlertForm>(() => ({ enabled: this.enabled(), threshold: this.threshold(), emails: this.emails() }));

  readonly thresholdValid = computed(() => isValidThreshold(this.threshold()));
  /** El control deslizante solo entiende 1-99: el campo puede estar vacío o fuera de rango mientras se escribe. */
  readonly rangeValue = computed(() => Math.min(MAX_THRESHOLD, Math.max(MIN_THRESHOLD, Math.round(this.threshold() ?? DEFAULT_THRESHOLD))));
  readonly dirty = computed(() => isDirty(this.form(), this.settings()));
  readonly preview = computed(() => previewOf(this.usedPercent(), this.thresholdValid() ? this.threshold() : null));
  readonly willAlert = computed(() => willAlertOnSave(this.form(), this.settings(), this.usedPercent()));
  /** Guardar sin cambios también sirve: vuelve a comparar con el último análisis (p. ej. para reintentar un aviso que no salió). */
  readonly canSave = computed(() => this.load() === 'ready' && !this.saving() && canSave(this.form()));
  /** La prueba va a los correos GUARDADOS: con cambios sin guardar se pide guardar primero. */
  readonly canTest = computed(
    () => this.load() === 'ready' && !this.dirty() && !this.testing() && !this.saving() && (this.settings()?.emails.length ?? 0) > 0,
  );

  constructor() {
    effect(() => {
      if (this.open()) {
        untracked(() => void this.reload());
      } else {
        untracked(() => this.reset());
      }
    });

    // Al abrir, el foco pasa al cuadro: Escape y Tab funcionan sin tener que hacer clic antes.
    effect(() => {
      this.dialog()?.nativeElement.focus();
    });
  }

  @HostListener('document:keydown.escape', ['$event'])
  onEscape(event: Event): void {
    // El buscador de correos ya atiende Escape cuando tiene texto: en ese caso el modal no se cierra.
    if (this.open() && !event.defaultPrevented) {
      this.close.emit();
    }
  }

  /** Un clic fuera cierra solo si no se pierde nada: con cambios sin guardar hay que usar Cancelar o la X. */
  onBackdropClick(event: MouseEvent): void {
    if ((event.target as HTMLElement).classList.contains('sa-backdrop') && !this.dirty()) {
      this.close.emit();
    }
  }

  setThreshold(raw: string): void {
    this.threshold.set(parseThreshold(raw));
  }

  async reload(): Promise<void> {
    this.load.set('loading');
    this.loadError.set('');
    this.formErrors.set([]);

    const result = await this.facade.getAlertSettings();
    if (result.hasError || !result.response) {
      this.loadError.set(result.errors.join(' ') || 'No se pudo cargar la alerta.');
      this.load.set('error');
      return;
    }

    this.apply(result.response);
    this.load.set('ready');
  }

  async save(): Promise<void> {
    if (!this.canSave()) {
      return;
    }

    this.saving.set(true);
    this.formErrors.set([]);
    const result = await this.facade.saveAlertSettings(toRequest(this.form()));
    this.saving.set(false);

    if (result.hasError || !result.response) {
      this.formErrors.set(result.errors.length ? result.errors : ['No se pudo guardar la alerta.']);
      return;
    }

    const toast = saveToast(result.response.evaluation);
    this.notifications.show(toast.type, toast.text);
    this.saved.emit(result.response.settings);
    this.close.emit();
  }

  async sendTest(): Promise<void> {
    if (!this.canTest()) {
      return;
    }

    this.testing.set(true);
    const result = await this.facade.sendAlertTest();
    this.testing.set(false);

    if (result.hasError || !result.response) {
      this.notifications.show('error', result.errors.join(' ') || 'No se pudo enviar el correo de prueba.');
      return;
    }

    const { sent, failed, error } = result.response;
    if (failed > 0) {
      this.notifications.show('warning', `Prueba: llegó a ${emailsLabel(sent)} y falló en ${emailsLabel(failed)}${error ? ` (${error})` : ''}.`);
    } else {
      this.notifications.show('success', `Correo de prueba enviado a ${emailsLabel(sent)}.`);
    }
  }

  private apply(settings: StorageAlertSettings): void {
    this.settings.set(settings);
    this.enabled.set(settings.enabled);
    this.threshold.set(settings.thresholdPercent);
    this.emails.set(settings.emails);
  }

  private reset(): void {
    this.load.set('idle');
    this.settings.set(null);
    this.formErrors.set([]);
    this.saving.set(false);
    this.testing.set(false);
  }
}
```

#### 3.7.2 `src/app/features/storage-monitor/presentation/storage-alert-modal/storage-alert-modal.component.html`

```html
@if (open()) {
  <div class="sa-backdrop" (click)="onBackdropClick($event)">
    <div #dialog class="sa" role="dialog" aria-modal="true" aria-labelledby="sa-title" tabindex="-1">
      <header class="sa__head">
        <div class="sa__title-wrap">
          <span class="sa__icon"><i class="fa-solid fa-bell" aria-hidden="true"></i></span>
          <div>
            <h3 id="sa-title" class="sa__title">Alerta de almacenamiento</h3>
            <p class="sa__subtitle">Avisa por correo cuando el uso del disco pasa de un porcentaje.</p>
          </div>
        </div>
        <button type="button" class="sa__close" aria-label="Cerrar" (click)="close.emit()">
          <i class="fa-solid fa-xmark" aria-hidden="true"></i>
        </button>
      </header>

      <div class="sa__body">
        @switch (load()) {
          @case ('error') {
            <div class="sa__state" role="alert">
              <i class="fa-solid fa-circle-exclamation sa__state-icon" aria-hidden="true"></i>
              <p>{{ loadError() }}</p>
              <button type="button" class="sa-btn sa-btn--gold" (click)="reload()">Reintentar</button>
            </div>
          }

          @case ('ready') {
            <!-- ── Uso actual frente al umbral ───────────────────────── -->
            <section class="sa-now" aria-labelledby="sa-now-title">
              <h4 id="sa-now-title" class="sa-section">Uso actual</h4>

              @if (usedPercent() !== null) {
                <div class="sa-meter" role="img"
                  [attr.aria-label]="'Uso actual ' + percent(usedPercent()) + (thresholdValid() ? ', alerta al ' + threshold() + ' %' : '')">
                  <span class="sa-meter__fill" [class.is-above]="preview() === 'above'" [style.width.%]="usedPercent()"></span>
                  @if (thresholdValid()) {
                    <span class="sa-meter__mark" [style.left.%]="threshold()"></span>
                  }
                </div>

                <p class="sa-now__text">
                  <strong>{{ percent(usedPercent()) }}</strong> usado.
                  @if (preview() === 'above') {
                    <span class="sa-tag sa-tag--above"><i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i> Con {{ threshold() }} % ya estaría en alerta</span>
                  } @else if (preview() === 'below') {
                    <span class="sa-tag"><i class="fa-solid fa-circle-check" aria-hidden="true"></i> Por debajo de {{ threshold() }} %</span>
                  }
                </p>
              } @else {
                <p class="sa-now__text">
                  Todavía no hay un análisis con la capacidad del disco. Pulse <strong>Analizar ahora</strong> en la pantalla para ver el uso actual.
                </p>
              }
            </section>

            <!-- ── Encendido ─────────────────────────────────────────── -->
            <label class="sa-switch" for="sa-enabled">
              <input id="sa-enabled" type="checkbox" role="switch" [checked]="enabled()"
                (change)="enabled.set($any($event.target).checked)" />
              <span class="sa-switch__track" aria-hidden="true"></span>
              <span class="sa-switch__text">
                <strong>Enviar la alerta por correo</strong>
                <small>{{ enabled() ? 'Activada' : 'Apagada: no sale ningún correo.' }}</small>
              </span>
            </label>

            <!-- ── Porcentaje ────────────────────────────────────────── -->
            <div class="sa-field">
              <label class="sa-label" for="sa-threshold">Avisar cuando el uso pase de</label>
              <div class="sa-threshold">
                <input class="sa-range" type="range" [min]="min" [max]="max" step="1" aria-label="Porcentaje de uso (deslizador)"
                  [value]="rangeValue()" (input)="setThreshold($any($event.target).value)" />
                <div class="sa-number" [class.is-invalid]="!thresholdValid()">
                  <input id="sa-threshold" type="number" inputmode="numeric" step="1" [min]="min" [max]="max"
                    [attr.aria-invalid]="!thresholdValid()" aria-describedby="sa-threshold-help"
                    [value]="threshold() ?? ''" (input)="setThreshold($any($event.target).value)" />
                  <span aria-hidden="true">%</span>
                </div>
              </div>
              @if (!thresholdValid()) {
                <p class="sa-error" role="alert">Escriba un número entero entre {{ min }} y {{ max }}.</p>
              }
              <p id="sa-threshold-help" class="sa-help">Se avisa cuando el uso es <strong>mayor</strong> a este valor.</p>
            </div>

            <!-- ── Correos ───────────────────────────────────────────── -->
            <div class="sa-field">
              <label class="sa-label" for="sa-emails">Correos que reciben la alerta</label>
              <app-storage-email-list inputId="sa-emails" [max]="maxEmails" [emails]="emails()" (emailsChange)="emails.set($event)" />
              @if (enabled() && emails().length === 0) {
                <p class="sa-error" role="alert">Agregue al menos un correo para activar la alerta.</p>
              } @else {
                <p class="sa-help">Escriba o pegue uno o varios (hasta {{ maxEmails }}). Cada persona recibe su propio correo.</p>
              }
            </div>

            <!-- ── Estado ────────────────────────────────────────────── -->
            @if (settings(); as current) {
              <p class="sa-state" aria-live="polite">
                <i class="fa-solid fa-clock-rotate-left" aria-hidden="true"></i>
                <span>
                  @if (current.alertActive) {
                    Ya se avisó el {{ current.lastAlertAt | date: 'dd/MM/yyyy HH:mm' }}{{ current.lastAlertPercent !== null ? ' (al ' + percent(current.lastAlertPercent) + ')' : '' }}.
                    No se repite mientras siga por encima; vuelve a avisar solo si baja y lo pasa otra vez.
                  } @else if (current.lastAlertAt) {
                    Último aviso: {{ current.lastAlertAt | date: 'dd/MM/yyyy HH:mm' }}{{ current.lastAlertPercent !== null ? ' (al ' + percent(current.lastAlertPercent) + ')' : '' }}.
                    Está lista para avisar la próxima vez que pase del porcentaje.
                  } @else {
                    Todavía no se ha enviado ningún aviso.
                  }
                </span>
              </p>
            }

            @if (willAlert()) {
              <div class="sa-notice" role="status">
                <i class="fa-solid fa-paper-plane" aria-hidden="true"></i>
                <p>Con estos datos el uso ya está por encima: <strong>al guardar, el aviso sale ahora</strong> a {{ emailsLabel(emails().length) }}.</p>
              </div>
            }

            @for (error of formErrors(); track error) {
              <div class="sa-notice sa-notice--error" role="alert">
                <i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i>
                <p>{{ error }}</p>
              </div>
            }

            <ul class="sa-how">
              <li>Se compara después de cada análisis (el de la noche y «Analizar ahora») y al guardar.</li>
              <li>Avisa <strong>una sola vez</strong> al pasar del porcentaje. Si el envío falla para todos, se reintenta en el siguiente análisis.</li>
              <li>Cada aviso queda en «Registro de correos».</li>
            </ul>
          }

          @default {
            <div class="sa__state" role="status">
              <div class="spinner-border" aria-hidden="true"></div>
              <p>Cargando la alerta…</p>
            </div>
          }
        }
      </div>

      <footer class="sa__foot">
        <button type="button" class="sa-btn" [disabled]="!canTest()" (click)="sendTest()"
          [attr.title]="dirty() ? 'Guarde los cambios para probar con los correos nuevos.' : null">
          <i class="fa-solid fa-paper-plane" aria-hidden="true"></i> {{ testing() ? 'Enviando…' : 'Enviar correo de prueba' }}
        </button>
        <span class="sa__spacer"></span>
        <button type="button" class="sa-btn" (click)="close.emit()">Cancelar</button>
        <button type="button" class="sa-btn sa-btn--gold" [disabled]="!canSave()" (click)="save()">
          {{ saving() ? 'Guardando…' : 'Guardar' }}
        </button>
      </footer>
    </div>
  </div>
}
```

#### 3.7.3 `src/app/features/storage-monitor/presentation/storage-alert-modal/storage-alert-modal.component.scss`

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;

:host {
  @include pd.pd-tokens;
  font-family: 'Montserrat', 'Segoe UI', sans-serif;
  color: var(--pd-ink);
}

// ── Contenedor ───────────────────────────────────────────────────────
.sa-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1050;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  background: rgb(15 30 68 / 0.5);
  backdrop-filter: blur(4px);

  @media (max-width: 640px) {
    padding: 0;
  }
}

.sa {
  display: flex;
  flex-direction: column;
  width: 100%;
  max-width: 640px;
  max-height: 92vh;
  overflow: hidden;
  border-radius: var(--pd-radius);
  background: var(--pd-surface);
  box-shadow: var(--pd-shadow);

  &:focus {
    outline: none;
  }

  @media (max-width: 640px) {
    max-width: none;
    height: 100%;
    max-height: none;
    border-radius: 0;
  }
}

.sa__head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.15rem 1.4rem;
  border-bottom: 1px solid var(--pd-line);
}

.sa__title-wrap {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-width: 0;
}

.sa__icon {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 2.5rem;
  height: 2.5rem;
  border-radius: var(--pd-radius-sm);
  background: var(--pd-gold-soft);
  color: var(--pd-navy);
}

.sa__title {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 800;
  color: var(--pd-navy);
}

.sa__subtitle {
  margin: 0.1rem 0 0;
  color: var(--pd-muted);
  font-size: 0.82rem;
}

.sa__close {
  flex-shrink: 0;
  border: 0;
  background: transparent;
  color: var(--pd-muted);
  font-size: 1.25rem;
  line-height: 1;
  cursor: pointer;

  &:hover {
    color: var(--pd-navy);
  }

  &:focus-visible {
    outline: 2px solid var(--pd-navy);
    outline-offset: 2px;
  }
}

.sa__body {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 1.15rem;
  min-height: 0;
  overflow-y: auto;
  padding: 1.25rem 1.4rem;
}

.sa__foot {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.55rem;
  padding: 0.85rem 1.4rem;
  border-top: 1px solid var(--pd-line);
}

.sa__spacer {
  flex: 1 1 0;
}

// En el celular los botones se reparten el ancho: la prueba arriba, Cancelar y Guardar abajo.
@media (max-width: 640px) {
  .sa__foot .sa-btn {
    flex: 1 1 auto;
    justify-content: center;
  }

  .sa__spacer {
    display: none;
  }
}

.sa__state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  padding: 2rem 1rem;
  color: var(--pd-muted);
  text-align: center;
}

.sa__state-icon {
  color: var(--pd-bad);
  font-size: 2rem;
}

// ── Botones (mismos de la pantalla) ──────────────────────────────────
.sa-btn {
  @include pd.pd-btn-outline;
  padding: 0.55rem 1rem;
  font-size: 0.82rem;
  white-space: nowrap;

  &--gold {
    @include pd.pd-btn-gold;
    padding: 0.55rem 1.2rem;
    font-size: 0.85rem;
  }

  &:disabled {
    opacity: 0.55;
    cursor: not-allowed;
  }
}

// ── Uso actual ───────────────────────────────────────────────────────
.sa-section {
  margin: 0 0 0.55rem;
  color: var(--pd-navy);
  font-size: 0.82rem;
  font-weight: 800;
  letter-spacing: 0.02em;
  text-transform: uppercase;
}

.sa-now {
  padding: 0.95rem 1rem;
  border: 1px solid var(--pd-line);
  border-radius: var(--pd-radius-sm);
  background: #fbfcff;
}

.sa-meter {
  position: relative;
  height: 0.9rem;
  border-radius: 999px;
  background: #eef2fa;

  &__fill {
    display: block;
    height: 100%;
    max-width: 100%;
    border-radius: 999px;
    background: var(--pd-gold);
    transition: width 0.4s var(--pd-ease);

    &.is-above {
      background: var(--pd-gold-deep);
    }
  }

  // La marca del umbral: se mueve mientras se cambia el porcentaje.
  &__mark {
    position: absolute;
    top: -0.3rem;
    bottom: -0.3rem;
    width: 3px;
    margin-left: -1.5px;
    border-radius: 2px;
    background: var(--pd-navy);
    transition: left 0.15s ease;
  }
}

.sa-now__text {
  margin: 0.7rem 0 0;
  font-size: 0.85rem;
  line-height: 1.5;
}

.sa-tag {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  margin-left: 0.35rem;
  padding: 0.12rem 0.6rem;
  border-radius: 999px;
  background: #eef2fa;
  color: var(--pd-navy-2);
  font-size: 0.76rem;
  font-weight: 700;

  &--above {
    background: var(--pd-gold-soft);
    color: #8a5a00;
  }
}

// ── Encendido ────────────────────────────────────────────────────────
.sa-switch {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.8rem;
  cursor: pointer;

  input {
    position: absolute;
    opacity: 0;
    width: 1px;
    height: 1px;
  }

  &__track {
    position: relative;
    flex-shrink: 0;
    width: 2.7rem;
    height: 1.5rem;
    border-radius: 999px;
    background: #c5ccdb;
    transition: background-color 0.18s ease;

    &::after {
      content: '';
      position: absolute;
      top: 0.2rem;
      left: 0.2rem;
      width: 1.1rem;
      height: 1.1rem;
      border-radius: 50%;
      background: #fff;
      box-shadow: 0 1px 3px rgb(15 30 68 / 0.3);
      transition: transform 0.18s ease;
    }
  }

  input:checked + &__track {
    background: var(--pd-gold-deep);

    &::after {
      transform: translateX(1.2rem);
    }
  }

  input:focus-visible + &__track {
    outline: 2px solid var(--pd-navy);
    outline-offset: 2px;
  }

  &__text {
    display: flex;
    flex-direction: column;
    font-size: 0.9rem;

    small {
      color: var(--pd-muted);
      font-size: 0.78rem;
    }
  }
}

// ── Campos ───────────────────────────────────────────────────────────
.sa-field {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
}

.sa-label {
  color: var(--pd-navy);
  font-size: 0.85rem;
  font-weight: 700;
}

.sa-help,
.sa-error {
  margin: 0;
  font-size: 0.78rem;
}

.sa-help {
  color: var(--pd-muted);
}

.sa-error {
  color: var(--pd-bad);
  font-weight: 600;
}

.sa-threshold {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.sa-range {
  flex: 1 1 auto;
  min-width: 0;
  accent-color: var(--pd-gold-deep);
  cursor: pointer;
}

.sa-number {
  display: flex;
  flex: 0 0 auto;
  align-items: center;
  gap: 0.35rem;
  padding: 0.3rem 0.75rem;
  border: 1px solid var(--pd-line);
  border-radius: var(--pd-radius-sm);
  background: #fff;
  font-weight: 700;

  &:focus-within {
    border-color: var(--pd-gold-deep);
    box-shadow: 0 0 0 3px rgb(255 198 26 / 0.3);
  }

  &.is-invalid {
    border-color: var(--pd-bad);
  }

  input {
    width: 3.4rem;
    border: 0;
    outline: 0;
    background: transparent;
    color: var(--pd-navy);
    font: inherit;
    font-size: 1.05rem;
    text-align: right;
    appearance: textfield;

    &::-webkit-inner-spin-button,
    &::-webkit-outer-spin-button {
      appearance: none;
      margin: 0;
    }
  }

  span {
    color: var(--pd-muted);
  }
}

// ── Estado y avisos ──────────────────────────────────────────────────
.sa-state {
  display: flex;
  align-items: flex-start;
  gap: 0.55rem;
  margin: 0;
  color: var(--pd-muted);
  font-size: 0.8rem;
  line-height: 1.5;

  i {
    margin-top: 0.15rem;
    color: var(--pd-gold-deep);
  }
}

.sa-notice {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  padding: 0.7rem 0.9rem;
  border-radius: var(--pd-radius-sm);
  background: var(--pd-gold-soft);
  color: #6b4700;
  font-size: 0.82rem;

  p {
    margin: 0;
  }

  i {
    margin-top: 0.15rem;
  }

  &--error {
    background: #fdecec;
    color: #9b1c1c;
  }
}

.sa-how {
  margin: 0;
  padding-left: 1.1rem;
  color: var(--pd-muted);
  font-size: 0.78rem;
  line-height: 1.55;
}

@media (prefers-reduced-motion: reduce) {
  .sa-meter__fill,
  .sa-meter__mark,
  .sa-switch__track,
  .sa-switch__track::after {
    transition: none;
  }
}
```

#### 3.7.4 `src/app/features/storage-monitor/presentation/storage-alert-modal/storage-alert-modal.component.spec.ts` (opcional)

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ResponseDto } from '@shared/entities/general/request-dto';
import { NotificationService } from '@shared/services/notification.service';
import { StorageMonitorFacade } from '../../application/storage-monitor.fecade';
import {
  StorageAlertEvaluation, StorageAlertSaveResult, StorageAlertSettings, StorageAlertTestResult,
} from '../../domain/storage-monitor.models';
import { StorageAlertModalComponent } from './storage-alert-modal.component';

const settings = (patch: Partial<StorageAlertSettings> = {}): StorageAlertSettings => ({
  enabled: true,
  thresholdPercent: 85,
  emails: ['ana@example.com', 'luis@example.com'],
  alertActive: false,
  lastAlertAt: null,
  lastAlertPercent: null,
  updatedAt: null,
  updatedBy: null,
  ...patch,
});

const ok = <T>(response: T): ResponseDto<T | null> => ({ hasError: false, errors: [], response });
const fail = <T>(...errors: string[]): ResponseDto<T | null> => ({ hasError: true, errors, response: null });
const evaluation = (patch: Partial<StorageAlertEvaluation> = {}): StorageAlertEvaluation => ({
  outcome: 'below', usedPercent: 72.4, sent: 0, failed: 0, ...patch,
});

describe('StorageAlertModalComponent', () => {
  let fixture: ComponentFixture<StorageAlertModalComponent>;
  let facade: jasmine.SpyObj<StorageMonitorFacade>;
  let notifications: jasmine.SpyObj<NotificationService>;
  let closed: number;
  let savedWith: StorageAlertSettings[];

  const root = () => fixture.nativeElement as HTMLElement;
  const q = <T extends HTMLElement>(selector: string) => root().querySelector(selector) as T | null;
  const text = () => root().textContent?.replace(/\s+/g, ' ') ?? '';
  const numberInput = () => q<HTMLInputElement>('#sa-threshold')!;
  const saveButton = () => Array.from(root().querySelectorAll('button')).find(b => b.textContent?.includes('Guardar')) as HTMLButtonElement;
  const testButton = () => Array.from(root().querySelectorAll('button')).find(b => b.textContent?.includes('correo de prueba')) as HTMLButtonElement;
  const chips = () => Array.from(root().querySelectorAll('.sel__chip span')).map(el => el.textContent?.trim());

  async function settle(): Promise<void> {
    await fixture.whenStable();
    fixture.detectChanges();
    await fixture.whenStable();
    fixture.detectChanges();
  }

  async function create(options: { used?: number | null; open?: boolean } = {}): Promise<void> {
    closed = 0;
    savedWith = [];
    fixture = TestBed.createComponent(StorageAlertModalComponent);
    fixture.componentRef.setInput('open', options.open ?? true);
    fixture.componentRef.setInput('usedPercent', options.used === undefined ? 72.4 : options.used);
    fixture.componentInstance.close.subscribe(() => closed++);
    fixture.componentInstance.saved.subscribe(value => savedWith.push(value));
    fixture.detectChanges();
    await settle();
  }

  async function type(value: string): Promise<void> {
    numberInput().value = value;
    numberInput().dispatchEvent(new Event('input'));
    await settle();
  }

  beforeEach(() => {
    facade = jasmine.createSpyObj<StorageMonitorFacade>('StorageMonitorFacade', ['getAlertSettings', 'saveAlertSettings', 'sendAlertTest']);
    notifications = jasmine.createSpyObj<NotificationService>('NotificationService', ['show']);
    facade.getAlertSettings.and.resolveTo(ok(settings()));

    TestBed.configureTestingModule({
      imports: [StorageAlertModalComponent],
      providers: [
        { provide: StorageMonitorFacade, useValue: facade },
        { provide: NotificationService, useValue: notifications },
      ],
    });
  });

  it('cerrado no dibuja nada ni pide datos', async () => {
    await create({ open: false });

    expect(q('.sa')).toBeNull();
    expect(facade.getAlertSettings).not.toHaveBeenCalled();
  });

  it('al abrir carga lo guardado y lo muestra', async () => {
    facade.getAlertSettings.and.resolveTo(ok(settings({ thresholdPercent: 90 })));
    await create();

    expect(facade.getAlertSettings).toHaveBeenCalledTimes(1);
    expect(numberInput().value).toBe('90');
    expect(q<HTMLInputElement>('#sa-enabled')!.checked).toBeTrue();
    expect(chips()).toEqual(['ana@example.com', 'luis@example.com']);
    expect(text()).toContain('Todavía no se ha enviado ningún aviso');
  });

  it('si no carga, lo dice y Reintentar vuelve a pedirlo', async () => {
    facade.getAlertSettings.and.resolveTo(fail('No tienes acceso a esta pantalla.'));
    await create();

    expect(text()).toContain('No tienes acceso a esta pantalla.');
    expect(saveButton().disabled).toBeTrue();

    facade.getAlertSettings.and.resolveTo(ok(settings()));
    (Array.from(root().querySelectorAll('button')).find(b => b.textContent?.includes('Reintentar')) as HTMLButtonElement).click();
    await settle();

    expect(facade.getAlertSettings).toHaveBeenCalledTimes(2);
    expect(numberInput().value).toBe('85');
  });

  describe('uso actual frente al umbral', () => {
    it('por debajo: lo dice y dibuja la marca del umbral', async () => {
      await create({ used: 72.4 });

      expect(text()).toContain('72,4 % usado');
      expect(text()).toContain('Por debajo de 85 %');
      expect(q<HTMLElement>('.sa-meter__mark')!.style.left).toBe('85%');
      expect(q<HTMLElement>('.sa-meter__fill')!.style.width).toBe('72.4%');
    });

    it('al bajar el umbral por debajo del uso avisa que ya estaría en alerta (en vivo)', async () => {
      await create({ used: 72.4 });

      await type('70');

      expect(text()).toContain('Con 70 % ya estaría en alerta');
      expect(q<HTMLElement>('.sa-meter__mark')!.style.left).toBe('70%');
    });

    it('igual al umbral no es alerta', async () => {
      await create({ used: 85 });

      expect(text()).toContain('Por debajo de 85 %');
    });

    it('sin análisis explica cómo obtener el uso', async () => {
      await create({ used: null });

      expect(q('.sa-meter')).toBeNull();
      expect(text()).toContain('Pulse Analizar ahora');
    });
  });

  describe('validaciones', () => {
    it('un porcentaje vacío, 0, 100 o con decimales no deja guardar y lo explica', async () => {
      await create();

      for (const value of ['', '0', '100', '85.5']) {
        await type(value);
        expect(saveButton().disabled).withContext(`valor "${value}"`).toBeTrue();
        expect(text()).withContext(`valor "${value}"`).toContain('Escriba un número entero entre 1 y 99');
      }

      await type('90');
      expect(saveButton().disabled).toBeFalse();
    });

    it('encendida sin correos no deja guardar; apagada sí', async () => {
      facade.getAlertSettings.and.resolveTo(ok(settings({ emails: [], enabled: false })));
      await create();

      expect(saveButton().disabled).toBeFalse();

      const toggle = q<HTMLInputElement>('#sa-enabled')!;
      toggle.checked = true;
      toggle.dispatchEvent(new Event('change'));
      await settle();

      expect(saveButton().disabled).toBeTrue();
      expect(text()).toContain('Agregue al menos un correo para activar la alerta');
    });

    it('el deslizador y el número están sincronizados', async () => {
      await create();

      const range = q<HTMLInputElement>('.sa-range')!;
      range.value = '60';
      range.dispatchEvent(new Event('input'));
      await settle();

      expect(numberInput().value).toBe('60');
    });
  });

  describe('guardar', () => {
    it('envía lo que hay en el formulario, avisa y cierra', async () => {
      const saved = settings({ thresholdPercent: 80, emails: ['ana@example.com'] });
      const result: StorageAlertSaveResult = { settings: saved, evaluation: evaluation() };
      facade.saveAlertSettings.and.resolveTo(ok(result));
      await create();

      await type('80');
      (root().querySelector('[aria-label="Quitar luis@example.com"]') as HTMLButtonElement).click();
      await settle();
      saveButton().click();
      await settle();

      expect(facade.saveAlertSettings).toHaveBeenCalledOnceWith({ enabled: true, thresholdPercent: 80, emails: ['ana@example.com'] });
      expect(notifications.show).toHaveBeenCalledOnceWith('success', 'Alerta guardada.');
      expect(savedWith).toEqual([saved]);
      expect(closed).toBe(1);
    });

    it('si el aviso salió al guardar, lo dice con el uso y los correos', async () => {
      facade.saveAlertSettings.and.resolveTo(ok({ settings: settings(), evaluation: evaluation({ outcome: 'sent', usedPercent: 86.3, sent: 2 }) }));
      await create({ used: 86.3 });

      saveButton().click();
      await settle();

      const [type, message] = notifications.show.calls.mostRecent().args;
      expect(type).toBe('success');
      expect(message).toContain('86,3 %');
      expect(message).toContain('2 correos');
    });

    it('si no se pudo enviar, lo advierte', async () => {
      facade.saveAlertSettings.and.resolveTo(ok({ settings: settings(), evaluation: evaluation({ outcome: 'failed', failed: 2 }) }));
      await create({ used: 90 });

      saveButton().click();
      await settle();

      expect(notifications.show.calls.mostRecent().args[0]).toBe('warning');
    });

    it('un error del servidor se muestra dentro del modal y no cierra', async () => {
      facade.saveAlertSettings.and.resolveTo(fail('Estos correos no son válidos: mala.'));
      await create();

      saveButton().click();
      await settle();

      expect(text()).toContain('Estos correos no son válidos: mala.');
      expect(closed).toBe(0);
      expect(savedWith).toEqual([]);
      expect(saveButton().disabled).toBeFalse();
    });

    it('guardar sin cambios también se puede (vuelve a comparar con el último análisis)', async () => {
      facade.saveAlertSettings.and.resolveTo(ok({ settings: settings(), evaluation: evaluation({ outcome: 'sent', sent: 2, usedPercent: 90 }) }));
      await create({ used: 90 });

      expect(saveButton().disabled).toBeFalse();
      saveButton().click();
      await settle();

      expect(facade.saveAlertSettings).toHaveBeenCalledTimes(1);
    });
  });

  describe('avisos informativos', () => {
    it('si guardar hace salir el aviso ahora, se anticipa', async () => {
      await create({ used: 90 });

      expect(text()).toContain('al guardar, el aviso sale ahora');
      expect(text()).toContain('2 correos');
    });

    it('si ya se avisó y no cambió nada, no se anticipa y explica el estado', async () => {
      facade.getAlertSettings.and.resolveTo(ok(settings({ alertActive: true, lastAlertAt: '2026-12-15T07:05:00Z', lastAlertPercent: 90 })));
      await create({ used: 91 });

      expect(text()).not.toContain('al guardar, el aviso sale ahora');
      expect(text()).toContain('Ya se avisó');
      expect(text()).toContain('(al 90 %)');
    });

    it('sin alerta pendiente pero con historial, dice que está lista', async () => {
      facade.getAlertSettings.and.resolveTo(ok(settings({ lastAlertAt: '2026-12-01T07:05:00Z', lastAlertPercent: 88.2 })));
      await create({ used: 50 });

      expect(text()).toContain('Último aviso');
      expect(text()).toContain('Está lista para avisar');
    });
  });

  describe('correo de prueba', () => {
    it('va a los correos guardados: con cambios sin guardar está desactivado', async () => {
      await create();
      expect(testButton().disabled).toBeFalse();

      await type('70');
      expect(testButton().disabled).toBeTrue();
      expect(testButton().title).toContain('Guarde los cambios');
    });

    it('sin correos guardados está desactivado', async () => {
      facade.getAlertSettings.and.resolveTo(ok(settings({ emails: [], enabled: false })));
      await create();

      expect(testButton().disabled).toBeTrue();
    });

    it('envía y avisa cuántos recibieron', async () => {
      const result: StorageAlertTestResult = { sent: 2, failed: 0, error: null };
      facade.sendAlertTest.and.resolveTo(ok(result));
      await create();

      testButton().click();
      await settle();

      expect(notifications.show).toHaveBeenCalledOnceWith('success', 'Correo de prueba enviado a 2 correos.');
    });

    it('si alguno falla lo advierte con el motivo', async () => {
      facade.sendAlertTest.and.resolveTo(ok({ sent: 1, failed: 1, error: 'Graph rechazó el envío.' }));
      await create();

      testButton().click();
      await settle();

      const [type, message] = notifications.show.calls.mostRecent().args;
      expect(type).toBe('warning');
      expect(message).toContain('llegó a 1 correo y falló en 1 correo');
      expect(message).toContain('Graph rechazó el envío.');
    });

    it('si el servidor responde con error, lo muestra', async () => {
      facade.sendAlertTest.and.resolveTo(fail('Guarde al menos un correo para poder enviar la prueba.'));
      await create();

      testButton().click();
      await settle();

      expect(notifications.show).toHaveBeenCalledOnceWith('error', 'Guarde al menos un correo para poder enviar la prueba.');
    });
  });

  describe('cerrar', () => {
    it('Escape cierra', async () => {
      await create();

      document.dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape', bubbles: true, cancelable: true }));

      expect(closed).toBe(1);
    });

    it('Escape ya atendido (p. ej. por el campo de correos) no cierra', async () => {
      await create();
      const event = new KeyboardEvent('keydown', { key: 'Escape', bubbles: true, cancelable: true });
      event.preventDefault();

      document.dispatchEvent(event);

      expect(closed).toBe(0);
    });

    it('un clic fuera cierra solo si no hay cambios sin guardar', async () => {
      await create();

      q('.sa-backdrop')!.dispatchEvent(new MouseEvent('click', { bubbles: true }));
      expect(closed).toBe(1);

      await type('70');
      q('.sa-backdrop')!.dispatchEvent(new MouseEvent('click', { bubbles: true }));
      expect(closed).toBe(1);
    });

    it('un clic dentro del cuadro no cierra', async () => {
      await create();

      q('.sa')!.dispatchEvent(new MouseEvent('click', { bubbles: true }));

      expect(closed).toBe(0);
    });

    it('Cancelar y la X cierran aunque haya cambios', async () => {
      await create();
      await type('70');

      (root().querySelector('.sa__close') as HTMLButtonElement).click();
      (Array.from(root().querySelectorAll('button')).find(b => b.textContent?.trim() === 'Cancelar') as HTMLButtonElement).click();

      expect(closed).toBe(2);
    });
  });
});
```

### 3.8 `storage-board` (el tablero)

Aparece el botón **Configurar alerta / Alerta al N %** junto a «Analizar ahora», una marca en la barra de **Espacio disponible** en el porcentaje de la alerta y el modal. Al cargar, el tablero también lee la alerta; si esa lectura falla, el tablero igual se muestra (el botón dirá «Configurar alerta»).

#### 3.8.1 `src/app/features/storage-monitor/presentation/storage-board/storage-board.component.ts`

8 cambios, de arriba abajo:

**Cambio 1 de 8**

**Antes:**

```ts
import {
  StorageFile, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageScanStatus,
} from '@features/storage-monitor/domain/storage-monitor.models';
```

**Después:**

```ts
import {
  StorageAlertSettings, StorageFile, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageScanStatus,
} from '@features/storage-monitor/domain/storage-monitor.models';
```

**Cambio 2 de 8**

**Antes:**

```ts
import { Chart, ChartConfiguration, ChartData } from 'chart.js';
import { BaseChartDirective, provideCharts, withDefaultRegisterables } from 'ng2-charts';
```

**Después:**

```ts
import { Chart, ChartConfiguration, ChartData } from 'chart.js';
import { BaseChartDirective, provideCharts, withDefaultRegisterables } from 'ng2-charts';
import { StorageAlertModalComponent } from '../storage-alert-modal/storage-alert-modal.component';
```

**Cambio 3 de 8**

**Antes:**

```ts
  imports: [BaseChartDirective, CdkMenu, CdkMenuItem, CdkMenuTrigger, DatePipe, JoyMascotComponent],
```

**Después:**

```ts
  imports: [BaseChartDirective, CdkMenu, CdkMenuItem, CdkMenuTrigger, DatePipe, JoyMascotComponent, StorageAlertModalComponent],
```

**Cambio 4 de 8**

**Antes:**

```ts
  scanState = signal<ScanState>('idle');
```

**Después:**

```ts
  scanState = signal<ScanState>('idle');

  /** La alerta por correo guardada (null = aún no se pudo leer). */
  alertSettings = signal<StorageAlertSettings | null>(null);
  alertOpen = signal(false);
```

**Cambio 5 de 8**

**Antes:**

```ts
  readonly scanning = computed(() => this.scanState() !== 'idle');
```

**Después:**

```ts
  readonly scanning = computed(() => this.scanState() !== 'idle');

  /** Porcentaje de la alerta si está encendida; null si está apagada o sin configurar. */
  readonly alertThreshold = computed(() => {
    const alert = this.alertSettings();
    return alert?.enabled ? alert.thresholdPercent : null;
  });
  readonly alertLabel = computed(() => {
    const threshold = this.alertThreshold();
    return threshold === null ? 'Configurar alerta' : `Alerta al ${threshold} %`;
  });
```

**Cambio 6 de 8**

**Antes:**

```ts
    const [overview, history] = await Promise.all([this.facade.getOverview(), this.facade.getHistory(12)]);
```

**Después:**

```ts
    const [overview, history, alert] = await Promise.all([
      this.facade.getOverview(), this.facade.getHistory(12), this.facade.getAlertSettings(),
    ]);
```

**Cambio 7 de 8**

**Antes:**

```ts
    this.overview.set(overview.response);
    this.history.set(history.hasError ? [] : (history.response ?? []));
```

**Después:**

```ts
    this.overview.set(overview.response);
    this.history.set(history.hasError ? [] : (history.response ?? []));
    this.alertSettings.set(alert.hasError ? null : alert.response);
```

**Cambio 8 de 8**

**Antes:**

```ts
  /** "Analizar ahora": arranca el análisis en el servidor y vigila su avance. */
```

**Después:**

```ts
  openAlert(): void {
    this.alertOpen.set(true);
  }

  closeAlert(): void {
    this.alertOpen.set(false);
  }

  onAlertSaved(settings: StorageAlertSettings): void {
    this.alertSettings.set(settings);
  }

  /** "Analizar ahora": arranca el análisis en el servidor y vigila su avance. */
```

#### 3.8.2 `src/app/features/storage-monitor/presentation/storage-board/storage-board.component.html`

4 cambios, de arriba abajo:

**Cambio 1 de 4**

**Antes:**

```html
      <button type="button" class="st-btn st-btn--gold" [disabled]="scanning() || loading()" (click)="startScan()">
        <i class="fa-solid fa-magnifying-glass-chart" aria-hidden="true"></i> Analizar ahora
      </button>
```

**Después:**

```html
      <button type="button" class="st-btn st-btn--alert" [class.is-on]="alertThreshold() !== null" [disabled]="loading()"
        (click)="openAlert()">
        <i class="fa-solid fa-bell" aria-hidden="true"></i> {{ alertLabel() }}
      </button>

      <button type="button" class="st-btn st-btn--gold" [disabled]="scanning() || loading()" (click)="startScan()">
        <i class="fa-solid fa-magnifying-glass-chart" aria-hidden="true"></i> Analizar ahora
      </button>
```

**Cambio 2 de 4**

**Antes:**

```html
              <div class="st-capacity__bar" role="img"
                [attr.aria-label]="'Usado ' + percent(data.capacity.usedPercent) + ' de ' + bytes(data.capacity.totalBytes)">
                <span class="is-app" [style.width.%]="bar.app"></span>
                <span class="is-others" [style.width.%]="bar.others"></span>
                <span class="is-free" [style.width.%]="bar.free"></span>
              </div>
```

**Después:**

```html
              <div class="st-capacity__track">
                <div class="st-capacity__bar" role="img"
                  [attr.aria-label]="'Usado ' + percent(data.capacity.usedPercent) + ' de ' + bytes(data.capacity.totalBytes)">
                  <span class="is-app" [style.width.%]="bar.app"></span>
                  <span class="is-others" [style.width.%]="bar.others"></span>
                  <span class="is-free" [style.width.%]="bar.free"></span>
                </div>
                @if (alertThreshold(); as threshold) {
                  <span class="st-capacity__mark" aria-hidden="true" [style.left.%]="threshold"
                    [attr.title]="'Alerta por correo al ' + threshold + ' %'"></span>
                }
              </div>
```

**Cambio 3 de 4**

**Antes:**

```html
                <li><i class="is-free"></i> Libre <strong>{{ bytes(data.capacity.freeBytes) }}</strong> de {{ bytes(data.capacity.totalBytes) }}</li>
```

**Después:**

```html
                <li><i class="is-free"></i> Libre <strong>{{ bytes(data.capacity.freeBytes) }}</strong> de {{ bytes(data.capacity.totalBytes) }}</li>
                @if (alertThreshold(); as threshold) {
                  <li><i class="is-alert"></i> Alerta por correo al <strong>{{ threshold }} %</strong></li>
                }
```

**Cambio 4 de 4**

**Antes:**

```html
<!-- Menú ⋯ de cada archivo -->
```

**Después:**

```html
<!-- Modal de la alerta por correo -->
<app-storage-alert-modal
  [open]="alertOpen()"
  [usedPercent]="overview()?.capacity?.usedPercent ?? null"
  (close)="closeAlert()"
  (saved)="onAlertSaved($event)" />

<!-- Menú ⋯ de cada archivo -->
```

#### 3.8.3 `src/app/features/storage-monitor/presentation/storage-board/storage-board.component.scss`

3 cambios, de arriba abajo:

**Cambio 1 de 3**

**Antes:**

```scss
  &--gold {
    @include pd.pd-btn-gold;
    padding: 0.55rem 1.1rem;
    font-size: 0.85rem;
  }
```

**Después:**

```scss
  &--gold {
    @include pd.pd-btn-gold;
    padding: 0.55rem 1.1rem;
    font-size: 0.85rem;
  }

  // "Alerta al 85 %": con la alerta encendida la campana se pinta de dorado.
  &--alert.is-on i {
    color: var(--pd-gold-deep);
  }
```

**Cambio 2 de 3**

**Antes:**

```scss
  &__bar {
    display: flex;
    height: 1.1rem;
    overflow: hidden;
    border-radius: 999px;
    background: #eef2fa;
```

**Después:**

```scss
  // El marcador de la alerta se dibuja sobre la barra, que recorta lo que se sale de ella.
  &__track {
    position: relative;
  }

  &__mark {
    position: absolute;
    top: -0.3rem;
    bottom: -0.3rem;
    width: 3px;
    margin-left: -1.5px;
    border-radius: 2px;
    background: var(--pd-navy);
  }

  &__bar {
    display: flex;
    height: 1.1rem;
    overflow: hidden;
    border-radius: 999px;
    background: #eef2fa;
```

**Cambio 3 de 3**

**Antes:**

```scss
    &.is-others {
      border-color: #aab3c8;
      background: #aab3c8;
    }
  }
}
```

**Después:**

```scss
    &.is-others {
      border-color: #aab3c8;
      background: #aab3c8;
    }

    &.is-alert {
      width: 0.25rem;
      border-color: var(--pd-navy);
      border-radius: 2px;
      background: var(--pd-navy);
    }
  }
}
```

### 3.9 `src/app/features/email-logs/domain/email-log.model.ts`

Para que el **Registro de correos** muestre un nombre legible. En el mapa de etiquetas, debajo de `COURSE_RESULTS_REPORT`:


**Antes:**

```ts
  COURSE_RESULTS_REPORT: 'Reporte de resultados de curso',
```

**Después:**

```ts
  COURSE_RESULTS_REPORT: 'Reporte de resultados de curso',
  STORAGE_THRESHOLD: 'Alerta de almacenamiento',
  STORAGE_THRESHOLD_TEST: 'Prueba de alerta de almacenamiento',
```

### 3.10 Probar

1. `ng build` sin errores. Las pruebas opcionales: `ng test --include 'src/app/features/storage-monitor/**/*.spec.ts'` (59 casos nuevos; si `ng test` del proyecto completo no compila por specs viejos ajenos, use un `tsconfig.spec` temporal que incluya solo esos archivos).
2. Entre con un SuperUsuario: **Administración → Almacenamiento**. El botón dice **Configurar alerta**.
3. Ábralo: la alerta está apagada, 85 %, sin correos. Se ve el uso actual en una barra con la marca del porcentaje.
4. Pruebe las validaciones:
   - Encienda el interruptor sin correos → «Agregue al menos un correo…» y **Guardar** se bloquea.
   - Escriba `100`, `0` o deje vacío el porcentaje → «Escriba un número entero entre 1 y 99.»
   - Escriba un correo mal escrito y Enter → no se agrega y avisa.
   - Pegue varios correos separados por `;` o por comas → se agregan todos, sin repetir.
   - Con texto en el campo de correos, **Escape** lo borra y el modal sigue abierto.
5. Baje el porcentaje por debajo del uso actual: aparece «Con N % ya estaría en alerta» y el aviso «al guardar, el aviso sale ahora a N correos».
6. **Guardar** → mensaje verde («Alerta guardada. El uso (62 %) ya pasa el umbral: el aviso salió a 2 correos.») y llega el correo. El botón de la pantalla pasa a **Alerta al N %** y la barra de capacidad muestra la marca.
7. Reabra el modal: «Ya se avisó el … No se repite mientras siga por encima…». **Enviar correo de prueba** llega a los correos guardados. Con cambios sin guardar el botón de prueba se deshabilita (la prueba usa lo guardado).
8. Suba el porcentaje por encima del uso, guarde, y **deje el valor real** que quiera usar.
9. En un celular (o con la ventana angosta) el modal cabe y los botones se reparten el ancho.

---

## Qué se probó y qué no

Probado antes de escribir esta guía:

- **API:** 76 pruebas nuevas y las 166 anteriores (incluidas las 52 del monitor): 242 en total, 0 fallos, en .NET 10 con SQLite y un correo falso. Además se rompió a propósito cada regla (16 casos: `>=` en lugar de `>`, repetir el aviso, no rearmar, no validar el máximo, no exigir correos, correos repetidos, el lanzador sin evaluar, la barra pasando de 100, etc.) y las pruebas detectaron las 16.
- **SQL:** el script se ejecutó dos veces seguidas en SQL Server 2022: una sola fila por defecto y las restricciones rechazan lo inválido. EF Core leyó y guardó la fila contra esa misma base (correos como JSON, decimales y fechas).
- **Angular:** `ng build` de producción sin errores y 67 pruebas del módulo (8 anteriores + 59 nuevas). Se rompió a propósito cada regla del modal (23 casos) y las pruebas detectaron todos.
- **Pantalla:** en un navegador real, con un API falso, 55 comprobaciones: botón, marca en la barra, modal, correos, validaciones, guardar, prueba, errores del servidor y vista de celular.

**No se pudo probar aquí** (revíselo en su ambiente): el envío real por Microsoft Graph, que la plantilla esté en el `AzureAd:TemplatesDir` real, el inicio de sesión real y la lectura del disco de Windows. Para eso existe el botón **Enviar correo de prueba**.

> En la copia del proyecto que revisé, `WebApp/Controllers/DataLakeController.cs` (método `GetTemplate`) **no compilaba** por un error propio (usa `dataLakeFileClient`, que no existe). No es de esta guía y no la modifiqué: si a usted le pasa al compilar `WebApp`, es ese archivo.

## Cómo leer los resultados

| Si ve... | Significa | Qué hacer |
|---|---|---|
| «Ya se avisó el… No se repite» | El uso pasó el porcentaje y el correo salió | Liberar espacio o ampliar el disco. El estado se rearma solo cuando el uso baje |
| «Alerta guardada, pero no se pudo enviar el aviso» | El uso está por encima y el correo falló para todos | Revise el **Registro de correos** (motivo del fallo: plantilla ausente, remitente, etc.). Se reintenta con el siguiente análisis o guardando de nuevo |
| «a 1 correo no se pudo enviar» | Llegó a unos y a otros no | Revise ese correo en el Registro de correos (¿escrito bien? ¿buzón existente?) |
| «Todavía no hay un análisis con la capacidad del disco» | No hay con qué comparar | Pulse **Analizar ahora**; si persiste, configure `StorageMonitor:QuotaGb` |
| Se esperaba un aviso y no llegó | Posibles: apagada, sin correos, uso igual al porcentaje, ya había avisado | Abra el modal: el estado y la barra lo dicen |

## Notas

- **El porcentaje es «mayor que»:** con 85 % configurado y el disco en 85,0 % no avisa; con 85,1 % sí.
- **Cada aviso queda en Registro de correos** con los tipos «Alerta de almacenamiento» y «Prueba de alerta de almacenamiento».
- **La alerta no borra ni modifica nada** del almacenamiento: solo lee el último análisis y envía el correo.
- **Ideas para después:** un segundo nivel («crítico»), un recordatorio cada N días mientras siga arriba y copiar a un grupo ya definido en lugar de escribir correos.

## Volver atrás (opcional)

Retire el botón y el modal de Angular (las ediciones de la parte 3 y las carpetas nuevas), el controlador, los archivos nuevos y las líneas agregadas del API (incluida la llamada del lanzador) y, en SQL:

```sql
DROP TABLE IF EXISTS dbo.storage_alert_setting;
```
