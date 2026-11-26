# Guía Angular: solicitud "Licencia por proceso electoral"

> Primero aplica la guía del API: [licencia-proceso-electoral.md](licencia-proceso-electoral.md).
> Rutas relativas a `src/app`. Nada de este código está compilado ni probado.

## 0. Qué cambia en pantalla

- Nueva tarjeta **Licencia por proceso electoral** en "Nueva solicitud".
- Pide **un solo día del mes siguiente**, la **jornada** (mañana o tarde) y **una foto** del certificado electoral. No pide fecha fin ni motivo.
- El responsable mostrado es el líder que devuelve el API.
- La solicitud no se puede editar.
- El líder ve la jornada y el resultado de la validación (hoy: deshabilitada, porque no hay licencia de OCR).

### Contrato con el API

| Llamada | Datos |
|---|---|
| `GET api/ElectoralLeave/rules` | `response: { minDate, maxDate, approverName }` (fechas `yyyy-MM-dd`) |
| `POST api/Requests` | Lo de siempre, con `name: 'Licencia por proceso electoral'`, `startDate`, `shift` (`morning` o `afternoon`) y un solo adjunto JPG/PNG |
| Bandeja del aprobador | Cada solicitud trae además `shift` y `electoralValidation` |

---


## 1. Modelo

`features/request/domain/electoral-leave.ts` (nuevo)

```ts
export const ELECTORAL_LEAVE_TYPE = 'Licencia por proceso electoral';

export type Shift = '' | 'morning' | 'afternoon';

export interface ElectoralLeaveRules {
  minDate: string;
  maxDate: string;
  approverName: string;
}

export interface ElectoralLeaveValue {
  date: string; // yyyy-MM-dd
  shift: Shift;
  certificate: File | null;
  /** null = completo y válido. */
  error: string | null;
}

export interface ElectoralValidation {
  status: 'disabled' | 'matched' | 'mismatch' | 'unavailable';
  matchPercent?: number | null;
  isElectoralCertificate: boolean;
  department?: string | null;
  municipality?: string | null;
  fields: { field: string; expected: string; read: string; percent: number }[];
}
```

`shared/entities/general/requests-entities.ts`, dentro de `ComunRequest`:

```ts
shift?: string;
```

`shared/common/select-tag-options.ts`, en `selectRequestTypes`:

```ts
{ value: 'Licencia por proceso electoral', label: 'Licencia por proceso electoral' },
```

## 2. Servicio y fachada

`request.service.ts`:

```ts
async getElectoralLeaveRules(): Promise<Observable<ResponseDto<ElectoralLeaveRules>>> {
  const token = await this.authService.getAccessToken(environment.api.apiScopes);
  const headers = new HttpHeaders({ Authorization: `Bearer ${token}` });
  return this.http.get<ResponseDto<ElectoralLeaveRules>>(`${environment.api.baseUrl}/ElectoralLeave/rules`, { headers })
    .pipe(
      catchError((error: HttpErrorResponse) =>
        this.errorHandler.handleHttpError(error, 'obtener las reglas de la licencia electoral')
      )
    );
}
```

`request.fecade.ts` (importa `firstValueFrom` de `rxjs` y `ElectoralLeaveRules`):

```ts
async getElectoralLeaveRules(): Promise<ElectoralLeaveRules> {
  const result = await firstValueFrom(await this.requestService.getElectoralLeaveRules());
  if (result.hasError) {
    throw new Error(result.errors?.join(', ') || 'No fue posible cargar las reglas.');
  }
  return result.response;
}
```

## 3. Componente de campos electorales (nuevo)

`features/request/presentation/electoral-leave-fields/electoral-leave-fields.component.ts`

