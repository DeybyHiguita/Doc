# Guía: monitor de almacenamiento (SQL + API + Angular)

Pantalla **Almacenamiento** (`/almacenamiento`), solo para el administrador: cuánto ocupan los archivos que la aplicación guarda en el servidor, cuánto espacio queda, qué archivos pesan de más y cómo crece todo **mes a mes**.

> **Prefijo DOCCB:** representa el prefijo real de los proyectos y namespaces; `DOCCbDbContext` es su DbContext (y `TestDOCCbDbContext` el de las pruebas). Reemplácelos al pegar el código.

## Qué hace

| Pregunta | Dónde se responde |
|---|---|
| ¿Cuánto estamos guardando y cuánto espacio queda? | **Espacio disponible**: barra con archivos de la aplicación, otros usos del disco y libre, más la salud (sano / atención / crítico) |
| ¿Cuándo se llena? | Proyección: crecimiento promedio de los últimos 6 meses completos → «alcanza para N meses (mes año)» |
| ¿Cómo evoluciona mes a mes? | **Mes a mes**: barras apiladas por carpeta + línea del acumulado. Debajo, **Evolución del total** (una foto por mes) |
| ¿Dónde está el espacio? | **Por carpeta**, **Por tipo** (extensión) y **Por tamaño** de archivo, y cuántos archivos hacen el 50 % y el 80 % del espacio |
| ¿Cuáles archivos pesan de más? | **Archivos más pesados** con la marca **Atípico**: pesa mucho más de lo normal *para su tipo* |
| ¿Qué es «normal»? | **Qué es normal para cada tipo**: mediana y tamaño desde el cual un archivo es atípico |
| ¿Sobran archivos? | **Archivos sin registro**: están en la carpeta pero ningún registro de la base los usa (solo informativo) |

Acciones: **Analizar ahora** (arranca un análisis en segundo plano y la pantalla lo vigila), filtros por carpeta y «Solo atípicos», y en cada fila **⋯ → Copiar ruta completa / Copiar nombre**.

Quién la usa: los roles con el permiso `almacenamiento` (el script se lo da a **SuperUsuario**). El API responde 403 a los demás.

## Cómo funciona

### Qué carpetas mide

No hay una lista paralela que mantener: se usan las mismas llaves de `appsettings` con las que la aplicación ya guarda archivos. Una llave sin configurar (o una carpeta que no existe en ese ambiente) se omite; si la carpeta está configurada pero no existe, la pantalla lo avisa.

| Carpeta (categoría) | Llave de appsettings | ¿Busca archivos sin registro? |
|---|---|---|
| Adjuntos de solicitudes (`solicitudes`) | `SystemFileServer:RequestsFilePath` | Sí, contra `request_attachments.StoragePath` |
| Imágenes de Puntos Dorados (`puntos-dorados`) | `GoldenProductImages:PhysicalPath` | Sí, contra las URL de las imágenes de producto |
| Archivos de gestión de usuarios (`gestion-usuarios`) | `SystemFileServer:UserManagementFilePath` | Sí, contra los adjuntos del maestro de usuarios |
| Comunicaciones (`comunicaciones`) | `Frontend:AssetsPath` | No: es la carpeta de *assets* del frontend y tiene archivos propios del sitio |
| Otras (opcional) | `StorageMonitor:ExtraRoots` | No |

Si una carpeta está dentro de otra ya medida, se cuenta una sola vez (y la pantalla lo avisa). Los enlaces simbólicos no se siguen.

### Un solo recorrido

El análisis recorre cada carpeta **una vez**, leyendo solo los metadatos (nombre, tamaño, fechas): no abre los archivos y no carga la lista completa en memoria. En esa pasada acumula:

- totales por carpeta, por **mes** (la fecha más antigua entre creación y última modificación, en hora de Colombia), por **extensión** y por **rango de tamaño**;
- los tamaños de cada grupo (carpeta + extensión), que son 8 bytes por archivo;
- los N archivos más pesados (cola de prioridad acotada: nunca crece más que N);
- los archivos sin registro, si la carpeta lo permite.

El resultado se guarda en **una fila** de `storage_scan` (totales en columnas, detalle en JSON). Cada noche se agrega una fila: eso da el historial.

### El algoritmo de archivos atípicos

Un umbral fijo («más de 10 MB») no sirve: 10 MB es normal para una foto y enorme para un PDF. Por eso cada archivo se compara **con los de su mismo tipo y carpeta**:

1. **Grupo:** carpeta + extensión (`solicitudes` + `.pdf`).
2. **Escala logarítmica:** se trabaja con `log10(tamaño)`. Los tamaños de archivos son muy asimétricos (muchos chicos, pocos enormes) y en logaritmo se parecen mucho más a una campana.
3. **Centro y dispersión robustos:** mediana de los logaritmos y **MAD** (mediana de las distancias a la mediana). A diferencia del promedio y la desviación estándar, no se dejan arrastrar por los propios archivos gigantes que se quieren detectar.
4. **Puntaje z modificado:** `z = (log10(tamaño) − mediana) / (MAD / 0,6745)`. Es atípico si **z > 3,5** (umbral clásico de Iglewicz y Hoaglin).
5. **Piso de tamaño** (`StorageMonitor:OutlierMinMb`, 5 MB por defecto): un archivo menor nunca se marca, aunque estadísticamente sea raro. Evita ruido en tipos cuyos archivos son todos diminutos.
6. **Pocos archivos:** un grupo necesita al menos **20** archivos para tener su propia «normalidad». Los tipos con menos se juntan en «otros tipos» de su carpeta; si juntos tampoco llegan a 20, esos archivos quedan «Sin referencia» (siguen apareciendo en la lista de pesados).
7. **Casos límite:** si más de la mitad de los archivos pesan casi igual (MAD = 0), se usa la desviación media absoluta (constante 1,253314). Si todos pesan exactamente lo mismo, no hay nada que medir.

Ejemplo real de las pruebas: 30 PDF de 100 a 129 KB más uno de 2 MB y uno de 20 MB. Mediana ≈ 115 KB, atípico desde ≈ 165 KB; el de 20 MB tiene z ≈ 50 y se marca; el de 2 MB tiene z ≈ 28 pero queda bajo el piso de 5 MB y no se marca. Con archivos reales la dispersión es mayor y el umbral sube.

**Pareto:** además se calcula con cuántos archivos (de mayor a menor) se llega al 50 % y al 80 % del espacio total. Sirve para ver si el problema son unos pocos archivos enormes o millones de archivos pequeños.

### Capacidad y proyección

- **Capacidad:** si configura `StorageMonitor:QuotaGb` (el espacio asignado a la aplicación), todo se compara con ese cupo. Si no, se mide el disco o recurso compartido donde está la primera carpeta (o `StorageMonitor:CapacityPath`): en Windows con `GetDiskFreeSpaceEx`, que sirve también para rutas de red (`\\servidor\recurso`) y respeta las cuotas por usuario; en otros sistemas con `DriveInfo`.
- **Proyección:** promedio de los últimos **6 meses completos** (el mes en curso no cuenta porque está a medias). `Meses para llenarse = espacio libre / crecimiento mensual`.
- **Salud:** *crítico* si está ≥ 90 % usado o se llena en ≤ 2 meses; *atención* si ≥ 75 % o en ≤ 6 meses; *sano* en otro caso; *sin capacidad* si no se pudo leer.

### Lo que hay que saber (límites)

- **«Mes a mes» cuenta lo que sigue en el servidor.** Un archivo borrado desaparece de su mes; el tablero no puede reconstruir lo que ya no existe. Por eso también se guarda una foto por análisis (**Evolución del total**), que desde hoy sí conserva la historia real.
- **No mide DataLake ni SharePoint:** solo carpetas del servidor de la aplicación.
- **La identidad del servicio debe poder leer las carpetas.** Lo que no se puede leer se omite sin error y el total saldría menor al real. Compare el total de una carpeta con el Explorador de archivos la primera vez.
- **Archivos sin registro = informativo.** Se comparan por *nombre de archivo* (los adjuntos de solicitudes y las imágenes de producto llevan un GUID; los archivos de gestión de usuarios, fecha y hora). Un archivo menor a 24 horas nunca se marca (puede estar subiéndose). Si la base consultada no es la del servidor de archivos (por ejemplo, QA apuntando a la carpeta de producción), casi todo saldría «sin registro»: revise antes de borrar. Desde la pantalla no se elimina nada.
- **Las rutas de los adjuntos incluyen el número de documento** de cada persona (carpeta por documento): por eso la pantalla es solo para administradores.
- **Tiempo:** depende del número de archivos y de si es disco local o red. Corre en segundo plano (el botón responde de inmediato) y de noche. Un análisis «Running» de más de 3 horas se da por muerto (reinicio de la aplicación) y deja de bloquear a los siguientes.
- **Varias instancias del API:** la fila `Running` de la base es el candado; cada noche solo una instancia analiza. Si cada instancia tuviera su propio disco local, este monitor solo vería el de la que atiende la petición.
- **Capacidad en Windows:** `GetDiskFreeSpaceEx` se verificó compilando y la lectura equivalente con `DriveInfo` en Linux; en Windows compare «Libre» con el Explorador la primera vez. Si no coincide, use `StorageMonitor:QuotaGb`.

## Configuración (`appsettings`)

Todo es opcional: sin esta sección usa los valores de la derecha. Las llaves de las carpetas (`SystemFileServer:...`, `GoldenProductImages:PhysicalPath`, `Frontend:AssetsPath`) ya existen; no se repiten.

```json
"StorageMonitor": {
  "Enabled": true,
  "ScanHour": 2,
  "OutlierMinMb": 5,
  "LargeFilesCount": 200,
  "QuotaGb": 0,
  "CapacityPath": "",
  "StaleRunningMinutes": 180,
  "ExtraRoots": []
}
```

| Llave | Qué hace | Por defecto |
|---|---|---|
| `Enabled` | Apaga el análisis nocturno y el botón | `true` |
| `ScanHour` | Hora de Colombia (0-23) del análisis diario | `2` |
| `OutlierMinMb` | Un archivo menor a esto nunca es atípico | `5` |
| `LargeFilesCount` | Cuántos archivos pesados se guardan en el detalle (10-1000) | `200` |
| `QuotaGb` | Espacio asignado a la aplicación. `0` = usar la capacidad del disco | `0` |
| `CapacityPath` | Ruta con la que se mide el disco. Vacío = la primera carpeta | vacío |
| `StaleRunningMinutes` | Cuánto tarda un análisis «en ejecución» en darse por muerto | `180` |
| `ExtraRoots` | Otras carpetas: `[{ "Key": "reportes", "Label": "Reportes", "Path": "<ruta>" }]` | vacío |

## Orden de despliegue

1. **SQL** (parte 1): crea `storage_scan` y la página **Almacenamiento**.
2. **API** (parte 2).
3. **Angular** (parte 3). No hay que instalar nada: `chart.js`, `ng2-charts` y `@angular/cdk` ya están en el `package.json`.
4. **Primer uso:** el proceso nocturno no corre al arrancar (un reinicio no debe recorrer un recurso de red). Entre a **Almacenamiento** y pulse **Analizar ahora**; desde esa noche queda automático.

> Si publica Angular antes que el API, la pantalla mostrará el error de carga con el botón **Reintentar**.

Antes de empezar haga un commit en ambos proyectos.

---

## Parte 1. Base de datos

### 1.1 `DOCCB.Infraestructure/Persistence/Scripts SQL/Updates/AlmacenamientoDashboard.sql` (nuevo)

Se puede ejecutar varias veces y funciona igual si ya aplicó (o no) el script del menú administrable: solo agrega la tabla y la página.

```sql
/* =====================================================================
   Almacenamiento: análisis de archivos del servidor y tablero mes a mes
   Base de datos: DB · Esquema: dbo · Motor: SQL Server.
   Idempotente: se puede ejecutar varias veces sin duplicar nada.

   1. Crea dbo.storage_scan: un registro por análisis (diario o manual) con
      el total de archivos/bytes, el disco medido y el detalle en JSON.
   2. Crea la página "Almacenamiento" (path almacenamiento) en Administración
      y se la da a SuperUsuario.

   No cambia ninguna tabla existente. Funciona igual si ya aplicó (o no) el
   script del menú administrable.
   ===================================================================== */
SET NOCOUNT ON;
SET XACT_ABORT ON;
GO

/* 1. Tabla de análisis */
IF OBJECT_ID(N'dbo.storage_scan', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.storage_scan (
        id_storage_scan  INT IDENTITY(1, 1) NOT NULL CONSTRAINT pk_storage_scan PRIMARY KEY,
        started_at       DATETIME2(0)  NOT NULL,
        finished_at      DATETIME2(0)  NULL,
        status           NVARCHAR(20)  NOT NULL,
        triggered_by     NVARCHAR(150) NOT NULL,
        total_files      INT           NOT NULL CONSTRAINT df_storage_scan_total_files DEFAULT (0),
        total_bytes      BIGINT        NOT NULL CONSTRAINT df_storage_scan_total_bytes DEFAULT (0),
        disk_total_bytes BIGINT        NULL,
        disk_free_bytes  BIGINT        NULL,
        capacity_path    NVARCHAR(500) NULL,
        orphan_files     INT           NOT NULL CONSTRAINT df_storage_scan_orphan_files DEFAULT (0),
        orphan_bytes     BIGINT        NOT NULL CONSTRAINT df_storage_scan_orphan_bytes DEFAULT (0),
        error_message    NVARCHAR(1000) NULL,
        details_json     NVARCHAR(MAX) NULL,
        CONSTRAINT ck_storage_scan_status CHECK (status IN (N'Running', N'Completed', N'Failed'))
    );

    CREATE INDEX ix_storage_scan_status_started_at ON dbo.storage_scan (status, started_at);
END;
GO

/* 2. La página "Almacenamiento" para el administrador. */
BEGIN TRANSACTION;

IF NOT EXISTS (SELECT 1 FROM dbo.menu WHERE path IN (N'almacenamiento', N'/almacenamiento'))
BEGIN
    INSERT INTO dbo.menu (name, menu_group, path, icon, id_parent, sort_order)
    SELECT N'Almacenamiento',
           N'Administración',
           N'almacenamiento',
           N'fa-solid fa-hard-drive',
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
            WHERE m.path = N''almacenamiento'';';
END;

DECLARE @superRole INT = (SELECT id FROM dbo.roles WHERE name = N'SuperUsuario');
DECLARE @storagePage INT = (SELECT id_menu FROM dbo.menu WHERE path IN (N'almacenamiento', N'/almacenamiento'));

IF @superRole IS NOT NULL AND @storagePage IS NOT NULL
   AND NOT EXISTS (SELECT 1 FROM dbo.permissions
                   WHERE id_role = @superRole AND id_menu = @storagePage AND is_active = 1)
BEGIN
    INSERT INTO dbo.permissions (id_menu, id_role, is_active, updated_by, updated_date)
    VALUES (@storagePage, @superRole, 1, NULL, SYSDATETIME());
END;

COMMIT TRANSACTION;
GO

/* Verificación */
SELECT N'storage_scan' AS tabla, COUNT(*) AS columnas
FROM sys.columns
WHERE object_id = OBJECT_ID(N'dbo.storage_scan');

SELECT r.name AS rol, m.name AS menu, m.path, p.is_active
FROM dbo.permissions p
JOIN dbo.roles r ON r.id = p.id_role
JOIN dbo.menu  m ON m.id_menu = p.id_menu
WHERE m.path IN (N'almacenamiento', N'/almacenamiento');
GO
```

Ejecútelo en la base. El primer resultado debe mostrar `storage_scan` con 14 columnas y el segundo a `SuperUsuario` con `almacenamiento`. La página queda al final de *Administración*.

---

## Parte 2. API

| Archivo | Acción |
|---|---|
| `DOCCB.Domain/Entities/StorageScan.cs` | Nuevo |
| `DOCCB.Infraestructure/Configurations/StorageScanConfiguration.cs` | Nuevo |
| `DOCCB.Infraestructure/Persistence/Models/DOCCbDbContext.cs` | Agregar 1 línea |
| `DOCCB.Infraestructure/Auditing/AuditCatalog.cs` | Agregar 1 línea |
| `DOCCB.Application/Features/StorageMonitor/Application/` (11 archivos) | Nuevo |
| `DOCCB.Application/ApplicationServiceRegistration.cs` | Agregar 5 líneas |
| `WebApp/Controllers/StorageController.cs` | Nuevo |
| `WebApp/BackgroundServices/StorageScanWorker.cs` | Nuevo |
| `WebApp/Program.cs` | Agregar 1 línea |
| `DOCCB.Infraestructure.Tests/Features/StorageMonitor/` (3 archivos) | Nuevo (opcional) |

No hay migración de EF: la tabla la crea el script de la parte 1.

### 2.1 `DOCCB.Domain/Entities/StorageScan.cs` (nuevo)

```csharp
namespace DOCCB.Domain.Entities
{
    /// <summary>
    /// Un análisis del almacenamiento de archivos del servidor: cuánto ocupan las carpetas de la aplicación,
    /// cuánto espacio queda y cuáles archivos son atípicos. Se guarda uno por ejecución (diaria o manual).
    /// </summary>
    public class StorageScan
    {
        public int Id { get; set; }

        /// <summary>Inicio (UTC).</summary>
        public DateTime StartedAt { get; set; }

        /// <summary>Fin (UTC). Nulo mientras corre.</summary>
        public DateTime? FinishedAt { get; set; }

        /// <summary>Running, Completed o Failed.</summary>
        public string Status { get; set; } = string.Empty;

        /// <summary>Correo de quien lo pidió, o "automático" si lo lanzó el proceso nocturno.</summary>
        public string TriggeredBy { get; set; } = string.Empty;

        public int TotalFiles { get; set; }
        public long TotalBytes { get; set; }

        /// <summary>Capacidad del disco o volumen (bytes). Nulo si el sistema operativo no la entregó.</summary>
        public long? DiskTotalBytes { get; set; }

        /// <summary>Espacio libre del disco o volumen (bytes).</summary>
        public long? DiskFreeBytes { get; set; }

        /// <summary>Ruta con la que se midió el disco.</summary>
        public string? CapacityPath { get; set; }

        /// <summary>Archivos que están en la carpeta pero ningún registro de la base los usa (solo informativo).</summary>
        public int OrphanFiles { get; set; }
        public long OrphanBytes { get; set; }

        public string? ErrorMessage { get; set; }

        /// <summary>Detalle del análisis en JSON (categorías, meses, archivos pesados...). Nulo si falló.</summary>
        public string? DetailsJson { get; set; }
    }
}
```

### 2.2 `DOCCB.Infraestructure/Configurations/StorageScanConfiguration.cs` (nuevo)

```csharp
using DOCCB.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace DOCCB.Infraestructure.Configurations
{
    public class StorageScanConfiguration : IEntityTypeConfiguration<StorageScan>
    {
        public void Configure(EntityTypeBuilder<StorageScan> builder)
        {
            builder.ToTable("storage_scan");
            builder.HasKey(s => s.Id);
            builder.Property(s => s.Id).HasColumnName("id_storage_scan").ValueGeneratedOnAdd();
            builder.Property(s => s.StartedAt).HasColumnName("started_at").HasColumnType("datetime2(0)");
            builder.Property(s => s.FinishedAt).HasColumnName("finished_at").HasColumnType("datetime2(0)");
            builder.Property(s => s.Status).HasColumnName("status").IsRequired().HasMaxLength(20);
            builder.Property(s => s.TriggeredBy).HasColumnName("triggered_by").IsRequired().HasMaxLength(150);
            builder.Property(s => s.TotalFiles).HasColumnName("total_files");
            builder.Property(s => s.TotalBytes).HasColumnName("total_bytes");
            builder.Property(s => s.DiskTotalBytes).HasColumnName("disk_total_bytes");
            builder.Property(s => s.DiskFreeBytes).HasColumnName("disk_free_bytes");
            builder.Property(s => s.CapacityPath).HasColumnName("capacity_path").HasMaxLength(500);
            builder.Property(s => s.OrphanFiles).HasColumnName("orphan_files");
            builder.Property(s => s.OrphanBytes).HasColumnName("orphan_bytes");
            builder.Property(s => s.ErrorMessage).HasColumnName("error_message").HasMaxLength(1000);
            builder.Property(s => s.DetailsJson).HasColumnName("details_json").HasColumnType("nvarchar(max)");

            builder.HasIndex(s => new { s.Status, s.StartedAt })
                .HasDatabaseName("ix_storage_scan_status_started_at");
        }
    }
}
```

### 2.3 `DOCCbDbContext.cs`

Debajo de `public DbSet<AuditLog> AuditLogs { get; set; }` agregue:

```csharp
        public DbSet<StorageScan> StorageScans { get; set; }
```

### 2.4 `DOCCB.Infraestructure/Auditing/AuditCatalog.cs`

Cada análisis guarda un JSON grande: no debe pasar por la auditoría. En el arreglo `NotAudited`, debajo de `nameof(GoldenProductFavorite),` agregue:

```csharp
            nameof(StorageScan),
```

### 2.5 `DOCCB.Application/Features/StorageMonitor/Application/Constants/StorageMonitorConstants.cs` (nuevo)

Los umbrales del algoritmo están aquí: 20 archivos mínimos por grupo y puntaje 3,5.

```csharp
namespace DOCCB.Application.Features.StorageMonitor.Application.Constants
{
    public static class StorageMonitorConstants
    {
        /// <summary>Path de la página en dbo.menu; es la llave del permiso.</summary>
        public const string PagePath = "almacenamiento";

        public const string StatusRunning = "Running";
        public const string StatusCompleted = "Completed";
        public const string StatusFailed = "Failed";

        public const string TriggeredByWorker = "automático";

        // Categorías (una por carpeta que guarda la aplicación).
        public const string CategoryRequests = "solicitudes";
        public const string CategoryGoldenImages = "puntos-dorados";
        public const string CategoryUserManagement = "gestion-usuarios";
        public const string CategoryCommunications = "comunicaciones";

        public const string NoExtension = "(sin extensión)";
        public const string PooledExtension = "(otros tipos)";

        // Mensajes
        public const string UnexpectedError = "Ocurrió un error inesperado en el monitor de almacenamiento.";
        public const string NoRootsConfigured = "No hay carpetas de archivos configuradas o ninguna existe en el servidor.";
        public const string ScanAlreadyRunning = "Ya hay un análisis en ejecución. Espere a que termine.";
        public const string ScanInterrupted = "El análisis se interrumpió (la aplicación se reinició o tardó demasiado).";
        public const string MonitorDisabled = "El monitor de almacenamiento está desactivado (StorageMonitor:Enabled).";

        // Reglas del algoritmo de archivos atípicos.
        /// <summary>Un tipo de archivo necesita al menos estos archivos para tener su propia "normalidad".</summary>
        public const int MinFilesForOwnModel = 20;

        /// <summary>Puntaje z modificado a partir del cual un archivo es atípico (Iglewicz y Hoaglin).</summary>
        public const double OutlierScore = 3.5;

        /// <summary>Un archivo creado hace menos de esto aún puede estar subiéndose: no se marca como huérfano.</summary>
        public static readonly TimeSpan OrphanGracePeriod = TimeSpan.FromHours(24);

        /// <summary>Hora de Colombia respecto a UTC (sin horario de verano).</summary>
        public static readonly TimeSpan ColombiaOffset = TimeSpan.FromHours(-5);
    }
}
```

### 2.6 `DOCCB.Application/Features/StorageMonitor/Application/Options/StorageMonitorOptions.cs` (nuevo)

Lee la sección `StorageMonitor` de `appsettings` con valores por defecto y límites.

```csharp
using Microsoft.Extensions.Configuration;

namespace DOCCB.Application.Features.StorageMonitor.Application.Options
{
    /// <summary>Una carpeta que se mide.</summary>
    /// <param name="Key">Identificador corto (solicitudes, puntos-dorados...).</param>
    /// <param name="Label">Nombre para mostrar.</param>
    /// <param name="Path">Ruta completa en el servidor.</param>
    /// <param name="CheckOrphans">Si se compara con la base para buscar archivos huérfanos.</param>
    public sealed record StorageRoot(string Key, string Label, string Path, bool CheckOrphans);

    /// <summary>
    /// Opciones de la sección "StorageMonitor" de appsettings (todas opcionales).
    /// Las carpetas se toman de las mismas llaves que ya usa la aplicación para guardar archivos.
    /// </summary>
    public sealed class StorageMonitorOptions
    {
        /// <summary>"StorageMonitor:Enabled". Apaga el análisis nocturno y el botón (true por defecto).</summary>
        public bool Enabled { get; init; } = true;

        /// <summary>"StorageMonitor:ScanHour". Hora de Colombia (0-23) del análisis diario. Por defecto 2.</summary>
        public int ScanHour { get; init; } = 2;

        /// <summary>"StorageMonitor:OutlierMinMb". Un archivo menor a esto nunca es atípico. Por defecto 5 MB.</summary>
        public long OutlierMinBytes { get; init; } = 5L * 1024 * 1024;

        /// <summary>"StorageMonitor:LargeFilesCount". Cuántos archivos pesados se guardan en el detalle. Por defecto 200.</summary>
        public int LargeFilesCount { get; init; } = 200;

        /// <summary>"StorageMonitor:QuotaGb". Cupo asignado a la aplicación. 0 = usar la capacidad del disco.</summary>
        public double QuotaGb { get; init; }

        /// <summary>"StorageMonitor:CapacityPath". Ruta para medir el disco. Vacío = la primera carpeta que exista.</summary>
        public string? CapacityPath { get; init; }

        /// <summary>"StorageMonitor:StaleRunningMinutes". Un análisis "en ejecución" más viejo que esto se da por muerto.</summary>
        public int StaleRunningMinutes { get; init; } = 180;

        /// <summary>"StorageMonitor:ExtraRoots": otras carpetas, cada una con Key, Label y Path.</summary>
        public IReadOnlyList<StorageRoot> ExtraRoots { get; init; } = [];

        public static StorageMonitorOptions Read(IConfiguration configuration)
        {
            var section = configuration.GetSection("StorageMonitor");

            var extra = section.GetSection("ExtraRoots").GetChildren()
                .Select(c => new StorageRoot(
                    (c["Key"] ?? string.Empty).Trim().ToLowerInvariant(),
                    (c["Label"] ?? c["Key"] ?? string.Empty).Trim(),
                    (c["Path"] ?? string.Empty).Trim(),
                    CheckOrphans: false))
                .Where(r => r.Key.Length > 0 && r.Path.Length > 0)
                .ToList();

            return new StorageMonitorOptions
            {
                Enabled = section.GetValue("Enabled", true),
                ScanHour = Math.Clamp(section.GetValue("ScanHour", 2), 0, 23),
                OutlierMinBytes = (long)(Math.Max(section.GetValue("OutlierMinMb", 5d), 0) * 1024 * 1024),
                LargeFilesCount = Math.Clamp(section.GetValue("LargeFilesCount", 200), 10, 1000),
                QuotaGb = Math.Max(section.GetValue("QuotaGb", 0d), 0),
                CapacityPath = string.IsNullOrWhiteSpace(section["CapacityPath"]) ? null : section["CapacityPath"]!.Trim(),
                StaleRunningMinutes = Math.Max(section.GetValue("StaleRunningMinutes", 180), 10),
                ExtraRoots = extra
            };
        }
    }
}
```

