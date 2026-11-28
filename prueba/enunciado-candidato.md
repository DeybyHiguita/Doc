# Prueba técnica — Desarrollador de Software (full-stack) — DS-FS-20261119-53z1

## 1. Antes de empezar

- Tienes 120 minutos desde que abres este documento. Registra en DECISIONES.md la hora de inicio, la hora en que terminaste la Parte 1 y la hora de fin.
- Lee todo el enunciado antes de empezar. Las tres partes son obligatorias.
- Tiempo sugerido: Parte 1 30 min · Parte 2 25 min · Parte 3 20 min · DECISIONES.md 12 min.
- Si el tiempo no alcanza, trabaja en este orden: Parte 1, Parte 2, Parte 3. Entrega lo que tengas y explica en DECISIONES.md qué faltó y cómo lo resolverías.
- No se espera: más de un corte vertical; diseño visual propio de alta fidelidad; despliegue en la nube; integración con proveedores reales de autenticación; más endpoints, pantallas o entidades de los indicados.
- Si algo es ambiguo, no preguntes: decide, documenta el supuesto en DECISIONES.md y sigue.
- Se valora la solución más adecuada para el contexto descrito: rendimiento, seguridad, mantenibilidad y buenas prácticas. Que funcione no basta.

## 2. Contexto de negocio

AeroCorredor S.A.S. es el concesionario (ficticio) de la terminal del Aeropuerto Internacional Los Cerezos, con unas 180 salidas diarias. Debe asistir a pasajeros con movilidad reducida o con discapacidad (silla de ruedas, acompañamiento, apoyo en el embarque). Las aerolíneas notifican cada caso para que el centro de asistencia asigne personal y equipos.

Hoy las solicitudes llegan por correo y teléfono, se transcriben a una hoja de cálculo y se pierden, sobre todo las que llegan pocas horas antes del vuelo: el pasajero llega a la puerta y no hay silla. En 2025 la autoridad aeronáutica abrió una investigación al operador por esos casos.

Los agentes de aerolínea registran las solicitudes en tabletas compartidas entre turnos. En la sala de abordaje el wifi se cae a menudo y los agentes pierden lo que ya habían digitado. El mes pasado falló, en el día de mayor demanda, un tablero piloto de consulta.

## 3. Objetivo

Construir un primer corte vertical del registro de solicitudes de asistencia: una API con persistencia propia y una pantalla en la que el agente registra una solicitud y consulta las del vuelo. Además, analizar el incidente del piloto y dejar el corte listo para que otro desarrollador lo extienda.

## 4. Datos iniciales y glosario

Estos son los únicos insumos de la prueba. No necesitas buscar información externa.

### 4.1 Datos de ejemplo

Vuelos. Las horas se expresan respecto al momento en que ejecutas la semilla (T); genera la semilla con esas horas relativas, en hora de Colombia (UTC-5).

| Código | Aerolínea | Destino | Salida programada (STD) | Salida estimada (ETD) | Estado |
|---|---|---|---|---|---|
| AN8120 | AN | Lima (LIM) | T + 60 h | — | Programado |
| AN4512 | AN | Bogotá (BOG) | T + 20 h | — | Programado |
| AN4518 | AN | Cartagena (CTG) | T + 47 h | T + 50 h | Demorado |
| AN4501 | AN | Medellín (MDE) | T − 2 h | — | Salió |
| VP2207 | VP | Panamá (PTY) | T + 72 h | — | Programado |

AN es Andina Air y VP es Vuelos del Pacífico.

Ejemplos de solicitudes:

```json
{"pasajero": {"nombres": "María José", "apellidos": "Ñañez Ortiz", "tipoDocumento": "CC", "numeroDocumento": "1036654821"}, "codigoServicio": "WCHS", "acompanante": true, "observaciones": "Viaja con silla propia plegable."}
{"pasajero": {"nombres": "Liam", "apellidos": "O'Connor", "tipoDocumento": "PA", "numeroDocumento": "XK4827731"}, "codigoServicio": "BLND", "acompanante": false, "observaciones": "Prefiere indicaciones verbales <sin perro guía>."}
{"pasajero": {"nombres": "Rosa Elena", "apellidos": "Gómez-Patiño", "tipoDocumento": "CE", "numeroDocumento": "482193"}, "codigoServicio": "WCHC", "acompanante": true, "observaciones": ""}
```

Volumen. Un vuelo normal tiene en promedio 3 solicitudes y casi nunca más de 20. AN8120 es un chárter semanal que lleva delegaciones deportivas: el 3 de noviembre tuvo 412 solicitudes. Para tus mediciones, genera 412 solicitudes sintéticas para AN8120.

