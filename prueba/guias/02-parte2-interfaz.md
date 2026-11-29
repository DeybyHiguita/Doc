# Parte 2 paso a paso: interfaz en Angular 22

Para Windows, en la terminal PowerShell de VS Code, desde la raíz `asistencia`.

**Probado:** estos archivos compilan con Angular 22 y pasan las **35 pruebas** del cliente en una réplica desde cero (en macOS). No se probó en un navegador real ni en Windows: haga el paso 5.

| Paso | Qué hace | Tiempo |
|---|---|---|
| 1 | Crear el proyecto | 3 min |
| 2 | Contrato y validación (igual que el servidor) | 3 min |
| 3 | Borrador, sesión y formulario | 6 min |
| 4 | Lista, pantalla y accesibilidad | 5 min |
| 5 | Un solo comando, README y prueba en el navegador | 5 min |

## Paso 1. Crear el proyecto

`node -v` debe ser 22.22.3 o superior (línea 22) o 24.15.0 o superior.

```powershell
$env:NG_CLI_ANALYTICS = "false"
npx -y @angular/cli@22 new web --defaults --skip-git --skip-install --style=css --ssr=false --routing=false --ai-config=none
cd web
npm install
npm install -D axe-core
npm pkg set "scripts.start=ng serve --proxy-config proxy.conf.json" "scripts.test=ng test --no-watch"
cd ..
```

> Si `npm install` falla con `Cannot read properties of null (reading 'edgesOut')` (error de npm 10), use `npx -y npm@11 install` y `npx -y npm@11 install -D axe-core`.

```powershell
git add .
git commit -m "chore(web): proyecto Angular 22"
```

## Paso 2. Contrato y validación

**Qué hace:** los tipos del contrato y las reglas de validación, idénticas a las del servidor. La prueba usa el mismo `contratos/casos-validacion.json` (28 casos).

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/app/modelo.ts", "web/src/app/validacion.ts", "web/src/app/validacion.spec.ts"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/app/modelo.ts`

```ts
export const SERVICIOS = [
  { codigo: 'WCHR', nombre: 'No puede caminar distancias largas' },
  { codigo: 'WCHS', nombre: 'No puede usar escaleras' },
  { codigo: 'WCHC', nombre: 'Inmovilidad total' },
  { codigo: 'BLND', nombre: 'Persona ciega o con baja visión' },
  { codigo: 'DEAF', nombre: 'Persona sorda o con baja audición' },
  { codigo: 'DPNA', nombre: 'Discapacidad intelectual o del desarrollo' },
] as const;

export const TIPOS_DOCUMENTO = [
  { codigo: 'CC', nombre: 'Cédula de ciudadanía' },
  { codigo: 'CE', nombre: 'Cédula de extranjería' },
  { codigo: 'PA', nombre: 'Pasaporte' },
] as const;

/** Lo que se envía a la API (forma del contrato). */
export interface SolicitudEntrada {
  pasajero?: {
    nombres?: string | null;
    apellidos?: string | null;
    tipoDocumento?: string | null;
    numeroDocumento?: string | null;
  } | null;
  codigoServicio?: string | null;
  acompanante?: boolean | null;
  observaciones?: string | null;
}

export interface Solicitud {
  id: string;
  codigoVuelo: string;
  estado: 'CONFIRMADA' | 'MEJOR_ESFUERZO';
  registradaEn: string;
  pasajero: { nombreCompleto: string; documentoEnmascarado: string };
  codigoServicio: string;
  acompanante: boolean;
  observaciones: string;
}

export interface ErrorCampo {
  campo: string;
  mensaje: string;
}

export interface ErrorApi {
  codigo: string;
  mensaje: string;
  campos: ErrorCampo[];
}

/** Lo que se digita: todo texto, para enlazarlo a los controles. */
export interface DatosFormulario {
  pasajero: { nombres: string; apellidos: string; tipoDocumento: string; numeroDocumento: string };
  codigoServicio: string;
  acompanante: string; // '', 'si' o 'no': obliga a elegir
  observaciones: string;
}

export function formularioVacio(): DatosFormulario {
  return {
    pasajero: { nombres: '', apellidos: '', tipoDocumento: '', numeroDocumento: '' },
    codigoServicio: '',
    acompanante: '',
    observaciones: '',
  };
}

export function aEntrada(datos: DatosFormulario): SolicitudEntrada {
  return {
    pasajero: { ...datos.pasajero },
    codigoServicio: datos.codigoServicio,
    acompanante: datos.acompanante === '' ? null : datos.acompanante === 'si',
    observaciones: datos.observaciones,
  };
}
```

#### Archivo: `web/src/app/validacion.ts`

```ts
import { ErrorCampo, SERVICIOS, SolicitudEntrada, TIPOS_DOCUMENTO } from './modelo';

// Las mismas reglas y mensajes del servidor. contratos/casos-validacion.json comprueba que coinciden.
export const NOMBRE_MAXIMO = 60;
export const OBSERVACIONES_MAXIMO = 200;

const NOMBRE = /^[\p{L}\p{M} '\-]+$/u;

const DOCUMENTOS: Record<string, { patron: RegExp; regla: string }> = {
  CC: { patron: /^[0-9]{6,10}$/, regla: 'La cédula de ciudadanía tiene de 6 a 10 dígitos, sin puntos.' },
  CE: { patron: /^[0-9]{6,7}$/, regla: 'La cédula de extranjería tiene de 6 a 7 dígitos.' },
  PA: { patron: /^[A-Z0-9]{6,9}$/, regla: 'El pasaporte tiene de 6 a 9 letras mayúsculas o dígitos.' },
};

export function normalizarNombre(valor: string | null | undefined): string {
  return (valor ?? '').trim().replaceAll('’', "'").normalize('NFC');
}

function esNombreValido(nombre: string): boolean {
  return nombre.length >= 1 && nombre.length <= NOMBRE_MAXIMO && NOMBRE.test(nombre) && /\p{L}/u.test(nombre);
}

export function validarSolicitud(solicitud: SolicitudEntrada): ErrorCampo[] {
  const errores: ErrorCampo[] = [];
  const marcar = (campo: string, mensaje: string) => errores.push({ campo, mensaje });
  const pasajero = solicitud.pasajero;

  for (const campo of ['nombres', 'apellidos'] as const) {
    if (!esNombreValido(normalizarNombre(pasajero?.[campo]))) {
      marcar(`pasajero.${campo}`, 'Usa de 1 a 60 letras, espacios, guion o apóstrofo.');
    }
  }

  const tipo = TIPOS_DOCUMENTO.find((t) => t.codigo === pasajero?.tipoDocumento)?.codigo;
  if (!tipo) {
    marcar('pasajero.tipoDocumento', 'Selecciona el tipo de documento: CC, CE o PA.');
  }

  const numero = pasajero?.numeroDocumento ?? '';
  if (!numero) {
    marcar('pasajero.numeroDocumento', 'Escribe el número de documento.');
  } else if (tipo && !DOCUMENTOS[tipo].patron.test(numero)) {
    marcar('pasajero.numeroDocumento', DOCUMENTOS[tipo].regla);
  }

  if (!SERVICIOS.some((s) => s.codigo === solicitud.codigoServicio)) {
    marcar('codigoServicio', 'Selecciona un código de servicio válido.');
  }

  if (solicitud.acompanante === null || solicitud.acompanante === undefined) {
    marcar('acompanante', 'Indica si viaja con acompañante.');
  }

  if ((solicitud.observaciones ?? '').length > OBSERVACIONES_MAXIMO) {
    marcar('observaciones', 'Las observaciones admiten hasta 200 caracteres.');
  }

  return errores;
}
```