### 2.7 `DOCCB.Application/Features/StorageMonitor/Application/DTOs/StorageMonitorDtos.cs` (nuevo)

```csharp
namespace DOCCB.Application.Features.StorageMonitor.Application.DTOs
{
    /// <summary>Lo que ocupa una carpeta (categoría).</summary>
    public class StorageCategoryDto
    {
        public string Key { get; set; } = string.Empty;
        public string Label { get; set; } = string.Empty;
        public int Files { get; set; }
        public long Bytes { get; set; }
        public long LargestBytes { get; set; }

        /// <summary>Porcentaje del total de la aplicación (0-100).</summary>
        public double Percent { get; set; }
    }

    /// <summary>Lo que se agregó en un mes (por fecha de creación del archivo) en una categoría.</summary>
    public class StorageMonthDto
    {
        /// <summary>yyyy-MM, hora de Colombia.</summary>
        public string Month { get; set; } = string.Empty;
        public string Category { get; set; } = string.Empty;
        public int Files { get; set; }
        public long Bytes { get; set; }
    }

    public class StorageExtensionDto
    {
        public string Extension { get; set; } = string.Empty;
        public int Files { get; set; }
        public long Bytes { get; set; }
        public double Percent { get; set; }
    }

    public class StorageSizeBucketDto
    {
        public string Label { get; set; } = string.Empty;
        public int Files { get; set; }
        public long Bytes { get; set; }
    }

    /// <summary>Pareto: con cuántos archivos se llega al 50 % y al 80 % del espacio.</summary>
    public class StorageParetoDto
    {
        public int TotalFiles { get; set; }
        public int FilesFor50Percent { get; set; }
        public int FilesFor80Percent { get; set; }
    }

    /// <summary>"Lo normal" de un tipo de archivo dentro de una categoría y cuántos se salen.</summary>
    public class StorageGroupDto
    {
        public string Category { get; set; } = string.Empty;
        public string Extension { get; set; } = string.Empty;
        public int Files { get; set; }
        public long MedianBytes { get; set; }

        /// <summary>Tamaño desde el cual un archivo es atípico en este grupo (nulo si no se pudo calcular).</summary>
        public long? ThresholdBytes { get; set; }
        public int OutlierFiles { get; set; }
        public long OutlierBytes { get; set; }
    }

    public class StorageFileDto
    {
        public string Path { get; set; } = string.Empty;
        public string Name { get; set; } = string.Empty;
        public string Category { get; set; } = string.Empty;
        public string Extension { get; set; } = string.Empty;
        public long Bytes { get; set; }
        public DateTime CreatedAt { get; set; }
        public DateTime ModifiedAt { get; set; }

        /// <summary>Se sale de lo normal de su tipo de archivo.</summary>
        public bool IsOutlier { get; set; }

        /// <summary>Puntaje z modificado (cuántas "desviaciones" por encima de lo normal). Nulo si su grupo no tiene suficientes archivos.</summary>
        public double? Score { get; set; }
    }

    /// <summary>Archivo que está en la carpeta pero ningún registro de la base lo usa.</summary>
    public class StorageOrphanDto
    {
        public string Path { get; set; } = string.Empty;
        public string Name { get; set; } = string.Empty;
        public string Category { get; set; } = string.Empty;
        public long Bytes { get; set; }
        public DateTime ModifiedAt { get; set; }
    }

    /// <summary>Todo el detalle de un análisis. Es lo que se guarda como JSON en storage_scan.details_json.</summary>
    public class StorageScanDetailsDto
    {
        public List<StorageCategoryDto> Categories { get; set; } = [];
        public List<StorageMonthDto> Months { get; set; } = [];
        public List<StorageExtensionDto> Extensions { get; set; } = [];
        public List<StorageSizeBucketDto> SizeBuckets { get; set; } = [];
        public StorageParetoDto Pareto { get; set; } = new();
        public List<StorageGroupDto> Groups { get; set; } = [];
        public List<StorageFileDto> LargeFiles { get; set; } = [];
        public List<StorageOrphanDto> Orphans { get; set; } = [];
        public int OutlierFiles { get; set; }
        public long OutlierBytes { get; set; }
        public long OutlierMinBytes { get; set; }
        public List<string> Warnings { get; set; } = [];
    }

    public class StorageCapacityDto
    {
        /// <summary>"Disco del servidor" o "Cupo configurado". Nulo si no se conoce la capacidad.</summary>
        public string? Source { get; set; }
        public long? TotalBytes { get; set; }
        public long? FreeBytes { get; set; }

        /// <summary>Porcentaje ocupado de la capacidad (0-100). Con disco incluye todo lo que hay en él, no solo la aplicación.</summary>
        public double? UsedPercent { get; set; }

        /// <summary>Porcentaje de la capacidad que ocupan los archivos de la aplicación.</summary>
        public double? AppPercent { get; set; }
        public string? Path { get; set; }
    }

    public class StorageProjectionDto
    {
        /// <summary>Crecimiento promedio por mes, sobre los últimos meses completos.</summary>
        public long MonthlyGrowthBytes { get; set; }
        public int MonthsAveraged { get; set; }
        public double? MonthsToFull { get; set; }

        /// <summary>yyyy-MM estimado en que se llena el espacio libre.</summary>
        public string? EstimatedFullMonth { get; set; }
    }

    public class StorageScanStatusDto
    {
        public int ScanId { get; set; }
        public string Status { get; set; } = string.Empty;
        public DateTime StartedAt { get; set; }
        public DateTime? FinishedAt { get; set; }
        public string TriggeredBy { get; set; } = string.Empty;
        public string? Error { get; set; }
    }

    /// <summary>Todo lo que necesita el tablero.</summary>
    public class StorageOverviewDto
    {
        /// <summary>false si todavía no hay ningún análisis completado.</summary>
        public bool HasScan { get; set; }
        public StorageScanStatusDto? Scan { get; set; }
        public int TotalFiles { get; set; }
        public long TotalBytes { get; set; }

        /// <summary>ok, warning, critical o unknown (sin capacidad conocida).</summary>
        public string Health { get; set; } = "unknown";
        public StorageCapacityDto Capacity { get; set; } = new();
        public StorageProjectionDto? Projection { get; set; }
        public StorageScanDetailsDto Details { get; set; } = new();
        public int OrphanFiles { get; set; }
        public long OrphanBytes { get; set; }
    }

    /// <summary>Foto del último análisis de cada mes: sirve para ver cómo evolucionó el total.</summary>
    public class StorageHistoryPointDto
    {
        public string Month { get; set; } = string.Empty;
        public int ScanId { get; set; }
        public DateTime FinishedAt { get; set; }
        public int TotalFiles { get; set; }
        public long TotalBytes { get; set; }
        public long? DiskTotalBytes { get; set; }
        public long? DiskFreeBytes { get; set; }
    }
}
```

### 2.8 `DOCCB.Application/Features/StorageMonitor/Application/Helpers/StorageStatistics.cs` (nuevo)

El algoritmo de atípicos (`OutlierModel`), el Pareto, el mes de cada archivo, la proyección y la salud. Es código puro: no toca disco ni base de datos.

```csharp
using System.Globalization;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;

namespace DOCCB.Application.Features.StorageMonitor.Application.Helpers
{
    /// <summary>
    /// "Lo normal" de un grupo de archivos y cuánto se aleja un archivo de eso.
    /// Trabaja con log10(tamaño): los tamaños de archivos son muy asimétricos (muchos chicos, pocos enormes)
    /// y en escala logarítmica se parecen mucho más a una campana.
    /// </summary>
    /// <param name="Center">Mediana de log10(tamaño).</param>
    /// <param name="Scale">Dispersión robusta (MAD/0.6745, o la desviación media si el MAD es 0).</param>
    public sealed record OutlierModel(double Center, double Scale)
    {
        /// <summary>Puntaje z modificado: 0 = lo típico, 3.5 = umbral de atípico.</summary>
        public double Score(long bytes) => (Log(bytes) - Center) / Scale;

        /// <summary>Tamaño en bytes desde el cual el puntaje supera el umbral.</summary>
        public long ThresholdBytes
        {
            get
            {
                var log = Center + StorageMonitorConstants.OutlierScore * Scale;
                return log >= 18 ? long.MaxValue : (long)Math.Ceiling(Math.Pow(10, log));
            }
        }

        public bool IsOutlier(long bytes, long minBytes) => bytes >= minBytes && Score(bytes) > StorageMonitorConstants.OutlierScore;

        public static double Log(long bytes) => Math.Log10(Math.Max(bytes, 1));

        /// <summary>
        /// Ajusta el modelo con los tamaños de un grupo. Devuelve nulo si hay pocos archivos
        /// o si todos pesan lo mismo (no hay "normalidad" que medir).
        /// </summary>
        public static OutlierModel? Fit(IReadOnlyCollection<long> sizes)
        {
            if (sizes.Count < StorageMonitorConstants.MinFilesForOwnModel)
            {
                return null;
            }

            var logs = sizes.Select(Log).ToArray();
            var center = StorageStatistics.Median(logs);
            var deviations = logs.Select(x => Math.Abs(x - center)).ToArray();
            var mad = StorageStatistics.Median(deviations);

            double scale;
            if (mad > 1e-9)
            {
                scale = mad / 0.6745;
            }
            else
            {
                // Más de la mitad de los archivos pesan casi igual: se usa la desviación media (constante 1.253314).
                var meanDeviation = deviations.Average();
                if (meanDeviation <= 1e-9)
                {
                    return null;
                }

                scale = 1.253314 * meanDeviation;
            }

            return new OutlierModel(center, scale);
        }
    }

    public static class StorageStatistics
    {
        /// <summary>Cortes de los rangos de tamaño y su nombre.</summary>
        private static readonly (long Upper, string Label)[] Buckets =
        [
            (100L * 1024, "< 100 KB"),
            (1L * 1024 * 1024, "100 KB – 1 MB"),
            (5L * 1024 * 1024, "1 – 5 MB"),
            (25L * 1024 * 1024, "5 – 25 MB"),
            (100L * 1024 * 1024, "25 – 100 MB"),
            (long.MaxValue, "≥ 100 MB"),
        ];

        public static IReadOnlyList<string> BucketLabels { get; } = [.. Buckets.Select(b => b.Label)];

        public static int BucketIndex(long bytes)
        {
            for (var i = 0; i < Buckets.Length; i++)
            {
                if (bytes < Buckets[i].Upper)
                {
                    return i;
                }
            }

            return Buckets.Length - 1;
        }

        /// <summary>
        /// Nombre del archivo de una ruta de Windows, de Linux o de una URL ("https://x/img/ab12.jpg?v=2" → "ab12.jpg").
        /// Con eso se compara lo que hay en disco contra lo que guarda la base.
        /// </summary>
        public static string FileNameOf(string? pathOrUrl)
        {
            if (string.IsNullOrWhiteSpace(pathOrUrl))
            {
                return string.Empty;
            }

            var value = pathOrUrl.Trim().Replace('\\', '/');
            var cut = value.IndexOfAny(['?', '#']);
            if (cut >= 0)
            {
                value = value[..cut];
            }

            return value[(value.LastIndexOf('/') + 1)..];
        }

        public static double Median(double[] values)
        {
            if (values.Length == 0)
            {
                return 0;
            }

            var sorted = (double[])values.Clone();
            Array.Sort(sorted);
            var mid = sorted.Length / 2;
            return sorted.Length % 2 == 1 ? sorted[mid] : (sorted[mid - 1] + sorted[mid]) / 2;
        }

        public static long MedianBytes(IReadOnlyCollection<long> sizes)
        {
            if (sizes.Count == 0)
            {
                return 0;
            }

            var sorted = sizes.ToArray();
            Array.Sort(sorted);
            var mid = sorted.Length / 2;
            return sorted.Length % 2 == 1 ? sorted[mid] : (sorted[mid - 1] + sorted[mid]) / 2;
        }

        /// <summary>Con cuántos archivos (de mayor a menor) se llega al 50 % y al 80 % del espacio total.</summary>
        public static StorageParetoDto Pareto(long[] sizes)
        {
            var result = new StorageParetoDto { TotalFiles = sizes.Length };
            if (sizes.Length == 0)
            {
                return result;
            }

            var sorted = (long[])sizes.Clone();
            Array.Sort(sorted);
            Array.Reverse(sorted);

            var total = sorted.Sum();
            if (total <= 0)
            {
                return result;
            }

            long accumulated = 0;
            for (var i = 0; i < sorted.Length; i++)
            {
                accumulated += sorted[i];
                if (result.FilesFor50Percent == 0 && accumulated * 2 >= total)
                {
                    result.FilesFor50Percent = i + 1;
                }

                if (accumulated * 10 >= total * 8)
                {
                    result.FilesFor80Percent = i + 1;
                    break;
                }
            }

            return result;
        }

        /// <summary>
        /// Mes (yyyy-MM, hora de Colombia) en que el archivo entró al servidor: la fecha más antigua entre
        /// creación y última modificación (al copiar o restaurar archivos, la creación puede ser reciente).
        /// </summary>
        public static string MonthKey(DateTime createdUtc, DateTime modifiedUtc)
        {
            var date = createdUtc.Year < 1990 ? modifiedUtc : (createdUtc < modifiedUtc ? createdUtc : modifiedUtc);
            return (date + StorageMonitorConstants.ColombiaOffset).ToString("yyyy-MM", CultureInfo.InvariantCulture);
        }

        /// <summary>
        /// Crecimiento mensual (promedio de los últimos meses COMPLETOS, hasta 6) y cuándo se llenaría el espacio libre.
        /// Solo cuenta lo que sigue en el servidor: lo que ya se borró no aparece.
        /// </summary>
        public static StorageProjectionDto? Project(IEnumerable<StorageMonthDto> months, long? freeBytes, DateTime nowColombia)
        {
            var currentMonth = nowColombia.ToString("yyyy-MM", CultureInfo.InvariantCulture);
            var perMonth = months
                .GroupBy(m => m.Month)
                .Where(g => string.CompareOrdinal(g.Key, currentMonth) < 0)
                .OrderBy(g => g.Key, StringComparer.Ordinal)
                .Select(g => g.Sum(m => m.Bytes))
                .ToList();

            if (perMonth.Count == 0)
            {
                return null;
            }

            var lastMonths = perMonth.TakeLast(6).ToList();
            var average = (long)lastMonths.Average();
            var projection = new StorageProjectionDto { MonthlyGrowthBytes = average, MonthsAveraged = lastMonths.Count };

            if (freeBytes is { } free && average > 0)
            {
                var monthsToFull = (double)free / average;
                projection.MonthsToFull = Math.Round(monthsToFull, 1);
                var date = new DateTime(nowColombia.Year, nowColombia.Month, 1).AddMonths((int)Math.Min(Math.Ceiling(monthsToFull), 1200));
                projection.EstimatedFullMonth = date.ToString("yyyy-MM", CultureInfo.InvariantCulture);
            }

            return projection;
        }

        /// <summary>critical ≥ 90 % usado o se llena en 2 meses; warning ≥ 75 % o en 6 meses; unknown sin capacidad.</summary>
        public static string Health(double? usedPercent, double? monthsToFull)
        {
            if (usedPercent is null)
            {
                return "unknown";
            }

            if (usedPercent >= 90 || monthsToFull is <= 2)
            {
                return "critical";
            }

            if (usedPercent >= 75 || monthsToFull is <= 6)
            {
                return "warning";
            }

            return "ok";
        }
    }
}
```

### 2.9 `DOCCB.Application/Features/StorageMonitor/Application/Helpers/DiskSpaceReader.cs` (nuevo)

```csharp
using System.Runtime.InteropServices;

namespace DOCCB.Application.Features.StorageMonitor.Application.Helpers
{
    /// <summary>
    /// Capacidad y espacio libre del disco o recurso compartido donde está una carpeta.
    /// En Windows usa GetDiskFreeSpaceEx, que sirve también para rutas de red (\\servidor\recurso):
    /// DriveInfo no las soporta. En otros sistemas usa DriveInfo.
    /// </summary>
    public static class DiskSpaceReader
    {
        [DllImport("kernel32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool GetDiskFreeSpaceEx(
            string directoryName,
            out ulong freeBytesAvailableToCaller,
            out ulong totalNumberOfBytes,
            out ulong totalNumberOfFreeBytes);

        /// <summary>Devuelve false si no se pudo leer (permisos, ruta caída). No lanza excepciones.</summary>
        public static bool TryRead(string path, out long totalBytes, out long freeBytes)
        {
            totalBytes = 0;
            freeBytes = 0;

            try
            {
                if (OperatingSystem.IsWindows())
                {
                    // "Disponible para quien llama" respeta las cuotas por usuario del volumen.
                    if (!GetDiskFreeSpaceEx(path, out var available, out var total, out _))
                    {
                        return false;
                    }

                    totalBytes = (long)total;
                    freeBytes = (long)available;
                    return true;
                }

                var drive = new DriveInfo(path);
                totalBytes = drive.TotalSize;
                freeBytes = drive.AvailableFreeSpace;
                return totalBytes > 0;
            }
            catch (Exception)
            {
                return false;
            }
        }
    }
}
```

### 2.10 `DOCCB.Application/Features/StorageMonitor/Application/Helpers/StorageRootsResolver.cs` (nuevo)

Decide qué carpetas se miden a partir de las llaves que la aplicación ya usa. `System.IO.Directory` va completo porque en este proyecto existe el namespace `Features.Directory`.

```csharp
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.Options;
using Microsoft.Extensions.Configuration;

namespace DOCCB.Application.Features.StorageMonitor.Application.Helpers
{
    /// <summary>
    /// Decide qué carpetas se miden. Usa las mismas llaves de appsettings con las que la aplicación guarda archivos
    /// (no hay una lista paralela que mantener) más las "StorageMonitor:ExtraRoots".
    /// </summary>
    public static class StorageRootsResolver
    {
        public static List<StorageRoot> Resolve(IConfiguration configuration, StorageMonitorOptions options, List<string> warnings)
        {
            var candidates = new List<StorageRoot>
            {
                new(StorageMonitorConstants.CategoryRequests, "Adjuntos de solicitudes",
                    configuration["SystemFileServer:RequestsFilePath"] ?? string.Empty, CheckOrphans: true),
                new(StorageMonitorConstants.CategoryGoldenImages, "Imágenes de Puntos Dorados",
                    configuration["GoldenProductImages:PhysicalPath"] ?? string.Empty, CheckOrphans: true),
                new(StorageMonitorConstants.CategoryUserManagement, "Archivos de gestión de usuarios",
                    configuration["SystemFileServer:UserManagementFilePath"] ?? string.Empty, CheckOrphans: true),
                // Es la carpeta de assets del frontend: tiene archivos propios de la aplicación, por eso no se buscan huérfanos.
                new(StorageMonitorConstants.CategoryCommunications, "Comunicaciones (assets del frontend)",
                    configuration["Frontend:AssetsPath"] ?? string.Empty, CheckOrphans: false),
            };
            candidates.AddRange(options.ExtraRoots);

            var accepted = new List<StorageRoot>();
            foreach (var candidate in candidates)
            {
                if (string.IsNullOrWhiteSpace(candidate.Path))
                {
                    continue; // llave sin configurar: esa carpeta no existe en este ambiente
                }

                string fullPath;
                try
                {
                    fullPath = Path.GetFullPath(candidate.Path.Trim());
                }
                catch (Exception)
                {
                    warnings.Add($"{candidate.Label}: la ruta configurada no es válida.");
                    continue;
                }

                if (!System.IO.Directory.Exists(fullPath))
                {
                    warnings.Add($"{candidate.Label}: la carpeta no existe o no hay acceso desde el servidor.");
                    continue;
                }

                if (accepted.Any(a => a.Key == candidate.Key))
                {
                    warnings.Add($"{candidate.Label}: la llave '{candidate.Key}' está repetida; se ignora.");
                    continue;
                }

                var normalized = candidate with { Path = fullPath };

                // Una carpeta dentro de otra ya medida se contaría dos veces.
                var parent = accepted.FirstOrDefault(a => IsInside(fullPath, a.Path));
                if (parent is not null)
                {
                    warnings.Add($"{candidate.Label}: está dentro de '{parent.Label}' y ya se cuenta allí.");
                    continue;
                }

                var nested = accepted.FirstOrDefault(a => IsInside(a.Path, fullPath));
                if (nested is not null)
                {
                    warnings.Add($"{nested.Label}: está dentro de '{candidate.Label}'; se mide solo '{candidate.Label}'.");
                    accepted.Remove(nested);
                }

                accepted.Add(normalized);
            }

            return accepted;
        }

        /// <summary>true si <paramref name="child"/> es igual o está dentro de <paramref name="parent"/>.</summary>
        public static bool IsInside(string child, string parent)
        {
            var comparison = OperatingSystem.IsWindows() ? StringComparison.OrdinalIgnoreCase : StringComparison.Ordinal;
            var c = child.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar);
            var p = parent.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar);

            return c.Equals(p, comparison)
                   || c.StartsWith(p + Path.DirectorySeparatorChar, comparison)
                   || c.StartsWith(p + Path.AltDirectorySeparatorChar, comparison);
        }
    }
}
```

### 2.11 `DOCCB.Application/Features/StorageMonitor/Application/Interfaces/IStorageMonitorInterfaces.cs` (nuevo)

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;

namespace DOCCB.Application.Features.StorageMonitor.Application.Interfaces
{
    /// <summary>Consultas del tablero de almacenamiento (leen el último análisis completado).</summary>
    public interface IStorageMonitorService
    {
        Task<ResponseDto<StorageOverviewDto>> GetOverviewAsync();

        /// <param name="category">Llave de la categoría (solicitudes, puntos-dorados...). Nulo = todas.</param>
        /// <param name="onlyOutliers">Solo los atípicos.</param>
        /// <param name="take">Cuántos devolver (máximo 1000).</param>
        Task<ResponseDto<List<StorageFileDto>>> GetLargeFilesAsync(string? category, bool onlyOutliers, int take);

        Task<ResponseDto<List<StorageOrphanDto>>> GetOrphansAsync();

        /// <summary>Último análisis de cada mes, de los últimos <paramref name="months"/> meses.</summary>
        Task<ResponseDto<List<StorageHistoryPointDto>>> GetHistoryAsync(int months);

        /// <summary>Estado del análisis más reciente (el que corre ahora o el último que terminó). Nulo si nunca se ha hecho.</summary>
        Task<ResponseDto<StorageScanStatusDto?>> GetStatusAsync();
    }

    /// <summary>Ejecuta un análisis ya registrado (scoped: usa la base de datos).</summary>
    public interface IStorageScanExecutor
    {
        Task RunAsync(int scanId, CancellationToken cancellationToken);
    }

    /// <summary>
    /// Arranca análisis de a uno: registra la fila "Running" y lo ejecuta. Es singleton (lo usan el botón y el proceso nocturno).
    /// </summary>
    public interface IStorageScanRunner
    {
        /// <summary>Lo lanza en segundo plano y responde de inmediato (botón "Analizar ahora").</summary>
        Task<ResponseDto<StorageScanStatusDto>> StartInBackgroundAsync(string triggeredBy);

        /// <summary>Lo ejecuta y espera a que termine (proceso nocturno). Nulo si ya había uno corriendo o está desactivado.</summary>
        Task<StorageScanStatusDto?> RunAndWaitAsync(string triggeredBy, CancellationToken cancellationToken);
    }
}
```

### 2.12 `DOCCB.Application/Features/StorageMonitor/Application/Services/StorageScanner.cs` (nuevo)

El recorrido de carpetas. No usa la base de datos: recibe los nombres de archivo que la base sí usa y devuelve los resultados.

```csharp
using System.IO.Enumeration;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using DOCCB.Application.Features.StorageMonitor.Application.Options;

namespace DOCCB.Application.Features.StorageMonitor.Application.Services
{
    /// <summary>Resultado de recorrer las carpetas.</summary>
    public sealed class StorageScanResult
    {
        public int TotalFiles { get; init; }
        public long TotalBytes { get; init; }
        public int OrphanFiles { get; init; }
        public long OrphanBytes { get; init; }
        public StorageScanDetailsDto Details { get; init; } = new();
    }

