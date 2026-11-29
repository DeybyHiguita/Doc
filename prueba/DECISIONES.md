# Registro de decisiones — DS-FS-20261119-53z1

Inicio: <hora> · Fin de la Parte 1: <hora> · Fin: <hora>

## Supuestos

| # | Supuesto | Por qué lo asumí | Qué cambiaría si es falso |
|---|---|---|---|
| S-01 | El plazo de 48 h se mide contra la salida programada (STD). | Es el horario publicado y no cambia con una demora. | Medir contra la ETD es una línea en `PlazoNotificacion`; AN4518 pasaría a `CONFIRMADA`. |
| S-02 | La notificación ocurre cuando el servidor la recibe. | El reloj de la tableta no es confiable. | Habría que enviar y validar la hora de captura. |
| S-03 | Exactamente 48 h está dentro del plazo. | El enunciado dice «al menos 48 horas». | Cambiar `>=` por `>`. |
| S-04 | Un vuelo se cierra solo con estado Salió, aunque la hora ya haya pasado. | Glosario 4.3. | Cerrar también por hora de salida. |
| S-05 | Un pasajero puede tener una solicitud por servicio en cada vuelo. | Puede necesitar dos apoyos distintos. | Quitar el servicio de la clave única. |
| S-06 | Un código identifica un solo vuelo, aunque AN8120 sea semanal. | El corte no maneja fechas de operación. | Agregar la fecha al vuelo y a la ruta. |
| S-07 | El apóstrofo ’ equivale a '; los nombres se normalizan y las observaciones no. | Las tabletas escriben ’ y 5.2 pide mostrar las observaciones tal cual. | Rechazar ’ o guardar los nombres sin normalizar. |
| S-08 | Los 200 caracteres se cuentan como en .NET y JavaScript (UTF-16). | Las dos capas cuentan igual. | Contar caracteres visibles en las dos. |
| S-09 | «No guardar de forma persistente» permite `sessionStorage` de la pestaña, con borrado y vencimiento. | Conserva lo digitado al recargar sin almacenamiento de larga vida. | Guardar solo en memoria (se pierde al recargar) o cifrar con una clave del servidor. |
| S-10 | Basta recuperar lo digitado cuando la página vuelve a cargar; no se abre sin red. | El corte no incluye *service worker*. | Agregar *service worker* para abrir la aplicación sin conexión. |
| S-11 | «Bearer .» del contrato es «Bearer &lt;token&gt;». | El texto está incompleto. | Ajustar el encabezado. |
| S-12 | HTTPS lo resuelve el despliegue; en local se usa HTTP. | El despliegue no hace parte del corte. | Configurar certificados. |

## Decisiones

### D-01 Backend en .NET 10
- **Tema:** stack
- **Contexto:** hay que construir desde cero una API con persistencia propia, en 120 minutos, y sustentarla después sin ayuda. .NET 11 salió el 10-11-2026, hace menos de tres semanas.
- **Alternativas consideradas:**
  - **.NET 11.** A favor: es la versión más reciente. En contra: es muy nueva y todavía no la conozco por completo; es de soporte estándar (STS, 2 años).
  - **.NET 10.** A favor: la conozco, es de soporte de largo plazo (LTS) y lleva un año publicada (11-11-2025). En contra: no incluye las novedades de .NET 11.
- **Decisión:** .NET 10.
- **Por qué:** .NET 11 es muy nueva y aún no la conozco completa. Prefiero entregar sobre una versión que puedo sustentar.
- **Consecuencias y trade-offs:** gano estabilidad y rapidez. Dejo por fuera las novedades de .NET 11. El plazo de soporte no decide la elección, porque ambas lo terminan el 14-11-2028.
- **Dónde se ve:** `global.json` y `TargetFramework` de los proyectos.

