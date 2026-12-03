# Guía: menú lateral administrable (SQL + API + Angular)

Pantalla **Menús** (`/menus-admin`), solo para el administrador, para crear, editar, ocultar y ordenar los grupos y las páginas del menú lateral. El sidebar deja de tener los grupos escritos en el código: grupo, orden y visibilidad salen de la base de datos.

> **Prefijo DOCCB:** representa el prefijo real de los proyectos y namespaces; `DOCCbDbContext` es su DbContext. Reemplácelos al pegar el código.

## Qué hace

| Acción | Cómo |
|---|---|
| Ver todo el menú | Una tabla por grupo (igual que el sidebar): primero los accesos directos, luego cada grupo |
| Ordenar páginas | Arrastrar desde la manija ⠿, dentro del grupo o a otro grupo. Se guarda solo |
| Ordenar grupos y funciones | Botón **⋯** → Subir / Bajar |
| Crear | **Nuevo menú** (página o función) y **Nuevo grupo** |
| Editar | **⋯** → Editar: nombre, ícono, grupo y si se ve en el menú. **La ruta no se cambia** |
| Ocultar | **⋯** → Ocultar del menú (el permiso sigue existiendo) |
| Eliminar | Solo si no tiene funciones ni roles activos; un grupo, solo si está vacío |

Quién la usa: solo los roles con el permiso `menus-admin` (el script se lo da a **SuperUsuario**). El API responde 403 a los demás.

## Orden de despliegue

1. **SQL** (parte 1): crea las tablas y deja el menú como se ve hoy.
2. **API** (parte 2).
3. **Angular** (parte 3).

> Si publica Angular antes que el API, todas las páginas saldrían como accesos directos (sin grupo).

Antes de empezar haga un commit en ambos proyectos.

---

## Parte 1. Base de datos

### 1.1 `DOCCB.Infraestructure/Persistence/Scripts SQL/Updates/MenuAdministrable.sql` (nuevo)

Se puede ejecutar varias veces. Solo la primera vez crea los 6 grupos actuales y ubica cada página con las mismas reglas que hoy usa el sidebar.

```sql
/* =====================================================================
   Menú administrable: grupos, orden y visibilidad del menú lateral
   Base de datos: DB · Esquema: dbo · Motor: SQL Server.
   Idempotente: se puede ejecutar varias veces sin duplicar nada.

   1. Crea dbo.menu_group (los grupos del sidebar, antes fijos en el código).
   2. Agrega a dbo.menu: id_menu_group (grupo) e is_visible (pintar o no en el sidebar).
   3. SOLO la primera vez: crea los 6 grupos actuales, ubica cada página en su
      grupo con las mismas reglas que hoy usa el sidebar y deja el mismo orden
      alfabético que se ve hoy.
   4. Crea la página "Menús" (path menus-admin) y se la da a SuperUsuario.

   No cambia ningún path: los permisos y [RequirePermission] siguen iguales.
   ===================================================================== */
SET NOCOUNT ON;
SET XACT_ABORT ON;
GO

/* 1. Tabla de grupos */
IF OBJECT_ID(N'dbo.menu_group', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.menu_group (
        id_menu_group INT IDENTITY(1, 1) NOT NULL CONSTRAINT pk_menu_group PRIMARY KEY,
        name          NVARCHAR(100) NOT NULL,
        icon          NVARCHAR(100) NOT NULL,
        sort_order    INT NOT NULL CONSTRAINT df_menu_group_sort_order DEFAULT (0)
    );

    CREATE UNIQUE INDEX ux_menu_group_name ON dbo.menu_group (name);
END;
GO

/* 2. Columnas nuevas en dbo.menu */
IF COL_LENGTH('dbo.menu', 'id_menu_group') IS NULL
    ALTER TABLE dbo.menu ADD id_menu_group INT NULL
        CONSTRAINT fk_menu_menu_group REFERENCES dbo.menu_group (id_menu_group);
GO

IF COL_LENGTH('dbo.menu', 'is_visible') IS NULL
    ALTER TABLE dbo.menu ADD is_visible BIT NOT NULL
        CONSTRAINT df_menu_is_visible DEFAULT (1);
GO

/* 3. Primera vez: los grupos que hoy están fijos en el sidebar. */
IF NOT EXISTS (SELECT 1 FROM dbo.menu_group)
BEGIN
    BEGIN TRANSACTION;

    DECLARE @groups TABLE (group_key NVARCHAR(50) PRIMARY KEY, name NVARCHAR(100), icon NVARCHAR(100), sort_order INT);
    INSERT INTO @groups (group_key, name, icon, sort_order) VALUES
        (N'solicitudes',         N'Solicitudes',                      N'fa-solid fa-file-pen',     10),
        (N'administracion',      N'Administración',                   N'fa-solid fa-sliders',      20),
        (N'talento-cultura',     N'Talento y Cultura',                N'fa-solid fa-people-group', 30),
        (N'bienestar',           N'Bienestar',                        N'fa-solid fa-heart-pulse',  40),
        (N'puntos-dorados',      N'Administración de Puntos Dorados', N'fa-solid fa-star',         50),
        (N'admin-recordatorios', N'Admin recordatorios',              N'fa-solid fa-bell',         60);

    INSERT INTO dbo.menu_group (name, icon, sort_order)
    SELECT name, icon, sort_order FROM @groups ORDER BY sort_order;

    /* Valores de menu_group que el sidebar reconocía (sin importar tildes ni mayúsculas). */
    DECLARE @aliases TABLE (alias NVARCHAR(100), group_key NVARCHAR(50));
    INSERT INTO @aliases (alias, group_key) VALUES
        (N'Solicitudes',         N'solicitudes'),
        (N'Administración',      N'administracion'),
        (N'Talento y Cultura',   N'talento-cultura'),
        (N'talento-cultura',     N'talento-cultura'),
        (N'Bienestar',           N'bienestar'),
        (N'Puntos Dorados',      N'puntos-dorados'),
        (N'puntos-dorados',      N'puntos-dorados'),
        (N'Admin recordatorios', N'admin-recordatorios'),
        (N'admin-recordatorios', N'admin-recordatorios');

    /* Rutas que el sidebar agrupaba aunque menu_group viniera vacío. */
    DECLARE @routes TABLE (path NVARCHAR(50), group_key NVARCHAR(50));
    INSERT INTO @routes (path, group_key) VALUES
        (N'requests',             N'solicitudes'),
        (N'certificates',         N'solicitudes'),
        (N'approvers',            N'solicitudes'),
        (N'user-administration',  N'administracion'),
        (N'roles-permissions',    N'administracion'),
        (N'auditoria',            N'administracion'),
        (N'critical-positions',   N'talento-cultura'),
        (N'key-talent',           N'talento-cultura'),
        (N'user-mental-health',   N'bienestar'),
        (N'admin-mental-health',  N'bienestar'),
        (N'puntos-dorados-admin', N'puntos-dorados'),
        (N'grupos',               N'admin-recordatorios'),
        (N'registro-correos',     N'admin-recordatorios');

    /* 3.1 Páginas: primero por el nombre del grupo... */
    UPDATE m
    SET id_menu_group = g.id_menu_group
    FROM dbo.menu m
    JOIN @aliases a ON LTRIM(RTRIM(m.menu_group)) COLLATE Latin1_General_CI_AI = a.alias COLLATE Latin1_General_CI_AI
    JOIN @groups k ON k.group_key = a.group_key
    JOIN dbo.menu_group g ON g.name = k.name COLLATE DATABASE_DEFAULT
    WHERE m.id_parent IS NULL;

    /* ...y si no, por la ruta. */
    UPDATE m
    SET id_menu_group = g.id_menu_group
    FROM dbo.menu m
    JOIN @routes r ON r.path COLLATE DATABASE_DEFAULT =
                      LOWER(CASE WHEN LEFT(m.path, 1) = N'/' THEN SUBSTRING(m.path, 2, 50) ELSE m.path END)
    JOIN @groups k ON k.group_key = r.group_key
    JOIN dbo.menu_group g ON g.name = k.name COLLATE DATABASE_DEFAULT
    WHERE m.id_parent IS NULL
      AND m.id_menu_group IS NULL;

    /* 3.2 Funciones: el grupo de su página. */
    UPDATE f
    SET id_menu_group = p.id_menu_group
    FROM dbo.menu f
    JOIN dbo.menu p ON p.id_menu = f.id_parent;

    /* 3.3 El mismo orden de hoy: el sidebar ordenaba las páginas alfabéticamente. */
    WITH pages AS (
        SELECT id_menu, ROW_NUMBER() OVER (PARTITION BY id_menu_group ORDER BY name, id_menu) AS position
        FROM dbo.menu
        WHERE id_parent IS NULL
    )
    UPDATE m
    SET sort_order = p.position * 10
    FROM dbo.menu m
    JOIN pages p ON p.id_menu = m.id_menu;

    /* Las funciones conservan su orden actual, numerado de 10 en 10. */
    WITH functions AS (
        SELECT id_menu, ROW_NUMBER() OVER (PARTITION BY id_parent ORDER BY sort_order, name, id_menu) AS position
        FROM dbo.menu
        WHERE id_parent IS NOT NULL
    )
    UPDATE m
    SET sort_order = f.position * 10
    FROM dbo.menu m
    JOIN functions f ON f.id_menu = m.id_menu;

    /* 3.4 "auditoria-modulos" es solo un permiso: no se pinta (antes estaba fijo en el código). */
    UPDATE dbo.menu
    SET is_visible = 0
    WHERE LOWER(path) LIKE N'auditoria-modulos%'
       OR LOWER(path) LIKE N'/auditoria-modulos%';

    COMMIT TRANSACTION;
    PRINT N'Grupos creados y páginas ubicadas.';
END
ELSE
    PRINT N'Los grupos ya existían: no se tocaron.';
GO

/* 4. La página "Menús" para el administrador. */
BEGIN TRANSACTION;

DECLARE @adminGroup INT = (SELECT id_menu_group FROM dbo.menu_group WHERE name = N'Administración');

IF NOT EXISTS (SELECT 1 FROM dbo.menu WHERE path IN (N'menus-admin', N'/menus-admin'))
BEGIN
    INSERT INTO dbo.menu (name, menu_group, path, icon, id_parent, sort_order, id_menu_group, is_visible)
    SELECT N'Menús',
           CASE WHEN @adminGroup IS NULL THEN NULL ELSE N'Administración' END,
           N'menus-admin',
           N'fa-solid fa-bars-staggered',
           NULL,
           ISNULL(MAX(sort_order), 0) + 10,
           @adminGroup,
           1
    FROM dbo.menu
    WHERE id_parent IS NULL
      AND (id_menu_group = @adminGroup OR (@adminGroup IS NULL AND id_menu_group IS NULL));
END;

DECLARE @superRole INT = (SELECT id FROM dbo.roles WHERE name = N'SuperUsuario');
DECLARE @menusPage INT = (SELECT id_menu FROM dbo.menu WHERE path IN (N'menus-admin', N'/menus-admin'));

IF @superRole IS NOT NULL AND @menusPage IS NOT NULL
   AND NOT EXISTS (SELECT 1 FROM dbo.permissions
                   WHERE id_role = @superRole AND id_menu = @menusPage AND is_active = 1)
BEGIN
    INSERT INTO dbo.permissions (id_menu, id_role, is_active, updated_by, updated_date)
    VALUES (@menusPage, @superRole, 1, NULL, SYSDATETIME());
END;

COMMIT TRANSACTION;
GO

/* Verificación: así queda el menú lateral (páginas). Las que quedaron sin grupo
   salen primero: se ubican después desde la pantalla "Menús". */
SELECT ISNULL(g.name, N'(sin grupo: acceso directo)') AS grupo,
       m.sort_order AS orden,
       m.name       AS menu,
       m.path,
       m.is_visible AS visible
FROM dbo.menu m
LEFT JOIN dbo.menu_group g ON g.id_menu_group = m.id_menu_group
WHERE m.id_parent IS NULL
ORDER BY CASE WHEN g.id_menu_group IS NULL THEN 0 ELSE 1 END, g.sort_order, m.sort_order;

SELECT r.name AS rol, m.path, p.is_active
FROM dbo.permissions p
JOIN dbo.roles r ON r.id = p.id_role
JOIN dbo.menu  m ON m.id_menu = p.id_menu
WHERE m.path IN (N'menus-admin', N'/menus-admin');
GO
```

Ejecútelo en la base y revise el primer resultado: debe ver los mismos grupos y páginas que hoy muestra el sidebar, y la página **Menús** al final de *Administración*. El segundo resultado debe mostrar a `SuperUsuario` con `menus-admin`.

> Las páginas que no tenían grupo conocido quedan como **accesos directos** (como hoy). "Auditoría: módulos visibles" queda oculta (`is_visible = 0`), igual que hoy.

---

## Parte 2. API

| Archivo | Acción |
|---|---|
| `DOCCB.Domain/Entities/MenuGroup.cs` | Nuevo |
| `DOCCB.Domain/Entities/Menu.cs` | Reemplazar |
| `DOCCB.Infraestructure/Configurations/MenuGroupConfiguration.cs` | Nuevo |
| `DOCCB.Infraestructure/Configurations/MenuConfiguration.cs` | Reemplazar |
| `DOCCB.Infraestructure/Persistence/Models/DOCCbDbContext.cs` | Agregar 1 línea |
| `DOCCB.Infraestructure/Auditing/AuditCatalog.cs` | Cambiar 2 líneas |
| `DOCCB.Application/Features/MenuAdmin/Application/` (4 archivos) | Nuevo |
| `DOCCB.Application/Features/RolesAndPermissions/Application/DTOs/PermissionResponseDto.cs` | Reemplazar |
| `DOCCB.Application/Features/RolesAndPermissions/Application/Services/PermissionService.cs` | Cambiar un bloque |
| `DOCCB.Application/ApplicationServiceRegistration.cs` | Agregar 3 líneas |
| `WebApp/Controllers/MenusController.cs` | Nuevo |
| `DOCCB.Infraestructure.Tests/Features/MenuAdmin/MenuAdminServiceTests.cs` | Nuevo (opcional) |

No hay migración de EF: las columnas las crea el script de la parte 1.

### 2.1 `DOCCB.Domain/Entities/MenuGroup.cs` (nuevo)

```csharp
namespace DOCCB.Domain.Entities
{
    /// <summary>Grupo del menú lateral (Solicitudes, Administración...). Se administra desde la pantalla "Menús".</summary>
    public class MenuGroup
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
        public string Icon { get; set; } = string.Empty;
        public int SortOrder { get; set; }

        public ICollection<Menu> Menus { get; set; } = [];
    }
}
```

### 2.2 `DOCCB.Domain/Entities/Menu.cs` (reemplazar)

```csharp
namespace DOCCB.Domain.Entities
{
    public class Menu
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;

        /// <summary>Nombre del grupo (columna antigua menu_group). Se mantiene igual al nombre de <see cref="MenuGroup"/>.</summary>
        public string? Group { get; set; }

        /// <summary>Llave del permiso (RequirePermission, permissionGuard). No se cambia después de creado.</summary>
        public string Path { get; set; } = string.Empty;
        public string Icon { get; set; } = string.Empty;

        public ICollection<Permissions> Permissions { get; set; } = [];

        /// <summary>null = página (sidebar). Con valor = función dentro de esa página (por ejemplo, una pestaña).</summary>
        public int? ParentId { get; set; }
        public int SortOrder { get; set; }

        /// <summary>Grupo del menú lateral. null = acceso directo, sin grupo.</summary>
        public int? MenuGroupId { get; set; }

        /// <summary>false = no aparece en el menú lateral, pero el permiso sigue funcionando.</summary>
        public bool IsVisible { get; set; } = true;

        public Menu? Parent { get; set; }
        public ICollection<Menu> Children { get; set; } = [];
        public MenuGroup? MenuGroup { get; set; }
    }
}
```

### 2.3 `DOCCB.Infraestructure/Configurations/MenuGroupConfiguration.cs` (nuevo)

```csharp
using DOCCB.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace DOCCB.Infraestructure.Configurations
{
    public class MenuGroupConfiguration : IEntityTypeConfiguration<MenuGroup>
    {
        public void Configure(EntityTypeBuilder<MenuGroup> builder)
        {
            builder.ToTable("menu_group");
            builder.HasKey(g => g.Id);
            builder.Property(g => g.Id).HasColumnName("id_menu_group").ValueGeneratedOnAdd();
            builder.Property(g => g.Name).HasColumnName("name").IsRequired().HasMaxLength(100);
            builder.Property(g => g.Icon).HasColumnName("icon").IsRequired().HasMaxLength(100);
            builder.Property(g => g.SortOrder).HasColumnName("sort_order");

            builder.HasIndex(g => g.Name)
                .IsUnique()
                .HasDatabaseName("ux_menu_group_name");
        }
    }
}
```

### 2.4 `DOCCB.Infraestructure/Configurations/MenuConfiguration.cs` (reemplazar)

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using DOCCB.Domain.Entities;

namespace DOCCB.Infraestructure.Configurations
{
    public class MenuConfiguration : IEntityTypeConfiguration<Menu>
    {
        public void Configure(EntityTypeBuilder<Menu> builder)
        {
            builder.ToTable("menu");
            builder.HasKey(m => m.Id);
            builder.Property(m => m.Id).HasColumnName("id_menu").ValueGeneratedOnAdd();
            builder.Property(m => m.Name).HasColumnName("name").IsRequired().HasMaxLength(100);
            builder.Property(m => m.Path).HasColumnName("path").IsRequired().HasMaxLength(50);
            builder.Property(m => m.Icon).HasColumnName("icon").IsRequired().HasMaxLength(100);
            builder.Property(m => m.Group).HasColumnName("menu_group").HasMaxLength(100);
            builder.Property(m => m.ParentId).HasColumnName("id_parent");
            builder.Property(m => m.SortOrder).HasColumnName("sort_order");
            builder.Property(m => m.MenuGroupId).HasColumnName("id_menu_group");
            builder.Property(m => m.IsVisible).HasColumnName("is_visible").HasDefaultValue(true);

            builder.HasOne(m => m.Parent)
                .WithMany(m => m.Children)
                .HasForeignKey(m => m.ParentId)
                .HasConstraintName("fk_menu_parent")
                .OnDelete(DeleteBehavior.Restrict);

            builder.HasOne(m => m.MenuGroup)
                .WithMany(g => g.Menus)
                .HasForeignKey(m => m.MenuGroupId)
                .HasConstraintName("fk_menu_menu_group")
                .OnDelete(DeleteBehavior.Restrict);

            builder.HasIndex(m => m.Path)
                .IsUnique()
                .HasDatabaseName("ux_menu_path");
        }
    }
}
```

### 2.5 `DOCCbDbContext.cs`

Debajo de `public DbSet<AuditLog> AuditLogs { get; set; }` agregue:

```csharp
        public DbSet<MenuGroup> MenuGroups { get; set; }
```

### 2.6 `DOCCB.Infraestructure/Auditing/AuditCatalog.cs`

Para que la auditoría muestre bien los cambios de grupos.

**1.** Reemplace `[nameof(Menu)] = "Menú",` por:

```csharp
            [nameof(Menu)] = "Menú",
            [nameof(MenuGroup)] = "Grupo de menú",
```

**2.** Reemplace la línea `nameof(Role) or nameof(UserRole) or nameof(Permissions) or nameof(Menu) => "Roles y permisos",` por:

```csharp
                nameof(Role) or nameof(UserRole) or nameof(Permissions) or nameof(Menu) or nameof(MenuGroup) => "Roles y permisos",
```

### 2.7 `DOCCB.Application/Features/MenuAdmin/Application/Constants/MenuAdminConstants.cs` (nuevo)

```csharp
namespace DOCCB.Application.Features.MenuAdmin.Application.Constants
{
    public static class MenuAdminConstants
    {
        /// <summary>Path de la página "Menús" en dbo.menu. Solo la tiene el rol administrador.</summary>
        public const string PagePath = "menus-admin";

        public const int MaxNameLength = 100;
        public const int MaxPathLength = 50;
        public const int MaxIconLength = 100;

        /// <summary>Distancia entre posiciones: deja espacio para scripts que inserten en medio.</summary>
        public const int OrderStep = 10;

        public const string NameRequired = "Escribe el nombre.";
        public const string NameTooLong = "El nombre admite máximo 100 caracteres.";
        public const string IconInvalid = "Elige un ícono válido (por ejemplo, fa-solid fa-star).";
        public const string PathInvalid = "La ruta solo admite minúsculas, números y guiones (máximo 50 caracteres). Ejemplo: mis-reportes.";
        public const string PathTaken = "Ya existe un menú con la ruta '{0}'.";
        public const string PageWithSlash = "Una página no lleva '/'. Para una pestaña, crea una función dentro de su página.";
        public const string ParentInvalid = "La página elegida no existe o es una función.";
        public const string FunctionPath = "La ruta de una función debe empezar por '{0}/'.";
        public const string GroupNotFound = "El grupo elegido no existe.";
        public const string MenuNotFound = "El menú no existe. Recarga la página.";
        public const string GroupNameTaken = "Ya existe un grupo llamado '{0}'.";
        public const string GroupNotFoundReload = "El grupo no existe. Recarga la página.";
        public const string GroupHasMenus = "El grupo tiene menús. Muévelos a otro grupo antes de eliminarlo.";
        public const string HasFunctions = "Elimina primero las funciones de esta página.";
        public const string HasRoles = "{0} rol(es) tienen acceso a este menú. Quítaselo en Roles y permisos antes de eliminarlo.";
        public const string CannotDeleteSelf = "La página de Menús no se puede eliminar.";
        public const string LayoutOutdated = "Otra persona cambió los menús. Recarga la página e intenta de nuevo.";

