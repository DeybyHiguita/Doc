# Guía: descarga de plantillas del Data Lake (Empleados y CIR)

## 0. Validación de tu intento (por qué no funcionaba)

| # | Problema | Efecto |
|---|----------|--------|
| 1 | Los `.xlsx` no son `EmbeddedResource` en el `.csproj` | `GetManifestResourceNames()` vacío → `First()` lanza excepción |
| 2 | `GetTemplate` usa `dataLakeFileClient`, el campo se llama `fileClient` | No compila |
| 3 | Ruta `[HttpGet("{key}")]` en `api/datalake` | Choca con otras rutas y sin permiso |
| 4 | `GetAsync` es `async` sin `await` y puede devolver stream `null` | Warning / NRE |
| 5 | Plantillas locales dentro de un cliente HTTP del Data Lake | Responsabilidad equivocada |
| 6 | Devuelve una sola plantilla | No cumple "los dos archivos" |

## Paso 1 — Backend: embeber los archivos

`OpainCB.Infraestructure/OpainCB.Infraestructure.csproj`, agrega:

```xml
<ItemGroup>
  <EmbeddedResource Include="Features\DataLake\Resources\Templates\*.xlsx" />
</ItemGroup>
```

## Paso 2 — Backend: limpiar el intento anterior

- `IDataLakeFileClient`: elimina `GetAsync(string templateKey)`.
- `DataLakeFileClient`: elimina el diccionario `Templates` y `GetAsync`.
- `DataLakeController`: elimina `GetTemplate`.

## Paso 3 — Application: DTO

`OpainCB.Application/Features/DataLake/Application/DTOs/DataLakeTemplateFileDto.cs`

```csharp
namespace OpainCB.Application.Features.DataLake.Application.DTOs;

public sealed record DataLakeTemplateFileDto(
    string Key,
    string FileName,
    string ContentType,
    byte[] Content);
```

## Paso 4 — Application: interfaz

`.../Application/Interfaces/IDataLakeTemplateProvider.cs`

```csharp
using OpainCB.Application.Features.DataLake.Application.DTOs;

namespace OpainCB.Application.Features.DataLake.Application.Interfaces;

public interface IDataLakeTemplateProvider
{
    /// <summary>Las dos plantillas (empleados y CIR).</summary>
    Task<IReadOnlyList<DataLakeTemplateFileDto>> GetAllAsync(CancellationToken cancellationToken = default);

    /// <summary>Una plantilla por clave; null si no existe.</summary>
    Task<DataLakeTemplateFileDto?> GetAsync(string key, CancellationToken cancellationToken = default);
}
```

## Paso 5 — Infraestructura: implementación

`OpainCB.Infraestructure/Features/DataLake/Services/DataLakeTemplateProvider.cs`

```csharp
using System.Reflection;
using OpainCB.Application.Features.DataLake.Application.DTOs;
using OpainCB.Application.Features.DataLake.Application.Interfaces;

namespace OpainCB.Infraestructure.Features.DataLake.Services;

public sealed class DataLakeTemplateProvider : IDataLakeTemplateProvider
{
    private const string XlsxContentType =
        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";

    private static readonly IReadOnlyDictionary<string, string> Templates =
        new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
        {
            ["TemplateEmpleados"] = "TemplateEmpleados.xlsx",
            ["TemplateCIR"] = "TemplateCIR.xlsx",
        };

    private static readonly Assembly Assembly = typeof(DataLakeTemplateProvider).Assembly;

    public async Task<IReadOnlyList<DataLakeTemplateFileDto>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        var result = new List<DataLakeTemplateFileDto>(Templates.Count);
        foreach (var key in Templates.Keys)
        {
            var template = await GetAsync(key, cancellationToken);
            if (template is not null) result.Add(template);
        }
        return result;
    }

    public async Task<DataLakeTemplateFileDto?> GetAsync(string key, CancellationToken cancellationToken = default)
    {
        if (!Templates.TryGetValue(key, out var fileName)) return null;

        var resourceName = Assembly.GetManifestResourceNames()
            .FirstOrDefault(n => n.EndsWith("." + fileName, StringComparison.OrdinalIgnoreCase))
            ?? throw new InvalidOperationException(
                $"La plantilla '{fileName}' no está embebida. Revise el EmbeddedResource del .csproj.");

        await using var stream = Assembly.GetManifestResourceStream(resourceName)
            ?? throw new InvalidOperationException($"No se pudo abrir '{resourceName}'.");
        using var buffer = new MemoryStream();
        await stream.CopyToAsync(buffer, cancellationToken);

        var canonicalKey = Templates.Keys.First(k => k.Equals(key, StringComparison.OrdinalIgnoreCase));
        return new DataLakeTemplateFileDto(canonicalKey, fileName, XlsxContentType, buffer.ToArray());
    }
}
```

## Paso 6 — Registro de servicios

En `InfrastructureServiceRegistration`, junto a `IDataLakeAccessTokenProvider` (fuera de cualquier condición `Enabled`):