### D-02 Arquitectura hexagonal en la API
- **Tema:** arquitectura
- **Contexto:** el corte debe quedar listo para que otro desarrollador lo extienda. Más adelante se podría querer cambiar de base de datos y separar las integraciones; el sistema de mensajería de las aerolíneas usará el mismo `POST`.
- **Alternativas consideradas:**
  - **Capas tradicionales (API, servicios, datos).** A favor: conocida y rápida. En contra: las reglas suelen quedar atadas al ORM y cambiar de base cuesta más.
  - **Un solo proyecto por funcionalidad.** A favor: lo más rápido para dos endpoints. En contra: nada impide mezclar reglas, persistencia e integraciones.
  - **Hexagonal (puertos y adaptadores).** A favor: el dominio no depende de la base de datos ni del canal. En contra: más proyectos e interfaces para un corte pequeño.
- **Decisión:** arquitectura hexagonal.
- **Por qué:** permite cambiar la base de datos y agregar integraciones como adaptadores sin tocar las reglas.
- **Consecuencias y trade-offs:** reglas que se prueban sin base de datos y puntos claros para extender; más código de estructura.
- **Dónde se ve:** puertos en `Asistencia.Application/Puertos`; adaptadores en `Infrastructure` (salida) y `Api` (entrada).

### D-03 Frontend en Angular 22 con componentes standalone
- **Tema:** stack
- **Contexto:** una pantalla con formulario y lista, validación igual a la API, WCAG 2.2 AA y que conserve lo digitado.
- **Alternativas consideradas:**
  - **Angular 21.** A favor: más tiempo en uso. En contra: sin las novedades de la 22; su soporte activo terminó el 03-06-2026.
  - **Angular 22 con NgModules.** A favor: modelo clásico. En contra: más código repetitivo y no es el modelo recomendado hoy.
  - **Angular 22 standalone con sus funciones nuevas.** A favor: menos código, modelo actual, soporte activo hasta junio de 2027. En contra: funciones recientes, con menos experiencia acumulada.
- **Decisión:** Angular 22 standalone con las funciones estables nuevas.
- **Por qué:** quiero usar el modelo actual de Angular y aprovechar lo que trae esta versión.
- **Consecuencias y trade-offs:** código más simple; exige Node 22.22.3+ (o 24.15.0+) y TypeScript 6.0.
- **Dónde se ve:** `web/`: Signal Forms, `@Service`, detección de cambios *zoneless* y `OnPush` por defecto, señales y `@let`.

### D-04 Desarrollo en Windows
- **Tema:** operación
- **Contexto:** el corte se construye en 120 minutos y se entrega como repositorio Git con comandos para instalar, ejecutar y probar.
- **Alternativas consideradas:**
  - **macOS.** A favor: también sirve para .NET 10 y Angular 22. En contra: preparar el entorno en un segundo equipo.
  - **Windows.** A favor: allí tengo Visual Studio y VS Code. En contra: los comandos no deben depender de un solo sistema.
- **Decisión:** Windows.
- **Por qué:** es el equipo en el que programo y tengo las herramientas.
- **Consecuencias y trade-offs:** hubo que instalar .NET 10. Los comandos usan `dotnet` y `npm`, que funcionan en cualquier sistema.
- **Dónde se ve:** `README.md` y `package.json` raíz.

### D-05 SQLite con EF Core 10
- **Tema:** datos
- **Contexto:** «persistencia propia», ejecución sencilla para quien evalúa y una regla anti duplicados real.
- **Alternativas consideradas:**
  - **SQL Server.** A favor: robusto y concurrente. En contra: instalarlo o usar Docker para evaluar.
  - **EF InMemory.** A favor: rápido. En contra: no persiste ni aplica índices únicos.
  - **SQLite.** A favor: un archivo, sin instalar nada, índices únicos reales. En contra: un solo escritor, no ordena `DateTimeOffset`, no sirve para varias instancias.
- **Decisión:** SQLite con migraciones de EF Core; instantes guardados en UTC como número.
- **Por qué:** se ejecuta con un comando y la carga declarada es pequeña (14 tabletas).
- **Consecuencias y trade-offs:** para varias instancias hay que pasar a un servidor de base de datos y generar sus migraciones.
- **Dónde se ve:** `Infrastructure/Persistencia`.