        public const string MenuCreated = "Menú '{0}' creado. Dale acceso en Roles y permisos.";
        public const string MenuUpdated = "Menú '{0}' actualizado.";
        public const string MenuDeleted = "Menú '{0}' eliminado.";
        public const string GroupCreated = "Grupo '{0}' creado.";
        public const string GroupUpdated = "Grupo '{0}' actualizado.";
        public const string GroupDeleted = "Grupo '{0}' eliminado.";
        public const string LayoutSaved = "Orden guardado.";
        public const string UnexpectedError = "No se pudo completar la operación. Intenta de nuevo.";
    }
}
```

### 2.8 `DOCCB.Application/Features/MenuAdmin/Application/DTOs/MenuAdminDtos.cs` (nuevo)

```csharp
namespace DOCCB.Application.Features.MenuAdmin.Application.DTOs
{
    /// <summary>Todo lo que muestra la pantalla "Menús".</summary>
    public class MenuAdminContentDto
    {
        public List<MenuGroupItemDto> Groups { get; set; } = [];
        public List<MenuItemDto> Menus { get; set; } = [];
    }

    public class MenuGroupItemDto
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
        public string Icon { get; set; } = string.Empty;
        public int SortOrder { get; set; }
    }

    public class MenuItemDto
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
        public string Path { get; set; } = string.Empty;
        public string Icon { get; set; } = string.Empty;
        public int? GroupId { get; set; }
        public int? ParentId { get; set; }
        public int SortOrder { get; set; }
        public bool IsVisible { get; set; }
        /// <summary>Roles activos con acceso.</summary>
        public int RolesCount { get; set; }
    }

    /// <summary>Crear o editar un menú. Al editar, Path y ParentId no se cambian.</summary>
    public class SaveMenuItemDto
    {
        public string Name { get; set; } = string.Empty;
        public string Path { get; set; } = string.Empty;
        public string Icon { get; set; } = string.Empty;
        public int? GroupId { get; set; }
        public int? ParentId { get; set; }
        public bool IsVisible { get; set; } = true;
    }

    public class SaveMenuGroupDto
    {
        public string Name { get; set; } = string.Empty;
        public string Icon { get; set; } = string.Empty;
    }

    /// <summary>El orden completo del menú lateral, tal como quedó en pantalla.</summary>
    public class MenuLayoutDto
    {
        /// <summary>Todos los grupos, en orden.</summary>
        public List<int> GroupIds { get; set; } = [];

        /// <summary>Las páginas de cada grupo, en orden. GroupId null = accesos directos.</summary>
        public List<MenuLayoutSectionDto> Sections { get; set; } = [];

        /// <summary>Las funciones de cada página que tiene funciones, en orden.</summary>
        public List<MenuLayoutFunctionsDto> Functions { get; set; } = [];
    }

    public class MenuLayoutSectionDto
    {
        public int? GroupId { get; set; }
        public List<int> MenuIds { get; set; } = [];
    }

    public class MenuLayoutFunctionsDto
    {
        public int ParentId { get; set; }
        public List<int> MenuIds { get; set; } = [];
    }
}
```

### 2.9 `DOCCB.Application/Features/MenuAdmin/Application/Interfaces/IMenuAdminService.cs` (nuevo)

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.MenuAdmin.Application.DTOs;

namespace DOCCB.Application.Features.MenuAdmin.Application.Interfaces
{
    public interface IMenuAdminService
    {
        Task<ResponseDto<MenuAdminContentDto>> GetContentAsync();
        Task<ResponseDto<string>> CreateMenuAsync(SaveMenuItemDto dto);
        Task<ResponseDto<string>> UpdateMenuAsync(int menuId, SaveMenuItemDto dto);
        Task<ResponseDto<string>> DeleteMenuAsync(int menuId);
        Task<ResponseDto<string>> SaveLayoutAsync(MenuLayoutDto dto);
        Task<ResponseDto<string>> CreateGroupAsync(SaveMenuGroupDto dto);
        Task<ResponseDto<string>> UpdateGroupAsync(int groupId, SaveMenuGroupDto dto);
        Task<ResponseDto<string>> DeleteGroupAsync(int groupId);
    }
}
```

### 2.10 `DOCCB.Application/Features/MenuAdmin/Application/Services/MenuAdminService.cs` (nuevo)

Reglas: la ruta es la llave del permiso y no se cambia; una función va dentro de una página y su ruta empieza por `<ruta-de-la-página>/`; no se elimina lo que tenga funciones o roles activos; el orden se guarda completo y, si otra persona cambió algo, se rechaza.

```csharp
using System.Text.RegularExpressions;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.MenuAdmin.Application.Constants;
using DOCCB.Application.Features.MenuAdmin.Application.DTOs;
using DOCCB.Application.Features.MenuAdmin.Application.Interfaces;
using DOCCB.Domain.Entities;

namespace DOCCB.Application.Features.MenuAdmin.Application.Services
{
    /// <summary>Crea, edita, ordena y elimina los menús y grupos del menú lateral (dbo.menu y dbo.menu_group).</summary>
    public class MenuAdminService(ITransactionExecutorHelper transactionHelper) : IMenuAdminService
    {
        /// <summary>"mis-reportes" (página) o "mis-reportes/resumen" (función).</summary>
        private static readonly Regex PathPattern = new("^[a-z0-9]+(-[a-z0-9]+)*(/[a-z0-9]+(-[a-z0-9]+)*)?$", RegexOptions.Compiled);

        /// <summary>Clase de Font Awesome ("fa-solid fa-star") o un ícono SVG de los que ya existen ("coins-solid-full.svg").</summary>
        private static readonly Regex IconPattern = new(@"^(fa-(solid|regular|brands) fa-[a-z0-9-]+|[a-z0-9-]+\.svg)$", RegexOptions.Compiled);

        private readonly ITransactionExecutorHelper _transactionHelper = transactionHelper;

        public async Task<ResponseDto<MenuAdminContentDto>> GetContentAsync()
        {
            return await _transactionHelper.ExecuteQueryAsync<ResponseDto<MenuAdminContentDto>>(async unitOfWork =>
            {
                var groups = await unitOfWork.Repository<MenuGroup>().GetListAsync<MenuGroupItemDto>(
                    selector: q => q
                        .OrderBy(g => g.SortOrder).ThenBy(g => g.Name)
                        .Select(g => new MenuGroupItemDto
                        {
                            Id = g.Id,
                            Name = g.Name,
                            Icon = g.Icon,
                            SortOrder = g.SortOrder
                        }));

                var menus = await unitOfWork.Repository<Menu>().GetListAsync<MenuItemDto>(
                    selector: q => q
                        .OrderBy(m => m.SortOrder).ThenBy(m => m.Name)
                        .Select(m => new MenuItemDto
                        {
                            Id = m.Id,
                            Name = m.Name,
                            Path = m.Path,
                            Icon = m.Icon,
                            GroupId = m.MenuGroupId,
                            ParentId = m.ParentId,
                            SortOrder = m.SortOrder,
                            IsVisible = m.IsVisible,
                            RolesCount = m.Permissions.Count(p => p.IsActive && p.Role.IsActive)
                        }));

                return ResponseDtoHelper.CreateSuccessResponseDto(new MenuAdminContentDto
                {
                    Groups = [.. groups],
                    Menus = [.. menus]
                });
            }) ?? Error<MenuAdminContentDto>(MenuAdminConstants.UnexpectedError);
        }

        public async Task<ResponseDto<string>> CreateMenuAsync(SaveMenuItemDto dto)
        {
            var name = dto.Name?.Trim() ?? string.Empty;
            var icon = dto.Icon?.Trim() ?? string.Empty;
            var path = NormalizePath(dto.Path);

            var fieldError = ValidateNameAndIcon(name, icon);
            if (fieldError is not null)
            {
                return Error<string>(fieldError);
            }

            if (path.Length > MenuAdminConstants.MaxPathLength || !PathPattern.IsMatch(path))
            {
                return Error<string>(MenuAdminConstants.PathInvalid);
            }

            return await _transactionHelper.ExecuteWithTransactionAsync<ResponseDto<string>>(async unitOfWork =>
            {
                var menus = unitOfWork.Repository<Menu>();

                // Pocas filas: se comparan normalizadas porque hay path guardados con "/" inicial.
                var existingPaths = await menus.GetListAsync<string>(selector: q => q.Select(m => m.Path));
                if (existingPaths.Any(existing => NormalizePath(existing) == path))
                {
                    return Error<string>(string.Format(MenuAdminConstants.PathTaken, path));
                }

                int? groupId;
                string? groupName;
                IReadOnlyList<int> siblingOrders;

                if (dto.ParentId is int parentId)
                {
                    // Función: va dentro de una página y hereda su grupo.
                    var parent = await menus.GetAsync(m => m.Id == parentId, includeList: [m => m.MenuGroup!]);
                    if (parent is null || parent.ParentId is not null)
                    {
                        return Error<string>(MenuAdminConstants.ParentInvalid);
                    }

                    var parentPath = NormalizePath(parent.Path);
                    if (!path.StartsWith(parentPath + "/", StringComparison.Ordinal))
                    {
                        return Error<string>(string.Format(MenuAdminConstants.FunctionPath, parentPath));
                    }

                    groupId = parent.MenuGroupId;
                    groupName = parent.MenuGroup?.Name ?? parent.Group;
                    siblingOrders = await menus.GetListAsync<int>(
                        m => m.ParentId == parentId,
                        selector: q => q.Select(m => m.SortOrder));
                }
                else
                {
                    if (path.Contains('/'))
                    {
                        return Error<string>(MenuAdminConstants.PageWithSlash);
                    }

                    var group = await FindGroupAsync(unitOfWork, dto.GroupId);
                    if (dto.GroupId is not null && group is null)
                    {
                        return Error<string>(MenuAdminConstants.GroupNotFound);
                    }

                    groupId = group?.Id;
                    groupName = group?.Name;
                    siblingOrders = await menus.GetListAsync<int>(
                        m => m.ParentId == null && m.MenuGroupId == groupId,
                        selector: q => q.Select(m => m.SortOrder));
                }

                // Queda de último en su grupo (o en su página).
                await menus.AddAsync(new Menu
                {
                    Name = name,
                    Path = path,
                    Icon = icon,
                    ParentId = dto.ParentId,
                    MenuGroupId = groupId,
                    Group = groupName,
                    SortOrder = NextOrder(siblingOrders),
                    IsVisible = dto.IsVisible
                });

                return ResponseDtoHelper.CreateSuccessResponseDto(string.Format(MenuAdminConstants.MenuCreated, name));
            }) ?? Error<string>(MenuAdminConstants.UnexpectedError);
        }

        public async Task<ResponseDto<string>> UpdateMenuAsync(int menuId, SaveMenuItemDto dto)
        {
            var name = dto.Name?.Trim() ?? string.Empty;
            var icon = dto.Icon?.Trim() ?? string.Empty;

            var fieldError = ValidateNameAndIcon(name, icon);
            if (fieldError is not null)
            {
                return Error<string>(fieldError);
            }

            return await _transactionHelper.ExecuteWithTransactionAsync<ResponseDto<string>>(async unitOfWork =>
            {
                var menus = unitOfWork.Repository<Menu>();
                var menu = await menus.GetAsync(m => m.Id == menuId, disableTracking: false);
                if (menu is null)
                {
                    return Error<string>(MenuAdminConstants.MenuNotFound);
                }

                // El path es la llave del permiso y la función no cambia de página: no se tocan.
                var movesGroup = menu.ParentId is null && menu.MenuGroupId != dto.GroupId;
                MenuGroup? newGroup = null;
                IReadOnlyList<int> siblingOrders = [];

                if (movesGroup)
                {
                    newGroup = await FindGroupAsync(unitOfWork, dto.GroupId);
                    if (dto.GroupId is not null && newGroup is null)
                    {
                        return Error<string>(MenuAdminConstants.GroupNotFound);
                    }

                    var targetGroupId = newGroup?.Id;
                    siblingOrders = await menus.GetListAsync<int>(
                        m => m.ParentId == null && m.MenuGroupId == targetGroupId,
                        selector: q => q.Select(m => m.SortOrder));
                }

                // Todo validado: se modifica.
                menu.Name = name;
                menu.Icon = icon;
                menu.IsVisible = dto.IsVisible;

                if (movesGroup)
                {
                    menu.MenuGroupId = newGroup?.Id;
                    menu.Group = newGroup?.Name;
                    menu.SortOrder = NextOrder(siblingOrders);

                    // Sus funciones lo acompañan.
                    var children = await menus.GetListAsync(
                        expr: m => m.ParentId == menuId, orderBy: null, includeList: null, disableTracking: false);
                    foreach (var child in children)
                    {
                        child.MenuGroupId = menu.MenuGroupId;
                        child.Group = menu.Group;
                    }
                }

                return ResponseDtoHelper.CreateSuccessResponseDto(string.Format(MenuAdminConstants.MenuUpdated, name));
            }) ?? Error<string>(MenuAdminConstants.UnexpectedError);
        }

        public async Task<ResponseDto<string>> DeleteMenuAsync(int menuId)
        {
            return await _transactionHelper.ExecuteWithTransactionAsync<ResponseDto<string>>(async unitOfWork =>
            {
                var menus = unitOfWork.Repository<Menu>();
                var menu = await menus.GetAsync(m => m.Id == menuId, disableTracking: false);
                if (menu is null)
                {
                    return Error<string>(MenuAdminConstants.MenuNotFound);
                }

                if (NormalizePath(menu.Path) == MenuAdminConstants.PagePath)
                {
                    return Error<string>(MenuAdminConstants.CannotDeleteSelf);
                }

                if (await menus.AnyAsync(m => m.ParentId == menuId))
                {
                    return Error<string>(MenuAdminConstants.HasFunctions);
                }

                // Mientras un rol activo lo tenga, se quita primero en Roles y permisos.
                var permissions = unitOfWork.Repository<Permissions>();
                var rolesWithAccess = await permissions.GetListAsync<int>(
                    p => p.IdMenu == menuId && p.IsActive && p.Role.IsActive,
                    selector: q => q.Select(p => p.IdRole).Distinct());
                if (rolesWithAccess.Count > 0)
                {
                    return Error<string>(string.Format(MenuAdminConstants.HasRoles, rolesWithAccess.Count));
                }

                // Permisos inactivos o de roles inactivos: se borran para poder borrar el menú.
                var oldPermissions = await permissions.GetListAsync(
                    expr: p => p.IdMenu == menuId, orderBy: null, includeList: null, disableTracking: false);
                if (oldPermissions.Count > 0)
                {
                    await permissions.DeleteRangeAsync(oldPermissions);
                }

                menus.Delete(menu);

                return ResponseDtoHelper.CreateSuccessResponseDto(string.Format(MenuAdminConstants.MenuDeleted, menu.Name));
            }) ?? Error<string>(MenuAdminConstants.UnexpectedError);
        }

        public async Task<ResponseDto<string>> SaveLayoutAsync(MenuLayoutDto dto)
        {
            var groupIds = dto.GroupIds ?? [];
            var sections = dto.Sections ?? [];
            var functions = dto.Functions ?? [];

            return await _transactionHelper.ExecuteWithTransactionAsync<ResponseDto<string>>(async unitOfWork =>
            {
                var groups = await unitOfWork.Repository<MenuGroup>().GetListAsync(
                    expr: null, orderBy: null, includeList: null, disableTracking: false);
                var menus = await unitOfWork.Repository<Menu>().GetListAsync(
                    expr: null, orderBy: null, includeList: null, disableTracking: false);

                var groupsById = groups.ToDictionary(g => g.Id);
                var pagesById = menus.Where(m => m.ParentId is null).ToDictionary(m => m.Id);
                var childrenByPage = menus.Where(m => m.ParentId is not null).ToLookup(m => m.ParentId!.Value);

                // La pantalla manda TODO el orden. Si no coincide con la base, alguien más la cambió.
                var isComplete =
                    SameItems(groupIds, groupsById.Keys)
                    && sections.Select(s => s.GroupId).Distinct().Count() == sections.Count
                    && sections.All(s => s.GroupId is null || groupsById.ContainsKey(s.GroupId.Value))
                    && SameItems(sections.SelectMany(s => s.MenuIds ?? []).ToList(), pagesById.Keys)
                    && functions.Select(f => f.ParentId).Distinct().Count() == functions.Count
                    && functions.All(f => pagesById.ContainsKey(f.ParentId)
                                          && SameItems(f.MenuIds ?? [], childrenByPage[f.ParentId].Select(c => c.Id)));

                if (!isComplete)
                {
                    return Error<string>(MenuAdminConstants.LayoutOutdated);
                }

                for (var i = 0; i < groupIds.Count; i++)
                {
                    groupsById[groupIds[i]].SortOrder = Position(i);
                }

                foreach (var section in sections)
                {
                    var group = section.GroupId is int id ? groupsById[id] : null;
                    var menuIds = section.MenuIds ?? [];

                    for (var i = 0; i < menuIds.Count; i++)
                    {
                        var page = pagesById[menuIds[i]];
                        page.SortOrder = Position(i);

                        if (page.MenuGroupId != group?.Id)
                        {
                            page.MenuGroupId = group?.Id;
                            page.Group = group?.Name;

                            foreach (var child in childrenByPage[page.Id])
                            {
                                child.MenuGroupId = page.MenuGroupId;
                                child.Group = page.Group;
                            }
                        }
                    }
                }

                var childrenById = menus.Where(m => m.ParentId is not null).ToDictionary(m => m.Id);
                foreach (var function in functions)
                {
                    var menuIds = function.MenuIds ?? [];
                    for (var i = 0; i < menuIds.Count; i++)
                    {
                        childrenById[menuIds[i]].SortOrder = Position(i);
                    }
                }

                return ResponseDtoHelper.CreateSuccessResponseDto(MenuAdminConstants.LayoutSaved);
            }) ?? Error<string>(MenuAdminConstants.UnexpectedError);
        }

        public async Task<ResponseDto<string>> CreateGroupAsync(SaveMenuGroupDto dto)
        {
            var name = dto.Name?.Trim() ?? string.Empty;
            var icon = dto.Icon?.Trim() ?? string.Empty;

            var fieldError = ValidateNameAndIcon(name, icon);
            if (fieldError is not null)
            {
                return Error<string>(fieldError);
            }

            return await _transactionHelper.ExecuteWithTransactionAsync<ResponseDto<string>>(async unitOfWork =>
            {
                var groups = unitOfWork.Repository<MenuGroup>();
                var existing = await groups.GetListAsync<MenuGroupItemDto>(
                    selector: q => q.Select(g => new MenuGroupItemDto { Id = g.Id, Name = g.Name, SortOrder = g.SortOrder }));

                if (existing.Any(g => SameName(g.Name, name)))
                {
                    return Error<string>(string.Format(MenuAdminConstants.GroupNameTaken, name));
                }

                await groups.AddAsync(new MenuGroup
                {
                    Name = name,
                    Icon = icon,
                    SortOrder = NextOrder([.. existing.Select(g => g.SortOrder)])
                });

                return ResponseDtoHelper.CreateSuccessResponseDto(string.Format(MenuAdminConstants.GroupCreated, name));
            }) ?? Error<string>(MenuAdminConstants.UnexpectedError);
        }

        public async Task<ResponseDto<string>> UpdateGroupAsync(int groupId, SaveMenuGroupDto dto)
        {
            var name = dto.Name?.Trim() ?? string.Empty;
            var icon = dto.Icon?.Trim() ?? string.Empty;

            var fieldError = ValidateNameAndIcon(name, icon);
            if (fieldError is not null)
            {
                return Error<string>(fieldError);
            }

            return await _transactionHelper.ExecuteWithTransactionAsync<ResponseDto<string>>(async unitOfWork =>
            {
                var groups = unitOfWork.Repository<MenuGroup>();
                var group = await groups.GetAsync(g => g.Id == groupId, disableTracking: false);
                if (group is null)
                {
                    return Error<string>(MenuAdminConstants.GroupNotFoundReload);
                }

                var otherNames = await groups.GetListAsync<string>(
                    g => g.Id != groupId,
                    selector: q => q.Select(g => g.Name));
                if (otherNames.Any(other => SameName(other, name)))
                {
                    return Error<string>(string.Format(MenuAdminConstants.GroupNameTaken, name));
                }

                if (group.Name != name)
                {
                    // La columna antigua menu_group guarda el nombre: se mantiene igual.
                    var menus = await unitOfWork.Repository<Menu>().GetListAsync(
                        expr: m => m.MenuGroupId == groupId, orderBy: null, includeList: null, disableTracking: false);
                    foreach (var menu in menus)
                    {
                        menu.Group = name;
                    }
                }

                group.Name = name;
                group.Icon = icon;

                return ResponseDtoHelper.CreateSuccessResponseDto(string.Format(MenuAdminConstants.GroupUpdated, name));
            }) ?? Error<string>(MenuAdminConstants.UnexpectedError);
        }

        public async Task<ResponseDto<string>> DeleteGroupAsync(int groupId)
        {
            return await _transactionHelper.ExecuteWithTransactionAsync<ResponseDto<string>>(async unitOfWork =>
            {
                var groups = unitOfWork.Repository<MenuGroup>();
                var group = await groups.GetAsync(g => g.Id == groupId, disableTracking: false);
                if (group is null)
                {
                    return Error<string>(MenuAdminConstants.GroupNotFoundReload);
                }

                if (await unitOfWork.Repository<Menu>().AnyAsync(m => m.MenuGroupId == groupId))
                {
                    return Error<string>(MenuAdminConstants.GroupHasMenus);
                }

                groups.Delete(group);

                return ResponseDtoHelper.CreateSuccessResponseDto(string.Format(MenuAdminConstants.GroupDeleted, group.Name));
            }) ?? Error<string>(MenuAdminConstants.UnexpectedError);
        }

        private static async Task<MenuGroup?> FindGroupAsync(IUnitOfWork unitOfWork, int? groupId) =>
            groupId is int id ? await unitOfWork.Repository<MenuGroup>().GetAsync(g => g.Id == id) : null;

        private static string? ValidateNameAndIcon(string name, string icon)
        {
            if (string.IsNullOrEmpty(name))
            {
                return MenuAdminConstants.NameRequired;
            }

            if (name.Length > MenuAdminConstants.MaxNameLength)
            {
                return MenuAdminConstants.NameTooLong;
            }

            if (icon.Length > MenuAdminConstants.MaxIconLength || !IconPattern.IsMatch(icon))
            {
                return MenuAdminConstants.IconInvalid;
            }

            return null;
        }

        /// <summary>Igual que el frontend: sin "/" inicial y en minúsculas.</summary>
        private static string NormalizePath(string? path) =>
            (path ?? string.Empty).Trim().TrimStart('/').ToLowerInvariant();

        private static bool SameName(string left, string right) =>
            string.Equals(left.Trim(), right.Trim(), StringComparison.OrdinalIgnoreCase);

        /// <summary>Cada id una sola vez y exactamente los esperados.</summary>
        private static bool SameItems(IReadOnlyCollection<int> sent, IEnumerable<int> expected)
        {
            var expectedSet = expected.ToHashSet();
            return sent.Count == expectedSet.Count && sent.Distinct().Count() == sent.Count && sent.All(expectedSet.Contains);
        }

        private static int Position(int index) => (index + 1) * MenuAdminConstants.OrderStep;

        private static int NextOrder(IReadOnlyCollection<int> siblingOrders) =>
            (siblingOrders.Count == 0 ? 0 : siblingOrders.Max()) + MenuAdminConstants.OrderStep;

        private static ResponseDto<T> Error<T>(string message) =>
            ResponseDtoHelper.CreateErrorResponseDto<T>(message);
    }
}
```