Registros del tablero piloto, 3 de noviembre de 2026 (hora de Colombia). Las líneas de api, db, gateway y monitor son del servidor; las de tablet-NN son la telemetría del navegador de cada tableta. La ruta `/api/v1/vuelos/{codigo}/solicitudes-asistencia` se abrevia como `/sa/{codigo}`.

```text
01 05:38:00.112 api       INFO  GET /sa/AN8120 200 ms=124 db_ms=37 items=388 bytes=1801204 inflight=2 cpu=21%
02 05:38:00.530 tablet-03 INFO  poll ok ms=418 items=388 intervalo=5000ms
03 05:39:41.207 api       INFO  POST /sa/AN8120 201 ms=88 id=SA-20931
04 05:40:00.091 api       INFO  GET /sa/AN8120 200 ms=176 db_ms=39 items=396 bytes=1838877 inflight=5 cpu=38%
05 05:40:00.300 monitor   INFO  tabletas_con_tablero_abierto=14 (día anterior: 4)
06 05:40:10.240 api       INFO  GET /sa/AN8120 200 ms=1310 db_ms=38 items=399 bytes=1852610 inflight=12 cpu=74%
07 05:40:15.006 tablet-07 WARN  poll timeout=3000ms intento=1/4
08 05:40:15.009 tablet-07 INFO  poll reintento inmediato intento=2/4
09 05:40:15.442 tablet-11 WARN  poll timeout=3000ms intento=1/4
10 05:40:15.445 tablet-11 INFO  poll reintento inmediato intento=2/4
11 05:40:18.231 api       INFO  GET /sa/AN8120 200 ms=3460 db_ms=40 items=401 bytes=1861944 inflight=27 cpu=97%
12 05:40:18.240 api       WARN  gc pausa=420ms heap=1.6GB/2GB
13 05:40:24.022 tablet-07 ERROR poll timeout=3000ms intento=4/4 mensaje="No se pudo cargar"
14 05:40:24.050 db        INFO  consulta solicitudes_por_vuelo plan=index_scan(idx_solicitud_vuelo) filas=401 ms=36
15 05:41:00.000 monitor   INFO  api rps=21.4 (promedio normal 2.6) red_salida=38MB/s cpu=98% db_cpu=9% db_conexiones=7/50
16 05:41:02.700 gateway   WARN  504 GET /sa/AN8120 upstream_timeout=8000ms
17 05:42:30.115 api       INFO  GET /sa/AN4512 200 ms=2950 db_ms=4 items=3 bytes=13980 inflight=31 cpu=97%
18 05:44:02.310 tablet-05 INFO  POST guardar vuelo=AN8120 documento=PA•••••7731 servicio=WCHR
19 05:44:05.312 tablet-05 WARN  POST timeout=3000ms mensaje="No se pudo guardar. Inténtalo de nuevo."
20 05:44:06.088 api       INFO  POST /sa/AN8120 201 ms=3776 id=SA-21007
21 05:44:07.884 tablet-05 INFO  POST guardar vuelo=AN8120 documento=PA•••••7731 servicio=WCHR
22 05:44:09.947 api       INFO  POST /sa/AN8120 201 ms=2061 id=SA-21008
23 05:44:09.990 tablet-05 INFO  POST ok id=SA-21008
24 05:46:00.000 monitor   INFO  api rps=23.1 red_salida=41MB/s cpu=99% reinicios_pod=1
25 05:46:40.502 api       WARN  reinicio por memoria heap=2GB/2GB
26 05:52:13.420 tablet-12 WARN  poll timeout=3000ms intento=1/4
27 05:52:13.423 tablet-12 INFO  poll reintento inmediato intento=2/4
28 05:58:00.000 operador  INFO  coordinación pide cerrar el tablero en 10 de las 14 tabletas
29 06:00:00.000 monitor   INFO  api rps=4.0 red_salida=7MB/s cpu=31% db_cpu=8%
30 06:05:10.330 api       INFO  GET /sa/AN8120 200 ms=131 db_ms=37 items=412 bytes=1918006 inflight=2 cpu=24%
```

### 4.2 Contrato de API o sistema bajo prueba

Base: `/api/v1`. Todas las fechas en ISO 8601 con zona horaria. Errores con cuerpo `{"codigo": "...", "mensaje": "...", "campos": [{"campo": "...", "mensaje": "..."}]}`.