### D-06 Cuatro proyectos más uno de pruebas
- **Tema:** arquitectura
- **Contexto:** que la hexagonal se cumpla y no solo se declare.
- **Alternativas consideradas:**
  - **Carpetas en un proyecto.** A favor: rápido. En contra: nada impide que el dominio use EF o HTTP.
  - **Domain, Application, Infrastructure, Api.** A favor: las referencias hacen cumplir las dependencias. En contra: más archivos.
- **Decisión:** cuatro proyectos; Api → Application e Infrastructure; Infrastructure → Application → Domain.
- **Por qué:** el compilador verifica la regla de dependencias.
- **Consecuencias y trade-offs:** más ceremonia; el dominio queda sin paquetes.
- **Dónde se ve:** archivos `.csproj`.

### D-07 Minimal APIs
- **Tema:** diseño
- **Contexto:** dos endpoints y errores con una forma propia `{codigo, mensaje, campos}`.
- **Alternativas consideradas:**
  - **Controladores.** A favor: estructura conocida. En contra: más ceremonia y cambiar la respuesta automática de errores.
  - **Minimal APIs.** A favor: poco código y control directo. En contra: hay que leer el cuerpo a mano para dar forma a los JSON ilegibles.
- **Decisión:** Minimal APIs leyendo el cuerpo en el endpoint.
- **Por qué:** todos los errores salen con la forma del contrato desde un solo lugar.
- **Consecuencias y trade-offs:** un JSON ilegible se responde antes de revisar el vuelo.
- **Dónde se ve:** `Api/Endpoints/SolicitudesEndpoints.cs`.

### D-08 Anti duplicados por clave natural
- **Tema:** patrón
- **Contexto:** no registrar dos veces al pulsar Guardar de nuevo, por un corte de red o por la mensajería, que reenvía a los 10 s.
- **Alternativas consideradas:**
  - **Solo encabezado `Idempotency-Key`.** A favor: estándar. En contra: la mensajería no tiene por qué enviarlo.
  - **Consultar antes de insertar.** A favor: simple. En contra: dos peticiones simultáneas pasan ambas.
  - **Índice único (vuelo, tipo y número de documento, servicio).** A favor: protege cualquier canal, también en paralelo. En contra: una corrección del mismo servicio no crea otra.
- **Decisión:** índice único; reenvío idéntico responde 201 con la original; si los datos difieren, 409 `SOLICITUD_DUPLICADA` (extensión del contrato).
- **Por qué:** funciona sin que el cliente colabore y no pierde cambios en silencio.
- **Consecuencias y trade-offs:** la cancelación (Parte 3) deberá excluir las canceladas del índice.
- **Dónde se ve:** `Configuraciones.cs`, `RegistrarSolicitud.cs`, prueba de 10 envíos simultáneos.

### D-09 Orden de las comprobaciones y códigos de error
- **Tema:** diseño
- **Contexto:** varios errores pueden aplicar a la vez; el contrato no define códigos para 401, 409 ni 500.
- **Alternativas consideradas:**
  - **Validar datos primero.** A favor: respuesta rápida. En contra: revela detalles a quien no tiene permiso.
  - **Permisos primero y reenvío antes del cierre.** A favor: seguro y coherente: lo ya registrado sigue respondiendo bien tras la salida. En contra: más pasos.
- **Decisión:** 401 → 403 rol → 404 → 403 aerolínea → 400 → reenvío (201/409) → 422 → guardar. Extensiones: `NO_AUTENTICADO`, `SOLICITUD_DUPLICADA`, `ERROR_INTERNO` y 413 para cuerpos de más de 16 KB.
- **Por qué:** nadie sin permiso recibe información y un reenvío tardío no se pierde.
- **Consecuencias y trade-offs:** quien extienda debe respetar el orden.
- **Dónde se ve:** `RegistrarSolicitud.cs`, `RespuestasError.cs`.

