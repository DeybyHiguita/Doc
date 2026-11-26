# Guía API: solicitud "Licencia por proceso electoral"

> **Prefijo DOCCB:** en esta guía `DOCCB` representa el prefijo real de los proyectos y namespaces. Al pegar el código, reemplázalo por el prefijo real.
> Pantallas: [licencia-proceso-electoral-angular.md](licencia-proceso-electoral-angular.md).
> Nada de este código está compilado ni probado.

## 0. Qué se construye

| Regla | Cómo queda |
|---|---|
| Tipo de solicitud | `Licencia por proceso electoral`, categoría `common` (módulo Solicitudes) |
| Aprobador | Líder del usuario según el Data Lake. Lo resuelve el backend, no el navegador |
| Fecha | **Una sola media jornada por solicitud**: un día, indicando **mañana** o **tarde** |
| Ventana | Solo el mes calendario siguiente al de creación (creada en noviembre → fechas de diciembre) |
| Adjunto | Una foto JPG/PNG del certificado electoral, guardada como los demás adjuntos (disco local, `SystemFileServer:RequestsFilePath`) |
| OCR (Google) | **Deshabilitado** por configuración: aún no hay licencia |
| Con OCR apagado | Queda `Pendiente` y la aprueba el líder |
| Con OCR encendido, 100 % | Se aprueba automáticamente |
| Con OCR encendido, menos de 100 % o con fallo | Queda `Pendiente` y la aprueba el líder, viendo el detalle de la comparación |

### Flujo

```
Crear ─► validar (fecha, jornada, foto) ─► líder desde Data Lake ─► guardar solicitud + foto
      ─► ¿OCR encendido?
            no ─────────────────────────────► Pendiente (líder)
            sí ─► Google Vision ─► comparar con Data Lake
                      100 % y es certificado ─► Aprobada
                      otro caso / error ─────► Pendiente (líder)
```

### Cómo se calcula el porcentaje

- Se compara **documento, nombres y apellidos** del OCR contra el empleado del Data Lake.
- Aciertos por campo = `longitud mayor − distancia de edición`. Ejemplo: 10 dígitos con 8 correctos = **80 %**. Si el OCR omite un carácter, solo se penaliza ese carácter.
- No cuentan mayúsculas, tildes, puntos del documento ni el orden de los nombres.
- Total = suma de aciertos / suma de caracteres. Se trunca (99,996 no se vuelve 100).
- Para aprobar sola, el texto además debe contener "CERTIFICADO" y "ELECTORAL" (así una foto de la cédula no se aprueba).

---

## 1. Base de datos

Crea `DOCCB.Infraestructure/Persistence/Scripts SQL/Updates/SeedElectoralLeaveRequestType.sql` y ejecútalo en la base del proyecto:

```sql
IF NOT EXISTS (SELECT 1 FROM dbo.request_types
               WHERE name = 'Licencia por proceso electoral' AND type = 'common')
BEGIN
    INSERT INTO dbo.request_types (name, type, description, active)
    VALUES ('Licencia por proceso electoral', 'common',
            'Media jornada de descanso por votacion', 1);

    DECLARE @request_type_id INT = SCOPE_IDENTITY();

    INSERT INTO dbo.request_type_fields (request_type_id, field_name, description, required, active)
    VALUES
        (@request_type_id, 'createdAt',    'Fecha de creacion de la solicitud', 1, 1),
        (@request_type_id, 'approver',     'Correo del lider aprobador',        1, 1),
        (@request_type_id, 'startDate',    'Dia solicitado',                    1, 1),
        (@request_type_id, 'shift',        'Jornada: morning o afternoon',      1, 1),
        (@request_type_id, 'observations', 'Observaciones de la solicitud',     0, 1),
        (@request_type_id, 'ocrResult',    'Resultado de la validacion OCR',    0, 1);
END
GO
```

No hay tablas nuevas: todo va en `request_field_values` (`VARCHAR(MAX)`) y `request_attachments`.

---

## 2. Backend

### 2.1 Constantes

`DOCCB.Application/Common/ConstantsValues` (la clase `ConstantsValues`):

```csharp
public const string ElectoralLeaveRequestName = "Licencia por proceso electoral";
public const string ShiftFieldName = "shift";
public const string OcrResultFieldName = "ocrResult";
```

`NotificationRouteHelper.GetNotificationRoute`, antes del `_ =>`:

```csharp
"Licencia por proceso electoral" => NotificationRouteType.Approvers,
```

### 2.2 DTOs y opciones

`DOCCB.Application/Features/Requests/Application/DTOs/ElectoralLeave/ElectoralLeaveDtos.cs`

