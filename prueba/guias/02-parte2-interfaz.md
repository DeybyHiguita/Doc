# Parte 2 paso a paso: interfaz en Angular 22 con arquitectura hexagonal

Para Windows, en la terminal PowerShell de VS Code, desde la raíz `asistencia`. **Reemplaza las versiones anteriores de esta guía y la guía 4.**

**Probado:** réplica desde cero en macOS con las **40 pruebas** del cliente en verde. No se probó en Windows ni en un navegador real.

```text
web/src/app/
├── domain/          modelo, reglas y PUERTOS            (no depende de nadie; sin Angular)
├── application/     casos de uso: turno, registro y seguimiento   → domain
├── infrastructure/  ADAPTADORES: HTTP, sessionStorage, interceptor → domain y application
├── presentation/    componentes                          → application y domain
└── app.config.ts    composición: conecta cada puerto con su adaptador
```

**Regla:** las dependencias apuntan hacia el dominio. La pantalla nunca importa `infrastructure`.

## Paso 1. Crear el proyecto

> Si ya había creado `web` con una versión anterior de esta guía, **salte este paso**.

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

> Si `npm install` falla con `edgesOut` (error de npm 10), use `npx -y npm@11 install` y `npx -y npm@11 install -D axe-core`.

`--skip-git` evita un repositorio dentro de otro: los commits se hacen desde la raíz.

```powershell
git add .
git commit -m "chore(web): proyecto Angular 22"
```

## Paso 2. Dominio y puertos

**Qué hace:** el modelo del contrato, las reglas (idénticas a las del servidor, probadas con los 28 casos compartidos), los fallos sin HTTP y los **puertos** como clases abstractas.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/app/domain/solicitud.ts", "web/src/app/domain/validacion.ts", "web/src/app/domain/fallo.ts", "web/src/app/domain/puertos.ts", "web/src/app/domain/validacion.spec.ts"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/app/domain/solicitud.ts`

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

export function estaVacio(datos: DatosFormulario): boolean {
  return JSON.stringify(datos) === JSON.stringify(formularioVacio());
}
```

#### Archivo: `web/src/app/domain/validacion.ts`

```ts
import { ErrorCampo, SERVICIOS, SolicitudEntrada, TIPOS_DOCUMENTO } from './solicitud';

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

#### Archivo: `web/src/app/domain/fallo.ts`

```ts
import { ErrorCampo } from './solicitud';

/** Por qué falló una operación, sin hablar de HTTP: cada adaptador lo traduce. */
export type TipoFallo = 'validacion' | 'sinSesion' | 'noDisponible' | 'rechazada' | 'incierto';

export class FalloSolicitudes extends Error {
  constructor(
    readonly tipo: TipoFallo,
    mensaje: string,
    readonly campos: ErrorCampo[] = [],
  ) {
    super(mensaje);
  }
}
```

#### Archivo: `web/src/app/domain/puertos.ts`

```ts
import { Observable } from 'rxjs';
import { DatosFormulario, Solicitud, SolicitudEntrada } from './solicitud';

/** Puerto: las solicitudes de un vuelo. Los errores llegan como FalloSolicitudes. */
export abstract class SolicitudesRepositorio {
  abstract listar(vuelo: string): Observable<Solicitud[]>;
  abstract registrar(vuelo: string, solicitud: SolicitudEntrada): Observable<Solicitud>;
}

export interface Borrador {
  guardadoEn: number;
  datos: DatosFormulario;
}

/** Puerto: lo digitado que aún no se ha enviado. */
export abstract class BorradoresRepositorio {
  abstract leer(vuelo: string): Borrador | null;
  abstract guardar(vuelo: string, borrador: Borrador): void;
  abstract borrar(vuelo: string): void;
  abstract borrarTodo(): void;
}

export type ClaveTurno = 'token' | 'dueno' | 'vuelo';

/** Puerto: datos del turno que sobreviven a una recarga. */
export abstract class TurnoRepositorio {
  abstract leer(clave: ClaveTurno): string | null;
  abstract guardar(clave: ClaveTurno, valor: string): void;
  abstract borrar(clave: ClaveTurno): void;
}

/** Puerto: si el agente está viendo la pantalla. */
export abstract class Pantalla {
  abstract visible(): boolean;
}
```