```ts
import { ChangeDetectionStrategy, Component, inject, output, signal } from '@angular/core';
import { RequestFacade } from '../../application/request.fecade';
import { ElectoralLeaveRules, ElectoralLeaveValue, Shift } from '../../domain/electoral-leave';

const MAX_BYTES = 5 * 1024 * 1024;

@Component({
  selector: 'app-electoral-leave-fields',
  templateUrl: './electoral-leave-fields.component.html',
  styleUrl: './electoral-leave-fields.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ElectoralLeaveFieldsComponent {
  private readonly facade = inject(RequestFacade);

  readonly valueChange = output<ElectoralLeaveValue>();
  readonly approverResolved = output<string>();

  readonly rules = signal<ElectoralLeaveRules | null>(null);
  readonly loadError = signal('');
  readonly date = signal('');
  readonly shift = signal<Shift>('');
  readonly file = signal<File | null>(null);
  readonly fileError = signal('');

  constructor() {
    void this.load();
  }

  /** yyyy-MM-dd → dd/MM/yyyy sin pasar por Date (evita el corrimiento de zona horaria). */
  formatDate(value: string): string {
    return value.split('-').reverse().join('/');
  }

  onDate(event: Event): void {
    this.date.set((event.target as HTMLInputElement).value);
    this.emit();
  }

  onShift(event: Event): void {
    this.shift.set((event.target as HTMLSelectElement).value as Shift);
    this.emit();
  }

  onFile(event: Event): void {
    const selected = (event.target as HTMLInputElement).files?.[0] ?? null;
    const valid = !!selected && ['image/jpeg', 'image/png'].includes(selected.type) && selected.size <= MAX_BYTES;
    this.fileError.set(selected && !valid ? 'La foto debe ser JPG o PNG de máximo 5 MB.' : '');
    this.file.set(valid ? selected : null);
    this.emit();
  }

  private async load(): Promise<void> {
    try {
      const rules = await this.facade.getElectoralLeaveRules();
      this.rules.set(rules);
      if (rules.approverName) {
        this.approverResolved.emit(rules.approverName);
      }
    } catch (error) {
      this.loadError.set(error instanceof Error ? error.message : 'No fue posible cargar las reglas.');
    }
    this.emit();
  }

  private emit(): void {
    this.valueChange.emit({
      date: this.date(),
      shift: this.shift(),
      certificate: this.file(),
      error: this.validate(),
    });
  }

  private validate(): string | null {
    const rules = this.rules();
    const date = this.date();

    if (!rules) return 'Aún no se cargan las reglas de la solicitud.';
    if (!date || !this.shift()) return 'Completa la fecha y la jornada.';
    if (date < rules.minDate || date > rules.maxDate) return 'La fecha está fuera del rango permitido.';
    if (!this.file()) return 'Adjunta la foto del certificado electoral.';
    return null;
  }
}
```

`electoral-leave-fields.component.html`

```html
@if (rules(); as r) {
  <div class="el">
    <p class="el__hint">Fechas permitidas: {{ formatDate(r.minDate) }} a {{ formatDate(r.maxDate) }}.</p>

    <div class="el__row">
      <label class="el__field">
        <span class="form-label">Fecha</span>
        <input type="date" class="form-control" [min]="r.minDate" [max]="r.maxDate" [value]="date()"
          (change)="onDate($event)">
      </label>
      <label class="el__field">
        <span class="form-label">Jornada</span>
        <select class="form-select" (change)="onShift($event)">
          <option value="" [selected]="shift() === ''">Selecciona…</option>
          <option value="morning" [selected]="shift() === 'morning'">Mañana</option>
          <option value="afternoon" [selected]="shift() === 'afternoon'">Tarde</option>
        </select>
      </label>
    </div>

    <label class="el__field">
      <span class="form-label">Foto del certificado electoral</span>
      <input type="file" class="form-control" accept="image/jpeg,image/png" (change)="onFile($event)">
    </label>
    @if (fileError()) {
      <p class="field-error" role="alert">{{ fileError() }}</p>
    }
  </div>
} @else if (loadError()) {
  <p class="field-error" role="alert">{{ loadError() }}</p>
} @else {
  <p class="el__hint" role="status">Cargando…</p>
}
```

`electoral-leave-fields.component.scss`

```scss
.el { display: grid; gap: .9rem; }
.el__hint { margin: 0; color: var(--pd-muted); }
.el__row { display: flex; flex-wrap: wrap; gap: .75rem; }
.el__field { flex: 1 1 12rem; }

// Los estilos de request-form no alcanzan a un componente hijo: se repiten aquí.
.form-label {
  display: block;
  margin-bottom: .3rem;
  color: var(--pd-navy);
  font-size: .82rem;
  font-weight: 700;
}

.form-control,
.form-select {
  min-height: 2.75rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background-color: #fff;
  color: var(--pd-ink);
  font-family: inherit;
  font-size: .88rem;

  &:focus {
    border-color: var(--pd-gold);
    box-shadow: none;
    outline: 3px solid rgb(255 198 26 / .3);
  }
}

.field-error {
  margin-top: .4rem;
  color: #b91c1c;
  font-size: .8rem;
  font-weight: 600;
}
```