```csharp
namespace DOCCB.Application.Features.Requests.Application.DTOs.ElectoralLeave
{
    public class ElectoralLeaveOptions
    {
        public const string SectionName = "ElectoralLeave";
        public bool OcrEnabled { get; set; }
    }

    public class ElectoralLeaveRulesDto
    {
        public string MinDate { get; set; } = string.Empty;
        public string MaxDate { get; set; } = string.Empty;
        public string ApproverName { get; set; } = string.Empty;
    }

    public static class ElectoralValidationStatus
    {
        public const string Disabled = "disabled";
        public const string Matched = "matched";
        public const string Mismatch = "mismatch";
        public const string Unavailable = "unavailable";
    }

    public class ElectoralFieldMatchDto
    {
        public string Field { get; set; } = string.Empty;
        public string Expected { get; set; } = string.Empty;
        public string Read { get; set; } = string.Empty;
        public double Percent { get; set; }
    }

    public class ElectoralValidationDto
    {
        public string Status { get; set; } = ElectoralValidationStatus.Disabled;
        public double? MatchPercent { get; set; }
        public bool IsElectoralCertificate { get; set; }
        public string? Department { get; set; }
        public string? Municipality { get; set; }
        public List<ElectoralFieldMatchDto> Fields { get; set; } = [];
    }

    public class ElectoralLeaveContext
    {
        public int UserId { get; set; }
        public string? UserCode { get; set; }
        public byte[] CertificateImage { get; set; } = [];
        public bool AutoApproved { get; set; }
    }
}
```

En `CreateRequestDto` agrega:

```csharp
/// <summary>Solo para la licencia por proceso electoral: morning | afternoon.</summary>
public string? Shift { get; set; }
```

En `RequestResponseDto` agrega (y `using DOCCB.Application.Features.Requests.Application.DTOs.ElectoralLeave;`):

```csharp
public string Shift { get; set; } = string.Empty;
public ElectoralValidationDto? ElectoralValidation { get; set; }
```

### 2.3 Helpers

`.../Application/Helper/ElectoralLeaveHelper.cs`

```csharp
using System.Text.Json;
using DOCCB.Application.Features.Requests.Application.DTOs.ElectoralLeave;

namespace DOCCB.Application.Features.Requests.Application.Helper
{
    public static class ElectoralLeaveHelper
    {
        public const string Morning = "morning";
        public const string Afternoon = "afternoon";
        private const int MaxImageBytes = 5 * 1024 * 1024;
        private static readonly JsonSerializerOptions Json = new(JsonSerializerDefaults.Web);

        public static string Serialize<T>(T value) => JsonSerializer.Serialize(value, Json);

        public static ElectoralValidationDto? ParseValidation(string? json) => Deserialize<ElectoralValidationDto>(json);

        /// <summary>Primer y último día del mes calendario siguiente.</summary>
        public static (DateOnly Min, DateOnly Max) GetDateWindow()
        {
            // Colombia es UTC-5 todo el año; evita que un servidor en UTC cambie de mes antes de tiempo.
            var today = DateOnly.FromDateTime(DateTime.UtcNow.AddHours(-5));
            var first = new DateOnly(today.Year, today.Month, 1).AddMonths(1);
            return (first, first.AddMonths(1).AddDays(-1));
        }

        /// <summary>Acepta solo JPG o PNG reales (revisa los primeros bytes, no solo la extensión).</summary>
        public static bool TryReadImage(string? base64, out byte[] bytes, out string extension, out string contentType)
        {
            bytes = [];
            extension = string.Empty;
            contentType = string.Empty;

            if (string.IsNullOrWhiteSpace(base64))
            {
                return false;
            }

            var marker = base64.IndexOf("base64,", StringComparison.OrdinalIgnoreCase);
            var content = marker >= 0 ? base64[(marker + 7)..] : base64;

            try
            {
                bytes = Convert.FromBase64String(content);
            }
            catch (FormatException)
            {
                return false;
            }

            if (bytes.Length < 8 || bytes.Length > MaxImageBytes)
            {
                return false;
            }

            if (bytes[0] == 0xFF && bytes[1] == 0xD8 && bytes[2] == 0xFF)
            {
                (extension, contentType) = (".jpg", "image/jpeg");
                return true;
            }

            if (bytes[0] == 0x89 && bytes[1] == 0x50 && bytes[2] == 0x4E && bytes[3] == 0x47)
            {
                (extension, contentType) = (".png", "image/png");
                return true;
            }

            return false;
        }

        private static T? Deserialize<T>(string? json) where T : class
        {
            if (string.IsNullOrWhiteSpace(json))
            {
                return null;
            }

            try
            {
                return JsonSerializer.Deserialize<T>(json, Json);
            }
            catch (JsonException)
            {
                return null;
            }
        }
    }
}
```

`.../Application/Helper/CharacterMatchCalculator.cs`