    /// <summary>
    /// Recorre las carpetas UNA sola vez, sin cargar la lista de archivos en memoria (solo contadores,
    /// los tamaños por tipo y los N archivos más pesados). No toca la base de datos: se puede probar con carpetas temporales.
    /// </summary>
    public sealed class StorageScanner
    {
        private const int OrphanListCapacity = 200;

        private sealed record FileRecord(string RootKey, string Path, string Name, string Extension, long Size, DateTime CreatedUtc, DateTime ModifiedUtc);

        private sealed class Counter
        {
            public int Files;
            public long Bytes;
            public long Largest;

            public void Add(long bytes)
            {
                Files++;
                Bytes += bytes;
                if (bytes > Largest)
                {
                    Largest = bytes;
                }
            }
        }

        /// <param name="referencedNames">Nombres de archivo que la base de datos sí usa, por categoría. Sin entrada para la categoría = no se buscan huérfanos allí.</param>
        public StorageScanResult Scan(
            IReadOnlyList<StorageRoot> roots,
            StorageMonitorOptions options,
            IReadOnlyDictionary<string, HashSet<string>> referencedNames,
            DateTime utcNow,
            CancellationToken cancellationToken)
        {
            var details = new StorageScanDetailsDto { OutlierMinBytes = options.OutlierMinBytes };
            var categories = roots.ToDictionary(r => r.Key, _ => new Counter());
            var months = new Dictionary<(string Month, string Category), Counter>();
            var extensions = new Dictionary<string, Counter>(StringComparer.Ordinal);
            var buckets = StorageStatistics.BucketLabels.Select(_ => new Counter()).ToArray();
            var sizesByGroup = new Dictionary<(string Category, string Extension), List<long>>();

            var largest = new PriorityQueue<FileRecord, long>();
            var orphans = new PriorityQueue<FileRecord, long>();
            var orphanFiles = 0;
            var orphanBytes = 0L;
            var totalFiles = 0;
            var totalBytes = 0L;

            foreach (var root in roots)
            {
                referencedNames.TryGetValue(root.Key, out var referenced);
                var checkOrphans = root.CheckOrphans && referenced is { Count: > 0 };
                if (root.CheckOrphans && !checkOrphans)
                {
                    details.Warnings.Add($"{root.Label}: no se buscaron huérfanos porque la base no tiene registros de archivos.");
                }

                foreach (var file in Enumerate(root))
                {
                    cancellationToken.ThrowIfCancellationRequested();

                    totalFiles++;
                    totalBytes += file.Size;
                    categories[root.Key].Add(file.Size);
                    Get(months, (StorageStatistics.MonthKey(file.CreatedUtc, file.ModifiedUtc), root.Key)).Add(file.Size);
                    Get(extensions, file.Extension).Add(file.Size);
                    buckets[StorageStatistics.BucketIndex(file.Size)].Add(file.Size);

                    if (!sizesByGroup.TryGetValue((root.Key, file.Extension), out var sizes))
                    {
                        sizes = [];
                        sizesByGroup[(root.Key, file.Extension)] = sizes;
                    }

                    sizes.Add(file.Size);
                    Offer(largest, options.LargeFilesCount, file);

                    if (checkOrphans
                        && !referenced!.Contains(file.Name)
                        && utcNow - file.ModifiedUtc > StorageMonitorConstants.OrphanGracePeriod)
                    {
                        orphanFiles++;
                        orphanBytes += file.Size;
                        Offer(orphans, OrphanListCapacity, file);
                    }
                }
            }

            BuildDetails(details, roots, categories, months, extensions, buckets, sizesByGroup, largest, orphans, options, totalBytes);

            return new StorageScanResult
            {
                TotalFiles = totalFiles,
                TotalBytes = totalBytes,
                OrphanFiles = orphanFiles,
                OrphanBytes = orphanBytes,
                Details = details
            };
        }

        private static void BuildDetails(
            StorageScanDetailsDto details,
            IReadOnlyList<StorageRoot> roots,
            Dictionary<string, Counter> categories,
            Dictionary<(string Month, string Category), Counter> months,
            Dictionary<string, Counter> extensions,
            Counter[] buckets,
            Dictionary<(string Category, string Extension), List<long>> sizesByGroup,
            PriorityQueue<FileRecord, long> largest,
            PriorityQueue<FileRecord, long> orphans,
            StorageMonitorOptions options,
            long totalBytes)
        {
            double Percent(long bytes) => totalBytes == 0 ? 0 : Math.Round(bytes * 100d / totalBytes, 1);

            details.Categories = [.. roots.Select(r => new StorageCategoryDto
            {
                Key = r.Key,
                Label = r.Label,
                Files = categories[r.Key].Files,
                Bytes = categories[r.Key].Bytes,
                LargestBytes = categories[r.Key].Largest,
                Percent = Percent(categories[r.Key].Bytes)
            })];

            details.Months = [.. months
                .OrderBy(m => m.Key.Month, StringComparer.Ordinal).ThenBy(m => m.Key.Category, StringComparer.Ordinal)
                .Select(m => new StorageMonthDto { Month = m.Key.Month, Category = m.Key.Category, Files = m.Value.Files, Bytes = m.Value.Bytes })];

            details.Extensions = [.. extensions
                .OrderByDescending(e => e.Value.Bytes).Take(12)
                .Select(e => new StorageExtensionDto { Extension = e.Key, Files = e.Value.Files, Bytes = e.Value.Bytes, Percent = Percent(e.Value.Bytes) })];

            details.SizeBuckets = [.. buckets.Select((b, i) => new StorageSizeBucketDto
            {
                Label = StorageStatistics.BucketLabels[i],
                Files = b.Files,
                Bytes = b.Bytes
            })];

            details.Pareto = StorageStatistics.Pareto([.. sizesByGroup.Values.SelectMany(s => s)]);

            var models = FitModels(sizesByGroup, details, options.OutlierMinBytes);

            details.LargeFiles = [.. Drain(largest).Select(f =>
            {
                var model = ModelFor(models, f);
                return new StorageFileDto
                {
                    Path = f.Path,
                    Name = f.Name,
                    Category = f.RootKey,
                    Extension = f.Extension,
                    Bytes = f.Size,
                    CreatedAt = f.CreatedUtc,
                    ModifiedAt = f.ModifiedUtc,
                    IsOutlier = model?.IsOutlier(f.Size, options.OutlierMinBytes) ?? false,
                    Score = model is null ? null : Math.Round(model.Score(f.Size), 1)
                };
            })];

            details.Orphans = [.. Drain(orphans).Select(f => new StorageOrphanDto
            {
                Path = f.Path,
                Name = f.Name,
                Category = f.RootKey,
                Bytes = f.Size,
                ModifiedAt = f.ModifiedUtc
            })];
        }

        /// <summary>
        /// Un modelo por (categoría, tipo de archivo) con al menos 20 archivos. Los tipos con menos archivos
        /// se juntan en un modelo "otros tipos" de su categoría (si juntos llegan a 20).
        /// Llena también details.Groups, OutlierFiles y OutlierBytes.
        /// </summary>
        private static Dictionary<(string Category, string Extension), OutlierModel> FitModels(
            Dictionary<(string Category, string Extension), List<long>> sizesByGroup,
            StorageScanDetailsDto details,
            long minBytes)
        {
            var models = new Dictionary<(string Category, string Extension), OutlierModel>();
            var groups = new List<StorageGroupDto>();

            foreach (var byCategory in sizesByGroup.GroupBy(g => g.Key.Category))
            {
                var pooled = new List<long>();
                foreach (var group in byCategory.OrderBy(g => g.Key.Extension, StringComparer.Ordinal))
                {
                    var model = OutlierModel.Fit(group.Value);
                    if (model is null)
                    {
                        pooled.AddRange(group.Value);
                        continue;
                    }

                    models[group.Key] = model;
                    groups.Add(Describe(byCategory.Key, group.Key.Extension, group.Value, model, minBytes));
                }

                if (pooled.Count > 0)
                {
                    var pooledModel = OutlierModel.Fit(pooled);
                    if (pooledModel is not null)
                    {
                        models[(byCategory.Key, StorageMonitorConstants.PooledExtension)] = pooledModel;
                    }

                    groups.Add(Describe(byCategory.Key, StorageMonitorConstants.PooledExtension, pooled, pooledModel, minBytes));
                }
            }

            details.Groups = [.. groups.OrderByDescending(g => g.OutlierBytes).ThenByDescending(g => g.Files).Take(15)];
            details.OutlierFiles = groups.Sum(g => g.OutlierFiles);
            details.OutlierBytes = groups.Sum(g => g.OutlierBytes);
            return models;
        }

        private static StorageGroupDto Describe(string category, string extension, List<long> sizes, OutlierModel? model, long minBytes)
        {
            var outliers = model is null ? [] : sizes.Where(s => model.IsOutlier(s, minBytes)).ToList();
            return new StorageGroupDto
            {
                Category = category,
                Extension = extension,
                Files = sizes.Count,
                MedianBytes = StorageStatistics.MedianBytes(sizes),
                ThresholdBytes = model?.ThresholdBytes,
                OutlierFiles = outliers.Count,
                OutlierBytes = outliers.Sum()
            };
        }

        private static OutlierModel? ModelFor(Dictionary<(string Category, string Extension), OutlierModel> models, FileRecord file) =>
            models.TryGetValue((file.RootKey, file.Extension), out var own)
                ? own
                : models.GetValueOrDefault((file.RootKey, StorageMonitorConstants.PooledExtension));

        /// <summary>Mantiene solo los <paramref name="capacity"/> archivos más grandes (cola de prioridad mínima).</summary>
        private static void Offer(PriorityQueue<FileRecord, long> queue, int capacity, FileRecord file)
        {
            if (queue.Count < capacity)
            {
                queue.Enqueue(file, file.Size);
            }
            else if (queue.TryPeek(out _, out var smallest) && file.Size > smallest)
            {
                queue.Dequeue();
                queue.Enqueue(file, file.Size);
            }
        }

        /// <summary>Saca todo de la cola, del más grande al más chico.</summary>
        private static List<FileRecord> Drain(PriorityQueue<FileRecord, long> queue)
        {
            var list = new List<FileRecord>(queue.Count);
            while (queue.TryDequeue(out var file, out _))
            {
                list.Add(file);
            }

            list.Reverse();
            return list;
        }

        private static Counter Get<TKey>(Dictionary<TKey, Counter> dictionary, TKey key) where TKey : notnull
        {
            if (!dictionary.TryGetValue(key, out var counter))
            {
                counter = new Counter();
                dictionary[key] = counter;
            }

            return counter;
        }

        /// <summary>Recorre la carpeta y subcarpetas sin seguir enlaces simbólicos; lo que no se puede leer se omite.</summary>
        private static IEnumerable<FileRecord> Enumerate(StorageRoot root)
        {
            var enumeration = new EnumerationOptions
            {
                RecurseSubdirectories = true,
                IgnoreInaccessible = true,
                AttributesToSkip = FileAttributes.ReparsePoint,
                ReturnSpecialDirectories = false
            };

            return new FileSystemEnumerable<FileRecord>(root.Path, (ref FileSystemEntry entry) =>
            {
                var name = entry.FileName.ToString();
                var extension = System.IO.Path.GetExtension(name).ToLowerInvariant();
                return new FileRecord(
                    root.Key,
                    entry.ToFullPath(),
                    name,
                    extension.Length == 0 ? StorageMonitorConstants.NoExtension : extension,
                    entry.Length,
                    entry.CreationTimeUtc.UtcDateTime,
                    entry.LastWriteTimeUtc.UtcDateTime);
            }, enumeration)
            {
                ShouldIncludePredicate = (ref FileSystemEntry entry) => !entry.IsDirectory
            };
        }
    }
}
```

### 2.13 `DOCCB.Application/Features/StorageMonitor/Application/Services/StorageScanExecutor.cs` (nuevo)

Ejecuta un análisis: lee de la base los nombres de archivo en uso, recorre, mide el disco y guarda el resultado (`Completed` o `Failed`).

```csharp
using System.Text.Json;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Options;
using DOCCB.Domain.Entities;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;

namespace DOCCB.Application.Features.StorageMonitor.Application.Services
{
    /// <summary>
    /// Ejecuta un análisis: lee de la base los nombres de archivo que sí se usan, recorre las carpetas,
    /// mide el disco y guarda el resultado en la fila de storage_scan (Completed o Failed).
    /// </summary>
    public class StorageScanExecutor(
        ITransactionExecutorHelper transactionHelper,
        IConfiguration configuration,
        ILogger<StorageScanExecutor> logger) : IStorageScanExecutor
    {
        private static readonly JsonSerializerOptions JsonOptions = new(JsonSerializerDefaults.Web);

        private readonly ITransactionExecutorHelper _transactionHelper = transactionHelper;
        private readonly IConfiguration _configuration = configuration;
        private readonly ILogger<StorageScanExecutor> _logger = logger;

        public async Task RunAsync(int scanId, CancellationToken cancellationToken)
        {
            try
            {
                var options = StorageMonitorOptions.Read(_configuration);
                var warnings = new List<string>();
                var roots = StorageRootsResolver.Resolve(_configuration, options, warnings);

                if (roots.Count == 0)
                {
                    await FinishAsync(scanId, scan =>
                    {
                        scan.Status = StorageMonitorConstants.StatusFailed;
                        scan.ErrorMessage = StorageMonitorConstants.NoRootsConfigured;
                    });
                    return;
                }

                var referencedNames = await LoadReferencedNamesAsync(roots);

                // El recorrido es síncrono y puede tardar minutos en un recurso de red: va en un hilo aparte.
                var result = await Task.Run(
                    () => new StorageScanner().Scan(roots, options, referencedNames, DateTime.UtcNow, cancellationToken),
                    cancellationToken);
                result.Details.Warnings.InsertRange(0, warnings);

                var capacityPath = options.CapacityPath ?? roots[0].Path;
                var hasDisk = DiskSpaceReader.TryRead(capacityPath, out var diskTotal, out var diskFree);
                if (!hasDisk)
                {
                    result.Details.Warnings.Add("No se pudo leer la capacidad del disco desde el servidor. Configure StorageMonitor:QuotaGb o StorageMonitor:CapacityPath.");
                }

                var json = JsonSerializer.Serialize(result.Details, JsonOptions);

                await FinishAsync(scanId, scan =>
                {
                    scan.Status = StorageMonitorConstants.StatusCompleted;
                    scan.TotalFiles = result.TotalFiles;
                    scan.TotalBytes = result.TotalBytes;
                    scan.OrphanFiles = result.OrphanFiles;
                    scan.OrphanBytes = result.OrphanBytes;
                    scan.CapacityPath = capacityPath.Length > 500 ? capacityPath[..500] : capacityPath;
                    scan.DiskTotalBytes = hasDisk ? diskTotal : null;
                    scan.DiskFreeBytes = hasDisk ? diskFree : null;
                    scan.DetailsJson = json;
                });

                _logger.LogInformation("Análisis de almacenamiento {ScanId}: {Files} archivos, {Bytes} bytes.", scanId, result.TotalFiles, result.TotalBytes);
            }
            catch (OperationCanceledException)
            {
                await TryFailAsync(scanId, "El análisis se canceló porque la aplicación se está deteniendo.");
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error en el análisis de almacenamiento {ScanId}.", scanId);
                await TryFailAsync(scanId, ex.Message);
            }
        }

        /// <summary>
        /// Nombres de archivo que la base sí usa, por categoría. Solo para las carpetas que se miden y
        /// donde un archivo sin registro realmente sobra (las demás no se buscan).
        /// </summary>
        private async Task<Dictionary<string, HashSet<string>>> LoadReferencedNamesAsync(IReadOnlyList<StorageRoot> roots)
        {
            var wanted = roots.Where(r => r.CheckOrphans).Select(r => r.Key).ToHashSet();

            var result = await _transactionHelper.ExecuteQueryAsync<Dictionary<string, HashSet<string>>>(async unitOfWork =>
            {
                var names = new Dictionary<string, HashSet<string>>();

                if (wanted.Contains(StorageMonitorConstants.CategoryRequests))
                {
                    var paths = await unitOfWork.Repository<RequestAttachment>()
                        .GetListAsync<string>(selector: q => q.Select(a => a.StoragePath));
                    names[StorageMonitorConstants.CategoryRequests] = ToNames(paths);
                }

                if (wanted.Contains(StorageMonitorConstants.CategoryGoldenImages))
                {
                    var urls = await unitOfWork.Repository<GoldenProductImage>()
                        .GetListAsync<string>(selector: q => q.Select(i => i.Url));
                    names[StorageMonitorConstants.CategoryGoldenImages] = ToNames(urls);
                }

                if (wanted.Contains(StorageMonitorConstants.CategoryUserManagement))
                {
                    var paths = await unitOfWork.Repository<UserManagementFileAttachment>()
                        .GetListAsync<string>(selector: q => q.Select(a => a.AttachmentPath));
                    names[StorageMonitorConstants.CategoryUserManagement] = ToNames(paths);
                }

                return names;
            });

            return result ?? [];
        }

        private static HashSet<string> ToNames(IEnumerable<string?> paths) =>
            new(paths.Select(StorageStatistics.FileNameOf).Where(n => n.Length > 0),
                OperatingSystem.IsWindows() ? StringComparer.OrdinalIgnoreCase : StringComparer.Ordinal);

        private async Task FinishAsync(int scanId, Action<StorageScan> apply)
        {
            await _transactionHelper.ExecuteWithTransactionAsync<bool>(async unitOfWork =>
            {
                var scan = await unitOfWork.Repository<StorageScan>().GetAsync(s => s.Id == scanId, disableTracking: false);
                if (scan is null)
                {
                    return false;
                }

                apply(scan);
                scan.FinishedAt = DateTime.UtcNow;
                return true;
            });
        }

        private async Task TryFailAsync(int scanId, string message)
        {
            try
            {
                var text = message.Length > 900 ? message[..900] : message;
                await FinishAsync(scanId, scan =>
                {
                    scan.Status = StorageMonitorConstants.StatusFailed;
                    scan.ErrorMessage = text;
                });
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "No se pudo marcar como fallido el análisis {ScanId}.", scanId);
            }
        }
    }
}
```

### 2.14 `DOCCB.Application/Features/StorageMonitor/Application/Services/StorageScanRunner.cs` (nuevo)

Garantiza un solo análisis a la vez (la fila `Running` es el candado), cierra los que quedaron colgados y lanza el análisis en segundo plano con su propio *scope*. Se registra como **singleton**.

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Options;
using DOCCB.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace DOCCB.Application.Features.StorageMonitor.Application.Services
{
    /// <summary>
    /// Garantiza que corra un solo análisis a la vez (la fila "Running" de la base es el candado) y lo ejecuta
    /// con su propio scope: el botón responde de inmediato y el análisis sigue en segundo plano.
    /// Registrar como Singleton.
    /// </summary>
    public class StorageScanRunner(
        IServiceScopeFactory scopeFactory,
        IConfiguration configuration,
        ILogger<StorageScanRunner> logger) : IStorageScanRunner
    {
        /// <summary>Evita que dos solicitudes simultáneas creen dos filas "Running".</summary>
        private static readonly SemaphoreSlim Gate = new(1, 1);

        private readonly IServiceScopeFactory _scopeFactory = scopeFactory;
        private readonly IConfiguration _configuration = configuration;
        private readonly ILogger<StorageScanRunner> _logger = logger;

        public async Task<ResponseDto<StorageScanStatusDto>> StartInBackgroundAsync(string triggeredBy)
        {
            var begin = await BeginAsync(triggeredBy);
            if (begin.Error is not null)
            {
                return ResponseDtoHelper.CreateErrorResponseDto<StorageScanStatusDto>(begin.Error);
            }

            var scanId = begin.Status!.ScanId;
            _ = Task.Run(() => ExecuteAsync(scanId, CancellationToken.None));
            return ResponseDtoHelper.CreateSuccessResponseDto(begin.Status);
        }

        public async Task<StorageScanStatusDto?> RunAndWaitAsync(string triggeredBy, CancellationToken cancellationToken)
        {
            var begin = await BeginAsync(triggeredBy);
            if (begin.Error is not null)
            {
                _logger.LogInformation("Análisis de almacenamiento no iniciado: {Reason}", begin.Error);
                return null;
            }

            await ExecuteAsync(begin.Status!.ScanId, cancellationToken);
            return begin.Status;
        }

        private sealed record BeginResult(StorageScanStatusDto? Status, string? Error);

        private async Task<BeginResult> BeginAsync(string triggeredBy)
        {
            var options = StorageMonitorOptions.Read(_configuration);
            if (!options.Enabled)
            {
                return new BeginResult(null, StorageMonitorConstants.MonitorDisabled);
            }

            await Gate.WaitAsync();
            try
            {
                using var scope = _scopeFactory.CreateScope();
                var transactionHelper = scope.ServiceProvider.GetRequiredService<ITransactionExecutorHelper>();

                var created = await transactionHelper.ExecuteWithTransactionAsync<StorageScan>(async unitOfWork =>
                {
                    var repository = unitOfWork.Repository<StorageScan>();
                    var now = DateTime.UtcNow;
                    var staleBefore = now.AddMinutes(-options.StaleRunningMinutes);

                    var running = await repository.Query(disableTracking: false)
                        .Where(s => s.Status == StorageMonitorConstants.StatusRunning)
                        .ToListAsync();

                    foreach (var stale in running.Where(s => s.StartedAt < staleBefore))
                    {
                        // Quedó "corriendo" porque la aplicación se reinició a mitad del análisis.
                        stale.Status = StorageMonitorConstants.StatusFailed;
                        stale.FinishedAt = now;
                        stale.ErrorMessage = StorageMonitorConstants.ScanInterrupted;
                    }

                    if (running.Any(s => s.StartedAt >= staleBefore))
                    {
                        return null;
                    }

                    var scan = new StorageScan
                    {
                        StartedAt = now,
                        Status = StorageMonitorConstants.StatusRunning,
                        TriggeredBy = triggeredBy.Length > 150 ? triggeredBy[..150] : triggeredBy
                    };
                    await repository.AddAsync(scan);
                    return scan;
                });

                return created is null
                    ? new BeginResult(null, StorageMonitorConstants.ScanAlreadyRunning)
                    : new BeginResult(new StorageScanStatusDto
                    {
                        ScanId = created.Id,
                        Status = created.Status,
                        StartedAt = DateTime.SpecifyKind(created.StartedAt, DateTimeKind.Utc),
                        TriggeredBy = created.TriggeredBy
                    }, null);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "No se pudo registrar el análisis de almacenamiento.");
                return new BeginResult(null, StorageMonitorConstants.UnexpectedError);
            }
            finally
            {
                Gate.Release();
            }
        }

        private async Task ExecuteAsync(int scanId, CancellationToken cancellationToken)
        {
            try
            {
                // Los servicios son Scoped: se crea un scope por análisis.
                using var scope = _scopeFactory.CreateScope();
                var executor = scope.ServiceProvider.GetRequiredService<IStorageScanExecutor>();
                await executor.RunAsync(scanId, cancellationToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error ejecutando el análisis de almacenamiento {ScanId}.", scanId);
            }
        }
    }
}
```

### 2.15 `DOCCB.Application/Features/StorageMonitor/Application/Services/StorageMonitorService.cs` (nuevo)

Las consultas del tablero. Todo sale del último análisis completado; el cupo (`QuotaGb`) se lee al consultar, así que cambiarlo no exige un nuevo análisis.