#### Archivo: `web/src/app/domain/validacion.spec.ts`

```ts
import casos from '../../../../contratos/casos-validacion.json';
import { validarSolicitud } from './validacion';

describe('Validación igual a la del servidor (contratos/casos-validacion.json)', () => {
  it.each(casos.casos)('$nombre', ({ solicitud, camposConError }) => {
    const campos = validarSolicitud(solicitud).map((error) => error.campo);

    expect(campos.sort()).toEqual([...camposConError].sort());
  });
});
```


```powershell
npm --prefix web test
```

Deben pasar todas (30 en un proyecto nuevo).

```powershell
git add .
git commit -m "feat(web): dominio con validacion compartida y puertos"
```

## Paso 3. Casos de uso y adaptadores

**Qué hace:**
- **Aplicación:** el turno, el registro (conserva lo digitado hasta que el servidor confirma) y el seguimiento de la lista (cada 5 s, sin solapar, con espera creciente). Solo conocen los puertos.
- **Infraestructura:** el adaptador HTTP traduce los códigos de estado a fallos del dominio; los del navegador usan `sessionStorage`.
- `registro-solicitud.spec.ts` prueba el caso de uso con adaptadores en memoria, sin HTTP.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/app/application/turno.ts", "web/src/app/application/registro-solicitud.ts", "web/src/app/application/seguimiento-vuelo.ts", "web/src/app/application/registro-solicitud.spec.ts", "web/src/app/infrastructure/solicitudes-http.ts", "web/src/app/infrastructure/navegador.ts", "web/src/app/infrastructure/autenticacion.ts", "web/src/app/infrastructure/proveedores.ts"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/app/application/turno.ts`

```ts
import { inject, Service, signal } from '@angular/core';
import { BorradoresRepositorio, TurnoRepositorio } from '../domain/puertos';

/** Huella del token: basta para saber si vuelve la misma persona, sin guardar otra copia de la credencial. */
function huella(token: string): string {
  let valor = 0x811c9dc5; // FNV-1a: solo para comparar
  for (const letra of token) {
    valor = Math.imul(valor ^ letra.codePointAt(0)!, 0x01000193) >>> 0;
  }

  return valor.toString(16);
}

/** El turno del agente en una tableta compartida. */
@Service()
export class Turno {
  private readonly almacen = inject(TurnoRepositorio);
  private readonly borradores = inject(BorradoresRepositorio);

  readonly token = signal(this.almacen.leer('token'));
  /** El vuelo elegido se recuerda para volver a él tras una recarga. */
  readonly vuelo = signal(this.almacen.leer('vuelo') ?? '');
  /** El servidor rechazó el token: se avisa al pedirlo de nuevo. */
  readonly vencida = signal(false);

  iniciar(token: string): void {
    const dueno = huella(token);
    const anterior = this.almacen.leer('dueno');
    if (anterior && anterior !== dueno) {
      this.borrarTrabajo(); // otra persona en la misma tableta: no ve lo digitado
    }
    this.almacen.guardar('dueno', dueno);
    this.almacen.guardar('token', token);
    this.vencida.set(false);
    this.token.set(token);
  }

  consultar(vuelo: string): void {
    this.almacen.guardar('vuelo', vuelo);
    this.vuelo.set(vuelo);
  }

  /** El token dejó de servir: se pide de nuevo sin perder lo digitado. */
  vencer(): void {
    this.quitarToken();
    this.vencida.set(true);
  }

  cerrar(): void {
    this.quitarToken();
    this.vencida.set(false);
    this.almacen.borrar('dueno');
    this.borrarTrabajo();
  }

  private quitarToken(): void {
    this.almacen.borrar('token');
    this.token.set(null);
  }

  private borrarTrabajo(): void {
    this.borradores.borrarTodo();
    this.almacen.borrar('vuelo');
    this.vuelo.set('');
  }
}
```

#### Archivo: `web/src/app/application/registro-solicitud.ts`

