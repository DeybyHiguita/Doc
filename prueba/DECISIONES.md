# Registro de decisiones — DS-FS-20261119-53z1

Inicio: <hora> · Fin de la Parte 1: <hora> · Fin: <hora>

## Supuestos

| # | Supuesto | Por qué lo asumí | Qué cambiaría si es falso |
|---|---|---|---|

## Decisiones

### D-01 Backend en .NET 10
- **Tema:** stack
- **Contexto:** hay que construir desde cero una API con persistencia propia, en 120 minutos, y sustentarla después sin ayuda. .NET 11 salió el 10-11-2026, hace menos de tres semanas.
- **Alternativas consideradas:**
  - **.NET 11.** A favor: es la versión más reciente. En contra: es muy nueva y todavía no la conozco por completo; es de soporte estándar (STS, 2 años).
  - **.NET 10.** A favor: la conozco, es de soporte de largo plazo (LTS) y lleva un año publicada (11-11-2025). En contra: no incluye las novedades de .NET 11.
- **Decisión:** .NET 10.
- **Por qué:** .NET 11 es muy nueva y aún no la conozco completa. Prefiero entregar sobre una versión que puedo sustentar.
- **Consecuencias y trade-offs:** gano estabilidad y rapidez para construir el corte. Dejo por fuera las novedades de .NET 11. El plazo de soporte no decide la elección, porque ambas versiones lo terminan el 14-11-2028; antes de esa fecha hay que actualizar.
- **Dónde se ve:** pendiente (`TargetFramework` de los proyectos).

### D-02 Arquitectura hexagonal en la API
- **Tema:** arquitectura
- **Contexto:** el corte debe quedar listo para que otro desarrollador lo extienda. Más adelante se podría querer cambiar de base de datos y separar las integraciones futuras; el enunciado ya anuncia que el sistema de mensajería de las aerolíneas usará el mismo `POST`.
- **Alternativas consideradas:**
  - **Capas tradicionales (API, servicios, datos).** A favor: conocida y rápida de armar. En contra: las reglas suelen quedar atadas al ORM y a la base de datos, y cambiarla cuesta más.
  - **Un solo proyecto organizado por funcionalidad.** A favor: es lo más rápido para dos endpoints. En contra: nada impide mezclar reglas, persistencia e integraciones.
  - **Hexagonal (puertos y adaptadores).** A favor: el dominio no depende de la base de datos ni del canal por el que llegan las solicitudes. En contra: más proyectos e interfaces para un corte pequeño.
- **Decisión:** arquitectura hexagonal.
- **Por qué:** permite cambiar la base de datos y agregar integraciones nuevas como adaptadores, sin tocar las reglas de negocio.
- **Consecuencias y trade-offs:** gano un dominio que se prueba sin base de datos y puntos claros para extender. Pago más código de estructura dentro del tiempo de la Parte 1.
- **Dónde se ve:** pendiente (proyectos de dominio, aplicación, adaptadores y API).

### D-03 Frontend en Angular 22 con componentes standalone
- **Tema:** stack
- **Contexto:** una pantalla con un formulario y una lista, con la misma validación que la API, accesibilidad WCAG 2.2 AA y que conserve lo digitado.
- **Alternativas consideradas:**
  - **Angular 21.** A favor: lleva más tiempo en uso. En contra: no tiene las novedades de la 22 y su soporte activo terminó el 03-06-2026 (le queda el de largo plazo, hasta junio de 2027).
  - **Angular 22 con NgModules.** A favor: modelo clásico y conocido. En contra: más código repetitivo y no es el modelo que Angular recomienda hoy.
  - **Angular 22 con componentes standalone y las funciones nuevas.** A favor: menos código, modelo actual y soporte activo hasta junio de 2027. En contra: funciones recientes, con menos experiencia acumulada.
- **Decisión:** Angular 22, con componentes standalone y las funciones nuevas de la versión.
- **Por qué:** quiero usar el modelo actual de Angular y aprovechar lo que trae esta versión.
- **Consecuencias y trade-offs:** gano un código más simple y actual. Dependo de funciones recientes y de versiones recientes de las herramientas: Node 22.22.3 o superior en la línea 22 (o 24.15.0 o superior) y TypeScript 6.0.
- **Dónde se ve:** pendiente (carpeta del cliente).

### D-04 Desarrollo en Windows
- **Tema:** operación
- **Contexto:** el corte se construye en 120 minutos y se entrega como repositorio Git con comandos para instalar, ejecutar y probar.
- **Alternativas consideradas:**
  - **macOS.** A favor: también sirve para .NET 10 y Angular 22. En contra: tendría que preparar el entorno en un segundo equipo.
  - **Windows.** A favor: tengo allí Visual Studio y VS Code. En contra: debo evitar comandos que solo funcionen en un sistema operativo.
- **Decisión:** Windows.
- **Por qué:** <por confirmar>
- **Consecuencias y trade-offs:** hay que instalar .NET 10. Los comandos del README se prueban en Windows y usan herramientas multiplataforma (`dotnet`, `npm`).
- **Dónde se ve:** pendiente (`README.md`).

## Lo que dejé fuera y por qué

## Si tuviera más tiempo
