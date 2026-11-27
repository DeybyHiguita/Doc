# Guía Angular: rediseño de Certificados (listado y formulario, con Joy)

Deja `/certificates` y `/certificates/new` con el estilo de **Nueva solicitud**. Nada de este código está compilado ni probado.

Rutas relativas a `src/app/features/certificates` (salvo las que empiezan por `src/`).

## 0. Antes de empezar: revisa el API

En `CertificateController.GetRequestsByUserEmail` el segundo parámetro debe ser `true`:

```csharp
var requests = await _requestService.GetRequestsByUserEmailAsync(dto.Email, true);
```

Con `false`, el listado de certificados trae las solicitudes comunes (permisos, licencias) y no los certificados.

Aplica además la sección 4.1 y 4.3 de [certificados-separar-solicitudes.md](certificados-separar-solicitudes.md): crea `hasCertificateHistory`, que usa la tabla de esta guía.

## 1. Cómo queda

```text
LISTADO
┌ Mis certificados ────────────────────────  ╭──────────────────────────╮     ┐
│ Ana, pide y consulta tus certificados.     │ Tienes 1 en revisión     │  JOY
│ [ + Nuevo certificado ]                    ╰──────────────────────────╯     │
└─────────────────────────────────────────────────────────────────────────────┘
[ Todas 6 ] [ En revisión 1 ] [ Aprobadas 5 ] [ Rechazadas o devueltas 0 ]
[ Tipo ▾ ]  [ Desde ]  [ Hasta ]  [ Limpiar ]
│ Tipo | Motivo | Fecha | Observaciones | Estado | Acciones                   │

FORMULARIO
┌ Nuevo certificado ─────────────────────────────────────────────────────  JOY ┐
← Volver a certificados
┌ (1) Tipo:  [Cesantías] [Certificado Laboral] [Ingresos y Retenciones] ┐ ┌ Ayuda ┐
│ (2) Datos de la solicitud                                             │ │  JOY  │
│ (3) Observaciones (solo cesantías)                                    │ └───────┘
└───────────────────────────────────────────────────────────────────────┘
```

Además del estilo, cambia esto:

| Cambio | Detalle |
|---|---|
| Botón "Ver historial" repetido | Hoy cada fila muestra dos. El laboral y el de ingresos y retenciones quedan sin ninguno. |
| Documentos de cesantías | `updateFileFields` no se llama desde ninguna parte, así que hoy no aparecen. **Al conectarlo, vuelven a ser obligatorios.** |
| Editar archivos | Carga los documentos del motivo y permite retroceder. |
| Cambiar de tipo | Limpia el motivo y los documentos, para que no bloqueen el envío de otro certificado. |
| Eliminar | Pide confirmación. |
| Filtros | El tipo sale de tus certificados (hoy solo ofrece Cesantías) y se corrige la comparación de fechas. |
| Datos fijos en el código | El formulario trae nombre, correo y documento de una persona como valores iniciales. Quedan vacíos. |

---

# Parte A — Archivos compartidos

## 2. Nuevo: `presentation/shared/certificate-type-visuals.ts`

```ts
import { ConstanValues } from '@shared/common/constant-values';

/** Nombre visible, icono, color y frase de cada certificado. */
export interface CertificateTypeVisual {
  readonly label: string;
  readonly icon: string;
  readonly tone: string;
  readonly blurb: string;
}

const VISUALS: Record<string, CertificateTypeVisual> = {
  [ConstanValues.CesantiasRequestName]: {
    label: 'Cesantías', icon: 'fa-building-columns', tone: '#d99200', blurb: 'Retiro parcial',
  },
  [ConstanValues.EmploymentRequestName]: {
    label: 'Certificado Laboral', icon: 'fa-file-contract', tone: '#1d4ed8', blurb: 'Llega a tu correo',
  },
  [ConstanValues.IncomeWithholdingRequestName]: {
    label: 'Ingresos y Retenciones', icon: 'fa-file-invoice-dollar', tone: '#0f766e', blurb: 'Formulario 220',
  },
};

export function certificateTypeVisual(type: string): CertificateTypeVisual {
  return VISUALS[type] ?? { label: type, icon: 'fa-file-lines', tone: '#6b7488', blurb: '' };
}
```

## 3. Nuevo: `src/styles/_list-page.scss`

Estilo del listado (el mismo de la guía de solicitudes), en un solo archivo para reutilizarlo.