### 2.11 `DOCCB.Application/Features/RolesAndPermissions/Application/DTOs/PermissionResponseDto.cs` (reemplazar)

```csharp
namespace DOCCB.Application.Features.RolesAndPermissions.Application.DTOs
{
    /// <summary>Un menú que el usuario puede ver. El sidebar se arma con esta lista.</summary>
    public class PermissionResponseDto
    {
        public int PermissionId { get; set; }
        public string Path { get; set; } = string.Empty;
        public string Label { get; set; } = string.Empty;
        public string Icon { get; set; } = string.Empty;
        public string MenuGroup { get; set; } = string.Empty;
        /// <summary>null = página. Con valor = función de esa página.</summary>
        public int? ParentId { get; set; }
        public int SortOrder { get; set; }
        /// <summary>false = el permiso sirve, pero no se pinta en el sidebar.</summary>
        public bool IsVisible { get; set; } = true;
        /// <summary>Grupo del sidebar. null = acceso directo.</summary>
        public int? GroupId { get; set; }
        public string? GroupName { get; set; }
        public string? GroupIcon { get; set; }
        public int GroupSortOrder { get; set; }
    }
}
```

### 2.12 `PermissionService.cs` → método `GetPermissionsByRole`

Envía al sidebar el grupo, el orden y la visibilidad. Busque este bloque:

```csharp
                    var permissionsInBd = await unitOfWork.Repository<Permissions>()
                                                .GetListAsync(expr: p => p.IdRole == roleId && p.IsActive,
                                                              includeList: [
                                                                i => i.Menu
                                                              ]);

                    if (permissionsInBd == null || permissionsInBd.Count == 0)
                    {
                        return ResponseDtoHelper.CreateErrorResponseDto<List<PermissionResponseDto>>($"No se encontraron permisos para el rol proporcionado");
                    }

                    var result = permissionsInBd.Select(p => new PermissionResponseDto
                    {
                        PermissionId = p.Menu.Id,
                        Path = p.Menu.Path,
                        Label = p.Menu.Name,
                        Icon = p.Menu.Icon,
                        MenuGroup = p.Menu.Group ?? string.Empty
                    }).ToList();
```

Y reemplácelo por:

```csharp
                    var permissionsInBd = await unitOfWork.Repository<Permissions>()
                                                .GetListAsync(expr: p => p.IdRole == roleId && p.IsActive,
                                                              includeList: [
                                                                i => i.Menu,
                                                                i => i.Menu.MenuGroup!
                                                              ]);

                    if (permissionsInBd == null || permissionsInBd.Count == 0)
                    {
                        return ResponseDtoHelper.CreateErrorResponseDto<List<PermissionResponseDto>>($"No se encontraron permisos para el rol proporcionado");
                    }

                    // El sidebar usa el grupo, el orden y la visibilidad que se definen en la pantalla "Menús".
                    var result = permissionsInBd
                        .OrderBy(p => p.Menu.SortOrder)
                        .ThenBy(p => p.Menu.Name)
                        .Select(p => new PermissionResponseDto
                        {
                            PermissionId = p.Menu.Id,
                            Path = p.Menu.Path,
                            Label = p.Menu.Name,
                            Icon = p.Menu.Icon,
                            MenuGroup = p.Menu.MenuGroup?.Name ?? p.Menu.Group ?? string.Empty,
                            ParentId = p.Menu.ParentId,
                            SortOrder = p.Menu.SortOrder,
                            IsVisible = p.Menu.IsVisible,
                            GroupId = p.Menu.MenuGroupId,
                            GroupName = p.Menu.MenuGroup?.Name,
                            GroupIcon = p.Menu.MenuGroup?.Icon,
                            GroupSortOrder = p.Menu.MenuGroup?.SortOrder ?? 0
                        }).ToList();
```

### 2.13 `DOCCB.Application/ApplicationServiceRegistration.cs`

**1.** Debajo de `using DOCCB.Application.Features.WellnessReaction.Application.Services;` agregue:

```csharp
using DOCCB.Application.Features.MenuAdmin.Application.Interfaces;
using DOCCB.Application.Features.MenuAdmin.Application.Services;
```

**2.** Debajo de `services.AddScoped<IPermissionService, PermissionService>();` agregue:

```csharp
            services.AddScoped<IMenuAdminService, MenuAdminService>();
```

### 2.14 `WebApp/Controllers/MenusController.cs` (nuevo)

`[RequirePermission("menus-admin")]` en la clase: solo entra quien tenga la página **Menús**.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using DOCCB.Application.Features.MenuAdmin.Application.Constants;
using DOCCB.Application.Features.MenuAdmin.Application.DTOs;
using DOCCB.Application.Features.MenuAdmin.Application.Interfaces;
using DOCCB.WebApp.Authorization;
using DOCCB.WebApp.Common;
using DOCCB.WebApp.Common.Helper;

namespace DOCCB.WebApp.Controllers
{
    /// <summary>Pantalla "Menús": solo para roles con la página menus-admin (el administrador).</summary>
    [ApiController]
    [Route("api/[controller]")]
    [Authorize]
    [RequirePermission(MenuAdminConstants.PagePath)]
    public class MenusController(IMenuAdminService menuAdminService) : ControllerBase
    {
        private readonly IMenuAdminService _menuAdminService = menuAdminService;

        /// <summary>Grupos y menús para la pantalla "Menús".</summary>
        [HttpGet]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetContent()
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.GetContentAsync();
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al cargar los menús", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al cargar los menús" });
            }
        }

        /// <summary>Crea una página o una función.</summary>
        [HttpPost]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> CreateMenu([FromBody] SaveMenuItemDto dto)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.CreateMenuAsync(dto);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al crear el menú", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al crear el menú" });
            }
        }

        /// <summary>Edita nombre, ícono, grupo y visibilidad. La ruta no cambia.</summary>
        [HttpPut("{menuId:int}")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> UpdateMenu([FromRoute] int menuId, [FromBody] SaveMenuItemDto dto)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.UpdateMenuAsync(menuId, dto);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al actualizar el menú", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al actualizar el menú" });
            }
        }

        /// <summary>Elimina un menú sin funciones y sin roles con acceso.</summary>
        [HttpDelete("{menuId:int}")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> DeleteMenu([FromRoute] int menuId)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.DeleteMenuAsync(menuId);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al eliminar el menú", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al eliminar el menú" });
            }
        }

        /// <summary>Guarda el orden completo: grupos, páginas de cada grupo y funciones de cada página.</summary>
        [HttpPut("layout")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> SaveLayout([FromBody] MenuLayoutDto dto)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.SaveLayoutAsync(dto);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al guardar el orden", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al guardar el orden" });
            }
        }

        /// <summary>Crea un grupo del menú lateral.</summary>
        [HttpPost("groups")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> CreateGroup([FromBody] SaveMenuGroupDto dto)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.CreateGroupAsync(dto);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al crear el grupo", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al crear el grupo" });
            }
        }

        /// <summary>Edita nombre e ícono de un grupo.</summary>
        [HttpPut("groups/{groupId:int}")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> UpdateGroup([FromRoute] int groupId, [FromBody] SaveMenuGroupDto dto)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.UpdateGroupAsync(groupId, dto);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al actualizar el grupo", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al actualizar el grupo" });
            }
        }

        /// <summary>Elimina un grupo vacío.</summary>
        [HttpDelete("groups/{groupId:int}")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> DeleteGroup([FromRoute] int groupId)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _menuAdminService.DeleteGroupAsync(groupId);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al eliminar el grupo", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al eliminar el grupo" });
            }
        }
    }
}
```

### 2.15 Pruebas (opcional) `DOCCB.Infraestructure.Tests/Features/MenuAdmin/MenuAdminServiceTests.cs`

Usan SQLite en memoria, como las demás pruebas del proyecto (14 casos).

```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using DOCCB.Application.Contracts.Persistence;
using DOCCB.Application.Features.Common.Application.Services;
using DOCCB.Application.Features.MenuAdmin.Application.Constants;
using DOCCB.Application.Features.MenuAdmin.Application.DTOs;
using DOCCB.Application.Features.MenuAdmin.Application.Services;
using DOCCB.Application.Features.RolesAndPermissions.Application.Services;
using DOCCB.Domain.Entities;
using DOCCB.Infraestructure.Persistence.Models;
using DOCCB.Infraestructure.Repositories;
using Xunit;

namespace DOCCB.Infraestructure.Tests.Features.MenuAdmin;

/// <summary>Pantalla "Menús" con el servicio real (transacción + UnitOfWork) sobre SQLite.</summary>
public sealed class MenuAdminServiceTests : IAsyncLifetime
{
    private SqliteConnection _sqlite = null!;
    private ServiceProvider _provider = null!;
    private MenuAdminService _service = null!;

    private int _requests, _requestsGroup, _adminGroup, _certificates, _roles, _menusPage, _pdPage, _approvals, _catalog, _superRole;

    public async Task InitializeAsync()
    {
        _sqlite = new SqliteConnection("DataSource=:memory:");
        await _sqlite.OpenAsync();

        var services = new ServiceCollection();
        services.AddLogging();
        services.AddScoped<DOCCbDbContext>(_ => CreateContext());
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddSingleton<IUnitOfWorkFactory, UnitOfWorkFactory>();
        _provider = services.BuildServiceProvider();
        _service = new MenuAdminService(new TransactionExecutorHelper(_provider.GetRequiredService<IUnitOfWorkFactory>()));

        await using var context = CreateContext();
        await context.Database.EnsureCreatedAsync();

        var requestsGroup = new MenuGroup { Name = "Solicitudes", Icon = "fa-solid fa-file-pen", SortOrder = 10 };
        var adminGroup = new MenuGroup { Name = "Administración", Icon = "fa-solid fa-sliders", SortOrder = 20 };
        context.AddRange(requestsGroup, adminGroup);
        await context.SaveChangesAsync();

        var requests = Page("Solicitudes", "requests", requestsGroup, 10);
        var certificates = Page("Certificados", "/certificates", requestsGroup, 20);
        var roles = Page("Roles y permisos", "roles-permissions", adminGroup, 10);
        var menusPage = Page("Menús", "menus-admin", adminGroup, 20);
        var pdPage = Page("Puntos Dorados - Admin", "puntos-dorados-admin", null, 10);
        context.AddRange(requests, certificates, roles, menusPage, pdPage);
        await context.SaveChangesAsync();

        var approvals = new Menu { Name = "Aprobaciones", Path = "puntos-dorados-admin/aprobaciones", Icon = "fa-solid fa-check", ParentId = pdPage.Id, SortOrder = 10 };
        var catalog = new Menu { Name = "Catálogo", Path = "puntos-dorados-admin/catalogo", Icon = "fa-solid fa-gift", ParentId = pdPage.Id, SortOrder = 20 };
        var superRole = new Role { Name = "SuperUsuario", Description = "Admin", IsActive = true };
        var oldRole = new Role { Name = "Viejo", Description = "Inactivo", IsActive = false };
        context.AddRange(approvals, catalog, superRole, oldRole);
        await context.SaveChangesAsync();

        context.AddRange(
            new Permissions { IdMenu = requests.Id, IdRole = superRole.Id, IsActive = true },
            new Permissions { IdMenu = roles.Id, IdRole = superRole.Id, IsActive = true },
            new Permissions { IdMenu = pdPage.Id, IdRole = superRole.Id, IsActive = true },
            new Permissions { IdMenu = catalog.Id, IdRole = superRole.Id, IsActive = true },
            new Permissions { IdMenu = certificates.Id, IdRole = superRole.Id, IsActive = false },
            new Permissions { IdMenu = certificates.Id, IdRole = oldRole.Id, IsActive = true });
        await context.SaveChangesAsync();

        (_requestsGroup, _adminGroup) = (requestsGroup.Id, adminGroup.Id);
        (_requests, _certificates, _roles, _menusPage, _pdPage) = (requests.Id, certificates.Id, roles.Id, menusPage.Id, pdPage.Id);
        (_approvals, _catalog, _superRole) = (approvals.Id, catalog.Id, superRole.Id);
    }

    public async Task DisposeAsync()
    {
        await _provider.DisposeAsync();
        await _sqlite.DisposeAsync();
    }

    [Fact]
    public async Task Content_ListsGroupsAndMenusInOrderWithActiveRoles()
    {
        var result = await _service.GetContentAsync();

        Assert.False(result.HasError);
        Assert.Equal(["Solicitudes", "Administración"], result.Response!.Groups.Select(g => g.Name));
        var menus = result.Response.Menus.ToDictionary(m => m.Id);
        Assert.Equal(1, menus[_requests].RolesCount);
        Assert.Equal(0, menus[_certificates].RolesCount); // permiso inactivo + rol inactivo
        Assert.Equal(_pdPage, menus[_catalog].ParentId);
    }

    [Fact]
    public async Task CreatePage_NormalizesPathAndGoesLastInItsGroup()
    {
        var result = await _service.CreateMenuAsync(new SaveMenuItemDto
        {
            Name = " Mis reportes ", Path = "/Mis-Reportes ", Icon = "fa-solid fa-chart-line", GroupId = _requestsGroup
        });

        Assert.False(result.HasError, string.Join(" ", result.Errors));
        await using var read = CreateContext();
        var menu = await read.Set<Menu>().SingleAsync(m => m.Path == "mis-reportes");
        Assert.Equal("Mis reportes", menu.Name);
        Assert.Equal(30, menu.SortOrder);
        Assert.Equal("Solicitudes", menu.Group);
        Assert.True(menu.IsVisible);
    }

    [Theory]
    [InlineData("requests", "fa-solid fa-star", MenuAdminConstants.PathTaken)]
    [InlineData("certificates", "fa-solid fa-star", MenuAdminConstants.PathTaken)] // guardado como "/certificates"
    [InlineData("otra/cosa", "fa-solid fa-star", MenuAdminConstants.PageWithSlash)]
    [InlineData("con espacio", "fa-solid fa-star", MenuAdminConstants.PathInvalid)]
    [InlineData("nueva", "<script>", MenuAdminConstants.IconInvalid)]
    public async Task CreatePage_RejectsInvalidData(string path, string icon, string message)
    {
        var result = await _service.CreateMenuAsync(new SaveMenuItemDto { Name = "X", Path = path, Icon = icon });

        Assert.True(result.HasError);
        Assert.Equal(string.Format(message, path), Assert.Single(result.Errors));
    }

    [Fact]
    public async Task CreateFunction_GoesInsideItsPage()
    {
        var ok = await _service.CreateMenuAsync(new SaveMenuItemDto
        {
            Name = "Redenciones", Path = "puntos-dorados-admin/redenciones", Icon = "fa-solid fa-receipt", ParentId = _pdPage, GroupId = _adminGroup
        });
        var wrongPrefix = await _service.CreateMenuAsync(new SaveMenuItemDto
        {
            Name = "Otra", Path = "requests/otra", Icon = "fa-solid fa-receipt", ParentId = _pdPage
        });
        var parentIsFunction = await _service.CreateMenuAsync(new SaveMenuItemDto
        {
            Name = "Nieta", Path = "puntos-dorados-admin/nieta", Icon = "fa-solid fa-receipt", ParentId = _approvals
        });

        Assert.False(ok.HasError, string.Join(" ", ok.Errors));
        await using var read = CreateContext();
        var function = await read.Set<Menu>().SingleAsync(m => m.Path == "puntos-dorados-admin/redenciones");
        Assert.Equal(_pdPage, function.ParentId);
        Assert.Null(function.MenuGroupId); // la página no tiene grupo: se ignora el GroupId enviado
        Assert.Equal(30, function.SortOrder);
        Assert.Equal(string.Format(MenuAdminConstants.FunctionPath, "puntos-dorados-admin"), Assert.Single(wrongPrefix.Errors));
        Assert.Equal(MenuAdminConstants.ParentInvalid, Assert.Single(parentIsFunction.Errors));
    }

    [Fact]
    public async Task Update_MovesPageAndItsFunctionsButNeverThePath()
    {
        var result = await _service.UpdateMenuAsync(_pdPage, new SaveMenuItemDto
        {
            Name = "Puntos Dorados", Path = "otra-ruta", Icon = "fa-solid fa-star", GroupId = _adminGroup, IsVisible = false
        });

        Assert.False(result.HasError, string.Join(" ", result.Errors));
        await using var read = CreateContext();
        var page = await read.Set<Menu>().SingleAsync(m => m.Id == _pdPage);
        Assert.Equal("puntos-dorados-admin", page.Path);
        Assert.Equal("Puntos Dorados", page.Name);
        Assert.False(page.IsVisible);
        Assert.Equal(_adminGroup, page.MenuGroupId);
        Assert.Equal("Administración", page.Group);
        Assert.Equal(30, page.SortOrder);
        Assert.All(await read.Set<Menu>().Where(m => m.ParentId == _pdPage).ToListAsync(), child =>
        {
            Assert.Equal(_adminGroup, child.MenuGroupId);
            Assert.Equal("Administración", child.Group);
        });
    }

    [Fact]
    public async Task Delete_OnlyWithoutFunctionsAndWithoutActiveRoles()
    {
        Assert.Equal(string.Format(MenuAdminConstants.HasRoles, 1), Assert.Single((await _service.DeleteMenuAsync(_requests)).Errors));
        Assert.Equal(MenuAdminConstants.HasFunctions, Assert.Single((await _service.DeleteMenuAsync(_pdPage)).Errors));
        Assert.Equal(MenuAdminConstants.CannotDeleteSelf, Assert.Single((await _service.DeleteMenuAsync(_menusPage)).Errors));

        var deleted = await _service.DeleteMenuAsync(_certificates);

        Assert.False(deleted.HasError, string.Join(" ", deleted.Errors));
        await using var read = CreateContext();
        Assert.False(await read.Set<Menu>().AnyAsync(m => m.Id == _certificates));
        Assert.False(await read.Set<Permissions>().AnyAsync(p => p.IdMenu == _certificates));
    }

    [Fact]
    public async Task Layout_SavesGroupsPagesAndFunctions()
    {
        var result = await _service.SaveLayoutAsync(new MenuLayoutDto
        {
            GroupIds = [_adminGroup, _requestsGroup],
            Sections =
            [
                new() { GroupId = null, MenuIds = [_requests] },
                new() { GroupId = _adminGroup, MenuIds = [_menusPage, _pdPage, _roles] },
                new() { GroupId = _requestsGroup, MenuIds = [_certificates] },
            ],
            Functions = [new() { ParentId = _pdPage, MenuIds = [_catalog, _approvals] }],
        });

        Assert.False(result.HasError, string.Join(" ", result.Errors));
        await using var read = CreateContext();
        var menus = await read.Set<Menu>().ToDictionaryAsync(m => m.Id);
        var groups = await read.Set<MenuGroup>().ToDictionaryAsync(g => g.Id);
        Assert.Equal(10, groups[_adminGroup].SortOrder);
        Assert.Equal(20, groups[_requestsGroup].SortOrder);
        Assert.Null(menus[_requests].MenuGroupId);
        Assert.Null(menus[_requests].Group);
        Assert.Equal((_adminGroup, 20, "Administración"), (menus[_pdPage].MenuGroupId!.Value, menus[_pdPage].SortOrder, menus[_pdPage].Group));
        Assert.Equal(30, menus[_roles].SortOrder);
        Assert.Equal(_adminGroup, menus[_catalog].MenuGroupId);
        Assert.Equal((10, 20), (menus[_catalog].SortOrder, menus[_approvals].SortOrder));
    }

    [Fact]
    public async Task Layout_RejectsAnOutdatedScreenWithoutChangingAnything()
    {
        var missingPage = await _service.SaveLayoutAsync(new MenuLayoutDto
        {
            GroupIds = [_adminGroup, _requestsGroup],
            Sections = [new() { GroupId = _adminGroup, MenuIds = [_roles, _menusPage, _pdPage, _requests] }], // falta certificados
        });
        var missingGroup = await _service.SaveLayoutAsync(new MenuLayoutDto
        {
            GroupIds = [_adminGroup],
            Sections = [new() { GroupId = null, MenuIds = [_requests, _certificates, _roles, _menusPage, _pdPage] }],
        });
        var foreignFunction = await _service.SaveLayoutAsync(new MenuLayoutDto
        {
            GroupIds = [_requestsGroup, _adminGroup],
            Sections = [new() { GroupId = null, MenuIds = [_requests, _certificates, _roles, _menusPage, _pdPage] }],
            Functions = [new() { ParentId = _pdPage, MenuIds = [_catalog] }],
        });

        Assert.Equal(MenuAdminConstants.LayoutOutdated, Assert.Single(missingPage.Errors));
        Assert.Equal(MenuAdminConstants.LayoutOutdated, Assert.Single(missingGroup.Errors));
        Assert.Equal(MenuAdminConstants.LayoutOutdated, Assert.Single(foreignFunction.Errors));
        await using var read = CreateContext();
        Assert.Equal(_requestsGroup, (await read.Set<Menu>().SingleAsync(m => m.Id == _requests)).MenuGroupId);
    }