```ts
import { inject, Service } from '@angular/core';
import { firstValueFrom } from 'rxjs';
import { FalloSolicitudes } from '../domain/fallo';
import { BorradoresRepositorio, SolicitudesRepositorio } from '../domain/puertos';
import { aEntrada, DatosFormulario, estaVacio, Solicitud } from '../domain/solicitud';
import { Turno } from './turno';

/** Un borrador más viejo que esto se descarta al volver a leerlo (tabletas compartidas). */
export const VIGENCIA_BORRADOR_MS = 30 * 60 * 1000;

/** Caso de uso: registrar una solicitud sin perder lo digitado. */
@Service()
export class RegistroSolicitud {
  private readonly solicitudes = inject(SolicitudesRepositorio);
  private readonly borradores = inject(BorradoresRepositorio);
  private readonly turno = inject(Turno);

  recuperar(vuelo: string): DatosFormulario | null {
    const borrador = this.borradores.leer(vuelo);
    if (!borrador) {
      return null;
    }
    if (Date.now() - borrador.guardadoEn > VIGENCIA_BORRADOR_MS) {
      this.borradores.borrar(vuelo);
      return null;
    }

    return borrador.datos;
  }

  conservar(vuelo: string, datos: DatosFormulario): void {
    if (estaVacio(datos)) {
      this.borradores.borrar(vuelo);
      return;
    }
    this.borradores.guardar(vuelo, { guardadoEn: Date.now(), datos });
  }

  descartar(vuelo: string): void {
    this.borradores.borrar(vuelo);
  }

  /** Borra el borrador solo si el servidor confirma. Si falla, lanza FalloSolicitudes. */
  async registrar(vuelo: string, datos: DatosFormulario): Promise<Solicitud> {
    try {
      const creada = await firstValueFrom(this.solicitudes.registrar(vuelo, aEntrada(datos)));
      this.borradores.borrar(vuelo);

      return creada;
    } catch (error) {
      if (error instanceof FalloSolicitudes && error.tipo === 'sinSesion') {
        this.turno.vencer();
      }
      throw error;
    }
  }
}
```

#### Archivo: `web/src/app/application/seguimiento-vuelo.ts`

```ts
import { DestroyRef, inject, Injectable, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { catchError, defer, of, race, repeat, Subject, tap, timer } from 'rxjs';
import { FalloSolicitudes } from '../domain/fallo';
import { Pantalla, SolicitudesRepositorio } from '../domain/puertos';
import { Solicitud } from '../domain/solicitud';
import { Turno } from './turno';

export const CADA_MS = 5_000;
const MAXIMO_MS = 30_000;

/** Caso de uso: mantener al día la lista de un vuelo. Hay una instancia por pantalla. */
@Injectable()
export class SeguimientoVuelo {
  private readonly solicitudes = inject(SolicitudesRepositorio);
  private readonly pantalla = inject(Pantalla);
  private readonly turno = inject(Turno);
  private readonly alDestruir = inject(DestroyRef);
  private readonly pedirAhora = new Subject<void>();
  private forzar = false;
  private fallos = 0;

  readonly elementos = signal<Solicitud[]>([]);
  readonly actualizadaEn = signal<Date | null>(null);
  readonly error = signal<string | null>(null);
  readonly pausada = signal(false);
  readonly anuncio = signal('');

  /**
   * Consulta cada 5 s sin repetir lo que causó el incidente: nunca hay dos consultas a la vez,
   * ante fallos espera cada vez más (con variación), y no consulta si la pantalla no se ve.
   */
  iniciar(vuelo: string): void {
    defer(() => {
      const omitir = !this.forzar && (this.pausada() || !this.pantalla.visible());
      this.forzar = false;
      return omitir ? of(null) : this.solicitudes.listar(vuelo);
    })
      .pipe(
        tap((elementos) => elementos && this.recibir(elementos)),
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

  alternarPausa(): void {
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
    const fallo = error instanceof FalloSolicitudes ? error : null;
    if (fallo?.tipo === 'sinSesion') {
      this.turno.vencer();
    } else if (fallo?.tipo === 'noDisponible') {
      this.elementos.set([]);
      this.error.set(fallo.message);
    } else {
      this.error.set('Sin conexión con el servidor. Se muestran los datos de la última consulta.');
    }
  }
}
```