```scss
@use '../app/features/puntos-dorados/presentation/user/ui/pd-user' as pd;

:host {
  @include pd.pd-tokens;
  display: block;
  font-family: 'Montserrat', 'Segoe UI', sans-serif;
  color: var(--pd-ink);
}

.rl-page {
  // Espacio al final para que la burbuja del chat no tape el contenido.
  padding: 0.9rem 1.5rem 5.5rem;
}

.rl {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1.1rem;
  max-width: 1200px;
  margin: 0 auto;
}

.rl-gold {
  @include pd.pd-btn-gold;
}

.rl-outline {
  @include pd.pd-btn-outline;
}

// ── Cabecera con Joy ─────────────────────────────────────────────────
.rl-hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  min-height: 9rem;
  padding: 1.1rem 2rem;
  overflow: hidden;
  border-radius: var(--pd-radius);
  background: linear-gradient(135deg, #fffbeb 0%, #ffffff 100%);
  box-shadow: var(--pd-shadow);

  h1 {
    margin: 0;
    color: var(--pd-navy);
    font-size: clamp(1.7rem, 3.2vw, 2.3rem);
    font-weight: 800;
    line-height: 1.1;
  }

  &__text p {
    margin: 0.6rem 0 0.9rem;
    color: #34476f;
    line-height: 1.5;
  }

  &__joy {
    display: flex;
    align-items: center;
    gap: 1.1rem;

    app-joy-mascot {
      flex: 0 0 auto;
      margin: -0.5rem 0;
    }
  }
}

.rl-bubble {
  position: relative;
  max-width: 15rem;
  margin: 0;
  padding: 0.75rem 1rem;
  border: 1px solid var(--pd-line);
  border-radius: 16px;
  background: #fff;
  box-shadow: var(--pd-shadow-sm);
  color: var(--pd-navy);
  font-size: 0.85rem;
  font-weight: 700;
  line-height: 1.4;

  &::after {
    content: '';
    position: absolute;
    top: 50%;
    right: -7px;
    width: 12px;
    height: 12px;
    border-top: 1px solid var(--pd-line);
    border-right: 1px solid var(--pd-line);
    background: #fff;
    transform: translateY(-50%) rotate(45deg);
  }
}

// ── Resumen por estado ───────────────────────────────────────────────
.rl-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(12rem, 100%), 1fr));
  gap: 0.75rem;
}

.rl-stat {
  --tone: var(--pd-navy-2);
  display: grid;
  grid-template-columns: auto 1fr;
  align-items: center;
  column-gap: 0.8rem;
  padding: 0.8rem 1rem;
  border: 1.5px solid var(--pd-line);
  border-radius: 16px;
  background: var(--pd-surface);
  color: var(--pd-ink);
  font-family: inherit;
  text-align: left;
  cursor: pointer;
  transition: transform 0.18s var(--pd-ease), border-color 0.18s ease, background-color 0.18s ease, box-shadow 0.18s ease;

  &:hover {
    border-color: var(--tone);
    transform: translateY(-2px);
  }

  &:focus-visible {
    outline: 3px solid var(--pd-navy);
    outline-offset: 2px;
  }

  &__icon {
    display: grid;
    grid-row: span 2;
    place-items: center;
    width: 2.6rem;
    height: 2.6rem;
    border-radius: 12px;
    background: color-mix(in srgb, var(--tone) 16%, #fff);
    color: var(--tone);
    font-size: 1.1rem;
  }

  &__count {
    color: var(--pd-navy);
    font-size: 1.4rem;
    font-weight: 800;
    line-height: 1.1;
  }

  &__label {
    color: var(--pd-muted);
    font-size: 0.76rem;
    font-weight: 600;
  }

  &.is-active {
    border-color: var(--tone);
    background: color-mix(in srgb, var(--tone) 9%, #fff);
    box-shadow: 0 8px 20px color-mix(in srgb, var(--tone) 28%, transparent);

    .rl-stat__icon {
      background: var(--tone);
      color: #fff;
    }
  }
}

// ── Tarjetas y filtros ───────────────────────────────────────────────
.rl-card {
  @include pd.pd-card;
  padding: 1.25rem 1.5rem;
}

.rl-filters {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 0.9rem;
}

.rl-filter {
  flex: 1 1 12rem;
}

.form-label {
  display: block;
  margin-bottom: 0.3rem;
  color: var(--pd-navy);
  font-size: 0.82rem;
  font-weight: 700;
}

.form-control,
.form-select {
  min-height: 2.75rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  color: var(--pd-ink);
  font-size: 0.88rem;

  &:focus {
    border-color: var(--pd-gold);
    box-shadow: none;
    outline: 3px solid rgb(255 198 26 / 0.3);
  }
}

// ── Tabla ────────────────────────────────────────────────────────────
.rl-list {
  border-left: 4px solid var(--pd-gold);
}

.rl-scroll {
  overflow-x: auto;
}

.rl-table {
  width: 100%;
  min-width: 760px;
  border-collapse: collapse;

  th {
    padding: 0.4rem 0.75rem 0.8rem;
    border-bottom: 2px solid var(--pd-line);
    color: var(--pd-navy);
    font-size: 0.78rem;
    font-weight: 800;
    text-align: left;
  }

  td {
    padding: 0.85rem 0.75rem;
    border-bottom: 1px solid var(--pd-line);
    font-size: 0.85rem;
    vertical-align: middle;
  }

  tbody tr {
    transition: background-color 0.18s ease;

    &:hover {
      background: #fffbeb;
    }

    &:last-child td {
      border-bottom: 0;
    }
  }

  &__dates {
    white-space: nowrap;
  }

  &__notes {
    display: -webkit-box;
    max-width: 16rem;
    overflow: hidden;
    color: var(--pd-muted);
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
    line-clamp: 2;
  }

  th.rl-table__actions {
    text-align: center;
  }
}

.rl-type {
  --tone: #6b7488;
  display: inline-flex;
  align-items: center;
  gap: 0.65rem;
  font-weight: 800;

  &__icon {
    display: grid;
    flex: 0 0 auto;
    place-items: center;
    width: 2.4rem;
    height: 2.4rem;
    border-radius: 12px;
    background: color-mix(in srgb, var(--tone) 16%, #fff);
    color: var(--tone);
  }
}

.rl-status {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.3rem 0.8rem;
  border-radius: 999px;
  font-size: 0.76rem;
  font-weight: 700;
  white-space: nowrap;

  &.is-pending { background: var(--pd-gold-soft); color: #7a4f00; }
  &.is-ok      { background: #dcfce7; color: #166534; }
  &.is-bad     { background: #fee2e2; color: #991b1b; }
  &.is-info    { background: #e0edff; color: #1b3270; }
}

.rl-actions {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
}

.rl-icon {
  display: grid;
  place-items: center;
  width: 2.4rem;
  height: 2.4rem;
  border: 1px solid var(--pd-line);
  border-radius: 12px;
  background: #fff;
  color: var(--pd-navy);
  cursor: pointer;
  transition: background-color 0.18s ease, border-color 0.18s ease;

  &:hover:not(:disabled) {
    border-color: var(--pd-gold);
    background: var(--pd-gold-soft);
  }

  &:focus-visible {
    outline: 2px solid var(--pd-navy);
    outline-offset: 2px;
  }

  &:disabled {
    opacity: 0.5;
    cursor: wait;
  }

  &--danger {
    color: var(--pd-bad);

    &:hover:not(:disabled) {
      border-color: var(--pd-bad);
      background: #fee2e2;
    }
  }
}

.rl-foot {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-top: 0.9rem;
  color: var(--pd-muted);
  font-size: 0.8rem;
  font-weight: 600;
}

// ── Estados vacíos y carga ───────────────────────────────────────────
.rl-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.6rem;
  text-align: center;

  h2 {
    margin: 0.4rem 0 0;
    color: var(--pd-navy);
    font-size: 1.15rem;
    font-weight: 800;
  }

  p {
    margin: 0 0 0.4rem;
    color: var(--pd-muted);
    font-size: 0.88rem;
  }
}

.rl-skeleton {
  height: 3.2rem;
  margin-bottom: 0.75rem;
  border-radius: 12px;
  background: linear-gradient(90deg, #eef2fa 25%, #f8faff 50%, #eef2fa 75%);
  background-size: 200% 100%;
  animation: rl-shimmer 1.4s linear infinite;

  &:last-child {
    margin-bottom: 0;
  }
}

@keyframes rl-shimmer {
  to {
    background-position: -200% 0;
  }
}

// ── Pantallas pequeñas ───────────────────────────────────────────────
@media (max-width: 899.98px) {
  .rl-bubble {
    display: none;
  }
}

@media (max-width: 767.98px) {
  .rl-table {
    display: block;
    min-width: 0;

    thead {
      display: none;
    }

    tbody,
    tr {
      display: block;
    }

    tr {
      margin-bottom: 0.75rem;
      padding: 0.35rem 0;
      border: 1px solid var(--pd-line);
      border-radius: 16px;
    }

    td,
    tbody tr:last-child td {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      padding: 0.45rem 0.9rem;
      border: 0;
      text-align: right;

      &::before {
        content: attr(data-label);
        color: var(--pd-muted);
        font-size: 0.74rem;
        font-weight: 700;
        text-align: left;
      }
    }
  }
}

@media (max-width: 599.98px) {
  .rl-page {
    padding: 1rem 0 5.5rem;
  }

  .rl-hero {
    flex-direction: column;
    align-items: stretch;
    padding: 1.25rem;

    &__joy app-joy-mascot {
      display: none;
    }
  }

  .rl-bubble {
    display: block;
    max-width: none;

    &::after {
      display: none;
    }
  }

  .rl-card {
    padding: 1rem;
  }

  .rl-filters .rl-outline,
  .rl-gold {
    width: 100%;
  }
}

@include pd.pd-reduced-motion {
  .rl-stat {
    transition: none;

    &:hover {
      transform: none;
    }
  }

  .rl-skeleton {
    animation: none;
  }
}
```