```csharp
using System.Globalization;
using System.Text;
using System.Text.RegularExpressions;
using DOCCB.Application.Features.Requests.Application.DTOs.ElectoralLeave;

namespace DOCCB.Application.Features.Requests.Application.Helper
{
    public static class CharacterMatchCalculator
    {
        public static (List<ElectoralFieldMatchDto> Fields, double Percent, bool IsFullMatch) Compare(
            string? expectedDocument, string? expectedName, string? readDocument, string? readName)
        {
            var expectedDoc = Digits(expectedDocument);
            var readDoc = Digits(readDocument);
            var docTotal = Math.Max(expectedDoc.Length, readDoc.Length);
            var docCorrect = docTotal - Distance(expectedDoc, readDoc);

            var expected = NameTokens(expectedName);
            var read = NameTokens(readName);
            var matched = new int?[expected.Length];
            var used = new bool[read.Length];

            // Empareja primero las palabras más parecidas, sin importar el orden.
            var pairs =
                from i in Enumerable.Range(0, expected.Length)
                from j in Enumerable.Range(0, read.Length)
                let score = (double)Distance(expected[i], read[j]) / Math.Max(expected[i].Length, read[j].Length)
                orderby score, i, j
                select (i, j);

            foreach (var (i, j) in pairs)
            {
                if (matched[i] is null && !used[j])
                {
                    matched[i] = j;
                    used[j] = true;
                }
            }

            // Convención del proyecto: los dos últimos son apellidos (con 2 o 3 palabras, la primera es el nombre).
            var surnameStart = expected.Length >= 4 ? expected.Length - 2 : Math.Min(1, expected.Length);
            var names = Score(0, surnameStart);
            var surnames = Score(surnameStart, expected.Length);
            var extra = read.Where((_, j) => !used[j]).Sum(t => t.Length);

            var correct = docCorrect + names.Correct + surnames.Correct;
            var total = docTotal + names.Total + surnames.Total + extra;

            List<ElectoralFieldMatchDto> fields =
            [
                Field("Documento", expectedDoc, readDoc, docCorrect, docTotal),
                Field("Nombres", names.Expected, names.Read, names.Correct, names.Total),
                Field("Apellidos", surnames.Expected, surnames.Read, surnames.Correct, surnames.Total),
            ];

            var isFull = expectedDoc.Length > 0 && expected.Length > 0 && correct == total;
            return (fields, Percent(correct, total), isFull);

            (string Expected, string Read, int Correct, int Total) Score(int start, int end)
            {
                var readTokens = new List<string>();
                int ok = 0, all = 0;
                for (var i = start; i < end; i++)
                {
                    if (matched[i] is int j)
                    {
                        var max = Math.Max(expected[i].Length, read[j].Length);
                        ok += max - Distance(expected[i], read[j]);
                        all += max;
                        readTokens.Add(read[j]);
                    }
                    else
                    {
                        all += expected[i].Length;
                    }
                }

                return (string.Join(' ', expected[start..end]), string.Join(' ', readTokens), ok, all);
            }
        }

        public static string RemoveDiacritics(string value)
        {
            var builder = new StringBuilder();
            foreach (var c in value.Normalize(NormalizationForm.FormD))
            {
                if (CharUnicodeInfo.GetUnicodeCategory(c) != UnicodeCategory.NonSpacingMark)
                {
                    builder.Append(c);
                }
            }

            return builder.ToString().Normalize(NormalizationForm.FormC);
        }

        public static string Digits(string? value) =>
            new((value ?? string.Empty).Where(char.IsAsciiDigit).ToArray());

        private static string[] NameTokens(string? value) =>
            Regex.Replace(RemoveDiacritics((value ?? string.Empty).ToUpperInvariant()), "[^A-Z]+", " ")
                 .Split(' ', StringSplitOptions.RemoveEmptyEntries);

        private static ElectoralFieldMatchDto Field(string name, string expected, string read, int correct, int total) =>
            new() { Field = name, Expected = expected, Read = read, Percent = Percent(correct, total) };

        private static double Percent(int correct, int total) =>
            total == 0 ? 0 : Math.Floor(correct * 10000d / total) / 100;

        /// <summary>Distancia de Levenshtein.</summary>
        private static int Distance(string a, string b)
        {
            var previous = Enumerable.Range(0, b.Length + 1).ToArray();
            var current = new int[b.Length + 1];

            for (var i = 1; i <= a.Length; i++)
            {
                current[0] = i;
                for (var j = 1; j <= b.Length; j++)
                {
                    var cost = a[i - 1] == b[j - 1] ? 0 : 1;
                    current[j] = Math.Min(Math.Min(current[j - 1] + 1, previous[j] + 1), previous[j - 1] + cost);
                }

                (previous, current) = (current, previous);
            }

            return previous[b.Length];
        }
    }
}
```

`.../Application/Helper/ElectoralCertificateTextParser.cs`

> **Debe calibrarse con certificados reales.** Las etiquetas de abajo son una suposición del formato. Si no encuentra un dato, la comparación baja y la solicitud va al líder (no se aprueba por error).