## 4. `request-form-component.ts`

Imports y `imports: [...]`:

```ts
import { ElectoralLeaveFieldsComponent } from '../electoral-leave-fields/electoral-leave-fields.component';
import { ELECTORAL_LEAVE_TYPE, ElectoralLeaveValue } from '../../domain/electoral-leave';
import { NotificationService } from '@shared/services/notification.service';
// agrega ElectoralLeaveFieldsComponent al arreglo imports del @Component
```

En `REQUEST_TYPE_CARDS`:

```ts
'Licencia por proceso electoral': { icon: 'fa-check-to-slot', tone: '#0f766e', blurb: 'Media jornada por votar' },
```

Propiedades:

```ts
private readonly notifications = inject(NotificationService);
readonly electoral = signal<ElectoralLeaveValue | null>(null);
readonly isElectoral = computed(() => this.currentType() === ELECTORAL_LEAVE_TYPE);

onElectoralChange(value: ElectoralLeaveValue): void {
  this.electoral.set(value);
  // getRawValue() incluye los controles deshabilitados, así que la fecha viaja como startDate.
  this.form.patchValue({ startDate: value.date });
}
```

Reemplaza `registerTypeEffect`:

```ts
private registerTypeEffect(): void {
  this.form.get('type')?.valueChanges.subscribe(type => {
    this.currentType.set(type);
    const wasElectoral = this.electoral() !== null;
    this.electoral.set(null);

    const isElectoral = type === ELECTORAL_LEAVE_TYPE;
    const isSpecial = type === 'Cumpleaños' || type === 'Día de la Familia';
    const startDateCtrl = this.form.get('startDate');
    const endDateCtrl = this.form.get('endDate');
    const reasonCtrl = this.form.get('reason');

    if (isElectoral) {
      startDateCtrl?.setValue('');
      startDateCtrl?.disable();
      this.attachedFilesFA.clear();
    } else {
      startDateCtrl?.enable();
      if (wasElectoral) {
        startDateCtrl?.setValue('');
      }
      // Si venía de la licencia electoral, recupera el responsable original.
      if (this.managerDisplayName()) {
        this.form.patchValue({ approver: this.managerDisplayName() });
      }
    }

    if (isSpecial || isElectoral) {
      endDateCtrl?.setValue('');
      endDateCtrl?.clearValidators();
      endDateCtrl?.disable();
      reasonCtrl?.setValue('');
      reasonCtrl?.clearValidators();
      reasonCtrl?.disable();
    } else {
      endDateCtrl?.enable();
      endDateCtrl?.setValidators([Validators.required]);
      reasonCtrl?.enable();
      reasonCtrl?.setValidators([Validators.required, Validators.maxLength(120)]);
    }

    endDateCtrl?.updateValueAndValidity();
    reasonCtrl?.updateValueAndValidity();
    this.form.updateValueAndValidity();
  });
}
```

En `onSubmit`, después de `if (this.form.invalid) return;`:

```ts
if (this.isElectoral()) {
  const value = this.electoral();
  if (!value || value.error) {
    this.notifications.warning(value?.error ?? 'Completa los datos de la licencia.', 'toast');
    return;
  }
}
```

Y para no perder el formulario cuando el backend rechaza, cambia el `next` del `subscribe`:

```ts
next: (response) => {
  if (response.hasError) return;
  this.isEditingFiles.set(false);
  this.router.navigate(['/requests']);
},
```

En `transformToRequest`, reemplaza el `return { ... };` por:

```ts
const request: ComunRequest = {
  requestId: raw.requestId || 0,
  userEmail: this.userEmail() || '',
  type: 'common',
  name: raw.type,
  createdAt: new Date(),
  approver: this.managerEmail(),
  startDate: raw.startDate || '',
  endDate: raw.endDate || '',
  observations: raw.observations || '',
  reason: raw.reason || '',
  attachedDocuments,
};

const electoral = this.electoral();
if (!this.isElectoral() || !electoral?.certificate) {
  return request;
}

const file = electoral.certificate;
return {
  ...request,
  shift: electoral.shift,
  attachedDocuments: [{
    description: 'Certificado electoral',
    fileName: file.name,
    base64File: await this.toBase64(file),
    contentType: file.type,
    isModified: false,
  }],
};
```

## 5. `request-form-component.html`