> Si ya aplicaste la guía de solicitudes, puedes dejar `request-table-component.scss` en una sola línea: `@use '../../../../../styles/list-page';`

---

# Parte B — Listado (`presentation/certificate-table`)

## 4. `certificate-table.component.ts` (reemplazar completo)

```ts
import { DatePipe } from '@angular/common';
import {
  ChangeDetectionStrategy,
  Component,
  computed,
  effect,
  EventEmitter,
  inject,
  input,
  Output,
  signal,
  untracked
} from '@angular/core';
import { FormsModule } from '@angular/forms';
import { firstValueFrom } from 'rxjs';

import { CertificateFacade } from '@features/certificates/application/certificate.fecade';
import { Certificate, hasCertificateHistory } from '@features/certificates/domain/certificates';
import { JoyMascotComponent } from '@features/puntos-dorados/presentation/user/ui/joy-mascot/joy-mascot.component';
import { HistorialState } from '@features/request/domain/request-state';
import { ConstanValues } from '@shared/common/constant-values';
import { PaginationComponent } from '@shared/components/pagination/pagination.component';
import { UserGraph } from '@shared/entities/graph-entities/user-graph-entity';
import { NotificationService } from '@shared/services/notification.service';
import { confirmDanger } from '@shared/utils/feedback';
import { TableUtils } from '@shared/utils/table.utils';
import { certificateTypeVisual } from '../shared/certificate-type-visuals';

type LoadState = 'loading' | 'ready' | 'error';
type GroupKey = 'all' | 'review' | 'approved' | 'attention';
type DownloadKind = 'cesantias' | 'employment' | null;

interface StatusGroup {
  readonly key: GroupKey;
  readonly label: string;
  readonly icon: string;
  readonly tone: string;
  readonly states: readonly HistorialState[];
}

const STATUS_GROUPS: readonly StatusGroup[] = [
  { key: 'all', label: 'Todas', icon: 'fa-layer-group', tone: '#1b3270', states: Object.values(HistorialState) },
  { key: 'review', label: 'En revisión', icon: 'fa-hourglass-half', tone: '#d99200', states: [HistorialState.Creada, HistorialState.Pendiente] },
  { key: 'approved', label: 'Aprobadas', icon: 'fa-circle-check', tone: '#16a34a', states: [HistorialState.Aprobada] },
  { key: 'attention', label: 'Rechazadas o devueltas', icon: 'fa-rotate-left', tone: '#dc2626', states: [HistorialState.Rechazada, HistorialState.Devuelta] },
];

const STATUS_STYLES: Record<HistorialState, { icon: string; css: string }> = {
  [HistorialState.Creada]: { icon: 'fa-paper-plane', css: 'is-info' },
  [HistorialState.Pendiente]: { icon: 'fa-hourglass-half', css: 'is-pending' },
  [HistorialState.Aprobada]: { icon: 'fa-circle-check', css: 'is-ok' },
  [HistorialState.Rechazada]: { icon: 'fa-circle-xmark', css: 'is-bad' },
  [HistorialState.Devuelta]: { icon: 'fa-rotate-left', css: 'is-info' },
};

const PAGE_SIZE = 10;

/** yyyy-MM-dd en hora local: el mismo formato que entrega un input date. */
function dayKey(date: Date): string {
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  return `${date.getFullYear()}-${month}-${day}`;
}

function downloadKind(certificate: Certificate): DownloadKind {
  if (certificate.estado !== HistorialState.Aprobada) return null;
  if (certificate.tipo === ConstanValues.CesantiasRequestName) return 'cesantias';
  if (certificate.tipo === ConstanValues.EmploymentRequestName) return 'employment';
  return null;
}

@Component({
  selector: 'app-certificate-table',
  standalone: true,
  imports: [DatePipe, FormsModule, PaginationComponent, JoyMascotComponent],
  templateUrl: './certificate-table.component.html',
  styleUrls: ['./certificate-table.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class CertificateTable {
  private readonly facade = inject(CertificateFacade);
  private readonly notifications = inject(NotificationService);

  readonly userGraphInfo = input<UserGraph | null>(null);
  readonly userName = input<string>('');

  @Output() openHistoryEvent = new EventEmitter<Certificate>();
  @Output() openNewCertificateRequestEvent = new EventEmitter<void>();
  @Output() openEditRequestEvent = new EventEmitter<Certificate>();

  readonly state = signal<LoadState>('loading');
  readonly items = signal<Certificate[]>([]);
  readonly deletingId = signal<number | null>(null);

  readonly typeFilter = signal('');
  readonly fromFilter = signal('');
  readonly toFilter = signal('');
  readonly groupFilter = signal<GroupKey>('all');
  private readonly page = signal(1);

  private readonly email = computed(() => this.userGraphInfo()?.mail ?? '');

  readonly firstName = computed(() => {
    const first = this.userName().trim().split(/\s+/)[0] ?? '';
    return first ? first.charAt(0).toUpperCase() + first.slice(1).toLowerCase() : '';
  });

  readonly joyMessage = computed(() => {
    if (this.state() === 'loading') return 'Estoy buscando tus certificados…';
    if (this.state() === 'error') return 'No pude traer tus certificados. Intentemos de nuevo.';
    if (!this.items().length) return '¿Necesitas un certificado? Pídelo aquí.';

    const review = STATUS_GROUPS.find(g => g.key === 'review')!.states;
    const count = this.items().filter(c => review.includes(c.estado)).length;

    if (!count) return '¡Todo al día! No tienes certificados en revisión.';
    return count === 1 ? 'Tienes 1 solicitud en revisión.' : `Tienes ${count} solicitudes en revisión.`;
  });

  readonly types = computed(() =>
    [...new Set(this.items().map(c => c.tipo))]
      .map(value => ({ value, label: certificateTypeVisual(value).label }))
      .sort((a, b) => a.label.localeCompare(b.label, 'es')));

  /** Aplica tipo y fechas; el estado se filtra después para que las tarjetas cuenten bien. */
  private readonly matching = computed(() => {
    const type = this.typeFilter();
    const from = this.fromFilter();
    const to = this.toFilter();

    return this.items().filter(c =>
      (!type || c.tipo === type) &&
      (!from || dayKey(c.fecha) >= from) &&
      (!to || dayKey(c.fecha) <= to));
  });

  readonly groups = computed(() => {
    const list = this.matching();
    return STATUS_GROUPS.map(g => ({ ...g, count: list.filter(c => g.states.includes(c.estado)).length }));
  });

  private readonly filtered = computed(() => {
    const states = STATUS_GROUPS.find(g => g.key === this.groupFilter())!.states;
    return this.matching().filter(c => states.includes(c.estado));
  });

  readonly total = computed(() => this.filtered().length);
  readonly totalPages = computed(() => Math.max(1, Math.ceil(this.total() / PAGE_SIZE)));
  readonly currentPage = computed(() => Math.min(this.page(), this.totalPages()));

  readonly rangeStart = computed(() => (this.currentPage() - 1) * PAGE_SIZE + 1);
  readonly rangeEnd = computed(() => Math.min(this.currentPage() * PAGE_SIZE, this.total()));

  readonly rows = computed(() =>
    this.filtered()
      .slice(this.rangeStart() - 1, this.rangeEnd())
      .map(certificate => ({
        certificate,
        visual: certificateTypeVisual(certificate.tipo),
        status: STATUS_STYLES[certificate.estado],
        detail: certificate.tipo === ConstanValues.CesantiasRequestName
          ? certificate.motivo
          : certificate.propositoCertificado,
        // Ingresos y retenciones solo llega por correo: no se descarga.
        emailOnly: certificate.tipo === ConstanValues.IncomeWithholdingRequestName,
        hasHistory: hasCertificateHistory(certificate.tipo),
        canEdit: certificate.estado === HistorialState.Pendiente || certificate.estado === HistorialState.Devuelta,
        canDelete: certificate.estado === HistorialState.Pendiente,
        download: downloadKind(certificate),
      })));

  readonly hasFilters = computed(() =>
    !!(this.typeFilter() || this.fromFilter() || this.toFilter()) || this.groupFilter() !== 'all');

  constructor() {
    effect(() => {
      if (this.email()) untracked(() => void this.load());
    });
  }

  async load(): Promise<void> {
    const email = this.email();
    if (!email) return;

    this.state.set('loading');
    try {
      const response = await firstValueFrom(await this.facade.getRequestsByUser(email));
      if (response.hasError) {
        console.error('Errores al obtener certificados:', response.errors);
        this.state.set('error');
        return;
      }

      this.items.set(response.response.map((r: any) => this.toCertificate(r)));
      this.state.set('ready');
    } catch (err) {
      console.error('Error al obtener certificados:', err);
      this.state.set('error');
    }
  }

  setType(value: string): void {
    this.typeFilter.set(value);
    this.page.set(1);
  }

  setFrom(value: string): void {
    this.fromFilter.set(value);
    this.page.set(1);
  }

  setTo(value: string): void {
    this.toFilter.set(value);
    this.page.set(1);
  }

  setGroup(key: GroupKey): void {
    this.groupFilter.set(key);
    this.page.set(1);
  }

  clearFilters(): void {
    this.typeFilter.set('');
    this.fromFilter.set('');
    this.toFilter.set('');
    this.setGroup('all');
  }

  goToPage(page: number): void {
    this.page.set(page);
  }

  async remove(certificate: Certificate): Promise<void> {
    const confirmed = await confirmDanger(
      'Eliminar solicitud',
      `¿Quieres eliminar tu solicitud de ${certificateTypeVisual(certificate.tipo).label}? Esta acción no se puede deshacer.`,
      'Eliminar');
    if (!confirmed) return;

    this.deletingId.set(certificate.idSolicitud);
    try {
      const response = await firstValueFrom(await this.facade.removeRequest(certificate.idSolicitud));
      if (response.hasError) {
        this.notifications.error('No se pudo eliminar la solicitud.', 'toast');
      } else {
        this.notifications.success('Solicitud eliminada correctamente.', 'toast');
        await this.load();
      }
    } catch (err) {
      console.error('Error al eliminar solicitud:', err);
      this.notifications.error('Error inesperado al eliminar la solicitud.', 'toast');
    } finally {
      this.deletingId.set(null);
    }
  }

  async download(certificate: Certificate, kind: DownloadKind): Promise<void> {
    try {
      if (kind === 'cesantias') {
        await this.facade.downloadCesantiasLetter(certificate.idSolicitud, this.email());
      } else {
        await this.facade.downloadEmploymentCertificate(certificate.idSolicitud, this.email());
      }
      this.notifications.success('Descarga iniciada correctamente.', 'toast');
    } catch (err) {
      console.error('Error al descargar el certificado:', err);
      this.notifications.error('No se pudo descargar el certificado.', 'toast');
    }
  }

  private toCertificate(request: any): Certificate {
    const emptyDate = new Date('0001-01-01T00:00:00');
    return {
      idSolicitud: request.requestId,
      category: request.type.includes('Certificado') ? 'Certificado' : 'Cesantías',
      tipo: request.type,
      fecha: request.createdAt ? new Date(request.createdAt) : emptyDate,
      documento: request.documentNumber ?? '',
      fondoCesantias: request.cesantiasEntity ?? '',
      montoSolicitado: request.requestedAmount ?? 0,
      caracteristicasCertificado: request.certificateCharacteristics ?? '',
      observaciones: request.observation ?? '',
      propositoCertificado: TableUtils.mapReasonFromValue(request.certificatePurpose) ?? '',
      motivo: TableUtils.mapReasonFromValue(request.reason) ?? '',
      estado: TableUtils.mapStatus(request.status),
      documentosAdjuntos: request.attachedDocuments ?? [],
      attachedDocuments: request.attachedDocuments ?? [],
    };
  }
}
```