### D-10 Reglas propias en cada capa, comprobadas con los mismos casos
- **Tema:** diseño
- **Contexto:** «la validación de cada campo es la misma en el formulario y en la API».
- **Alternativas consideradas:**
  - **DataAnnotations / validación integrada de .NET 10.** A favor: poco código. En contra: reglas que dependen del tipo de documento y solo descubre tipos del proyecto donde se registra.
  - **Biblioteca (FluentValidation).** A favor: expresiva. En contra: otra dependencia y no resuelve el cliente.
  - **Función de reglas en cada capa + archivo de casos compartido.** A favor: demuestra la coherencia con pruebas. En contra: las reglas están escritas dos veces.
- **Decisión:** función propia en C# y en TypeScript, probadas con `contratos/casos-validacion.json` (28 casos).
- **Por qué:** si una capa cambia sola, una prueba falla.
- **Consecuencias y trade-offs:** toda regla nueva se agrega en dos sitios y en el archivo.
- **Dónde se ve:** `ValidadorSolicitud.cs`, `web/src/app/validacion.ts`.

### D-11 Autenticación simulada con tokens fijos
- **Tema:** seguridad
- **Contexto:** dos usuarios (agente AN y coordinador); la autenticación real no hace parte del corte.
- **Alternativas consideradas:**
  - **Middleware propio.** A favor: directo. En contra: fuera del sistema de autorización.
  - **JWT local.** A favor: cercano a producción. En contra: más código y claves sin necesidad.
  - **`AuthenticationHandler` propio.** A favor: usa políticas y roles estándar; se reemplaza sin tocar casos de uso. En contra: no hay expiración.
- **Decisión:** handler propio, tokens solo en `appsettings.Development.json`, comparación en tiempo constante; toda ruta exige usuario; la aerolínea se aplica en los casos de uso.
- **Por qué:** mínimo, seguro y reemplazable.
- **Consecuencias y trade-offs:** fuera de desarrollo nadie entra (401).
- **Dónde se ve:** `Api/Seguridad/TokenFijoHandler.cs`, `Usuario.cs`.

### D-12 Protección de datos personales en el servidor
- **Tema:** seguridad
- **Contexto:** nombres, documento y observaciones (pueden tener datos de salud): no van en la URL ni en registros; el documento se entrega enmascarado.
- **Alternativas consideradas:**
  - **Cifrar campos en reposo.** A favor: protege la base. En contra: gestión de claves y complica el índice único.
  - **Controles de salida y registros.** A favor: cumple lo pedido con pruebas. En contra: la base queda en claro.
- **Decisión:** documento enmascarado al salir, registros sin datos del pasajero (con prueba), `ToString` sin datos, `Cache-Control: no-store`, errores sin valores recibidos. Sin cifrado en reposo.
- **Por qué:** cubre los requisitos dentro del tiempo; el cifrado queda como riesgo declarado.
- **Consecuencias y trade-offs:** proteger el archivo de base depende del despliegue.
- **Dónde se ve:** `ReglasPasajero.EnmascararDocumento`, `Program.cs`, `PrivacidadTests.cs`.

### D-13 Consulta completa y ligera, comprimida
- **Tema:** rendimiento
- **Contexto:** p95 ≤ 300 ms con 412 solicitudes y 14 tabletas cada 5 s; el piloto enviaba 1,9 MB por consulta (línea 30).
- **Alternativas consideradas:**
  - **Paginación.** A favor: respuestas pequeñas. En contra: cambia el contrato.
  - **ETag/304.** A favor: evita reenviar sin cambios. En contra: complejidad; con `no-store` hay que manejarlo a mano.
  - **Lista completa con solo los campos del contrato y Brotli.** A favor: simple; 134 KB → 20 KB. En contra: se envía aunque no cambie.
- **Decisión:** lista completa, consulta indexada sin seguimiento y compresión.
- **Por qué:** la medición queda muy por debajo del límite.
- **Consecuencias y trade-offs:** con miles de solicitudes habría que paginar o usar ETag.
- **Dónde se ve:** `SolicitudRepositorio.cs`, `Program.cs`.

