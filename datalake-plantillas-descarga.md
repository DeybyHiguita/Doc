# Descarga de plantillas del Data Lake (Empleados y CIR)

## 1. Validación de la implementación original

Lo que había (`GetAsync` en `DataLakeFileClient` + `GetTemplate` en `DataLakeController`) **no funcionaba**:

| # | Problema | Efecto |
|---|----------|--------|
| 1 | Los `.xlsx` no estaban marcados como `EmbeddedResource` en el `.csproj` | `GetManifestResourceNames()` vacío → `First()` lanzaba excepción |
| 2 | `GetTemplate` usaba `dataLakeFileClient`, que no existe en el constructor (el campo es `fileClient`) | No compilaba |
| 3 | Ruta `[HttpGet("{key}")]` en `api/datalake` | Choca con rutas existentes (`employees`, `catalogs/...`) y sin permiso |
| 4 | `GetAsync` devolvía un `Stream?` que podía ser `null` y era `async` sin `await` | Warning y posible NRE |
| 5 | Mezclar plantillas locales con un cliente HTTP del Data Lake | Responsabilidad equivocada |
| 6 | Devolvía una sola plantilla, no "las dos" | No cumplía el requisito |

## 2. Qué quedó (ya aplicado)

**Backend**
- `OpainCB.Infraestructure.csproj`: `<EmbeddedResource Include="Features\DataLake\Resources\Templates\*.xlsx" />`.
- `Application/.../DTOs/DataLakeTemplateFileDto.cs` (Key, FileName, ContentType, Content).
- `Application/.../Interfaces/IDataLakeTemplateProvider.cs`: `GetAllAsync()` (las dos) y `GetAsync(key)`.
- `Infraestructure/.../Services/DataLakeTemplateProvider.cs`: lee los recursos embebidos. Registrado como singleton en `InfrastructureServiceRegistration` (fuera de la bandera `Enabled`, no depende del Data Lake).
- `DataLakeMastersController` (`api/datalake-masters`, exige `datalake-admin`):
  - `GET templates` → `[{ key, fileName }]`
  - `GET templates/{key}` → archivo XLSX (`TemplateEmpleados` | `TemplateCIR`), 404 si la clave no existe.
- Se retiró `GetAsync` de `IDataLakeFileClient`/`DataLakeFileClient` y `GetTemplate` de `DataLakeController`.

**Frontend** (`features/certificates/datalake`)
- `DataLakeMasterService.downloadTemplate(key)` → `Blob` (con token Bearer).
- `DataLakeUploadComponent.downloadTemplate(...)`: crea un `<a download>` temporal; errores con `notifyError`.
- HTML: bloque "Plantillas de ejemplo" con dos botones sobre los pasos; estilos `.dl__templates` / `.dl__template` en el SCSS.

## 3. Pasos para completar / verificar

1. `dotnet build` (no pude compilar: el SDK local es .NET 8 y el proyecto es net10).
2. Confirma que los recursos quedaron embebidos: en un `dotnet test`/consola, `typeof(DataLakeTemplateProvider).Assembly.GetManifestResourceNames()` debe listar
   `OpainCB.Infraestructure.Features.DataLake.Resources.Templates.TemplateCIR.xlsx` y `...TemplateEmpleados.xlsx`.
   Si no aparecen, revisa que el `EmbeddedResource` quedó dentro del `<Project>` y la ruta/mayúsculas.
3. `npm install` y `ng build` para validar tipos del frontend.
4. Prueba manual: abrir la pantalla de carga de maestros con un usuario con `datalake-admin` y descargar ambas plantillas; con un usuario sin el permiso el endpoint debe dar 403.
5. (Opcional) Test unitario: `GetAllAsync()` devuelve 2 elementos con `Content.Length > 0`, y `GetAsync("x")` devuelve `null`.
6. (Opcional) Si prefieres un solo botón "Descargar ambas", agrega un endpoint que empaquete `GetAllAsync()` en un ZIP con `System.IO.Compression.ZipArchive`.
