# Incidente del 3 de noviembre — tablero piloto, vuelo AN8120

Los números de línea son los de los registros de la sección 4.1.

## 1. Resumen

- **Síntomas:** entre 05:40 y 06:05 las tabletas mostraron «No se pudo cargar» y quedaron solicitudes duplicadas.
- **Causa de la caída:** cada consulta devolvía 1,8–1,9 MB y, cuando la API se hizo lenta, las tabletas reintentaron de inmediato. La carga se alimentó a sí misma hasta saturar CPU y memoria.
- **Causa de los duplicados:** el `POST` no reconocía un reenvío; la tableta se rendía a los 3 s y decía que no se había guardado, cuando el servidor sí guardaba.
- **Capa:** causa raíz en la API (consulta pesada y registro no idempotente), amplificada y disparada por el cliente (reintento inmediato, límite de 3 s y mensaje erróneo). La base de datos no fue la causa.

## 2. Línea de tiempo

| Hora | Líneas | Hecho |
|---|---|---|
| 05:38–05:39 | 01–03 | Normal: consulta en 124 ms, 2 en curso, CPU 21 %. |
| 05:40:00 | 04–05 | 14 tabletas abiertas (el día anterior, 4). |
| 05:40:10 | 06 | Ya hay degradación: 1 310 ms, 12 en curso, CPU 74 %. |
| 05:40:15 | 07–10 | Las tabletas agotan 3 s y reintentan en 3 ms. |
| 05:40:18 | 11–12 | 3 460 ms, 27 en curso, CPU 97 %, pausa de memoria de 420 ms. |
| 05:40:24–05:41:02 | 13–16 | «No se pudo cargar»; 21,4 peticiones/s; el *gateway* responde 504. |
| 05:42:30 | 17 | Un vuelo con 3 solicitudes tarda 2 950 ms. |
| 05:44 | 18–23 | Un mismo registro queda dos veces (SA-21007 y SA-21008). |
| 05:46 | 24–25 | CPU 99 %, reinicio por falta de memoria. |
| 05:52 | 26–27 | Sigue el reintento inmediato. |
| 05:58–06:05 | 28–30 | Coordinación pide cerrar el tablero en 10 tabletas (28). Después: 4 peticiones/s, CPU 31 %, consulta en 131 ms. |

## 3. Cifras calculadas desde los registros

- Peso por solicitud: **≈ 4,6 KB** (1 801 204 ÷ 388, línea 01; 1 918 006 ÷ 412, línea 30).
- Carga esperada por las tabletas: 14 ÷ 5 s = **2,8 consultas/s**. Medida: 21,4/s (línea 15) y 23,1/s (línea 24), **unas 8 veces más** (incluye todo el tráfico de la API).
- Salida: 21,4 × 1,86 MB ≈ **40 MB/s**, coherente con los 38 MB/s medidos (línea 15): se infiere que casi todo el tráfico de salida eran esas respuestas.
- Con la misma base de datos (36–40 ms), la consulta pasa de 124–176 ms con 2–5 en curso (01, 04) a 3 460 ms con 27 (línea 11).

## 4. Hipótesis

### Descartadas

| # | Hipótesis | Evidencia en contra |
|---|---|---|
| H1 | Base de datos lenta o sin índice | `db_ms` 36–40 estable (01, 04, 06, 11, 30); usa el índice y tarda 36 ms (14); CPU de base 9 % (15). |
| H2 | Conexiones de base agotadas | 7 de 50 (15). |
| H3 | El wifi de la sala como causa | La lentitud se mide en el servidor (11: 3 460 ms; 20: 3 776 ms) y afecta a otro vuelo (17); se recupera tras la orden de cerrar tabletas (28–30). Los registros no informan cambios de red, aunque tampoco hay telemetría de red. |
| H4 | Un problema de los datos de AN8120 | AN4512, con 3 solicitudes y 4 ms de base, tarda 2 950 ms (17). Con 412 solicitudes y 2 en curso, AN8120 responde en 131 ms (30). |
| H5 | El *gateway* como origen | El 504 aparece a los 8 s porque la API no responde (16); la API ya estaba lenta antes (06, 11). |
| H6 | El volumen de solicitudes por sí solo | Con 396–412 solicitudes y pocas peticiones en curso responde en 131–176 ms (04, 30). |