## 5. `certificate-table.component.html` (reemplazar completo)

```html
<div class="rl-page">
  <div class="rl">

    <header class="rl-hero">
      <div class="rl-hero__text">
        <h1>Mis certificados</h1>
        <p>{{ firstName() ? firstName() + ', p' : 'P' }}ide y consulta tus certificados.</p>
        <button type="button" class="rl-gold" (click)="openNewCertificateRequestEvent.emit()">
          <i class="fa-solid fa-plus" aria-hidden="true"></i>
          Nuevo certificado
        </button>
      </div>

      <div class="rl-hero__joy">
        <p class="rl-bubble" role="status">{{ joyMessage() }}</p>
        <app-joy-mascot pose="wave" [size]="150" />
      </div>
    </header>

    @if (state() === 'loading') {

      <div class="rl-card" aria-busy="true" aria-label="Cargando certificados">
        @for (i of [1, 2, 3, 4]; track i) {
          <div class="rl-skeleton"></div>
        }
      </div>

    } @else if (state() === 'error') {

      <div class="rl-card rl-empty">
        <app-joy-mascot pose="default" [size]="110" />
        <h2>Algo salió mal</h2>
        <p>No pudimos consultar tus certificados.</p>
        <button type="button" class="rl-outline" (click)="load()">
          <i class="fa-solid fa-rotate-right" aria-hidden="true"></i>
          Reintentar
        </button>
      </div>

    } @else if (!items().length) {

      <div class="rl-card rl-empty">
        <app-joy-mascot pose="more" [size]="130" />
        <h2>Aún no tienes certificados</h2>
        <p>Pide tu certificado laboral, de ingresos y retenciones o tus cesantías.</p>
        <button type="button" class="rl-gold" (click)="openNewCertificateRequestEvent.emit()">
          Pedir mi primer certificado
        </button>
      </div>

    } @else {

      <div class="rl-stats" role="group" aria-label="Filtrar por estado">
        @for (g of groups(); track g.key) {
          <button type="button" class="rl-stat" [style.--tone]="g.tone"
            [class.is-active]="groupFilter() === g.key"
            [attr.aria-pressed]="groupFilter() === g.key"
            (click)="setGroup(g.key)">
            <span class="rl-stat__icon"><i class="fa-solid {{ g.icon }}" aria-hidden="true"></i></span>
            <span class="rl-stat__count">{{ g.count }}</span>
            <span class="rl-stat__label">{{ g.label }}</span>
          </button>
        }
      </div>

      <div class="rl-card rl-filters">
        <div class="rl-filter">
          <label for="cl-type" class="form-label">Tipo de certificado</label>
          <select id="cl-type" class="form-select" [ngModel]="typeFilter()" (ngModelChange)="setType($event)">
            <option value="">Todos</option>
            @for (type of types(); track type.value) {
              <option [value]="type.value">{{ type.label }}</option>
            }
          </select>
        </div>

        <div class="rl-filter">
          <label for="cl-from" class="form-label">Desde</label>
          <input id="cl-from" type="date" class="form-control" [attr.max]="toFilter() || null"
            [ngModel]="fromFilter()" (ngModelChange)="setFrom($event)" />
        </div>

        <div class="rl-filter">
          <label for="cl-to" class="form-label">Hasta</label>
          <input id="cl-to" type="date" class="form-control" [attr.min]="fromFilter() || null"
            [ngModel]="toFilter()" (ngModelChange)="setTo($event)" />
        </div>

        <button type="button" class="rl-outline" [disabled]="!hasFilters()" (click)="clearFilters()">
          <i class="fa-solid fa-eraser" aria-hidden="true"></i>
          Limpiar
        </button>
      </div>

      <section class="rl-card rl-list" aria-label="Listado de certificados">
        @if (!total()) {

          <div class="rl-empty">
            <app-joy-mascot pose="default" [size]="100" />
            <h2>Sin resultados</h2>
            <p>Ningún certificado coincide con los filtros.</p>
            <button type="button" class="rl-outline" (click)="clearFilters()">Limpiar filtros</button>
          </div>

        } @else {

          <div class="rl-scroll">
            <table class="rl-table">
              <thead>
                <tr>
                  <th scope="col">Tipo</th>
                  <th scope="col">Motivo</th>
                  <th scope="col">Fecha</th>
                  <th scope="col">Observaciones</th>
                  <th scope="col">Estado</th>
                  <th scope="col" class="rl-table__actions">Acciones</th>
                </tr>
              </thead>
              <tbody>
                @for (row of rows(); track row.certificate.idSolicitud) {
                  <tr>
                    <td data-label="Tipo">
                      <span class="rl-type" [style.--tone]="row.visual.tone">
                        <span class="rl-type__icon"><i class="fa-solid {{ row.visual.icon }}" aria-hidden="true"></i></span>
                        {{ row.visual.label }}
                      </span>
                    </td>
                    <td data-label="Motivo">{{ row.detail || '—' }}</td>
                    <td data-label="Fecha" class="rl-table__dates">{{ row.certificate.fecha | date:'dd/MM/yyyy' }}</td>
                    <td data-label="Observaciones">
                      <span class="rl-table__notes" [title]="row.certificate.observaciones">
                        {{ row.certificate.observaciones || '—' }}
                      </span>
                    </td>
                    <td data-label="Estado">
                      <span class="rl-status {{ row.status.css }}">
                        <i class="fa-solid {{ row.status.icon }}" aria-hidden="true"></i>
                        {{ row.certificate.estado }}
                      </span>
                    </td>
                    <td data-label="Acciones" class="rl-table__actions">
                      <div class="rl-actions">
                        @if (row.emailOnly) {
                          <span class="cl-sent" title="Enviado a tu correo corporativo">
                            <i class="fa-solid fa-envelope-circle-check" aria-hidden="true"></i>
                            Enviado a tu correo
                          </span>
                        }
                        @if (row.hasHistory) {
                          <button type="button" class="rl-icon" title="Ver historial" aria-label="Ver historial"
                            (click)="openHistoryEvent.emit(row.certificate)">
                            <i class="fa-solid fa-eye" aria-hidden="true"></i>
                          </button>
                        }
                        @if (row.download) {
                          <button type="button" class="rl-icon" title="Descargar" aria-label="Descargar certificado"
                            (click)="download(row.certificate, row.download)">
                            <i class="fa-solid fa-download" aria-hidden="true"></i>
                          </button>
                        }
                        @if (row.canEdit) {
                          <button type="button" class="rl-icon" title="Editar" aria-label="Editar"
                            (click)="openEditRequestEvent.emit(row.certificate)">
                            <i class="fa-solid fa-pen-to-square" aria-hidden="true"></i>
                          </button>
                        }
                        @if (row.canDelete) {
                          <button type="button" class="rl-icon rl-icon--danger" title="Eliminar" aria-label="Eliminar"
                            [disabled]="deletingId() === row.certificate.idSolicitud" (click)="remove(row.certificate)">
                            <i class="fa-solid fa-trash" aria-hidden="true"></i>
                          </button>
                        }
                      </div>
                    </td>
                  </tr>
                }
              </tbody>
            </table>
          </div>

          <footer class="rl-foot">
            <span>Mostrando {{ rangeStart() }}–{{ rangeEnd() }} de {{ total() }}</span>
            @if (totalPages() > 1) {
              <app-pagination [currentPage]="currentPage()" [totalPages]="totalPages()" (pageChange)="goToPage($event)" />
            }
          </footer>

        }
      </section>

    }
  </div>
</div>
```