#### Archivo: `web/src/app/application/registro-solicitud.spec.ts`

```ts
import { TestBed } from '@angular/core/testing';
import { of, throwError } from 'rxjs';
import { FalloSolicitudes } from '../domain/fallo';
import { Borrador, BorradoresRepositorio, SolicitudesRepositorio, TurnoRepositorio } from '../domain/puertos';
import { formularioVacio, Solicitud } from '../domain/solicitud';
import { RegistroSolicitud, VIGENCIA_BORRADOR_MS } from './registro-solicitud';

/** El caso de uso se prueba con adaptadores en memoria: sin HTTP ni navegador. */
describe('RegistroSolicitud', () => {
  const guardados = new Map<string, Borrador>();
  const digitado = { ...formularioVacio(), codigoServicio: 'WCHR' };
  let respuesta = of({ id: 'SA-1' } as Solicitud);

  beforeEach(() => {
    guardados.clear();
    TestBed.configureTestingModule({
      providers: [
        {
          provide: BorradoresRepositorio,
          useValue: {
            leer: (vuelo: string) => guardados.get(vuelo) ?? null,
            guardar: (vuelo: string, borrador: Borrador) => void guardados.set(vuelo, borrador),
            borrar: (vuelo: string) => void guardados.delete(vuelo),
            borrarTodo: () => guardados.clear(),
          } satisfies BorradoresRepositorio,
        },
        { provide: SolicitudesRepositorio, useValue: { listar: () => of([]), registrar: () => respuesta } },
        { provide: TurnoRepositorio, useValue: { leer: () => null, guardar: () => {}, borrar: () => {} } },
      ],
    });
  });

  const crear = () => TestBed.inject(RegistroSolicitud);

  it('borra el borrador cuando el servidor confirma', async () => {
    respuesta = of({ id: 'SA-1' } as Solicitud);
    crear().conservar('AN8120', digitado);

    await crear().registrar('AN8120', digitado);

    expect(guardados.has('AN8120')).toBe(false);
  });

  it('ante un resultado incierto conserva lo digitado', async () => {
    respuesta = throwError(() => new FalloSolicitudes('incierto', 'Sin respuesta'));
    crear().conservar('AN8120', digitado);

    await expect(crear().registrar('AN8120', digitado)).rejects.toThrow('Sin respuesta');

    expect(guardados.has('AN8120')).toBe(true);
  });

  it('descarta un borrador vencido', () => {
    guardados.set('AN8120', { guardadoEn: Date.now() - VIGENCIA_BORRADOR_MS - 1, datos: digitado });

    expect(crear().recuperar('AN8120')).toBeNull();
    expect(guardados.has('AN8120')).toBe(false);
  });
});
```

#### Archivo: `web/src/app/infrastructure/solicitudes-http.ts`

```ts
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { catchError, map, Observable, throwError } from 'rxjs';
import { FalloSolicitudes } from '../domain/fallo';
import { SolicitudesRepositorio } from '../domain/puertos';
import { ErrorApi, Solicitud, SolicitudEntrada } from '../domain/solicitud';

/** Muy por encima del p95 (≤ 400 ms) y alineado con los 10 s de la mensajería de aerolíneas. */
export const TIEMPO_LIMITE_MS = 10_000;

/** Adaptador HTTP. Solo aquí se conocen las rutas y los códigos de estado. */
@Injectable()
export class SolicitudesHttp implements SolicitudesRepositorio {
  private readonly http = inject(HttpClient);

  listar(vuelo: string): Observable<Solicitud[]> {
    return this.http.get<{ elementos: Solicitud[] }>(this.ruta(vuelo), { timeout: TIEMPO_LIMITE_MS }).pipe(
      map((respuesta) => respuesta.elementos),
      catchError((error: unknown) => throwError(() => aFallo(error))),
    );
  }

  registrar(vuelo: string, solicitud: SolicitudEntrada): Observable<Solicitud> {
    return this.http
      .post<Solicitud>(this.ruta(vuelo), solicitud, { timeout: TIEMPO_LIMITE_MS })
      .pipe(catchError((error: unknown) => throwError(() => aFallo(error))));
  }

  // La URL solo lleva el código del vuelo: ningún dato personal.
  private ruta(vuelo: string): string {
    return `/api/v1/vuelos/${encodeURIComponent(vuelo)}/solicitudes-asistencia`;
  }
}

function aFallo(error: unknown): FalloSolicitudes {
  const respuesta = error instanceof HttpErrorResponse ? error : null;
  const cuerpo = respuesta?.error as ErrorApi | null | undefined;
  const estado = respuesta?.status ?? 0;
  const mensaje = cuerpo?.mensaje ?? 'No pudimos completar la operación.';

  if (estado === 400 && cuerpo?.campos?.length) {
    return new FalloSolicitudes('validacion', mensaje, cuerpo.campos);
  }
  if (estado === 401) {
    return new FalloSolicitudes('sinSesion', mensaje);
  }
  if (estado === 403 || estado === 404) {
    return new FalloSolicitudes('noDisponible', mensaje);
  }

  // Sin respuesta o error del servidor: no se sabe si la operación se hizo.
  return new FalloSolicitudes(estado === 0 || estado >= 500 ? 'incierto' : 'rechazada', mensaje);
}
```