```csharp
using System.Text.RegularExpressions;

namespace DOCCB.Application.Features.Requests.Application.Helper
{
    public sealed record ElectoralCertificateData(
        bool IsElectoralCertificate,
        string DocumentNumber,
        string FullName,
        string? Department,
        string? Municipality);

    public static class ElectoralCertificateTextParser
    {
        private static readonly Regex LabeledDocument = new(
            @"\b(?:C\.?\s?C\.?|CEDULA(?: DE CIUDADANIA)?|NUIP|DOCUMENTO(?: DE IDENTIDAD)?|IDENTIFICACION)(?:\s*(?:NO\.?|NUMERO|N°|#))?\s*[:.\-]?\s*(?<value>\d[\d., ]{4,15}\d)");
        private static readonly Regex AnyDocument = new(@"\b(?:\d{1,3}(?:[.,]\d{3}){2,3}|\d{7,10})\b");
        private static readonly Regex FullNameLabel = new(
            @"^(?:NOMBRES? Y APELLIDOS?|APELLIDOS? Y NOMBRES?)\b\s*[:\-]?\s*(?<value>.*)$");
        private static readonly Regex SurnameLabel = new(@"^APELLIDOS?\b\s*[:\-]?\s*(?<value>.*)$");
        private static readonly Regex NameLabel = new(@"^NOMBRES?(?: COMPLETO)?\b\s*[:\-]?\s*(?<value>.*)$");
        private static readonly Regex DepartmentLabel = new(
            @"\bDEPARTAMENTO\b\s*[:\-]?\s*(?<value>.*?)(?=\s*\b(?:MUNICIPIO|DISTRITO|ZONA|PUESTO|MESA)\b|$)");
        private static readonly Regex MunicipalityLabel = new(
            @"\b(?:MUNICIPIO(?:\s*(?:O|/)\s*DISTRITO)?|DISTRITO)\b\s*[:\-]?\s*(?<value>.*?)(?=\s*\b(?:DEPARTAMENTO|ZONA|PUESTO|MESA)\b|$)");

        public static ElectoralCertificateData Parse(string? text)
        {
            var normalized = CharacterMatchCalculator.RemoveDiacritics((text ?? string.Empty).ToUpperInvariant());
            var lines = normalized.Split('\n', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);

            var labeled = LabeledDocument.Match(normalized);
            var document = labeled.Success
                ? labeled.Groups["value"].Value
                : AnyDocument.Matches(normalized)
                    .Select(m => CharacterMatchCalculator.Digits(m.Value))
                    .OrderByDescending(v => v.Length)
                    .FirstOrDefault() ?? string.Empty;

            var fullName = ValueAfter(lines, FullNameLabel)
                ?? $"{ValueAfter(lines, NameLabel)} {ValueAfter(lines, SurnameLabel)}".Trim();

            return new ElectoralCertificateData(
                normalized.Contains("CERTIFICADO") && normalized.Contains("ELECTORAL"),
                CharacterMatchCalculator.Digits(document),
                fullName,
                ValueAfter(lines, DepartmentLabel),
                ValueAfter(lines, MunicipalityLabel));
        }

        /// <summary>Texto que sigue a la etiqueta; si la línea solo trae la etiqueta, la línea siguiente.</summary>
        private static string? ValueAfter(string[] lines, Regex label)
        {
            for (var i = 0; i < lines.Length; i++)
            {
                var match = label.Match(lines[i]);
                if (!match.Success)
                {
                    continue;
                }

                var value = match.Groups["value"].Value.Trim(' ', ':', '-');
                if (value.Length > 0)
                {
                    return value;
                }

                return i + 1 < lines.Length ? lines[i + 1] : null;
            }

            return null;
        }
    }
}
```

### 2.4 Interfaces

`.../Application/Interfaces/IElectoralCertificateOcrService.cs`

```csharp
namespace DOCCB.Application.Features.Requests.Application.Interfaces
{
    public interface IElectoralCertificateOcrService
    {
        Task<string> ReadTextAsync(byte[] image, CancellationToken cancellationToken = default);
    }
}
```

`.../Application/Interfaces/IElectoralLeaveService.cs`

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Requests.Application.DTOs;
using DOCCB.Application.Features.Requests.Application.DTOs.ElectoralLeave;
using DOCCB.Domain.Entities;

namespace DOCCB.Application.Features.Requests.Application.Interfaces
{
    public interface IElectoralLeaveService
    {
        Task<ResponseDto<ElectoralLeaveRulesDto>> GetRulesAsync(string userEmail);

        /// <summary>Valida y completa el DTO (líder, fechas, adjunto) antes de guardar.</summary>
        Task<ResponseDto<ElectoralLeaveContext>> PrepareAsync(CreateRequestDto requestDto, User user);

        /// <summary>Evalúa el certificado, guarda el resultado y dice si se puede aprobar sola. No lanza.</summary>
        Task<bool> VerifyCertificateAsync(int requestId, List<RequestTypeField> fields, ElectoralLeaveContext context);
    }
}
```

### 2.5 Servicio

`.../Application/Services/ElectoralLeaveService.cs`

```csharp
using System.Globalization;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using DOCCB.Application.Common;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.DataLake.Application.DTOs;
using DOCCB.Application.Features.DataLake.Application.Exceptions;
using DOCCB.Application.Features.DataLake.Application.Interfaces;
using DOCCB.Application.Features.Requests.Application.DTOs;
using DOCCB.Application.Features.Requests.Application.DTOs.ElectoralLeave;
using DOCCB.Application.Features.Requests.Application.Helper;
using DOCCB.Application.Features.Requests.Application.Interfaces;
using DOCCB.Domain.Entities;

