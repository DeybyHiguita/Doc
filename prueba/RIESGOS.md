# Riesgos técnicos del corte

**Probabilidad** e **impacto:** A (alto), M (medio), B (bajo). «Pendiente» = aún no hecho.

| # | Riesgo | P | I | Mitigación | Verificación |
|---|---|---|---|---|---|
| R-01 | Más tabletas o un vuelo mayor saturan la consulta (sin paginación: el peso crece con las filas) | B | A | Respuesta ligera y comprimida, consulta cada 5 s sin solapar. Pendiente: ETag o paginación | `RendimientoTests` (p95 ≤ 300 ms). Pendiente: alerta si el p95 supera 300 ms |
| R-02 | Un cliente defectuoso o externo inunda la API: no hay límite de peticiones | M | A | Pendiente: limitador por usuario y de concurrencia en el `GET` (sin rechazar registros) | Prueba de carga con más de 14 clientes; revisar que el registro siga respondiendo |
| R-03 | Registro lento si el disco es lento: SQLite tiene un escritor (medido p95 750 ms con 14 registros sin pausa y disco lento) | B | M | Turno de escritura; el ritmo real es mucho menor. Pendiente: servidor de base de datos | Medición de registro en el equipo de producción (p95 ≤ 400 ms) |
| R-04 | Con varias instancias, cada una con su archivo, se duplican registros y el turno no sirve | M | A | Desplegar una sola instancia; antes de escalar, base de datos compartida con el mismo índice único | Lista de despliegue; prueba de envíos simultáneos contra dos instancias |
| R-05 | Pérdida de solicitudes: un solo archivo, sin respaldo | B | A | Volumen persistente y respaldos. No se bajó la durabilidad de SQLite | Restaurar un respaldo y comparar conteos |
| R-06 | Datos personales en claro en la base | M | A | Permisos del archivo y cifrado de disco. Pendiente: cifrar documento y observaciones | Revisión del despliegue |
| R-07 | Llevar a producción la autenticación simulada (tokens fijos, sin vencimiento) | M | A | Los tokens solo están en la configuración de desarrollo; reemplazar el `AuthenticationHandler` por un proveedor real | Arrancar en `Production`: toda petición responde 401 (manual) |
| R-08 | Tableta compartida sin cerrar el turno: el siguiente ve la lista y lo digitado | M | A | «Cerrar turno» borra sesión y borradores. Un borrador de más de 30 min se descarta solo al volver a leerlo (recarga o cambio de vuelo); lo que está en pantalla no vence. Pendiente: cierre y borrado por inactividad | Prueba de cambio de turno en la tableta |
| R-09 | El navegador restaura la sesión (y el borrador) al reabrirse | B | M | `sessionStorage`, borrado al guardar o cerrar turno; configurar las tabletas sin restaurar sesión | Cerrar y reabrir el navegador en una tableta |
| R-10 | Sin wifi cerca de las 48 h, la solicitud llega tarde y queda en mejor esfuerzo | M | A | Conservar lo digitado, reintento seguro y avisar al agente; definir canal alterno | Cortar la red cerca del límite y revisar el estado |
| R-11 | Un dato mal escrito no se puede corregir: si es nombre, acompañante u observaciones, el reenvío responde 409; si es tipo o número de documento o servicio, se crea otra solicitud y la errónea permanece | M | M | Cancelación (ver `GUIA-EXTENSION.md`) | Prueba de cancelar y volver a registrar |
| R-12 | La máscara muestra 4 de 6 dígitos en una cédula de extranjería corta y revela la longitud | A | B | Cumple el enunciado; validar con protección de datos | Prueba de enmascarado |
| R-13 | Las reglas de las dos capas se separan | M | B | Archivo de casos compartido | Fallan `ValidacionCompartidaTests` o `validacion.spec.ts` |
| R-14 | Accesibilidad no comprobada en navegadores reales (contraste, lector de pantalla, Chrome, Edge, Firefox) | M | M | Revisión manual. Pendiente: Playwright con axe | Lista manual a 1280×800 y axe en el navegador |
| R-15 | Sin métricas ni alertas: la falla se detecta cuando un agente avisa | A | M | Registros sin datos personales. Pendiente: p95, errores, memoria y reinicios con alertas | Simular lentitud y comprobar la alerta |
| R-16 | En producción sin HTTPS el token y los datos viajan en claro | B | A | Terminar TLS en el despliegue y redirigir a HTTPS | Revisar que HTTP no responda |