Autenticación: Authorization: Bearer . La autenticación real no hace parte del corte; simula dos usuarios con tokens fijos de configuración: un agente de Andina Air (rol AGENTE_AEROLINEA, aerolínea AN) y un coordinador del operador (rol COORDINADOR). El agente registra y consulta solo vuelos de su aerolínea; el coordinador consulta todos y no registra.

> **Nota de transcripción:** en la foto se lee «Bearer .», sin nada entre la palabra y el punto. Probablemente la vista previa oculta un marcador como `<token>`; confírmalo en el archivo original.

`POST /vuelos/{codigoVuelo}/solicitudes-asistencia`

- Cuerpo: pasajero (nombres, apellidos, tipoDocumento, numeroDocumento), codigoServicio, acompanante (booleano), observaciones (opcional).
- 201: `{"id": "SA-...", "codigoVuelo": "...", "estado": "CONFIRMADA" | "MEJOR_ESFUERZO", "registradaEn": "...", "pasajero": {"nombreCompleto": "...", "documentoEnmascarado": "CC ••••••4821"}, "codigoServicio": "...", "acompanante": true, "observaciones": "..."}`
- 400 VALIDACION · 401 · 403 SIN_PERMISO · 404 VUELO_NO_EXISTE · 422 VUELO_CERRADO.

`GET /vuelos/{codigoVuelo}/solicitudes-asistencia`

- 200: `{"elementos": [ ...cada elemento con la misma forma de la respuesta 201... ]}`
- 401 · 403 SIN_PERMISO · 404 VUELO_NO_EXISTE.

El sistema de mensajería de las aerolíneas usará después este mismo POST y reenvía una solicitud cuando no recibe respuesta en 10 segundos. Puedes extender el contrato si lo justificas en DECISIONES.md.

### 4.3 Glosario del dominio

- STD: hora programada de salida del vuelo. ETD: hora estimada de salida, cuando el vuelo está demorado.
- Códigos de servicio (IATA): WCHR, no puede caminar distancias largas; WCHS, no puede usar escaleras; WCHC, inmovilidad total; BLND, persona ciega o con baja visión; DEAF, persona sorda o con baja audición; DPNA, discapacidad intelectual o del desarrollo que requiere acompañamiento.
- Documentos: CC, cédula de ciudadanía, de 6 a 10 dígitos sin puntos; CE, cédula de extranjería, de 6 a 7 dígitos; PA, pasaporte, de 6 a 9 letras mayúsculas o dígitos.
- Nombres y apellidos: de 1 a 60 caracteres, con letras (incluidas tildes y ñ), espacios, guion y apóstrofo. Observaciones: hasta 200 caracteres.
- Solicitud confirmada: notificada dentro del plazo; el operador garantiza el servicio.
- Mejor esfuerzo: estado de una solicitud notificada fuera del plazo de 48 horas. El operador la registra igual y asigna personal si hay disponible; la normativa aeronáutica no permite negar el registro por notificación tardía.
- Vuelo cerrado: vuelo con estado Salió; ya no admite solicitudes.

## 5. Lo que debes resolver

### 5.1 Parte 1: Corte vertical: API y persistencia (30 min)

Construir desde cero los 2 endpoints y las 2 entidades descritos, con sus reglas de negocio y pruebas.

Entidades: Vuelo (con la semilla de 4.1) y SolicitudAsistencia. Endpoints: los dos del contrato de 4.2.

Reglas del registro:

- Las aerolíneas deben notificar cada solicitud con al menos 48 horas de anticipación a la salida del vuelo.
- No se registran solicitudes para un vuelo cerrado.
- El número de documento se valida según su tipo.
- Cada agente opera solo los vuelos de su aerolínea.

Entregables de esta parte: código del servidor, pruebas del servidor, README.md.

### 5.2 Parte 2: Corte vertical: interfaz (25 min)

Construir la pantalla y el formulario que consumen tu API, con validación coherente en cliente y servidor, accesibilidad WCAG 2.2 AA y protección de los datos sensibles en ambas capas.

Una pantalla para el agente: el formulario de registro para el vuelo elegido y, debajo, las solicitudes de ese vuelo con su estado.

- La validación de cada campo es la misma en el formulario y en la API, y los errores de la API se muestran junto a su campo.
- El formulario conserva lo digitado si se cae la conexión o se recarga la pestaña, y una solicitud no se registra dos veces por pulsar Guardar de nuevo o por un corte de red.
- La pantalla se usa completa con teclado y lector de pantalla.
- Las observaciones se muestran tal como las escribió el agente.

Entregables de esta parte: código del cliente, pruebas del cliente.

### 5.3 Parte 3: Incidente, riesgos y extensión (20 min)