```csharp
using System.Globalization;
using System.Text.Json;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Options;
using DOCCB.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;

namespace DOCCB.Application.Features.StorageMonitor.Application.Services
{
    /// <summary>Consultas del tablero: todo sale del último análisis completado (storage_scan).</summary>
    public class StorageMonitorService(ITransactionExecutorHelper transactionHelper, IConfiguration configuration) : IStorageMonitorService
    {
        private const double BytesPerGb = 1024d * 1024 * 1024;
        private static readonly JsonSerializerOptions JsonOptions = new(JsonSerializerDefaults.Web);

        private readonly ITransactionExecutorHelper _transactionHelper = transactionHelper;
        private readonly IConfiguration _configuration = configuration;

        public async Task<ResponseDto<StorageOverviewDto>> GetOverviewAsync()
        {
            var options = StorageMonitorOptions.Read(_configuration);

            return await _transactionHelper.ExecuteQueryAsync<ResponseDto<StorageOverviewDto>>(async unitOfWork =>
            {
                var scan = await LastCompletedAsync(unitOfWork);
                if (scan is null)
                {
                    return ResponseDtoHelper.CreateSuccessResponseDto(new StorageOverviewDto { HasScan = false });
                }

                var details = ReadDetails(scan);
                var capacity = BuildCapacity(scan, options);

                // Las listas largas se piden aparte (large-files y orphans): el tablero carga más rápido.
                details.LargeFiles = [];
                details.Orphans = [];
                var projection = StorageStatistics.Project(details.Months, capacity.FreeBytes, DateTime.UtcNow + StorageMonitorConstants.ColombiaOffset);

                return ResponseDtoHelper.CreateSuccessResponseDto(new StorageOverviewDto
                {
                    HasScan = true,
                    Scan = ToStatus(scan),
                    TotalFiles = scan.TotalFiles,
                    TotalBytes = scan.TotalBytes,
                    Capacity = capacity,
                    Projection = projection,
                    Health = StorageStatistics.Health(capacity.UsedPercent, projection?.MonthsToFull),
                    Details = details,
                    OrphanFiles = scan.OrphanFiles,
                    OrphanBytes = scan.OrphanBytes
                });
            }) ?? Error<StorageOverviewDto>();
        }

        public async Task<ResponseDto<List<StorageFileDto>>> GetLargeFilesAsync(string? category, bool onlyOutliers, int take)
        {
            return await _transactionHelper.ExecuteQueryAsync<ResponseDto<List<StorageFileDto>>>(async unitOfWork =>
            {
                var scan = await LastCompletedAsync(unitOfWork);
                var files = scan is null ? [] : ReadDetails(scan).LargeFiles;

                var key = category?.Trim().ToLowerInvariant();
                var filtered = files
                    .Where(f => string.IsNullOrEmpty(key) || f.Category == key)
                    .Where(f => !onlyOutliers || f.IsOutlier)
                    .OrderByDescending(f => f.Bytes)
                    .Take(Math.Clamp(take, 1, 1000))
                    .ToList();

                return ResponseDtoHelper.CreateSuccessResponseDto(filtered);
            }) ?? Error<List<StorageFileDto>>();
        }

        public async Task<ResponseDto<List<StorageOrphanDto>>> GetOrphansAsync()
        {
            return await _transactionHelper.ExecuteQueryAsync<ResponseDto<List<StorageOrphanDto>>>(async unitOfWork =>
            {
                var scan = await LastCompletedAsync(unitOfWork);
                return ResponseDtoHelper.CreateSuccessResponseDto(scan is null ? [] : ReadDetails(scan).Orphans);
            }) ?? Error<List<StorageOrphanDto>>();
        }

        public async Task<ResponseDto<List<StorageHistoryPointDto>>> GetHistoryAsync(int months)
        {
            var since = DateTime.UtcNow.AddMonths(-Math.Clamp(months, 1, 60));

            return await _transactionHelper.ExecuteQueryAsync<ResponseDto<List<StorageHistoryPointDto>>>(async unitOfWork =>
            {
                // Sin DetailsJson: solo las columnas livianas.
                var rows = await unitOfWork.Repository<StorageScan>().Query()
                    .Where(s => s.Status == StorageMonitorConstants.StatusCompleted && s.FinishedAt != null && s.FinishedAt >= since)
                    .OrderBy(s => s.FinishedAt)
                    .Select(s => new { s.Id, s.FinishedAt, s.TotalFiles, s.TotalBytes, s.DiskTotalBytes, s.DiskFreeBytes })
                    .ToListAsync();

                var points = rows
                    .Select(r => new
                    {
                        Row = r,
                        Month = (r.FinishedAt!.Value + StorageMonitorConstants.ColombiaOffset).ToString("yyyy-MM", CultureInfo.InvariantCulture)
                    })
                    .GroupBy(x => x.Month)
                    .Select(g => g.Last())
                    .Select(x => new StorageHistoryPointDto
                    {
                        Month = x.Month,
                        ScanId = x.Row.Id,
                        FinishedAt = DateTime.SpecifyKind(x.Row.FinishedAt!.Value, DateTimeKind.Utc),
                        TotalFiles = x.Row.TotalFiles,
                        TotalBytes = x.Row.TotalBytes,
                        DiskTotalBytes = x.Row.DiskTotalBytes,
                        DiskFreeBytes = x.Row.DiskFreeBytes
                    })
                    .ToList();

                return ResponseDtoHelper.CreateSuccessResponseDto(points);
            }) ?? Error<List<StorageHistoryPointDto>>();
        }

        public async Task<ResponseDto<StorageScanStatusDto?>> GetStatusAsync()
        {
            return await _transactionHelper.ExecuteQueryAsync<ResponseDto<StorageScanStatusDto?>>(async unitOfWork =>
            {
                var scan = await unitOfWork.Repository<StorageScan>().Query()
                    .OrderByDescending(s => s.Id)
                    .Select(s => new StorageScan
                    {
                        Id = s.Id,
                        Status = s.Status,
                        StartedAt = s.StartedAt,
                        FinishedAt = s.FinishedAt,
                        TriggeredBy = s.TriggeredBy,
                        ErrorMessage = s.ErrorMessage
                    })
                    .FirstOrDefaultAsync();

                return ResponseDtoHelper.CreateSuccessResponseDto<StorageScanStatusDto?>(scan is null ? null : ToStatus(scan));
            }) ?? Error<StorageScanStatusDto?>();
        }

        private static async Task<StorageScan?> LastCompletedAsync(IUnitOfWork unitOfWork) =>
            await unitOfWork.Repository<StorageScan>().Query()
                .Where(s => s.Status == StorageMonitorConstants.StatusCompleted)
                .OrderByDescending(s => s.StartedAt)
                .FirstOrDefaultAsync();

        private static StorageScanDetailsDto ReadDetails(StorageScan scan)
        {
            if (string.IsNullOrWhiteSpace(scan.DetailsJson))
            {
                return new StorageScanDetailsDto();
            }

            try
            {
                return JsonSerializer.Deserialize<StorageScanDetailsDto>(scan.DetailsJson, JsonOptions) ?? new StorageScanDetailsDto();
            }
            catch (JsonException)
            {
                return new StorageScanDetailsDto();
            }
        }

        /// <summary>
        /// Capacidad contra la que se compara: el cupo configurado (QuotaGb) o, si no hay, el disco medido en el análisis.
        /// El cupo se lee de la configuración al consultar, así que cambiarlo no exige un nuevo análisis.
        /// </summary>
        private static StorageCapacityDto BuildCapacity(StorageScan scan, StorageMonitorOptions options)
        {
            if (options.QuotaGb > 0)
            {
                var quota = (long)(options.QuotaGb * BytesPerGb);
                return new StorageCapacityDto
                {
                    Source = "Cupo configurado",
                    TotalBytes = quota,
                    FreeBytes = Math.Max(quota - scan.TotalBytes, 0),
                    UsedPercent = Percent(scan.TotalBytes, quota),
                    AppPercent = Percent(scan.TotalBytes, quota),
                    Path = null
                };
            }

            if (scan.DiskTotalBytes is > 0 && scan.DiskFreeBytes is not null)
            {
                var total = scan.DiskTotalBytes.Value;
                var free = scan.DiskFreeBytes.Value;
                return new StorageCapacityDto
                {
                    Source = "Disco del servidor",
                    TotalBytes = total,
                    FreeBytes = free,
                    UsedPercent = Percent(total - free, total),
                    AppPercent = Percent(scan.TotalBytes, total),
                    Path = scan.CapacityPath
                };
            }

            return new StorageCapacityDto();
        }

        private static double Percent(long part, long whole) =>
            whole <= 0 ? 0 : Math.Round(Math.Clamp(part * 100d / whole, 0, 100), 1);

        private static StorageScanStatusDto ToStatus(StorageScan scan) => new()
        {
            ScanId = scan.Id,
            Status = scan.Status,
            StartedAt = DateTime.SpecifyKind(scan.StartedAt, DateTimeKind.Utc),
            FinishedAt = scan.FinishedAt is null ? null : DateTime.SpecifyKind(scan.FinishedAt.Value, DateTimeKind.Utc),
            TriggeredBy = scan.TriggeredBy,
            Error = scan.ErrorMessage
        };

        private static ResponseDto<T> Error<T>() => ResponseDtoHelper.CreateErrorResponseDto<T>(StorageMonitorConstants.UnexpectedError);
    }
}
```

### 2.16 `DOCCB.Application/ApplicationServiceRegistration.cs`

**1.** Debajo de `using DOCCB.Application.Features.WellnessReaction.Application.Services;` agregue:

```csharp
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Services;
```

**2.** Debajo de `services.AddScoped<IAuditLogService, AuditLogService>();` agregue:

```csharp
            services.AddScoped<IStorageMonitorService, StorageMonitorService>();
            services.AddScoped<IStorageScanExecutor, StorageScanExecutor>();
            services.AddSingleton<IStorageScanRunner, StorageScanRunner>();
```

### 2.17 `WebApp/Controllers/StorageController.cs` (nuevo)

`[RequirePermission("almacenamiento")]` en la clase: solo entra quien tenga la página **Almacenamiento**. Seis acciones: `overview`, `large-files`, `orphans`, `history`, `status` y `POST scan`.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.WebApp.Authorization;
using DOCCB.WebApp.Common;
using DOCCB.WebApp.Common.Helper;

namespace DOCCB.WebApp.Controllers
{
    /// <summary>Tablero de almacenamiento: solo para roles con la página "almacenamiento".</summary>
    [ApiController]
    [Route("api/[controller]")]
    [Authorize]
    [RequirePermission(StorageMonitorConstants.PagePath)]
    public class StorageController(IStorageMonitorService storageMonitorService, IStorageScanRunner storageScanRunner) : ControllerBase
    {
        private readonly IStorageMonitorService _storageMonitorService = storageMonitorService;
        private readonly IStorageScanRunner _storageScanRunner = storageScanRunner;

        /// <summary>Todo lo del tablero (último análisis completado).</summary>
        [HttpGet("overview")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetOverview()
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageMonitorService.GetOverviewAsync();
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al cargar el almacenamiento" });
            }
        }

        /// <summary>Archivos más pesados, con la marca de atípicos.</summary>
        /// <param name="category">solicitudes, puntos-dorados, gestion-usuarios, comunicaciones... (vacío = todas).</param>
        /// <param name="onlyOutliers">Solo los atípicos.</param>
        /// <param name="take">Cuántos devolver (máximo 1000).</param>
        [HttpGet("large-files")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetLargeFiles([FromQuery] string? category, [FromQuery] bool onlyOutliers = false, [FromQuery] int take = 50)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageMonitorService.GetLargeFilesAsync(category, onlyOutliers, take);
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al cargar los archivos pesados" });
            }
        }

        /// <summary>Archivos que están en la carpeta pero ningún registro de la base usa (solo informativo).</summary>
        [HttpGet("orphans")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetOrphans()
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageMonitorService.GetOrphansAsync();
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al cargar los archivos huérfanos" });
            }
        }

        /// <summary>Último análisis de cada mes (evolución del total).</summary>
        /// <param name="months">Cuántos meses hacia atrás (1-60).</param>
        [HttpGet("history")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetHistory([FromQuery] int months = 12)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageMonitorService.GetHistoryAsync(months);
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al cargar el historial" });
            }
        }

        /// <summary>Estado del análisis más reciente. El tablero lo consulta cada pocos segundos mientras uno corre.</summary>
        [HttpGet("status")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetStatus()
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageMonitorService.GetStatusAsync();
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al consultar el estado del análisis" });
            }
        }

        /// <summary>Inicia un análisis en segundo plano ("Analizar ahora"). Responde de inmediato; si ya hay uno corriendo, responde con error.</summary>
        [HttpPost("scan")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> StartScan()
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _storageScanRunner.StartInBackgroundAsync(authenticatedUserInfo.Email);
                return Ok(result);
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al iniciar el análisis" });
            }
        }
    }
}
```

### 2.18 `WebApp/BackgroundServices/StorageScanWorker.cs` (nuevo)

Una vez al día a la hora de `StorageMonitor:ScanHour` (hora de Colombia). No analiza al arrancar.

```csharp
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Options;

namespace DOCCB.WebApp.BackgroundServices
{
    /// <summary>
    /// Almacenamiento: analiza las carpetas de archivos una vez al día (a la hora "StorageMonitor:ScanHour",
    /// hora de Colombia, 2:00 por defecto). No analiza al arrancar: un reinicio no debe recorrer un recurso de red.
    /// Se desactiva con "StorageMonitor:Enabled": false.
    /// </summary>
    public class StorageScanWorker(
        IStorageScanRunner runner,
        IConfiguration configuration,
        ILogger<StorageScanWorker> logger) : BackgroundService
    {
        protected override async Task ExecuteAsync(CancellationToken stoppingToken)
        {
            while (!stoppingToken.IsCancellationRequested)
            {
                var options = StorageMonitorOptions.Read(configuration);

                try
                {
                    await Task.Delay(DelayUntilNextRun(options.ScanHour), stoppingToken);
                }
                catch (OperationCanceledException)
                {
                    return;
                }

                try
                {
                    // Con Enabled = false el runner no inicia nada; se vuelve a revisar mañana.
                    await runner.RunAndWaitAsync(StorageMonitorConstants.TriggeredByWorker, stoppingToken);
                }
                catch (OperationCanceledException)
                {
                    return;
                }
                catch (Exception ex)
                {
                    // Un fallo no debe tumbar la aplicación: se reintenta mañana.
                    logger.LogError(ex, "Error en el análisis diario de almacenamiento.");
                }
            }
        }

        private static TimeSpan DelayUntilNextRun(int hour)
        {
            var nowColombia = DateTime.UtcNow + StorageMonitorConstants.ColombiaOffset;
            var next = nowColombia.Date.AddHours(hour);
            if (next <= nowColombia)
            {
                next = next.AddDays(1);
            }

            return next - nowColombia;
        }
    }
}
```

### 2.19 `WebApp/Program.cs`

Debajo de `builder.Services.AddHostedService<GoldenPointsExpirationWorker>();` agregue:

```csharp
// Almacenamiento: análisis diario de las carpetas de archivos
builder.Services.AddHostedService<StorageScanWorker>();
```

(`using DOCCB.WebApp.BackgroundServices;` ya está en el archivo.)

### 2.20 Pruebas (opcional) `DOCCB.Infraestructure.Tests/Features/StorageMonitor/`

52 casos. Usan SQLite y carpetas temporales (los archivos grandes son dispersos: no ocupan disco). La prueba de servicio usa un archivo SQLite temporal y no una base en memoria porque el análisis de fondo y la prueba que lo vigila usan conexiones distintas a la vez.

### 2.20.1 `DOCCB.Infraestructure.Tests/Features/StorageMonitor/StorageStatisticsTests.cs`

```csharp
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.StorageMonitor;

/// <summary>El algoritmo de archivos atípicos y las cuentas del tablero, sin disco ni base de datos.</summary>
public sealed class StorageStatisticsTests
{
    [Fact]
    public void Fit_NeedsAtLeastTwentyFiles()
    {
        Assert.Null(OutlierModel.Fit(Enumerable.Range(1, 19).Select(i => 1000L + i).ToList()));
        Assert.NotNull(OutlierModel.Fit(Enumerable.Range(1, 20).Select(i => 1000L + i * 10).ToList()));
    }

    [Fact]
    public void Fit_WhenAllFilesWeighTheSame_HasNothingToMeasure()
    {
        Assert.Null(OutlierModel.Fit(Enumerable.Repeat(2048L, 40).ToList()));
    }

    [Fact]
    public void Outlier_IsRelativeToTheTypeOfFile()
    {
        // Fotos de ~8 MB: 11 MB es normal. PDFs de ~100 KB: 11 MB es enorme.
        var photos = Enumerable.Range(0, 25).Select(i => 8_000_000L + i * 100_000).ToList();
        var pdfs = Enumerable.Range(0, 30).Select(i => 100_000L + i * 1_000).ToList();
        var photoModel = OutlierModel.Fit(photos)!;
        var pdfModel = OutlierModel.Fit(pdfs)!;

        const long elevenMb = 11_000_000;
        Assert.False(photoModel.IsOutlier(elevenMb, 1_000_000));
        Assert.True(pdfModel.IsOutlier(elevenMb, 1_000_000));
        Assert.True(photoModel.ThresholdBytes > elevenMb);
        Assert.True(pdfModel.ThresholdBytes < elevenMb);
    }

    [Fact]
    public void Outlier_RespectsTheMinimumSizeFloor()
    {
        var pdfs = Enumerable.Range(0, 30).Select(i => 100_000L + i * 1_000).ToList();
        var model = OutlierModel.Fit(pdfs)!;

        const long twoMb = 2_000_000;
        Assert.True(model.Score(twoMb) > 3.5);               // estadísticamente raro...
        Assert.False(model.IsOutlier(twoMb, 5_000_000));     // ...pero por debajo del piso de 5 MB no se marca
    }

    [Fact]
    public void Fit_WhenMoreThanHalfWeighTheSame_UsesMeanDeviationInsteadOfMad()
    {
        var sizes = Enumerable.Repeat(1_000L, 30).Concat(Enumerable.Repeat(100_000L, 5)).ToList();
        var model = OutlierModel.Fit(sizes)!;

        Assert.True(model.IsOutlier(100_000, 0));
        Assert.False(model.IsOutlier(1_000, 0));
    }

    [Fact]
    public void Pareto_CountsTheFilesThatMakeUpHalfAndEightyPercent()
    {
        var pareto = StorageStatistics.Pareto([500, 4000, 1000, 2000]);

        Assert.Equal(4, pareto.TotalFiles);
        Assert.Equal(1, pareto.FilesFor50Percent);  // 4000 de 7500 = 53 %
        Assert.Equal(2, pareto.FilesFor80Percent);  // 6000 de 7500 = 80 %
        Assert.Equal(0, StorageStatistics.Pareto([]).FilesFor50Percent);
    }

    [Theory]
    [InlineData(0L, 0)]
    [InlineData(102_399L, 0)]
    [InlineData(102_400L, 1)]
    [InlineData(5_242_880L, 3)]
    [InlineData(104_857_600L, 5)]
    public void BucketIndex_SplitsBySize(long bytes, int expected)
    {
        Assert.Equal(expected, StorageStatistics.BucketIndex(bytes));
    }

    [Fact]
    public void MonthKey_UsesColombiaTimeAndTheOldestDate()
    {
        // 1 de marzo 04:00 UTC = 28 de febrero 23:00 en Colombia.
        Assert.Equal("2026-02", StorageStatistics.MonthKey(new DateTime(2026, 3, 1, 4, 0, 0, DateTimeKind.Utc), new DateTime(2026, 4, 10, 0, 0, 0, DateTimeKind.Utc)));
        // Si la creación es posterior (archivo copiado), manda la modificación.
        Assert.Equal("2026-01", StorageStatistics.MonthKey(new DateTime(2026, 6, 1, 0, 0, 0, DateTimeKind.Utc), new DateTime(2026, 1, 20, 12, 0, 0, DateTimeKind.Utc)));
        // Sistemas sin fecha de creación entregan el año 1601.
        Assert.Equal("2026-05", StorageStatistics.MonthKey(new DateTime(1601, 1, 1, 0, 0, 0, DateTimeKind.Utc), new DateTime(2026, 5, 15, 12, 0, 0, DateTimeKind.Utc)));
    }

    [Theory]
    [InlineData(@"C:\files\requests\1012\abc_0f.pdf", "abc_0f.pdf")]
    [InlineData("/srv/files/abc_0f.pdf", "abc_0f.pdf")]
    [InlineData("https://host/img/products/aa11.jpg?v=3#x", "aa11.jpg")]
    [InlineData("plain.png", "plain.png")]
    [InlineData("", "")]
    [InlineData(null, "")]
    public void FileNameOf_WorksWithWindowsLinuxAndUrls(string? value, string expected)
    {
        Assert.Equal(expected, StorageStatistics.FileNameOf(value));
    }

    [Fact]
    public void Project_AveragesTheLastSixFullMonthsAndIgnoresTheCurrentOne()
    {
        const long gb = 1024L * 1024 * 1024;
        var months = new List<StorageMonthDto>
        {
            new() { Month = "2026-01", Category = "a", Bytes = 5 * gb },   // fuera de los últimos 6
            new() { Month = "2026-03", Category = "a", Bytes = 1 * gb },
            new() { Month = "2026-04", Category = "a", Bytes = 1 * gb },
            new() { Month = "2026-05", Category = "a", Bytes = gb / 2 },
            new() { Month = "2026-05", Category = "b", Bytes = gb / 2 },   // los meses suman todas las categorías
            new() { Month = "2026-06", Category = "a", Bytes = 1 * gb },
            new() { Month = "2026-07", Category = "a", Bytes = 1 * gb },
            new() { Month = "2026-08", Category = "a", Bytes = 1 * gb },
            new() { Month = "2026-09", Category = "a", Bytes = 100 * gb }, // mes en curso: se ignora
        };

        var projection = StorageStatistics.Project(months, 12 * gb, new DateTime(2026, 9, 15));

        Assert.NotNull(projection);
        Assert.Equal(gb, projection.MonthlyGrowthBytes);
        Assert.Equal(6, projection.MonthsAveraged);
        Assert.Equal(12.0, projection.MonthsToFull);
        Assert.Equal("2027-09", projection.EstimatedFullMonth);
    }

    [Fact]
    public void Project_WithoutFullMonths_ReturnsNull()
    {
        var months = new List<StorageMonthDto> { new() { Month = "2026-09", Category = "a", Bytes = 100 } };
        Assert.Null(StorageStatistics.Project(months, 1000, new DateTime(2026, 9, 15)));
    }

    [Fact]
    public void Project_WithoutGrowth_HasNoFullDate()
    {
        var months = new List<StorageMonthDto> { new() { Month = "2026-08", Category = "a", Bytes = 0 } };
        var projection = StorageStatistics.Project(months, 1000, new DateTime(2026, 9, 15));

        Assert.NotNull(projection);
        Assert.Null(projection.MonthsToFull);
        Assert.Null(projection.EstimatedFullMonth);
    }

    [Theory]
    [InlineData(null, null, "unknown")]
    [InlineData(40.0, 30.0, "ok")]
    [InlineData(40.0, null, "ok")]
    [InlineData(76.0, 30.0, "warning")]
    [InlineData(40.0, 5.0, "warning")]
    [InlineData(91.0, 30.0, "critical")]
    [InlineData(40.0, 2.0, "critical")]
    public void Health_ByUsageAndMonthsLeft(double? used, double? monthsToFull, string expected)
    {
        Assert.Equal(expected, StorageStatistics.Health(used, monthsToFull));
    }
}
```

### 2.20.2 `DOCCB.Infraestructure.Tests/Features/StorageMonitor/StorageScannerTests.cs`

```csharp
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.Helpers;
using DOCCB.Application.Features.StorageMonitor.Application.Options;
using DOCCB.Application.Features.StorageMonitor.Application.Services;
using Microsoft.Extensions.Configuration;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.StorageMonitor;

/// <summary>El recorrido de carpetas con archivos reales en una carpeta temporal (los grandes son dispersos: no ocupan disco).</summary>
public sealed class StorageScannerTests : IDisposable
{
    private static readonly DateTime Now = new(2026, 12, 9, 12, 0, 0, DateTimeKind.Utc);
    private static readonly IReadOnlyDictionary<string, HashSet<string>> NoReferences = new Dictionary<string, HashSet<string>>();

    private readonly string _temp = Path.Combine(Path.GetTempPath(), "storage-tests-" + Guid.NewGuid().ToString("N"));

    public StorageScannerTests() => Directory.CreateDirectory(_temp);

    public void Dispose()
    {
        if (Directory.Exists(_temp))
        {
            Directory.Delete(_temp, recursive: true);
        }
    }

    private string Folder(string name) => Directory.CreateDirectory(Path.Combine(_temp, name)).FullName;

    private static string MakeFile(string folder, string name, long size, DateTime? modifiedUtc = null)
    {
        Directory.CreateDirectory(folder);
        var path = Path.Combine(folder, name);
        using (var stream = new FileStream(path, FileMode.Create))
        {
            stream.SetLength(size);
        }

        File.SetLastWriteTimeUtc(path, modifiedUtc ?? Now.AddDays(-1));
        return path;
    }

    private static StorageMonitorOptions Options(long minBytes = 5 * 1024 * 1024, int largeFiles = 200) =>
        new() { OutlierMinBytes = minBytes, LargeFilesCount = largeFiles };

    private static StorageScanResult Scan(IReadOnlyList<StorageRoot> roots, StorageMonitorOptions options,
        IReadOnlyDictionary<string, HashSet<string>>? references = null, CancellationToken token = default) =>
        new StorageScanner().Scan(roots, options, references ?? NoReferences, Now, token);

    [Fact]
    public void Scan_CountsFilesAndBytesByCategoryMonthAndExtension()
    {
        var requests = Folder("requests");
        var comms = Folder("comms");
        MakeFile(requests, "x.pdf", 1000, new DateTime(2026, 1, 15, 15, 0, 0, DateTimeKind.Utc));
        MakeFile(Path.Combine(requests, "sub", "deep"), "y.pdf", 2000, new DateTime(2026, 2, 10, 15, 0, 0, DateTimeKind.Utc));
        MakeFile(requests, "noext", 500, new DateTime(2026, 2, 12, 15, 0, 0, DateTimeKind.Utc));
        MakeFile(comms, "i.PNG", 4000, new DateTime(2026, 2, 20, 15, 0, 0, DateTimeKind.Utc));

        var result = Scan(
            [new("solicitudes", "Solicitudes", requests, false), new("comunicaciones", "Comunicaciones", comms, false)],
            Options());

        Assert.Equal(4, result.TotalFiles);
        Assert.Equal(7500, result.TotalBytes);

        var categories = result.Details.Categories.ToDictionary(c => c.Key);
        Assert.Equal((3, 3500L, 2000L), (categories["solicitudes"].Files, categories["solicitudes"].Bytes, categories["solicitudes"].LargestBytes));
        Assert.Equal((1, 4000L), (categories["comunicaciones"].Files, categories["comunicaciones"].Bytes));
        Assert.Equal(46.7, categories["solicitudes"].Percent);

        Assert.Equal(
            [("2026-01", "solicitudes", 1, 1000L), ("2026-02", "comunicaciones", 1, 4000L), ("2026-02", "solicitudes", 2, 2500L)],
            result.Details.Months.Select(m => (m.Month, m.Category, m.Files, m.Bytes)));

        var extensions = result.Details.Extensions.ToDictionary(e => e.Extension);
        Assert.Equal(2, extensions[".pdf"].Files);
        Assert.Equal(3000, extensions[".pdf"].Bytes);
        Assert.Equal(4000, extensions[".png"].Bytes);   // la extensión se agrupa en minúscula
        Assert.Equal(1, extensions["(sin extensión)"].Files);

        Assert.Equal(4, result.Details.SizeBuckets[0].Files);
        Assert.Equal(1, result.Details.Pareto.FilesFor50Percent);
        Assert.Equal(2, result.Details.Pareto.FilesFor80Percent);
        Assert.Equal([4000L, 2000L, 1000L, 500L], result.Details.LargeFiles.Select(f => f.Bytes));
        Assert.All(result.Details.LargeFiles, f => Assert.False(f.IsOutlier));
        Assert.All(result.Details.LargeFiles, f => Assert.Null(f.Score)); // pocos archivos por tipo: sin modelo
    }