#### Archivo: `web/src/app/validacion.spec.ts`

```ts
import casos from '../../../contratos/casos-validacion.json';
import { validarSolicitud } from './validacion';

describe('Validación igual a la del servidor (contratos/casos-validacion.json)', () => {
  it.each(casos.casos)('$nombre', ({ solicitud, camposConError }) => {
    const campos = validarSolicitud(solicitud).map((error) => error.campo);

    expect(campos.sort()).toEqual([...camposConError].sort());
  });
});
```


**Comprobación** (30 pruebas):

```powershell
npm --prefix web test
```

```powershell
git add .
git commit -m "feat(web): contrato y validacion compartida con el servidor"
```

## Paso 3. Borrador, sesión y formulario

**Qué hace y por qué:**
- **Signal Forms** (estable en Angular 22) con una sola función de reglas; los errores de la API se muestran junto a su campo.
- **Borrador en `sessionStorage`:** sobrevive a recargas sin quedar persistente en la tableta; se borra al guardar, descartar y cerrar turno; si tiene más de 30 min se descarta al volver a leerlo.
- **Sin duplicados:** no hay dos envíos a la vez, y el reintento es seguro porque la API reconoce el reenvío. Con fallo de red el mensaje dice que **no se sabe** si se guardó (el piloto decía «No se pudo guardar» aunque sí se había guardado, líneas 19–22).
- Datos personales: `autocomplete="off"` y `spellcheck="false"` (el navegador no los guarda ni los envía a correctores en línea).

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/app/borradores.ts", "web/src/app/sesion.ts", "web/src/app/solicitudes-api.ts", "web/src/app/formulario-solicitud.ts", "web/src/app/formulario-solicitud.html", "web/src/app/formulario-solicitud.spec.ts"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/app/borradores.ts`

```ts
import { Service } from '@angular/core';
import { DatosFormulario, formularioVacio } from './modelo';

const PREFIJO = 'asistencia.borrador.';
export const CLAVE_VUELO = 'asistencia.vuelo';
export const VIGENCIA_BORRADOR_MS = 30 * 60 * 1000;

/**
 * Conserva lo digitado si se recarga la pestaña o se cae la red, sin guardarlo de forma persistente:
 * sessionStorage solo vive en la pestaña y se borra al guardar, al descartar y al cerrar el turno.
 * Un borrador de más de 30 minutos se descarta al volver a leerlo (tabletas compartidas).
 */
@Service()
export class Borradores {
  leer(vuelo: string): DatosFormulario | null {
    const texto = sessionStorage.getItem(PREFIJO + vuelo);
    if (!texto) {
      return null;
    }

    const { guardadoEn, datos } = JSON.parse(texto) as { guardadoEn: number; datos: DatosFormulario };
    if (Date.now() - guardadoEn > VIGENCIA_BORRADOR_MS) {
      this.borrar(vuelo);
      return null;
    }

    return datos;
  }

  guardar(vuelo: string, datos: DatosFormulario): void {
    if (JSON.stringify(datos) === JSON.stringify(formularioVacio())) {
      this.borrar(vuelo);
      return;
    }

    sessionStorage.setItem(PREFIJO + vuelo, JSON.stringify({ guardadoEn: Date.now(), datos }));
  }

  borrar(vuelo: string): void {
    sessionStorage.removeItem(PREFIJO + vuelo);
  }

  borrarTodo(): void {
    Object.keys(sessionStorage)
      .filter((clave) => clave.startsWith(PREFIJO) || clave === CLAVE_VUELO)
      .forEach((clave) => sessionStorage.removeItem(clave));
  }
}
```

#### Archivo: `web/src/app/sesion.ts`

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject, Service, signal } from '@angular/core';
import { Borradores } from './borradores';

const TOKEN = 'asistencia.token';
const DUENO = 'asistencia.dueno';

/** Turno del agente. Vive en sessionStorage: desaparece al cerrar la pestaña. */
@Service()
export class Sesion {
  private readonly borradores = inject(Borradores);
  readonly token = signal(sessionStorage.getItem(TOKEN));

  iniciar(token: string): void {
    const dueno = sessionStorage.getItem(DUENO);
    if (dueno && dueno !== token) {
      this.borradores.borrarTodo(); // otra persona en la misma tableta: no ve lo digitado
    }
    sessionStorage.setItem(DUENO, token);
    sessionStorage.setItem(TOKEN, token);
    this.token.set(token);
  }

  /** El token dejó de servir: se pide de nuevo sin perder lo digitado. */
  vencer(): void {
    sessionStorage.removeItem(TOKEN);
    this.token.set(null);
  }