Analizar el incidente descrito, que cruza cliente y servidor, registrar los riesgos técnicos y dejar una guía para que un desarrollador junior extienda el corte.

El 3 de noviembre, el tablero piloto (otro sistema) atendía el chárter AN8120. Entre 05:40 y 06:05 las tabletas mostraron «No se pudo cargar» y quedaron solicitudes duplicadas. Los registros están en 4.1.

- INCIDENTE.md: hipótesis descartadas con evidencia (cita el número de línea), causa raíz, su capa y cómo la previene tu corte.
- RIESGOS.md: riesgos técnicos de tu corte con probabilidad, impacto, mitigación y su verificación.
- GUIA-EXTENSION.md: cómo un desarrollador junior agrega la cancelación de una solicitud (endpoint y acción en pantalla) sin romper reglas ni protección de datos.

Entregables de esta parte: INCIDENTE.md, RIESGOS.md, GUIA-EXTENSION.md.

## 6. Requisitos no funcionales y restricciones

- Desempeño: la consulta de un vuelo con 412 solicitudes responde en p95 ≤ 300 ms con 14 tabletas consultando cada 5 segundos; el registro, en p95 ≤ 400 ms.
- Datos personales (Ley 1581 de 2012): nombres, número de documento y observaciones son datos personales, y las observaciones pueden contener datos de salud. No se guardan de forma persistente en el dispositivo, no viajan en la URL ni aparecen en registros, y la consulta entrega el documento enmascarado (4 últimos caracteres).
- Dispositivos: tabletas de 1280 × 800 y computadores de mostrador; Chrome, Edge y Firefox. Accesibilidad WCAG 2.2 AA.
- Hora: el aeropuerto opera en hora de Colombia (UTC-5, sin horario de verano); el servidor corre en UTC.

## 7. Verificación y calidad

Tu entrega debe incluir pruebas automatizadas que se ejecuten con un solo comando documentado en el README, y al menos una verificación no funcional: una medición de rendimiento del endpoint más exigido y una revisión automática de accesibilidad de la pantalla. Indica en DECISIONES.md qué probaste, qué no y por qué.

## 8. Registro de decisiones

DECISIONES.md es obligatorio y se evalúa tanto como la solución. Registra cada decisión que tomes, no solo las grandes: tecnología, arquitectura, patrones, diseño, datos, seguridad, rendimiento, pruebas y lo que decidiste no hacer. Para cada una explica qué alternativas consideraste y por qué elegiste la tuya en este contexto. En la sustentación tendrás que defender cada decisión registrada.

```markdown
# Registro de decisiones — DS-FS-20261119-53z1
Inicio: <hora> · Fin de la Parte 1: <hora> · Fin: <hora>

## Supuestos
| # | Supuesto | Por qué lo asumí | Qué cambiaría si es falso |
|---|---|---|---|

## Decisiones
### D-01 <Título corto>
- **Tema:** stack | arquitectura | patrón | diseño | datos | seguridad | rendimiento | pruebas | operación | proceso | otro
- **Contexto:** qué problema o restricción obliga a decidir.
- **Alternativas consideradas:** al menos dos, con pros y contras en este contexto.
- **Decisión:** qué elegí.
- **Por qué:** la razón determinante, con datos del enunciado si aplica.
- **Consecuencias y trade-offs:** qué gano, qué sacrifico, qué deuda acepto.
- **Dónde se ve:** archivo, componente, commit o artefacto.

(Una entrada por cada decisión: no solo las grandes. Incluye lo que decidiste no hacer.)

## Lo que dejé fuera y por qué

## Si tuviera más tiempo
```

## 9. Uso de IA

Puedes usar asistentes de IA durante la prueba. No necesitas entregar tus conversaciones con la IA. Ten presente que la evaluación no termina con la entrega. En una sustentación de 30 minutos, sin asistencia de IA, tendrás que:

- explicar tu solución de memoria y recorrerla sin ayuda;

> **Falta en las fotos:** el resto de la sección 9 y el comienzo de la sección 10. La frase siguiente es el final de lo que va antes de la sección 11.

Una parte incompleta se evalúa por lo que muestra; lo que no alcanzaste a hacer se explorará en la sustentación.

## 11. Entrega

Entrega un repositorio Git con commits pequeños y descriptivos (la historia de commits se revisa) y un README con los comandos para instalar, ejecutar y probar.

Archivos obligatorios:

- `README.md`
- `DECISIONES.md`
- `INCIDENTE.md`
- `RIESGOS.md`
- `GUIA-EXTENSION.md`