### D-14 Escrituras en fila
- **Tema:** rendimiento
- **Contexto:** SQLite admite un solo escritor; p95 de registro ≤ 400 ms.
- **Alternativas consideradas:**
  - **Dejar que las escrituras compitan.** A favor: sin código. En contra: con 14 registros simultáneos se midió p95 de 157–306 ms con picos de 1 s (reintentos del proveedor).
  - **Turno de escritura en el adaptador.** A favor: en la misma prueba, p95 de 21–53 ms. En contra: vale para una sola instancia.
- **Decisión:** un semáforo alrededor del guardado.
- **Por qué:** lo decidió la medición (hecha durante el desarrollo con un asistente de IA; se repite quitando las dos líneas del semáforo). No bajé la durabilidad (`synchronous=NORMAL`) porque perder un registro confirmado es justo el problema del negocio.
- **Consecuencias y trade-offs:** con disco lento y 14 registros sin pausa se llegó a p95 750 ms: riesgo para `RIESGOS.md`.
- **Dónde se ve:** `TurnoDeEscritura.cs`.

### D-15 Pruebas del servidor y medición dentro de `dotnet test`
- **Tema:** pruebas
- **Contexto:** pruebas con un solo comando y medición del endpoint más exigido.
- **Alternativas consideradas:**
  - **k6.** A favor: herramienta especializada. En contra: instalarla.
  - **BenchmarkDotNet.** A favor: preciso. En contra: mide fragmentos de código, no el p95 de HTTP.
  - **xUnit con Kestrel real.** A favor: sin instalar nada y con criterio de aprobado. En contra: mide en la misma máquina, sin wifi.
- **Decisión:** xUnit, API real con SQLite temporal y reloj falso; medición con 14 clientes (consulta sin pausa; registro cada 0,5 s mientras todas consultan).
- **Por qué:** un solo comando reproduce todo.
- **Consecuencias y trade-offs:** las cifras dependen del equipo. **Mi medición:** consulta p95 ___ ms; registro p95 ___ ms.
- **Dónde se ve:** `tests/Asistencia.Tests`.

### D-16 Borrador en `sessionStorage`
- **Tema:** seguridad
- **Contexto:** conservar lo digitado al recargar o sin red, sin guardarlo de forma persistente, en tabletas compartidas.
- **Alternativas consideradas:**
  - **Solo memoria.** A favor: nada queda guardado. En contra: se pierde al recargar.
  - **`localStorage` / IndexedDB.** A favor: sobrevive a todo. En contra: persiste en el dispositivo.
  - **`sessionStorage` con controles.** A favor: sobrevive a la recarga y muere con la pestaña. En contra: el navegador puede restaurarlo al reabrir la sesión.
- **Decisión:** `sessionStorage` por vuelo; se borra al guardar, al descartar, al cerrar turno y al cambiar de usuario; si lleva más de 30 min sin cambios se descarta al volver a leerlo (recarga o cambio de vuelo).
- **Por qué:** cumple conservar sin almacenamiento de larga vida (S-09).
- **Consecuencias y trade-offs:** la restauración de sesión es un riesgo residual.
- **Dónde se ve:** `borradores.ts`, `sesion.ts`.

### D-17 Token escrito en pantalla y reintento manual
- **Tema:** seguridad
- **Contexto:** no hay inicio de sesión; el piloto reintentaba solo y de inmediato (líneas 07–10).
- **Alternativas consideradas:**
  - **Token fijo en el código del cliente.** A favor: sin paso extra. En contra: secreto dentro del paquete y un solo usuario.
  - **Campo de token con sesión en la pestaña.** A favor: simula el turno. En contra: hay que escribirlo.
  - **Reintento automático del registro.** A favor: menos pasos. En contra: puede amplificar la carga.
- **Decisión:** campo de token en `sessionStorage`, interceptor solo para `/api/`, límite de 10 s y reintento manual con el mensaje «No sabemos si se guardó». Del dueño del turno solo se guarda una huella; ante un 401 se avisa y se pide el token sin perder lo digitado.
- **Por qué:** el reintento es seguro (D-08) y el mensaje no miente.
- **Consecuencias y trade-offs:** el agente decide cuándo reintentar.
- **Dónde se ve:** `sesion.ts`, `solicitudes-api.ts`, `formulario-solicitud.ts`.