namespace DOCCB.Application.Features.Requests.Application.Services
{
    public class ElectoralLeaveService(
        ITransactionExecutorHelper transactionHelper,
        IDataLakeEmployeeClient dataLakeEmployeeClient,
        IElectoralCertificateOcrService ocrService,
        IOptions<ElectoralLeaveOptions> options,
        IConfiguration configuration,
        ILogger<ElectoralLeaveService> logger) : IElectoralLeaveService
    {
        private const string LeaderNotFound = "No fue posible identificar a tu líder en el maestro de empleados.";

        private readonly ITransactionExecutorHelper _transactionHelper = transactionHelper;
        private readonly IDataLakeEmployeeClient _dataLake = dataLakeEmployeeClient;
        private readonly IElectoralCertificateOcrService _ocrService = ocrService;
        private readonly ElectoralLeaveOptions _options = options.Value;
        private readonly IConfiguration _configuration = configuration;
        private readonly ILogger<ElectoralLeaveService> _logger = logger;

        private bool DataLakeEnabled => _configuration.GetValue<bool>("DataLakeApi:Enabled");

        public async Task<ResponseDto<ElectoralLeaveRulesDto>> GetRulesAsync(string userEmail)
        {
            var user = await _transactionHelper.ExecuteQueryAsync<User?>(async unitOfWork =>
                await unitOfWork.Repository<User>().GetAsync(u => u.CorportativeEmail == userEmail && u.IsActive));

            if (user == null)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<ElectoralLeaveRulesDto>(
                    "Para realizar cualquier acción primero debes ingresar tu información en el módulo 'Mis Datos'");
            }

            var leader = DataLakeEnabled ? await ResolveLeaderAsync(user.UserCode) : null;
            var (min, max) = ElectoralLeaveHelper.GetDateWindow();

            return ResponseDtoHelper.CreateSuccessResponseDto(new ElectoralLeaveRulesDto
            {
                MinDate = min.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture),
                MaxDate = max.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture),
                ApproverName = leader?.FullName ?? string.Empty
            });
        }

        public async Task<ResponseDto<ElectoralLeaveContext>> PrepareAsync(CreateRequestDto requestDto, User user)
        {
            if (requestDto.RequestId != 0)
            {
                return Error("Esta solicitud no se puede editar. Elimínala y crea una nueva.");
            }

            if (!DateOnly.TryParseExact(requestDto.StartDate, "yyyy-MM-dd", CultureInfo.InvariantCulture, DateTimeStyles.None, out var date))
            {
                return Error("Selecciona la fecha de la media jornada.");
            }

            if (requestDto.Shift != ElectoralLeaveHelper.Morning && requestDto.Shift != ElectoralLeaveHelper.Afternoon)
            {
                return Error("Indica si es la jornada de la mañana o de la tarde.");
            }

            var (min, max) = ElectoralLeaveHelper.GetDateWindow();
            if (date < min || date > max)
            {
                return Error($"La fecha debe estar entre {min:dd/MM/yyyy} y {max:dd/MM/yyyy}.");
            }

            if (requestDto.AttachedDocuments.Count != 1 ||
                !ElectoralLeaveHelper.TryReadImage(requestDto.AttachedDocuments[0].Base64File,
                    out var image, out var extension, out var contentType))
            {
                return Error("Adjunta una sola fotografía (JPG o PNG, máximo 5 MB) del certificado electoral.");
            }

            if (DataLakeEnabled)
            {
                var leader = await ResolveLeaderAsync(user.UserCode);
                if (leader == null)
                {
                    return Error(LeaderNotFound);
                }

                requestDto.Approver = leader.CorporateEmail;
            }

            // Sin Data Lake (desarrollo) se usa el aprobador que envía el navegador.
            if (string.IsNullOrWhiteSpace(requestDto.Approver) ||
                string.Equals(requestDto.Approver, user.CorportativeEmail, StringComparison.OrdinalIgnoreCase))
            {
                return Error(LeaderNotFound);
            }

            // Es un solo día: sin fecha fin.
            requestDto.EndDate = null;
            requestDto.AttachedDocuments[0].Description = "Certificado electoral";
            requestDto.AttachedDocuments[0].FileName = $"certificado-electoral{extension}";
            requestDto.AttachedDocuments[0].ContentType = contentType;

            return ResponseDtoHelper.CreateSuccessResponseDto(new ElectoralLeaveContext
            {
                UserId = user.Id,
                UserCode = user.UserCode,
                CertificateImage = image
            });

            static ResponseDto<ElectoralLeaveContext> Error(string message) =>
                ResponseDtoHelper.CreateErrorResponseDto<ElectoralLeaveContext>(message);
        }

        public async Task<bool> VerifyCertificateAsync(int requestId, List<RequestTypeField> fields, ElectoralLeaveContext context)
        {
            try
            {
                var field = fields.FirstOrDefault(f =>
                    f.FieldName.Equals(ConstantsValues.OcrResultFieldName, StringComparison.OrdinalIgnoreCase));

                if (field == null)
                {
                    _logger.LogWarning("Falta el campo ocrResult en request_type_fields");
                    return false;
                }

                var validation = await EvaluateAsync(context);

                await _transactionHelper.ExecuteWithTransactionAsync<bool>(async unitOfWork =>
                {
                    await unitOfWork.Repository<RequestFieldValue>().AddAsync(new RequestFieldValue
                    {
                        RequestId = requestId,
                        FieldId = field.Id,
                        FieldValue = ElectoralLeaveHelper.Serialize(validation)
                    });
                    return true;
                });

                return validation.Status == ElectoralValidationStatus.Matched;
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "No se pudo registrar la validación de la solicitud {RequestId}", requestId);
                return false;
            }
        }

        private async Task<ElectoralValidationDto> EvaluateAsync(ElectoralLeaveContext context)
        {
            if (!_options.OcrEnabled)
            {
                return new ElectoralValidationDto { Status = ElectoralValidationStatus.Disabled };
            }

            var unavailable = new ElectoralValidationDto { Status = ElectoralValidationStatus.Unavailable };

            try
            {
                var employee = DataLakeEnabled ? await GetEmployeeAsync(context.UserCode) : null;
                if (employee == null)
                {
                    return unavailable;
                }

                using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(20));
                var text = await _ocrService.ReadTextAsync(context.CertificateImage, timeout.Token);
                var data = ElectoralCertificateTextParser.Parse(text);

                var (matches, percent, isFull) = CharacterMatchCalculator.Compare(
                    employee.DocumentNumber, employee.FullName, data.DocumentNumber, data.FullName);

                return new ElectoralValidationDto
                {
                    Status = isFull && data.IsElectoralCertificate
                        ? ElectoralValidationStatus.Matched
                        : ElectoralValidationStatus.Mismatch,
                    MatchPercent = percent,
                    IsElectoralCertificate = data.IsElectoralCertificate,
                    Department = data.Department,
                    Municipality = data.Municipality,
                    Fields = matches
                };
            }
            catch (Exception ex)
            {
                // Un fallo del OCR o del maestro nunca bloquea la solicitud: la revisa el líder.
                _logger.LogError(ex, "Validación OCR no disponible");
                return unavailable;
            }
        }

        private async Task<ClickEmployeeDto?> GetEmployeeAsync(string? userCode)
        {
            if (string.IsNullOrWhiteSpace(userCode))
            {
                return null;
            }

            var page = await _dataLake.GetEmployeesAsync(
                new DataLakeEmployeeQueryDto(PageNumber: 1, PageSize: 1, EmployeeCode: userCode));

            return page.Items.FirstOrDefault();
        }

        private async Task<DataLakeLeaderCatalogItemDto?> ResolveLeaderAsync(string? userCode)
        {
            try
            {
                var employee = await GetEmployeeAsync(userCode);
                if (string.IsNullOrWhiteSpace(employee?.ManagerEmployeeCode))
                {
                    return null;
                }

                var leaders = await _dataLake.GetLeadersAsync();
                return leaders.FirstOrDefault(l => l.EmployeeCode == employee.ManagerEmployeeCode);
            }
            catch (Exception ex) when (ex is DataLakeApiException or DataLakeConnectionException or DataLakeAuthenticationException)
            {
                _logger.LogError(ex, "No se pudo consultar el líder en el Data Lake");
                return null;
            }
        }
    }
}
```

### 2.6 `RequestService`

`ValidationRequestService` y `RequestValueService` **no cambian**: `shift` se guarda como cualquier campo de texto, y la validación actual ya impide fechas pasadas y dos solicitudes el mismo día.

1. Constructor: agrega `IElectoralLeaveService electoralLeaveService,` y el campo:

```csharp
private readonly IElectoralLeaveService _electoralLeaveService = electoralLeaveService;
```

2. En `CreateRequestAsync`, **antes** de `IdentifyRequiredFields` (porque `PrepareAsync` llena `approver` con el líder):

```csharp
ElectoralLeaveContext? electoral = null;
if (requestDto.Name == ConstantsValues.ElectoralLeaveRequestName)
{
    var prepared = await _electoralLeaveService.PrepareAsync(requestDto, user);
    if (prepared.HasError)
    {
        return ResponseDtoHelper.CreateErrorResponseDto<string>(prepared.Errors);
    }

    electoral = prepared.Response;
}
```

3. Pasa el contexto:

```csharp
var requestStored = await StoreRequest(requestDto, requiredFieldsResponse, user.Id, electoral);
```

4. Mensaje de éxito: agrega esta rama antes del `else` final:

```csharp
else if (electoral is not null)
{
    successMessage = electoral.AutoApproved
        ? "Tu licencia por proceso electoral fue aprobada automáticamente."
        : "Tu licencia por proceso electoral fue enviada a tu líder para aprobación.";
}
```

5. Firmas:

```csharp
private async Task<bool> StoreRequest(CreateRequestDto requestDto, List<RequestTypeField> requestFields, int userId, ElectoralLeaveContext? electoral)
{
    if (requestDto.RequestId == 0)
    {
        return await SaveRequestAsync(requestDto, requestFields, userId, electoral);
    }

    return await UpdateRequestAsync(requestDto, requestFields, userId);
}