  cerrarTurno(): void {
    this.vencer();
    sessionStorage.removeItem(DUENO);
    this.borradores.borrarTodo();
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

#### Archivo: `web/src/app/solicitudes-api.ts`

```ts
import { HttpClient } from '@angular/common/http';
import { inject, Service } from '@angular/core';
import { Solicitud, SolicitudEntrada } from './modelo';

/** Muy por encima del p95 (≤ 400 ms) y alineado con los 10 s de la mensajería de aerolíneas. */
export const TIEMPO_LIMITE_MS = 10_000;

@Service()
export class SolicitudesApi {
  private readonly http = inject(HttpClient);

  listar(vuelo: string) {
    return this.http.get<{ elementos: Solicitud[] }>(this.ruta(vuelo), { timeout: TIEMPO_LIMITE_MS });
  }

  registrar(vuelo: string, solicitud: SolicitudEntrada) {
    return this.http.post<Solicitud>(this.ruta(vuelo), solicitud, { timeout: TIEMPO_LIMITE_MS });
  }

  // La URL solo lleva el código del vuelo: ningún dato personal.
  private ruta(vuelo: string): string {
    return `/api/v1/vuelos/${encodeURIComponent(vuelo)}/solicitudes-asistencia`;
  }
}
```

#### Archivo: `web/src/app/formulario-solicitud.ts`

```ts
import { HttpErrorResponse } from '@angular/common/http';
import { Component, effect, inject, input, OnInit, output, signal } from '@angular/core';
import { FieldState, FieldTree, form, FormField, FormRoot, TreeValidationResult, validateTree } from '@angular/forms/signals';
import { firstValueFrom } from 'rxjs';
import { Borradores } from './borradores';
import { aEntrada, DatosFormulario, ErrorApi, formularioVacio, SERVICIOS, TIPOS_DOCUMENTO } from './modelo';
import { Sesion } from './sesion';
import { SolicitudesApi } from './solicitudes-api';
import { OBSERVACIONES_MAXIMO, validarSolicitud } from './validacion';

interface Aviso {
  tipo: 'exito' | 'info' | 'error';
  texto: string;
}

// Orden visual de los campos, con la misma ruta que usa la API en sus errores.
const CAMPOS = [
  'pasajero.nombres',
  'pasajero.apellidos',
  'pasajero.tipoDocumento',
  'pasajero.numeroDocumento',
  'codigoServicio',
  'acompanante',
  'observaciones',
] as const;

@Component({
  selector: 'app-formulario-solicitud',
  imports: [FormField, FormRoot],
  templateUrl: './formulario-solicitud.html',
})
export class FormularioSolicitud implements OnInit {
  readonly vuelo = input.required<string>();
  readonly registrada = output<void>();

  private readonly api = inject(SolicitudesApi);
  private readonly borradores = inject(Borradores);
  private readonly sesion = inject(Sesion);
  private listo = false;

  protected readonly servicios = SERVICIOS;
  protected readonly tipos = TIPOS_DOCUMENTO;
  protected readonly maximoObservaciones = OBSERVACIONES_MAXIMO;
  protected readonly aviso = signal<Aviso | null>(null);
  protected readonly datos = signal<DatosFormulario>(formularioVacio());

  protected readonly formulario = form(
    this.datos,
    (ruta) => {
      // Una sola fuente de reglas: la misma función que se compara con el servidor.
      validateTree(ruta, ({ value, fieldTreeOf }) => {
        const rutas = {
          'pasajero.nombres': ruta.pasajero.nombres,
          'pasajero.apellidos': ruta.pasajero.apellidos,
          'pasajero.tipoDocumento': ruta.pasajero.tipoDocumento,
          'pasajero.numeroDocumento': ruta.pasajero.numeroDocumento,
          codigoServicio: ruta.codigoServicio,
          acompanante: ruta.acompanante,
          observaciones: ruta.observaciones,
        };

        return validarSolicitud(aEntrada(value())).map((error) => ({
          kind: 'regla',
          message: error.mensaje,
          fieldTree: fieldTreeOf(rutas[error.campo as keyof typeof rutas]),
        }));
      });
    },
    {
      submission: {
        action: () => this.enviar(),
        onInvalid: () => this.enfocarPrimerError(),
      },
    },
  );

  constructor() {
    effect(() => {
      const datos = this.datos();
      if (this.listo) {
        this.borradores.guardar(this.vuelo(), datos);
      }
    });
  }

  ngOnInit(): void {
    const borrador = this.borradores.leer(this.vuelo());
    if (borrador) {
      this.datos.set(borrador);
      this.aviso.set({ tipo: 'info', texto: 'Recuperamos lo que había digitado. Revise y guarde.' });
    }
    this.listo = true;
  }

  protected conError(campo: FieldState<string>): boolean {
    return campo.touched() && campo.invalid();
  }

  protected mensaje(campo: FieldState<string>): string {
    return campo.errors()[0]?.message ?? '';
  }

  protected descartar(): void {
    this.formulario().reset(formularioVacio());
    this.borradores.borrar(this.vuelo());
    this.aviso.set({ tipo: 'info', texto: 'Se descartó lo digitado.' });
  }

  // submit() de Signal Forms no admite dos envíos a la vez: pulsar Guardar de nuevo no duplica.
  private async enviar(): Promise<TreeValidationResult> {
    this.aviso.set(null);
    try {
      const creada = await firstValueFrom(this.api.registrar(this.vuelo(), aEntrada(this.datos())));
      this.formulario().reset(formularioVacio());
      this.borradores.borrar(this.vuelo());
      const estado = creada.estado === 'CONFIRMADA' ? 'confirmada' : 'mejor esfuerzo (fuera del plazo de 48 h)';
      this.aviso.set({ tipo: 'exito', texto: `Solicitud ${creada.id} registrada: ${estado}.` });
      this.registrada.emit();

      return undefined;
    } catch (error) {
      return this.manejarError(error);
    }
  }

  private manejarError(error: unknown): TreeValidationResult {
    const respuesta = error instanceof HttpErrorResponse ? error : null;
    const cuerpo = respuesta?.error as ErrorApi | null | undefined;

    if (respuesta?.status === 400 && cuerpo?.campos?.length) {
      this.aviso.set({ tipo: 'error', texto: 'Revise los campos marcados.' });
      const conocidos = cuerpo.campos.filter((c) => this.campo(c.campo));
      setTimeout(() => this.campo(conocidos[0]?.campo)?.().focusBoundControl());

      return conocidos.map((c) => ({ kind: 'api', message: c.mensaje, fieldTree: this.campo(c.campo)! }));
    }

    if (respuesta?.status === 401) {
      this.sesion.vencer();
      return undefined;
    }

    const incierto = !respuesta || respuesta.status === 0 || respuesta.status >= 500;
    this.aviso.set({
      tipo: 'error',
      texto: incierto
        ? 'No sabemos si la solicitud se guardó. Sus datos siguen aquí: puede reintentar sin duplicarla.'
        : (cuerpo?.mensaje ?? 'No pudimos registrar la solicitud.'),
    });

    return undefined;
  }

  private campo(nombre: string | undefined): FieldTree<string> | undefined {
    const f = this.formulario;
    const campos: Record<string, FieldTree<string>> = {
      'pasajero.nombres': f.pasajero.nombres,
      'pasajero.apellidos': f.pasajero.apellidos,
      'pasajero.tipoDocumento': f.pasajero.tipoDocumento,
      'pasajero.numeroDocumento': f.pasajero.numeroDocumento,
      codigoServicio: f.codigoServicio,
      acompanante: f.acompanante,
      observaciones: f.observaciones,
    };

    return nombre ? campos[nombre] : undefined;
  }

  private enfocarPrimerError(): void {
    const primero = CAMPOS.find((nombre) => this.campo(nombre)!().invalid());
    this.campo(primero)?.().focusBoundControl();
    this.aviso.set({ tipo: 'error', texto: 'Revise los campos marcados.' });
  }
}
```

#### Archivo: `web/src/app/formulario-solicitud.html`

```html
<section aria-labelledby="titulo-formulario">
  <h2 id="titulo-formulario">Registrar solicitud del vuelo {{ vuelo() }}</h2>
  <p class="ayuda">Todos los campos son obligatorios, excepto las observaciones.</p>

  <div role="status">
    @if (aviso(); as a) {
      <p class="aviso aviso-{{ a.tipo }}">{{ a.texto }}</p>
    }
  </div>

  <form [formRoot]="formulario">
    <fieldset>
      <legend>Pasajero</legend>
      <div class="rejilla">
        @let nombres = formulario.pasajero.nombres();
        <div class="campo">
          <label for="nombres">Nombres</label>
          <input id="nombres" [formField]="formulario.pasajero.nombres" autocomplete="off" spellcheck="false"
            aria-required="true" [attr.aria-invalid]="conError(nombres)"
            [attr.aria-describedby]="conError(nombres) ? 'nombres-error' : null" />
          @if (conError(nombres)) {
            <p id="nombres-error" class="error">{{ mensaje(nombres) }}</p>
          }
        </div>

        @let apellidos = formulario.pasajero.apellidos();
        <div class="campo">
          <label for="apellidos">Apellidos</label>
          <input id="apellidos" [formField]="formulario.pasajero.apellidos" autocomplete="off" spellcheck="false"
            aria-required="true" [attr.aria-invalid]="conError(apellidos)"
            [attr.aria-describedby]="conError(apellidos) ? 'apellidos-error' : null" />
          @if (conError(apellidos)) {
            <p id="apellidos-error" class="error">{{ mensaje(apellidos) }}</p>
          }
        </div>

        @let tipo = formulario.pasajero.tipoDocumento();
        <div class="campo">
          <label for="tipoDocumento">Tipo de documento</label>
          <select id="tipoDocumento" [formField]="formulario.pasajero.tipoDocumento" aria-required="true"
            [attr.aria-invalid]="conError(tipo)" [attr.aria-describedby]="conError(tipo) ? 'tipoDocumento-error' : null">
            <option value="">Seleccione</option>
            @for (t of tipos; track t.codigo) {
              <option [value]="t.codigo">{{ t.nombre }} ({{ t.codigo }})</option>
            }
          </select>
          @if (conError(tipo)) {
            <p id="tipoDocumento-error" class="error">{{ mensaje(tipo) }}</p>
          }
        </div>

        @let numero = formulario.pasajero.numeroDocumento();
        <div class="campo">
          <label for="numeroDocumento">Número de documento</label>
          <input id="numeroDocumento" [formField]="formulario.pasajero.numeroDocumento" autocomplete="off"
            spellcheck="false" autocapitalize="characters" aria-required="true" [attr.aria-invalid]="conError(numero)"
            [attr.aria-describedby]="conError(numero) ? 'numeroDocumento-error' : null" />
          @if (conError(numero)) {
            <p id="numeroDocumento-error" class="error">{{ mensaje(numero) }}</p>
          }
        </div>
      </div>
    </fieldset>

    @let servicio = formulario.codigoServicio();
    <div class="campo">
      <label for="codigoServicio">Servicio requerido</label>
      <select id="codigoServicio" [formField]="formulario.codigoServicio" aria-required="true"
        [attr.aria-invalid]="conError(servicio)" [attr.aria-describedby]="conError(servicio) ? 'codigoServicio-error' : null">
        <option value="">Seleccione</option>
        @for (s of servicios; track s.codigo) {
          <option [value]="s.codigo">{{ s.codigo }}: {{ s.nombre }}</option>
        }
      </select>
      @if (conError(servicio)) {
        <p id="codigoServicio-error" class="error">{{ mensaje(servicio) }}</p>
      }
    </div>

    @let acompanante = formulario.acompanante();
    <fieldset>
      <legend>¿Viaja con acompañante?</legend>
      <label class="opcion">
        <input id="acompanante-si" type="radio" value="si" [formField]="formulario.acompanante"
          [attr.aria-describedby]="conError(acompanante) ? 'acompanante-error' : null" />
        Sí
      </label>
      <label class="opcion">
        <input id="acompanante-no" type="radio" value="no" [formField]="formulario.acompanante"
          [attr.aria-describedby]="conError(acompanante) ? 'acompanante-error' : null" />
        No
      </label>
      @if (conError(acompanante)) {
        <p id="acompanante-error" class="error">{{ mensaje(acompanante) }}</p>
      }
    </fieldset>

    @let observaciones = formulario.observaciones();
    <div class="campo">
      <label for="observaciones">Observaciones (opcional)</label>
      <textarea id="observaciones" rows="3" [formField]="formulario.observaciones" autocomplete="off" spellcheck="false"
        [attr.aria-invalid]="conError(observaciones)"
        [attr.aria-describedby]="'observaciones-ayuda' + (conError(observaciones) ? ' observaciones-error' : '')"></textarea>
      <p id="observaciones-ayuda" class="ayuda">{{ datos().observaciones.length }} de {{ maximoObservaciones }} caracteres</p>
      @if (conError(observaciones)) {
        <p id="observaciones-error" class="error">{{ mensaje(observaciones) }}</p>
      }
    </div>

    <div class="acciones">
      <!-- aria-disabled y no disabled: el botón no pierde el foco mientras se envía. -->
      <button type="submit" [attr.aria-disabled]="formulario().submitting()">
        {{ formulario().submitting() ? 'Guardando…' : 'Guardar' }}
      </button>
      <button type="button" class="secundario" (click)="descartar()">Descartar</button>
    </div>
  </form>
</section>
```

#### Archivo: `web/src/app/formulario-solicitud.spec.ts`

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { FormularioSolicitud } from './formulario-solicitud';

const URL = '/api/v1/vuelos/AN8120/solicitudes-asistencia';
// Con una petición pendiente whenStable() no termina: se espera un ciclo.
const ciclo = () => new Promise((resolver) => setTimeout(resolver));

describe('FormularioSolicitud', () => {
  let http: HttpTestingController;

  beforeEach(() => {
    sessionStorage.clear();
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
    http = TestBed.inject(HttpTestingController);
  });

  async function crear() {
    const fixture = TestBed.createComponent(FormularioSolicitud);
    fixture.componentRef.setInput('vuelo', 'AN8120');
    await fixture.whenStable();
    return fixture;
  }

  const control = (fixture: ComponentFixture<unknown>, id: string) =>
    (fixture.nativeElement as HTMLElement).querySelector<HTMLInputElement>(`#${id}`)!;
  const texto = (fixture: ComponentFixture<unknown>) => (fixture.nativeElement as HTMLElement).textContent ?? '';

  function escribir(fixture: ComponentFixture<unknown>, id: string, valor: string) {
    const elemento = control(fixture, id);
    elemento.value = valor;
    elemento.dispatchEvent(new Event('input'));
    elemento.dispatchEvent(new Event('change'));
  }

  async function llenar(fixture: ComponentFixture<unknown>) {
    escribir(fixture, 'nombres', 'Liam');
    escribir(fixture, 'apellidos', "O'Connor");
    escribir(fixture, 'tipoDocumento', 'PA');
    escribir(fixture, 'numeroDocumento', 'XK4827731');
    escribir(fixture, 'codigoServicio', 'BLND');
    control(fixture, 'acompanante-no').click();
    escribir(fixture, 'observaciones', 'Prefiere indicaciones verbales <sin perro guía>.');
    await fixture.whenStable();
  }

  // Tras responder la API: deja que termine el envío y se actualice la pantalla.
  async function asentar(fixture: ComponentFixture<unknown>) {
    await ciclo();
    await fixture.whenStable();
  }

  async function guardar(fixture: ComponentFixture<unknown>) {
    (fixture.nativeElement as HTMLElement).querySelector('form')!.dispatchEvent(new Event('submit', { cancelable: true }));
    await ciclo();
  }

  it('conserva lo digitado al recargar la pestaña', async () => {
    const antes = await crear();
    await llenar(antes);
    antes.destroy();

    const despues = await crear();

    expect(control(despues, 'nombres').value).toBe('Liam');
    expect(control(despues, 'numeroDocumento').value).toBe('XK4827731');
    expect(texto(despues)).toContain('Recuperamos lo que había digitado');
  });

  it('no envía datos inválidos y lleva el foco al primer error', async () => {
    const fixture = await crear();

    await guardar(fixture);
    await fixture.whenStable();

    http.expectNone(URL);
    expect(control(fixture, 'nombres').getAttribute('aria-invalid')).toBe('true');
    expect(document.activeElement?.id).toBe('nombres');
  });

  it('si la red falla conserva los datos y permite reintentar', async () => {
    const fixture = await crear();
    await llenar(fixture);

    await guardar(fixture);
    await guardar(fixture); // segundo clic mientras se envía: no sale otra petición
    http.expectOne(URL).error(new ProgressEvent('error'));
    await asentar(fixture);

    expect(texto(fixture)).toContain('No sabemos si la solicitud se guardó');
    expect(control(fixture, 'nombres').value).toBe('Liam');
    expect(sessionStorage.getItem('asistencia.borrador.AN8120')).toContain('XK4827731');
  });

  it('muestra junto a su campo los errores de la API', async () => {
    const fixture = await crear();
    await llenar(fixture);

    await guardar(fixture);
    http.expectOne(URL).flush(
      { codigo: 'VALIDACION', mensaje: 'Revisa', campos: [{ campo: 'pasajero.numeroDocumento', mensaje: 'Documento rechazado.' }] },
      { status: 400, statusText: 'Bad Request' },
    );
    await asentar(fixture);

    const numero = control(fixture, 'numeroDocumento');
    expect(numero.getAttribute('aria-describedby')).toBe('numeroDocumento-error');
    expect(control(fixture, 'numeroDocumento-error').textContent).toContain('Documento rechazado.');
  });

  it('al registrar envía el contrato, borra el borrador y limpia el formulario', async () => {
    const fixture = await crear();
    await llenar(fixture);

    await guardar(fixture);
    const peticion = http.expectOne(URL);
    expect(peticion.request.body.acompanante).toBe(false);
    peticion.flush({ id: 'SA-1', estado: 'CONFIRMADA' }, { status: 201, statusText: 'Created' });
    await asentar(fixture);

    expect(texto(fixture)).toContain('Solicitud SA-1 registrada');
    expect(control(fixture, 'nombres').value).toBe('');
    expect(sessionStorage.getItem('asistencia.borrador.AN8120')).toBeNull();
  });
});
```


**Comprobación** (35 pruebas):

```powershell
npm --prefix web test
```

```powershell
git add .
git commit -m "feat(web): formulario accesible con borrador y reintento seguro"
```

## Paso 4. Lista, pantalla y accesibilidad

**Qué hace y por qué:**
- Consulta cada 5 s **sin repetir el incidente:** nunca dos a la vez, espera creciente con variación ante fallos, nada si la pestaña está oculta, y botón para pausar (WCAG 2.2.2).
- Las observaciones se muestran con interpolación: tal cual, sin interpretar HTML.
- Teclado y lector de pantalla: etiquetas, errores asociados, foco al primer error, tabla con encabezados, enlace de salto, anuncios solo cuando cambia la cantidad.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/app/lista-solicitudes.ts", "web/src/app/lista-solicitudes.html", "web/src/app/app.ts", "web/src/app/app.html", "web/src/app/app.config.ts", "web/src/app/app.spec.ts", "web/src/styles.css", "web/src/index.html", "web/proxy.conf.json"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/app/lista-solicitudes.ts`

```ts
import { DatePipe } from '@angular/common';
import { HttpErrorResponse } from '@angular/common/http';
import { Component, DestroyRef, inject, input, OnInit, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { catchError, defer, of, race, repeat, Subject, tap, timer } from 'rxjs';
import { ErrorApi, Solicitud } from './modelo';
import { Sesion } from './sesion';
import { SolicitudesApi } from './solicitudes-api';

export const CADA_MS = 5_000;
const MAXIMO_MS = 30_000;

@Component({
  selector: 'app-lista-solicitudes',
  imports: [DatePipe],
  templateUrl: './lista-solicitudes.html',
})
export class ListaSolicitudes implements OnInit {
  readonly vuelo = input.required<string>();

  private readonly api = inject(SolicitudesApi);
  private readonly sesion = inject(Sesion);
  private readonly alDestruir = inject(DestroyRef);
  private readonly pedirAhora = new Subject<void>();
  private forzar = false;
  private fallos = 0;

  protected readonly elementos = signal<Solicitud[]>([]);
  protected readonly actualizadaEn = signal<Date | null>(null);
  protected readonly error = signal<string | null>(null);
  protected readonly pausada = signal(false);
  protected readonly anuncio = signal('');

  /**
   * Consulta cada 5 s sin repetir lo que causó el incidente: nunca hay dos consultas a la vez,
   * ante fallos espera cada vez más (con variación), y no consulta si la pestaña está oculta.
   */
  ngOnInit(): void {
    defer(() => {
      const omitir = !this.forzar && (this.pausada() || document.visibilityState === 'hidden');
      this.forzar = false;
      return omitir ? of(null) : this.api.listar(this.vuelo());
    })
      .pipe(
        tap((respuesta) => respuesta && this.recibir(respuesta.elementos)),
        catchError((error: unknown) => {
          this.fallar(error);
          return of(null);
        }),
        repeat({ delay: () => race(timer(this.espera()), this.pedirAhora) }),
        takeUntilDestroyed(this.alDestruir),
      )
      .subscribe();
  }

  actualizar(): void {
    this.forzar = true;
    this.pedirAhora.next();
  }

  protected alternarPausa(): void {
    this.pausada.update((pausada) => !pausada);
  }

  private espera(): number {
    const base = Math.min(CADA_MS * 2 ** this.fallos, MAXIMO_MS);
    return base * (0.9 + Math.random() * 0.2);
  }

  private recibir(elementos: Solicitud[]): void {
    if (!this.actualizadaEn() || elementos.length !== this.elementos().length) {
      this.anuncio.set(`${elementos.length} solicitudes en el vuelo.`); // solo se anuncian cambios
    }
    this.elementos.set(elementos);
    this.actualizadaEn.set(new Date());
    this.error.set(null);
    this.fallos = 0;
  }

  // Un fallo no vacía la lista: se mantiene lo último que se vio.
  private fallar(error: unknown): void {
    this.fallos++;
    const respuesta = error instanceof HttpErrorResponse ? error : null;
    if (respuesta?.status === 401) {
      this.sesion.vencer();
    } else if (respuesta?.status === 403 || respuesta?.status === 404) {
      this.elementos.set([]);
      this.error.set((respuesta.error as ErrorApi).mensaje);
    } else {
      this.error.set('Sin conexión con el servidor. Se muestran los datos de la última consulta.');
    }
  }
}
```

#### Archivo: `web/src/app/lista-solicitudes.html`

```html
<section aria-labelledby="titulo-lista">
  <h2 id="titulo-lista">Solicitudes del vuelo {{ vuelo() }}</h2>

  <div class="acciones">
    <button type="button" class="secundario" (click)="actualizar()">Actualizar ahora</button>
    <button type="button" class="secundario" (click)="alternarPausa()">
      {{ pausada() ? 'Reanudar actualización automática' : 'Pausar actualización automática' }}
    </button>
    @if (actualizadaEn(); as hora) {
      <span>Actualizada a las {{ hora | date: 'HH:mm:ss' : '-0500' }}</span>
    }
  </div>

  <p class="visualmente-oculto" role="status">{{ anuncio() }}</p>

  @if (error()) {
    <p class="aviso aviso-error" role="alert">{{ error() }}</p>
  }

  @if (elementos().length) {
    <div class="tabla" tabindex="0" role="region" aria-label="Tabla de solicitudes">
      <table>
        <caption>{{ elementos().length }} solicitudes, la más reciente primero</caption>
        <thead>
          <tr>
            <th scope="col">Solicitud</th>
            <th scope="col">Pasajero</th>
            <th scope="col">Servicio</th>
            <th scope="col">Acompañante</th>
            <th scope="col">Estado</th>
            <th scope="col">Observaciones</th>
          </tr>
        </thead>
        <tbody>
          @for (s of elementos(); track s.id) {
            <tr>
              <th scope="row">{{ s.id }}<br /><small>{{ s.registradaEn | date: 'dd/MM HH:mm' : '-0500' }}</small></th>
              <td>{{ s.pasajero.nombreCompleto }}<br /><small>{{ s.pasajero.documentoEnmascarado }}</small></td>
              <td>{{ s.codigoServicio }}</td>
              <td>{{ s.acompanante ? 'Sí' : 'No' }}</td>
              <td>
                <span class="estado" [class.estado-tarde]="s.estado !== 'CONFIRMADA'">
                  {{ s.estado === 'CONFIRMADA' ? 'Confirmada' : 'Mejor esfuerzo' }}
                </span>
              </td>
              <!-- Interpolación: el texto se muestra tal cual y nunca se interpreta como HTML. -->
              <td class="observaciones">{{ s.observaciones }}</td>
            </tr>
          }
        </tbody>
      </table>
    </div>
  } @else if (actualizadaEn() && !error()) {
    <p>Este vuelo aún no tiene solicitudes.</p>
  }
</section>
```

#### Archivo: `web/src/app/app.ts`

```ts
import { Component, inject, signal } from '@angular/core';
import { CLAVE_VUELO } from './borradores';
import { FormularioSolicitud } from './formulario-solicitud';
import { ListaSolicitudes } from './lista-solicitudes';
import { Sesion } from './sesion';

@Component({
  selector: 'app-root',
  imports: [FormularioSolicitud, ListaSolicitudes],
  templateUrl: './app.html',
})
export class App {
  protected readonly sesion = inject(Sesion);
  // El vuelo elegido se recuerda en la pestaña para volver a él tras una recarga.
  protected readonly vuelo = signal(sessionStorage.getItem(CLAVE_VUELO) ?? '');

  protected iniciarTurno(evento: Event, campo: HTMLInputElement): void {
    evento.preventDefault();
    const token = campo.value.trim();
    if (token) {
      this.sesion.iniciar(token);
      this.vuelo.set(sessionStorage.getItem(CLAVE_VUELO) ?? '');
      campo.value = '';
    }
  }

  protected consultar(evento: Event, campo: HTMLInputElement): void {
    evento.preventDefault();
    const codigo = campo.value.trim().toUpperCase();
    if (codigo) {
      sessionStorage.setItem(CLAVE_VUELO, codigo);
      this.vuelo.set(codigo);
    }
  }

  protected cerrarTurno(): void {
    this.sesion.cerrarTurno();
    this.vuelo.set('');
  }
}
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

#### Archivo: `web/src/app/app.config.ts`

```ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { autenticacion } from './sesion';

export const appConfig: ApplicationConfig = {
  providers: [provideBrowserGlobalErrorListeners(), provideHttpClient(withInterceptors([autenticacion]))],
};
```

#### Archivo: `web/src/app/app.spec.ts`

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import axe from 'axe-core';
import { App } from './app';

describe('Pantalla del agente', () => {
  async function abrir() {
    sessionStorage.clear();
    sessionStorage.setItem('asistencia.token', 'token-de-prueba');
    sessionStorage.setItem('asistencia.vuelo', 'AN8120');
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
    const fixture = TestBed.createComponent(App);
    document.body.appendChild(fixture.nativeElement);
    fixture.autoDetectChanges();
    await new Promise((resolver) => setTimeout(resolver));
    TestBed.inject(HttpTestingController)
      .expectOne('/api/v1/vuelos/AN8120/solicitudes-asistencia')
      .flush({
        elementos: [{
          id: 'SA-1', codigoVuelo: 'AN8120', estado: 'CONFIRMADA', registradaEn: '2026-11-28T10:00:00-05:00',
          pasajero: { nombreCompleto: "Liam O'Connor", documentoEnmascarado: 'PA •••••7731' },
          codigoServicio: 'BLND', acompanante: false, observaciones: 'Prefiere indicaciones verbales <sin perro guía>.',
        }],
      });
    await fixture.whenStable();
    return fixture.nativeElement as HTMLElement;
  }

  it('muestra las observaciones tal como se escribieron', async () => {
    const pantalla = await abrir();

    expect(pantalla.querySelector('.observaciones')!.textContent).toContain('<sin perro guía>');
    expect(pantalla.querySelector('.observaciones')!.children.length).toBe(0);
  });

  it('no tiene fallos de accesibilidad detectables con axe (WCAG 2.2 AA), también con errores visibles', async () => {
    const pantalla = await abrir();
    pantalla.querySelector<HTMLFormElement>('app-formulario-solicitud form')!
      .dispatchEvent(new Event('submit', { cancelable: true }));
    await new Promise((resolver) => setTimeout(resolver));

    const resultado = await axe.run(document.body, {
      runOnly: { type: 'tag', values: ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'] },
      rules: { 'color-contrast': { enabled: false } }, // jsdom no calcula colores: se revisa en el navegador
    });

    expect(pantalla.querySelectorAll('.error').length).toBeGreaterThan(0);
    expect(resultado.violations.map((v) => `${v.id}: ${v.nodes.map((n) => n.target).join(' ')}`)).toEqual([]);
  });
});
```

#### Archivo: `web/src/styles.css`

```css
/* HTML nativo, contraste AA, foco visible y controles de 44 px para tabletas. */
:root { font-family: system-ui, 'Segoe UI', sans-serif; color: #1a1a1a; background: #fff; }
body { margin: 0; line-height: 1.5; }
header { display: flex; justify-content: space-between; align-items: center; padding: 0.5rem 1.5rem; background: #0b3a66; color: #fff; }
h1 { font-size: 1.25rem; margin: 0; }
main { padding: 1rem 1.5rem 3rem; max-width: 1200px; margin: 0 auto; }
h2 { font-size: 1.15rem; }
fieldset { border: 1px solid #767676; border-radius: 6px; margin: 0 0 1rem; padding: 0.75rem 1rem; }
legend { font-weight: 600; padding: 0 0.25rem; }
.rejilla { display: grid; grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr)); gap: 0 1rem; }
.campo { display: flex; flex-direction: column; margin-bottom: 0.75rem; }
label { font-weight: 600; }
input, select, textarea, button { font: inherit; min-height: 44px; box-sizing: border-box; }
input:not([type='radio']), select, textarea { border: 1px solid #595959; border-radius: 6px; padding: 0.4rem 0.6rem; }
input[type='radio'] { width: 24px; height: 24px; vertical-align: middle; }
.opcion { display: inline-flex; align-items: center; gap: 0.4rem; min-height: 44px; margin-right: 1.5rem; font-weight: 400; }
[aria-invalid='true'] { border-color: #a4001d !important; border-width: 2px !important; }
.error { color: #a4001d; margin: 0.25rem 0 0; font-weight: 600; }
.ayuda { color: #4d4d4d; margin: 0.25rem 0 0; font-size: 0.9rem; }
button { border: 2px solid #0b5cad; border-radius: 6px; background: #0b5cad; color: #fff; padding: 0.4rem 1.25rem; cursor: pointer; }
button.secundario { background: #fff; color: #0b3a66; }
button[aria-disabled='true'] { opacity: 0.75; cursor: progress; }
:focus-visible { outline: 3px solid #b35c00; outline-offset: 2px; }
.acciones, .vuelo, .turno { display: flex; flex-wrap: wrap; gap: 0.75rem; align-items: center; margin: 0.5rem 0 1rem; }
.aviso { border-left: 6px solid; border-radius: 4px; padding: 0.6rem 0.9rem; }
.aviso-exito { border-color: #146c2e; background: #e8f5ec; }
.aviso-info { border-color: #0b5cad; background: #e8f1fb; }
.aviso-error { border-color: #a4001d; background: #fdecef; }
.tabla { overflow: auto; max-height: 70vh; }
table { border-collapse: collapse; width: 100%; }
caption { text-align: left; padding-bottom: 0.5rem; }
th, td { border-bottom: 1px solid #c4c4c4; padding: 0.5rem; text-align: left; vertical-align: top; }
thead th { position: sticky; top: 0; background: #f0f3f7; }
.observaciones { white-space: pre-wrap; overflow-wrap: anywhere; }
.estado { display: inline-block; border-radius: 999px; padding: 0 0.6rem; background: #e8f5ec; color: #0f5323; font-weight: 600; }
.estado-tarde { background: #fff1d6; color: #6b3d00; }
.salto { position: absolute; left: -999rem; }
.salto:focus { left: 1rem; top: 0.5rem; background: #fff; color: #0b3a66; padding: 0.5rem; z-index: 1; }
.visualmente-oculto { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
```

#### Archivo: `web/src/index.html`

```html
<!doctype html>
<html lang="es-CO">
  <head>
    <meta charset="utf-8" />
    <title>Asistencia a pasajeros</title>
    <base href="/" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link rel="icon" type="image/x-icon" href="favicon.ico" />
  </head>
  <body>
    <app-root></app-root>
  </body>
</html>
```

#### Archivo: `web/proxy.conf.json`

```json
{
  "/api": {
    "target": "http://localhost:5080",
    "secure": false
  }
}
```


El archivo `app.css` ya no se usa:

```powershell
Remove-Item web/src/app/app.css
```

**Comprobación** (35 pruebas, incluida la de accesibilidad con axe):

```powershell
npm --prefix web test
```

```powershell
git add .
git commit -m "feat(web): lista con actualizacion resiliente y revision de accesibilidad"
```

## Paso 5. Un solo comando, README y prueba en el navegador

Reemplace `README.md` y cree `package.json` en la **raíz**:

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "package.json", "README.md"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `package.json`

```json
{
  "name": "asistencia",
  "private": true,
  "scripts": {
    "test": "dotnet test && npm --prefix web test",
    "api": "dotnet run --project src/Asistencia.Api",
    "web": "npm --prefix web start"
  }
}
```

#### Archivo: `README.md`

````markdown
# Asistencia a pasajeros — corte vertical

Registro y consulta de solicitudes de asistencia por vuelo: API en .NET 10 (hexagonal, SQLite) e interfaz en Angular 22.

## Requisitos

- SDK de .NET 10 (`dotnet --version` muestra `10.0.x`)
- Node.js 22.22.3 o superior (línea 22), o 24.15.0 o superior
- Git

## Instalar y ejecutar

```powershell
dotnet tool restore
npm --prefix web install
```

En dos terminales, desde la raíz:

```powershell
npm run api    # API en http://localhost:5080
npm run web    # interfaz en http://localhost:4200
```

Abra `http://localhost:4200`, escriba el token del agente y consulte el vuelo `AN8120`.

En desarrollo, al arrancar crea la base `src/Asistencia.Api/asistencia.db`, aplica las migraciones y, si está vacía, siembra los vuelos de ejemplo y 412 solicitudes sintéticas en AN8120.

Las horas de los vuelos son relativas al momento de sembrar. Para sembrar de nuevo con la hora actual (con la API detenida):

```powershell
dotnet run --project src/Asistencia.Api -- sembrar
```

## Usuarios simulados (solo desarrollo)

| Token | Rol | Puede |
|---|---|---|
| `token-agente-andina-desarrollo` | `AGENTE_AEROLINEA` (AN) | registrar y consultar vuelos AN |
| `token-coordinador-desarrollo` | `COORDINADOR` | consultar todos los vuelos; no registra |

Están en `src/Asistencia.Api/appsettings.Development.json`. Fuera de desarrollo no hay usuarios configurados, así que todo responde 401.

## Probar a mano (PowerShell)

```powershell
$agente = @{ Authorization = "Bearer token-agente-andina-desarrollo" }
$url = "http://localhost:5080/api/v1/vuelos/AN8120/solicitudes-asistencia"

# Consultar
(Invoke-RestMethod $url -Headers $agente).elementos.Count

# Registrar
$cuerpo = @{
  pasajero = @{ nombres = "Liam"; apellidos = "O'Connor"; tipoDocumento = "PA"; numeroDocumento = "XK4827731" }
  codigoServicio = "BLND"; acompanante = $false
  observaciones = "Prefiere indicaciones verbales <sin perro guía>."
} | ConvertTo-Json
Invoke-RestMethod -Method Post $url -Headers $agente -ContentType "application/json; charset=utf-8" `
  -Body ([Text.Encoding]::UTF8.GetBytes($cuerpo))
```

## Contrato

Base `/api/v1`.

| Método y ruta | Respuesta |
|---|---|
| `POST /vuelos/{codigoVuelo}/solicitudes-asistencia` | `201` con la solicitud |
| `GET /vuelos/{codigoVuelo}/solicitudes-asistencia` | `200 {"elementos": [...]}`, lo más reciente primero |

Errores: `{"codigo": "...", "mensaje": "...", "campos": [{"campo": "pasajero.numeroDocumento", "mensaje": "..."}]}`

| Estado | `codigo` | Cuándo |
|---|---|---|
| 400 | `VALIDACION` | datos inválidos o JSON ilegible |
| 401 | `NO_AUTENTICADO` | sin token válido |
| 403 | `SIN_PERMISO` | el coordinador registra, o el vuelo es de otra aerolínea |
| 404 | `VUELO_NO_EXISTE` | |
| 409 | `SOLICITUD_DUPLICADA` | ya existe ese pasajero y servicio en el vuelo, con datos distintos (extensión) |
| 413 | `VALIDACION` | cuerpo de más de 16 KB |
| 422 | `VUELO_CERRADO` | el vuelo salió |
| 500 | `ERROR_INTERNO` | sin detalles internos (extensión) |

Reenvíos: repetir un `POST` idéntico devuelve `201` con la solicitud original (mismo `id`), sin duplicarla.

## Pruebas

Todas (servidor y cliente), con un solo comando desde la raíz:

```powershell
npm test
```

Incluye la validación compartida en las dos capas, la revisión de accesibilidad con axe (WCAG 2.2 AA, sin contraste de color, que se revisa en el navegador) y la medición de rendimiento.

Medición de rendimiento con las cifras a la vista (p95 con 412 solicitudes y 14 clientes simultáneos):

```powershell
dotnet test -c Release --filter Categoria=Rendimiento --logger "console;verbosity=detailed"
```

## Estructura

```text
src/Asistencia.Domain          reglas de negocio, sin dependencias
src/Asistencia.Application     casos de uso y puertos
src/Asistencia.Infrastructure  adaptador de salida: EF Core + SQLite, migraciones y semilla
src/Asistencia.Api             adaptador de entrada: HTTP, autenticación y errores
tests/Asistencia.Tests         dominio, validación compartida, API, privacidad y rendimiento
web/                           interfaz Angular 22 y sus pruebas
contratos/                     casos de validación que comparten servidor y cliente
```

## Migraciones

```powershell
dotnet ef migrations add NombreDelCambio --project src/Asistencia.Infrastructure --startup-project src/Asistencia.Api --output-dir Persistencia/Migraciones
```
````


```powershell
npm test
```

Deben pasar **63** pruebas del servidor y **35** del cliente.

En dos terminales: `npm run api` y `npm run web`. Abra `http://localhost:4200`, use el token `token-agente-andina-desarrollo` y el vuelo `AN8120`. Compruebe:

1. Solo con teclado (`Tab`, `Enter`): iniciar turno, consultar, llenar y guardar. Con el lector de pantalla de Windows (`Ctrl+Win+Enter`) se oyen etiquetas y errores.
2. Escriba datos, recargue (`F5`): siguen ahí.
3. Detenga la API, pulse Guardar: aparece «No sabemos si se guardó»; arránquela y reintente: se registra una sola vez.
4. Contraste y tamaño en 1280×800 (herramientas del navegador, `Ctrl+Shift+M`).

<!-- manual -->
```powershell
git add .
git commit -m "docs: un solo comando de pruebas y README"
git tag parte-2
```

## Si algo falla

| Síntoma | Solución |
|---|---|
| La lista muestra «Sin conexión» | Falta `npm run api`, o se arrancó la web sin `npm run web` (usa el proxy). |
| `401` al consultar | Token mal escrito: pulse «Cerrar turno» y vuelva a entrar. |
| Error al compilar | Revise que el archivo esté completo y en la ruta indicada. |