Dentro del paso 2, envuelve **todo el contenido** del `<div class="row g-3 mb-4">` (fecha inicio, fecha fin, motivo, adjuntos y error de rango):

```html
@if (isElectoral()) {
  <div class="col-12">
    <app-electoral-leave-fields
      (valueChange)="onElectoralChange($event)"
      (approverResolved)="form.patchValue({ approver: $event })" />
  </div>
} @else {
  <!-- aquí va lo que ya existía -->
}
```

En el panel de ayuda, antes de `@default`:

```html
@case ('Licencia por proceso electoral') {
  <div class="hints-header hints-header--yellow">
    <i class="fa-solid fa-check-to-slot"></i>
    <span>Proceso electoral</span>
  </div>
  <div class="hints-body">
    <p class="hints-intro">Ten en cuenta:</p>
    <ul class="hints-list">
      <li><i class="fa-solid fa-clock hints-li-icon"></i> Es <strong>una sola media jornada</strong>: mañana o tarde.</li>
      <li><i class="fa-solid fa-calendar-check hints-li-icon"></i> Solo puedes pedir un día del <strong>mes siguiente</strong>.</li>
      <li><i class="fa-solid fa-camera hints-li-icon"></i> Sube una foto nítida y completa del certificado electoral.</li>
      <li><i class="fa-solid fa-user-check hints-li-icon"></i> La aprueba tu líder.</li>
    </ul>
  </div>
}
```

## 6. Ocultar "Editar"

`request-table-component.html`, envuelve solo el botón Editar:

```html
@if (solicitud.tipo !== 'Licencia por proceso electoral') {
  <button class="btn btn-sm btn-yellow" title="Editar" (click)="editarSolicitud(solicitud)">
    <i class="fa-solid fa-pen-to-square"></i>
  </button>
}
```

## 7. Detalle para el líder

`features/approver/domain/approver-request.ts`, en `ApproverRequest`:

```ts
shift?: string;
electoralValidation?: ElectoralValidation | null;
```

(importa `ElectoralValidation` desde `@features/request/domain/electoral-leave`).

`approver-history.component.html`, en la cuadrícula "Información General":

1. Para ocultar "Fecha fin", cambia su condición por:

```html
@if (request?.type !== 'Cumpleaños' && request?.type !== 'Día de la Familia' && !request?.shift) {
```

2. Después de ese bloque, agrega:

```html
@if (request?.shift) {
  <div class="info-item">
    <span class="info-label">Jornada:</span>
    <span class="info-value">{{ request!.shift === 'morning' ? 'Mañana' : 'Tarde' }}</span>
  </div>
}
```

3. Antes de "Attached documents":

```html
@if (request?.electoralValidation; as check) {
  <div class="info-section">
    <p class="section-label"><i class="fa-solid fa-id-card"></i> Validación del certificado</p>
    @switch (check.status) {
      @case ('disabled') { <p>Validación automática deshabilitada. Revisa la foto adjunta.</p> }
      @case ('unavailable') { <p>No fue posible validar automáticamente. Revisa la foto adjunta.</p> }
      @default {
        <p><strong>Coincidencia: {{ check.matchPercent }} %</strong></p>
        @if (!check.isElectoralCertificate) {
          <p>No se reconoció el texto "certificado electoral" en la foto.</p>
        }
        <ul>
          @for (item of check.fields; track item.field) {
            <li>{{ item.field }}: {{ item.percent }} % (maestro: {{ item.expected }} / foto: {{ item.read || 'no leído' }})</li>
          }
        </ul>
        <p>Departamento: {{ check.department || '—' }} · Municipio/Distrito: {{ check.municipality || '—' }}</p>
      }
    }
  </div>
}
```

---

## 8. Verificación

1. `ng build`.
2. Aparece la tarjeta nueva y, al elegirla, solo se ven día, jornada y foto.
3. Creando en noviembre, el calendario solo permite días de diciembre.
4. Sin fecha, jornada o foto, muestra el aviso y no envía. Un PDF o una foto de más de 5 MB se rechaza.
5. Si el API rechaza (por ejemplo, día ya ocupado), el formulario no se pierde.
6. Cambiar a **Permiso** y volver: las fechas, el motivo y el responsable se comportan como antes.
7. En "Mis solicitudes" no aparece **Editar** para esta licencia.
8. Como líder: ve el día, la jornada, "Validación automática deshabilitada" y abre la foto.