#### Archivo: `web/src/app/infrastructure/navegador.ts`

```ts
import { Injectable } from '@angular/core';
import { Borrador, BorradoresRepositorio, ClaveTurno, Pantalla, TurnoRepositorio } from '../domain/puertos';

// Adaptadores del navegador. sessionStorage solo vive en la pestaña: no persiste en la tableta.
const PREFIJO = 'asistencia.';
const BORRADOR = `${PREFIJO}borrador.`;

@Injectable()
export class BorradoresNavegador implements BorradoresRepositorio {
  leer(vuelo: string): Borrador | null {
    const texto = sessionStorage.getItem(BORRADOR + vuelo);
    return texto ? (JSON.parse(texto) as Borrador) : null;
  }

  guardar(vuelo: string, borrador: Borrador): void {
    sessionStorage.setItem(BORRADOR + vuelo, JSON.stringify(borrador));
  }

  borrar(vuelo: string): void {
    sessionStorage.removeItem(BORRADOR + vuelo);
  }

  borrarTodo(): void {
    Object.keys(sessionStorage)
      .filter((clave) => clave.startsWith(BORRADOR))
      .forEach((clave) => sessionStorage.removeItem(clave));
  }
}

@Injectable()
export class TurnoNavegador implements TurnoRepositorio {
  leer(clave: ClaveTurno): string | null {
    return sessionStorage.getItem(PREFIJO + clave);
  }

  guardar(clave: ClaveTurno, valor: string): void {
    sessionStorage.setItem(PREFIJO + clave, valor);
  }

  borrar(clave: ClaveTurno): void {
    sessionStorage.removeItem(PREFIJO + clave);
  }
}

@Injectable()
export class PantallaNavegador implements Pantalla {
  visible(): boolean {
    return document.visibilityState !== 'hidden';
  }
}
```

#### Archivo: `web/src/app/infrastructure/autenticacion.ts`

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { Turno } from '../application/turno';

/** Agrega el token solo a las llamadas a nuestra API. */
export const autenticacion: HttpInterceptorFn = (peticion, siguiente) => {
  const token = inject(Turno).token();

  return siguiente(
    token && peticion.url.startsWith('/api/')
      ? peticion.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
      : peticion,
  );
};
```

#### Archivo: `web/src/app/infrastructure/proveedores.ts`

```ts
import { Provider } from '@angular/core';
import { BorradoresRepositorio, Pantalla, SolicitudesRepositorio, TurnoRepositorio } from '../domain/puertos';
import { BorradoresNavegador, PantallaNavegador, TurnoNavegador } from './navegador';
import { SolicitudesHttp } from './solicitudes-http';