private async Task<bool> SaveRequestAsync(CreateRequestDto requestDto, List<RequestTypeField> requestFields, int userId, ElectoralLeaveContext? electoral)
```

6. Al final de `SaveRequestAsync`, reemplaza el bloque `if (IsAutoApprovedCertificate(...)) { ... } else { ... }` por:

```csharp
if (electoral is not null &&
    await _electoralLeaveService.VerifyCertificateAsync(request.Id, requestFields, electoral))
{
    electoral.AutoApproved = await TryAutoApproveElectoralLeaveAsync(request.Id, requestDto.UserEmail);
}

if (IsAutoApprovedCertificate(requestDto.Name))
{
    // Primero el certificado: si falla, lanza CertificateDeliveryException y no se notifica a nadie.
    await ApproveCertificateRequestAsync(request.Id, requestDto);
    await _alertServices.CreateNotification(approverNotification);
}
else if (electoral is { AutoApproved: true })
{
    // ChangeStateAsync ya avisó al empleado; el líder solo recibe la alerta informativa.
    await _alertServices.CreateNotification(approverNotification);
}
else
{
    await _alertServices.CreateNotification(approverNotification);
    await SendEmployeeEmailNotification(requestDto);
    await SendLeaderEmailNotification(requestDto);
}
```

7. Método nuevo:

```csharp
private async Task<bool> TryAutoApproveElectoralLeaveAsync(int requestId, string userEmail)
{
    try
    {
        // ChangeStateAsync registra como autor al usuario enviado; el comentario deja claro que fue automática.
        var result = await _approverService.ChangeStateAsync(new ChangeRequestStatusDto
        {
            RequestId = requestId,
            UserEmail = userEmail,
            Comments = "Aprobada automáticamente: certificado electoral validado al 100%."
        }, RequestStatus.Approved);

        return result is { HasError: false };
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "No se pudo aprobar automáticamente la solicitud {RequestId}", requestId);
        return false;
    }
}
```

Usings en `RequestService`: `...Requests.Application.DTOs.ElectoralLeave`.

### 2.7 Bandeja del aprobador

`ApproverService.MapToRequestByApproveResponseDtoListAsync`, junto a las otras consultas de valores:

```csharp
var shiftValues = await _requestValueService.GetFieldValuesByFieldNameAsync(requestIds, ConstantsValues.ShiftFieldName, unitOfWork);
var ocrValues = await _requestValueService.GetFieldValuesByFieldNameAsync(requestIds, ConstantsValues.OcrResultFieldName, unitOfWork);
```

y dentro de `new RequestByApproveResponseDto { ... }`:

```csharp
Shift = RequestValuesHelper.GetValueOrDefault(shiftValues, request.Id),
ElectoralValidation = ElectoralLeaveHelper.ParseValidation(RequestValuesHelper.GetValueOrDefault(ocrValues, request.Id)),
```

### 2.8 Google Vision

Desde la carpeta de la solución:

```bash
dotnet add DOCCB.Infraestructure package Google.Cloud.Vision.V1
```

`DOCCB.Infraestructure/Features/ElectoralLeave/Services/GoogleVisionElectoralCertificateOcrService.cs`

```csharp
using Google.Api.Gax.Grpc;
using Google.Cloud.Vision.V1;
using DOCCB.Application.Features.Requests.Application.Interfaces;
using VisionImage = Google.Cloud.Vision.V1.Image;