## 6. `certificate-table.component.scss` (reemplazar completo)

```scss
@use '../../../../../styles/list-page';

.cl-sent {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.35rem 0.75rem;
  border-radius: 999px;
  background: #e0edff;
  color: var(--pd-navy-2);
  font-size: 0.74rem;
  font-weight: 700;
  white-space: nowrap;
}
```

## 7. `presentation/certificate-page`

En `certificate-page.component.html`, acorta el subtítulo y pasa el nombre a la tabla:

```html
<app-header
  [title]="'Módulo de Certificados'"
  [userName]="userName()"
  [userEmail]="userEmail()"
  [userRole]="userRole()"
  [notificationCount]="notificationCount()"
  [subText]="'Solicita y gestiona tus certificados.'">
</app-header>
```

```html
<app-certificate-table
  [userGraphInfo]="userGraphInfo()"
  [userName]="userName()"
  (openHistoryEvent)="openCertificateHistory($event)"
  (openNewCertificateRequestEvent)="openCertificateForm()"
  (openEditRequestEvent)="openEditRequestModal($event)">
</app-certificate-table>
```

En `certificate-page.component.scss` borra la regla `.table-container`.

---

# Parte C — Formulario (`presentation/certification-form`)

## 8. `certification-form.component.ts` (cambios)

**a. Imports** (arriba del archivo) y en `imports` del `@Component` agrega `JoyMascotComponent`:

```ts
import { JoyMascotComponent } from '@features/puntos-dorados/presentation/user/ui/joy-mascot/joy-mascot.component';
import { certificateTypeVisual } from '../shared/certificate-type-visuals';
```

**b. Valores iniciales** — reemplaza estas tres líneas para que no quede ningún dato personal:

```ts
userName = signal<string>('');
userEmail = signal<string>('');
documentId = signal<string>('');
```

**c. Propiedades nuevas** (junto a `cesantiasRequestTypes`):