    [Fact]
    public async Task Groups_UniqueNameRenameAndDeleteOnlyWhenEmpty()
    {
        var duplicated = await _service.CreateGroupAsync(new SaveMenuGroupDto { Name = " solicitudes ", Icon = "fa-solid fa-star" });
        var created = await _service.CreateGroupAsync(new SaveMenuGroupDto { Name = "Reportes", Icon = "fa-solid fa-chart-pie" });
        var renamed = await _service.UpdateGroupAsync(_requestsGroup, new SaveMenuGroupDto { Name = "Mis solicitudes", Icon = "fa-solid fa-file" });
        var notEmpty = await _service.DeleteGroupAsync(_requestsGroup);

        Assert.Equal(string.Format(MenuAdminConstants.GroupNameTaken, "solicitudes"), Assert.Single(duplicated.Errors));
        Assert.False(created.HasError);
        Assert.False(renamed.HasError);
        Assert.Equal(MenuAdminConstants.GroupHasMenus, Assert.Single(notEmpty.Errors));

        await using var read = CreateContext();
        var reports = await read.Set<MenuGroup>().SingleAsync(g => g.Name == "Reportes");
        Assert.Equal(30, reports.SortOrder);
        Assert.Equal("Mis solicitudes", (await read.Set<Menu>().SingleAsync(m => m.Id == _requests)).Group);

        Assert.False((await _service.DeleteGroupAsync(reports.Id)).HasError);
    }

    [Fact]
    public async Task Sidebar_ReceivesGroupOrderAndVisibility()
    {
        var permissions = new PermissionService(
            new TransactionExecutorHelper(_provider.GetRequiredService<IUnitOfWorkFactory>()), null!, null!);

        var result = await permissions.GetPermissionsByRole(_superRole);

        var items = result!.Response!;
        var requests = items.Single(i => i.PermissionId == _requests);
        Assert.Equal((_requestsGroup, "Solicitudes", "fa-solid fa-file-pen", 10), (requests.GroupId!.Value, requests.GroupName, requests.GroupIcon, requests.GroupSortOrder));
        Assert.Equal(_pdPage, items.Single(i => i.PermissionId == _catalog).ParentId);
        Assert.Null(items.Single(i => i.PermissionId == _pdPage).GroupId);
        Assert.True(items.All(i => i.IsVisible));
    }

    private static Menu Page(string name, string path, MenuGroup? group, int order) => new()
    {
        Name = name, Path = path, Icon = "fa-solid fa-circle", MenuGroupId = group?.Id, Group = group?.Name, SortOrder = order
    };

    private DOCCbDbContext CreateContext() =>
        new TestDOCCbDbContext(new DbContextOptionsBuilder<DOCCbDbContext>().UseSqlite(_sqlite).Options, sqlite: true);
}
```

### 2.16 Probar el API

1. `dotnet build` y `dotnet test`.
2. Con un usuario SuperUsuario, en Swagger: `GET /api/Menus` → grupos y menús.
3. Con un usuario sin la página Menús: `GET /api/Menus` → **403**.
4. `POST /api/Permissions/get-permissions-by-user` → cada permiso trae `groupId`, `groupName`, `groupIcon`, `groupSortOrder`, `sortOrder` e `isVisible`.

| Método | Ruta | Para qué |
|---|---|---|
| GET | `/api/Menus` | Grupos y menús |
| POST | `/api/Menus` | Crear página o función |
| PUT | `/api/Menus/{menuId}` | Editar (nombre, ícono, grupo, visible) |
| DELETE | `/api/Menus/{menuId}` | Eliminar |
| PUT | `/api/Menus/layout` | Guardar el orden completo |
| POST | `/api/Menus/groups` | Crear grupo |
| PUT | `/api/Menus/groups/{groupId}` | Editar grupo |
| DELETE | `/api/Menus/groups/{groupId}` | Eliminar grupo vacío |

---

## Parte 3. Angular

Todas las rutas parten de `src/app/`.

| Archivo | Acción |
|---|---|
| `shared/entities/general/menu-permissions-service.ts` | Reemplazar |
| `shared/components/sidebar/sidebar.component.ts` | Reemplazar |
| `shared/components/sidebar/sidebar.component.spec.ts` | Reemplazar |
| `core/layout/layout.component.ts` y `.html` | Cambiar 3 líneas |
| `features/menu-admin/` (17 archivos) | Nuevo |
| `app.routes.ts` | Agregar la ruta |

Requisitos que el proyecto ya tiene: `@angular/cdk` y el módulo de usuario de Puntos Dorados (`_pd-user.scss` y `joy-mascot`).

### 3.1 `shared/entities/general/menu-permissions-service.ts` (reemplazar)

El archivo tenía la interfaz `MenuPermission` repetida; queda una sola con los campos nuevos.

```ts
import { IconUtils } from '@shared/utils/icon.utils';

export interface MenuPermission {
  permissionId: number;
  path: string;
  label: string;
  icon: string;
  menuGroup?: string | null;
  /** null = página (sidebar). Con valor = función de esa página (pestaña). */
  parentId?: number | null;
  /** Orden dentro de su grupo (o entre las funciones de su página). */
  sortOrder?: number;
  /** false = el permiso existe pero no se pinta en el menú lateral. */
  isVisible?: boolean;
  /** Grupo del menú lateral; null = acceso directo. */
  groupId?: number | null;
  groupName?: string | null;
  groupIcon?: string | null;
  groupSortOrder?: number | null;
}

export interface SidebarGroup {
  id: string;
  label: string;
  icon: string;
  items: MenuPermission[];
}