namespace DOCCB.Infraestructure.Features.ElectoralLeave.Services
{
    /// <summary>
    /// OCR con Google Cloud Vision. Credenciales por la variable de entorno GOOGLE_APPLICATION_CREDENTIALS
    /// (ruta al JSON de la cuenta de servicio; nunca se sube al repositorio).
    /// </summary>
    public sealed class GoogleVisionElectoralCertificateOcrService : IElectoralCertificateOcrService
    {
        private ImageAnnotatorClient? _client;

        public async Task<string> ReadTextAsync(byte[] image, CancellationToken cancellationToken = default)
        {
            _client ??= await ImageAnnotatorClient.CreateAsync(cancellationToken);

            var annotation = await _client.DetectDocumentTextAsync(
                VisionImage.FromBytes(image),
                null,
                CallSettings.FromCancellationToken(cancellationToken));

            return annotation?.Text ?? string.Empty;
        }
    }
}
```

Con `OcrEnabled=false` el cliente nunca se crea, así que **no necesitas credenciales para desplegar**.

> Si la licencia que están validando es de **Document AI** y no de Vision, solo cambia esta clase: el resto depende de la interfaz.

### 2.9 Registro y configuración

`ApplicationServiceRegistration`:

```csharp
services.Configure<ElectoralLeaveOptions>(configuration.GetSection(ElectoralLeaveOptions.SectionName));
services.AddScoped<IElectoralLeaveService, ElectoralLeaveService>();
```

`InfrastructureServiceRegistration`:

```csharp
services.AddSingleton<IElectoralCertificateOcrService, GoogleVisionElectoralCertificateOcrService>();
```

`appsettings.json` / configuración de cada ambiente:

```json
"ElectoralLeave": {
  "OcrEnabled": false
}
```

### 2.10 Controlador

`WebApp/Controllers/ElectoralLeaveController.cs`

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using DOCCB.Application.Features.Requests.Application.Interfaces;
using DOCCB.WebApp.Common;
using DOCCB.WebApp.Common.Helper;

namespace DOCCB.WebApp.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    [Authorize]
    public class ElectoralLeaveController(IElectoralLeaveService electoralLeaveService) : ControllerBase
    {
        private readonly IElectoralLeaveService _electoralLeaveService = electoralLeaveService;

        /// <summary>Ventana de fechas y líder del usuario autenticado.</summary>
        [HttpGet("rules")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetRules()
        {
            const string errorMessage = "Error al obtener las reglas de la licencia por proceso electoral";
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                return Ok(await _electoralLeaveService.GetRulesAsync(authenticatedUserInfo.Email));
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = errorMessage, error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = errorMessage });
            }
        }
    }
}
```