/** Composición: qué adaptador cumple cada puerto. Cambiar de adaptador es cambiar una línea. */
export const adaptadores: Provider[] = [
  { provide: SolicitudesRepositorio, useClass: SolicitudesHttp },
  { provide: BorradoresRepositorio, useClass: BorradoresNavegador },
  { provide: TurnoRepositorio, useClass: TurnoNavegador },
  { provide: Pantalla, useClass: PantallaNavegador },
];
```


```powershell
npm --prefix web test
```

Deben pasar todas (33 en un proyecto nuevo).

```powershell
git add .
git commit -m "feat(web): casos de uso y adaptadores"
```

## Paso 4. Pantalla y composición

Primero borre los archivos sueltos de `app` (los de la plantilla o los de la versión anterior; **las carpetas se conservan**):

```powershell
Get-ChildItem web/src/app -File | Remove-Item
```

**Qué hace:** formulario accesible con Signal Forms, lista, colores, y `app.config.ts`, que conecta los puertos con los adaptadores.

**Crear archivos** (ejecute una sola vez):

```powershell
$archivos = "web/src/app/presentation/formulario-solicitud.ts", "web/src/app/presentation/formulario-solicitud.html", "web/src/app/presentation/formulario-solicitud.spec.ts", "web/src/app/presentation/lista-solicitudes.ts", "web/src/app/presentation/lista-solicitudes.html", "web/src/app/presentation/lista-solicitudes.spec.ts", "web/src/app/app.ts", "web/src/app/app.html", "web/src/app/app.config.ts", "web/src/app/app.spec.ts", "web/src/styles.css", "web/src/index.html", "web/proxy.conf.json"
New-Item -ItemType File -Force -Path $archivos | Out-Null
code $archivos
```

Pegue en cada archivo su contenido y guarde.

#### Archivo: `web/src/app/presentation/formulario-solicitud.ts`

```ts
import { Component, effect, inject, input, OnInit, output, signal } from '@angular/core';
import { FieldState, FieldTree, form, FormField, FormRoot, TreeValidationResult, validateTree } from '@angular/forms/signals';
import { RegistroSolicitud } from '../application/registro-solicitud';
import { FalloSolicitudes } from '../domain/fallo';
import { aEntrada, DatosFormulario, formularioVacio, SERVICIOS, TIPOS_DOCUMENTO } from '../domain/solicitud';
import { OBSERVACIONES_MAXIMO, validarSolicitud } from '../domain/validacion';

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

  private readonly registro = inject(RegistroSolicitud);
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
        this.registro.conservar(this.vuelo(), datos);
      }
    });
  }

  ngOnInit(): void {
    const borrador = this.registro.recuperar(this.vuelo());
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
    this.registro.descartar(this.vuelo());
    this.aviso.set({ tipo: 'info', texto: 'Se descartó lo digitado.' });
  }

  // submit() de Signal Forms no admite dos envíos a la vez: pulsar Guardar de nuevo no duplica.
  private async enviar(): Promise<TreeValidationResult> {
    this.aviso.set(null);
    try {
      const creada = await this.registro.registrar(this.vuelo(), this.datos());
      this.formulario().reset(formularioVacio());
      const estado = creada.estado === 'CONFIRMADA' ? 'confirmada' : 'mejor esfuerzo (fuera del plazo de 48 h)';
      this.aviso.set({ tipo: 'exito', texto: `Solicitud ${creada.id} registrada: ${estado}.` });
      this.registrada.emit();

      return undefined;
    } catch (error) {
      return this.manejarError(error);
    }
  }

  private manejarError(error: unknown): TreeValidationResult {
    const fallo = error instanceof FalloSolicitudes ? error : null;

    if (fallo?.tipo === 'validacion') {
      this.aviso.set({ tipo: 'error', texto: 'Revise los campos marcados.' });
      const conocidos = fallo.campos.filter((c) => this.campo(c.campo));
      setTimeout(() => this.campo(conocidos[0]?.campo)?.().focusBoundControl());

      return conocidos.map((c) => ({ kind: 'api', message: c.mensaje, fieldTree: this.campo(c.campo)! }));
    }

    if (fallo?.tipo !== 'sinSesion') {
      this.aviso.set({
        tipo: 'error',
        texto:
          !fallo || fallo.tipo === 'incierto'
            ? 'No sabemos si la solicitud se guardó. Sus datos siguen aquí: puede reintentar sin duplicarla.'
            : fallo.message,
      });
    }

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

#### Archivo: `web/src/app/presentation/formulario-solicitud.html`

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

#### Archivo: `web/src/app/presentation/formulario-solicitud.spec.ts`

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { FormularioSolicitud } from './formulario-solicitud';
import { adaptadores } from '../infrastructure/proveedores';

const URL = '/api/v1/vuelos/AN8120/solicitudes-asistencia';
// Con una petición pendiente whenStable() no termina: se espera un ciclo.
const ciclo = () => new Promise((resolver) => setTimeout(resolver));

describe('FormularioSolicitud', () => {
  let http: HttpTestingController;

  beforeEach(() => {
    sessionStorage.clear();
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting(), ...adaptadores] });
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

#### Archivo: `web/src/app/presentation/lista-solicitudes.ts`

```ts
import { DatePipe } from '@angular/common';
import { Component, inject, input, OnInit } from '@angular/core';
import { SeguimientoVuelo } from '../application/seguimiento-vuelo';

@Component({
  selector: 'app-lista-solicitudes',
  imports: [DatePipe],
  templateUrl: './lista-solicitudes.html',
  providers: [SeguimientoVuelo], // cada lista tiene su propio seguimiento
})
export class ListaSolicitudes implements OnInit {
  readonly vuelo = input.required<string>();

  private readonly seguimiento = inject(SeguimientoVuelo);

  protected readonly elementos = this.seguimiento.elementos;
  protected readonly actualizadaEn = this.seguimiento.actualizadaEn;
  protected readonly error = this.seguimiento.error;
  protected readonly pausada = this.seguimiento.pausada;
  protected readonly anuncio = this.seguimiento.anuncio;

  ngOnInit(): void {
    this.seguimiento.iniciar(this.vuelo());
  }

  actualizar(): void {
    this.seguimiento.actualizar();
  }

  protected alternarPausa(): void {
    this.seguimiento.alternarPausa();
  }
}
```

#### Archivo: `web/src/app/presentation/lista-solicitudes.html`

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

#### Archivo: `web/src/app/presentation/lista-solicitudes.spec.ts`

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { vi } from 'vitest';
import { ListaSolicitudes } from './lista-solicitudes';
import { adaptadores } from '../infrastructure/proveedores';

const URL = '/api/v1/vuelos/AN8120/solicitudes-asistencia';
const SOLICITUD = {
  id: 'SA-1', codigoVuelo: 'AN8120', estado: 'CONFIRMADA', registradaEn: '2026-11-28T10:00:00-05:00',
  pasajero: { nombreCompleto: 'Liam', documentoEnmascarado: 'PA •••••7731' },
  codigoServicio: 'BLND', acompanante: false, observaciones: '',
};

describe('Actualización de la lista (evita repetir el incidente)', () => {
  let http: HttpTestingController;
  let fixture: ComponentFixture<ListaSolicitudes>;
  const avanzar = (ms: number) => vi.advanceTimersByTimeAsync(ms);

  beforeEach(() => {
    vi.useFakeTimers();
    vi.spyOn(Math, 'random').mockReturnValue(0.5); // sin variación: esperas exactas
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting(), ...adaptadores] });
    http = TestBed.inject(HttpTestingController);
    fixture = TestBed.createComponent(ListaSolicitudes);
    fixture.componentRef.setInput('vuelo', 'AN8120');
    fixture.detectChanges();
  });

  afterEach(() => {
    fixture.destroy();
    vi.useRealTimers();
    vi.restoreAllMocks();
  });

  it('no consulta mientras hay una consulta en curso y espera 5 s después de terminar', async () => {
    const primera = http.expectOne(URL);
    await avanzar(60_000);
    http.expectNone(URL);

    primera.flush({ elementos: [] });
    await avanzar(4_999);
    http.expectNone(URL);
    await avanzar(1);
    expect(http.match(URL).length).toBe(1);
  });

  it('ante fallos espera cada vez más (hasta 30 s) y conserva la última lista', async () => {
    http.expectOne(URL).flush({ elementos: [SOLICITUD] });
    await avanzar(5_000);

    for (const espera of [10_000, 20_000, 30_000, 30_000]) {
      http.expectOne(URL).error(new ProgressEvent('error'));
      await avanzar(espera - 1);
      http.expectNone(URL);
      await avanzar(1);
    }

    fixture.detectChanges();
    const pantalla = fixture.nativeElement as HTMLElement;
    expect(pantalla.textContent).toContain('SA-1');
    expect(pantalla.textContent).toContain('Sin conexión');
    expect(http.match(URL).length).toBe(1);
  });
});
```

#### Archivo: `web/src/app/app.ts`

```ts
import { Component, inject } from '@angular/core';
import { Turno } from './application/turno';
import { FormularioSolicitud } from './presentation/formulario-solicitud';
import { ListaSolicitudes } from './presentation/lista-solicitudes';