    [Fact]
    public void Scan_FlagsOutliersWithinTheirOwnFileType()
    {
        var folder = Folder("files");
        for (var i = 0; i < 30; i++)
        {
            MakeFile(folder, $"doc{i}.pdf", 100_000 + i * 1_000);
        }

        for (var i = 0; i < 25; i++)
        {
            MakeFile(folder, $"foto{i}.jpg", 8_000_000 + i * 100_000);
        }

        MakeFile(folder, "gigante.pdf", 20_000_000);   // enorme para un PDF
        MakeFile(folder, "pequeno.pdf", 2_000_000);    // raro para un PDF, pero bajo el piso de 5 MB
        MakeFile(folder, "foto-grande.jpg", 11_000_000); // grande, pero normal para una foto

        var result = Scan([new("solicitudes", "Solicitudes", folder, false)], Options());

        var top = result.Details.LargeFiles;
        Assert.Equal("gigante.pdf", top[0].Name);
        Assert.True(top[0].IsOutlier);
        Assert.True(top[0].Score > 3.5);

        var photo = top.Single(f => f.Name == "foto-grande.jpg");
        Assert.False(photo.IsOutlier);
        Assert.NotNull(photo.Score);

        Assert.False(top.Single(f => f.Name == "pequeno.pdf").IsOutlier);

        Assert.Equal(1, result.Details.OutlierFiles);
        Assert.Equal(20_000_000, result.Details.OutlierBytes);

        var pdfGroup = result.Details.Groups.Single(g => g.Extension == ".pdf");
        Assert.Equal(32, pdfGroup.Files);
        Assert.Equal(1, pdfGroup.OutlierFiles);
        Assert.InRange(pdfGroup.ThresholdBytes!.Value, 130_000, 2_000_000);
        Assert.Equal(0, result.Details.Groups.Single(g => g.Extension == ".jpg").OutlierFiles);
    }

    [Fact]
    public void Scan_PoolsSmallFileTypesIntoOneModel()
    {
        var folder = Folder("mixed");
        // 4 tipos con 6 archivos cada uno: solos no llegan a 20, juntos sí.
        foreach (var extension in new[] { ".a", ".b", ".c", ".d" })
        {
            for (var i = 0; i < 6; i++)
            {
                MakeFile(folder, $"f{i}{extension}", 10_000 + i * 500);
            }
        }

        MakeFile(folder, "enorme.e", 30_000_000);

        var result = Scan([new("solicitudes", "Solicitudes", folder, false)], Options());

        Assert.Equal("enorme.e", result.Details.LargeFiles[0].Name);
        Assert.True(result.Details.LargeFiles[0].IsOutlier);
        Assert.Contains(result.Details.Groups, g => g.Extension == StorageMonitorConstants.PooledExtension && g.OutlierFiles == 1);
    }

    [Fact]
    public void Scan_KeepsOnlyTheLargestFilesRequested()
    {
        var folder = Folder("many");
        for (var i = 1; i <= 10; i++)
        {
            MakeFile(folder, $"f{i}.bin", i * 100);
        }

        var result = Scan([new("solicitudes", "Solicitudes", folder, false)], Options(largeFiles: 3));

        Assert.Equal([1000L, 900L, 800L], result.Details.LargeFiles.Select(f => f.Bytes));
        Assert.Equal(10, result.TotalFiles);
    }

    [Fact]
    public void Scan_ReportsOrphansButNotRecentFiles()
    {
        var folder = Folder("requests");
        MakeFile(folder, "used_aaa.pdf", 100, Now.AddDays(-10));
        var orphan = MakeFile(folder, "lost_bbb.pdf", 700, Now.AddDays(-3));
        MakeFile(folder, "uploading_ccc.pdf", 300, Now.AddHours(-1)); // dentro de las 24 h: puede estar subiéndose

        var references = new Dictionary<string, HashSet<string>> { ["solicitudes"] = ["used_aaa.pdf"] };
        var result = Scan([new("solicitudes", "Solicitudes", folder, CheckOrphans: true)], Options(), references);

        Assert.Equal(1, result.OrphanFiles);
        Assert.Equal(700, result.OrphanBytes);
        var listed = Assert.Single(result.Details.Orphans);
        Assert.Equal("lost_bbb.pdf", listed.Name);
        Assert.Equal(orphan, listed.Path);
        Assert.Equal(3, result.TotalFiles);
    }

    [Fact]
    public void Scan_WithoutReferencesInTheDatabase_DoesNotCallEverythingAnOrphan()
    {
        var folder = Folder("requests");
        MakeFile(folder, "a.pdf", 100, Now.AddDays(-30));

        var references = new Dictionary<string, HashSet<string>> { ["solicitudes"] = [] };
        var result = Scan([new("solicitudes", "Solicitudes", folder, CheckOrphans: true)], Options(), references);

        Assert.Equal(0, result.OrphanFiles);
        Assert.Contains(result.Details.Warnings, w => w.Contains("huérfanos"));
    }

    [Fact]
    public void Scan_IgnoresReferencesForFoldersThatDoNotCheckOrphans()
    {
        var folder = Folder("assets");
        MakeFile(folder, "logo.png", 100, Now.AddDays(-30));

        var references = new Dictionary<string, HashSet<string>> { ["comunicaciones"] = ["otro.png"] };
        var result = Scan([new("comunicaciones", "Comunicaciones", folder, CheckOrphans: false)], Options(), references);

        Assert.Equal(0, result.OrphanFiles);
        Assert.Empty(result.Details.Warnings);
    }

    [Fact]
    public void Scan_DoesNotFollowSymbolicLinks()
    {
        if (OperatingSystem.IsWindows())
        {
            return; // crear enlaces simbólicos en Windows exige permisos de administrador
        }

        var folder = Folder("links");
        MakeFile(Path.Combine(folder, "real"), "a.bin", 1000);
        Directory.CreateSymbolicLink(Path.Combine(folder, "link"), Path.Combine(folder, "real"));

        var result = Scan([new("solicitudes", "Solicitudes", folder, false)], Options());

        Assert.Equal(1, result.TotalFiles);
        Assert.Equal(1000, result.TotalBytes);
    }

    [Fact]
    public void Scan_CanBeCancelled()
    {
        var folder = Folder("cancel");
        MakeFile(folder, "a.bin", 10);
        using var source = new CancellationTokenSource();
        source.Cancel();

        Assert.Throws<OperationCanceledException>(() =>
            Scan([new("solicitudes", "Solicitudes", folder, false)], Options(), token: source.Token));
    }

    [Fact]
    public void Resolver_UsesTheSameKeysTheApplicationUsesToSaveFiles()
    {
        var requests = Folder("requests");
        var golden = Folder("golden");
        var config = Config(new()
        {
            ["SystemFileServer:RequestsFilePath"] = requests,
            ["GoldenProductImages:PhysicalPath"] = golden,
            ["SystemFileServer:UserManagementFilePath"] = Path.Combine(_temp, "no-existe"),
        });
        var warnings = new List<string>();

        var roots = StorageRootsResolver.Resolve(config, StorageMonitorOptions.Read(config), warnings);

        Assert.Equal(["solicitudes", "puntos-dorados"], roots.Select(r => r.Key));
        Assert.All(roots, r => Assert.True(r.CheckOrphans));
        Assert.Single(warnings);                                  // la carpeta que no existe avisa...
        Assert.Contains("gestión de usuarios", warnings[0]);      // ...y la llave sin configurar se ignora en silencio
    }

    [Fact]
    public void Resolver_DoesNotCountNestedFoldersTwice()
    {
        var assets = Folder("assets");
        var requests = Directory.CreateDirectory(Path.Combine(assets, "requests")).FullName;
        var config = Config(new()
        {
            ["SystemFileServer:RequestsFilePath"] = requests,
            ["Frontend:AssetsPath"] = assets,
        });
        var warnings = new List<string>();

        var roots = StorageRootsResolver.Resolve(config, StorageMonitorOptions.Read(config), warnings);

        var root = Assert.Single(roots);
        Assert.Equal("comunicaciones", root.Key);
        Assert.Contains(warnings, w => w.Contains("está dentro"));
    }

    [Fact]
    public void Resolver_AddsExtraRootsFromConfiguration()
    {
        var extra = Folder("extra");
        var config = Config(new()
        {
            ["StorageMonitor:ExtraRoots:0:Key"] = "Reportes",
            ["StorageMonitor:ExtraRoots:0:Label"] = "Reportes generados",
            ["StorageMonitor:ExtraRoots:0:Path"] = extra,
        });

        var roots = StorageRootsResolver.Resolve(config, StorageMonitorOptions.Read(config), []);

        var root = Assert.Single(roots);
        Assert.Equal(("reportes", "Reportes generados", false), (root.Key, root.Label, root.CheckOrphans));
    }

    [Fact]
    public void Options_HaveSafeDefaultsAndClampBadValues()
    {
        var defaults = StorageMonitorOptions.Read(Config([]));
        Assert.True(defaults.Enabled);
        Assert.Equal(2, defaults.ScanHour);
        Assert.Equal(5 * 1024 * 1024, defaults.OutlierMinBytes);
        Assert.Equal(200, defaults.LargeFilesCount);
        Assert.Equal(0, defaults.QuotaGb);

        var custom = StorageMonitorOptions.Read(Config(new()
        {
            ["StorageMonitor:ScanHour"] = "99",
            ["StorageMonitor:LargeFilesCount"] = "5",
            ["StorageMonitor:QuotaGb"] = "-3",
            ["StorageMonitor:Enabled"] = "false",
        }));
        Assert.False(custom.Enabled);
        Assert.Equal(23, custom.ScanHour);
        Assert.Equal(10, custom.LargeFilesCount);
        Assert.Equal(0, custom.QuotaGb);
    }

    [Fact]
    public void DiskSpaceReader_ReadsTheVolumeOfAnExistingFolder()
    {
        var read = DiskSpaceReader.TryRead(_temp, out var total, out var free);

        Assert.True(read);
        Assert.True(total > 0);
        Assert.InRange(free, 0, total);
    }

    private static IConfiguration Config(Dictionary<string, string?> values) =>
        new ConfigurationBuilder().AddInMemoryCollection(values).Build();
}
```

### 2.20.3 `DOCCB.Infraestructure.Tests/Features/StorageMonitor/StorageMonitorServiceTests.cs`

```csharp
using System.Text.Json;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.Common.Application.Services;
using DOCCB.Application.Features.StorageMonitor.Application.Constants;
using DOCCB.Application.Features.StorageMonitor.Application.DTOs;
using DOCCB.Application.Features.StorageMonitor.Application.Interfaces;
using DOCCB.Application.Features.StorageMonitor.Application.Services;
using DOCCB.Domain.Entities;
using DOCCB.Infraestructure.Persistence.Models;
using DOCCB.Infraestructure.Repositories;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.StorageMonitor;

/// <summary>Análisis completo (lanzador + ejecutor + servicio) con la base real sobre SQLite y carpetas temporales.</summary>
public sealed class StorageMonitorServiceTests : IAsyncLifetime
{
    private static readonly JsonSerializerOptions Json = new(JsonSerializerDefaults.Web);

    private readonly string _temp = Path.Combine(Path.GetTempPath(), "storage-service-" + Guid.NewGuid().ToString("N"));
    private string _extraFolder = null!;
    private string _usersFolder = null!;

    public async Task InitializeAsync()
    {
        _extraFolder = Directory.CreateDirectory(Path.Combine(_temp, "extra")).FullName;
        _usersFolder = Directory.CreateDirectory(Path.Combine(_temp, "users")).FullName;

        await using var context = CreateContext();
        await context.Database.EnsureCreatedAsync();
    }

    public async Task DisposeAsync()
    {
        await Task.CompletedTask;
        if (Directory.Exists(_temp))
        {
            Directory.Delete(_temp, recursive: true);
        }
    }

    /// <summary>
    /// Base SQLite en un archivo temporal (no en memoria): el análisis de fondo y la prueba que lo vigila
    /// usan conexiones distintas a la vez, y una sola conexión en memoria no es segura entre hilos.
    /// </summary>
    private DOCCbDbContext CreateContext() =>
        new TestDOCCbDbContext(
            new DbContextOptionsBuilder<DOCCbDbContext>().UseSqlite($"DataSource={Path.Combine(_temp, "test.db")};Pooling=False").Options,
            sqlite: true);

    private ServiceProvider BuildProvider(Dictionary<string, string?>? settings = null)
    {
        var configuration = new ConfigurationBuilder().AddInMemoryCollection(settings ?? []).Build();
        var services = new ServiceCollection();
        services.AddLogging();
        services.AddSingleton<IConfiguration>(configuration);
        services.AddScoped<DOCCbDbContext>(_ => CreateContext());
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddSingleton<IUnitOfWorkFactory, UnitOfWorkFactory>();
        services.AddScoped<ITransactionExecutorHelper, TransactionExecutorHelper>();
        services.AddScoped<IStorageMonitorService, StorageMonitorService>();
        services.AddScoped<IStorageScanExecutor, StorageScanExecutor>();
        services.AddSingleton<IStorageScanRunner, StorageScanRunner>();
        return services.BuildServiceProvider();
    }

    private Dictionary<string, string?> WithFolders() => new()
    {
        ["StorageMonitor:ExtraRoots:0:Key"] = "reportes",
        ["StorageMonitor:ExtraRoots:0:Label"] = "Reportes",
        ["StorageMonitor:ExtraRoots:0:Path"] = _extraFolder,
        ["SystemFileServer:UserManagementFilePath"] = _usersFolder,
    };

    private static void MakeFile(string folder, string name, long size, DateTime modifiedUtc)
    {
        var path = Path.Combine(folder, name);
        using (var stream = new FileStream(path, FileMode.Create))
        {
            stream.SetLength(size);
        }

        File.SetLastWriteTimeUtc(path, modifiedUtc);
    }

    private static async Task<StorageScanStatusDto> WaitForScanAsync(ServiceProvider provider, int scanId)
    {
        for (var i = 0; i < 200; i++)
        {
            using var scope = provider.CreateScope();
            var status = (await scope.ServiceProvider.GetRequiredService<IStorageMonitorService>().GetStatusAsync()).Response;
            if (status is { ScanId: var id } && id == scanId && status.Status != StorageMonitorConstants.StatusRunning)
            {
                return status;
            }

            await Task.Delay(50);
        }

        throw new TimeoutException("El análisis no terminó.");
    }

    private async Task SeedScanAsync(string status, DateTime startedAt, DateTime? finishedAt, long totalBytes = 0,
        long? diskTotal = null, long? diskFree = null, StorageScanDetailsDto? details = null)
    {
        await using var context = CreateContext();
        context.Add(new StorageScan
        {
            StartedAt = startedAt,
            FinishedAt = finishedAt,
            Status = status,
            TriggeredBy = "test@example.com",
            TotalFiles = 3,
            TotalBytes = totalBytes,
            DiskTotalBytes = diskTotal,
            DiskFreeBytes = diskFree,
            DetailsJson = details is null ? null : JsonSerializer.Serialize(details, Json)
        });
        await context.SaveChangesAsync();
    }

    [Fact]
    public async Task Overview_WithoutScans_SaysThereIsNone()
    {
        using var provider = BuildProvider();
        var service = provider.GetRequiredService<IStorageMonitorService>();

        var overview = await service.GetOverviewAsync();

        Assert.False(overview.HasError);
        Assert.False(overview.Response.HasScan);
        Assert.Null((await service.GetStatusAsync()).Response);
    }

    [Fact]
    public async Task RunAndWait_ScansFoldersComparesWithTheDatabaseAndStoresTheResult()
    {
        var old = DateTime.UtcNow.AddDays(-5);
        MakeFile(_extraFolder, "a.pdf", 1000, old);
        MakeFile(_extraFolder, "b.pdf", 2000, old);
        MakeFile(_usersFolder, "keep_1.pdf", 300, old);
        MakeFile(_usersFolder, "lost_2.pdf", 900, old);

        await using (var context = CreateContext())
        {
            var user = new User { Email = "ana@example.com", CorportativeEmail = "ana@example.com", DisplayName = "Ana", Name = "Ana", FamilyName = "Pérez", Phone = "1", Address = "Bogotá", DateOfBirth = new DateTime(1990, 1, 1), IsActive = true };
            context.Add(user);
            await context.SaveChangesAsync();
            // La base guarda la ruta completa (aquí con barras de Windows): se compara solo el nombre del archivo.
            context.Add(new UserManagementFileAttachment { UserId = user.Id, AttachmentPath = @"\\servidor\recurso\users\keep_1.pdf", IsActivated = true });
            await context.SaveChangesAsync();
        }

        using var provider = BuildProvider(WithFolders());
        var runner = provider.GetRequiredService<IStorageScanRunner>();

        var started = await runner.RunAndWaitAsync("ana@example.com", CancellationToken.None);

        Assert.NotNull(started);
        using var scope = provider.CreateScope();
        var service = scope.ServiceProvider.GetRequiredService<IStorageMonitorService>();
        var overview = (await service.GetOverviewAsync()).Response;

        Assert.True(overview.HasScan);
        Assert.Equal(StorageMonitorConstants.StatusCompleted, overview.Scan!.Status);
        Assert.Equal("ana@example.com", overview.Scan.TriggeredBy);
        Assert.Equal(DateTimeKind.Utc, overview.Scan.StartedAt.Kind);
        Assert.Equal(4, overview.TotalFiles);
        Assert.Equal(4200, overview.TotalBytes);
        Assert.Equal(1, overview.OrphanFiles);
        Assert.Equal(900, overview.OrphanBytes);
        Assert.Equal(["gestion-usuarios", "reportes"], overview.Details.Categories.Select(c => c.Key));

        var orphans = (await service.GetOrphansAsync()).Response;
        Assert.Equal("lost_2.pdf", Assert.Single(orphans).Name);

        // Disco: en Linux/Windows debe poder medirse la carpeta temporal.
        Assert.Equal("Disco del servidor", overview.Capacity.Source);
        Assert.True(overview.Capacity.TotalBytes > 0);
    }

    [Fact]
    public async Task Overview_WithAQuota_MeasuresAgainstTheQuotaInsteadOfTheDisk()
    {
        MakeFile(_extraFolder, "a.bin", 512 * 1024 * 1024, DateTime.UtcNow.AddDays(-2));
        var settings = WithFolders();
        settings["StorageMonitor:QuotaGb"] = "2";
        using var provider = BuildProvider(settings);

        await provider.GetRequiredService<IStorageScanRunner>().RunAndWaitAsync("x@example.com", CancellationToken.None);
        using var scope = provider.CreateScope();
        var overview = (await scope.ServiceProvider.GetRequiredService<IStorageMonitorService>().GetOverviewAsync()).Response;

        Assert.Equal("Cupo configurado", overview.Capacity.Source);
        Assert.Equal(2L * 1024 * 1024 * 1024, overview.Capacity.TotalBytes);
        Assert.Equal(1536L * 1024 * 1024, overview.Capacity.FreeBytes);
        Assert.Equal(25.0, overview.Capacity.UsedPercent);
    }

    [Fact]
    public async Task Runner_WhenNoFolderExists_RecordsAFailedScan()
    {
        using var provider = BuildProvider();

        var started = await provider.GetRequiredService<IStorageScanRunner>().RunAndWaitAsync("x@example.com", CancellationToken.None);

        Assert.NotNull(started);
        using var scope = provider.CreateScope();
        var service = scope.ServiceProvider.GetRequiredService<IStorageMonitorService>();
        var status = (await service.GetStatusAsync()).Response!;
        Assert.Equal(StorageMonitorConstants.StatusFailed, status.Status);
        Assert.Equal(StorageMonitorConstants.NoRootsConfigured, status.Error);
        Assert.False((await service.GetOverviewAsync()).Response.HasScan); // un análisis fallido no reemplaza al último bueno
    }

    [Fact]
    public async Task Runner_WhenDisabled_DoesNothing()
    {
        var settings = WithFolders();
        settings["StorageMonitor:Enabled"] = "false";
        using var provider = BuildProvider(settings);
        var runner = provider.GetRequiredService<IStorageScanRunner>();

        Assert.Null(await runner.RunAndWaitAsync("x@example.com", CancellationToken.None));
        var start = await runner.StartInBackgroundAsync("x@example.com");

        Assert.True(start.HasError);
        Assert.Equal(StorageMonitorConstants.MonitorDisabled, start.Errors[0]);
        await using var context = CreateContext();
        Assert.Empty(await context.Set<StorageScan>().ToListAsync());
    }

    [Fact]
    public async Task Runner_RejectsASecondScanWhileOneIsRunning()
    {
        await SeedScanAsync(StorageMonitorConstants.StatusRunning, DateTime.UtcNow.AddMinutes(-5), null);
        using var provider = BuildProvider(WithFolders());

        var start = await provider.GetRequiredService<IStorageScanRunner>().StartInBackgroundAsync("x@example.com");

        Assert.True(start.HasError);
        Assert.Equal(StorageMonitorConstants.ScanAlreadyRunning, start.Errors[0]);
        await using var context = CreateContext();
        Assert.Single(await context.Set<StorageScan>().ToListAsync());
    }

    [Fact]
    public async Task Runner_ClosesAStaleRunningScanAndStartsANewOneInTheBackground()
    {
        await SeedScanAsync(StorageMonitorConstants.StatusRunning, DateTime.UtcNow.AddHours(-6), null);
        MakeFile(_extraFolder, "a.bin", 100, DateTime.UtcNow.AddDays(-2));
        using var provider = BuildProvider(WithFolders());

        var start = await provider.GetRequiredService<IStorageScanRunner>().StartInBackgroundAsync("x@example.com");

        Assert.False(start.HasError);
        Assert.Equal(StorageMonitorConstants.StatusRunning, start.Response.Status);

        var finished = await WaitForScanAsync(provider, start.Response.ScanId);
        Assert.Equal(StorageMonitorConstants.StatusCompleted, finished.Status);

        await using var context = CreateContext();
        var scans = await context.Set<StorageScan>().OrderBy(s => s.Id).ToListAsync();
        Assert.Equal(2, scans.Count);
        Assert.Equal(StorageMonitorConstants.StatusFailed, scans[0].Status);
        Assert.Equal(StorageMonitorConstants.ScanInterrupted, scans[0].ErrorMessage);
        Assert.Equal(1, scans[1].TotalFiles);
    }

    [Fact]
    public async Task History_KeepsTheLastCompletedScanOfEachMonth()
    {
        await SeedScanAsync(StorageMonitorConstants.StatusCompleted, new DateTime(2026, 1, 10, 7, 0, 0), new DateTime(2026, 1, 10, 7, 1, 0), 100);
        await SeedScanAsync(StorageMonitorConstants.StatusCompleted, new DateTime(2026, 1, 25, 7, 0, 0), new DateTime(2026, 1, 25, 7, 1, 0), 150);
        await SeedScanAsync(StorageMonitorConstants.StatusFailed, new DateTime(2026, 2, 1, 7, 0, 0), new DateTime(2026, 2, 1, 7, 1, 0), 0);
        await SeedScanAsync(StorageMonitorConstants.StatusCompleted, new DateTime(2026, 2, 3, 7, 0, 0), new DateTime(2026, 2, 3, 7, 1, 0), 400, 1000, 600);
        using var provider = BuildProvider();

        var history = (await provider.GetRequiredService<IStorageMonitorService>().GetHistoryAsync(60)).Response;

        Assert.Equal([("2026-01", 150L), ("2026-02", 400L)], history.Select(h => (h.Month, h.TotalBytes)));
        Assert.Equal(600, history[1].DiskFreeBytes);
        Assert.Equal(DateTimeKind.Utc, history[0].FinishedAt.Kind);
    }

    [Fact]
    public async Task LargeFiles_FilterByCategoryAndOutliers()
    {
        var details = new StorageScanDetailsDto
        {
            LargeFiles =
            [
                new() { Name = "a.pdf", Category = "solicitudes", Bytes = 900, IsOutlier = true, Score = 6 },
                new() { Name = "b.jpg", Category = "puntos-dorados", Bytes = 800, IsOutlier = false },
                new() { Name = "c.pdf", Category = "solicitudes", Bytes = 700, IsOutlier = false },
            ]
        };
        await SeedScanAsync(StorageMonitorConstants.StatusCompleted, new DateTime(2026, 3, 1), new DateTime(2026, 3, 1), 2400, details: details);
        using var provider = BuildProvider();
        var service = provider.GetRequiredService<IStorageMonitorService>();

        Assert.Equal(["a.pdf", "b.jpg", "c.pdf"], (await service.GetLargeFilesAsync(null, false, 50)).Response.Select(f => f.Name));
        Assert.Equal(["a.pdf", "c.pdf"], (await service.GetLargeFilesAsync("Solicitudes", false, 50)).Response.Select(f => f.Name));
        Assert.Equal(["a.pdf"], (await service.GetLargeFilesAsync(null, true, 50)).Response.Select(f => f.Name));
        Assert.Equal(["a.pdf"], (await service.GetLargeFilesAsync(null, false, 1)).Response.Select(f => f.Name));
    }