/** Igual que permissionGuard: sin "/" inicial y en minúsculas. */
export function normalizePermissionPath(path: string): string {
  return path.trim().replace(/^\//, '').toLowerCase();
}

/** true si el usuario tiene esa página o función. */
export function canAccess(permissions: readonly MenuPermission[], path: string): boolean {
  const target = normalizePermissionPath(path);
  return permissions.some(permission => normalizePermissionPath(permission.path) === target);
}

/** "fa-solid fa-star" se usa tal cual; un nombre de SVG ("star-solid-full.svg") se convierte a Font Awesome. */
export function menuIconClass(icon: string | null | undefined): string {
  const value = (icon ?? '').trim();
  if (!value) return 'fa-solid fa-circle';
  return value.startsWith('fa-') ? value : IconUtils.toFontAwesomeClass(value);
}
```

### 3.2 `shared/components/sidebar/sidebar.component.ts` (reemplazar)

Cambios frente al actual: se eliminan `GROUP_ORDER`, `GROUP_DEFINITIONS` y `ROUTE_GROUP_FALLBACK` (los grupos fijos), y `buildNavigation` arma los grupos con lo que llega del API. El HTML y el SCSS no cambian.

```ts
import {
  Component,
  EventEmitter,
  Output,
  Renderer2,
  ElementRef,
  OnDestroy,
  HostListener,
  inject,
  signal,
  OnChanges,
  Input,
  SimpleChanges,
  DestroyRef
} from '@angular/core';
import { CommonModule } from '@angular/common';
import { NavigationEnd, Router } from '@angular/router';
import { filter } from 'rxjs';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { MsalService } from '@azure/msal-angular';
import { IconUtils } from '@shared/utils/icon.utils';
import { environment } from 'enviroments/enviroment';
import {
  menuIconClass,
  MenuPermission,
  normalizePermissionPath,
  SidebarGroup,
} from '@shared/entities/general/menu-permissions-service';
import { UserGraph } from '@shared/entities/graph-entities/user-graph-entity';

const SM_BREAKPOINT = 768;
const MOBILE_EXPAND_MS = 5000;

@Component({
  selector: 'app-sidebar',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './sidebar.component.html',
  styleUrls: ['./sidebar.component.scss'],
})
export class SidebarComponent implements OnDestroy, OnChanges {
  private msal = inject(MsalService);
  private renderer = inject(Renderer2);
  private elRef = inject(ElementRef);
  private router = inject(Router);
  private destroyRef = inject(DestroyRef);

  menuItems = signal<MenuPermission[]>([]);
  sidebarGroups = signal<SidebarGroup[]>([]);
  expandedGroups = signal<Set<string>>(new Set());
  currentUrl = signal('');

  @Output() collapsedChange = new EventEmitter<boolean>();
  @Output() permissionsLoaded = new EventEmitter<void>();
  @Input() usergraphInfo: UserGraph | null = null;
  @Input() permissions: MenuPermission[] = [];

  isCollapsed = false;
  isMobileExpanded = false;
  icons = IconUtils;

  private mobileExpandTimeout: any = null;
  private removeOutsideClickListener?: () => void;

  constructor() {
    this.currentUrl.set(this.router.url);
    this.router.events
      .pipe(
        filter(event => event instanceof NavigationEnd),
        takeUntilDestroyed(this.destroyRef)
      )
      .subscribe(event => {
        this.currentUrl.set((event as NavigationEnd).urlAfterRedirects);
        this.expandActiveGroup(this.sidebarGroups());
      });
  }

  homeMenuItem: MenuPermission = { permissionId: 0, path: '/home', label: 'Home', icon: this.icons.joyLogo };
  userMenuItem: MenuPermission = { permissionId: 0, path: '/users', label: 'Mis Datos', icon: this.icons.userMenu };
  logoutMenuItem: MenuPermission = { permissionId: 0, path: '/login', label: 'Cerrar Sesión', icon: this.icons.logOutMenu };

  ngOnChanges(changes: SimpleChanges): void {

    this.updateMenuItems();

    if (changes['permissions'] && changes['permissions'].currentValue) {

      const previousPermissions = changes['permissions'].previousValue;
      const currentPermissions = changes['permissions'].currentValue;

      if (JSON.stringify(previousPermissions) !== JSON.stringify(currentPermissions)) {
        if (this.permissions.length === 0) {
          this.menuItems.set([this.userMenuItem]);
          this.sidebarGroups.set([]);
          this.permissionsLoaded.emit();
          return;
        }

        const navigation = this.buildNavigation(this.permissions);
        this.menuItems.set(navigation.directItems);
        this.sidebarGroups.set(navigation.groups);
        this.expandActiveGroup(navigation.groups);
        this.permissionsLoaded.emit();
      }
    }
  }

  /**
   * Arma el menú lateral con lo que se configura en la pantalla "Menús".
   * - Página: permiso sin "/" en la ruta. Si tiene parentId (p. ej. "grupos" dentro de
   *   "Admin recordatorios"), se muestra justo debajo de su página y abre su propia ruta.
   * - Función: ruta "<pagina>/<slug>"; se muestra debajo de su página y abre "/<pagina>?tab=<slug>".
   * - El grupo, el orden y si se muestra o no vienen de la base de datos.
   * - Las páginas sin grupo son accesos directos y van arriba de los grupos.
   */
  private buildNavigation(permissions: MenuPermission[]): { directItems: MenuPermission[]; groups: SidebarGroup[] } {
    const visible = permissions.filter(permission => permission.isVisible !== false);
    const isFunction = (permission: MenuPermission) => normalizePermissionPath(permission.path).includes('/');

    const pageLike = visible.filter(permission => !isFunction(permission));
    const functions = visible.filter(isFunction);
    const pageIds = new Set(pageLike.map(page => page.permissionId));
    // Hija con pantalla propia y su página está en el menú: va debajo de ella.
    const isSubPage = (page: MenuPermission) =>
      page.parentId != null && page.parentId !== page.permissionId && pageIds.has(page.parentId);

    const pages = pageLike.filter(page => !isSubPage(page)).sort(this.byOrder);
    const subPages = pageLike.filter(isSubPage);

    const directItems: MenuPermission[] = [];
    const groups = new Map<number, SidebarGroup & { order: number }>();

    for (const page of pages) {
      const item: MenuPermission = { ...page, icon: menuIconClass(page.icon) };
      const ownRoutes = subPages
        .filter(sub => sub.parentId === page.permissionId)
        .map(sub => ({ ...sub, icon: menuIconClass(sub.icon) }));

      if (page.groupId == null) {
        directItems.push(item, ...ownRoutes.sort(this.byOrder));
        continue;
      }

      const group = groups.get(page.groupId) ?? {
        id: `group-${page.groupId}`,
        label: page.groupName ?? page.menuGroup ?? '',
        icon: menuIconClass(page.groupIcon),
        items: [],
        order: page.groupSortOrder ?? 0,
      };

      // La página en el grupo + sus hijas (pantallas propias y pestañas) en su orden.
      const children = [
        ...ownRoutes,
        ...this.buildChildItems(page, functions.filter(fn => this.belongsTo(fn, page))),
      ].sort(this.byOrder);
      // Si la página tiene hijas y se llama igual que el grupo, se omite
      // el ítem de página para no duplicar el encabezado del grupo.
      const duplicatesGroupLabel =
        children.length > 0 && item.label.trim().toLowerCase() === group.label.trim().toLowerCase();
      group.items.push(...(duplicatesGroupLabel ? [] : [item]), ...children);
      groups.set(page.groupId, group);
    }

    const orderedGroups = [...groups.values()]
      .sort((left, right) => left.order - right.order || left.label.localeCompare(right.label, 'es', { sensitivity: 'base' }))
      .map(({ order, ...group }) => group);

    return { directItems, groups: orderedGroups };
  }

  /**
   * Convierte las funciones hijas (p. ej. "puntos-dorados-admin/dashboard") en
   * items navegables hacia la página con el query param ?tab=<slug>.
   */
  private buildChildItems(page: MenuPermission, children: MenuPermission[]): MenuPermission[] {
    const basePath = page.path.replace(/^\//, '');
    return children.map(child => ({
      permissionId: child.permissionId,
      path: `/${basePath}?tab=${child.path.replace(/^\//, '').split('/').pop() ?? ''}`,
      label: child.label,
      icon: menuIconClass(child.icon),
      menuGroup: page.menuGroup,
      parentId: child.parentId,
      sortOrder: child.sortOrder,
    }));
  }

  /** La función es de la página por parentId (o, si no viene, por el inicio de la ruta). */
  private belongsTo(fn: MenuPermission, page: MenuPermission): boolean {
    if (fn.parentId != null) {
      return fn.parentId === page.permissionId;
    }
    return normalizePermissionPath(fn.path).split('/')[0] === normalizePermissionPath(page.path);
  }

  private readonly byOrder = (left: MenuPermission, right: MenuPermission): number =>
    (left.sortOrder ?? 0) - (right.sortOrder ?? 0) || left.label.localeCompare(right.label, 'es', { sensitivity: 'base' });

  toggleGroup(groupId: string): void {
    if (this.isCollapsed && !this.isMobileExpanded) {
      this.isCollapsed = false;
      this.collapsedChange.emit(false);
    }

    this.expandedGroups.update(expanded => {
      const next = new Set(expanded);
      if (next.has(groupId)) {
        next.delete(groupId);
      } else {
        next.add(groupId);
      }
      return next;
    });
  }

  isGroupExpanded(groupId: string): boolean {
    return this.expandedGroups().has(groupId);
  }

  isGroupActive(group: SidebarGroup): boolean {
    return group.items.some(item => this.isItemActive(item));
  }

  isItemActive(item: MenuPermission): boolean {
    const [itemPath, itemQuery] = item.path.split('?');
    const path = itemPath.replace(/\/$/, '');

    const [currentPath, currentQuery] = this.currentUrl().split('?');
    const currentPathNormalized = currentPath.replace(/\/$/, '');

    const samePath = currentPathNormalized === path || currentPathNormalized.startsWith(`${path}/`);
    if (!samePath) {
      return false;
    }

    // Item con ?tab=…: activo solo si coincide ese tab en la URL actual.
    if (itemQuery) {
      const itemTab = this.parseQueryParams(itemQuery)['tab'];
      const currentTab = this.parseQueryParams(currentQuery)['tab'];
      return !!itemTab && itemTab === currentTab;
    }

    // Item de página (sin ?tab=): activo cuando no hay tab en la URL,
    // así no compite con sus funciones hijas.
    return !this.parseQueryParams(currentQuery)['tab'];
  }

  private expandActiveGroup(groups: SidebarGroup[]): void {
    const activeGroup = groups.find(group => this.isGroupActive(group));
    if (activeGroup) {
      this.expandedGroups.update(expanded => new Set(expanded).add(activeGroup.id));
    }
  }

  toggleSidebar() {
    if (window.innerWidth <= SM_BREAKPOINT) {
      this.expandMobileSidebar();
    } else {
      this.isCollapsed = !this.isCollapsed;
      this.collapsedChange.emit(this.isCollapsed);
    }
  }

  private expandMobileSidebar() {

    if (this.isMobileExpanded) {
      this.collapseMobileSidebar();
      return;
    }

    this.isMobileExpanded = true;

    // Reinicia timeout
    clearTimeout(this.mobileExpandTimeout);
    this.mobileExpandTimeout = setTimeout(() => this.collapseMobileSidebar(), MOBILE_EXPAND_MS);

    // Limpia listener previo si existía
    if (this.removeOutsideClickListener) {
      this.removeOutsideClickListener();
      this.removeOutsideClickListener = undefined;
    }

    // Cerrar si se hace click fuera del sidebar
    this.removeOutsideClickListener = this.renderer.listen('window', 'click', (event: Event) => {
      const target = event.target as HTMLElement;
      if (!this.elRef.nativeElement.contains(target)) {
        this.collapseMobileSidebar();
      }
    });
  }

  /** Cierre de la expansión temporal en mobile */
  private collapseMobileSidebar() {
    if (!this.isMobileExpanded) return;

    this.isMobileExpanded = false;

    if (this.mobileExpandTimeout) {
      clearTimeout(this.mobileExpandTimeout);
      this.mobileExpandTimeout = null;
    }

    if (this.removeOutsideClickListener) {
      this.removeOutsideClickListener();
      this.removeOutsideClickListener = undefined;
    }
  }

  private updateMenuItems(): void {
    const isSm = window.innerWidth <= 768;
    const currentMenuItems = this.menuItems();

    if (isSm && !currentMenuItems.includes(this.homeMenuItem)) {
      this.menuItems.set([this.homeMenuItem, ...currentMenuItems]);
    } else if (!isSm && currentMenuItems.includes(this.homeMenuItem)) {
      this.menuItems.set(currentMenuItems.filter(item => item !== this.homeMenuItem));
    }
  }

  /** Cierra expansión temporal si se pasa a desktop */
  @HostListener('window:resize')
  onResize() {

    if (typeof window === 'undefined') {
      return;
    }

    if (window.innerWidth > SM_BREAKPOINT) {
      this.collapseMobileSidebar();
    }
  }

  navigateTo(path: string) {
    if (this.isMobileExpanded) {
      this.collapseMobileSidebar();
    }

    if (path === '/login') {
      this.logout();
      return;
    }

    // Separa el path de los query params (p. ej. "/puntos-dorados-admin?tab=catalogo").
    const [urlPath, queryString] = path.split('?');
    const queryParams = this.parseQueryParams(queryString);

    this.router.navigate([urlPath], Object.keys(queryParams).length ? { queryParams } : {});
  }

  private parseQueryParams(queryString?: string): Record<string, string> {
    const params: Record<string, string> = {};
    if (!queryString) {
      return params;
    }
    for (const pair of queryString.split('&')) {
      const [key, value] = pair.split('=');
      if (key) {
        params[decodeURIComponent(key)] = decodeURIComponent(value ?? '');
      }
    }
    return params;
  }

  private logout() {
    try {
      this.msal.logoutRedirect({
        postLogoutRedirectUri: `${environment.applicationLocation}/login`,
      });
    } catch (err) {
      console.error('LogoutRedirect error:', err);
    }
  }

  ngOnDestroy(): void {
    if (this.mobileExpandTimeout) clearTimeout(this.mobileExpandTimeout);
    if (this.removeOutsideClickListener) this.removeOutsideClickListener();
  }
}
```

### 3.3 `shared/components/sidebar/sidebar.component.spec.ts` (reemplazar)

La prueba anterior validaba los grupos fijos, que ya no existen.

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { MsalService } from '@azure/msal-angular';
import { MenuPermission } from '@shared/entities/general/menu-permissions-service';

import { SidebarComponent } from './sidebar.component';

describe('Sidebar', () => {
  let component: SidebarComponent;
  let fixture: ComponentFixture<SidebarComponent>;

  const admin = { groupId: 6, groupName: 'Admin recordatorios', groupIcon: 'fa-solid fa-bell', groupSortOrder: 60 };
  const requests = { groupId: 1, groupName: 'Solicitudes', groupIcon: 'fa-solid fa-file-pen', groupSortOrder: 10 };

  const render = (permissions: MenuPermission[]) => {
    fixture.componentRef.setInput('permissions', permissions);
    fixture.detectChanges();
  };

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [SidebarComponent],
      providers: [provideRouter([]), { provide: MsalService, useValue: { logoutRedirect: () => undefined } }],
    }).compileComponents();

    fixture = TestBed.createComponent(SidebarComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('ordena grupos y páginas como se configuró en la pantalla Menús', () => {
    render([
      { permissionId: 1, path: 'grupos', label: 'Grupos', icon: 'fa-solid fa-users', sortOrder: 10, ...admin },
      { permissionId: 2, path: 'requests', label: 'Solicitudes', icon: 'pen-to-square-solid-full.svg', sortOrder: 20, ...requests },
      { permissionId: 3, path: 'approvers', label: 'Aprobaciones', icon: 'fa-solid fa-check', sortOrder: 10, ...requests },
      { permissionId: 4, path: 'mis-cursos', label: 'Mis Recordatorios', icon: 'fa-solid fa-bell', sortOrder: 10, groupId: null },
    ]);

    expect(component.sidebarGroups().map(group => group.label)).toEqual(['Solicitudes', 'Admin recordatorios']);
    expect(component.sidebarGroups()[0].items.map(item => item.label)).toEqual(['Aprobaciones', 'Solicitudes']);
    expect(component.sidebarGroups()[0].items[1].icon).toBe('fa-solid fa-pen-to-square');
    expect(component.menuItems()).toEqual([jasmine.objectContaining({ path: 'mis-cursos' })]);
  });

  it('no pinta lo oculto', () => {
    render([
      { permissionId: 1, path: 'auditoria', label: 'Auditoría', icon: 'fa-solid fa-eye', sortOrder: 10, ...requests },
      { permissionId: 2, path: 'auditoria-modulos', label: 'Módulos', icon: 'fa-solid fa-eye', sortOrder: 20, isVisible: false, ...requests },
    ]);

    expect(component.sidebarGroups()[0].items.map(item => item.path)).toEqual(['auditoria']);
  });

  it('pone las hijas debajo de su página: con ruta propia abren su pantalla y las funciones abren ?tab=', () => {
    render([
      { permissionId: 60, path: 'recordatorios', label: 'Admin recordatorios', icon: 'fa-solid fa-gears', sortOrder: 10, ...admin },
      { permissionId: 62, path: 'grupos', label: 'Grupos', icon: 'fa-solid fa-users', parentId: 60, sortOrder: 20, ...admin },
      { permissionId: 61, path: 'cursos', label: 'Recordatorios', icon: 'fa-solid fa-bell', parentId: 60, sortOrder: 10, ...admin },
      { permissionId: 50, path: '/puntos-dorados-admin', label: 'Puntos Dorados', icon: 'store-solid-full.svg', sortOrder: 20, ...admin },
      { permissionId: 51, path: 'puntos-dorados-admin/catalogo', label: 'Catálogo', icon: 'fa-solid fa-gift', parentId: 50, sortOrder: 10, ...admin },
    ]);

    // "Admin recordatorios" se llama igual que el grupo y tiene hijas: no se repite.
    expect(component.sidebarGroups()[0].items.map(item => item.path)).toEqual([
      'cursos',
      'grupos',
      '/puntos-dorados-admin',
      '/puntos-dorados-admin?tab=catalogo',
    ]);
  });
});
```

### 3.4 `core/layout/` (para arrastrar con desplazamiento automático)

El contenido de la página se desplaza dentro de `.content-wrapper`; `cdkScrollable` le avisa al arrastre para que baje solo al acercarse al borde.

**`layout.component.html`:** reemplace `<div class="content-wrapper">` por:

```html
<div class="content-wrapper" cdkScrollable>
```

**`layout.component.ts`:** agregue el import y póngalo en `imports`:

```ts
import { CdkScrollable } from '@angular/cdk/scrolling';

// ...
  imports: [CdkScrollable, SidebarComponent, NotificationComponent, SupportSectionComponent, ChatWidgetComponent],
```

### 3.5 `features/menu-admin/` (nuevo)

```text
features/menu-admin/
├── domain/menu-admin.models.ts
├── infraestructure/menu-admin.service.ts
├── application/menu-admin.fecade.ts
└── presentation/
    ├── ui/menu-admin-visuals.ts
    ├── ui/_menu-admin-ui.scss
    ├── menu-admin-page/        (.ts .html .scss)
    ├── menu-admin-board/       (.ts .html .scss)
    ├── menu-item-dialog/       (.ts .html .scss)
    └── menu-group-dialog/      (.ts .html .scss)
```

#### 3.5.1 `features/menu-admin/domain/menu-admin.models.ts`

```ts
/** Grupo del menú lateral (Solicitudes, Administración, ...). */
export interface MenuGroupItem {
  id: number;
  name: string;
  icon: string;
  sortOrder: number;
}

/** Página (parentId null) o función/pestaña de una página (parentId con valor). */
export interface MenuItem {
  id: number;
  name: string;
  path: string;
  icon: string;
  groupId: number | null;
  parentId: number | null;
  sortOrder: number;
  isVisible: boolean;
  /** Roles activos que tienen acceso. */
  rolesCount: number;
}

export interface MenuAdminContent {
  groups: MenuGroupItem[];
  menus: MenuItem[];
}

export interface SaveMenuItem {
  name: string;
  path: string;
  icon: string;
  groupId: number | null;
  parentId: number | null;
  isVisible: boolean;
}

export interface SaveMenuGroup {
  name: string;
  icon: string;
}

/** El orden completo que se ve en pantalla: grupos, páginas por grupo y funciones por página. */
export interface MenuLayout {
  groupIds: number[];
  sections: { groupId: number | null; menuIds: number[] }[];
  functions: { parentId: number; menuIds: number[] }[];
}

/** Una página con sus funciones, como se pinta en la tabla. */
export interface MenuPageRow {
  page: MenuItem;
  functions: MenuItem[];
}

/** Una tabla de la pantalla: un grupo, o los accesos directos (group null). */
export interface MenuSection {
  key: string;
  groupId: number | null;
  group: MenuGroupItem | null;
  pages: MenuPageRow[];
}
```

#### 3.5.2 `features/menu-admin/infraestructure/menu-admin.service.ts`

Nunca lanza: los errores (400, 401, 403) llegan en `errors` para mostrarlos en pantalla.

```ts
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { AuthService } from '@core/services/auth-msal.service';
import { ResponseDto } from '@shared/entities/general/request-dto';
import { environment } from 'enviroments/enviroment';
import { firstValueFrom } from 'rxjs';
import { MenuAdminContent, MenuLayout, SaveMenuGroup, SaveMenuItem } from '../domain/menu-admin.models';

@Injectable({ providedIn: 'root' })
export class MenuAdminService {
  private readonly http = inject(HttpClient);
  private readonly authService = inject(AuthService);
  private readonly apiUrl = `${environment.api.baseUrl}/Menus`;

  getContent(): Promise<ResponseDto<MenuAdminContent | null>> {
    return this.send('GET', '');
  }

  createMenu(dto: SaveMenuItem): Promise<ResponseDto<string | null>> {
    return this.send('POST', '', dto);
  }

  updateMenu(menuId: number, dto: SaveMenuItem): Promise<ResponseDto<string | null>> {
    return this.send('PUT', `/${menuId}`, dto);
  }

  deleteMenu(menuId: number): Promise<ResponseDto<string | null>> {
    return this.send('DELETE', `/${menuId}`);
  }

  saveLayout(dto: MenuLayout): Promise<ResponseDto<string | null>> {
    return this.send('PUT', '/layout', dto);
  }

  createGroup(dto: SaveMenuGroup): Promise<ResponseDto<string | null>> {
    return this.send('POST', '/groups', dto);
  }

  updateGroup(groupId: number, dto: SaveMenuGroup): Promise<ResponseDto<string | null>> {
    return this.send('PUT', `/groups/${groupId}`, dto);
  }

  deleteGroup(groupId: number): Promise<ResponseDto<string | null>> {
    return this.send('DELETE', `/groups/${groupId}`);
  }

  /** Nunca lanza: los errores llegan en errors[] para mostrarlos en pantalla. */
  private async send<T>(method: string, url: string, body?: unknown): Promise<ResponseDto<T | null>> {
    try {
      const token = await this.authService.getAccessToken(environment.api.apiScopes);
      const headers = { Authorization: `Bearer ${token}` };

      return await firstValueFrom(
        this.http.request<ResponseDto<T>>(method, `${this.apiUrl}${url}`, { body, headers })
      );
    } catch (error) {
      console.error(`Error en ${method} Menus${url}:`, error);
      return { hasError: true, errors: [this.errorMessage(error)], response: null };
    }
  }

  private errorMessage(error: unknown): string {
    if (error instanceof HttpErrorResponse) {
      if (error.status === 403) return 'Solo un administrador puede cambiar los menús.';
      if (error.status === 401) return 'Tu sesión terminó. Vuelve a iniciar sesión.';
      if (error.status === 400 && typeof error.error?.error === 'string') return error.error.error;
    }
    return 'No se pudo completar la operación. Intenta de nuevo.';
  }
}
```

#### 3.5.3 `features/menu-admin/application/menu-admin.fecade.ts`

```ts
import { inject, Injectable } from '@angular/core';
import { ResponseDto } from '@shared/entities/general/request-dto';
import { MenuAdminContent, MenuLayout, SaveMenuGroup, SaveMenuItem } from '../domain/menu-admin.models';
import { MenuAdminService } from '../infraestructure/menu-admin.service';

@Injectable({ providedIn: 'root' })
export class MenuAdminFacade {
  private readonly service = inject(MenuAdminService);

  getContent(): Promise<ResponseDto<MenuAdminContent | null>> {
    return this.service.getContent();
  }

  createMenu(dto: SaveMenuItem): Promise<ResponseDto<string | null>> {
    return this.service.createMenu(dto);
  }

  updateMenu(menuId: number, dto: SaveMenuItem): Promise<ResponseDto<string | null>> {
    return this.service.updateMenu(menuId, dto);
  }

  deleteMenu(menuId: number): Promise<ResponseDto<string | null>> {
    return this.service.deleteMenu(menuId);
  }

  saveLayout(dto: MenuLayout): Promise<ResponseDto<string | null>> {
    return this.service.saveLayout(dto);
  }

  createGroup(dto: SaveMenuGroup): Promise<ResponseDto<string | null>> {
    return this.service.createGroup(dto);
  }

  updateGroup(groupId: number, dto: SaveMenuGroup): Promise<ResponseDto<string | null>> {
    return this.service.updateGroup(groupId, dto);
  }

  deleteGroup(groupId: number): Promise<ResponseDto<string | null>> {
    return this.service.deleteGroup(groupId);
  }
}
```

#### 3.5.4 `features/menu-admin/presentation/ui/menu-admin-visuals.ts`

Las mismas reglas de ruta e ícono que valida el API.

```ts
// Reglas de la pantalla "Menús". Son las mismas que valida el API (MenuAdminService).

export const MAX_NAME_LENGTH = 100;
export const MAX_PATH_LENGTH = 50;
export const MAX_ICON_LENGTH = 100;

/** Un tramo de ruta: minúsculas, números y guiones (mis-reportes). */
export const PATH_SEGMENT = /^[a-z0-9]+(-[a-z0-9]+)*$/;

/** Clase de Font Awesome (fa-solid fa-star) o un SVG ya existente (star-solid-full.svg). */
export const ICON_PATTERN = /^(fa-(solid|regular|brands) fa-[a-z0-9-]+|[a-z0-9-]+\.svg)$/;

/** Ruta de la pantalla "Menús": no se puede eliminar. */
export const MENUS_ADMIN_PATH = 'menus-admin';

export const SUGGESTED_ICONS: readonly string[] = [
  'fa-solid fa-house',
  'fa-solid fa-file-pen',
  'fa-solid fa-file-lines',
  'fa-solid fa-folder-open',
  'fa-solid fa-sliders',
  'fa-solid fa-gear',
  'fa-solid fa-users',
  'fa-solid fa-user-shield',
  'fa-solid fa-people-group',
  'fa-solid fa-star',
  'fa-solid fa-gift',
  'fa-solid fa-chart-line',
  'fa-solid fa-chart-pie',
  'fa-solid fa-bell',
  'fa-solid fa-envelope',
  'fa-solid fa-calendar-days',
  'fa-solid fa-graduation-cap',
  'fa-solid fa-heart-pulse',
  'fa-solid fa-briefcase',
  'fa-solid fa-bars-staggered',
];

/** Igual que el API: sin "/" inicial, sin espacios y en minúsculas. */
export function normalizePath(path: string): string {
  return (path ?? '').trim().replace(/^\/+/, '').toLowerCase();
}

/** "Mis Reportes 2026" → "mis-reportes-2026". */
export function slugify(text: string): string {
  return (text ?? '')
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '')
    .slice(0, MAX_PATH_LENGTH)
    .replace(/-+$/, '');
}

export function sameText(left: string, right: string): boolean {
  return left.trim().localeCompare(right.trim(), 'es', { sensitivity: 'accent' }) === 0;
}
```

#### 3.5.5 `features/menu-admin/presentation/ui/_menu-admin-ui.scss`

Piezas visuales compartidas (misma línea que Puntos Dorados User).

```scss
// Piezas visuales de la pantalla "Menús" (misma línea que Puntos Dorados User).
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

/// Botones: .ma-btn, .ma-btn--gold y .ma-btn--danger
@mixin buttons {
  .ma-btn {
    @include pd.pd-btn-outline;
    padding: 0.55rem 1rem;
    font-size: 0.82rem;
    white-space: nowrap;

    &--gold {
      @include pd.pd-btn-gold;
      padding: 0.55rem 1.1rem;
      font-size: 0.85rem;
    }

    &--danger {
      border-color: #dc2626;
      background: #dc2626;
      color: #fff;

      &:hover:not(:disabled) {
        border-color: #b91c1c;
        background: #b91c1c;
        color: #fff;
      }
    }

    &:disabled {
      opacity: 0.55;
      cursor: not-allowed;
    }
  }
}

@mixin input {
  width: 100%;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: #fff;
  color: var(--pd-ink);
  font-family: inherit;
  font-size: 0.86rem;

  &:focus {
    border-color: var(--pd-gold);
    box-shadow: 0 0 0 3px rgb(255 198 26 / 0.28);
    outline: none;
  }

  &:disabled {
    background: #f6f8fc;
    color: var(--pd-muted);
  }
}

/// Campos de los formularios: .ma-field, .ma-choice, .ma-icons, .ma-check
@mixin form {
  .ma-field {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
    margin: 0;

    > span {
      color: var(--pd-navy);
      font-size: 0.78rem;
      font-weight: 800;
    }

    input,
    select {
      @include input;
      padding: 0.6rem 0.85rem;
    }

    &.is-invalid input,
    &.is-invalid select {
      border-color: #dc2626;
    }

    small {
      color: var(--pd-muted);
      font-size: 0.74rem;
      line-height: 1.35;
    }

    .ma-field__error {
      color: #b91c1c;
      font-weight: 600;
    }

    .ma-field__warn {
      color: #8a5a00;
      font-weight: 600;
    }
  }

  .ma-field__icon {
    display: flex;
    align-items: center;
    gap: 0.6rem;

    input {
      flex: 1 1 auto;
    }
  }

  .ma-icon-preview {
    display: grid;
    flex: 0 0 2.6rem;
    place-items: center;
    width: 2.6rem;
    height: 2.6rem;
    border-radius: 12px;
    background: var(--pd-navy);
    color: var(--pd-gold);
    font-size: 1.05rem;
  }

  .ma-icons {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;

    button {
      @include focus-ring;
      display: grid;
      place-items: center;
      width: 2.2rem;
      height: 2.2rem;
      border: 1px solid var(--pd-line);
      border-radius: 10px;
      background: #fff;
      color: var(--pd-navy);
      cursor: pointer;

      &:hover {
        border-color: var(--pd-gold);
      }

      &.is-active {
        border-color: var(--pd-gold);
        background: var(--pd-gold);
      }
    }
  }

  .ma-choice {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;

    button {
      @include pd.pd-pill;
      padding: 0.45rem 0.95rem;
      font-size: 0.8rem;
    }
  }

  .ma-check {
    display: flex;
    align-items: flex-start;
    gap: 0.6rem;
    margin: 0;
    font-size: 0.84rem;
    cursor: pointer;

    input {
      width: 1.1rem;
      height: 1.1rem;
      margin-top: 0.1rem;
      accent-color: var(--pd-gold-deep);
    }

    small {
      display: block;
      color: var(--pd-muted);
      font-size: 0.74rem;
    }
  }

  .ma-fixed {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.6rem 0.85rem;
    border: 1px dashed var(--pd-line);
    border-radius: 14px;
    background: #f8faff;
    font-size: 0.84rem;

    code {
      color: var(--pd-navy-2);
      font-weight: 700;
    }
  }

  .ma-alert {
    padding: 0.7rem 0.9rem;
    border-radius: var(--pd-radius-sm);
    background: #fef2f2;
    color: #b91c1c;
    font-size: 0.82rem;
    font-weight: 600;
  }
}

/// Ventana emergente: .ma-backdrop y .ma-dialog
@mixin dialog($width: 34rem) {
  .ma-backdrop {
    position: fixed;
    inset: 0;
    z-index: 1990;
    background: rgb(15 30 68 / 0.5);
    backdrop-filter: blur(4px);
  }

  .ma-dialog {
    position: fixed;
    top: 50%;
    left: 50%;
    z-index: 2000;
    display: flex;
    flex-direction: column;
    width: min(#{$width}, calc(100vw - 2rem));
    max-height: calc(100vh - 2rem);
    max-height: calc(100dvh - 2rem);
    overflow: hidden;
    border-radius: var(--pd-radius);
    background: var(--pd-surface);
    box-shadow: 0 30px 60px -12px rgb(15 30 68 / 0.4);
    transform: translate(-50%, -50%);
    animation: ma-dialog-in 0.25s var(--pd-ease) both;

    &__head {
      display: flex;
      align-items: center;
      gap: 1rem;
      padding: 1.2rem 1.4rem 1rem;
      border-bottom: 1px solid var(--pd-line);
      background: linear-gradient(135deg, #fffbeb 0%, #ffffff 100%);
    }

    &__icon {
      display: grid;
      flex: 0 0 3.2rem;
      place-items: center;
      width: 3.2rem;
      height: 3.2rem;
      border-radius: 14px;
      background: var(--pd-gold);
      color: #1b1500;
      font-size: 1.3rem;
      box-shadow: 0 8px 18px rgb(255 198 26 / 0.45);

      &.is-danger {
        background: #fee2e2;
        color: #b91c1c;
        box-shadow: none;
      }
    }

    &__heading {
      display: flex;
      flex: 1 1 auto;
      flex-direction: column;
      gap: 0.2rem;
      min-width: 0;
    }

    &__eyebrow {
      color: var(--pd-muted);
      font-size: 0.68rem;
      font-weight: 800;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    &__title {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 800;
      line-height: 1.25;
      overflow-wrap: anywhere;
    }

    &__close {
      @include focus-ring;
      display: grid;
      flex: 0 0 2.2rem;
      align-self: flex-start;
      place-items: center;
      width: 2.2rem;
      height: 2.2rem;
      border: 1px solid var(--pd-line);
      border-radius: 50%;
      background: #fff;
      color: var(--pd-muted);
      cursor: pointer;

      &:hover {
        border-color: var(--pd-navy);
        color: var(--pd-navy);
      }
    }

    &__body {
      display: flex;
      flex: 1 1 auto;
      flex-direction: column;
      gap: 1rem;
      min-height: 0;
      padding: 1.1rem 1.4rem;
      overflow-y: auto;

      > * {
        flex-shrink: 0;
      }

      p {
        margin: 0;
      }
    }

    &__foot {
      display: flex;
      justify-content: flex-end;
      gap: 0.6rem;
      padding: 0.9rem 1.4rem 1.1rem;
      border-top: 1px solid var(--pd-line);

      @media (max-width: 575.98px) {
        > * {
          flex: 1 1 0;
        }
      }
    }
  }

  @keyframes ma-dialog-in {
    from {
      opacity: 0;
      transform: translate(-50%, -46%);
    }
  }

  @include pd.pd-reduced-motion {
    .ma-dialog {
      animation: none;
    }
  }
}
```

#### 3.5.6 `features/menu-admin/presentation/menu-admin-page/menu-admin-page.component.ts`

La página: layout, encabezado y el tablero. Después de cada cambio vuelve a pedir los permisos para que el sidebar se actualice de una vez.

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
import { MenuAdminBoardComponent } from '../menu-admin-board/menu-admin-board.component';

/** Ruta /menus-admin: solo la ven los roles con el permiso "menus-admin" (SuperUsuario). */
@Component({
  selector: 'app-menu-admin-page',
  imports: [LayoutComponent, HeaderComponent, SkeletonRequests, MenuAdminBoardComponent],
  templateUrl: './menu-admin-page.component.html',
  styleUrls: ['./menu-admin-page.component.scss'],
})
export class MenuAdminPageComponent {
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

  /** Después de cada cambio se vuelve a pedir el menú para que el lateral se actualice de una vez. */
  async refreshSidebar(): Promise<void> {
    if (!this.userEmail()) {
      return;
    }

    const result = await this.permissionsService.loadPermissions(this.userEmail(), true);
    if (!result.hasError) {
      this.permissions.set(result.response);
    }
  }
}
```

#### 3.5.7 `features/menu-admin/presentation/menu-admin-page/menu-admin-page.component.html`

```html
@if (isLoadingPermissions()) {
  <app-requests-page-skeleton></app-requests-page-skeleton>
} @else {
  <app-layout [permissions]="permissions()">
    <app-header
      [title]="'Menús'"
      [userName]="userName()"
      [userEmail]="userEmail()"
      [userRole]="userRole()"
      [notificationCount]="notificationCount()"
      [subText]="'Crea, edita y ordena los grupos y las páginas del menú lateral'">
    </app-header>

    <app-menu-admin-board (changed)="refreshSidebar()" />
  </app-layout>
}
```

#### 3.5.8 `features/menu-admin/presentation/menu-admin-page/menu-admin-page.component.scss`

```scss
:host {
  display: block;
}
```

#### 3.5.9 `features/menu-admin/presentation/menu-admin-board/menu-admin-board.component.ts`

El tablero: banner con Joy, una tabla por grupo, arrastrar y soltar, menús ⋯ y la ventana de eliminar.

```ts
import {
  CdkDrag, CdkDragDrop, CdkDragHandle, CdkDragPreview, CdkDropList, CdkDropListGroup, moveItemInArray, transferArrayItem,
} from '@angular/cdk/drag-drop';
import { CdkMenu, CdkMenuItem, CdkMenuTrigger } from '@angular/cdk/menu';
import { ConnectedPosition } from '@angular/cdk/overlay';
import { Component, computed, EventEmitter, HostListener, inject, OnInit, Output, signal, ViewChild } from '@angular/core';
import { MenuAdminFacade } from '@features/menu-admin/application/menu-admin.fecade';
import {
  MenuGroupItem, MenuItem, MenuLayout, MenuPageRow, MenuSection,
} from '@features/menu-admin/domain/menu-admin.models';
import { JoyMascotComponent } from '@features/puntos-dorados/presentation/user/ui/joy-mascot/joy-mascot.component';
import { menuIconClass } from '@shared/entities/general/menu-permissions-service';
import { NotificationService } from '@shared/services/notification.service';
import { MenuGroupDialogComponent } from '../menu-group-dialog/menu-group-dialog.component';
import { MenuItemDialogComponent } from '../menu-item-dialog/menu-item-dialog.component';
import { MENUS_ADMIN_PATH, normalizePath } from '../ui/menu-admin-visuals';

interface PendingDelete {
  kind: 'menu' | 'group';
  id: number;
  name: string;
  /** Si no se puede eliminar, el motivo (no se muestra el botón Eliminar). */
  blockedReason: string;
}

/** Pantalla "Menús": grupos y páginas en tablas, con arrastrar y soltar para ordenar. */
@Component({
  selector: 'app-menu-admin-board',
  imports: [
    CdkDropListGroup, CdkDropList, CdkDrag, CdkDragHandle, CdkDragPreview,
    CdkMenu, CdkMenuItem, CdkMenuTrigger,
    JoyMascotComponent, MenuItemDialogComponent, MenuGroupDialogComponent,
  ],
  templateUrl: './menu-admin-board.component.html',
  styleUrls: ['./menu-admin-board.component.scss'],
})
export class MenuAdminBoardComponent implements OnInit {
  private readonly facade = inject(MenuAdminFacade);
  private readonly notificationService = inject(NotificationService);

  /** Algo cambió: la página recarga el menú lateral. */
  @Output() changed = new EventEmitter<void>();

  @ViewChild(MenuItemDialogComponent) itemDialog!: MenuItemDialogComponent;
  @ViewChild(MenuGroupDialogComponent) groupDialog!: MenuGroupDialogComponent;

  readonly iconClass = menuIconClass;

  /** El menú ⋯ abre hacia abajo, alineado a la derecha; si no cabe, hacia arriba. */
  readonly menuPosition: ConnectedPosition[] = [
    { originX: 'end', originY: 'bottom', overlayX: 'end', overlayY: 'top', offsetY: 4 },
    { originX: 'end', originY: 'top', overlayX: 'end', overlayY: 'bottom', offsetY: -4 },
  ];

  groups = signal<MenuGroupItem[]>([]);
  menus = signal<MenuItem[]>([]);
  loading = signal(true);
  loadError = signal('');
  saving = signal(false);
  savedOnce = signal(false);
  pendingDelete = signal<PendingDelete | null>(null);
  deleting = signal(false);
  deleteError = signal('');

  readonly orderedGroups = computed(() =>
    [...this.groups()].sort((a, b) => a.sortOrder - b.sortOrder || a.name.localeCompare(b.name, 'es')));

  /** Primero los accesos directos (sin grupo), luego un bloque por grupo. Igual que el menú lateral. */
  readonly sections = computed<MenuSection[]>(() => {
    const byOrder = (a: MenuItem, b: MenuItem) => a.sortOrder - b.sortOrder || a.name.localeCompare(b.name, 'es');
    const groupIds = new Set(this.groups().map(group => group.id));
    const pages = this.menus().filter(menu => menu.parentId === null);
    const functions = this.menus().filter(menu => menu.parentId !== null);

    const rows = (groupId: number | null): MenuPageRow[] => pages
      .filter(page => (page.groupId !== null && groupIds.has(page.groupId) ? page.groupId : null) === groupId)
      .sort(byOrder)
      .map(page => ({ page, functions: functions.filter(item => item.parentId === page.id).sort(byOrder) }));

    return [
      { key: 'direct', groupId: null, group: null, pages: rows(null) },
      ...this.orderedGroups().map(group => ({ key: `group-${group.id}`, groupId: group.id, group, pages: rows(group.id) })),
    ];
  });

  readonly stats = computed(() => {
    const menus = this.menus();
    return {
      groups: this.groups().length,
      pages: menus.filter(menu => menu.parentId === null).length,
      functions: menus.filter(menu => menu.parentId !== null).length,
      hidden: menus.filter(menu => !menu.isVisible).length,
    };
  });

  ngOnInit(): void {
    void this.load();
  }

  async load(): Promise<void> {
    this.loading.set(true);
    const result = await this.facade.getContent();

    if (result.hasError || !result.response) {
      this.loadError.set(result.errors[0] ?? 'No fue posible cargar los menús.');
    } else {
      this.loadError.set('');
      this.groups.set(result.response.groups);
      this.menus.set(result.response.menus);
    }

    this.loading.set(false);
  }

  // ── Crear y editar ─────────────────────────────────────────────────

  newPage(groupId: number | null = null): void {
    this.itemDialog.openCreatePage(groupId);
  }

  newFunction(page: MenuItem): void {
    this.itemDialog.openCreateFunction(page);
  }

  editMenu(menu: MenuItem): void {
    this.itemDialog.openEdit(menu);
  }

  newGroup(): void {
    this.groupDialog.openCreate();
  }

  editGroup(group: MenuGroupItem): void {
    this.groupDialog.openEdit(group);
  }

  async onSaved(message: string): Promise<void> {
    this.notificationService.show('success', message);
    await this.load();
    this.changed.emit();
  }

  async toggleVisible(menu: MenuItem): Promise<void> {
    const result = await this.facade.updateMenu(menu.id, {
      name: menu.name,
      path: menu.path,
      icon: menu.icon,
      groupId: menu.groupId,
      parentId: menu.parentId,
      isVisible: !menu.isVisible,
    });

    if (result.hasError) {
      this.notificationService.show('error', result.errors.join(' '));
      return;
    }

    await this.onSaved(menu.isVisible ? `"${menu.name}" ya no se muestra en el menú.` : `"${menu.name}" se muestra en el menú.`);
  }

  // ── Ordenar ────────────────────────────────────────────────────────

  /** Soltar una página en la misma tabla o en la de otro grupo. */
  dropPage(event: CdkDragDrop<MenuSection, MenuSection, MenuPageRow>): void {
    const sameList = event.previousContainer === event.container;
    if (sameList && event.previousIndex === event.currentIndex) return;

    const from = event.previousContainer.data;
    const to = event.container.data;
    const fromIds = from.pages.map(row => row.page.id);
    const toIds = sameList ? fromIds : to.pages.map(row => row.page.id);

    if (sameList) {
      moveItemInArray(fromIds, event.previousIndex, event.currentIndex);
    } else {
      transferArrayItem(fromIds, toIds, event.previousIndex, event.currentIndex);
    }

    this.placePages([{ groupId: from.groupId, ids: fromIds }, { groupId: to.groupId, ids: toIds }]);
  }

  movePage(section: MenuSection, row: MenuPageRow, step: -1 | 1): void {
    const ids = section.pages.map(item => item.page.id);
    const index = ids.indexOf(row.page.id);
    if (index + step < 0 || index + step >= ids.length) return;

    moveItemInArray(ids, index, index + step);
    this.placePages([{ groupId: section.groupId, ids }]);
  }

  moveFunction(row: MenuPageRow, item: MenuItem, step: -1 | 1): void {
    const ids = row.functions.map(fn => fn.id);
    const index = ids.indexOf(item.id);
    if (index + step < 0 || index + step >= ids.length) return;

    moveItemInArray(ids, index, index + step);
    const order = new Map(ids.map((id, i) => [id, (i + 1) * 10]));
    this.menus.update(menus => menus.map(menu => order.has(menu.id) ? { ...menu, sortOrder: order.get(menu.id)! } : menu));
    void this.saveLayout();
  }

  moveGroup(group: MenuGroupItem, step: -1 | 1): void {
    const ids = this.orderedGroups().map(item => item.id);
    const index = ids.indexOf(group.id);
    if (index + step < 0 || index + step >= ids.length) return;

    moveItemInArray(ids, index, index + step);
    const order = new Map(ids.map((id, i) => [id, (i + 1) * 10]));
    this.groups.update(groups => groups.map(item => ({ ...item, sortOrder: order.get(item.id) ?? item.sortOrder })));
    void this.saveLayout();
  }

  isFirst<T>(list: readonly T[], item: T): boolean {
    return list[0] === item;
  }

  isLast<T>(list: readonly T[], item: T): boolean {
    return list[list.length - 1] === item;
  }

  /** Aplica el nuevo orden en pantalla (las funciones siguen a su página) y lo guarda. */
  private placePages(lists: { groupId: number | null; ids: number[] }[]): void {
    const placed = new Map<number, { groupId: number | null; sortOrder: number }>();
    lists.forEach(list => list.ids.forEach((id, i) => placed.set(id, { groupId: list.groupId, sortOrder: (i + 1) * 10 })));

    this.menus.update(menus => menus.map(menu => {
      const page = placed.get(menu.id);
      if (page) return { ...menu, ...page };

      const parent = menu.parentId !== null ? placed.get(menu.parentId) : undefined;
      return parent ? { ...menu, groupId: parent.groupId } : menu;
    }));

    void this.saveLayout();
  }

  /** Se manda el orden completo. Si falla, se recarga lo que hay en la base. */
  private async saveLayout(): Promise<void> {
    const sections = this.sections();
    const layout: MenuLayout = {
      groupIds: this.orderedGroups().map(group => group.id),
      sections: sections.map(section => ({ groupId: section.groupId, menuIds: section.pages.map(row => row.page.id) })),
      functions: sections.flatMap(section => section.pages
        .filter(row => row.functions.length > 0)
        .map(row => ({ parentId: row.page.id, menuIds: row.functions.map(fn => fn.id) }))),
    };

    this.saving.set(true);
    const result = await this.facade.saveLayout(layout);
    this.saving.set(false);

    if (result.hasError) {
      this.notificationService.show('error', result.errors.join(' '));
      await this.load();
      return;
    }

    this.savedOnce.set(true);
    this.changed.emit();
  }

  // ── Eliminar ───────────────────────────────────────────────────────

  askDeleteMenu(menu: MenuItem, functionsCount: number): void {
    let blockedReason = '';
    if (normalizePath(menu.path) === MENUS_ADMIN_PATH) blockedReason = 'La página de Menús no se puede eliminar.';
    else if (functionsCount > 0) {
      blockedReason = functionsCount === 1 ? 'Primero elimina su función.' : `Primero elimina sus ${functionsCount} funciones.`;
    } else if (menu.rolesCount > 0) {
      const roles = menu.rolesCount === 1 ? '1 rol tiene' : `${menu.rolesCount} roles tienen`;
      blockedReason = `${roles} acceso a este menú. Quítaselo en Roles y permisos y vuelve a intentarlo.`;
    }

    this.openDelete({ kind: 'menu', id: menu.id, name: menu.name, blockedReason });
  }

  askDeleteGroup(section: MenuSection): void {
    if (!section.group) return;
    const blockedReason = section.pages.length > 0
      ? `El grupo tiene ${section.pages.length === 1 ? '1 página' : `${section.pages.length} páginas`}. Muévelas a otro grupo antes de eliminarlo.`
      : '';

    this.openDelete({ kind: 'group', id: section.group.id, name: section.group.name, blockedReason });
  }

  closeDelete(): void {
    if (!this.deleting()) this.pendingDelete.set(null);
  }

  @HostListener('document:keydown.escape')
  onEscape(): void {
    if (this.pendingDelete()) this.closeDelete();
  }

  async confirmDelete(): Promise<void> {
    const pending = this.pendingDelete();
    if (!pending || pending.blockedReason || this.deleting()) return;

    this.deleting.set(true);
    const result = pending.kind === 'menu'
      ? await this.facade.deleteMenu(pending.id)
      : await this.facade.deleteGroup(pending.id);
    this.deleting.set(false);

    if (result.hasError) {
      this.deleteError.set(result.errors.join(' '));
      return;
    }

    this.pendingDelete.set(null);
    await this.onSaved(result.response ?? 'Eliminado.');
  }

  private openDelete(pending: PendingDelete): void {
    this.deleteError.set('');
    this.pendingDelete.set(pending);
  }

  /** El menú ⋯ se cierra si la página se desplaza (si no, quedaría flotando). */
  closeMenuOnScroll(trigger: CdkMenuTrigger): void {
    document.addEventListener('scroll', () => trigger.close(), { capture: true, once: true });
  }
}
```

#### 3.5.10 `features/menu-admin/presentation/menu-admin-board/menu-admin-board.component.html`

Cada página con sus funciones es un `<tbody>` que se arrastra completo.

```html
<section class="ma" aria-labelledby="ma-title">
  <!-- ── Banner ─────────────────────────────────────────────────────── -->
  <header class="ma-banner">
    <app-joy-mascot class="ma-banner__joy" pose="wave" [size]="165" />

    <div class="ma-banner__panel">
      <div class="ma-banner__text">
        <h1 id="ma-title" class="ma-banner__title">Menú <strong>lateral</strong></h1>
        <p class="ma-banner__lead">Organiza lo que ve cada persona.</p>
        <p class="ma-banner__sub">Crea grupos y páginas, y arrástralas para dejarlas en el orden que quieras. Los cambios se guardan solos.</p>
      </div>

      @if (!loading() && !loadError()) {
        <div class="ma-stats">
          <div class="ma-stat">
            <i class="fa-solid fa-layer-group" aria-hidden="true"></i>
            <strong>{{ stats().groups }}</strong>
            <span>{{ stats().groups === 1 ? 'grupo' : 'grupos' }}</span>
          </div>
          <div class="ma-stat">
            <i class="fa-solid fa-window-maximize" aria-hidden="true"></i>
            <strong>{{ stats().pages }}</strong>
            <span>{{ stats().pages === 1 ? 'página' : 'páginas' }}</span>
          </div>
          <div class="ma-stat">
            <i class="fa-solid fa-folder-tree" aria-hidden="true"></i>
            <strong>{{ stats().functions }}</strong>
            <span>{{ stats().functions === 1 ? 'función' : 'funciones' }}</span>
          </div>
        </div>
      }
    </div>
  </header>

  <!-- ── Panel ──────────────────────────────────────────────────────── -->
  <div class="ma-panel">
    <div class="ma-tools">
      <p class="ma-hint">
        <i class="fa-solid fa-grip-vertical" aria-hidden="true"></i>
        <span>Arrastra una página desde su manija para moverla dentro del grupo o a otro grupo.</span>
      </p>

      <span class="ma-saving" aria-live="polite">
        @if (saving()) {
          <i class="fa-solid fa-spinner fa-spin" aria-hidden="true"></i> Guardando…
        } @else if (savedOnce()) {
          <i class="fa-solid fa-circle-check" aria-hidden="true"></i> Guardado
        }
      </span>

      <button type="button" class="ma-btn" [disabled]="loading() || !!loadError()" (click)="newGroup()">
        <i class="fa-solid fa-layer-group" aria-hidden="true"></i> Nuevo grupo
      </button>
      <button type="button" class="ma-btn ma-btn--gold" [disabled]="loading() || !!loadError()" (click)="newPage()">
        <i class="fa-solid fa-plus" aria-hidden="true"></i> Nuevo menú
      </button>
    </div>

    @if (loadError()) {
      <div class="ma-error" role="alert">
        <span>{{ loadError() }}</span>
        <button type="button" class="ma-btn" (click)="load()">Reintentar</button>
      </div>
    } @else if (loading()) {
      <div class="ma-skeleton" aria-busy="true" aria-label="Cargando menús">
        @for (placeholder of [1, 2, 3]; track placeholder) {
          <span></span>
        }
      </div>
    } @else {
      <div class="ma-sections" cdkDropListGroup>
        @for (section of sections(); track section.key) {
          <article class="ma-section" [class.is-direct]="!section.group">
            <header class="ma-section__head">
              <span class="ma-section__icon" aria-hidden="true">
                <i [class]="section.group ? iconClass(section.group.icon) : 'fa-solid fa-arrow-up-right-from-square'"></i>
              </span>
              <div class="ma-section__title">
                <h2>{{ section.group?.name ?? 'Accesos directos' }}</h2>
                <p>
                  @if (section.group) {
                    {{ section.pages.length }} {{ section.pages.length === 1 ? 'página' : 'páginas' }}
                  } @else {
                    Sin grupo: se muestran sueltas, arriba de los grupos.
                  }
                </p>
              </div>

              @if (section.group; as group) {
                <button type="button" class="ma-more" title="Opciones del grupo" #groupTrigger="cdkMenuTriggerFor"
                  [attr.aria-label]="'Opciones del grupo ' + group.name" [cdkMenuTriggerFor]="groupMenu"
                  [cdkMenuTriggerData]="{ $implicit: section }" [cdkMenuPosition]="menuPosition"
                  (cdkMenuOpened)="closeMenuOnScroll(groupTrigger)">
                  <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                </button>
              }
            </header>

            <div class="ma-table-wrap">
              <table class="ma-table" cdkDropList cdkDropListLockAxis="y" [cdkDropListData]="section"
                [cdkDropListDisabled]="saving()" (cdkDropListDropped)="dropPage($event)">
                <colgroup>
                  <col class="col-handle" />
                  <col class="col-name" />
                  <col class="col-path" />
                  <col class="col-roles" />
                  <col class="col-state" />
                  <col class="col-actions" />
                </colgroup>
                <thead>
                  <tr>
                    <th scope="col" class="is-handle"><span class="visually-hidden">Mover</span></th>
                    <th scope="col">Menú</th>
                    <th scope="col">Ruta</th>
                    <th scope="col">Roles</th>
                    <th scope="col">Menú lateral</th>
                    <th scope="col" class="is-center">Acciones</th>
                  </tr>
                </thead>

                @for (row of section.pages; track row.page.id) {
                  <tbody class="ma-page" cdkDrag [cdkDragData]="row">
                    <tr class="ma-row" [class.is-hidden]="!row.page.isVisible">
                      <td class="is-handle">
                        <button type="button" class="ma-handle" cdkDragHandle title="Arrastrar para mover"
                          [attr.aria-label]="'Arrastrar ' + row.page.name">
                          <i class="fa-solid fa-grip-vertical" aria-hidden="true"></i>
                        </button>
                      </td>
                      <td>
                        <span class="ma-name">
                          <span class="ma-name__icon" aria-hidden="true"><i [class]="iconClass(row.page.icon)"></i></span>
                          <strong>{{ row.page.name }}</strong>
                        </span>
                      </td>
                      <td><code class="ma-path">{{ row.page.path }}</code></td>
                      <td>
                        <span class="ma-roles" [class.is-none]="row.page.rolesCount === 0">
                          {{ row.page.rolesCount === 0 ? 'Sin roles' : row.page.rolesCount + (row.page.rolesCount === 1 ? ' rol' : ' roles') }}
                        </span>
                      </td>
                      <td>
                        <span class="ma-state" [class.is-off]="!row.page.isVisible">
                          {{ row.page.isVisible ? 'Visible' : 'Oculto' }}
                        </span>
                      </td>
                      <td class="is-center">
                        <button type="button" class="ma-more" title="Opciones" #pageTrigger="cdkMenuTriggerFor"
                          [attr.aria-label]="'Opciones de ' + row.page.name" [cdkMenuTriggerFor]="pageMenu"
                          [cdkMenuTriggerData]="{ $implicit: row, section: section }" [cdkMenuPosition]="menuPosition"
                          (cdkMenuOpened)="closeMenuOnScroll(pageTrigger)">
                          <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                        </button>
                      </td>
                    </tr>

                    @for (fn of row.functions; track fn.id) {
                      <tr class="ma-row is-function" [class.is-hidden]="!fn.isVisible">
                        <td class="is-handle"></td>
                        <td>
                          <span class="ma-name">
                            <i class="fa-solid fa-turn-up fa-rotate-90 ma-name__branch" aria-hidden="true"></i>
                            <span class="ma-name__icon is-small" aria-hidden="true"><i [class]="iconClass(fn.icon)"></i></span>
                            <span>{{ fn.name }}</span>
                          </span>
                        </td>
                        <td><code class="ma-path">{{ fn.path }}</code></td>
                        <td>
                          <span class="ma-roles" [class.is-none]="fn.rolesCount === 0">
                            {{ fn.rolesCount === 0 ? 'Sin roles' : fn.rolesCount + (fn.rolesCount === 1 ? ' rol' : ' roles') }}
                          </span>
                        </td>
                        <td>
                          <span class="ma-state" [class.is-off]="!fn.isVisible">{{ fn.isVisible ? 'Visible' : 'Oculto' }}</span>
                        </td>
                        <td class="is-center">
                          <button type="button" class="ma-more" title="Opciones" #fnTrigger="cdkMenuTriggerFor"
                            [attr.aria-label]="'Opciones de ' + fn.name" [cdkMenuTriggerFor]="functionMenu"
                            [cdkMenuTriggerData]="{ $implicit: fn, row: row }" [cdkMenuPosition]="menuPosition"
                            (cdkMenuOpened)="closeMenuOnScroll(fnTrigger)">
                            <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                          </button>
                        </td>
                      </tr>
                    }

                    <div *cdkDragPreview class="ma-preview">
                      <i class="fa-solid fa-grip-vertical" aria-hidden="true"></i>
                      <i [class]="iconClass(row.page.icon)" aria-hidden="true"></i>
                      <strong>{{ row.page.name }}</strong>
                      @if (row.functions.length) {
                        <span>+{{ row.functions.length }}</span>
                      }
                    </div>
                  </tbody>
                } @empty {
                  <tbody class="ma-empty">
                    <tr>
                      <td colspan="6">
                        {{ section.group ? 'Este grupo está vacío: arrastra aquí una página o crea una nueva.' : 'No hay accesos directos. Arrastra aquí una página para sacarla de su grupo.' }}
                      </td>
                    </tr>
                  </tbody>
                }
              </table>
            </div>
          </article>
        }
      </div>
    }
  </div>
</section>

<!-- ── Opciones (botón ⋯) ───────────────────────────────────────────── -->
<ng-template #groupMenu let-section>
  <div class="ma-menu" cdkMenu>
    <button type="button" class="ma-menu__item" cdkMenuItem (cdkMenuItemTriggered)="newPage(section.groupId)">
      <i class="fa-solid fa-plus" aria-hidden="true"></i> Agregar página
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem (cdkMenuItemTriggered)="editGroup(section.group)">
      <i class="fa-solid fa-pen" aria-hidden="true"></i> Editar grupo
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem [disabled]="saving() || isFirst(orderedGroups(), section.group)"
      (cdkMenuItemTriggered)="moveGroup(section.group, -1)">
      <i class="fa-solid fa-arrow-up" aria-hidden="true"></i> Subir grupo
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem [disabled]="saving() || isLast(orderedGroups(), section.group)"
      (cdkMenuItemTriggered)="moveGroup(section.group, 1)">
      <i class="fa-solid fa-arrow-down" aria-hidden="true"></i> Bajar grupo
    </button>
    <span class="ma-menu__divider" role="separator"></span>
    <button type="button" class="ma-menu__item is-danger" cdkMenuItem (cdkMenuItemTriggered)="askDeleteGroup(section)">
      <i class="fa-solid fa-trash" aria-hidden="true"></i> Eliminar grupo
    </button>
  </div>
</ng-template>

<ng-template #pageMenu let-row let-section="section">
  <div class="ma-menu" cdkMenu>
    <button type="button" class="ma-menu__item" cdkMenuItem (cdkMenuItemTriggered)="editMenu(row.page)">
      <i class="fa-solid fa-pen" aria-hidden="true"></i> Editar
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem (cdkMenuItemTriggered)="newFunction(row.page)">
      <i class="fa-solid fa-folder-tree" aria-hidden="true"></i> Agregar función
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem (cdkMenuItemTriggered)="toggleVisible(row.page)">
      <i class="fa-solid" [class.fa-eye-slash]="row.page.isVisible" [class.fa-eye]="!row.page.isVisible" aria-hidden="true"></i>
      {{ row.page.isVisible ? 'Ocultar del menú' : 'Mostrar en el menú' }}
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem [disabled]="saving() || isFirst(section.pages, row)"
      (cdkMenuItemTriggered)="movePage(section, row, -1)">
      <i class="fa-solid fa-arrow-up" aria-hidden="true"></i> Subir
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem [disabled]="saving() || isLast(section.pages, row)"
      (cdkMenuItemTriggered)="movePage(section, row, 1)">
      <i class="fa-solid fa-arrow-down" aria-hidden="true"></i> Bajar
    </button>
    @if (row.page.path !== 'menus-admin') {
      <span class="ma-menu__divider" role="separator"></span>
      <button type="button" class="ma-menu__item is-danger" cdkMenuItem
        (cdkMenuItemTriggered)="askDeleteMenu(row.page, row.functions.length)">
        <i class="fa-solid fa-trash" aria-hidden="true"></i> Eliminar
      </button>
    }
  </div>
</ng-template>

<ng-template #functionMenu let-fn let-row="row">
  <div class="ma-menu" cdkMenu>
    <button type="button" class="ma-menu__item" cdkMenuItem (cdkMenuItemTriggered)="editMenu(fn)">
      <i class="fa-solid fa-pen" aria-hidden="true"></i> Editar
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem (cdkMenuItemTriggered)="toggleVisible(fn)">
      <i class="fa-solid" [class.fa-eye-slash]="fn.isVisible" [class.fa-eye]="!fn.isVisible" aria-hidden="true"></i>
      {{ fn.isVisible ? 'Ocultar del menú' : 'Mostrar en el menú' }}
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem [disabled]="saving() || isFirst(row.functions, fn)"
      (cdkMenuItemTriggered)="moveFunction(row, fn, -1)">
      <i class="fa-solid fa-arrow-up" aria-hidden="true"></i> Subir
    </button>
    <button type="button" class="ma-menu__item" cdkMenuItem [disabled]="saving() || isLast(row.functions, fn)"
      (cdkMenuItemTriggered)="moveFunction(row, fn, 1)">
      <i class="fa-solid fa-arrow-down" aria-hidden="true"></i> Bajar
    </button>
    <span class="ma-menu__divider" role="separator"></span>
    <button type="button" class="ma-menu__item is-danger" cdkMenuItem (cdkMenuItemTriggered)="askDeleteMenu(fn, 0)">
      <i class="fa-solid fa-trash" aria-hidden="true"></i> Eliminar
    </button>
  </div>
</ng-template>

<!-- ── Ventanas ─────────────────────────────────────────────────────── -->
<app-menu-item-dialog [groups]="groups()" [menus]="menus()" (saved)="onSaved($event)" />
<app-menu-group-dialog [groups]="groups()" (saved)="onSaved($event)" />

@if (pendingDelete(); as pending) {
  <div class="ma-backdrop" (click)="closeDelete()"></div>
  <div class="ma-dialog" role="alertdialog" aria-modal="true" aria-labelledby="ma-delete-title">
    <header class="ma-dialog__head">
      <span class="ma-dialog__icon is-danger" aria-hidden="true"><i class="fa-solid fa-trash"></i></span>
      <div class="ma-dialog__heading">
        <span class="ma-dialog__eyebrow">{{ pending.kind === 'menu' ? 'Eliminar menú' : 'Eliminar grupo' }}</span>
        <h2 id="ma-delete-title" class="ma-dialog__title">{{ pending.name }}</h2>
      </div>
      <button type="button" class="ma-dialog__close" aria-label="Cerrar" (click)="closeDelete()">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i>
      </button>
    </header>

    <div class="ma-dialog__body">
      @if (pending.blockedReason) {
        <p class="ma-blocked"><i class="fa-solid fa-circle-info" aria-hidden="true"></i> {{ pending.blockedReason }}</p>
      } @else {
        <p>
          @if (pending.kind === 'menu') {
            Se quitará del menú lateral y de la lista de permisos. Esta acción no se puede deshacer.
          } @else {
            El grupo está vacío. Se quitará del menú lateral.
          }
        </p>
      }
      @if (deleteError()) {
        <div class="ma-alert" role="alert">{{ deleteError() }}</div>
      }
    </div>

    <footer class="ma-dialog__foot">
      <button type="button" class="ma-btn" [disabled]="deleting()" (click)="closeDelete()">
        {{ pending.blockedReason ? 'Entendido' : 'Cancelar' }}
      </button>
      @if (!pending.blockedReason) {
        <button type="button" class="ma-btn ma-btn--danger" [disabled]="deleting()" (click)="confirmDelete()">
          @if (deleting()) {
            <i class="fa-solid fa-spinner fa-spin" aria-hidden="true"></i> Eliminando…
          } @else {
            <i class="fa-solid fa-trash" aria-hidden="true"></i> Eliminar
          }
        </button>
      }
    </footer>
  </div>
}
```

#### 3.5.11 `features/menu-admin/presentation/menu-admin-board/menu-admin-board.component.scss`

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;
@use '../ui/menu-admin-ui' as ma;

:host {
  @include ma.host;
  display: block;
  max-width: 1200px;
  margin: 0 auto;
}

@include ma.buttons;
@include ma.form;
@include ma.dialog(30rem);

// ── Banner ───────────────────────────────────────────────────────────
.ma-banner {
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

.ma-stats {
  display: grid;
  grid-auto-columns: minmax(6.5rem, 1fr);
  grid-auto-flow: column;
  gap: 0.75rem;

  @media (max-width: 575.98px) {
    grid-auto-columns: minmax(0, 1fr);
    gap: 0.5rem;
  }
}

.ma-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.15rem;
  min-width: 0;
  padding: 0.9rem 1rem;
  border-radius: 18px;
  background: #fff;
  color: var(--pd-navy);
  box-shadow: 0 14px 30px rgb(8 18 48 / 0.28);

  i {
    color: var(--pd-gold-deep);
    font-size: 1.3rem;
  }

  strong {
    font-size: 1.7rem;
    font-weight: 800;
    line-height: 1.1;
    font-variant-numeric: tabular-nums;
  }

  span {
    color: var(--pd-muted);
    font-size: 0.76rem;
    font-weight: 600;
  }

  @media (max-width: 575.98px) {
    padding: 0.7rem 0.4rem;

    strong {
      font-size: 1.4rem;
    }
  }
}

// ── Panel blanco ─────────────────────────────────────────────────────
.ma-panel {
  position: relative;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1rem;
  margin-top: -1.5rem;
  padding: 1.15rem 1.25rem 1.4rem;
  border: 1px solid var(--pd-line);
  border-radius: var(--pd-radius);
  background: rgb(255 255 255 / 0.97);
  box-shadow: var(--pd-shadow);
}

.ma-tools {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.65rem;

  @media (max-width: 575.98px) {
    .ma-saving {
      flex: 1 1 100%;
      min-width: 0;
      text-align: left;
    }

    > .ma-btn {
      flex: 1 1 0;
    }
  }
}

.ma-hint {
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

.ma-saving {
  min-width: 6.5rem;
  color: var(--pd-muted);
  font-size: 0.78rem;
  font-weight: 700;
  text-align: right;

  .fa-circle-check {
    color: var(--pd-ok);
  }
}

.ma-sections {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

// ── Un bloque por grupo ──────────────────────────────────────────────
.ma-section {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;

  &__head {
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  &__icon {
    display: grid;
    flex: 0 0 2.4rem;
    place-items: center;
    width: 2.4rem;
    height: 2.4rem;
    border-radius: 12px;
    background: var(--pd-navy);
    color: var(--pd-gold);
  }

  &.is-direct &__icon {
    background: var(--pd-gold-soft);
    color: #7a5600;
  }

  &__title {
    flex: 1 1 auto;
    min-width: 0;

    h2 {
      margin: 0;
      color: var(--pd-navy);
      font-size: 1rem;
      font-weight: 800;
    }

    p {
      margin: 0;
      color: var(--pd-muted);
      font-size: 0.76rem;
    }
  }
}

// ── Tabla ────────────────────────────────────────────────────────────
.ma-table-wrap {
  overflow-x: auto;
  border: 1px solid var(--pd-line);
  border-radius: 16px;
  box-shadow: var(--pd-shadow-sm);
}

.ma-table {
  width: 100%;
  min-width: 54rem; // en pantallas angostas la tabla se desplaza de lado
  border-collapse: separate; // los bordes se mueven con las filas al arrastrar
  border-spacing: 0;
  table-layout: fixed; // todas las tablas con las mismas columnas
  font-size: 0.8rem;

  // "Menú" toma el espacio que sobra.
  .col-handle {
    width: 3rem;
  }

  .col-path {
    width: 15rem;
  }

  .col-roles {
    width: 7rem;
  }

  .col-state {
    width: 8.5rem;
  }

  .col-actions {
    width: 6rem;
  }

  th,
  td {
    padding: 0.6rem 0.5rem;
    text-align: left;
    vertical-align: middle;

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

  .is-handle {
    padding-left: 0.6rem;
  }

  .is-center {
    text-align: center;
  }
}

// Cada página (con sus funciones) es un <tbody> que se arrastra completo.
.ma-page {
  background: #fff;

  & + .ma-page > tr:first-child > td {
    border-top: 1px solid var(--pd-line);
  }

  &:hover {
    background: #fffdf3;
  }
}

.ma-row {
  &.is-function td {
    padding-top: 0.4rem;
    padding-bottom: 0.4rem;
    background: #fafbfe;
    font-size: 0.78rem;
  }

  &.is-hidden .ma-name {
    opacity: 0.55;
  }
}

.ma-handle {
  @include ma.focus-ring;
  display: inline-grid;
  place-items: center;
  width: 1.9rem;
  height: 2.1rem;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: var(--pd-muted);
  cursor: grab;
  touch-action: none;

  &:hover {
    background: var(--pd-gold-soft);
    color: var(--pd-navy);
  }
}

.ma-name {
  display: flex;
  align-items: center;
  gap: 0.55rem;
  min-width: 0;
  overflow-wrap: anywhere;

  strong {
    color: var(--pd-navy);
    font-weight: 700;
  }

  &__icon {
    display: grid;
    flex: 0 0 2rem;
    place-items: center;
    width: 2rem;
    height: 2rem;
    border-radius: 10px;
    background: var(--pd-gold-soft);
    color: #7a5600;

    &.is-small {
      flex-basis: 1.6rem;
      width: 1.6rem;
      height: 1.6rem;
      border-radius: 8px;
      font-size: 0.72rem;
    }
  }

  &__branch {
    margin-left: 0.7rem;
    color: #c3c9d8;
  }
}

.ma-path {
  padding: 0.15rem 0.45rem;
  border-radius: 6px;
  background: #f1f4fb;
  color: var(--pd-navy-2);
  font-size: 0.74rem;
  overflow-wrap: anywhere;
}

.ma-roles,
.ma-state {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.22rem 0.6rem;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 800;
  white-space: nowrap;
}

.ma-roles {
  background: #e9f1ff;
  color: #1d4ed8;

  &.is-none {
    background: #f3f4f6;
    color: var(--pd-muted);
  }
}

.ma-state {
  background: #e8f8ee;
  color: #15803d;

  &::before {
    content: '';
    width: 0.45rem;
    height: 0.45rem;
    border-radius: 50%;
    background: currentColor;
  }

  &.is-off {
    background: #f3f4f6;
    color: var(--pd-muted);
  }
}

.ma-empty td {
  padding: 1.1rem 1rem;
  color: var(--pd-muted);
  font-style: italic;
  text-align: center;
}

// Mientras se arrastra sobre un grupo vacío, el aviso se esconde.
.cdk-drop-list-dragging .ma-empty {
  display: none;
}

// ── Arrastrar y soltar ───────────────────────────────────────────────
.ma-page.cdk-drag-placeholder {
  opacity: 1;

  td {
    border-top: 2px dashed var(--pd-gold);
    border-bottom: 2px dashed var(--pd-gold);
    background: var(--pd-gold-soft);
    color: transparent;

    * {
      visibility: hidden;
    }
  }
}

.cdk-drop-list-dragging .ma-page:not(.cdk-drag-placeholder) {
  transition: transform 0.2s var(--pd-ease);
}

.ma-preview {
  @include ma.host;
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.7rem 1rem;
  border: 1px solid var(--pd-gold);
  border-radius: 14px;
  background: #fff;
  box-shadow: 0 18px 40px rgb(15 30 68 / 0.25);
  font-size: 0.85rem;
  cursor: grabbing;

  i {
    color: var(--pd-gold-deep);
  }

  strong {
    color: var(--pd-navy);
  }

  span {
    padding: 0.1rem 0.45rem;
    border-radius: 999px;
    background: var(--pd-gold-soft);
    color: #7a5600;
    font-size: 0.7rem;
    font-weight: 800;
  }
}

// ── Botón ⋯ y su menú ────────────────────────────────────────────────
.ma-more {
  @include ma.focus-ring;
  display: inline-grid;
  flex: 0 0 auto;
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
.ma-menu {
  @include ma.host;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  min-width: 12.5rem;
  padding: 0.4rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: var(--pd-surface);
  box-shadow: 0 18px 40px rgb(15 30 68 / 0.22);
  animation: ma-menu-in 0.16s var(--pd-ease) both;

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

    &:hover:not(:disabled),
    &:focus-visible {
      background: var(--pd-gold-soft);
      outline: none;
    }

    &:disabled {
      opacity: 0.4;
      cursor: not-allowed;
    }

    &.is-danger {
      color: #b91c1c;

      i {
        color: #b91c1c;
      }

      &:hover,
      &:focus-visible {
        background: #fef2f2;
      }
    }
  }

  &__divider {
    height: 1px;
    margin: 0.2rem 0.4rem;
    background: var(--pd-line);
  }
}

// ── Estados ──────────────────────────────────────────────────────────
.ma-error {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.75rem 1rem;
  border-radius: var(--pd-radius-sm);
  background: #fef2f2;
  color: #b91c1c;
}

.ma-skeleton {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;

  span {
    display: block;
    height: 6rem;
    border-radius: 16px;
    background: linear-gradient(90deg, #eef2fa 25%, #f8faff 50%, #eef2fa 75%);
    background-size: 200% 100%;
    animation: ma-shimmer 1.2s linear infinite;
  }
}

.ma-blocked {
  display: flex;
  gap: 0.5rem;
  padding: 0.75rem 0.9rem;
  border-radius: var(--pd-radius-sm);
  background: var(--pd-gold-soft);
  color: #6b4b00;
  font-size: 0.85rem;
}

@keyframes ma-menu-in {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
}

@keyframes ma-shimmer {
  to {
    background-position: -200% 0;
  }
}

@include pd.pd-reduced-motion {
  .ma-skeleton span,
  .ma-menu {
    animation: none;
  }

  .cdk-drop-list-dragging .ma-page:not(.cdk-drag-placeholder) {
    transition: none;
  }
}
```

#### 3.5.12 `features/menu-admin/presentation/menu-item-dialog/menu-item-dialog.component.ts`

Crear o editar una página o una función. Arma la ruta con el nombre, sugiere rutas de Angular que aún no tienen menú y avisa si la ruta no existe en la aplicación.

```ts
import { Component, computed, EventEmitter, HostListener, inject, input, Output, signal } from '@angular/core';
import { Router } from '@angular/router';
import { MenuAdminFacade } from '@features/menu-admin/application/menu-admin.fecade';
import { MenuGroupItem, MenuItem, SaveMenuItem } from '@features/menu-admin/domain/menu-admin.models';
import { menuIconClass } from '@shared/entities/general/menu-permissions-service';
import {
  ICON_PATTERN, MAX_ICON_LENGTH, MAX_NAME_LENGTH, MAX_PATH_LENGTH, normalizePath, PATH_SEGMENT, slugify, SUGGESTED_ICONS,
} from '../ui/menu-admin-visuals';

type MenuKind = 'page' | 'function';

interface FormErrors {
  name?: string;
  path?: string;
  parent?: string;
  icon?: string;
}

/** Crear o editar una página o una función (pestaña) del menú. */
@Component({
  selector: 'app-menu-item-dialog',
  templateUrl: './menu-item-dialog.component.html',
  styleUrls: ['./menu-item-dialog.component.scss'],
})
export class MenuItemDialogComponent {
  private readonly facade = inject(MenuAdminFacade);
  private readonly router = inject(Router);

  readonly groups = input<MenuGroupItem[]>([]);
  readonly menus = input<MenuItem[]>([]);
  @Output() saved = new EventEmitter<string>();

  readonly suggestedIcons = SUGGESTED_ICONS;
  readonly iconClass = menuIconClass;
  readonly maxName = MAX_NAME_LENGTH;
  readonly maxPath = MAX_PATH_LENGTH;
  readonly maxIcon = MAX_ICON_LENGTH;

  isOpen = signal(false);
  editing = signal<MenuItem | null>(null);
  kind = signal<MenuKind>('page');
  name = signal('');
  path = signal('');
  icon = signal('fa-solid fa-star');
  groupId = signal<number | null>(null);
  parentId = signal<number | null>(null);
  isVisible = signal(true);
  submitted = signal(false);
  saving = signal(false);
  serverError = signal('');

  /** Mientras no escriba la ruta a mano, se arma sola con el nombre. */
  private pathEdited = false;

  readonly sortedGroups = computed(() =>
    [...this.groups()].sort((a, b) => a.sortOrder - b.sortOrder || a.name.localeCompare(b.name, 'es')));

  readonly pages = computed(() =>
    this.menus()
      .filter(menu => menu.parentId === null)
      .sort((a, b) => a.name.localeCompare(b.name, 'es')));

  readonly parentPage = computed(() => this.menus().find(menu => menu.id === this.parentId()) ?? null);

  /** Rutas de primer nivel que existen en Angular (app.routes.ts). */
  private readonly appRoutes = new Set(
    this.router.config
      .map(route => normalizePath(route.path ?? ''))
      .filter(path => path && !path.includes(':') && !path.includes('*')));

  /** Rutas de Angular que todavía no tienen menú: se sugieren al crear una página. */
  readonly freeRoutes = computed(() => {
    const used = new Set(this.menus().map(menu => normalizePath(menu.path)));
    return [...this.appRoutes].filter(route => !route.includes('/') && !used.has(route)).sort();
  });

  readonly title = computed(() => {
    const what = this.kind() === 'page' ? 'página' : 'función';
    return this.editing() ? `Editar ${what}` : `Nueva ${what}`;
  });

  readonly errors = computed<FormErrors>(() => {
    const errors: FormErrors = {};
    const name = this.name().trim();
    const icon = this.icon().trim();

    if (!name) errors.name = 'Escribe el nombre.';
    else if (name.length > MAX_NAME_LENGTH) errors.name = `Máximo ${MAX_NAME_LENGTH} caracteres.`;

    if (!ICON_PATTERN.test(icon) || icon.length > MAX_ICON_LENGTH) {
      errors.icon = 'Elige un ícono de la lista o escribe uno como fa-solid fa-star.';
    }

    if (!this.editing()) {
      const pathError = this.pathError();
      if (pathError) errors.path = pathError;
      if (this.kind() === 'function' && !this.parentPage()) errors.parent = 'Elige la página.';
    }

    return errors;
  });

  readonly isValid = computed(() => Object.keys(this.errors()).length === 0);

  /** Aviso (no bloquea): la ruta no existe todavía en Angular. */
  readonly routeWarning = computed(() => {
    const path = normalizePath(this.path());
    return !this.editing() && this.kind() === 'page' && !this.errors().path && !this.appRoutes.has(path)
      ? 'Esta ruta no existe todavía en la aplicación: el menú no abrirá nada hasta que se publique su pantalla.'
      : '';
  });

  openCreatePage(groupId: number | null = null): void {
    this.reset(null);
    this.kind.set('page');
    this.groupId.set(groupId);
    this.isOpen.set(true);
  }

  openCreateFunction(parent: MenuItem): void {
    this.reset(null);
    this.kind.set('function');
    this.parentId.set(parent.id);
    this.path.set(`${normalizePath(parent.path)}/`);
    this.icon.set('fa-solid fa-circle-dot');
    this.isOpen.set(true);
  }

  openEdit(menu: MenuItem): void {
    this.reset(menu);
    this.kind.set(menu.parentId === null ? 'page' : 'function');
    this.name.set(menu.name);
    this.path.set(menu.path);
    this.icon.set(menu.icon);
    this.groupId.set(menu.groupId);
    this.parentId.set(menu.parentId);
    this.isVisible.set(menu.isVisible);
    this.isOpen.set(true);
  }

  close(): void {
    if (!this.saving()) this.isOpen.set(false);
  }

  @HostListener('document:keydown.escape')
  onEscape(): void {
    if (this.isOpen()) this.close();
  }

  setKind(kind: MenuKind): void {
    this.kind.set(kind);
    if (kind === 'function' && !this.parentId() && this.pages().length) this.parentId.set(this.pages()[0].id);
    this.suggestPath();
  }

  onName(value: string): void {
    this.name.set(value);
    this.suggestPath();
  }

  onPath(value: string): void {
    this.pathEdited = true;
    this.path.set(value);
  }

  onGroup(value: string): void {
    this.groupId.set(value ? Number(value) : null);
  }

  onParent(value: string): void {
    this.parentId.set(value ? Number(value) : null);
    this.suggestPath();
  }

  async save(): Promise<void> {
    this.submitted.set(true);
    this.serverError.set('');
    if (!this.isValid() || this.saving()) return;

    const editing = this.editing();
    const dto: SaveMenuItem = {
      name: this.name().trim(),
      path: normalizePath(this.path()),
      icon: this.icon().trim(),
      groupId: this.kind() === 'page' ? this.groupId() : null,
      parentId: this.kind() === 'function' ? this.parentId() : null,
      isVisible: this.isVisible(),
    };

    this.saving.set(true);
    const result = editing ? await this.facade.updateMenu(editing.id, dto) : await this.facade.createMenu(dto);
    this.saving.set(false);

    if (result.hasError) {
      this.serverError.set(result.errors.join(' '));
      return;
    }

    this.isOpen.set(false);
    this.saved.emit(result.response ?? '');
  }

  private pathError(): string {
    const path = normalizePath(this.path());

    if (!path) return 'Escribe la ruta.';
    if (path.length > MAX_PATH_LENGTH) return `Máximo ${MAX_PATH_LENGTH} caracteres.`;

    if (this.kind() === 'page') {
      if (path.includes('/')) return 'Una página no lleva "/". Para una pestaña, crea una función.';
      if (!PATH_SEGMENT.test(path)) return 'Solo minúsculas, números y guiones. Ejemplo: mis-reportes.';
    } else {
      const parent = this.parentPage();
      if (!parent) return '';
      const prefix = `${normalizePath(parent.path)}/`;
      if (!path.startsWith(prefix)) return `Debe empezar por "${prefix}".`;
      if (!PATH_SEGMENT.test(path.slice(prefix.length))) {
        return `Después de "${prefix}": solo minúsculas, números y guiones.`;
      }
    }

    return this.menus().some(menu => normalizePath(menu.path) === path) ? 'Ya existe un menú con esta ruta.' : '';
  }

  private suggestPath(): void {
    if (this.editing() || this.pathEdited) return;
    const slug = slugify(this.name());
    const parent = this.parentPage();
    this.path.set(this.kind() === 'function' && parent ? `${normalizePath(parent.path)}/${slug}` : slug);
  }

  private reset(menu: MenuItem | null): void {
    this.editing.set(menu);
    this.name.set('');
    this.path.set('');
    this.icon.set('fa-solid fa-star');
    this.groupId.set(null);
    this.parentId.set(null);
    this.isVisible.set(true);
    this.submitted.set(false);
    this.saving.set(false);
    this.serverError.set('');
    this.pathEdited = false;
  }
}
```

#### 3.5.13 `features/menu-admin/presentation/menu-item-dialog/menu-item-dialog.component.html`

```html
@if (isOpen()) {
  <div class="ma-backdrop" (click)="close()"></div>

  <form class="ma-dialog" role="dialog" aria-modal="true" aria-labelledby="ma-item-title" novalidate
    (submit)="$event.preventDefault(); save()">
    <header class="ma-dialog__head">
      <span class="ma-dialog__icon" aria-hidden="true"><i [class]="iconClass(icon()) || 'fa-solid fa-star'"></i></span>
      <div class="ma-dialog__heading">
        <span class="ma-dialog__eyebrow">Menús</span>
        <h2 id="ma-item-title" class="ma-dialog__title">{{ title() }}</h2>
      </div>
      <button type="button" class="ma-dialog__close" aria-label="Cerrar" (click)="close()">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i>
      </button>
    </header>

    <div class="ma-dialog__body">
      @if (!editing()) {
        <div class="ma-field">
          <span>¿Qué vas a crear?</span>
          <div class="ma-choice" role="group" aria-label="Tipo de menú">
            <button type="button" [class.is-active]="kind() === 'page'" [attr.aria-pressed]="kind() === 'page'" (click)="setKind('page')">
              <i class="fa-solid fa-window-maximize" aria-hidden="true"></i> Página
            </button>
            <button type="button" [class.is-active]="kind() === 'function'" [attr.aria-pressed]="kind() === 'function'"
              [disabled]="pages().length === 0" (click)="setKind('function')">
              <i class="fa-solid fa-folder-tree" aria-hidden="true"></i> Función (pestaña de una página)
            </button>
          </div>
        </div>
      }

      <label class="ma-field" [class.is-invalid]="submitted() && errors().name">
        <span>Nombre en el menú</span>
        <input type="text" [maxLength]="maxName" placeholder="Ej.: Mis reportes" [value]="name()"
          (input)="onName($any($event.target).value)" />
        @if (submitted() && errors().name) {
          <small class="ma-field__error">{{ errors().name }}</small>
        }
      </label>

      @if (kind() === 'function') {
        @if (editing()) {
          <div class="ma-field">
            <span>Página</span>
            <div class="ma-fixed"><i class="fa-solid fa-window-maximize" aria-hidden="true"></i> {{ parentPage()?.name }}</div>
          </div>
        } @else {
          <label class="ma-field" [class.is-invalid]="submitted() && errors().parent">
            <span>Página donde aparece</span>
            <select (change)="onParent($any($event.target).value)">
              @for (page of pages(); track page.id) {
                <option [value]="page.id" [selected]="page.id === parentId()">{{ page.name }} ({{ page.path }})</option>
              }
            </select>
            @if (submitted() && errors().parent) {
              <small class="ma-field__error">{{ errors().parent }}</small>
            }
            <small>La función queda en el mismo grupo de su página y se abre como <code>/página?tab=función</code>.</small>
          </label>
        }
      } @else {
        <label class="ma-field">
          <span>Grupo del menú lateral</span>
          <select (change)="onGroup($any($event.target).value)">
            <option value="" [selected]="groupId() === null">Sin grupo (acceso directo)</option>
            @for (group of sortedGroups(); track group.id) {
              <option [value]="group.id" [selected]="group.id === groupId()">{{ group.name }}</option>
            }
          </select>
        </label>
      }

      @if (editing()) {
        <div class="ma-field">
          <span>Ruta</span>
          <div class="ma-fixed"><i class="fa-solid fa-lock" aria-hidden="true"></i> <code>{{ path() }}</code></div>
          <small>La ruta no se cambia: los permisos de los roles dependen de ella.</small>
        </div>
      } @else {
        <label class="ma-field" [class.is-invalid]="submitted() && errors().path">
          <span>Ruta</span>
          <input type="text" [maxLength]="maxPath" autocomplete="off" spellcheck="false"
            [attr.list]="kind() === 'page' ? 'ma-free-routes' : null"
            [placeholder]="kind() === 'page' ? 'mis-reportes' : (parentPage()?.path ?? 'pagina') + '/mi-funcion'"
            [value]="path()" (input)="onPath($any($event.target).value)" />
          @if (submitted() && errors().path) {
            <small class="ma-field__error">{{ errors().path }}</small>
          } @else if (routeWarning()) {
            <small class="ma-field__warn">{{ routeWarning() }}</small>
          }
          <small>Debe ser la misma ruta de la pantalla en Angular. Después no se puede cambiar.</small>
          <datalist id="ma-free-routes">
            @for (route of freeRoutes(); track route) {
              <option [value]="route"></option>
            }
          </datalist>
        </label>
      }

      <div class="ma-field" [class.is-invalid]="submitted() && errors().icon">
        <span>Ícono</span>
        <div class="ma-field__icon">
          <span class="ma-icon-preview" aria-hidden="true"><i [class]="iconClass(icon())"></i></span>
          <input type="text" aria-label="Clase del ícono" [maxLength]="maxIcon" spellcheck="false" placeholder="fa-solid fa-star"
            [value]="icon()" (input)="icon.set($any($event.target).value)" />
        </div>
        <div class="ma-icons" role="group" aria-label="Íconos sugeridos">
          @for (option of suggestedIcons; track option) {
            <button type="button" [class.is-active]="option === icon()" [title]="option" [attr.aria-label]="option"
              (click)="icon.set(option)">
              <i [class]="option" aria-hidden="true"></i>
            </button>
          }
        </div>
        @if (submitted() && errors().icon) {
          <small class="ma-field__error">{{ errors().icon }}</small>
        }
        <small>Cualquier ícono gratuito de Font Awesome: fa-solid fa-nombre.</small>
      </div>

      <label class="ma-check">
        <input type="checkbox" [checked]="isVisible()" (change)="isVisible.set($any($event.target).checked)" />
        <span>
          Mostrar en el menú lateral
          <small>Si lo desmarcas, el permiso sigue existiendo pero no se pinta en el menú.</small>
        </span>
      </label>

      @if (!editing()) {
        <small class="ma-note">
          <i class="fa-solid fa-circle-info" aria-hidden="true"></i>
          <span>Nadie lo verá hasta que le des acceso a un rol en <strong>Roles y permisos</strong>.</span>
        </small>
      }

      @if (serverError()) {
        <div class="ma-alert" role="alert">{{ serverError() }}</div>
      }
    </div>

    <footer class="ma-dialog__foot">
      <button type="button" class="ma-btn" [disabled]="saving()" (click)="close()">Cancelar</button>
      <button type="submit" class="ma-btn ma-btn--gold" [disabled]="saving()">
        @if (saving()) {
          <i class="fa-solid fa-spinner fa-spin" aria-hidden="true"></i> Guardando…
        } @else {
          <i class="fa-solid fa-check" aria-hidden="true"></i> Guardar
        }
      </button>
    </footer>
  </form>
}
```

#### 3.5.14 `features/menu-admin/presentation/menu-item-dialog/menu-item-dialog.component.scss`

```scss
@use '../ui/menu-admin-ui' as ma;

:host {
  @include ma.host;
}

@include ma.buttons;
@include ma.form;
@include ma.dialog(36rem);

.ma-note {
  display: flex;
  align-items: baseline;
  gap: 0.45rem;
  padding: 0.65rem 0.85rem;
  border-radius: var(--pd-radius-sm);
  background: var(--pd-gold-soft);
  color: #6b4b00;
  font-size: 0.78rem;
}

code {
  color: var(--pd-navy-2);
}
```

#### 3.5.15 `features/menu-admin/presentation/menu-group-dialog/menu-group-dialog.component.ts`

```ts
import { Component, computed, EventEmitter, HostListener, inject, input, Output, signal } from '@angular/core';
import { MenuAdminFacade } from '@features/menu-admin/application/menu-admin.fecade';
import { MenuGroupItem } from '@features/menu-admin/domain/menu-admin.models';
import { menuIconClass } from '@shared/entities/general/menu-permissions-service';
import { ICON_PATTERN, MAX_ICON_LENGTH, MAX_NAME_LENGTH, sameText, SUGGESTED_ICONS } from '../ui/menu-admin-visuals';

/** Crear o editar un grupo del menú lateral. */
@Component({
  selector: 'app-menu-group-dialog',
  templateUrl: './menu-group-dialog.component.html',
  styleUrls: ['./menu-group-dialog.component.scss'],
})
export class MenuGroupDialogComponent {
  private readonly facade = inject(MenuAdminFacade);

  readonly groups = input<MenuGroupItem[]>([]);
  @Output() saved = new EventEmitter<string>();

  readonly suggestedIcons = SUGGESTED_ICONS;
  readonly iconClass = menuIconClass;
  readonly maxName = MAX_NAME_LENGTH;
  readonly maxIcon = MAX_ICON_LENGTH;

  isOpen = signal(false);
  editing = signal<MenuGroupItem | null>(null);
  name = signal('');
  icon = signal('fa-solid fa-folder-open');
  submitted = signal(false);
  saving = signal(false);
  serverError = signal('');

  readonly errors = computed(() => {
    const errors: { name?: string; icon?: string } = {};
    const name = this.name().trim();
    const icon = this.icon().trim();
    const editingId = this.editing()?.id;

    if (!name) errors.name = 'Escribe el nombre del grupo.';
    else if (name.length > MAX_NAME_LENGTH) errors.name = `Máximo ${MAX_NAME_LENGTH} caracteres.`;
    else if (this.groups().some(group => group.id !== editingId && sameText(group.name, name))) {
      errors.name = 'Ya existe un grupo con ese nombre.';
    }

    if (!ICON_PATTERN.test(icon) || icon.length > MAX_ICON_LENGTH) {
      errors.icon = 'Elige un ícono de la lista o escribe uno como fa-solid fa-star.';
    }

    return errors;
  });

  openCreate(): void {
    this.reset(null);
    this.isOpen.set(true);
  }

  openEdit(group: MenuGroupItem): void {
    this.reset(group);
    this.name.set(group.name);
    this.icon.set(group.icon);
    this.isOpen.set(true);
  }

  close(): void {
    if (!this.saving()) this.isOpen.set(false);
  }

  @HostListener('document:keydown.escape')
  onEscape(): void {
    if (this.isOpen()) this.close();
  }

  async save(): Promise<void> {
    this.submitted.set(true);
    this.serverError.set('');
    if (Object.keys(this.errors()).length > 0 || this.saving()) return;

    const dto = { name: this.name().trim(), icon: this.icon().trim() };
    const editing = this.editing();

    this.saving.set(true);
    const result = editing ? await this.facade.updateGroup(editing.id, dto) : await this.facade.createGroup(dto);
    this.saving.set(false);

    if (result.hasError) {
      this.serverError.set(result.errors.join(' '));
      return;
    }

    this.isOpen.set(false);
    this.saved.emit(result.response ?? '');
  }

  private reset(group: MenuGroupItem | null): void {
    this.editing.set(group);
    this.name.set('');
    this.icon.set('fa-solid fa-folder-open');
    this.submitted.set(false);
    this.saving.set(false);
    this.serverError.set('');
  }
}
```

#### 3.5.16 `features/menu-admin/presentation/menu-group-dialog/menu-group-dialog.component.html`

```html
@if (isOpen()) {
  <div class="ma-backdrop" (click)="close()"></div>

  <form class="ma-dialog" role="dialog" aria-modal="true" aria-labelledby="ma-group-title" novalidate
    (submit)="$event.preventDefault(); save()">
    <header class="ma-dialog__head">
      <span class="ma-dialog__icon" aria-hidden="true"><i [class]="iconClass(icon())"></i></span>
      <div class="ma-dialog__heading">
        <span class="ma-dialog__eyebrow">Menús</span>
        <h2 id="ma-group-title" class="ma-dialog__title">{{ editing() ? 'Editar grupo' : 'Nuevo grupo' }}</h2>
      </div>
      <button type="button" class="ma-dialog__close" aria-label="Cerrar" (click)="close()">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i>
      </button>
    </header>

    <div class="ma-dialog__body">
      <label class="ma-field" [class.is-invalid]="submitted() && errors().name">
        <span>Nombre del grupo</span>
        <input type="text" [maxLength]="maxName" placeholder="Ej.: Reportes" [value]="name()"
          (input)="name.set($any($event.target).value)" />
        @if (submitted() && errors().name) {
          <small class="ma-field__error">{{ errors().name }}</small>
        }
        <small>Así se verá el encabezado en el menú lateral. Un grupo nuevo queda de último.</small>
      </label>

      <div class="ma-field" [class.is-invalid]="submitted() && errors().icon">
        <span>Ícono</span>
        <div class="ma-field__icon">
          <span class="ma-icon-preview" aria-hidden="true"><i [class]="iconClass(icon())"></i></span>
          <input type="text" aria-label="Clase del ícono" [maxLength]="maxIcon" spellcheck="false" placeholder="fa-solid fa-star"
            [value]="icon()" (input)="icon.set($any($event.target).value)" />
        </div>
        <div class="ma-icons" role="group" aria-label="Íconos sugeridos">
          @for (option of suggestedIcons; track option) {
            <button type="button" [class.is-active]="option === icon()" [title]="option" [attr.aria-label]="option"
              (click)="icon.set(option)">
              <i [class]="option" aria-hidden="true"></i>
            </button>
          }
        </div>
        @if (submitted() && errors().icon) {
          <small class="ma-field__error">{{ errors().icon }}</small>
        }
      </div>

      @if (serverError()) {
        <div class="ma-alert" role="alert">{{ serverError() }}</div>
      }
    </div>

    <footer class="ma-dialog__foot">
      <button type="button" class="ma-btn" [disabled]="saving()" (click)="close()">Cancelar</button>
      <button type="submit" class="ma-btn ma-btn--gold" [disabled]="saving()">
        @if (saving()) {
          <i class="fa-solid fa-spinner fa-spin" aria-hidden="true"></i> Guardando…
        } @else {
          <i class="fa-solid fa-check" aria-hidden="true"></i> Guardar
        }
      </button>
    </footer>
  </form>
}
```

#### 3.5.17 `features/menu-admin/presentation/menu-group-dialog/menu-group-dialog.component.scss`

```scss
@use '../ui/menu-admin-ui' as ma;

:host {
  @include ma.host;
}

@include ma.buttons;
@include ma.form;
@include ma.dialog(32rem);
```

### 3.6 `app.routes.ts`

Agregue esta ruta justo antes de la de `roles-permissions`. `permissionGuard` manda al inicio a quien no tenga la página **Menús**:

```ts
  {
    // Pantalla "Menús": solo para roles con el permiso menus-admin (SuperUsuario).
    path: 'menus-admin',
    canActivate: [permissionGuard],
    loadComponent: () =>
      import('@features/menu-admin/presentation/menu-admin-page/menu-admin-page.component').then(m => m.MenuAdminPageComponent)
  },
```

### 3.7 Probar

1. `ng build` sin errores.
2. Entre con un SuperUsuario: el sidebar se ve igual que antes y en **Administración** aparece **Menús**.
3. En **Menús**:
   - Arrastre una página dentro de su grupo y a otro grupo (también a un grupo vacío): el sidebar cambia sin recargar y junto a los botones dice **Guardado**.
   - **⋯ → Bajar** en una página, **⋯ → Subir grupo** en un grupo, **⋯ → Subir** en una función.
   - **Nuevo menú** sin datos → pide nombre y ruta. Con una ruta repetida → "Ya existe un menú con esta ruta".
   - Cree una página, luego **⋯ → Agregar función**: la ruta empieza sola por `<página>/`.
   - **⋯ → Eliminar** en una página con roles → explica que primero hay que quitarle el acceso.
4. Entre con un usuario sin la página Menús: `/menus-admin` lo devuelve al inicio.

---

## Notas

- **Un menú nuevo no se ve hasta darle acceso** a un rol en *Roles y permisos*. La pantalla lo recuerda al crear.
- **La ruta no se cambia** después de crear: los permisos de los roles y `[RequirePermission]` dependen de ella.
- **Crear el menú no crea la pantalla.** La ruta debe existir en `app.routes.ts`; si no existe, la ventana avisa (no bloquea).
- **Funciones:** se muestran debajo de su página y abren `/<página>?tab=<función>`, como hoy.
- **Admin recordatorios:** *Recordatorios*, *Grupos* y *Registro de correos* son hijas con pantalla propia; se ven debajo de su grupo y abren su ruta. El ítem repetido "Admin recordatorios" (que llevaba a una ruta inexistente) ya no se muestra, y las tres quedan en el orden que tenían en la base.
- Los demás usuarios ven los cambios al recargar o, como máximo, en 5 minutos (caché de permisos del frontend).
- Arrastrar funciona con mouse y táctil. Con teclado se usa **⋯ → Subir / Bajar**.

## Volver atrás (opcional)

Restaure los archivos con el commit anterior y, si quiere quitar también la base:

```sql
ALTER TABLE dbo.menu DROP CONSTRAINT fk_menu_menu_group;
ALTER TABLE dbo.menu DROP COLUMN id_menu_group;
ALTER TABLE dbo.menu DROP CONSTRAINT df_menu_is_visible;
ALTER TABLE dbo.menu DROP COLUMN is_visible;
DROP TABLE dbo.menu_group;
```

La página **Menús** y su permiso pueden quedarse: sin la ruta en Angular no se ven.
