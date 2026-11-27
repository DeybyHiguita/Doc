# Guía Angular: rediseño del listado de solicitudes (con Joy)

Deja la página `/requests` con el mismo estilo de **Nueva solicitud**. No cambia el API. Nada de este código está compilado ni probado.

Rutas relativas a `src/app/features/request/presentation`.

> **Antes de pegar:** reemplaza `RequestDOCCB` y `request-doccb` por el nombre real de tu modelo y de su archivo en `domain/` (es el mismo import que hoy tiene `request-table-component.ts`).

## 0. Cómo queda

```text
┌ Mis solicitudes ─────────────────────────────  ╭──────────────────────╮  ┐
│ Ana, aquí puedes ver en qué va cada una.       │ Tienes 2 en revisión │ JOY
│ [ + Nueva solicitud ]                          ╰──────────────────────╯  │
└──────────────────────────────────────────────────────────────────────────┘
[ Todas 12 ]  [ En revisión 2 ]  [ Aprobadas 9 ]  [ Rechazadas o devueltas 1 ]
┌ Tipo ▾ ───────────── Desde ──────────── Hasta ──────────  Limpiar ───────┐
┌──────────────────────────────────────────────────────────────────────────┐
│ Tipo            Fechas       Observaciones   Responsable  Estado  Acciones│
│ (icono) Permiso 01/12/2026   Cita médica     Carlos R.    ● Pend.  👁 ✎ 🗑 │
└──────────────────────────────────────────────────────────────────────────┘
```

Además del estilo:

| Cambio | Detalle |
|---|---|
| Joy | Saluda en la cabecera con un mensaje según tus solicitudes; aparece también sin solicitudes y en error. En pantallas medianas queda solo la imagen; en celular, solo el mensaje. |
| Resumen | Cuatro tarjetas que filtran por estado. |
| Columnas | Fecha inicio y fin quedan en una sola columna, **Fechas**. |
| Celular | Cada fila se ve como tarjeta. |
| Estados de la pantalla | Cargando, error con "Reintentar", sin solicitudes y sin resultados. |
| Eliminar | Ahora **pide confirmación** y ya no muestra el aviso dos veces. |
| Filtros | El tipo sale de tus solicitudes y se corrige la comparación de fechas (hoy "Fecha Fin" puede dejar por fuera el mismo día). |

## 1. Archivo nuevo: `shared/request-type-visuals.ts`

El icono y el color de cada tipo pasan a un solo lugar, para el formulario y el listado.

```ts
/** Icono, color y frase de cada tipo de solicitud. */
export interface RequestTypeVisual {
  readonly icon: string;
  readonly tone: string;
  readonly blurb: string;
}

export const REQUEST_TYPE_CARDS: Record<string, RequestTypeVisual> = {
  'Cumpleaños': { icon: 'fa-cake-candles', tone: '#e11d48', blurb: 'Día libre en tu mes' },
  'Día de la Familia': { icon: 'fa-people-roof', tone: '#d99200', blurb: 'Un día para compartir' },
  'Permiso': { icon: 'fa-file-circle-check', tone: '#1d4ed8', blurb: 'Ausencia justificada' },
  'Licencia': { icon: 'fa-briefcase-medical', tone: '#6d4aff', blurb: 'Con documentación' },
  'Licencia por proceso electoral': { icon: 'fa-check-to-slot', tone: '#0f766e', blurb: 'Media jornada por votar' },
};

const DEFAULT_VISUAL: RequestTypeVisual = { icon: 'fa-file-lines', tone: '#6b7488', blurb: '' };

export function requestTypeVisual(type: string): RequestTypeVisual {
  return REQUEST_TYPE_CARDS[type] ?? DEFAULT_VISUAL;
}
```

## 2. `request-form/request-form-component.ts`

1. Borra la constante `REQUEST_TYPE_CARDS` (deja la interfaz `RequestTypeCard`).
2. Agrega el import:

```ts
import { requestTypeVisual } from '../shared/request-type-visuals';
```

3. Reemplaza `typeCards`:

```ts
readonly typeCards: readonly RequestTypeCard[] = this.requestTypes.map(t => ({
  value: t.value,
  ...requestTypeVisual(t.value),
}));
```

## 3. `request-table/request-table-component.ts` (reemplazar completo)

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

import { UserInfoService } from '@core/services/user-info-msal.service';
import { JoyMascotComponent } from '@features/puntos-dorados/presentation/user/ui/joy-mascot/joy-mascot.component';
import { RequestFacade } from '@features/request/application/request.fecade';
import { RequestDOCCB } from '@features/request/domain/request-doccb';
import { HistorialState } from '@features/request/domain/request-state';
import { PaginationComponent } from '@shared/components/pagination/pagination.component';
import { UserGraph } from '@shared/entities/graph-entities/user-graph-entity';
import { confirmDanger } from '@shared/utils/feedback';
import { TableUtils } from '@shared/utils/table.utils';
import { requestTypeVisual } from '../shared/request-type-visuals';