    [Fact]
    public async Task Overview_ProjectsGrowthAndRaisesTheHealthLevel()
    {
        const long gb = 1024L * 1024 * 1024;
        var lastMonth = DateTime.UtcNow.AddMonths(-1);
        var details = new StorageScanDetailsDto
        {
            Months = [new() { Month = (lastMonth + StorageMonitorConstants.ColombiaOffset).ToString("yyyy-MM"), Category = "solicitudes", Bytes = 10 * gb }]
        };
        // Disco de 100 GB con 8 GB libres: 92 % usado y crece 10 GB al mes → se llena en menos de un mes.
        await SeedScanAsync(StorageMonitorConstants.StatusCompleted, DateTime.UtcNow.AddHours(-1), DateTime.UtcNow, 40 * gb, 100 * gb, 8 * gb, details);
        using var provider = BuildProvider();

        var overview = (await provider.GetRequiredService<IStorageMonitorService>().GetOverviewAsync()).Response;

        Assert.Equal(92.0, overview.Capacity.UsedPercent);
        Assert.Equal(40.0, overview.Capacity.AppPercent);
        Assert.Equal(10 * gb, overview.Projection!.MonthlyGrowthBytes);
        Assert.Equal(0.8, overview.Projection.MonthsToFull);
        Assert.Equal("critical", overview.Health);
    }
}
```

### 2.21 Probar el API

1. `dotnet build` y `dotnet test` (con las pruebas opcionales: 52 casos nuevos).
2. En `appsettings` del ambiente confirme que las llaves de las carpetas existen y que la cuenta con la que corre el API puede **leerlas** (incluidas las rutas de red).
3. Con un SuperUsuario, en Swagger:
   - `POST /api/Storage/scan` → responde de inmediato con `status: "Running"`. Una segunda llamada seguida responde el error «Ya hay un análisis en ejecución».
   - `GET /api/Storage/status` hasta que diga `Completed` (o `Failed` con el motivo en `error`).
   - `GET /api/Storage/overview` → totales, capacidad, proyección y detalle. Revise `details.warnings`: avisa de carpetas que no existen.
   - `GET /api/Storage/large-files?onlyOutliers=true` y `GET /api/Storage/orphans`.
4. Compare `totalBytes` de una carpeta con el tamaño que muestra el Explorador de archivos.

---

## Parte 3. Angular

Nada que instalar: `chart.js`, `ng2-charts` y `@angular/cdk` ya están en el `package.json`.

| Archivo | Acción |
|---|---|
| `src/app/features/storage-monitor/` (12 archivos) | Nuevo |
| `src/app/app.routes.ts` | Agregar una ruta |

```text
src/app/features/storage-monitor/
├── domain/storage-monitor.models.ts
├── infraestructure/storage-monitor.service.ts
├── application/storage-monitor.fecade.ts
└── presentation/
    ├── ui/storage-format.ts
    ├── ui/storage-format.spec.ts        (opcional)
    ├── storage-page/       (.ts .html .scss)
    └── storage-board/      (.ts .html .scss)
```

### 3.1 `src/app/features/storage-monitor/domain/storage-monitor.models.ts` (nuevo)

```ts
/** Lo que ocupa una carpeta de la aplicación (solicitudes, imágenes de Puntos Dorados...). */
export interface StorageCategory {
  key: string;
  label: string;
  files: number;
  bytes: number;
  largestBytes: number;
  /** Porcentaje del total de la aplicación (0-100). */
  percent: number;
}

/** Lo que entró en un mes (por fecha de creación del archivo) a una categoría. */
export interface StorageMonth {
  /** yyyy-MM, hora de Colombia. */
  month: string;
  category: string;
  files: number;
  bytes: number;
}

export interface StorageExtension {
  extension: string;
  files: number;
  bytes: number;
  percent: number;
}

export interface StorageSizeBucket {
  label: string;
  files: number;
  bytes: number;
}

export interface StoragePareto {
  totalFiles: number;
  filesFor50Percent: number;
  filesFor80Percent: number;
}

/** "Lo normal" de un tipo de archivo dentro de una categoría y cuántos se salen. */
export interface StorageGroup {
  category: string;
  extension: string;
  files: number;
  medianBytes: number;
  /** Tamaño desde el cual un archivo es atípico en este grupo; null si no hay suficientes archivos. */
  thresholdBytes: number | null;
  outlierFiles: number;
  outlierBytes: number;
}

export interface StorageFile {
  path: string;
  name: string;
  category: string;
  extension: string;
  bytes: number;
  createdAt: string;
  modifiedAt: string;
  /** Se sale de lo normal de su tipo de archivo. */
  isOutlier: boolean;
  /** Cuántas "desviaciones" por encima de lo normal (null si su tipo tiene pocos archivos). */
  score: number | null;
}

export interface StorageOrphan {
  path: string;
  name: string;
  category: string;
  bytes: number;
  modifiedAt: string;
}

export interface StorageScanDetails {
  categories: StorageCategory[];
  months: StorageMonth[];
  extensions: StorageExtension[];
  sizeBuckets: StorageSizeBucket[];
  pareto: StoragePareto;
  groups: StorageGroup[];
  outlierFiles: number;
  outlierBytes: number;
  outlierMinBytes: number;
  warnings: string[];
}

export interface StorageCapacity {
  /** "Disco del servidor" o "Cupo configurado"; null si no se conoce la capacidad. */
  source: string | null;
  totalBytes: number | null;
  freeBytes: number | null;
  /** Porcentaje ocupado de la capacidad (con disco incluye todo lo que hay en él). */
  usedPercent: number | null;
  /** Porcentaje de la capacidad que ocupan los archivos de la aplicación. */
  appPercent: number | null;
  path: string | null;
}

export interface StorageProjection {
  /** Crecimiento promedio por mes, sobre los últimos meses completos. */
  monthlyGrowthBytes: number;
  monthsAveraged: number;
  monthsToFull: number | null;
  /** yyyy-MM estimado en que se llena el espacio libre. */
  estimatedFullMonth: string | null;
}

export type StorageScanState = 'Running' | 'Completed' | 'Failed';
export type StorageHealth = 'ok' | 'warning' | 'critical' | 'unknown';

export interface StorageScanStatus {
  scanId: number;
  status: StorageScanState;
  startedAt: string;
  finishedAt: string | null;
  triggeredBy: string;
  error: string | null;
}

export interface StorageOverview {
  /** false si todavía no hay ningún análisis completado. */
  hasScan: boolean;
  scan: StorageScanStatus | null;
  totalFiles: number;
  totalBytes: number;
  health: StorageHealth;
  capacity: StorageCapacity;
  projection: StorageProjection | null;
  details: StorageScanDetails;
  orphanFiles: number;
  orphanBytes: number;
}

/** Foto del último análisis de cada mes. */
export interface StorageHistoryPoint {
  month: string;
  scanId: number;
  finishedAt: string;
  totalFiles: number;
  totalBytes: number;
  diskTotalBytes: number | null;
  diskFreeBytes: number | null;
}

export interface LargeFilesFilter {
  /** Llave de la categoría; vacío = todas. */
  category: string;
  onlyOutliers: boolean;
  take: number;
}
```

### 3.2 `src/app/features/storage-monitor/infraestructure/storage-monitor.service.ts` (nuevo)

Nunca lanza: los errores (401, 403...) llegan en `errors` para mostrarlos en pantalla.

```ts
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { AuthService } from '@core/services/auth-msal.service';
import { ResponseDto } from '@shared/entities/general/request-dto';
import { environment } from 'enviroments/enviroment';
import { firstValueFrom } from 'rxjs';
import {
  LargeFilesFilter, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageFile, StorageScanStatus,
} from '../domain/storage-monitor.models';

@Injectable({ providedIn: 'root' })
export class StorageMonitorService {
  private readonly http = inject(HttpClient);
  private readonly authService = inject(AuthService);
  private readonly apiUrl = `${environment.api.baseUrl}/Storage`;

  getOverview(): Promise<ResponseDto<StorageOverview | null>> {
    return this.send('GET', '/overview');
  }

  getLargeFiles(filter: LargeFilesFilter): Promise<ResponseDto<StorageFile[] | null>> {
    const query = new URLSearchParams({
      onlyOutliers: String(filter.onlyOutliers),
      take: String(filter.take),
    });
    if (filter.category) {
      query.set('category', filter.category);
    }
    return this.send('GET', `/large-files?${query.toString()}`);
  }

  getOrphans(): Promise<ResponseDto<StorageOrphan[] | null>> {
    return this.send('GET', '/orphans');
  }

  getHistory(months: number): Promise<ResponseDto<StorageHistoryPoint[] | null>> {
    return this.send('GET', `/history?months=${months}`);
  }

  getStatus(): Promise<ResponseDto<StorageScanStatus | null>> {
    return this.send('GET', '/status');
  }