```ts
readonly typeCards = SelectTagOptions.selectCesantiasRequestTypes.map(t => ({
  value: t.value,
  ...certificateTypeVisual(t.value),
}));

readonly firstName = computed(() => {
  const first = this.userName().trim().split(/\s+/)[0] ?? '';
  return first ? first.charAt(0).toUpperCase() + first.slice(1).toLowerCase() : '';
});
```

**d. Métodos nuevos:**

```ts
selectType(value: string): void {
  const control = this.form.get('type');

  if (control?.value !== value) {
    // Los documentos son del tipo anterior: si quedan, bloquean el envío.
    this.attachedDocumentsFA.clear();
    this.form.get('reason')?.setValue('');
    this.isEditingFiles.set(false);
  }

  control?.setValue(value);
  control?.markAsTouched();
  control?.markAsDirty();
}

onReasonChange(reason: string): void {
  // Al editar, los documentos solo se piden dentro de "Editar archivos".
  if (!this.isEditMode() || this.isEditingFiles()) {
    this.updateFileFields(reason);
  }
}
```

**e. Reemplaza `enterEditFilesMode` y `cancelEditFiles`:**

```ts
enterEditFilesMode(): void {
  this.updateFileFields(this.form.get('reason')?.value ?? '');
  this.isEditingFiles.set(true);
}

cancelEditFiles(): void {
  this.isEditingFiles.set(false);
  this.attachedDocumentsFA.clear();
}
```

## 9. `certification-form.component.html` (reemplazar completo)