type LoadState = 'loading' | 'ready' | 'error';
type GroupKey = 'all' | 'review' | 'approved' | 'attention';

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

/** Tipos que no se editan aunque estén pendientes. */
const NOT_EDITABLE_TYPES: readonly string[] = ['Licencia por proceso electoral'];

const PAGE_SIZE = 10;

/** yyyy-MM-dd en hora local: el mismo formato que entrega un input date. */
function dayKey(date: Date): string {
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  return `${date.getFullYear()}-${month}-${day}`;
}

@Component({
  selector: 'app-request-table-component',
  standalone: true,
  imports: [DatePipe, FormsModule, PaginationComponent, JoyMascotComponent],
  templateUrl: './request-table-component.html',
  styleUrl: './request-table-component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class RequestTableComponent {
  private readonly facade = inject(RequestFacade);
  private readonly userInfoService = inject(UserInfoService);

  readonly userGraphInfo = input<UserGraph | null>(null);
  readonly userName = input<string>('');

  @Output() openHistoryEvent = new EventEmitter<RequestDOCCB>();
  @Output() openNewRequestEvent = new EventEmitter<void>();
  @Output() openEditRequestEvent = new EventEmitter<RequestDOCCB>();

  readonly state = signal<LoadState>('loading');
  readonly items = signal<RequestDOCCB[]>([]);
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
    if (this.state() === 'loading') return 'Estoy buscando tus solicitudes…';
    if (this.state() === 'error') return 'No pude traer tus solicitudes. Intentemos de nuevo.';
    if (!this.items().length) return '¡Hola! Cuando necesites algo, empieza aquí.';

    const review = STATUS_GROUPS.find(g => g.key === 'review')!.states;
    const count = this.items().filter(r => review.includes(r.estado)).length;

    if (!count) return '¡Todo al día! No tienes solicitudes en revisión.';
    return count === 1 ? 'Tienes 1 solicitud en revisión.' : `Tienes ${count} solicitudes en revisión.`;
  });

  readonly types = computed(() =>
    [...new Set(this.items().map(r => r.tipo))].sort((a, b) => a.localeCompare(b, 'es')));

  /** Aplica tipo y fechas; el estado se filtra después para que las tarjetas cuenten bien. */
  private readonly matching = computed(() => {
    const type = this.typeFilter();
    const from = this.fromFilter();
    const to = this.toFilter();

    return this.items().filter(r =>
      (!type || r.tipo === type) &&
      (!from || dayKey(r.fechaInicio) >= from) &&
      (!to || dayKey(r.fechaFin) <= to));
  });

  readonly groups = computed(() => {
    const list = this.matching();
    return STATUS_GROUPS.map(g => ({ ...g, count: list.filter(r => g.states.includes(r.estado)).length }));
  });

  private readonly filtered = computed(() => {
    const states = STATUS_GROUPS.find(g => g.key === this.groupFilter())!.states;
    return this.matching().filter(r => states.includes(r.estado));
  });

  readonly total = computed(() => this.filtered().length);
  readonly totalPages = computed(() => Math.max(1, Math.ceil(this.total() / PAGE_SIZE)));
  readonly currentPage = computed(() => Math.min(this.page(), this.totalPages()));

  readonly rangeStart = computed(() => (this.currentPage() - 1) * PAGE_SIZE + 1);
  readonly rangeEnd = computed(() => Math.min(this.currentPage() * PAGE_SIZE, this.total()));

  readonly rows = computed(() =>
    this.filtered()
      .slice(this.rangeStart() - 1, this.rangeEnd())
      .map(request => ({
        request,
        visual: requestTypeVisual(request.tipo),
        status: STATUS_STYLES[request.estado],
        isPending: request.estado === HistorialState.Pendiente,
        canEdit: request.estado === HistorialState.Pendiente && !NOT_EDITABLE_TYPES.includes(request.tipo),
        hasRange: dayKey(request.fechaInicio) !== dayKey(request.fechaFin),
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
        this.state.set('error');
        return;
      }

      this.items.set(await Promise.all(response.response.map(r => this.toRequest(r))));
      this.state.set('ready');
    } catch (err) {
      console.error('Error al obtener solicitudes:', err);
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

  async remove(request: RequestDOCCB): Promise<void> {
    const confirmed = await confirmDanger(
      'Eliminar solicitud',
      `¿Quieres eliminar tu solicitud de ${request.tipo}? Esta acción no se puede deshacer.`,
      'Eliminar');
    if (!confirmed) return;

    this.deletingId.set(request.id);
    try {
      // La fachada ya muestra el aviso de éxito o de error.
      const response = await firstValueFrom(await this.facade.removeRequest(request.id));
      if (!response.hasError) await this.load();
    } catch (err) {
      console.error('Error al eliminar solicitud:', err);
    } finally {
      this.deletingId.set(null);
    }
  }

  private async toRequest(request: any): Promise<RequestDOCCB> {
    const emptyDate = '0001-01-01T00:00:00';
    const responsible = await this.userInfoService.getUserByEmail(request.responsible);
    const hasEnd = request.finalTime && request.finalTime !== emptyDate;

    return {
      id: request.requestId,
      category: 'Solicitud',
      tipo: request.type,
      fechaInicio: new Date(request.initialTime),
      fechaFin: new Date(hasEnd ? request.finalTime : request.initialTime),
      observaciones: request.observation || '',
      motivo: request.reason || '',
      responsable: responsible?.displayName || request.responsible,
      estado: TableUtils.mapStatus(request.status),
      attachedDocuments: request.attachedDocuments ?? [],
    };
  }
}
```

## 4. `request-table/request-table-component.html` (reemplazar completo)

```html
<div class="rl-page">
  <div class="rl">

    <header class="rl-hero">
      <div class="rl-hero__text">
        <h1>Mis solicitudes</h1>
        <p>{{ firstName() ? firstName() + ', a' : 'A' }}quí puedes ver en qué va cada una.</p>
        <button type="button" class="rl-gold" (click)="openNewRequestEvent.emit()">
          <i class="fa-solid fa-plus" aria-hidden="true"></i>
          Nueva solicitud
        </button>
      </div>

      <div class="rl-hero__joy">
        <p class="rl-bubble" role="status">{{ joyMessage() }}</p>
        <app-joy-mascot pose="wave" [size]="150" />
      </div>
    </header>

    @if (state() === 'loading') {

      <div class="rl-card" aria-busy="true" aria-label="Cargando solicitudes">
        @for (i of [1, 2, 3, 4]; track i) {
          <div class="rl-skeleton"></div>
        }
      </div>

    } @else if (state() === 'error') {

      <div class="rl-card rl-empty">
        <app-joy-mascot pose="default" [size]="110" />
        <h2>Algo salió mal</h2>
        <p>No pudimos consultar tus solicitudes.</p>
        <button type="button" class="rl-outline" (click)="load()">
          <i class="fa-solid fa-rotate-right" aria-hidden="true"></i>
          Reintentar
        </button>
      </div>

    } @else if (!items().length) {

      <div class="rl-card rl-empty">
        <app-joy-mascot pose="more" [size]="130" />
        <h2>Aún no tienes solicitudes</h2>
        <p>Pide un permiso, una licencia o tu día de la familia en pocos pasos.</p>
        <button type="button" class="rl-gold" (click)="openNewRequestEvent.emit()">
          Crear mi primera solicitud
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
          <label for="rl-type" class="form-label">Tipo de solicitud</label>
          <select id="rl-type" class="form-select" [ngModel]="typeFilter()" (ngModelChange)="setType($event)">
            <option value="">Todos</option>
            @for (type of types(); track type) {
              <option [value]="type">{{ type }}</option>
            }
          </select>
        </div>

        <div class="rl-filter">
          <label for="rl-from" class="form-label">Desde</label>
          <input id="rl-from" type="date" class="form-control" [attr.max]="toFilter() || null"
            [ngModel]="fromFilter()" (ngModelChange)="setFrom($event)" />
        </div>

        <div class="rl-filter">
          <label for="rl-to" class="form-label">Hasta</label>
          <input id="rl-to" type="date" class="form-control" [attr.min]="fromFilter() || null"
            [ngModel]="toFilter()" (ngModelChange)="setTo($event)" />
        </div>

        <button type="button" class="rl-outline" [disabled]="!hasFilters()" (click)="clearFilters()">
          <i class="fa-solid fa-eraser" aria-hidden="true"></i>
          Limpiar
        </button>
      </div>

      <section class="rl-card rl-list" aria-label="Listado de solicitudes">
        @if (!total()) {

          <div class="rl-empty">
            <app-joy-mascot pose="default" [size]="100" />
            <h2>Sin resultados</h2>
            <p>Ninguna solicitud coincide con los filtros.</p>
            <button type="button" class="rl-outline" (click)="clearFilters()">Limpiar filtros</button>
          </div>

        } @else {

          <div class="rl-scroll">
            <table class="rl-table">
              <thead>
                <tr>
                  <th scope="col">Tipo</th>
                  <th scope="col">Fechas</th>
                  <th scope="col">Observaciones</th>
                  <th scope="col">Responsable</th>
                  <th scope="col">Estado</th>
                  <th scope="col" class="rl-table__actions">Acciones</th>
                </tr>
              </thead>
              <tbody>
                @for (row of rows(); track row.request.id) {
                  <tr>
                    <td data-label="Tipo">
                      <span class="rl-type" [style.--tone]="row.visual.tone">
                        <span class="rl-type__icon"><i class="fa-solid {{ row.visual.icon }}" aria-hidden="true"></i></span>
                        {{ row.request.tipo }}
                      </span>
                    </td>
                    <td data-label="Fechas" class="rl-table__dates">
                      <span>{{ row.request.fechaInicio | date:'dd/MM/yyyy' }}</span>
                      @if (row.hasRange) {
                        <small>hasta {{ row.request.fechaFin | date:'dd/MM/yyyy' }}</small>
                      }
                    </td>
                    <td data-label="Observaciones">
                      <span class="rl-table__notes" [title]="row.request.observaciones">
                        {{ row.request.observaciones || '—' }}
                      </span>
                    </td>
                    <td data-label="Responsable">{{ row.request.responsable }}</td>
                    <td data-label="Estado">
                      <span class="rl-status {{ row.status.css }}">
                        <i class="fa-solid {{ row.status.icon }}" aria-hidden="true"></i>
                        {{ row.request.estado }}
                      </span>
                    </td>
                    <td data-label="Acciones" class="rl-table__actions">
                      <div class="rl-actions">
                        <button type="button" class="rl-icon" title="Ver historial" aria-label="Ver historial"
                          (click)="openHistoryEvent.emit(row.request)">
                          <i class="fa-solid fa-eye" aria-hidden="true"></i>
                        </button>
                        @if (row.canEdit) {
                          <button type="button" class="rl-icon" title="Editar" aria-label="Editar"
                            (click)="openEditRequestEvent.emit(row.request)">
                            <i class="fa-solid fa-pen-to-square" aria-hidden="true"></i>
                          </button>
                        }
                        @if (row.isPending) {
                          <button type="button" class="rl-icon rl-icon--danger" title="Eliminar" aria-label="Eliminar"
                            [disabled]="deletingId() === row.request.id" (click)="remove(row.request)">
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

## 5. `request-table/request-table-component.scss` (reemplazar completo)

Usa los mismos tokens de Nueva solicitud. Ya no importa `_shared-tables-styles`.

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;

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

  // Punta del globo, hacia Joy.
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

    span,
    small {
      display: block;
    }

    small {
      color: var(--pd-muted);
    }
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

  // En celular no hay imagen, pero sí el mensaje.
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

## 6. `request-page/request-page-component.html`

Pasa el nombre a la tabla y acorta el subtítulo:

```html
<app-header
  [title]="'Módulo de Solicitudes'"
  [userName]="userName()"
  [userEmail]="userEmail()"
  [userRole]="userRole()"
  [notificationCount]="notificationCount()"
  [subText]="'Registra y consulta tus solicitudes.'">
</app-header>
```

```html
<app-request-table-component
  [userGraphInfo]="userInfo()"
  [userName]="userName()"
  (openHistoryEvent)="openHistoryModal($event)"
  (openNewRequestEvent)="openNewRequestModal()"
  (openEditRequestEvent)="openEditRequestModal($event)">
</app-request-table-component>
```

## 7. Si aplicas la guía de licencia electoral

- Su sección 4 pide agregar la tarjeta en `REQUEST_TYPE_CARDS`: **ya está** en `shared/request-type-visuals.ts`.
- Su sección 6 (ocultar "Editar") **ya no se aplica**: lo cubre `NOT_EDITABLE_TYPES`.
- Si ya la aplicaste, al reemplazar los archivos no se pierde ninguno de esos dos cambios.

## 8. Verificación

1. `ng build`.
2. `/requests`: cabecera con Joy y su mensaje; las tarjetas suman lo mismo que la tabla.
3. Filtra "Desde" y "Hasta" con el mismo día de una solicitud: debe aparecer.
4. Elimina una pendiente: pide confirmación y muestra un solo aviso.
5. Solo las pendientes tienen "Editar" y "Eliminar"; "Ver historial" abre el modal.
6. Prueba un usuario sin solicitudes y el ancho de celular.
7. `/requests/new`: las tarjetas de tipo siguen con sus iconos y colores.