  startScan(): Promise<ResponseDto<StorageScanStatus | null>> {
    return this.send('POST', '/scan');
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
      console.error(`Error en ${method} Storage${url}:`, error);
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

### 3.3 `src/app/features/storage-monitor/application/storage-monitor.fecade.ts` (nuevo)

```ts
import { inject, Injectable } from '@angular/core';
import { ResponseDto } from '@shared/entities/general/request-dto';
import {
  LargeFilesFilter, StorageFile, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageScanStatus,
} from '../domain/storage-monitor.models';
import { StorageMonitorService } from '../infraestructure/storage-monitor.service';

@Injectable({ providedIn: 'root' })
export class StorageMonitorFacade {
  private readonly service = inject(StorageMonitorService);

  getOverview(): Promise<ResponseDto<StorageOverview | null>> {
    return this.service.getOverview();
  }

  getLargeFiles(filter: LargeFilesFilter): Promise<ResponseDto<StorageFile[] | null>> {
    return this.service.getLargeFiles(filter);
  }

  getOrphans(): Promise<ResponseDto<StorageOrphan[] | null>> {
    return this.service.getOrphans();
  }

  getHistory(months: number): Promise<ResponseDto<StorageHistoryPoint[] | null>> {
    return this.service.getHistory(months);
  }

  getStatus(): Promise<ResponseDto<StorageScanStatus | null>> {
    return this.service.getStatus();
  }

  startScan(): Promise<ResponseDto<StorageScanStatus | null>> {
    return this.service.startScan();
  }
}
```

### 3.4 `src/app/features/storage-monitor/presentation/ui/storage-format.ts` (nuevo)

Formatos (`1,5 GB`, `mar 2026`), la serie mes a mes y los colores de las gráficas. Sin Angular: se prueba sola.

```ts
import { StorageCategory, StorageHealth, StorageMonth } from '../../domain/storage-monitor.models';

// Formatos y cuentas de la pantalla "Almacenamiento". Sin Angular: se prueban solas.

export interface ByteUnit {
  label: 'B' | 'KB' | 'MB' | 'GB' | 'TB';
  factor: number;
}

const UNITS: readonly ByteUnit[] = [
  { label: 'B', factor: 1 },
  { label: 'KB', factor: 1024 },
  { label: 'MB', factor: 1024 ** 2 },
  { label: 'GB', factor: 1024 ** 3 },
  { label: 'TB', factor: 1024 ** 4 },
];

/** La unidad en que se ve mejor un valor: 1536 → KB, 3.2 GB → GB. */
export function pickUnit(bytes: number): ByteUnit {
  const value = Math.abs(bytes ?? 0);
  return [...UNITS].reverse().find(unit => value >= unit.factor) ?? UNITS[0];
}

/** "1,5 GB", "320 KB", "0 B". Coma decimal como en Colombia. */
export function formatBytes(bytes: number | null | undefined): string {
  if (bytes === null || bytes === undefined || Number.isNaN(bytes)) {
    return '—';
  }

  const unit = pickUnit(bytes);
  const value = bytes / unit.factor;
  const digits = unit.label === 'B' || value >= 100 ? 0 : 1;
  return `${value.toLocaleString('es-CO', { minimumFractionDigits: 0, maximumFractionDigits: digits })} ${unit.label}`;
}

export function formatCount(value: number | null | undefined): string {
  return (value ?? 0).toLocaleString('es-CO');
}

export function formatPercent(value: number | null | undefined): string {
  return value === null || value === undefined ? '—' : `${value.toLocaleString('es-CO', { maximumFractionDigits: 1 })} %`;
}

/** "2026-03" → "mar 2026". */
export function monthLabel(month: string): string {
  const [year, number] = month.split('-').map(Number);
  if (!year || !number) {
    return month;
  }

  return new Date(Date.UTC(year, number - 1, 1))
    .toLocaleDateString('es-CO', { month: 'short', year: 'numeric', timeZone: 'UTC' })
    .replace('.', '');
}

/** Todos los meses entre dos (incluidos): ["2026-01", "2026-02", ...]. */
export function monthRange(first: string, last: string): string[] {
  const result: string[] = [];
  let [year, month] = first.split('-').map(Number);
  const [lastYear, lastMonth] = last.split('-').map(Number);

  while (year < lastYear || (year === lastYear && month <= lastMonth)) {
    result.push(`${year}-${String(month).padStart(2, '0')}`);
    month++;
    if (month > 12) {
      month = 1;
      year++;
    }
  }

  return result;
}

/** La carpeta de una ruta (con "/" o "\"): "C:\a\b\c.pdf" → "C:\a\b". */
export function folderOf(path: string): string {
  const cut = Math.max(path.lastIndexOf('/'), path.lastIndexOf('\\'));
  return cut > 0 ? path.slice(0, cut) : '';
}

export interface MonthlySeries {
  /** yyyy-MM de cada barra. */
  months: string[];
  /** Una serie por categoría: bytes que entraron en cada mes. */
  byCategory: { key: string; label: string; values: number[] }[];
  /** Total acumulado de lo que sigue en el servidor al final de cada mes. */
  cumulative: number[];
}

/**
 * Mes a mes: cuántos bytes entraron por categoría y el acumulado.
 * Los meses sin archivos se rellenan con 0 para que el eje sea continuo.
 * Solo se muestran los últimos `limit` meses, pero el acumulado cuenta todo lo anterior.
 */
export function buildMonthlySeries(
  months: StorageMonth[], categories: StorageCategory[], currentMonth: string, limit = 24,
): MonthlySeries {
  if (months.length === 0) {
    return { months: [], byCategory: [], cumulative: [] };
  }

  const first = months.reduce((min, m) => (m.month < min ? m.month : min), months[0].month);
  const last = months.reduce((max, m) => (m.month > max ? m.month : max), currentMonth);
  const all = monthRange(first, last);
  const bytesBy = new Map<string, number>();
  const totalBy = new Map<string, number>();

  for (const entry of months) {
    bytesBy.set(`${entry.month}|${entry.category}`, entry.bytes);
    totalBy.set(entry.month, (totalBy.get(entry.month) ?? 0) + entry.bytes);
  }

  let running = 0;
  const cumulativeAll = all.map(month => (running += totalBy.get(month) ?? 0));
  const visible = all.slice(-limit);
  const offset = all.length - visible.length;

  return {
    months: visible,
    byCategory: categories
      .filter(category => months.some(m => m.category === category.key))
      .map(category => ({
        key: category.key,
        label: category.label,
        values: visible.map(month => bytesBy.get(`${month}|${category.key}`) ?? 0),
      })),
    cumulative: cumulativeAll.slice(offset),
  };
}

export const CHART_COLORS: readonly string[] = ['#ffc61a', '#0f1e44', '#6b7488', '#aab3c8', '#f5a800', '#1b3270'];

export function colorFor(index: number): string {
  return CHART_COLORS[index % CHART_COLORS.length];
}

export interface HealthMeta {
  label: string;
  icon: string;
  hint: string;
}

export const HEALTH_META: Record<StorageHealth, HealthMeta> = {
  ok: { label: 'Espacio sano', icon: 'fa-solid fa-circle-check', hint: 'Hay espacio de sobra para varios meses.' },
  warning: { label: 'Atención', icon: 'fa-solid fa-triangle-exclamation', hint: 'El espacio se está acabando: conviene planear una limpieza o ampliar.' },
  critical: { label: 'Crítico', icon: 'fa-solid fa-circle-exclamation', hint: 'Queda muy poco espacio. Libere o amplíe cuanto antes.' },
  unknown: { label: 'Sin capacidad', icon: 'fa-solid fa-circle-question', hint: 'No se pudo leer la capacidad del disco. Configure StorageMonitor:QuotaGb.' },
};

/** Texto corto de cuándo se llena el espacio: "en 14 meses (jun 2028)", "más de 10 años" o "—". */
export function fullIn(monthsToFull: number | null | undefined, estimatedMonth: string | null | undefined): string {
  if (monthsToFull === null || monthsToFull === undefined) {
    return '—';
  }

  if (monthsToFull > 120) {
    return 'más de 10 años';
  }

  const months = monthsToFull < 1 ? 'menos de 1 mes' : `${Math.round(monthsToFull).toLocaleString('es-CO')} ${Math.round(monthsToFull) === 1 ? 'mes' : 'meses'}`;
  return estimatedMonth ? `${months} (${monthLabel(estimatedMonth)})` : months;
}
```

### 3.5 `src/app/features/storage-monitor/presentation/ui/storage-format.spec.ts` (nuevo, opcional)

```ts
import { StorageCategory, StorageMonth } from '../../domain/storage-monitor.models';
import {
  buildMonthlySeries, folderOf, formatBytes, fullIn, monthLabel, monthRange, pickUnit,
} from './storage-format';

const categories: StorageCategory[] = [
  { key: 'solicitudes', label: 'Solicitudes', files: 0, bytes: 0, largestBytes: 0, percent: 0 },
  { key: 'comunicaciones', label: 'Comunicaciones', files: 0, bytes: 0, largestBytes: 0, percent: 0 },
  { key: 'vacia', label: 'Sin archivos', files: 0, bytes: 0, largestBytes: 0, percent: 0 },
];

describe('storage-format', () => {
  it('elige la unidad según el tamaño', () => {
    expect(pickUnit(0).label).toBe('B');
    expect(pickUnit(1023).label).toBe('B');
    expect(pickUnit(1536).label).toBe('KB');
    expect(pickUnit(5 * 1024 ** 3).label).toBe('GB');
    expect(pickUnit(2 * 1024 ** 4).label).toBe('TB');
  });

  it('da formato a los bytes con coma decimal', () => {
    expect(formatBytes(0)).toBe('0 B');
    expect(formatBytes(1536)).toBe('1,5 KB');
    expect(formatBytes(1.5 * 1024 ** 3)).toBe('1,5 GB');
    expect(formatBytes(250 * 1024 ** 2)).toBe('250 MB');
    expect(formatBytes(null)).toBe('—');
  });

  it('nombra el mes y recorre rangos continuos', () => {
    expect(monthLabel('2026-03')).toContain('2026');
    expect(monthRange('2025-11', '2026-02')).toEqual(['2025-11', '2025-12', '2026-01', '2026-02']);
    expect(monthRange('2026-05', '2026-05')).toEqual(['2026-05']);
  });

  it('separa la carpeta de la ruta, con barras de Windows o de Linux', () => {
    expect(folderOf('C:\\archivos\\1012\\a.pdf')).toBe('C:\\archivos\\1012');
    expect(folderOf('/srv/archivos/a.pdf')).toBe('/srv/archivos');
    expect(folderOf('a.pdf')).toBe('');
  });

  it('arma la serie mes a mes rellenando los meses vacíos y acumulando', () => {
    const months: StorageMonth[] = [
      { month: '2026-01', category: 'solicitudes', files: 1, bytes: 100 },
      { month: '2026-01', category: 'comunicaciones', files: 1, bytes: 50 },
      { month: '2026-03', category: 'solicitudes', files: 2, bytes: 200 },
    ];

    const series = buildMonthlySeries(months, categories, '2026-04');

    expect(series.months).toEqual(['2026-01', '2026-02', '2026-03', '2026-04']);
    expect(series.byCategory.map(c => c.key)).toEqual(['solicitudes', 'comunicaciones']); // sin la categoría vacía
    expect(series.byCategory[0].values).toEqual([100, 0, 200, 0]);
    expect(series.cumulative).toEqual([150, 150, 350, 350]);
  });

  it('muestra solo los últimos meses pero el acumulado cuenta lo anterior', () => {
    const months: StorageMonth[] = [
      { month: '2026-01', category: 'solicitudes', files: 1, bytes: 1000 },
      { month: '2026-04', category: 'solicitudes', files: 1, bytes: 10 },
    ];

    const series = buildMonthlySeries(months, categories, '2026-04', 2);

    expect(series.months).toEqual(['2026-03', '2026-04']);
    expect(series.cumulative).toEqual([1000, 1010]);
  });

  it('sin datos devuelve una serie vacía', () => {
    expect(buildMonthlySeries([], categories, '2026-04').months).toEqual([]);
  });

  it('dice cuándo se llena el espacio', () => {
    expect(fullIn(null, null)).toBe('—');
    expect(fullIn(0.4, '2026-12')).toContain('menos de 1 mes');
    expect(fullIn(14.2, '2028-02')).toContain('14 meses');
    expect(fullIn(500, null)).toBe('más de 10 años');
  });
});
```

### 3.6 `storage-page` (nuevo)

La página: layout, encabezado y el tablero. Igual que las demás pantallas de administración.

#### 3.6.1 `src/app/features/storage-monitor/presentation/storage-page/storage-page.component.ts`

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
import { StorageBoardComponent } from '../storage-board/storage-board.component';

/** Ruta /almacenamiento: solo la ven los roles con el permiso "almacenamiento" (SuperUsuario). */
@Component({
  selector: 'app-storage-page',
  imports: [LayoutComponent, HeaderComponent, SkeletonRequests, StorageBoardComponent],
  templateUrl: './storage-page.component.html',
  styleUrls: ['./storage-page.component.scss'],
})
export class StoragePageComponent {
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

#### 3.6.2 `src/app/features/storage-monitor/presentation/storage-page/storage-page.component.html`

```html
@if (isLoadingPermissions()) {
  <app-requests-page-skeleton></app-requests-page-skeleton>
} @else {
  <app-layout [permissions]="permissions()">
    <app-header
      [title]="'Almacenamiento'"
      [userName]="userName()"
      [userEmail]="userEmail()"
      [userRole]="userRole()"
      [notificationCount]="notificationCount()"
      [subText]="'Cuánto espacio ocupan los archivos del servidor y cómo crecen mes a mes'">
    </app-header>

    <app-storage-board />
  </app-layout>
}
```

#### 3.6.3 `src/app/features/storage-monitor/presentation/storage-page/storage-page.component.scss`

```scss
:host {
  display: block;
}
```

### 3.7 `storage-board` (nuevo)

El tablero: banner con Joy, capacidad, gráficas, tablas con menú ⋯ y el botón **Analizar ahora**. Mientras un análisis corre, consulta `status` cada 3 segundos y al terminar recarga solo. Las listas largas (pesados y sin registro) se piden aparte, así el tablero carga rápido.

#### 3.7.1 `src/app/features/storage-monitor/presentation/storage-board/storage-board.component.ts`

```ts
import { CdkMenu, CdkMenuItem, CdkMenuTrigger } from '@angular/cdk/menu';
import { ConnectedPosition } from '@angular/cdk/overlay';
import { DatePipe } from '@angular/common';
import { Component, computed, DestroyRef, inject, OnInit, signal } from '@angular/core';
import { StorageMonitorFacade } from '@features/storage-monitor/application/storage-monitor.fecade';
import {
  StorageFile, StorageHistoryPoint, StorageOrphan, StorageOverview, StorageScanStatus,
} from '@features/storage-monitor/domain/storage-monitor.models';
import { JoyMascotComponent } from '@features/puntos-dorados/presentation/user/ui/joy-mascot/joy-mascot.component';
import { NotificationService } from '@shared/services/notification.service';
import { Chart, ChartConfiguration, ChartData } from 'chart.js';
import { BaseChartDirective, provideCharts, withDefaultRegisterables } from 'ng2-charts';
import {
  buildMonthlySeries, colorFor, folderOf, formatBytes, formatCount, formatPercent, fullIn, HEALTH_META, monthLabel, pickUnit,
} from '../ui/storage-format';

type ScanState = 'idle' | 'starting' | 'running';

const PAGE_SIZE = 10;
const POLL_MS = 3000;
const TEXT_COLOR = '#6b7488';
const GRID_COLOR = '#e6eaf4';

/** Pantalla "Almacenamiento": cuánto ocupan los archivos del servidor, cuánto espacio queda y cuáles pesan de más. */
@Component({
  selector: 'app-storage-board',
  imports: [BaseChartDirective, CdkMenu, CdkMenuItem, CdkMenuTrigger, DatePipe, JoyMascotComponent],
  providers: [provideCharts(withDefaultRegisterables())],
  templateUrl: './storage-board.component.html',
  styleUrls: ['./storage-board.component.scss'],
})
export class StorageBoardComponent implements OnInit {
  private readonly facade = inject(StorageMonitorFacade);
  private readonly notifications = inject(NotificationService);
  private readonly destroyRef = inject(DestroyRef);
  private pollTimer: ReturnType<typeof setTimeout> | undefined;

  readonly bytes = formatBytes;
  readonly count = formatCount;
  readonly percent = formatPercent;
  readonly healthMeta = HEALTH_META;
  readonly folderOf = folderOf;

  /** El menú ⋯ abre hacia abajo, alineado a la derecha; si no cabe, hacia arriba. */
  readonly menuPosition: ConnectedPosition[] = [
    { originX: 'end', originY: 'bottom', overlayX: 'end', overlayY: 'top', offsetY: 4 },
    { originX: 'end', originY: 'top', overlayX: 'end', overlayY: 'bottom', offsetY: -4 },
  ];

  overview = signal<StorageOverview | null>(null);
  history = signal<StorageHistoryPoint[]>([]);
  latestStatus = signal<StorageScanStatus | null>(null);
  loading = signal(true);
  loadError = signal('');
  scanState = signal<ScanState>('idle');

  files = signal<StorageFile[]>([]);
  filesLoading = signal(false);
  filesError = signal('');
  filterCategory = signal('');
  onlyOutliers = signal(false);
  visibleFiles = signal(PAGE_SIZE);

  orphans = signal<StorageOrphan[] | null>(null);
  orphansOpen = signal(false);
  orphansLoading = signal(false);
  orphansError = signal('');
  visibleOrphans = signal(PAGE_SIZE);

  readonly details = computed(() => this.overview()?.details ?? null);
  readonly categories = computed(() => this.details()?.categories ?? []);
  readonly categoryLabels = computed(() => new Map(this.categories().map(c => [c.key, c.label])));
  readonly health = computed(() => this.healthMeta[this.overview()?.health ?? 'unknown']);
  readonly shownFiles = computed(() => this.files().slice(0, this.visibleFiles()));
  readonly shownOrphans = computed(() => (this.orphans() ?? []).slice(0, this.visibleOrphans()));
  readonly maxFileBytes = computed(() => Math.max(1, ...this.files().map(f => f.bytes)));
  readonly scanning = computed(() => this.scanState() !== 'idle');

  /** El último análisis falló y es más nuevo que el que se está mostrando. */
  readonly failedScan = computed(() => {
    const latest = this.latestStatus();
    const shown = this.overview()?.scan?.scanId ?? 0;
    return latest?.status === 'Failed' && latest.scanId > shown ? latest : null;
  });

  /** Las tres partes de la barra de capacidad: archivos de la aplicación, otros usos del disco y libre. */
  readonly capacityBar = computed(() => {
    const capacity = this.overview()?.capacity;
    if (!capacity || capacity.usedPercent === null || capacity.appPercent === null) {
      return null;
    }

    const app = Math.min(capacity.appPercent, capacity.usedPercent);
    const others = Math.max(capacity.usedPercent - app, 0);
    return { app, others, free: Math.max(100 - app - others, 0) };
  });

  /** Lo que ocupa en el disco algo distinto a los archivos de la aplicación (sistema, otras aplicaciones). */
  readonly otherUsedBytes = computed(() => {
    const overview = this.overview();
    const capacity = overview?.capacity;
    if (!overview || !capacity || capacity.totalBytes === null || capacity.freeBytes === null) {
      return 0;
    }

    return Math.max(capacity.totalBytes - capacity.freeBytes - overview.totalBytes, 0);
  });

  readonly leadText = computed(() => {
    const overview = this.overview();
    if (this.loading() || !overview?.hasScan) {
      return 'Mide, ubica y vigila.';
    }

    return `${this.bytes(overview.totalBytes)} en ${this.count(overview.totalFiles)} archivos.`;
  });

  readonly fullInText = computed(() => {
    const projection = this.overview()?.projection;
    return fullIn(projection?.monthsToFull, projection?.estimatedFullMonth);
  });

  readonly pareto = computed(() => {
    const pareto = this.details()?.pareto;
    if (!pareto || pareto.totalFiles === 0) {
      return '';
    }

    const share = (n: number) => `${this.count(n)} ${n === 1 ? 'archivo' : 'archivos'}`;
    return `El 50 % del espacio lo ocupan ${share(pareto.filesFor50Percent)} y el 80 %, ${share(pareto.filesFor80Percent)} (de ${this.count(pareto.totalFiles)}).`;
  });

  readonly monthlyChart = computed<ChartConfiguration['data']>(() => {
    const details = this.details();
    const series = buildMonthlySeries(details?.months ?? [], this.categories(), colombiaMonth());
    const unit = pickUnit(Math.max(0, ...series.byCategory.flatMap(c => c.values), ...series.cumulative));

    return {
      labels: series.months.map(monthLabel),
      datasets: [
        ...series.byCategory.map((category, index) => ({
          type: 'bar' as const,
          label: category.label,
          data: category.values.map(v => v / unit.factor),
          backgroundColor: colorFor(index),
          borderRadius: 4,
          stack: 'mes',
          order: 2,
        })),
        {
          type: 'line' as const,
          label: 'Total acumulado',
          data: series.cumulative.map(v => v / unit.factor),
          borderColor: '#dc2626',
          backgroundColor: '#dc2626',
          borderWidth: 2,
          pointRadius: 2,
          tension: 0.25,
          yAxisID: 'y1',
          order: 1,
        },
      ],
    };
  });

  readonly monthlyOptions = computed<ChartConfiguration['options']>(() => {
    const series = buildMonthlySeries(this.details()?.months ?? [], this.categories(), colombiaMonth());
    const unit = pickUnit(Math.max(0, ...series.byCategory.flatMap(c => c.values), ...series.cumulative));

    return {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: 'index', intersect: false },
      plugins: {
        legend: { position: 'bottom', labels: { usePointStyle: true, boxWidth: 8 } },
        tooltip: { callbacks: { label: ctx => ` ${ctx.dataset.label}: ${formatBytes(Number(ctx.parsed.y) * unit.factor)}` } },
      },
      scales: {
        x: { stacked: true, grid: { display: false } },
        y: { stacked: true, beginAtZero: true, grid: { color: GRID_COLOR }, title: { display: true, text: `Entró en el mes (${unit.label})` } },
        y1: { position: 'right', beginAtZero: true, grid: { drawOnChartArea: false }, title: { display: true, text: `Acumulado (${unit.label})` } },
      },
    };
  });

  readonly categoryChart = computed<ChartData<'doughnut'>>(() => ({
    labels: this.categories().map(c => c.label),
    datasets: [{
      data: this.categories().map(c => c.bytes),
      backgroundColor: this.categories().map((_, i) => colorFor(i)),
      borderWidth: 2,
      borderColor: '#fff',
    }],
  }));

  readonly categoryOptions: ChartConfiguration<'doughnut'>['options'] = {
    responsive: true,
    maintainAspectRatio: false,
    cutout: '62%',
    plugins: {
      legend: { display: false },
      tooltip: { callbacks: { label: ctx => ` ${ctx.label}: ${formatBytes(Number(ctx.parsed))}` } },
    },
  };

  readonly bucketChart = computed<ChartData<'bar'>>(() => ({
    labels: (this.details()?.sizeBuckets ?? []).map(b => b.label),
    datasets: [{
      label: 'Espacio',
      data: (this.details()?.sizeBuckets ?? []).map(b => b.bytes),
      backgroundColor: '#ffc61a',
      borderRadius: 6,
    }],
  }));

  readonly bucketOptions = computed<ChartConfiguration<'bar'>['options']>(() => {
    const buckets = this.details()?.sizeBuckets ?? [];
    const unit = pickUnit(Math.max(0, ...buckets.map(b => b.bytes)));

    return {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: {
          callbacks: {
            label: ctx => {
              const bucket = buckets[ctx.dataIndex];
              return ` ${formatBytes(bucket.bytes)} en ${formatCount(bucket.files)} archivos`;
            },
          },
        },
      },
      scales: {
        x: { grid: { display: false } },
        y: {
          beginAtZero: true,
          grid: { color: GRID_COLOR },
          ticks: { callback: value => `${(Number(value) / unit.factor).toLocaleString('es-CO', { maximumFractionDigits: 1 })} ${unit.label}` },
        },
      },
    };
  });

  /** Foto mensual del total: sirve para ver cómo evolucionó. Necesita al menos dos meses de análisis. */
  readonly historyChart = computed<ChartData<'line'>>(() => {
    const points = this.history();
    const unit = pickUnit(Math.max(0, ...points.map(p => p.totalBytes)));

    return {
      labels: points.map(p => monthLabel(p.month)),
      datasets: [{
        label: `Total de la aplicación (${unit.label})`,
        data: points.map(p => p.totalBytes / unit.factor),
        borderColor: '#0f1e44',
        backgroundColor: 'rgb(255 198 26 / 0.35)',
        fill: true,
        tension: 0.25,
        pointRadius: 3,
      }],
    };
  });

  readonly historyOptions = computed<ChartConfiguration<'line'>['options']>(() => {
    const points = this.history();
    const unit = pickUnit(Math.max(0, ...points.map(p => p.totalBytes)));

    return {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: { callbacks: { label: ctx => ` ${formatBytes(Number(ctx.parsed.y) * unit.factor)}` } },
      },
      scales: {
        x: { grid: { display: false } },
        y: { beginAtZero: true, grid: { color: GRID_COLOR }, title: { display: true, text: unit.label } },
      },
    };
  });

  readonly monthlyEmpty = computed(() => (this.details()?.months.length ?? 0) === 0);

  constructor() {
    Chart.defaults.font.family = "'Montserrat', 'Segoe UI', sans-serif";
    Chart.defaults.color = TEXT_COLOR;
    this.destroyRef.onDestroy(() => clearTimeout(this.pollTimer));
  }

  ngOnInit(): void {
    void this.load();
  }

  async load(): Promise<void> {
    this.loading.set(true);
    this.loadError.set('');

    const [overview, history] = await Promise.all([this.facade.getOverview(), this.facade.getHistory(12)]);

    if (overview.hasError || !overview.response) {
      this.loadError.set(overview.errors.join(' ') || 'No se pudo cargar el almacenamiento.');
      this.loading.set(false);
      return;
    }

    this.overview.set(overview.response);
    this.history.set(history.hasError ? [] : (history.response ?? []));
    this.loading.set(false);

    if (overview.response.hasScan) {
      this.orphans.set(null);
      this.visibleOrphans.set(PAGE_SIZE);
      await this.loadFiles();
      if (this.orphansOpen()) {
        await this.loadOrphans();
      }
    }

    await this.checkRunning();
  }

  async loadFiles(): Promise<void> {
    this.filesLoading.set(true);
    this.filesError.set('');
    this.visibleFiles.set(PAGE_SIZE);

    const result = await this.facade.getLargeFiles({
      category: this.filterCategory(),
      onlyOutliers: this.onlyOutliers(),
      take: 200,
    });

    if (result.hasError) {
      this.filesError.set(result.errors.join(' '));
    } else {
      this.files.set(result.response ?? []);
    }
    this.filesLoading.set(false);
  }

  setCategory(key: string): void {
    if (this.filterCategory() === key) {
      return;
    }

    this.filterCategory.set(key);
    void this.loadFiles();
  }

  toggleOutliers(): void {
    this.onlyOutliers.update(value => !value);
    void this.loadFiles();
  }

  showMoreFiles(): void {
    this.visibleFiles.update(value => value + PAGE_SIZE);
  }

  async toggleOrphans(): Promise<void> {
    this.orphansOpen.update(value => !value);
    if (this.orphansOpen() && this.orphans() === null) {
      await this.loadOrphans();
    }
  }

  private async loadOrphans(): Promise<void> {
    this.orphansLoading.set(true);
    this.orphansError.set('');

    const result = await this.facade.getOrphans();
    if (result.hasError) {
      this.orphansError.set(result.errors.join(' '));
    } else {
      this.orphans.set(result.response ?? []);
    }
    this.orphansLoading.set(false);
  }

  showMoreOrphans(): void {
    this.visibleOrphans.update(value => value + PAGE_SIZE);
  }

  /** "Analizar ahora": arranca el análisis en el servidor y vigila su avance. */
  async startScan(): Promise<void> {
    if (this.scanning()) {
      return;
    }

    this.scanState.set('starting');
    const result = await this.facade.startScan();

    if (result.hasError) {
      // Si ya había uno corriendo (de otra persona o el nocturno), se queda esperándolo; si no, solo avisa.
      this.scanState.set('idle');
      this.notifications.show('error', result.errors.join(' '));
    }

    await this.checkRunning();
  }

  /** Consulta el estado del análisis; mientras corra, vuelve a preguntar cada 3 segundos. */
  private async checkRunning(): Promise<void> {
    clearTimeout(this.pollTimer);

    const status = await this.facade.getStatus();
    const current = status.hasError ? null : status.response;
    this.latestStatus.set(current);

    if (current?.status === 'Running') {
      this.scanState.set('running');
      this.pollTimer = setTimeout(() => void this.checkRunning(), POLL_MS);
      return;
    }

    const wasScanning = this.scanState() !== 'idle';
    this.scanState.set('idle');

    if (wasScanning && current) {
      if (current.status === 'Completed') {
        this.notifications.show('success', 'Análisis de almacenamiento terminado.');
        await this.load();
      } else if (current.status === 'Failed') {
        this.notifications.show('error', current.error || 'El análisis de almacenamiento falló.');
      }
    }
  }

  async copy(text: string, done: string): Promise<void> {
    try {
      await navigator.clipboard.writeText(text);
      this.notifications.show('success', done);
    } catch {
      this.notifications.show('error', 'No se pudo copiar. Selecciónelo y cópielo a mano.');
    }
  }

  categoryLabel(key: string): string {
    return this.categoryLabels().get(key) ?? key;
  }

  barWidth(bytes: number): number {
    return Math.max(2, Math.round((bytes / this.maxFileBytes()) * 100));
  }

  scoreText(score: number | null): string {
    return score === null ? '' : score.toLocaleString('es-CO', { maximumFractionDigits: 1 });
  }

  closeMenuOnScroll(trigger: CdkMenuTrigger): void {
    document.addEventListener('scroll', () => trigger.close(), { capture: true, once: true });
  }
}

/** Mes actual (yyyy-MM) en hora de Colombia (UTC-5, sin horario de verano). */
function colombiaMonth(): string {
  return new Date(Date.now() - 5 * 3600 * 1000).toISOString().slice(0, 7);
}
```

#### 3.7.2 `src/app/features/storage-monitor/presentation/storage-board/storage-board.component.html`

```html
<section class="st" aria-labelledby="st-title">
  <!-- ── Banner ─────────────────────────────────────────────────────── -->
  <header class="st-banner">
    <app-joy-mascot class="st-banner__joy" pose="wave" [size]="165" />

    <div class="st-banner__panel">
      <div class="st-banner__text">
        <h1 id="st-title" class="st-banner__title">Almacenamiento <strong>del servidor</strong></h1>
        <p class="st-banner__lead">{{ leadText() }}</p>
        <p class="st-banner__sub">Cuánto ocupan los archivos de la aplicación, cuánto espacio queda y cuáles pesan de más.</p>
      </div>

      @if (overview(); as data) {
        @if (data.hasScan) {
          <div class="st-stats">
            <div class="st-stat">
              <i class="fa-solid fa-hard-drive" aria-hidden="true"></i>
              <strong>{{ bytes(data.totalBytes) }}</strong>
              <span>almacenado</span>
            </div>
            <div class="st-stat">
              <i class="fa-solid fa-file" aria-hidden="true"></i>
              <strong>{{ count(data.totalFiles) }}</strong>
              <span>{{ data.totalFiles === 1 ? 'archivo' : 'archivos' }}</span>
            </div>
            <div class="st-stat">
              <i class="fa-solid fa-arrow-trend-up" aria-hidden="true"></i>
              <strong>{{ data.projection ? bytes(data.projection.monthlyGrowthBytes) : '—' }}</strong>
              <span>por mes</span>
            </div>
            <div class="st-stat st-stat--{{ data.health }}">
              <i [class]="health().icon" aria-hidden="true"></i>
              <strong>{{ health().label }}</strong>
              <span>{{ data.capacity.usedPercent === null ? 'sin capacidad' : percent(data.capacity.usedPercent) + ' usado' }}</span>
            </div>
          </div>
        }
      }
    </div>
  </header>

  <!-- ── Panel ──────────────────────────────────────────────────────── -->
  <div class="st-panel">
    <div class="st-tools">
      <p class="st-hint">
        <i class="fa-solid fa-clock-rotate-left" aria-hidden="true"></i>
        @if (overview()?.scan; as scan) {
          <span>
            Último análisis: {{ scan.finishedAt ?? scan.startedAt | date: 'dd/MM/yyyy HH:mm' }}
            · {{ scan.triggeredBy }}
          </span>
        } @else {
          <span>Todavía no hay ningún análisis.</span>
        }
      </p>

      <span class="st-saving" aria-live="polite">
        @if (scanState() !== 'idle') {
          <i class="fa-solid fa-spinner fa-spin" aria-hidden="true"></i>
          {{ scanState() === 'starting' ? 'Iniciando…' : 'Analizando carpetas…' }}
        }
      </span>

      <button type="button" class="st-btn st-btn--gold" [disabled]="scanning() || loading()" (click)="startScan()">
        <i class="fa-solid fa-magnifying-glass-chart" aria-hidden="true"></i> Analizar ahora
      </button>
    </div>

    @if (failedScan(); as failed) {
      <div class="st-notice st-notice--error" role="alert">
        <i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i>
        <span>El último análisis falló: {{ failed.error || 'error desconocido' }}. Se muestran los datos del anterior.</span>
      </div>
    }

    @for (warning of details()?.warnings ?? []; track warning) {
      <div class="st-notice" role="status">
        <i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i>
        <span>{{ warning }}</span>
      </div>
    }

    @if (loadError()) {
      <div class="st-error" role="alert">
        <span>{{ loadError() }}</span>
        <button type="button" class="st-btn" (click)="load()">Reintentar</button>
      </div>
    } @else if (loading()) {
      <div class="st-skeleton" aria-busy="true" aria-label="Cargando almacenamiento">
        @for (placeholder of [1, 2, 3]; track placeholder) {
          <span></span>
        }
      </div>
    } @else if (overview(); as data) {
      @if (!data.hasScan) {
        <div class="st-empty">
          <i class="fa-solid fa-folder-open" aria-hidden="true"></i>
          <h2>Aún no hay datos</h2>
          <p>El análisis recorre las carpetas de archivos de la aplicación una vez por noche. Para ver el tablero ahora, pulsa <strong>Analizar ahora</strong>.</p>
        </div>
      } @else {
        <!-- ── Capacidad ────────────────────────────────────────────── -->
        <section class="st-block" aria-labelledby="st-capacity">
          <header class="st-block__head">
            <h2 id="st-capacity">Espacio disponible</h2>
            <span class="st-health st-health--{{ data.health }}">
              <i [class]="health().icon" aria-hidden="true"></i> {{ health().label }}
            </span>
          </header>

          @if (data.capacity.totalBytes !== null && capacityBar(); as bar) {
            <div class="st-capacity">
              <div class="st-capacity__bar" role="img"
                [attr.aria-label]="'Usado ' + percent(data.capacity.usedPercent) + ' de ' + bytes(data.capacity.totalBytes)">
                <span class="is-app" [style.width.%]="bar.app"></span>
                <span class="is-others" [style.width.%]="bar.others"></span>
                <span class="is-free" [style.width.%]="bar.free"></span>
              </div>
              <ul class="st-legend">
                <li><i class="is-app"></i> Archivos de la aplicación <strong>{{ bytes(data.totalBytes) }}</strong> ({{ percent(data.capacity.appPercent) }})</li>
                @if (bar.others > 0.05) {
                  <li><i class="is-others"></i> Otros usos del disco <strong>{{ bytes(otherUsedBytes()) }}</strong></li>
                }
                <li><i class="is-free"></i> Libre <strong>{{ bytes(data.capacity.freeBytes) }}</strong> de {{ bytes(data.capacity.totalBytes) }}</li>
              </ul>
              <p class="st-capacity__note">
                {{ data.capacity.source }}@if (data.capacity.path) { · <code>{{ data.capacity.path }}</code> }
                · {{ health().hint }}
              </p>
            </div>

            @if (data.projection; as projection) {
              <p class="st-projection">
                <i class="fa-solid fa-arrow-trend-up" aria-hidden="true"></i>
                <span>
                  Crece unos <strong>{{ bytes(projection.monthlyGrowthBytes) }}</strong> por mes
                  (promedio de los últimos {{ projection.monthsAveraged }} {{ projection.monthsAveraged === 1 ? 'mes completo' : 'meses completos' }}).
                  @if (projection.monthsToFull !== null) {
                    Al ritmo actual el espacio libre alcanza para <strong>{{ fullInText() }}</strong>.
                  }
                </span>
              </p>
            } @else {
              <p class="st-projection">
                <i class="fa-solid fa-circle-info" aria-hidden="true"></i>
                <span>Aún no hay un mes completo para calcular cuánto crece.</span>
              </p>
            }
          } @else {
            <p class="st-projection">
              <i class="fa-solid fa-circle-question" aria-hidden="true"></i>
              <span>No se pudo leer la capacidad del disco del servidor. Configure <code>StorageMonitor:QuotaGb</code> con el espacio asignado a la aplicación para ver el porcentaje y la proyección.</span>
            </p>
          }
        </section>

        <!-- ── Mes a mes ────────────────────────────────────────────── -->
        <section class="st-block" aria-labelledby="st-monthly">
          <header class="st-block__head">
            <h2 id="st-monthly">Mes a mes</h2>
            <p>Lo que entró cada mes, por carpeta, y el total acumulado.</p>
          </header>

          @if (monthlyEmpty()) {
            <p class="st-note">No hay archivos para graficar.</p>
          } @else {
            <div class="st-chart st-chart--tall">
              <canvas baseChart type="bar" [data]="monthlyChart()" [options]="monthlyOptions()"></canvas>
            </div>
            <p class="st-note">
              <i class="fa-solid fa-circle-info" aria-hidden="true"></i>
              Cada mes cuenta los archivos que <strong>siguen en el servidor</strong> y entraron en ese mes: lo que ya se borró no aparece.
            </p>
          }
        </section>

        <!-- ── Por carpeta y por tamaño ─────────────────────────────── -->
        <div class="st-grid">
          <section class="st-block" aria-labelledby="st-categories">
            <header class="st-block__head">
              <h2 id="st-categories">Por carpeta</h2>
            </header>

            <div class="st-donut">
              <div class="st-chart st-chart--donut">
                <canvas baseChart type="doughnut" [data]="categoryChart()" [options]="categoryOptions"></canvas>
              </div>
            </div>

            <div class="st-table-wrap">
              <table class="st-table st-table--compact">
                <thead>
                  <tr>
                    <th scope="col">Carpeta</th>
                    <th scope="col" class="is-num">Archivos</th>
                    <th scope="col" class="is-num">Tamaño</th>
                    <th scope="col" class="is-num">%</th>
                  </tr>
                </thead>
                <tbody>
                  @for (category of categories(); track category.key; let i = $index) {
                    <tr>
                      <td>
                        <span class="st-dot" [style.background]="'var(--st-c' + (i % 6) + ')'"></span>
                        {{ category.label }}
                      </td>
                      <td class="is-num">{{ count(category.files) }}</td>
                      <td class="is-num">{{ bytes(category.bytes) }}</td>
                      <td class="is-num">{{ percent(category.percent) }}</td>
                    </tr>
                  }
                </tbody>
              </table>
            </div>
          </section>

          <section class="st-block" aria-labelledby="st-sizes">
            <header class="st-block__head">
              <h2 id="st-sizes">Por tamaño de archivo</h2>
            </header>

            <div class="st-chart">
              <canvas baseChart type="bar" [data]="bucketChart()" [options]="bucketOptions()"></canvas>
            </div>

            @if (pareto()) {
              <p class="st-note"><i class="fa-solid fa-bullseye" aria-hidden="true"></i> {{ pareto() }}</p>
            }

            @if (details()?.extensions?.length) {
              <div class="st-table-wrap">
                <table class="st-table st-table--compact">
                  <thead>
                    <tr>
                      <th scope="col">Tipo</th>
                      <th scope="col" class="is-num">Archivos</th>
                      <th scope="col" class="is-num">Tamaño</th>
                      <th scope="col" class="is-num">%</th>
                    </tr>
                  </thead>
                  <tbody>
                    @for (extension of details()?.extensions ?? []; track extension.extension) {
                      <tr>
                        <td><code>{{ extension.extension }}</code></td>
                        <td class="is-num">{{ count(extension.files) }}</td>
                        <td class="is-num">{{ bytes(extension.bytes) }}</td>
                        <td class="is-num">{{ percent(extension.percent) }}</td>
                      </tr>
                    }
                  </tbody>
                </table>
              </div>
            }
          </section>
        </div>

        @if (history().length > 1) {
          <section class="st-block" aria-labelledby="st-history">
            <header class="st-block__head">
              <h2 id="st-history">Evolución del total</h2>
              <p>Una foto por mes (el último análisis de cada mes).</p>
            </header>
            <div class="st-chart">
              <canvas baseChart type="line" [data]="historyChart()" [options]="historyOptions()"></canvas>
            </div>
          </section>
        }

        <!-- ── Archivos más pesados ─────────────────────────────────── -->
        <section class="st-block" aria-labelledby="st-files">
          <header class="st-block__head">
            <h2 id="st-files">Archivos más pesados</h2>
            <p>
              Un archivo es <strong>atípico</strong> si pesa mucho más de lo normal para su tipo (por ejemplo, un PDF de 40 MB entre PDF de 200 KB).
              @if (details()?.outlierFiles) {
                Hay <strong>{{ count(details()?.outlierFiles) }}</strong> que suman <strong>{{ bytes(details()?.outlierBytes) }}</strong>.
              }
            </p>
          </header>

          <div class="st-filters">
            <div class="st-chips" role="group" aria-label="Filtrar por carpeta">
              <button type="button" class="st-chip" [class.is-active]="filterCategory() === ''" (click)="setCategory('')">Todas</button>
              @for (category of categories(); track category.key) {
                <button type="button" class="st-chip" [class.is-active]="filterCategory() === category.key" (click)="setCategory(category.key)">
                  {{ category.label }}
                </button>
              }
            </div>
            <button type="button" class="st-chip st-chip--toggle" [class.is-active]="onlyOutliers()" [attr.aria-pressed]="onlyOutliers()"
              (click)="toggleOutliers()">
              <i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i> Solo atípicos
            </button>
          </div>

          @if (filesError()) {
            <div class="st-error" role="alert">
              <span>{{ filesError() }}</span>
              <button type="button" class="st-btn" (click)="loadFiles()">Reintentar</button>
            </div>
          } @else {
            <div class="st-table-wrap" [attr.aria-busy]="filesLoading()">
              <table class="st-table">
                <colgroup>
                  <col class="col-file" />
                  <col class="col-folder" />
                  <col class="col-size" />
                  <col class="col-date" />
                  <col class="col-state" />
                  <col class="col-actions" />
                </colgroup>
                <thead>
                  <tr>
                    <th scope="col">Archivo</th>
                    <th scope="col">Carpeta</th>
                    <th scope="col">Tamaño</th>
                    <th scope="col">Modificado</th>
                    <th scope="col">Estado</th>
                    <th scope="col" class="is-center">Acciones</th>
                  </tr>
                </thead>
                <tbody>
                  @for (file of shownFiles(); track file.path) {
                    <tr [class.is-outlier]="file.isOutlier">
                      <td>
                        <span class="st-file" [title]="file.path">{{ file.name }}</span>
                        <small class="st-path" [title]="file.path">{{ folderOf(file.path) }}</small>
                      </td>
                      <td>{{ categoryLabel(file.category) }}</td>
                      <td>
                        <strong class="st-size">{{ bytes(file.bytes) }}</strong>
                        <span class="st-bar" aria-hidden="true"><i [style.width.%]="barWidth(file.bytes)"></i></span>
                      </td>
                      <td>{{ file.modifiedAt | date: 'dd/MM/yyyy' }}</td>
                      <td>
                        @if (file.isOutlier) {
                          <span class="st-tag st-tag--warn" [title]="'Puntaje ' + scoreText(file.score) + ' (desde 3,5 se considera atípico)'">Atípico</span>
                        } @else if (file.score !== null) {
                          <span class="st-tag">Normal</span>
                        } @else {
                          <span class="st-tag st-tag--muted" title="Hay pocos archivos de este tipo para saber qué es normal">Sin referencia</span>
                        }
                      </td>
                      <td class="is-center">
                        <button type="button" class="st-more" title="Opciones" #fileTrigger="cdkMenuTriggerFor"
                          [attr.aria-label]="'Opciones de ' + file.name" [cdkMenuTriggerFor]="fileMenu"
                          [cdkMenuTriggerData]="{ $implicit: file }" [cdkMenuPosition]="menuPosition"
                          (cdkMenuOpened)="closeMenuOnScroll(fileTrigger)">
                          <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                        </button>
                      </td>
                    </tr>
                  } @empty {
                    <tr>
                      <td colspan="6" class="st-table__empty">
                        {{ filesLoading() ? 'Cargando…' : 'No hay archivos con este filtro.' }}
                      </td>
                    </tr>
                  }
                </tbody>
              </table>
            </div>

            @if (files().length > shownFiles().length) {
              <button type="button" class="st-btn st-btn--more" (click)="showMoreFiles()">
                Ver más ({{ files().length - shownFiles().length }})
              </button>
            }
          }
        </section>

        <!-- ── Lo normal por tipo ───────────────────────────────────── -->
        @if (details()?.groups?.length) {
          <section class="st-block" aria-labelledby="st-groups">
            <header class="st-block__head">
              <h2 id="st-groups">Qué es normal para cada tipo</h2>
              <p>
                Se compara cada archivo con los de su mismo tipo y carpeta (mediana y dispersión del tamaño).
                Los tipos con menos de 20 archivos se juntan en «otros tipos». Nunca se marca un archivo menor a {{ bytes(details()?.outlierMinBytes) }}.
              </p>
            </header>

            <div class="st-table-wrap">
              <table class="st-table">
                <thead>
                  <tr>
                    <th scope="col">Tipo</th>
                    <th scope="col">Carpeta</th>
                    <th scope="col" class="is-num">Archivos</th>
                    <th scope="col" class="is-num">Tamaño normal (mediana)</th>
                    <th scope="col" class="is-num">Atípico desde</th>
                    <th scope="col" class="is-num">Atípicos</th>
                  </tr>
                </thead>
                <tbody>
                  @for (group of details()?.groups ?? []; track group.category + group.extension) {
                    <tr>
                      <td><code>{{ group.extension }}</code></td>
                      <td>{{ categoryLabel(group.category) }}</td>
                      <td class="is-num">{{ count(group.files) }}</td>
                      <td class="is-num">{{ bytes(group.medianBytes) }}</td>
                      <td class="is-num">{{ group.thresholdBytes === null ? '—' : bytes(group.thresholdBytes) }}</td>
                      <td class="is-num">
                        @if (group.outlierFiles > 0) {
                          <strong>{{ count(group.outlierFiles) }}</strong> · {{ bytes(group.outlierBytes) }}
                        } @else {
                          0
                        }
                      </td>
                    </tr>
                  }
                </tbody>
              </table>
            </div>
          </section>
        }

        <!-- ── Huérfanos ────────────────────────────────────────────── -->
        <section class="st-block" aria-labelledby="st-orphans">
          <header class="st-block__head">
            <h2 id="st-orphans">Archivos sin registro</h2>
            <p>
              Están en la carpeta pero ningún registro de la base los usa
              ({{ count(data.orphanFiles) }} · {{ bytes(data.orphanBytes) }}).
              Es solo informativo: <strong>revise antes de borrar</strong>, desde aquí no se elimina nada.
            </p>
          </header>

          <button type="button" class="st-btn st-btn--more" [attr.aria-expanded]="orphansOpen()" (click)="toggleOrphans()">
            <i [class]="orphansOpen() ? 'fa-solid fa-chevron-up' : 'fa-solid fa-chevron-down'" aria-hidden="true"></i>
            {{ orphansOpen() ? 'Ocultar la lista' : 'Ver la lista' }}
          </button>

          @if (orphansOpen()) {
            @if (orphansError()) {
              <div class="st-error" role="alert">
                <span>{{ orphansError() }}</span>
              </div>
            } @else {
              <div class="st-table-wrap" [attr.aria-busy]="orphansLoading()">
                <table class="st-table">
                  <colgroup>
                    <col class="col-file" />
                    <col class="col-folder" />
                    <col class="col-size" />
                    <col class="col-date" />
                    <col class="col-actions" />
                  </colgroup>
                  <thead>
                    <tr>
                      <th scope="col">Archivo</th>
                      <th scope="col">Carpeta</th>
                      <th scope="col">Tamaño</th>
                      <th scope="col">Modificado</th>
                      <th scope="col" class="is-center">Acciones</th>
                    </tr>
                  </thead>
                  <tbody>
                    @for (orphan of shownOrphans(); track orphan.path) {
                      <tr>
                        <td>
                          <span class="st-file" [title]="orphan.path">{{ orphan.name }}</span>
                          <small class="st-path" [title]="orphan.path">{{ folderOf(orphan.path) }}</small>
                        </td>
                        <td>{{ categoryLabel(orphan.category) }}</td>
                        <td><strong class="st-size">{{ bytes(orphan.bytes) }}</strong></td>
                        <td>{{ orphan.modifiedAt | date: 'dd/MM/yyyy' }}</td>
                        <td class="is-center">
                          <button type="button" class="st-more" title="Opciones" #orphanTrigger="cdkMenuTriggerFor"
                            [attr.aria-label]="'Opciones de ' + orphan.name" [cdkMenuTriggerFor]="fileMenu"
                            [cdkMenuTriggerData]="{ $implicit: orphan }" [cdkMenuPosition]="menuPosition"
                            (cdkMenuOpened)="closeMenuOnScroll(orphanTrigger)">
                            <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                          </button>
                        </td>
                      </tr>
                    } @empty {
                      <tr>
                        <td colspan="5" class="st-table__empty">
                          {{ orphansLoading() ? 'Cargando…' : 'No hay archivos sin registro.' }}
                        </td>
                      </tr>
                    }
                  </tbody>
                </table>
              </div>

              @if ((orphans()?.length ?? 0) > shownOrphans().length) {
                <button type="button" class="st-btn st-btn--more" (click)="showMoreOrphans()">
                  Ver más ({{ (orphans()?.length ?? 0) - shownOrphans().length }})
                </button>
              }
            }
          }
        </section>
      }
    }
  </div>
</section>

<!-- Menú ⋯ de cada archivo -->
<ng-template #fileMenu let-file>
  <div class="st-menu" cdkMenu>
    <button type="button" class="st-menu__item" cdkMenuItem (cdkMenuItemTriggered)="copy(file.path, 'Ruta copiada.')">
      <i class="fa-solid fa-copy" aria-hidden="true"></i> Copiar ruta completa
    </button>
    <button type="button" class="st-menu__item" cdkMenuItem (cdkMenuItemTriggered)="copy(file.name, 'Nombre copiado.')">
      <i class="fa-solid fa-file-signature" aria-hidden="true"></i> Copiar nombre del archivo
    </button>
  </div>
</ng-template>
```

#### 3.7.3 `src/app/features/storage-monitor/presentation/storage-board/storage-board.component.scss`

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;

// Mismos colores que las gráficas (CHART_COLORS en storage-format.ts).
@mixin host {
  @include pd.pd-tokens;
  --st-c0: #ffc61a;
  --st-c1: #0f1e44;
  --st-c2: #6b7488;
  --st-c3: #aab3c8;
  --st-c4: #f5a800;
  --st-c5: #1b3270;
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
  max-width: 1200px;
  margin: 0 auto;
}

// ── Botones ──────────────────────────────────────────────────────────
.st-btn {
  @include pd.pd-btn-outline;
  padding: 0.55rem 1rem;
  font-size: 0.82rem;
  white-space: nowrap;

  &--gold {
    @include pd.pd-btn-gold;
    padding: 0.55rem 1.1rem;
    font-size: 0.85rem;
  }

  &--more {
    align-self: flex-start;
  }

  &:disabled {
    opacity: 0.55;
    cursor: not-allowed;
  }
}

// ── Banner ───────────────────────────────────────────────────────────
.st-banner {
  position: relative;
  padding: 0.9rem 0.9rem 2.2rem;
  border-radius: var(--pd-radius);
  background: linear-gradient(135deg, #fffbeb 0%, #ffffff 100%);
  box-shadow: var(--pd-shadow);

  &__joy {
    position: absolute;
    bottom: 1.1rem;
    left: 0.5rem;
    z-index: 2;
  }

  &__panel {
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    gap: 1.5rem;
    min-height: 11.5rem;
    margin-left: 7rem;
    padding: 1.1rem 1.5rem 1.1rem 4.5rem;
    border-radius: 20px;
    background:
      radial-gradient(circle at 78% 120%, rgba(13, 13, 14, 0.28), transparent 45%),
      linear-gradient(120deg, #000000 0%, #0000007a 60%, #000000 100%);
    color: #fff;
    box-shadow: 0 10px 26px rgb(8 18 48 / 0.3);
  }

  &__title {
    margin: 0;
    font-size: clamp(1.4rem, 2.6vw, 2rem);
    font-weight: 500;
    line-height: 1.15;

    strong {
      font-weight: 800;
    }
  }

  &__lead {
    margin: 0.5rem 0 0;
    color: var(--pd-gold);
    font-size: 1.05rem;
    font-weight: 700;
  }

  &__sub {
    max-width: 34rem;
    margin: 0.35rem 0 0;
    color: rgb(255 255 255 / 0.85);
    font-size: 0.9rem;
  }

  @media (max-width: 991.98px) {
    &__panel {
      grid-template-columns: 1fr;
    }
  }

  @media (max-width: 767.98px) {
    &__joy {
      display: none;
    }

    &__panel {
      min-height: 0;
      margin-left: 0;
      padding: 1.25rem;
    }
  }
}

.st-stats {
  display: grid;
  grid-auto-columns: minmax(6.5rem, 1fr);
  grid-auto-flow: column;
  gap: 0.75rem;

  @media (max-width: 575.98px) {
    grid-auto-flow: row;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 0.5rem;
  }
}

.st-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.15rem;
  min-width: 0;
  padding: 0.9rem 1rem;
  border-radius: 18px;
  background: #fff;
  color: var(--pd-navy);
  text-align: center;
  box-shadow: 0 14px 30px rgb(8 18 48 / 0.28);

  i {
    color: var(--pd-gold-deep);
    font-size: 1.3rem;
  }

  strong {
    font-size: 1.35rem;
    font-weight: 800;
    line-height: 1.15;
    font-variant-numeric: tabular-nums;
  }

  span {
    color: var(--pd-muted);
    font-size: 0.76rem;
    font-weight: 600;
  }

  &--warning i {
    color: #d97706;
  }

  &--critical i {
    color: #dc2626;
  }

  &--ok i {
    color: var(--pd-ok);
  }

  @media (max-width: 575.98px) {
    padding: 0.7rem 0.4rem;

    strong {
      font-size: 1.1rem;
    }
  }
}

// ── Panel blanco ─────────────────────────────────────────────────────
.st-panel {
  position: relative;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1.15rem;
  margin-top: -1.5rem;
  padding: 1.15rem 1.25rem 1.4rem;
  border: 1px solid var(--pd-line);
  border-radius: var(--pd-radius);
  background: rgb(255 255 255 / 0.97);
  box-shadow: var(--pd-shadow);
}

.st-tools {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.65rem;

  @media (max-width: 575.98px) {
    .st-saving {
      flex: 1 1 100%;
      min-width: 0;
      text-align: left;
    }

    > .st-btn {
      flex: 1 1 0;
    }
  }
}

.st-hint {
  display: flex;
  flex: 1 1 18rem;
  align-items: center;
  gap: 0.5rem;
  margin: 0;
  color: var(--pd-muted);
  font-size: 0.8rem;

  i {
    color: var(--pd-gold-deep);
  }
}

.st-saving {
  min-width: 6.5rem;
  color: var(--pd-muted);
  font-size: 0.78rem;
  font-weight: 700;
  text-align: right;
}

// ── Avisos ───────────────────────────────────────────────────────────
.st-notice {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  padding: 0.65rem 0.9rem;
  border-radius: var(--pd-radius-sm);
  background: var(--pd-gold-soft);
  color: #6b4b00;
  font-size: 0.82rem;

  i {
    margin-top: 0.15rem;
  }

  &--error {
    background: #fef2f2;
    color: #b91c1c;
  }
}

// ── Bloques ──────────────────────────────────────────────────────────
.st-block {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  min-width: 0;

  &__head {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 0.25rem 0.9rem;

    h2 {
      margin: 0;
      color: var(--pd-navy);
      font-size: 1.05rem;
      font-weight: 800;
    }

    p {
      flex: 1 1 18rem;
      margin: 0;
      color: var(--pd-muted);
      font-size: 0.78rem;
      line-height: 1.45;
    }
  }
}

.st-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.5rem;

  @media (max-width: 991.98px) {
    grid-template-columns: minmax(0, 1fr);
  }
}

.st-note {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  margin: 0;
  color: var(--pd-muted);
  font-size: 0.78rem;
  line-height: 1.45;

  i {
    margin-top: 0.15rem;
    color: var(--pd-gold-deep);
  }
}

// ── Capacidad ────────────────────────────────────────────────────────
.st-health {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.25rem 0.7rem;
  border-radius: 999px;
  background: #eef2fa;
  color: var(--pd-navy);
  font-size: 0.74rem;
  font-weight: 800;

  &--ok {
    background: #dcfce7;
    color: #166534;
  }

  &--warning {
    background: #fef3c7;
    color: #92400e;
  }

  &--critical {
    background: #fee2e2;
    color: #b91c1c;
  }
}

.st-capacity {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;

  &__bar {
    display: flex;
    height: 1.1rem;
    overflow: hidden;
    border-radius: 999px;
    background: #eef2fa;

    span {
      display: block;
      height: 100%;
      transition: width 0.4s var(--pd-ease);
    }

    .is-app {
      background: var(--pd-gold);
    }

    .is-others {
      background: #aab3c8;
    }

    .is-free {
      background: transparent;
    }
  }

  &__note {
    margin: 0;
    color: var(--pd-muted);
    font-size: 0.76rem;

    code {
      color: var(--pd-navy-2);
      font-size: 0.74rem;
      overflow-wrap: anywhere;
    }
  }
}

.st-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem 1.4rem;
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: 0.8rem;

  li {
    display: flex;
    align-items: center;
    gap: 0.45rem;
  }

  i {
    display: inline-block;
    width: 0.8rem;
    height: 0.8rem;
    border-radius: 4px;
    border: 1px solid var(--pd-line);
    background: #eef2fa;

    &.is-app {
      border-color: var(--pd-gold);
      background: var(--pd-gold);
    }

    &.is-others {
      border-color: #aab3c8;
      background: #aab3c8;
    }
  }
}

.st-projection {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  margin: 0;
  padding: 0.7rem 0.9rem;
  border-radius: var(--pd-radius-sm);
  background: #f8faff;
  font-size: 0.84rem;
  line-height: 1.45;

  i {
    margin-top: 0.15rem;
    color: var(--pd-gold-deep);
  }

  code {
    color: var(--pd-navy-2);
    font-size: 0.78rem;
  }
}

// ── Gráficas ─────────────────────────────────────────────────────────
.st-chart {
  position: relative;
  height: 15rem;

  &--tall {
    height: 20rem;
  }

  &--donut {
    width: 13rem;
    height: 13rem;
  }
}

.st-donut {
  display: flex;
  justify-content: center;
}

.st-dot {
  display: inline-block;
  width: 0.7rem;
  height: 0.7rem;
  margin-right: 0.4rem;
  border-radius: 50%;
}

// ── Filtros ──────────────────────────────────────────────────────────
.st-filters {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.6rem 1rem;
}

.st-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.st-chip {
  @include pd.pd-pill;
  @include focus-ring;
  padding: 0.4rem 0.9rem;
  font-size: 0.78rem;

  &--toggle i {
    margin-right: 0.3rem;
  }
}

// ── Tablas ───────────────────────────────────────────────────────────
.st-table-wrap {
  overflow-x: auto;
  border: 1px solid var(--pd-line);
  border-radius: 16px;
  box-shadow: var(--pd-shadow-sm);
}

.st-table {
  width: 100%;
  min-width: 46rem; // en pantallas angostas la tabla se desplaza de lado
  border-collapse: separate;
  border-spacing: 0;
  table-layout: fixed;
  font-size: 0.8rem;

  .col-folder {
    width: 10rem;
  }

  .col-size {
    width: 11rem;
  }

  .col-date {
    width: 7rem;
  }

  .col-state {
    width: 8rem;
  }

  .col-actions {
    width: 6rem;
  }

  th,
  td {
    padding: 0.6rem 0.6rem;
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

  tr.is-outlier td {
    background: #fffaf0;
  }

  .is-center {
    text-align: center;
  }

  .is-num {
    text-align: right;
    font-variant-numeric: tabular-nums;
  }

  &--compact {
    min-width: 0;
    table-layout: auto;
    font-size: 0.78rem;

    th,
    td {
      padding: 0.45rem 0.6rem;
    }
  }

  &__empty {
    padding: 1.4rem 1rem;
    color: var(--pd-muted);
    text-align: center;
  }

  code {
    color: var(--pd-navy-2);
    font-size: 0.78rem;
    font-weight: 700;
  }
}

.st-file {
  display: block;
  color: var(--pd-navy);
  font-weight: 700;
}

.st-path {
  display: block;
  color: var(--pd-muted);
  font-size: 0.7rem;
  overflow-wrap: anywhere;
}

.st-size {
  display: block;
  font-variant-numeric: tabular-nums;
}

.st-bar {
  display: block;
  height: 0.35rem;
  margin-top: 0.3rem;
  overflow: hidden;
  border-radius: 999px;
  background: #eef2fa;

  i {
    display: block;
    height: 100%;
    border-radius: 999px;
    background: var(--pd-gold);
  }
}

.st-tag {
  display: inline-block;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: #eef2fa;
  color: var(--pd-navy);
  font-size: 0.7rem;
  font-weight: 800;

  &--warn {
    background: #fee2e2;
    color: #b91c1c;
  }

  &--muted {
    background: #f3f4f6;
    color: var(--pd-muted);
  }
}

// ── Botón ⋯ y su menú ────────────────────────────────────────────────
.st-more {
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
.st-menu {
  @include host;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  min-width: 14rem;
  padding: 0.4rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: var(--pd-surface);
  box-shadow: 0 18px 40px rgb(15 30 68 / 0.22);
  animation: st-menu-in 0.16s var(--pd-ease) both;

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

// ── Estados ──────────────────────────────────────────────────────────
.st-error {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.75rem 1rem;
  border-radius: var(--pd-radius-sm);
  background: #fef2f2;
  color: #b91c1c;
}

.st-skeleton {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;

  span {
    display: block;
    height: 6rem;
    border-radius: 16px;
    background: linear-gradient(90deg, #eef2fa 25%, #f8faff 50%, #eef2fa 75%);
    background-size: 200% 100%;
    animation: st-shimmer 1.2s linear infinite;
  }
}

.st-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
  padding: 2rem 1rem;
  color: var(--pd-muted);
  text-align: center;

  i {
    color: var(--pd-gold-deep);
    font-size: 2.2rem;
  }

  h2 {
    margin: 0;
    color: var(--pd-navy);
    font-size: 1.1rem;
    font-weight: 800;
  }

  p {
    max-width: 32rem;
    margin: 0;
    font-size: 0.86rem;
  }
}

@keyframes st-menu-in {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
}

@keyframes st-shimmer {
  to {
    background-position: -200% 0;
  }
}

@include pd.pd-reduced-motion {
  .st-skeleton span,
  .st-menu,
  .st-capacity__bar span {
    animation: none;
    transition: none;
  }
}
```

### 3.8 `src/app/app.routes.ts`

Agregue esta ruta justo antes de la de `roles-permissions`. `permissionGuard` manda al inicio a quien no tenga la página **Almacenamiento**:

```ts
  {
    // Pantalla "Almacenamiento": solo para roles con el permiso almacenamiento (SuperUsuario).
    path: 'almacenamiento',
    canActivate: [permissionGuard],
    loadComponent: () =>
      import('@features/storage-monitor/presentation/storage-page/storage-page.component').then(m => m.StoragePageComponent)
  },
```

El menú lateral no necesita cambios: la página sale de `dbo.menu` (la creó el script) y se ve en *Administración*. Si ya usa el menú administrable, puede moverla desde **Menús**.

### 3.9 Probar

1. `ng build` sin errores. La prueba opcional del paso 3.5: `ng test --include 'src/app/features/storage-monitor/**/*.spec.ts'` (8 casos; si `ng test` del proyecto completo no compila por specs viejos ajenos, use un `tsconfig.spec` temporal que incluya solo ese archivo).
2. Entre con un SuperUsuario: en el sidebar, **Administración → Almacenamiento**.
3. Sin análisis previo: aparece «Aún no hay datos». Pulse **Analizar ahora**: el botón queda deshabilitado con «Analizando carpetas…»; al terminar sale el aviso y el tablero se llena.
4. Revise:
   - **Espacio disponible**: barra y leyenda coherentes con el Explorador de archivos. Si dice «No se pudo leer la capacidad…», configure `StorageMonitor:QuotaGb`.
   - **Mes a mes**: las barras suman lo que entró cada mes por carpeta y la línea roja es el acumulado.
   - **Archivos más pesados**: pulse **Solo atípicos** y cambie de carpeta; en una fila, **⋯ → Copiar ruta completa** y pegue la ruta en el Explorador.
   - **Archivos sin registro → Ver la lista**: abra dos o tres rutas y confirme en la base que de verdad no tienen registro antes de borrar nada.
5. Entre con un usuario sin la página: `/almacenamiento` lo devuelve al inicio.

---

## Cómo leer los resultados

| Si ve... | Significa | Qué hacer |
|---|---|---|
| **Crítico** o «alcanza para 2 meses» | Poco espacio libre o crecimiento alto | Ampliar el disco o limpiar; empiece por los atípicos |
| Pareto: «el 50 % lo ocupan 40 archivos» | Pocos archivos enormes | Revisar esos archivos (¿escaneos de mala calidad, videos, copias?) |
| Pareto: «el 50 % lo ocupan 80.000 archivos» | Muchos archivos pequeños | Es crecimiento natural: planear capacidad, no limpiar |
| **Atípico** en PDF o imágenes | Pesa mucho más que lo normal de su tipo | Pedir una versión comprimida; ¿se podría limitar el tamaño al subir? |
| **Sin referencia** | Hay menos de 20 archivos de ese tipo | Juzgue por el tamaño absoluto |
| **Archivos sin registro** con muchos GB | Quedaron archivos de solicitudes o imágenes ya eliminadas | Confirmar y borrar manualmente; no desde la aplicación |
| Un mes con un salto enorme | Carga masiva o copia de archivos antiguos (se toma la fecha más antigua entre creación y modificación) | Revisar ese mes en los pesados |

## Notas

- **Nada se borra ni se modifica:** el monitor solo lee. La tabla `storage_scan` es el único dato nuevo.
- **Una fila por análisis:** unos 30 a 100 KB de JSON al día. Si quiere limpiar el historial, borre filas antiguas de `storage_scan`; el tablero siempre usa la última `Completed`.
- **Un análisis fallido no reemplaza al último bueno:** la pantalla muestra los datos del anterior y avisa el motivo.
- **Para medir otra carpeta** (por ejemplo, la de reportes generados) agréguela en `StorageMonitor:ExtraRoots`.
- **Ideas para después:** alerta por correo cuando la salud pase a *atención* o *crítico* (usando la cola de correos que ya existe), y un tope de tamaño al subir adjuntos.

## Volver atrás (opcional)

Retire la ruta de `app.routes.ts` y la carpeta `features/storage-monitor` (Angular), la línea de `Program.cs`, los registros del servicio y los archivos nuevos del API, y en SQL:

```sql
DELETE p FROM dbo.permissions p JOIN dbo.menu m ON m.id_menu = p.id_menu WHERE m.path = N'almacenamiento';
DELETE FROM dbo.menu WHERE path = N'almacenamiento';
DROP TABLE IF EXISTS dbo.storage_scan;
```