### D-18 Signal Forms
- **Tema:** diseño
- **Contexto:** validación igual al servidor y errores de la API junto a su campo.
- **Alternativas consideradas:**
  - **Reactive Forms.** A favor: maduro. En contra: no aprovecha las señales y más código para los errores del servidor.
  - **Signal Forms (estable en Angular 22).** A favor: `validateTree` con una sola función de reglas; los errores del envío se asignan al campo. En contra: API reciente.
- **Decisión:** Signal Forms con `submission`; `submit` impide dos envíos a la vez.
- **Por qué:** resuelve ambos requisitos con poco código.
- **Consecuencias y trade-offs:** hay que conocer `form`, `validateTree` y `submit`.
- **Dónde se ve:** `formulario-solicitud.ts`.

### D-19 Actualización de la lista por consulta periódica resiliente
- **Tema:** rendimiento
- **Contexto:** 14 tabletas cada 5 s; el piloto colapsó con respuestas pesadas y reintentos inmediatos.
- **Alternativas consideradas:**
  - **Actualización manual.** A favor: mínima carga. En contra: el agente puede ver datos viejos.
  - **SignalR/SSE.** A favor: en tiempo real. En contra: no está en el contrato.
  - **Consulta cada 5 s sin solapar.** A favor: simple y acorde a la carga. En contra: consulta aunque no haya cambios.
- **Decisión:** 5 s después de terminar la anterior, espera creciente con variación ante fallos (máximo 30 s), nada con la pestaña oculta, botón para pausar; un fallo no borra la lista.
- **Por qué:** evita por diseño la causa del incidente y cumple WCAG 2.2.2.
- **Consecuencias y trade-offs:** hasta 5 s de retraso.
- **Dónde se ve:** `lista-solicitudes.ts` y `lista-solicitudes.spec.ts`.

### D-20 HTML nativo y CSS propio
- **Tema:** diseño
- **Contexto:** WCAG 2.2 AA, tabletas de 1280×800 y teclado.
- **Alternativas consideradas:**
  - **Angular Material.** A favor: componentes accesibles. En contra: peso y estilos que aprender y revisar.
  - **HTML nativo.** A favor: accesible de base y poco código. En contra: estilo básico.
- **Decisión:** controles nativos, foco visible, objetivos de 44 px y tabla semántica con todas las filas. Paleta crema `#FFEFD2`, turquesa `#6AB0AF`, coral `#F5A89A` y amarillo `#FFF2A5` como fondos con texto oscuro; para texto de color, bordes y foco, tonos oscuros, porque los de la paleta no dan contraste AA sobre fondo claro.
- **Por qué:** menor riesgo de accesibilidad en el tiempo disponible.
- **Consecuencias y trade-offs:** sin diseño de alta fidelidad (no se pedía).
- **Dónde se ve:** `styles.css`, plantillas.

### D-21 Pruebas del cliente con Vitest y axe-core
- **Tema:** pruebas
- **Contexto:** pruebas del cliente y revisión automática de accesibilidad.
- **Alternativas consideradas:**
  - **Playwright + axe.** A favor: navegador real, incluye contraste. En contra: descargar navegadores y más tiempo.
  - **Vitest (por defecto) + axe-core.** A favor: rápido, sin descargas. En contra: sin colores ni diseño real.
- **Decisión:** Vitest con axe (reglas WCAG 2.2 AA, sin contraste); lo que axe no cubre se revisa a mano en el navegador (resultado en D-22).
- **Por qué:** cubre lo automatizable dentro del tiempo.
- **Consecuencias y trade-offs:** contraste, tamaños y lector de pantalla se revisan a mano.
- **Dónde se ve:** `web/src/app/*.spec.ts`.

