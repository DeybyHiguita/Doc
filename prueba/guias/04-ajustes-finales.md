# Ajustes finales: colores y revisión

Haga esta guía **antes del paso 6 de la guía 3** (la verificación final). Si todavía no pegó `styles.css`, `sesion.ts` y `app.html` en la guía 2, use directamente estos.

## Paso 1. Colores y dos correcciones de la pantalla

| Color | Dónde se usa |
|---|---|
| Crema `#FFEFD2` | Fondo de la página |
| Turquesa `#6AB0AF` | Encabezado, botones y estado «Confirmada» |
| Coral `#F5A89A` | Línea del encabezado, avisos de error y «Mejor esfuerzo» |
| Amarillo `#FFF2A5` | Cabecera de la tabla, títulos de grupo, avisos informativos y botón al pasar el mouse |

El texto sobre esos colores es oscuro; para texto de error, títulos y bordes se usan tonos oscuros derivados. Contraste calculado: mínimo 6,4:1 en texto y 7:1 en el foco (se pide 4,5 y 3).

Además: la credencial ya no queda guardada dos veces y, cuando la sesión vence, aparece un aviso.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/styles.css", "web/src/app/sesion.ts", "web/src/app/app.html"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/styles.css`

```css
/* Paleta: crema #ffefd2, turquesa #6ab0af, coral #f5a89a y amarillo #fff2a5.
   Son tonos claros: van de fondo con texto oscuro. Para texto, bordes y foco se usan tonos oscuros (contraste AA). */
:root {
  --crema: #ffefd2;
  --turquesa: #6ab0af;
  --coral: #f5a89a;
  --amarillo: #fff2a5;
  --texto: #1a1a1a;
  --turquesa-oscuro: #1f5f5e;
  --rojo: #9b2c1f;
  font-family: system-ui, 'Segoe UI', sans-serif;
  color: var(--texto);
  background: var(--crema);
}
body { margin: 0; line-height: 1.5; }
header { display: flex; justify-content: space-between; align-items: center; padding: 0.5rem 1.5rem; background: var(--turquesa); border-bottom: 5px solid var(--coral); }
h1 { font-size: 1.25rem; margin: 0; }
main { padding: 1rem 1.5rem 3rem; max-width: 1200px; margin: 0 auto; }
h2 { font-size: 1.15rem; color: var(--turquesa-oscuro); }
fieldset { border: 1px solid var(--turquesa-oscuro); border-radius: 8px; margin: 0 0 1rem; padding: 0.75rem 1rem; background: #fff; }
legend { font-weight: 600; padding: 0 0.5rem; background: var(--amarillo); border-radius: 4px; }
.rejilla { display: grid; grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr)); gap: 0 1rem; }
.campo { display: flex; flex-direction: column; margin-bottom: 0.75rem; }
label { font-weight: 600; }
input, select, textarea, button { font: inherit; min-height: 44px; box-sizing: border-box; }
input:not([type='radio']), select, textarea { border: 1px solid #595959; border-radius: 6px; padding: 0.4rem 0.6rem; background: #fff; color: var(--texto); }
input[type='radio'] { width: 24px; height: 24px; vertical-align: middle; accent-color: var(--turquesa-oscuro); }
.opcion { display: inline-flex; align-items: center; gap: 0.4rem; min-height: 44px; margin-right: 1.5rem; font-weight: 400; }
[aria-invalid='true'] { border-color: var(--rojo) !important; border-width: 2px !important; }
.error { color: var(--rojo); margin: 0.25rem 0 0; font-weight: 600; }
.ayuda { color: #4d4d4d; margin: 0.25rem 0 0; font-size: 0.9rem; }
button { border: 2px solid var(--turquesa-oscuro); border-radius: 6px; background: var(--turquesa); color: var(--texto); font-weight: 600; padding: 0.4rem 1.25rem; cursor: pointer; }
button.secundario { background: #fff; color: var(--turquesa-oscuro); }
button:hover:not([aria-disabled='true']) { background: var(--amarillo); color: var(--texto); }
button[aria-disabled='true'] { opacity: 0.75; cursor: progress; }
:focus-visible { outline: 3px solid var(--texto); outline-offset: 2px; }
.acciones, .vuelo, .turno { display: flex; flex-wrap: wrap; gap: 0.75rem; align-items: center; margin: 0.5rem 0 1rem; }
.aviso { border-left: 6px solid; border-radius: 4px; padding: 0.6rem 0.9rem; }
.aviso-exito { border-color: var(--turquesa-oscuro); background: #d6ecec; }
.aviso-info { border-color: #7a5b00; background: var(--amarillo); }
.aviso-error { border-color: var(--rojo); background: var(--coral); }
.tabla { overflow: auto; max-height: 70vh; background: #fff; border-radius: 8px; }
table { border-collapse: collapse; width: 100%; }
caption { text-align: left; padding: 0.5rem; }
th, td { border-bottom: 1px solid #e0cfa8; padding: 0.5rem; text-align: left; vertical-align: top; }
thead th { position: sticky; top: 0; background: var(--amarillo); }
.observaciones { white-space: pre-wrap; overflow-wrap: anywhere; }
.estado { display: inline-block; border-radius: 999px; padding: 0 0.6rem; background: var(--turquesa); color: var(--texto); font-weight: 600; }
.estado-tarde { background: var(--coral); }
.salto { position: absolute; left: -999rem; }
.salto:focus { left: 1rem; top: 0.5rem; background: #fff; color: var(--texto); padding: 0.5rem; z-index: 1; }
.visualmente-oculto { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
```