```html
<app-layout [permissions]="permissions()">

  <app-header [title]="isEditMode() ? 'Editar Certificado' : 'Nuevo Certificado'" [userName]="userName()"
    [userEmail]="userEmail()" [userRole]="userRole()" [notificationCount]="notificationCount()"
    [subText]="isEditMode() ? 'Modifica los campos y guarda los cambios.' : 'Solicita tu certificado o retiro de cesantías.'">
  </app-header>

  <div class="rq-page">
    <div class="rq">

      <header class="rq-hero">
        <div class="rq-hero__text">
          <h1>{{ isEditMode() ? 'Editar certificado' : 'Nuevo certificado' }}</h1>
          <p>
            {{ isEditMode()
              ? 'Modifica los campos y guarda los cambios.'
              : (firstName() ? firstName() + ', e' : 'E') + 'lige qué necesitas y nosotros hacemos el resto.' }}
          </p>
          @if (currentType() === 'Certificado Laboral' || isIncomeWithholding()) {
            <p class="rq-hero__tag">
              <i class="fa-solid fa-envelope-circle-check" aria-hidden="true"></i>
              Te llega a tu correo
            </p>
          }
        </div>
        <app-joy-mascot class="rq-hero__joy" pose="wave" [size]="150" />
      </header>

      <div>
        <button type="button" class="back-link" (click)="goBack()">
          <i class="fa-solid fa-arrow-left" aria-hidden="true"></i>
          Volver a certificados
        </button>
      </div>

      <div class="form-layout">

        <!-- ── Formulario principal ─────────────────────────── -->
        <form [formGroup]="form" (ngSubmit)="onSubmit()" class="form-card form-column">

          <h2 class="rq-step" id="cf-type-label"><span class="rq-step__n">1</span> Tipo de certificado</h2>
          <div class="mb-4">
            <div class="rq-types" role="radiogroup" aria-labelledby="cf-type-label"
              [class.is-invalid]="form.get('type')?.invalid && form.get('type')?.touched">
              @for (card of typeCards; track card.value) {
                <button type="button" role="radio" class="rq-type"
                  [class.is-active]="currentType() === card.value"
                  [attr.aria-checked]="currentType() === card.value"
                  [style.--tone]="card.tone"
                  (click)="selectType(card.value)">
                  <span class="rq-type__icon"><i class="fa-solid {{ card.icon }}" aria-hidden="true"></i></span>
                  <span class="rq-type__name">{{ card.label }}</span>
                  <span class="rq-type__blurb">{{ card.blurb }}</span>
                </button>
              }
            </div>
            @if (form.get('type')?.invalid && form.get('type')?.touched) {
              <div class="field-error">Selecciona el tipo de certificado.</div>
            }
          </div>

          @if (currentType()) {
            <h2 class="rq-step"><span class="rq-step__n">2</span> Datos de la solicitud</h2>
          }

          <!-- ── Cesantías ────────────────────────────────────── -->
          @if (currentType() === 'Cesantias') {
            <div class="row g-3 mb-4">

              <div class="col-md-6">
                <label for="documentNumber" class="form-label">Número de documento</label>
                <div class="field-wrap">
                  <input id="documentNumber" type="text" class="form-control" formControlName="documentNumber"
                    placeholder="Solo dígitos, mín. 6 caracteres"
                    [class.is-invalid]="form.get('documentNumber')?.invalid && form.get('documentNumber')?.touched">
                  <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
                </div>
              </div>

              <div class="col-md-6">
                <label for="requestedAmount" class="form-label">Monto solicitado</label>
                <div class="field-wrap">
                  <input id="requestedAmount" type="text" inputmode="decimal" class="form-control"
                    formControlName="requestedAmount" currencyEsCo placeholder="Ej: 1.500.000"
                    [class.is-invalid]="form.get('requestedAmount')?.invalid && form.get('requestedAmount')?.touched">
                  <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
                </div>
                @if (form.get('requestedAmount')?.invalid && form.get('requestedAmount')?.touched) {
                  <div class="field-error">Ingrese un monto válido (mayor a 0).</div>
                }
              </div>

              <div class="col-md-6">
                <label for="cesantiasEntity" class="form-label">Fondo de Cesantías</label>
                <div class="field-wrap">
                  <select id="cesantiasEntity" class="form-select" formControlName="cesantiasEntity"
                    [class.is-invalid]="form.get('cesantiasEntity')?.invalid && form.get('cesantiasEntity')?.touched">
                    <option value="">Seleccione</option>
                    @for (fund of cesantiasFundOptions; track fund.value) {
                      <option [value]="fund.value">{{ fund.label }}</option>
                    }
                  </select>
                  <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
                </div>
              </div>

              <div class="col-md-6">
                <label for="reason" class="form-label">Motivo de la solicitud</label>
                <div class="field-wrap">
                  <select id="reason" class="form-select" formControlName="reason"
                    (change)="onReasonChange($any($event.target).value)"
                    [class.is-invalid]="form.get('reason')?.invalid && form.get('reason')?.touched">
                    <option value="">Seleccione</option>
                    @for (motivo of filteredReasons(); track motivo.value) {
                      <option [value]="motivo.value">{{ motivo.label }}</option>
                    }
                  </select>
                  <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
                </div>
              </div>

            </div>
          }

          <!-- ── Certificado Laboral ──────────────────────────── -->
          @if (currentType() === 'Certificado Laboral') {
            <div class="row g-3 mb-3">
              <div class="col-md-6">
                <label for="certificateCharacteristics" class="form-label">Características</label>
                <div class="field-wrap">
                  <select id="certificateCharacteristics" class="form-select" formControlName="certificateCharacteristics"
                    [class.is-invalid]="form.get('certificateCharacteristics')?.invalid && form.get('certificateCharacteristics')?.touched">
                    <option value="">Seleccione</option>
                    @for (t of certificateCharacteristics; track t.value) {
                      <option [value]="t.value">{{ t.label }}</option>
                    }
                  </select>
                  <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
                </div>
                @if (form.get('certificateCharacteristics')?.invalid && form.get('certificateCharacteristics')?.touched) {
                  <div class="field-error">Las características del certificado son obligatorias.</div>
                }
              </div>
            </div>

            <div class="cf-note mb-4" role="note">
              <i class="fa-solid fa-envelope-circle-check" aria-hidden="true"></i>
              <span>
                Una vez aprobado, el certificado te llega en PDF a <strong>{{ userEmail() }}</strong>.
                El PDF está <strong>protegido con contraseña</strong>: para abrirlo ingresa tu
                <strong>número de documento</strong> (sin puntos ni espacios).
              </span>
            </div>
          }

          <!-- ── Ingresos y Retenciones ───────────────────────── -->
          @if (isIncomeWithholding()) {
            <div class="row g-3 mb-3">
              <div class="col-md-6">
                <label for="taxYear" class="form-label">Año gravable</label>
                <div class="field-wrap">
                  <select id="taxYear" class="form-select" formControlName="taxYear"
                    [class.is-invalid]="form.get('taxYear')?.invalid && form.get('taxYear')?.touched">
                    <option [ngValue]="null">Seleccione</option>
                    @for (year of taxYears; track year) {
                      <option [ngValue]="year">{{ year }}</option>
                    }
                  </select>
                  <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
                </div>
                @if (form.get('taxYear')?.invalid && form.get('taxYear')?.touched) {
                  <div class="field-error">Selecciona el año gravable.</div>
                }
              </div>
            </div>

            <div class="cf-note mb-4" role="note">
              <i class="fa-solid fa-envelope-circle-check" aria-hidden="true"></i>
              <span>
                Se aprueba de inmediato y te llega en PDF a <strong>{{ userEmail() }}</strong>.
                Por seguridad no se descarga desde el portal. El PDF está
                <strong>protegido con contraseña</strong>: para abrirlo ingresa tu
                <strong>número de documento</strong> (sin puntos ni espacios).
              </span>
            </div>
          }

          <!-- ── Archivos guardados (al editar) ───────────────── -->
          @if (isEditMode() && editAttachedFiles().length && !isEditingFiles()) {
            <div class="files-section">
              <div class="files-section-header">
                <p class="form-section-title">Archivos adjuntos guardados</p>
                <button type="button" class="rq-gold rq-gold--sm" (click)="enterEditFilesMode()">
                  <i class="fa-solid fa-pen-to-square" aria-hidden="true"></i>
                  Editar archivos
                </button>
              </div>
              <div class="existing-files">
                @for (file of editAttachedFiles(); track file.fileName) {
                  <button type="button" class="existing-file-item"
                    [class.existing-file-item--loading]="viewingFile() === file.fileName"
                    [disabled]="viewingFile() !== null"
                    (click)="openAttachment(file)">
                    <div class="existing-file-icon">
                      <i class="fa-solid"
                        [ngClass]="file.contentType.includes('pdf') ? 'fa-file-pdf' : file.contentType.startsWith('image') ? 'fa-file-image' : 'fa-file-lines'"></i>
                    </div>
                    <div class="existing-file-info">
                      <span class="existing-file-name">{{ file.description || file.fileName }}</span>
                      <span class="existing-file-meta">{{ file.fileName }}</span>
                    </div>
                    @if (viewingFile() === file.fileName) {
                      <i class="fa-solid fa-spinner fa-spin existing-file-action"></i>
                    } @else {
                      <i class="fa-solid fa-eye existing-file-action"></i>
                    }
                  </button>
                }
              </div>
            </div>
          }

          <!-- ── Documentos requeridos ────────────────────────── -->
          @if (currentType() === 'Cesantias' && (isEditingFiles() || (!isEditMode() && attachedDocumentsFA.length > 0))) {
            <div class="files-section" [class.files-section--editing]="isEditingFiles()">
              <p class="form-section-title">Documentos requeridos</p>

              @for (doc of attachedDocumentsFA.controls; track doc) {
                <div class="cf-doc">
                  <div class="cf-doc__head">
                    <span class="existing-file-icon"><i class="fa-solid fa-file-lines" aria-hidden="true"></i></span>
                    <span class="cf-doc__name">{{ doc.get('name')?.value }}</span>
                  </div>

                  @if (doc.get('considerations')?.value?.length > 0) {
                    <ul class="cf-doc__tips">
                      @for (c of doc.get('considerations')?.value; track c) {
                        <li>{{ c }}</li>
                      }
                    </ul>
                  }

                  <div class="cf-doc__row">
                    <label class="rq-outline cf-pick">
                      <i class="fa-solid fa-paperclip" aria-hidden="true"></i>
                      Seleccionar archivo
                      <input #fileInput type="file" class="visually-hidden" accept=".pdf,.png,.jpg,.jpeg"
                        (change)="onFileSelected($event, $index)" />
                    </label>
                    <span class="cf-doc__file">
                      {{ doc.get('file')?.value?.name || 'Ningún archivo seleccionado' }}
                    </span>
                    <button type="button" class="file-remove-btn" (click)="removeFile($index)" aria-label="Eliminar archivo">
                      <i class="fa-solid fa-xmark" aria-hidden="true"></i>
                    </button>
                  </div>

                  @if (doc.get('file')?.invalid && doc.get('file')?.touched) {
                    <div class="field-error">Este archivo es obligatorio (PDF, PNG o JPG).</div>
                  }
                  @if (doc.get('file')?.errors?.['invalidSize'] && doc.get('file')?.touched) {
                    <div class="field-error">{{ doc.get('file')?.errors?.['invalidSize'] }}</div>
                  }
                </div>
              } @empty {
                <p class="hints-intro">Selecciona el motivo para ver los documentos.</p>
              }

              @if (isEditingFiles()) {
                <div class="files-section-actions">
                  <button type="button" class="rq-outline" (click)="cancelEditFiles()">
                    <i class="fa-solid fa-arrow-left" aria-hidden="true"></i>
                    Retroceder
                  </button>
                  <button type="button" class="rq-gold"
                    [disabled]="!attachedDocumentsFA.length || !attachedDocumentsFA.valid || isSubmitting()"
                    (click)="onSubmit()">
                    <i class="fa-solid fa-floppy-disk" aria-hidden="true"></i>
                    {{ isSubmitting() ? 'Guardando archivos...' : 'Guardar cambios' }}
                  </button>
                </div>
              }
            </div>
          }

          @if (currentType() === 'Cesantias') {
            <h2 class="rq-step"><span class="rq-step__n">3</span> Observaciones</h2>
            <textarea class="form-control" id="observations" rows="3" formControlName="observations"
              aria-label="Observaciones"
              placeholder="Agrega información adicional sobre tu solicitud..."></textarea>
          }

          <div class="form-actions justify-content-end gap-2 mt-4">
            <button type="button" class="rq-outline" (click)="goBack()">Cancelar</button>
            <button type="submit" class="rq-gold" [disabled]="isSubmitting() || isEditingFiles()">
              @if (isSubmitting()) {
                {{ isIncomeWithholding() ? 'Solicitando…' : 'Guardando...' }}
              } @else {
                {{ isIncomeWithholding() ? 'Solicitar y enviar a mi correo' : (isEditMode() ? 'Actualizar solicitud' : 'Generar solicitud') }}
              }
            </button>
          </div>

        </form>

        <!-- ── Panel de ayuda contextual ───────────────────── -->
        <aside class="hints-panel">
          @switch (currentType()) {

            @case ('Cesantias') {
              <div class="hints-header hints-header--yellow">
                <i class="fa-solid fa-building-columns" aria-hidden="true"></i>
                <span>Cesantías</span>
              </div>
              <div class="hints-body">
                <p class="hints-intro">Ten en cuenta estas condiciones:</p>
                <ul class="hints-list">
                  <li><i class="fa-solid fa-landmark hints-li-icon"></i>El <strong>fondo seleccionado</strong> determina los motivos disponibles.</li>
                  <li><i class="fa-solid fa-graduation-cap hints-li-icon"></i>El motivo <em>Estudio</em> solo aplica si tu fondo es el <strong>FNA</strong>.</li>
                  <li><i class="fa-solid fa-paperclip hints-li-icon"></i>Según el motivo, el sistema cargará los <strong>documentos requeridos</strong>.</li>
                  <li><i class="fa-solid fa-file-pdf hints-li-icon"></i>Documentos aceptados: <strong>PDF, PNG o JPG</strong>.</li>
                  <li><i class="fa-solid fa-circle-exclamation hints-li-icon"></i>Revisa las <strong>consideraciones</strong> de cada documento antes de adjuntarlo.</li>
                </ul>
              </div>
            }

            @case ('Certificado Laboral') {
              <div class="hints-header hints-header--dark">
                <i class="fa-solid fa-file-contract" aria-hidden="true"></i>
                <span>Certificado Laboral</span>
              </div>
              <div class="hints-body">
                <p class="hints-intro">¿Qué incluye cada tipo?</p>
                <ul class="hints-list">
                  <li><i class="fa-solid fa-file hints-li-icon"></i><strong>Sin Salario:</strong> certifica la relación laboral activa.</li>
                  <li><i class="fa-solid fa-coins hints-li-icon"></i><strong>Con Salario:</strong> incluye el monto del salario vigente.</li>
                  <li><i class="fa-solid fa-paperclip hints-li-icon"></i>No se requieren documentos adjuntos.</li>
                  <li><i class="fa-solid fa-envelope hints-li-icon"></i>Te llega en PDF a tu <strong>correo corporativo</strong>.</li>
                  <li><i class="fa-solid fa-key hints-li-icon"></i>La contraseña del PDF es tu <strong>número de documento</strong> (sin puntos ni espacios).</li>
                </ul>
              </div>
            }

            @case (incomeWithholdingType) {
              <div class="hints-header hints-header--dark">
                <i class="fa-solid fa-file-invoice-dollar" aria-hidden="true"></i>
                <span>Ingresos y Retenciones</span>
              </div>
              <div class="hints-body">
                <p class="hints-intro">Así funciona:</p>
                <ul class="hints-list">
                  <li><i class="fa-solid fa-calendar-check hints-li-icon"></i>Elige el <strong>año gravable</strong> que necesitas para tu declaración de renta.</li>
                  <li><i class="fa-solid fa-circle-check hints-li-icon"></i>Se <strong>aprueba de inmediato</strong>, sin esperar a tu jefe.</li>
                  <li><i class="fa-solid fa-envelope hints-li-icon"></i>Te llega en PDF a tu <strong>correo corporativo</strong>.</li>
                  <li><i class="fa-solid fa-lock hints-li-icon"></i>Por seguridad <strong>no se descarga</strong> desde el portal. Si lo pierdes, solicítalo de nuevo.</li>
                  <li><i class="fa-solid fa-key hints-li-icon"></i>La contraseña del PDF es tu <strong>número de documento</strong> (sin puntos ni espacios).</li>
                </ul>
              </div>
            }

            @default {
              <div class="hints-header hints-header--neutral">
                <i class="fa-solid fa-circle-info" aria-hidden="true"></i>
                <span>Joy te guía</span>
              </div>
              <div class="hints-body hints-body--joy">
                <app-joy-mascot pose="more" [size]="120" />
                <p class="hints-intro">Elige un certificado y te cuento qué debes tener en cuenta.</p>
              </div>
            }

          }
        </aside>

      </div><!-- /form-layout -->
    </div><!-- /rq -->
  </div><!-- /rq-page -->

</app-layout>
```