```csharp
services.AddSingleton<IDataLakeTemplateProvider, DataLakeTemplateProvider>();
```

## Paso 7 — Controlador

En `DataLakeMastersController` (ya exige `datalake-admin`), agrega al constructor `IDataLakeTemplateProvider templateProvider` y estos métodos:

```csharp
[HttpGet("templates")]
public async Task<IActionResult> GetTemplates(CancellationToken cancellationToken)
{
    var templates = await templateProvider.GetAllAsync(cancellationToken);
    return Ok(templates.Select(t => new { t.Key, t.FileName }));
}

[HttpGet("templates/{key}")]
public async Task<IActionResult> DownloadTemplate(string key, CancellationToken cancellationToken)
{
    var template = await templateProvider.GetAsync(key, cancellationToken);
    return template is null
        ? NotFound()
        : File(template.Content, template.ContentType, template.FileName);
}
```

Rutas: `GET api/datalake-masters/templates` y `GET api/datalake-masters/templates/{TemplateEmpleados|TemplateCIR}`.

## Paso 8 — Frontend: servicio

`features/certificates/datalake/infraestructure/datalake-master.service.ts`

```ts
export type TemplateKey = 'TemplateEmpleados' | 'TemplateCIR';

// dentro de DataLakeMasterService:
async downloadTemplate(key: TemplateKey): Promise<Blob> {
  try {
    const token = await this.authService.getAccessToken(environment.api.apiScopes);
    const headers = new HttpHeaders({ Authorization: `Bearer ${token}` });
    return await firstValueFrom(
      this.http.get(`${this.apiUrl}/templates/${key}`, { headers, responseType: 'blob' }),
    );
  } catch (error) {
    throw new Error(
      error instanceof HttpErrorResponse && error.status === 404
        ? 'La plantilla no existe.'
        : 'No fue posible descargar la plantilla.',
    );
  }
}
```

## Paso 9 — Frontend: componente

`presentation/datalake-upload/datalake-upload.component.ts`

- Importa `notifyError` junto a `notifySuccess` y `TemplateKey` del servicio.
- Agrega:

```ts
export const TEMPLATE_OPTIONS: readonly { key: TemplateKey; label: string; fileName: string }[] = [
  { key: 'TemplateEmpleados', label: 'Plantilla de empleados', fileName: 'TemplateEmpleados.xlsx' },
  { key: 'TemplateCIR', label: 'Plantilla CIR', fileName: 'TemplateCIR.xlsx' },
];

// dentro de la clase:
readonly templates = TEMPLATE_OPTIONS;
readonly downloadingTemplate = signal<TemplateKey | null>(null);

async downloadTemplate(template: (typeof TEMPLATE_OPTIONS)[number]): Promise<void> {
  if (this.downloadingTemplate()) return;
  this.downloadingTemplate.set(template.key);
  try {
    const blob = await this.service.downloadTemplate(template.key);
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = template.fileName;
    link.click();
    URL.revokeObjectURL(url);
  } catch (error) {
    notifyError(error instanceof Error ? error.message : 'No fue posible descargar la plantilla.');
  } finally {
    this.downloadingTemplate.set(null);
  }
}
```

## Paso 10 — Frontend: HTML y SCSS

En el `.html`, justo antes de `<!-- Pasos -->`:

```html
<div class="dl__templates">
  <span class="dl__label">Plantillas de ejemplo</span>
  @for (template of templates; track template.key) {
    <button type="button" class="dl__template" (click)="downloadTemplate(template)"
      [disabled]="downloadingTemplate() !== null">
      @if (downloadingTemplate() === template.key) {
        <span class="spinner-border spinner-border-sm" aria-hidden="true"></span>
      } @else {
        <i class="fa-solid fa-download" aria-hidden="true"></i>
      }
      {{ template.label }}
    </button>
  }
</div>
```

Al final del `.scss`:

```scss
.dl__templates { display: flex; flex-wrap: wrap; align-items: center; gap: .5rem .75rem; margin-bottom: 1rem; }
.dl__template {
  display: inline-flex; align-items: center; gap: .5rem; padding: .4rem .9rem;
  border: 1px solid #d4a017; border-radius: 999px; background: #fff; color: inherit; cursor: pointer;
  &:hover:not(:disabled) { background: #fff7db; }
  &:disabled { opacity: .6; cursor: not-allowed; }
}
```

## Paso 11 — Verificación

1. `dotnet build`; luego confirma que `typeof(DataLakeTemplateProvider).Assembly.GetManifestResourceNames()` lista `...Resources.Templates.TemplateCIR.xlsx` y `...TemplateEmpleados.xlsx`.
2. `ng build` para validar tipos.
3. Con un usuario `datalake-admin`: descarga ambas plantillas desde la pantalla de carga. Sin el permiso, los endpoints deben dar 403.
4. Opcional: test de `GetAllAsync()` (2 elementos con `Content.Length > 0`) y `GetAsync("x")` → `null`.
5. Opcional: un botón "descargar ambas" con un endpoint que empaquete `GetAllAsync()` en ZIP (`System.IO.Compression.ZipArchive`).