@Component({
  selector: 'app-root',
  imports: [FormularioSolicitud, ListaSolicitudes],
  templateUrl: './app.html',
})
export class App {
  protected readonly turno = inject(Turno);

  protected iniciarTurno(evento: Event, campo: HTMLInputElement): void {
    evento.preventDefault();
    const token = campo.value.trim();
    if (token) {
      this.turno.iniciar(token);
      campo.value = '';
    }
  }

  protected consultar(evento: Event, campo: HTMLInputElement): void {
    evento.preventDefault();
    const codigo = campo.value.trim().toUpperCase();
    if (codigo) {
      this.turno.consultar(codigo);
    }
  }
}
```

#### Archivo: `web/src/app/app.html`

```html
<a class="salto" href="#contenido">Saltar al contenido</a>

<header>
  <h1>Asistencia a pasajeros</h1>
  @if (turno.token()) {
    <button type="button" class="secundario" (click)="turno.cerrar()">Cerrar turno</button>
  }
</header>

<main id="contenido" tabindex="-1">
  @if (!turno.token()) {
    @if (turno.vencida()) {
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
      <input #codigo id="vuelo" [value]="turno.vuelo()" autocomplete="off" placeholder="AN8120" required />
      <button type="submit">Consultar</button>
    </form>

    <!-- Al cambiar de vuelo se crean componentes nuevos, cada uno con su borrador. -->
    @for (actual of turno.vuelo() ? [turno.vuelo()] : []; track actual) {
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
import { autenticacion } from './infrastructure/autenticacion';
import { adaptadores } from './infrastructure/proveedores';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideHttpClient(withInterceptors([autenticacion])),
    ...adaptadores,
  ],
};
```

#### Archivo: `web/src/app/app.spec.ts`

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import axe from 'axe-core';
import { App } from './app';
import { adaptadores } from './infrastructure/proveedores';

describe('Pantalla del agente', () => {
  async function abrir() {
    sessionStorage.clear();
    sessionStorage.setItem('asistencia.token', 'token-de-prueba');
    sessionStorage.setItem('asistencia.vuelo', 'AN8120');
    TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting(), ...adaptadores] });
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


```powershell
npm --prefix web test
```

Deben pasar las **40** pruebas.

```powershell
git add -A
git commit -m "feat(web): pantalla accesible y composicion hexagonal"
```

## Paso 5. Un solo comando, README y navegador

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
web/src/app/domain             modelo, reglas y puertos de la pantalla
web/src/app/application        casos de uso: turno, registro y seguimiento
web/src/app/infrastructure     adaptadores: HTTP, almacenamiento y autenticación
web/src/app/presentation       componentes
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

Deben pasar **63** pruebas del servidor y **40** del cliente.

En dos terminales: `npm run api` y `npm run web`. Abra `http://localhost:4200`, token `token-agente-andina-desarrollo`, vuelo `AN8120`:

1. Solo con teclado: iniciar turno, consultar, llenar y guardar.
2. Escriba datos y recargue (`F5`): siguen ahí.
3. Detenga la API y pulse Guardar: «No sabemos si se guardó»; arránquela y reintente: se registra una vez.
4. Colores, foco y tamaño a 1280×800 en Chrome, Edge y Firefox.

<!-- manual -->
```powershell
git add .
git commit -m "docs: un solo comando de pruebas y README"
git tag parte-2
```