## 10. `certification-form.component.scss` (reemplazar completo)

Reutiliza los estilos de Nueva solicitud y agrega solo lo propio de certificados.

```scss
// Mismo diseño de "Nueva solicitud": si cambia allá, cambia aquí.
@use '../../../request/presentation/request-form/request-form-component';

.cf-note {
  display: flex;
  align-items: flex-start;
  gap: 0.65rem;
  padding: 0.85rem 1rem;
  border: 1px solid #ffe08a;
  border-radius: 14px;
  background: var(--pd-gold-soft);
  color: #3b2b00;
  font-size: 0.85rem;
  line-height: 1.45;

  i {
    margin-top: 0.15rem;
    color: var(--pd-gold-deep);
  }

  strong {
    word-break: break-word; // correos largos en el celular
  }
}

.cf-doc {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  margin-bottom: 0.75rem;
  padding: 0.9rem 1rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: #fff;

  &:last-of-type {
    margin-bottom: 0;
  }

  &__head {
    display: flex;
    align-items: center;
    gap: 0.65rem;
  }

  &__name {
    color: var(--pd-navy);
    font-size: 0.85rem;
    font-weight: 800;
  }

  &__tips {
    margin: 0;
    padding: 0.55rem 0.75rem 0.55rem 1.75rem;
    border-left: 3px solid var(--pd-gold);
    border-radius: 10px;
    background: #fffbeb;
    color: #78350f;
    font-size: 0.78rem;
    line-height: 1.5;
  }

  &__row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.65rem;
  }

  &__file {
    flex: 1 1 8rem;
    min-width: 0;
    overflow: hidden;
    color: var(--pd-muted);
    font-size: 0.78rem;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
}

.cf-pick {
  padding: 0.45rem 0.9rem;
  font-size: 0.8rem;

  &:focus-within {
    outline: 2px solid var(--pd-navy);
    outline-offset: 2px;
  }
}
```

## 11. Verificación

1. `ng build`.
2. `/certificates` muestra solo certificados y cesantías (si ves permisos, revisa la sección 0).
3. Cesantías tiene un solo "Ver historial"; el laboral y el de ingresos y retenciones, ninguno.
4. Aprobados: cesantías y laboral se descargan.
5. Eliminar una pendiente pide confirmación.
6. En un certificado nuevo, las tres tarjetas cambian los campos y el panel de ayuda.
7. Cesantías: al elegir el motivo aparecen los documentos y sin ellos no envía.
8. Cambia de Cesantías a Laboral después de elegir motivo: debe dejar enviar.
9. Edita una cesantía: guarda sin tocar archivos; luego "Editar archivos" y "Retroceder".
10. Revisa en ancho de celular.