### No descartadas (faltan datos)

- **Fuga de memoria:** el consumo sube de 1,6 a 2 GB (12, 25). Los registros no distinguen una fuga de la presión por muchas respuestas grandes a la vez; haría falta un perfil de memoria.
- **Cortes de wifi puntuales** además de la saturación: no hay registros de red de las tabletas.
- La línea 24 informa `reinicios_pod=1` a las 05:46:00, antes del reinicio de la línea 25 (05:46:40): otro reinicio o relojes distintos.

## 5. Causa raíz

### A. «No se pudo cargar»

1. **Condición:** vuelo chárter con unas 400 solicitudes y 14 tabletas (05).
2. Cada consulta cuesta mucho: 1,8–1,9 MB (01, 04). Con 14 tabletas la latencia ya sube antes del primer reintento registrado (06).
3. La latencia supera los 3 s del cliente (07, 09; el servidor llega a 3,46 s en la línea 11).
4. El cliente reintenta de inmediato hasta completar 4 intentos, es decir, 3 reintentos (07–10, 13, 26–27). El servidor sigue trabajando en respuestas que ya nadie espera (inferencia: toda respuesta de más de 3 s fue abandonada).
5. CPU 97–99 %, pausas y reinicio por memoria, 504 y todos los vuelos afectados (11, 12, 16, 17, 24, 25).
6. Tras pedirse el cierre del tablero en 10 tabletas, se recupera (28–30).

**Causa raíz:** una consulta desproporcionadamente pesada combinada con reintento inmediato sin límite de carga.

Es una inferencia: con menos tabletas la misma consulta pesada funcionaba (29–30, CPU 31 %), y el reintento agravó la saturación. Los registros no permiten saber si 14 tabletas sin reintento habrían bastado para provocar la caída.

### B. Solicitudes duplicadas

Línea 18: la tableta envía (05:44:02). Línea 19: agota 3 s y muestra «No se pudo guardar». Línea 20: el servidor **sí guardó** (201 a los 3,8 s, SA-21007). Línea 21: el agente vuelve a guardar. Líneas 22–23: se crea SA-21008.

**Causa raíz:** el `POST` no es idempotente (API). **Disparadores:** límite del cliente menor que la latencia y un mensaje que afirma lo que no sabe.

## 6. Hallazgo de privacidad

La telemetría de las tabletas registra los últimos dígitos del documento y el código de servicio, que revela una condición de salud (líneas 18 y 21). Va contra la sección 6.

## 7. Cómo lo previene mi corte

| Causa | Prevención | Dónde | Verificación |
|---|---|---|---|
| Consulta pesada | Solo los campos del contrato: ≈ 326 bytes por solicitud (134 KB las 412; 20 KB con Brotli) | `Contratos.cs`, `Program.cs` | `RendimientoTests`: 412 elementos y p95 ≤ 300 ms |
| Reintento que amplifica | Una consulta a la vez, 5 s después de terminar; ante fallos espera 10, 20 y 30 s con variación; nada con la pestaña oculta | `seguimiento-vuelo.ts` | `lista-solicitudes.spec.ts` |
| Trabajo ya abandonado | La consulta se cancela si el cliente desiste (`CancellationToken`) | `ConsultarSolicitudes.cs` | Solo revisión de código |
| Registro duplicado | Índice único; un reenvío idéntico devuelve el mismo `id` | `Configuraciones.cs`, `RegistrarSolicitud.cs` | Pruebas de reenvío y de 10 envíos simultáneos |
| Límite de 3 s | 10 s en el cliente, muy por encima del p95 | `solicitudes-http.ts` | Solo revisión de código |
| Mensaje erróneo y doble envío | «No sabemos si se guardó… puede reintentar sin duplicarla»; no hay dos envíos a la vez | `formulario-solicitud.ts` | Prueba «si la red falla…» |
| Pantalla vacía al fallar | Se conserva la última lista y se avisa | `seguimiento-vuelo.ts` | `lista-solicitudes.spec.ts` |
| Datos en registros | El servidor no registra datos del pasajero | `SolicitudesEndpoints.cs`, `ManejadorExcepciones.cs` | `PrivacidadTests` |

**No cubierto:** no hay límite de peticiones en el servidor, métricas ni alertas (ver `RIESGOS.md`).