#### Archivo: `web/src/app/sesion.ts`

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject, Service, signal } from '@angular/core';
import { Borradores } from './borradores';

const TOKEN = 'asistencia.token';
const DUENO = 'asistencia.dueno';

/** Huella del token: basta para saber si vuelve la misma persona, sin guardar otra copia de la credencial. */
function huella(token: string): string {
  let valor = 0x811c9dc5; // FNV-1a: solo para comparar
  for (const letra of token) {
    valor = Math.imul(valor ^ letra.codePointAt(0)!, 0x01000193) >>> 0;
  }

  return valor.toString(16);
}

/** Turno del agente. Vive en sessionStorage: desaparece al cerrar la pestaña. */
@Service()
export class Sesion {
  private readonly borradores = inject(Borradores);
  readonly token = signal(sessionStorage.getItem(TOKEN));
  /** El servidor rechazó el token (401): se avisa al pedirlo de nuevo. */
  readonly vencida = signal(false);

  iniciar(token: string): void {
    const dueno = huella(token);
    const anterior = sessionStorage.getItem(DUENO);
    if (anterior && anterior !== dueno) {
      this.borradores.borrarTodo(); // otra persona en la misma tableta: no ve lo digitado
    }
    sessionStorage.setItem(DUENO, dueno);
    sessionStorage.setItem(TOKEN, token);
    this.vencida.set(false);
    this.token.set(token);
  }

  /** El token dejó de servir: se pide de nuevo sin perder lo digitado. */
  vencer(): void {
    this.quitarToken();
    this.vencida.set(true);
  }

  cerrarTurno(): void {
    this.quitarToken();
    this.vencida.set(false);
    sessionStorage.removeItem(DUENO);
    this.borradores.borrarTodo();
  }

  private quitarToken(): void {
    sessionStorage.removeItem(TOKEN);
    this.token.set(null);
  }
}

/** Agrega el token solo a las llamadas a nuestra API. */
export const autenticacion: HttpInterceptorFn = (peticion, siguiente) => {
  const token = inject(Sesion).token();

  return siguiente(
    token && peticion.url.startsWith('/api/')
      ? peticion.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
      : peticion,
  );
};
```

#### Archivo: `web/src/app/app.html`

```html
<a class="salto" href="#contenido">Saltar al contenido</a>

<header>
  <h1>Asistencia a pasajeros</h1>
  @if (sesion.token()) {
    <button type="button" class="secundario" (click)="cerrarTurno()">Cerrar turno</button>
  }
</header>

<main id="contenido" tabindex="-1">
  @if (!sesion.token()) {
    @if (sesion.vencida()) {
      <p class="aviso aviso-error" role="alert">La sesión venció. Escriba el token para continuar; lo digitado se conserva.</p>
    }
    <form class="turno" (submit)="iniciarTurno($event, token)">
      <label for="token">Token de acceso</label>
      <input #token id="token" type="password" autocomplete="off" required />
      <button type="submit">Iniciar turno</button>
    </form>
  } @else {
    <form class="vuelo" (submit)="consultar($event, codigo)">
      <label for="vuelo">Código de vuelo</label>
      <input #codigo id="vuelo" [value]="vuelo()" autocomplete="off" placeholder="AN8120" required />
      <button type="submit">Consultar</button>
    </form>

    <!-- Al cambiar de vuelo se crean componentes nuevos, cada uno con su borrador. -->
    @for (actual of vuelo() ? [vuelo()] : []; track actual) {
      <app-formulario-solicitud [vuelo]="actual" (registrada)="lista.actualizar()" />
      <app-lista-solicitudes #lista [vuelo]="actual" />
    }
  }
</main>
```


```powershell
npm --prefix web test
```

Deben pasar todas (35, o 37 si ya hizo el paso 1 de la guía 3). Con `npm run web` y `npm run api`, revise los colores y recorra la pantalla con `Tab`.

```powershell
git add .
git commit -m "feat(web): paleta de colores, aviso de sesion vencida y huella del token"
```

## Paso 2. Decisiones

Copie de nuevo el `DECISIONES.md` que le entregué (paleta en D-20, limitaciones de SQLite en D-05, decisiones D-23 a D-39 y la sección «Para llevarlo a producción»). Complete:

- Las **3 horas** de la primera línea.
- Sus **p95** en D-15.
- La **revisión manual en navegador** al final de D-22.

```powershell
git add DECISIONES.md
git commit -m "docs: decisiones completas"
```

Continúe con el **paso 6 de la guía 3**.