### D-22 Alcance de las pruebas
- **Tema:** pruebas
- **Contexto:** la sección 7 pide decir qué se probó, qué no y por qué, con un tiempo de 120 minutos.
- **Alternativas consideradas:**
  - **Pruebas de extremo a extremo en tres navegadores.** A favor: cubren la integración real. En contra: no caben en el tiempo.
  - **Pruebas por capa ligadas a cada regla y a cada causa del incidente.** A favor: rápidas y deterministas. En contra: no usan navegador ni red reales.
- **Decisión:** pruebas por capa (63 del servidor y 37 del cliente).
- **Por qué:** cada prueba responde a un requisito o a una falla que ya ocurrió.
- **Consecuencias y trade-offs:** lo no automatizado se revisa a mano (tabla).
- **Dónde se ve:** `tests/` y `web/src/app/*.spec.ts`.

| Probado automáticamente | No probado y por qué |
|---|---|
| Plazo de 48 h (bordes y AN4518), en el servidor | Chrome, Edge, Firefox y tabletas reales: sin tiempo para Playwright |
| Validación de campos: los mismos 28 casos en las dos capas | Contraste, tamaños y lector de pantalla: a mano (jsdom no calcula colores) |
| Permisos, códigos de error, vuelo cerrado, reenvíos y 10 envíos simultáneos, registros sin datos personales | Wifi real, HTTPS y varias instancias: no hay ambiente |
| p95 de consulta y registro con 14 clientes | Cierre por inactividad y restauración de sesión del navegador: no implementado / depende de la tableta |
| Borrador tras recargar, error de red, errores junto al campo, actualización sin solapar y con espera creciente, axe | Mover el foco al iniciar o cerrar turno: no implementado |

**Revisión manual en navegador:** ___ (qué se revisó y en cuáles, o «no alcancé»).

### D-23 Hora de Colombia en la respuesta
- **Tema:** datos
- **Contexto:** el servidor corre en UTC y el aeropuerto opera en UTC-5.
- **Alternativas consideradas:**
  - **Devolver UTC y convertir en el cliente.** A favor: una sola zona en la API. En contra: cada consumidor debe convertir.
  - **Guardar en UTC y responder con -05:00.** A favor: se lee en hora local y sigue siendo ISO 8601. En contra: desfase fijo en el código.
- **Decisión:** UTC en la base, `TimeProvider` para el reloj, respuestas y semilla en -05:00; la pantalla formatea con -05:00.
- **Por qué:** Colombia no tiene horario de verano y el desfase fijo funciona igual en Windows y Linux.
- **Consecuencias y trade-offs:** otro aeropuerto con otra zona exigiría parametrizarlo.
- **Dónde se ve:** `HoraColombia.cs`, `Contratos.cs`, `Semilla.cs`.

### D-24 Identificador SA-n y orden de la lista
- **Tema:** diseño
- **Contexto:** el contrato pide un `id` con forma `SA-...`.
- **Alternativas consideradas:**
  - **GUID.** A favor: no se puede adivinar. En contra: difícil de dictar en operación.
  - **Consecutivo con prefijo.** A favor: corto y ordenable. En contra: se puede adivinar.
- **Decisión:** `SA-` más el consecutivo de la base; la lista muestra primero lo más reciente.
- **Por qué:** se lee y se dicta fácil; los permisos por aerolínea protegen el acceso.
- **Consecuencias y trade-offs:** toda operación futura por `id` debe validar vuelo y aerolínea.
- **Dónde se ve:** `SolicitudAsistencia.cs`, `SolicitudRepositorio.cs`.

### D-25 Proxy de desarrollo en lugar de CORS
- **Tema:** operación
- **Contexto:** la pantalla (puerto 4200) llama a la API (puerto 5080).
- **Alternativas consideradas:**
  - **CORS en la API.** A favor: orígenes separados. En contra: configuración y peticiones previas adicionales.
  - **Proxy de Angular en `/api`.** A favor: mismo origen y sin cambios en la API. En contra: solo sirve en desarrollo.
- **Decisión:** proxy en desarrollo.
- **Por qué:** evita abrir la API a otros orígenes.
- **Consecuencias y trade-offs:** en producción se publica web y API detrás del mismo origen.
- **Dónde se ve:** `web/proxy.conf.json`.