### 2.11 Pruebas

`DOCCB.Infraestructure.Tests/Features/Requests/CharacterMatchCalculatorTests.cs`

```csharp
using DOCCB.Application.Features.Requests.Application.Helper;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.Requests
{
    public class CharacterMatchCalculatorTests
    {
        [Fact]
        public void Documento_con_8_de_10_digitos_es_80()
        {
            var result = CharacterMatchCalculator.Compare("1234567890", "Ana Ruiz", "1234567811", "Ana Ruiz");

            Assert.Equal(80, result.Fields[0].Percent);
            Assert.False(result.IsFullMatch);
        }

        [Fact]
        public void Ignora_tildes_puntos_y_orden()
        {
            var result = CharacterMatchCalculator.Compare(
                "1234567890", "Juan Carlos Pérez Gómez", "1.234.567.890", "PEREZ GOMEZ JUAN CARLOS");

            Assert.Equal(100, result.Percent);
            Assert.True(result.IsFullMatch);
        }

        [Theory]
        [InlineData("JUAN PERES")]
        [InlineData("JUAN PEREZ GOMEZ")]
        [InlineData("")]
        public void Nombre_distinto_no_es_100(string read)
        {
            var result = CharacterMatchCalculator.Compare("123456", "Juan Perez", "123456", read);

            Assert.False(result.IsFullMatch);
        }

        [Fact]
        public void Lee_los_datos_de_un_texto_etiquetado()
        {
            var data = ElectoralCertificateTextParser.Parse(
                "CERTIFICADO ELECTORAL\nNOMBRES Y APELLIDOS\nJUAN PÉREZ\nC.C. 1.234.567\nDEPARTAMENTO: ANTIOQUIA\nMUNICIPIO: MEDELLIN");

            Assert.True(data.IsElectoralCertificate);
            Assert.Equal("1234567", data.DocumentNumber);
            Assert.Equal("JUAN PEREZ", data.FullName);
            Assert.Equal("ANTIOQUIA", data.Department);
            Assert.Equal("MEDELLIN", data.Municipality);
        }
    }
}
```

---

## 3. Verificación

1. Ejecuta el script SQL y revisa que existan los 6 campos.
2. `dotnet build` y `dotnet test`.
3. Con `OcrEnabled=false`:
   - `GET api/ElectoralLeave/rules` en noviembre devuelve del 1 al 31 de diciembre y el nombre del líder.
   - Crear con fecha, jornada y foto: queda `Pendiente`, con el líder correcto, y la foto en `RequestsFilePath/.../{requestId}`.
   - Rechazos esperados: fecha de otro mes, sin jornada, PDF en vez de foto, día ya ocupado, edición.
   - El líder puede aprobar y rechazar.
4. Cuando haya licencia: define `GOOGLE_APPLICATION_CREDENTIALS`, `OcrEnabled=true` y prueba con certificados reales. **Primero ajusta el parser** con el texto que devuelva Vision.

---

## 4. Por confirmar

| # | Supuesto | Si es distinto |
|---|---|---|
| 1 | Con 100 % la solicitud **se aprueba** sola | Quitar la aprobación automática del paso 2.6 |
| 2 | El adjunto se guarda en disco como los demás; no hay bucket en la nube | Si se necesita un bucket de Google, es un servicio de almacenamiento aparte |
| 3 | No se limita cuántas solicitudes puede crear una persona (solo que no repita día) | Agregar en `PrepareAsync` un límite por mes o por elección |

Riesgos para decidir antes de encender el OCR:

- **Certificado reutilizado:** no se valida la fecha de la elección ni si la foto ya se usó. Con aprobación automática, una misma foto podría servir para varias solicitudes.
- **Datos personales:** la foto sale hacia Google; revísalo con quien maneje protección de datos.
- **Ya existente:** `GET api/Requests/{requestId}/attachment` no comprueba que quien consulta sea el dueño o su líder. Conviene restringirlo, porque ahora habrá documentos de identidad.