### D-26 Vuelo digitado y recordado
- **Tema:** diseño
- **Contexto:** no se pide un endpoint para listar vuelos.
- **Alternativas consideradas:**
  - **Agregar `GET /vuelos`.** A favor: lista seleccionable. En contra: endpoint fuera del alcance.
  - **Lista fija en el cliente.** A favor: sin escribir. En contra: duplica datos y envejece.
  - **Campo de código.** A favor: respeta el contrato. En contra: el agente debe conocer el código.
- **Decisión:** campo de código, recordado en `sessionStorage`.
- **Por qué:** no amplía el contrato y sobrevive a la recarga.
- **Consecuencias y trade-offs:** un vuelo inexistente o cerrado se avisa al consultar o al guardar.
- **Dónde se ve:** `app.ts`.

### D-27 Migraciones y semilla solo en desarrollo
- **Tema:** operación
- **Contexto:** debe arrancar con un comando y las horas de la semilla son relativas.
- **Alternativas consideradas:**
  - **`EnsureCreated`.** A favor: sin pasos. En contra: no permite evolucionar el esquema.
  - **Migraciones y semilla al arrancar en desarrollo.** A favor: un comando y esquema versionado. En contra: producción necesita su propio paso.
- **Decisión:** migrar y sembrar solo en desarrollo; `-- sembrar` reinicia la base local.
- **Por qué:** evita que producción se modifique o borre sola.
- **Consecuencias y trade-offs:** el despliegue debe aplicar las migraciones aparte.
- **Dónde se ve:** `Program.cs`, `Semilla.cs`.

### D-28 Compresión también en HTTPS
- **Tema:** seguridad
- **Contexto:** comprimir en HTTPS está desactivado por defecto por el ataque BREACH.
- **Alternativas consideradas:**
  - **Dejarla desactivada en HTTPS.** A favor: sin riesgo BREACH. En contra: 134 KB por consulta.
  - **Activarla.** A favor: 20 KB por consulta. En contra: exige revisar el riesgo.
- **Decisión:** activarla.
- **Por qué:** el token viaja en un encabezado y no en cookies: otro sitio no puede provocar peticiones autenticadas.
- **Consecuencias y trade-offs:** si la autenticación pasa a cookies, hay que revisarlo.
- **Dónde se ve:** `Program.cs`.

### D-29 Errores de negocio como resultado
- **Tema:** patrón
- **Contexto:** 403, 404, 409 y 422 son respuestas esperadas.
- **Alternativas consideradas:**
  - **Excepciones con un manejador.** A favor: menos código en los casos de uso. En contra: el flujo normal queda oculto.
  - **`Resultado` y `Fallo`.** A favor: explícito y con un solo mapeo a HTTP. En contra: un tipo más.
- **Decisión:** `Resultado<T>` en los casos de uso; las excepciones quedan para lo inesperado.
- **Por qué:** se prueba y se extiende en un solo sitio.
- **Consecuencias y trade-offs:** cada fallo nuevo debe agregarse al mapeo.
- **Dónde se ve:** `Resultado.cs`, `RespuestasError.cs`.

## Lo que dejé fuera y por qué

- Cifrado en reposo: gestión de claves (D-12).
- `Idempotency-Key`, ETag y paginación: el índice único y la medición bastan (D-08, D-13).
- Límite de peticiones y métricas/alertas: no se alcanza en el tiempo.
- Documentación OpenAPI: sería un endpoint adicional.
- Autenticación real, despliegue y *service worker*: fuera del corte.
- Pruebas automáticas en Chrome, Edge y Firefox: revisión manual.

## Si tuviera más tiempo

1. Cifrar documento y observaciones y auditar accesos.
2. Playwright + axe en navegadores reales, incluido el contraste.
3. Métricas y alertas (p95, errores, reinicios) y límite de peticiones.
4. ETag para la consulta y servidor de base de datos para varias instancias.
5. Datos del vuelo en la consulta para avisar antes de enviar si está cerrado o fuera de plazo.
