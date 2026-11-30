# Guía Angular: Aprobaciones con el estilo de Puntos Dorados User

Rediseño de `features/approver`: banner con Joy y contadores, pastillas de estado, la tabla con el estilo nuevo y ventanas emergentes como la de canje. Solo cambia el proyecto Angular; el API queda igual.

> **Versión con tabla y menú ⋯.** Si ya había copiado una versión anterior, solo reemplace los tres archivos del **paso 2**.

## Qué cambia

Siguen funcionando igual: aprobar, rechazar, devolver (solo Cesantías), delegar, ver adjuntos, descargar reporte, Dashboard C&B y actualizar notificaciones.

| Antes | Ahora |
|---|---|
| Lista desplegable de estado y luego Buscar | Pastillas: al tocar una, consulta de inmediato (el API solo devuelve el estado pedido) |
| Tabla con estilo propio | La misma tabla (mismas columnas, 10 por página) con el estilo nuevo |
| Varios botones de ícono en cada fila | Un botón **⋯** que despliega las opciones |
| Sin aviso de carga ni de error | Cargando, error con **Reintentar** y vacío con Joy |
| — | Botón **Limpiar** y tecla Enter en el buscador |

## Antes de empezar

- Debe existir el módulo de usuario de Puntos Dorados: `features/puntos-dorados/presentation/user/ui/_pd-user.scss` y `ui/joy-mascot/`.
- El menú usa `@angular/cdk`, que el proyecto ya tiene instalado.
- Haga un commit para poder volver atrás.
- **¿Ya aplicó la guía de licencia por proceso electoral?** No se salte el paso 4b: si no, el detalle pierde la jornada y la validación del certificado.

Todas las rutas parten de `src/app/features/approver/presentation/`.

## Archivos

| Archivo | Acción |
|---|---|
| `ui/_approver-ui.scss` | Nuevo |
| `ui/approver-visuals.ts` | Nuevo |
| `approver-table/` (`.ts`, `.html`, `.scss`) | Reemplazar |
| `approver-change/` (`.ts`, `.html`, `.scss`) | Reemplazar |
| `approver-history/` (`.ts`, `.html`, `.scss`) | Reemplazar |
| `action-modal/` (`.html`, `.scss`) | Reemplazar |

No se tocan: `approver-page`, `action-modal.component.ts`, `application`, `domain` ni `infraestructure`.

## Paso 1. Piezas compartidas (carpeta nueva `ui`)

### 1.1 `ui/_approver-ui.scss` (nuevo)

```scss
// Piezas visuales compartidas de Aprobaciones (misma línea que Puntos Dorados User).
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;

@mixin host {
  @include pd.pd-tokens;
  font-family: 'Montserrat', 'Segoe UI', sans-serif;
  color: var(--pd-ink);
}

@mixin focus-ring {
  &:focus-visible {
    outline: 2px solid var(--pd-navy);
    outline-offset: 2px;
  }
}

/// Botones: .ap-btn y .ap-btn--gold
@mixin buttons {
  .ap-btn {
    @include pd.pd-btn-outline;
    padding: 0.55rem 1rem;
    font-size: 0.82rem;
    white-space: nowrap;

    &--gold {
      @include pd.pd-btn-gold;
      padding: 0.55rem 1.1rem;
      font-size: 0.85rem;
    }
  }
}

/// Estado de la solicitud: .ap-status + .is-pending | .is-ok | .is-bad | .is-info | .is-back
@mixin status {
  .ap-status {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    width: fit-content;
    padding: 0.28rem 0.7rem;
    border-radius: 999px;
    background: #eef2fa;
    color: var(--pd-navy-2);
    font-size: 0.72rem;
    font-weight: 800;
    white-space: nowrap;

    &::before {
      content: '';
      width: 0.45rem;
      height: 0.45rem;
      border-radius: 50%;
      background: currentColor;
    }

    &.is-pending {
      background: var(--pd-gold-soft);
      color: #7a5600;
    }

    &.is-ok {
      background: #e8f8ee;
      color: #15803d;
    }

    &.is-bad {
      background: #fef2f2;
      color: #b91c1c;
    }

    &.is-info {
      background: #e9f1ff;
      color: #1d4ed8;
    }

    &.is-back {
      background: #f1edff;
      color: #5b21b6;
    }
  }
}

/// Cuadro con las iniciales de una persona.
@mixin avatar($size) {
  display: grid;
  flex: 0 0 $size;
  place-items: center;
  width: $size;
  height: $size;
  border-radius: 14px;
  background: var(--pd-gold-soft);
  color: #7a5600;
  font-weight: 800;
}

@mixin input {
  width: 100%;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: #fff;
  color: var(--pd-ink);
  font-family: inherit;
  font-size: 0.86rem;

  &:focus {
    border-color: var(--pd-gold);
    box-shadow: 0 0 0 3px rgb(255 198 26 / 0.28);
    outline: none;
  }
}

/// Buscador con lupa: .ap-search
@mixin search {
  .ap-search {
    position: relative;

    i {
      position: absolute;
      top: 50%;
      left: 1rem;
      color: var(--pd-muted);
      transform: translateY(-50%);
      pointer-events: none;
    }

    input {
      @include input;
      padding: 0.65rem 1rem 0.65rem 2.7rem;
    }
  }
}

/// Ventana emergente: .ap-backdrop y .ap-dialog
@mixin dialog($width: 32rem) {
  .ap-backdrop {
    position: fixed;
    inset: 0;
    z-index: 1990;
    background: rgb(15 30 68 / 0.5);
    backdrop-filter: blur(4px);
  }

  .ap-dialog {
    position: fixed;
    top: 50%;
    left: 50%;
    z-index: 2000;
    display: flex;
    flex-direction: column;
    width: min(#{$width}, calc(100vw - 2rem));
    max-height: calc(100vh - 2rem);
    max-height: calc(100dvh - 2rem);
    overflow: hidden;
    border-radius: var(--pd-radius);
    background: var(--pd-surface);
    box-shadow: 0 30px 60px -12px rgb(15 30 68 / 0.4);
    transform: translate(-50%, -50%);
    animation: ap-dialog-in 0.25s var(--pd-ease) both;

    &__head {
      display: flex;
      align-items: center;
      gap: 1rem;
      padding: 1.2rem 1.4rem 1rem;
      border-bottom: 1px solid var(--pd-line);
      background: linear-gradient(135deg, #fffbeb 0%, #ffffff 100%);
    }

    &__icon {
      display: grid;
      flex: 0 0 3.2rem;
      place-items: center;
      width: 3.2rem;
      height: 3.2rem;
      border-radius: 14px;
      background: var(--pd-gold);
      color: #1b1500;
      font-size: 1.3rem;
      box-shadow: 0 8px 18px rgb(255 198 26 / 0.45);
    }

    &__heading {
      display: flex;
      flex: 1 1 auto;
      flex-direction: column;
      gap: 0.2rem;
      min-width: 0;
    }

    &__eyebrow {
      color: var(--pd-muted);
      font-size: 0.68rem;
      font-weight: 800;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    &__title {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 800;
      line-height: 1.25;
    }

    &__close {
      @include focus-ring;
      display: grid;
      flex: 0 0 2.2rem;
      align-self: flex-start;
      place-items: center;
      width: 2.2rem;
      height: 2.2rem;
      border: 1px solid var(--pd-line);
      border-radius: 50%;
      background: #fff;
      color: var(--pd-muted);
      cursor: pointer;

      &:hover {
        border-color: var(--pd-navy);
        color: var(--pd-navy);
      }
    }

    &__body {
      display: flex;
      flex: 1 1 auto;
      flex-direction: column;
      gap: 1rem;
      min-height: 0;
      padding: 1.1rem 1.4rem;
      overflow-y: auto;

      > * {
        flex-shrink: 0;
      }
    }

    &__foot {
      display: flex;
      justify-content: flex-end;
      gap: 0.6rem;
      padding: 0.9rem 1.4rem 1.1rem;
      border-top: 1px solid var(--pd-line);

      // En celular los botones se reparten el ancho.
      @media (max-width: 575.98px) {
        > * {
          flex: 1 1 0;
        }
      }
    }
  }

  @keyframes ap-dialog-in {
    from {
      opacity: 0;
      transform: translate(-50%, -46%);
    }
  }

  @include pd.pd-reduced-motion {
    .ap-dialog {
      animation: none;
    }
  }
}
```

### 1.2 `ui/approver-visuals.ts` (nuevo)

Aquí se cambia el ícono y el color de cada tipo de solicitud.

```ts
import { HistorialState } from '@features/request/domain/request-state';

export interface RequestVisual {
  readonly icon: string;
  readonly tone: string;
}

/** Ícono y color por tipo de solicitud. Un tipo nuevo usa el visual por defecto. */
const REQUEST_VISUALS: Record<string, RequestVisual> = {
  'Cumpleaños': { icon: 'fa-cake-candles', tone: '#e11d48' },
  'Día de la Familia': { icon: 'fa-people-roof', tone: '#d99200' },
  'Permiso': { icon: 'fa-file-circle-check', tone: '#1d4ed8' },
  'Licencia': { icon: 'fa-briefcase-medical', tone: '#6d4aff' },
  'Licencia por proceso electoral': { icon: 'fa-check-to-slot', tone: '#0f766e' },
  'Cesantias': { icon: 'fa-piggy-bank', tone: '#0f766e' },
  'Certificado Laboral': { icon: 'fa-file-signature', tone: '#1b3270' },
  'Certificado de Ingresos y Retenciones': { icon: 'fa-file-invoice-dollar', tone: '#15803d' },
};

const DEFAULT_VISUAL: RequestVisual = { icon: 'fa-file-lines', tone: '#1b3270' };

const STATUS_CLASSES: Record<HistorialState, string> = {
  [HistorialState.Creada]: 'is-info',
  [HistorialState.Pendiente]: 'is-pending',
  [HistorialState.Aprobada]: 'is-ok',
  [HistorialState.Rechazada]: 'is-bad',
  [HistorialState.Devuelta]: 'is-back',
};

export function requestVisual(type?: string): RequestVisual {
  return REQUEST_VISUALS[type ?? ''] ?? DEFAULT_VISUAL;
}

export function statusClass(status?: HistorialState): string {
  return status ? STATUS_CLASSES[status] : '';
}

export function initials(name?: string): string {
  const words = (name ?? '').trim().split(/\s+/).filter(Boolean);
  return words.slice(0, 2).map((word) => word.charAt(0).toUpperCase()).join('') || '?';
}
```

## Paso 2. Pantalla principal

Reemplace todo el contenido de cada archivo.

### 2.1 `approver-table/approver-table.component.ts`

```ts
import { CdkMenu, CdkMenuItem, CdkMenuTrigger } from '@angular/cdk/menu';
import { ConnectedPosition } from '@angular/cdk/overlay';
import { DatePipe } from '@angular/common';
import { Component, EventEmitter, inject, Input, OnChanges, Output, signal, SimpleChanges, ViewChild } from '@angular/core';
import { ApproverFacade } from '@features/approver/application/approver.fecade';
import { ApproverRequest } from '@features/approver/domain/approver-request';
import { ChangeStatusDto } from '@features/approver/domain/change-status-dto';
import { JoyMascotComponent } from '@features/puntos-dorados/presentation/user/ui/joy-mascot/joy-mascot.component';
import { HistorialState } from '@features/request/domain/request-state';
import { ConstanValues } from '@shared/common/constant-values';
import { NotificationService } from '@shared/services/notification.service';
import { TableUtils } from '@shared/utils/table.utils';
import { ActionModalComponent } from "../action-modal/action-modal.component";
import { PaginationComponent } from "@shared/components/pagination/pagination.component";
import { ResponseDto } from '@shared/entities/general/request-dto';
import { RequestsReportDto } from '../../domain/request-report-dto';
import { UserGraph } from '@shared/entities/graph-entities/user-graph-entity';
import { UserInfoService } from '@core/services/user-info-msal.service';
import { initials, requestVisual, statusClass } from '../ui/approver-visuals';

interface StatusFilter {
  readonly value: HistorialState;
  readonly label: string;
  readonly singular: string;
  readonly plural: string;
  readonly icon: string;
}

@Component({
  selector: 'app-approver-table-component',
  imports: [DatePipe, CdkMenu, CdkMenuItem, CdkMenuTrigger, ActionModalComponent, PaginationComponent, JoyMascotComponent],
  templateUrl: './approver-table.component.html',
  styleUrls: ['./approver-table.component.scss'],
})
export class ApproverTableComponent implements OnChanges {

  private readonly fecade = inject(ApproverFacade);
  private readonly notificationService = inject(NotificationService);
  private readonly msalService = inject(UserInfoService);

  readonly estados: readonly StatusFilter[] = [
    { value: HistorialState.Pendiente, label: 'Pendientes', singular: 'pendiente', plural: 'pendientes', icon: 'fa-hourglass-half' },
    { value: HistorialState.Aprobada, label: 'Aprobadas', singular: 'aprobada', plural: 'aprobadas', icon: 'fa-circle-check' },
    { value: HistorialState.Rechazada, label: 'Rechazadas', singular: 'rechazada', plural: 'rechazadas', icon: 'fa-circle-xmark' },
    { value: HistorialState.Devuelta, label: 'Devueltas', singular: 'devuelta', plural: 'devueltas', icon: 'fa-rotate-left' },
    { value: HistorialState.Creada, label: 'Creadas', singular: 'creada', plural: 'creadas', icon: 'fa-file-circle-plus' },
  ];

  /** El menú ⋯ abre hacia abajo, alineado a la derecha; si no cabe, hacia arriba. */
  readonly menuPosition: ConnectedPosition[] = [
    { originX: 'end', originY: 'bottom', overlayX: 'end', overlayY: 'top', offsetY: 4 },
    { originX: 'end', originY: 'top', overlayX: 'end', overlayY: 'bottom', offsetY: -4 },
  ];

  readonly visual = requestVisual;
  readonly statusClass = statusClass;
  readonly initials = initials;
  readonly historialState = HistorialState;
  readonly cesantiasRequestName: string = ConstanValues.CesantiasRequestName;

  userEmail = signal<string>('');
  filtroUsuario = signal<string>('');
  filtroEstado = signal<HistorialState>(HistorialState.Pendiente);
  filtroFechaInicio = signal<Date | undefined>(undefined);
  filtroFechaFin = signal<Date | undefined>(undefined);
  cargando = signal<boolean>(true);
  errorCarga = signal<boolean>(false);

  solicitudes = signal<ApproverRequest[]>([]);
  solicitudesFiltradas: ApproverRequest[] = [];
  solicitudesPaginadas = signal<ApproverRequest[]>([]);

  currentPage = 1;
  pageSize = 10;
  totalPages = 1;

  private ultimaConsulta = 0;

  @Input() userGraphInfo!: UserGraph | null;
  @Input() canViewRequestsDashboard = false;

  @Output() openHistoryEvent = new EventEmitter<ApproverRequest>();
  @Output() openDelegarAprobacionEvent = new EventEmitter();
  @Output() openRequestsDashboardEvent = new EventEmitter();
  @Output() onRefreshNotifications = new EventEmitter();

  @ViewChild('actionModal') actionModal!: ActionModalComponent;
  modalTitle: string = '';
  selectedRequest?: ApproverRequest;
  currentAction: 'reject' | 'return' | null = null;

  get estadoActual(): StatusFilter {
    return this.estados.find((estado) => estado.value === this.filtroEstado()) ?? this.estados[0];
  }

  get totalResultados(): number {
    return this.solicitudesFiltradas.length;
  }

  get totalPersonas(): number {
    return new Set(this.solicitudesFiltradas.map((item) => item.userName)).size;
  }

  get hayFiltros(): boolean {
    return !!(this.filtroUsuario() || this.filtroFechaInicio() || this.filtroFechaFin());
  }

  get mensajeJoy(): string {
    if (this.cargando()) return 'Estoy buscando las solicitudes…';
    if (this.errorCarga()) return 'No pude cargar las solicitudes.';

    const nombre = this.userGraphInfo?.displayName?.trim().split(/\s+/)[0];
    const total = this.totalResultados;
    const { singular, plural } = this.estadoActual;

    if (this.filtroEstado() === HistorialState.Pendiente) {
      if (total === 0) {
        if (this.hayFiltros) return 'No hay pendientes con estos filtros.';
        return nombre ? `¡${nombre}, estás al día!` : '¡Estás al día!';
      }
      const cuantas = total === 1 ? 'una solicitud' : `${total} solicitudes`;
      return `${nombre ? `${nombre}, t` : 'T'}ienes ${cuantas} por responder.`;
    }

    if (total === 0) return `No hay solicitudes ${plural}.`;
    return total === 1 ? `Encontré una solicitud ${singular}.` : `Encontré ${total} solicitudes ${plural}.`;
  }

  ngOnChanges(changes: SimpleChanges): void {
    if(changes['userGraphInfo'] && this.userGraphInfo?.mail) {
      this.userEmail.set(this.userGraphInfo.mail);
      this.filtroEstado.set(HistorialState.Pendiente);
      this.listarSolicitudes();
    }
  }

  private buildFiltersPayload(): RequestsReportDto {
    const payload: RequestsReportDto = {
      managerEmail: this.userEmail(),
      userName: this.filtroUsuario() || '',
      status: this.filtroEstado() || undefined
    };

    if (this.filtroFechaInicio()) {
      payload.startDate = this.filtroFechaInicio();
    }

    if (this.filtroFechaFin()) {
      payload.endDate = this.filtroFechaFin();
    }

    return payload;
  }

  private async mapSolicitudes(response: ResponseDto<ApproverRequest[]>): Promise<ApproverRequest[]> {
    return Promise.all(
      response.response.map(async (req) => {
        try {
          const user = await this.msalService.getUserByEmail(req.responsible);
          return {
            ...req,
            responsible: this.resolveResponsibleName(req, user?.displayName || req.responsible),
            statusLabel: TableUtils.mapStatus(req.status),
          };
        } catch (error) {
          console.error(`Error al obtener el responsable para ${req.responsible}:`, error);
          return {
            ...req,
            responsible: this.resolveResponsibleName(req, req.responsible),
            statusLabel: TableUtils.mapStatus(req.status),
          };
        }
      })
    );
  }

  private loadSolicitudes(solicitudes: ApproverRequest[]): void {
    this.solicitudes.set(solicitudes);
    this.totalPages = solicitudes.length > 0
      ? Math.ceil(solicitudes.length / this.pageSize)
      : 1;
    this.currentPage = 1;
    this.aplicarFiltros();
    this.cambiarPagina(this.currentPage);
  }

  aplicarFiltros(): void {
    const usuario = this.filtroUsuario().toLowerCase();
    const fechaInicio = this.filtroFechaInicio();
    const fechaFin = this.filtroFechaFin();
    const estado = this.filtroEstado();
    const filtradas = this.solicitudes().filter(item => {
      const creationDate = new Date(item.creationAt);
      const matchesUsuario = !usuario || item.userName.toLowerCase().includes(usuario);
      const matchesFechaInicio = !fechaInicio || creationDate >= this.startOfDay(fechaInicio);
      const matchesFechaFin = !fechaFin || creationDate <= this.endOfDay(fechaFin);
      const matchesEstado = !estado || item.statusLabel === estado;
      return matchesUsuario && matchesFechaInicio && matchesFechaFin && matchesEstado;
    });

    this.solicitudesFiltradas = filtradas;
    this.totalPages = this.solicitudesFiltradas.length > 0 ? Math.ceil(this.solicitudesFiltradas.length / this.pageSize) : 1;
  }

  async listarSolicitudes(): Promise<void> {
    await this.consultarSolicitudesConFiltros();
  }

  async consultarSolicitudesConFiltros(): Promise<void> {
    // Si llegan varias consultas seguidas (cambio rápido de estado), solo vale la última.
    const consulta = ++this.ultimaConsulta;
    this.cargando.set(true);
    this.errorCarga.set(false);

    try {
      const payload = this.buildFiltersPayload();
      const observable = await this.fecade.getRequestForApprovalFiltered(payload);
      observable.subscribe({
        next: async (response: ResponseDto<ApproverRequest[]>) => {
          if (response.hasError) {
            this.mostrarErrorDeCarga(consulta, response.errors);
            return;
          }
          const solicitudesConEstado = await this.mapSolicitudes(response);
          if (consulta !== this.ultimaConsulta) return;
          this.loadSolicitudes(solicitudesConEstado);
          this.cargando.set(false);
        },
        error: (err) => this.mostrarErrorDeCarga(consulta, err),
      });
    } catch (err) {
      this.mostrarErrorDeCarga(consulta, err);
    }
  }

  private mostrarErrorDeCarga(consulta: number, detalle: unknown): void {
    if (consulta !== this.ultimaConsulta) return;
    console.error('Error al consultar solicitudes con filtros:', detalle);
    this.loadSolicitudes([]);
    this.cargando.set(false);
    this.errorCarga.set(true);
    this.notificationService.error('Error al consultar solicitudes con filtros', 'toast');
  }

  /** El API solo devuelve el estado pedido, por eso cada cambio vuelve a consultar. */
  seleccionarEstado(estado: HistorialState): void {
    if (this.filtroEstado() === estado) return;
    this.filtroEstado.set(estado);
    this.consultarSolicitudesConFiltros();
  }

  limpiarFiltros(): void {
    this.filtroUsuario.set('');
    this.filtroFechaInicio.set(undefined);
    this.filtroFechaFin.set(undefined);
    this.consultarSolicitudesConFiltros();
  }

  /** El menú no sigue a la fila cuando se desplaza la página, por eso se cierra. */
  cerrarMenuAlDesplazar(trigger: CdkMenuTrigger): void {
    document.addEventListener('scroll', () => trigger.close(), { capture: true, once: true });
  }

  puedeDevolver(item: ApproverRequest): boolean {
    return item.type === this.cesantiasRequestName &&
      (item.statusLabel === HistorialState.Pendiente || item.statusLabel === HistorialState.Devuelta);
  }

  private resolveResponsibleName(request: ApproverRequest, responsibleName: string): string {
    const normalizedResponsible = (responsibleName || '').trim().toLowerCase();
    const isUnidentifiedApprover = normalizedResponsible === 'aprobador no identificado';
    const isCertificateCesantias = request.category === 'Certificado' && request.type === this.cesantiasRequestName;

    if (isCertificateCesantias && isUnidentifiedApprover) {
      return 'Compensación y Beneficio';
    }

    return responsibleName;
  }

  openHistoryModal(solicitud: ApproverRequest) {
    this.openHistoryEvent.emit(solicitud);
  }

  openDelegarAprobacionModal(){
    this.openDelegarAprobacionEvent.emit();
  }

  openRequestsDashboard(): void {
    this.openRequestsDashboardEvent.emit();
  }

  async aprobarSolicitud(approvingRequest: ApproverRequest) {
    const payload: ChangeStatusDto = {
      requestId: approvingRequest.requestId,
      userEmail: this.userEmail(),
      comments: 'Solicitud aprobada'
    }
    const approvalObservable = await this.fecade.approveRequest(payload);
    approvalObservable.subscribe({
      next: (responseDto) => {
        if (responseDto.hasError) {
          this.notificationService.error('Error al aprobar la solicitud: ' + (responseDto.errors?.join(', ') || ''), 'toast');
        }else{
          this.listarSolicitudes();
        }
      }
    });
  }

  openRejectModal(request: ApproverRequest) {
    this.selectedRequest = request;
    this.currentAction = 'reject';
    this.modalTitle = 'Rechazar Solicitud';
    this.actionModal.abrir();
  }

  openReturnModal(request: ApproverRequest) {
    this.selectedRequest = request;
    this.currentAction = 'return';
    this.modalTitle = 'Devolver Solicitud';
    this.actionModal.abrir();
  }

  async onActionConfirmed(comments: string) {
    if (!this.selectedRequest || !this.currentAction) return;

    const payload: ChangeStatusDto = {
      requestId: this.selectedRequest.requestId,
      userEmail: this.userEmail(),
      comments: comments
    };

    if (this.currentAction === 'reject') {
      const rejectObservable = await this.fecade.rejectRequest(payload);
      rejectObservable.subscribe({
        next: (responseDto) => {
          if (responseDto.hasError) {
            this.notificationService.error('Error al rechazar la solicitud', 'toast');
          } else {
            this.listarSolicitudes();
          }
        }
      });
    }

    if (this.currentAction === 'return') {
      const returnObservable = await this.fecade.returnRequest(payload);
      returnObservable.subscribe({
        next: (responseDto) => {
          if (responseDto.hasError) {
            this.notificationService.error('Error al devolver la solicitud', 'toast');
          } else {
            this.listarSolicitudes();
          }
        }
      });
    }

    this.selectedRequest = undefined;
    this.currentAction = null;
    this.actionModal.cerrar();
  }

  onUsuarioInput(event: Event): void {
    const inputElement = event.target as HTMLInputElement;
    this.filtroUsuario.set(inputElement.value);
    this.onFilterChange();
  }

  onFechaInicioChange(event: Event): void {
    const inputElement = event.target as HTMLInputElement;
    this.filtroFechaInicio.set(this.parseInputDate(inputElement.value));
    this.onFilterChange();
  }

  onFechaFinChange(event: Event): void {
    const inputElement = event.target as HTMLInputElement;
    this.filtroFechaFin.set(this.parseInputDate(inputElement.value));
    this.onFilterChange();
  }

  refreshNotifications(){
    this.onRefreshNotifications.emit();
  }

  onPageChange(newPage: number): void {
    this.cambiarPagina(newPage);
  }

  cambiarPagina(pagina: number): void {
    const startIndex = (pagina - 1) * this.pageSize;
    const endIndex = startIndex + this.pageSize;
    this.solicitudesPaginadas.set(this.solicitudesFiltradas.slice(startIndex, endIndex));
    this.currentPage = pagina;
  }

  async downloadReport(): Promise<void> {
    try{
      const payload = this.buildFiltersPayload();
      await this.fecade.downloadRequestsReport(payload);
    }catch(err){
      console.error('Error al descargar el reporte:', err);
      this.notificationService.error('Error al descargar el reporte', 'toast');
    }
  }

  onFilterChange(): void {
    this.aplicarFiltros();
    this.cambiarPagina(1);
  }

  formatDateForInput(date?: Date): string {
    if (!date) {
      return '';
    }

    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const day = String(date.getDate()).padStart(2, '0');
    return `${year}-${month}-${day}`;
  }

  private parseInputDate(value: string): Date | undefined {
    if (!value) {
      return undefined;
    }

    const parsedDate = new Date(`${value}T00:00:00`);
    return Number.isNaN(parsedDate.getTime()) ? undefined : parsedDate;
  }

  private startOfDay(date: Date): Date {
    const normalizedDate = new Date(date);
    normalizedDate.setHours(0, 0, 0, 0);
    return normalizedDate;
  }

  private endOfDay(date: Date): Date {
    const normalizedDate = new Date(date);
    normalizedDate.setHours(23, 59, 59, 999);
    return normalizedDate;
  }
}
```

### 2.2 `approver-table/approver-table.component.html`

```html
<section class="ap" aria-labelledby="ap-title">
  <!-- ── Acciones ───────────────────────────────────────────────────── -->
  <nav class="ap-nav" aria-label="Acciones de aprobaciones">
    @if (canViewRequestsDashboard) {
      <button type="button" class="ap-pill" (click)="openRequestsDashboard()">
        <i class="fa-solid fa-chart-column" aria-hidden="true"></i> Dashboard C&amp;B
      </button>
    }
    <button type="button" class="ap-pill" (click)="openDelegarAprobacionModal()">
      <i class="fa-solid fa-user-check" aria-hidden="true"></i> Delegar aprobación
    </button>
    <button type="button" class="ap-pill" (click)="refreshNotifications()">
      <i class="fa-solid fa-arrows-rotate" aria-hidden="true"></i> Actualizar notificaciones
    </button>
  </nav>

  <!-- ── Banner ─────────────────────────────────────────────────────── -->
  <header class="ap-banner">
    <app-joy-mascot class="ap-banner__joy" pose="wave" [size]="165" />

    <div class="ap-banner__panel">
      <div class="ap-banner__text">
        <h1 id="ap-title" class="ap-banner__title">Mis <strong>aprobaciones</strong></h1>
        <p class="ap-banner__lead" aria-live="polite">{{ mensajeJoy }}</p>
        <p class="ap-banner__sub">Revisa las solicitudes de tu equipo y respóndelas desde aquí.</p>
      </div>

      @if (!cargando() && !errorCarga() && totalResultados > 0) {
        <div class="ap-stats">
          <div class="ap-stat">
            <i class="fa-solid {{ estadoActual.icon }}" aria-hidden="true"></i>
            <strong>{{ totalResultados }}</strong>
            <span>{{ totalResultados === 1 ? estadoActual.singular : estadoActual.plural }}</span>
          </div>
          <div class="ap-stat">
            <i class="fa-solid fa-users" aria-hidden="true"></i>
            <strong>{{ totalPersonas }}</strong>
            <span>{{ totalPersonas === 1 ? 'persona' : 'personas' }}</span>
          </div>
        </div>
      }
    </div>
  </header>

  <!-- ── Panel de filtros y solicitudes ─────────────────────────────── -->
  <div class="ap-panel">
    <div class="ap-cats" role="group" aria-label="Estado de las solicitudes">
      @for (estado of estados; track estado.value) {
        <button type="button" class="ap-pill" [class.is-active]="filtroEstado() === estado.value"
          [attr.aria-pressed]="filtroEstado() === estado.value" (click)="seleccionarEstado(estado.value)">
          <i class="fa-solid {{ estado.icon }}" aria-hidden="true"></i> {{ estado.label }}
        </button>
      }
    </div>

    <div class="ap-tools">
      <div class="ap-search">
        <i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i>
        <input type="search" placeholder="Buscar por nombre de usuario" aria-label="Buscar por nombre de usuario"
          [value]="filtroUsuario()" (input)="onUsuarioInput($event)" (keydown.enter)="consultarSolicitudesConFiltros()" />
      </div>

      <label class="ap-date">
        <span>Desde</span>
        <input type="date" [value]="formatDateForInput(filtroFechaInicio())" (change)="onFechaInicioChange($event)" />
      </label>

      <label class="ap-date">
        <span>Hasta</span>
        <input type="date" [value]="formatDateForInput(filtroFechaFin())" (change)="onFechaFinChange($event)" />
      </label>

      <button type="button" class="ap-btn ap-btn--gold" [disabled]="cargando()" (click)="consultarSolicitudesConFiltros()">
        <i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i> Buscar
      </button>

      <button type="button" class="ap-btn" (click)="downloadReport()">
        <i class="fa-solid fa-download" aria-hidden="true"></i> Reporte
      </button>

      @if (hayFiltros) {
        <button type="button" class="ap-pill" (click)="limpiarFiltros()">
          <i class="fa-solid fa-filter-circle-xmark" aria-hidden="true"></i> Limpiar
        </button>
      }
    </div>

    @if (errorCarga()) {
      <div class="ap-alert" role="alert">
        <span>No fue posible consultar las solicitudes.</span>
        <button type="button" class="ap-btn" (click)="consultarSolicitudesConFiltros()">Reintentar</button>
      </div>
    }

    <!-- ── Tabla de solicitudes ─────────────────────────────────────── -->
    @if (cargando() || totalResultados > 0) {
      <div class="ap-table-wrap" [attr.aria-busy]="cargando()">
        <table class="ap-table" aria-labelledby="ap-title">
          <thead>
            <tr>
              <th scope="col">Categoría</th>
              <th scope="col">Tipo</th>
              <th scope="col">Nombre usuario</th>
              <th scope="col">Fecha solicitud</th>
              <th scope="col">Responsable</th>
              <th scope="col">Observaciones</th>
              <th scope="col">Estado</th>
              <th scope="col" class="is-center">Acciones</th>
            </tr>
          </thead>
          <tbody>
            @if (cargando()) {
              @for (placeholder of [1, 2, 3, 4, 5]; track placeholder) {
                <tr class="ap-table__skeleton" aria-hidden="true">
                  <td colspan="8"><span></span></td>
                </tr>
              }
            } @else {
              @for (item of solicitudesPaginadas(); track item.requestId) {
                <tr>
                  <td>{{ item.category }}</td>
                  <td>
                    <span class="ap-type" [style.--tone]="visual(item.type).tone">
                      <i class="fa-solid {{ visual(item.type).icon }}" aria-hidden="true"></i>
                      {{ item.type }}
                    </span>
                  </td>
                  <td>
                    <span class="ap-user">
                      <span class="ap-user__avatar" aria-hidden="true">{{ initials(item.userName) }}</span>
                      <strong>{{ item.userName }}</strong>
                    </span>
                  </td>
                  <td class="is-nowrap">{{ item.creationAt | date: 'dd/MM/yyyy' }}</td>
                  <td>{{ item.responsible }}</td>
                  <td>
                    <span class="ap-table__note" [title]="item.observation || ''">{{ item.observation || '—' }}</span>
                  </td>
                  <td>
                    <span class="ap-status" [class]="statusClass(item.statusLabel)">{{ item.statusLabel }}</span>
                  </td>
                  <td class="is-center">
                    <button type="button" class="ap-more" title="Opciones" #trigger="cdkMenuTriggerFor"
                      [attr.aria-label]="'Opciones de la solicitud de ' + item.userName" [cdkMenuTriggerFor]="rowMenu"
                      [cdkMenuTriggerData]="{ $implicit: item }" [cdkMenuPosition]="menuPosition"
                      (cdkMenuOpened)="cerrarMenuAlDesplazar(trigger)">
                      <i class="fa-solid fa-ellipsis" aria-hidden="true"></i>
                    </button>
                  </td>
                </tr>
              }
            }
          </tbody>
        </table>
      </div>
    }

    @if (!cargando() && !errorCarga() && totalResultados === 0) {
      <div class="ap-empty">
        <app-joy-mascot [size]="110" />
        @if (hayFiltros) {
          <p>Ninguna solicitud coincide con estos filtros.</p>
          <button type="button" class="ap-pill" (click)="limpiarFiltros()">
            <i class="fa-solid fa-filter-circle-xmark" aria-hidden="true"></i> Limpiar filtros
          </button>
        } @else {
          <p>Cuando haya solicitudes {{ estadoActual.plural }}, aparecerán aquí.</p>
        }
      </div>
    }

    @if (!cargando() && totalPages > 1) {
      <app-pagination [currentPage]="currentPage" [totalPages]="totalPages" (pageChange)="onPageChange($event)">
      </app-pagination>
    }
  </div>
</section>

<!-- ── Opciones de cada fila (botón ⋯) ──────────────────────────────── -->
<ng-template #rowMenu let-item>
  <div class="ap-menu" cdkMenu>
    <button type="button" class="ap-menu__item" cdkMenuItem (cdkMenuItemTriggered)="openHistoryModal(item)">
      <i class="fa-solid fa-eye" aria-hidden="true"></i> Ver detalle
    </button>

    @if (item.statusLabel === historialState.Pendiente) {
      <button type="button" class="ap-menu__item" cdkMenuItem (cdkMenuItemTriggered)="aprobarSolicitud(item)">
        <i class="fa-solid fa-check" aria-hidden="true"></i> Aprobar
      </button>
    }

    @if (puedeDevolver(item)) {
      <button type="button" class="ap-menu__item" cdkMenuItem (cdkMenuItemTriggered)="openReturnModal(item)">
        <i class="fa-solid fa-rotate-left" aria-hidden="true"></i> Devolver
      </button>
    }

    @if (item.statusLabel === historialState.Pendiente) {
      <span class="ap-menu__divider" role="separator"></span>
      <button type="button" class="ap-menu__item is-danger" cdkMenuItem (cdkMenuItemTriggered)="openRejectModal(item)">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i> Rechazar
      </button>
    }
  </div>
</ng-template>

<app-action-modal-component #actionModal [title]="modalTitle" (confirmed)="onActionConfirmed($event)">
</app-action-modal-component>
```

### 2.3 `approver-table/approver-table.component.scss`

```scss
@use '../../../puntos-dorados/presentation/user/ui/pd-user' as pd;
@use '../ui/approver-ui' as ap;

:host {
  @include ap.host;
  display: block;
  max-width: 1200px;
  margin: 0 auto;
}

@include ap.buttons;
@include ap.status;
@include ap.search;

.ap-pill {
  @include pd.pd-pill;
}

.ap-nav {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.9rem;
  padding: 0.15rem 0.1rem 0.3rem;
  overflow-x: auto;
  scrollbar-width: none;
}

// ── Banner ───────────────────────────────────────────────────────────
.ap-banner {
  position: relative;
  padding: 0.9rem 0.9rem 2.2rem;
  border-radius: var(--pd-radius);
  background: linear-gradient(135deg, #fffbeb 0%, #ffffff 100%);
  box-shadow: var(--pd-shadow);

  &__joy {
    position: absolute;
    bottom: 1.1rem;
    left: 0.5rem;
    z-index: 2;
  }

  &__panel {
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    gap: 1.5rem;
    min-height: 11.5rem; // Joy no se sale del banner
    margin-left: 7rem;
    padding: 1.1rem 1.5rem 1.1rem 4.5rem;
    border-radius: 20px;
    background:
      radial-gradient(circle at 78% 120%, rgba(13, 13, 14, 0.28), transparent 45%),
      linear-gradient(120deg, #000000 0%, #0000007a 60%, #000000 100%);
    color: #fff;
    box-shadow: 0 10px 26px rgb(8 18 48 / 0.3);
  }

  &__title {
    margin: 0;
    font-size: clamp(1.4rem, 2.6vw, 2rem);
    font-weight: 500;
    line-height: 1.15;

    strong {
      font-weight: 800;
    }
  }

  &__lead {
    margin: 0.5rem 0 0;
    color: var(--pd-gold);
    font-size: 1.05rem;
    font-weight: 700;
  }

  &__sub {
    margin: 0.35rem 0 0;
    color: rgb(255 255 255 / 0.85);
    font-size: 0.9rem;
  }

  @media (max-width: 767.98px) {
    &__joy {
      display: none;
    }

    &__panel {
      grid-template-columns: 1fr;
      min-height: 0;
      margin-left: 0;
      padding: 1.25rem;
    }
  }
}

.ap-stats {
  display: grid;
  grid-auto-columns: minmax(7.5rem, 1fr);
  grid-auto-flow: column;
  gap: 0.75rem;
}

.ap-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.15rem;
  min-width: 0;
  padding: 0.9rem 1.1rem;
  border-radius: 18px;
  background: #fff;
  color: var(--pd-navy);
  box-shadow: 0 14px 30px rgb(8 18 48 / 0.28);

  i {
    color: var(--pd-gold-deep);
    font-size: 1.4rem;
  }

  strong {
    font-size: 1.8rem;
    font-weight: 800;
    line-height: 1.1;
    font-variant-numeric: tabular-nums;
  }

  span {
    color: var(--pd-muted);
    font-size: 0.76rem;
    font-weight: 600;
  }
}

// ── Panel blanco ─────────────────────────────────────────────────────
.ap-panel {
  position: relative;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 0.95rem;
  margin-top: -1.5rem;
  padding: 1.15rem 1.25rem 1.4rem;
  border: 1px solid var(--pd-line);
  border-radius: var(--pd-radius);
  background: rgb(255 255 255 / 0.97);
  box-shadow: var(--pd-shadow);
}

.ap-cats {
  display: flex;
  gap: 0.6rem;
  padding: 0.2rem 0.1rem 0.3rem;
  overflow-x: auto;
  scrollbar-width: none;
}

.ap-tools {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.65rem;

  .ap-search {
    flex: 1 1 16rem;
  }

  @media (max-width: 575.98px) {
    > .ap-btn,
    > .ap-date {
      flex: 1 1 8rem;
    }
  }
}

.ap-date {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  margin: 0;
  color: var(--pd-muted);
  font-size: 0.78rem;
  font-weight: 700;

  input {
    @include ap.input;
    min-width: 0;
    padding: 0.55rem 0.7rem;
  }
}

// ── Tabla ────────────────────────────────────────────────────────────
.ap-table-wrap {
  overflow-x: auto; // en pantallas angostas la tabla se desplaza
  border: 1px solid var(--pd-line);
  border-radius: 16px;
  box-shadow: var(--pd-shadow-sm);
}

.ap-table {
  width: 100%;
  min-width: 52rem;
  border-collapse: collapse;
  font-size: 0.8rem;

  th,
  td {
    padding: 0.7rem 0.45rem;
    text-align: left;
    vertical-align: middle;

    &:first-child {
      padding-left: 1rem;
    }

    &:last-child {
      padding-right: 1rem;
    }
  }

  th {
    border-bottom: 2px solid var(--pd-gold);
    background: var(--pd-gold-soft);
    color: var(--pd-navy);
    font-size: 0.66rem;
    font-weight: 800;
    letter-spacing: 0.03em;
    text-transform: uppercase;
  }

  th.is-center,
  td.is-center {
    width: 1%; // la columna de acciones ocupa solo lo necesario
    text-align: center;
  }

  tbody tr {
    transition: background-color 0.15s ease;

    & + tr {
      border-top: 1px solid var(--pd-line);
    }

    &:hover {
      background: #fffbeb;
    }
  }

  td.is-nowrap {
    white-space: nowrap;
    font-variant-numeric: tabular-nums;
  }

  &__note {
    display: -webkit-box;
    min-width: 6rem;
    max-width: 15rem;
    overflow: hidden;
    color: var(--pd-muted);
    overflow-wrap: anywhere;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
  }

  &__skeleton span {
    display: block;
    height: 1.9rem;
    border-radius: 8px;
    background: linear-gradient(90deg, #eef2fa 25%, #f8faff 50%, #eef2fa 75%);
    background-size: 200% 100%;
    animation: ap-shimmer 1.2s linear infinite;
  }
}

.ap-type {
  --tone: var(--pd-navy-2);
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.3rem 0.65rem;
  border-radius: 10px;
  background: color-mix(in srgb, var(--tone) 12%, #fff);
  color: color-mix(in srgb, var(--tone) 55%, #1b2438);
  font-size: 0.74rem;
  font-weight: 700;
  line-height: 1.25;

  i {
    color: var(--tone);
  }
}

.ap-user {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  min-width: 10.5rem;

  &__avatar {
    @include ap.avatar(2.1rem);
    border-radius: 10px;
    font-size: 0.72rem;
  }

  strong {
    color: var(--pd-navy);
    font-weight: 700;
    line-height: 1.25;
  }
}

// Botón ⋯ de cada fila.
.ap-more {
  @include ap.focus-ring;
  display: inline-grid;
  place-items: center;
  width: 2.1rem;
  height: 2.1rem;
  border: 1px solid var(--pd-line);
  border-radius: 10px;
  background: #fff;
  color: var(--pd-navy);
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;

  &:hover {
    border-color: var(--pd-gold);
    background: var(--pd-gold-soft);
  }

  &[aria-expanded='true'] {
    border-color: var(--pd-gold);
    background: var(--pd-gold);
    box-shadow: 0 6px 16px rgb(255 198 26 / 0.45);
  }
}

// El menú se dibuja fuera del componente: necesita sus propias variables y fuente.
.ap-menu {
  @include ap.host;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  min-width: 12rem;
  padding: 0.4rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: var(--pd-surface);
  box-shadow: 0 18px 40px rgb(15 30 68 / 0.22);
  animation: ap-menu-in 0.16s var(--pd-ease) both;

  &__item {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    width: 100%;
    padding: 0.55rem 0.75rem;
    border: 0;
    border-radius: 10px;
    background: transparent;
    color: var(--pd-ink);
    font-family: inherit;
    font-size: 0.82rem;
    font-weight: 700;
    text-align: left;
    cursor: pointer;

    i {
      width: 1.1rem;
      color: var(--pd-gold-deep);
      text-align: center;
    }

    &:hover,
    &:focus-visible {
      background: var(--pd-gold-soft);
      outline: none;
    }

    &.is-danger {
      color: #b91c1c;

      i {
        color: #b91c1c;
      }

      &:hover,
      &:focus-visible {
        background: #fef2f2;
      }
    }
  }

  &__divider {
    height: 1px;
    margin: 0.2rem 0.4rem;
    background: var(--pd-line);
  }
}

// ── Estados ──────────────────────────────────────────────────────────
.ap-alert {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.75rem 1rem;
  border-radius: var(--pd-radius-sm);
  background: #fef2f2;
  color: #b91c1c;
}

.ap-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  padding: 1.5rem 1rem;
  color: var(--pd-muted);
  text-align: center;

  p {
    max-width: 30rem;
    margin: 0;
  }
}

@keyframes ap-menu-in {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
}

@keyframes ap-shimmer {
  to {
    background-position: -200% 0;
  }
}

@include pd.pd-reduced-motion {
  .ap-table tbody tr {
    transition: none;
  }

  .ap-table__skeleton span,
  .ap-menu {
    animation: none;
  }
}
```

## Paso 3. Ventana "Delegar aprobaciones"

### 3.1 `approver-change/approver-change.component.ts`

```ts
import { CommonModule } from '@angular/common';
import { Component, EventEmitter, inject, Input, OnChanges, Output, signal, SimpleChange, SimpleChanges } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { ApproverFacade } from '@features/approver/application/approver.fecade';
import { ApproversResponse } from '@features/approver/domain/approvers-response';
import { ChangeApproversDto } from '@features/approver/domain/change-approvers-dto';
import { UserApprover } from '@features/approver/domain/user-approver';
import { ResponseDto } from '@shared/entities/general/request-dto';
import { UserGraph } from '@shared/entities/graph-entities/user-graph-entity';
import { NotificationService } from '@shared/services/notification.service';
import { UserInfoService } from '@core/services/user-info-msal.service';
import { JoyMascotComponent } from '@features/puntos-dorados/presentation/user/ui/joy-mascot/joy-mascot.component';
import { initials } from '../ui/approver-visuals';

@Component({
  selector: 'app-approver-change-component',
  imports: [CommonModule, FormsModule, JoyMascotComponent],
  templateUrl: './approver-change.component.html',
  styleUrls: ['./approver-change.component.scss'],
})
export class ApproverChangeComponent implements OnChanges{
  private readonly facade = inject(ApproverFacade);
  private readonly notificationService = inject(NotificationService);
  private readonly userInfoService = inject(UserInfoService);

  readonly initials = initials;

  @Output() changeApproverEvent = new EventEmitter<void>();
  @Input() userGraphInfo!: UserGraph | null;

  filtroUsuario: string = '';
  fechaMaxima: string = '';
  isOpen: boolean = false;
  isDateError = signal<boolean>(false);
  userEmail = signal<string>('');

  usuariosDisponibles: UserApprover[] = [];
  delegacionFechaMax?: Date;

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['userGraphInfo'] && this.userGraphInfo?.mail) {
      this.userEmail.set(this.userGraphInfo.mail);
    }
  }

  filteredUsers(): UserApprover[] { 
    const filtro = this.filtroUsuario.toLowerCase(); 
    return this.usuariosDisponibles.filter(u => u.name.toLowerCase().includes(filtro)); 
  }

  selectedCount(): number {
    return this.usuariosDisponibles.filter(u => u.selected).length;
  }
    
  async delegar() { 
    const seleccionados = this.usuariosDisponibles.filter(u => u.selected); 

    let finalDate: Date;

    if (seleccionados.length > 0) {
      if (!this.fechaMaxima) {
        this.isDateError.set(true);
        return;
      }

      const fechaMaximaDate = new Date(this.fechaMaxima);
      fechaMaximaDate.setHours(0, 0, 0, 0);

      const fechaActual = new Date();
      fechaActual.setHours(0, 0, 0, 0);

      if (fechaMaximaDate < fechaActual) {
        this.isDateError.set(true);
        return;
      }

      finalDate = fechaMaximaDate;
    } else {
      finalDate = new Date();
      finalDate.setHours(0, 0, 0, 0);
    }

    const payload: ChangeApproversDto = {
      oldApproverEmail: this.userEmail(),
      finalDate,
      newApproversEmail: seleccionados.map(u => u.email),
    };
    
    const actionObservable = await this.facade.changeApprover(payload);
    actionObservable.subscribe({
      next: (responseDto) => {
        if (responseDto.hasError) {
          this.notificationService.error(responseDto.errors.join(', '), 'toast');
        } else {
          this.notificationService.success('Solicitudes delegadas con éxito', 'toast');
          this.changeApproverEvent.emit();
          this.cerrar();
        }
      }
    });
  }

  async abrir() {
      this.fechaMaxima = '';
      this.filtroUsuario = '';
      this.isDateError.set(false);

      const managerEmail = this.userEmail();
      const approversObservable = await this.facade.getApproversEmails(managerEmail);

      approversObservable.subscribe({
        next: async (responseDto: ResponseDto<ApproversResponse>) => {
          if (responseDto.hasError) {
            this.notificationService.error(responseDto.errors.join(', '), 'toast');
            this.usuariosDisponibles.forEach(u => (u.selected = false));
            this.delegacionFechaMax = undefined;
          } else {
            const payload = responseDto.response;
            const delegateEmails = payload?.delegateEmails ?? [];
            const finalTimeDelegation = payload?.finalTimeDelegation ?? null;
            
            this.delegacionFechaMax = finalTimeDelegation ? new Date(finalTimeDelegation) : undefined;
            this.usuariosDisponibles = await this.userInfoService.getUsersGroupFromGraph() || [];

            this.usuariosDisponibles.forEach(usuario => {
              usuario.selected = delegateEmails.includes(usuario.email);
            });

            this.usuariosDisponibles.sort((a, b) => {
              if (a.selected === b.selected) {
                return a.name.localeCompare(b.name);
              }
              return a.selected ? -1 : 1;
            });
          }
          this.isOpen = true;
        },
        error: () => {
          this.notificationService.error('Error al obtener los correos de los aprobadores', 'toast');
          this.usuariosDisponibles.forEach(u => (u.selected = false));
          this.delegacionFechaMax = undefined;
          this.isOpen = true;
        }
      });
  }
  
  cerrar() {
    this.isOpen = false;
  }

  cancelar() {
    this.usuariosDisponibles.forEach(usuario => usuario.selected = false);
  }
}
```

### 3.2 `approver-change/approver-change.component.html`

```html
@if (isOpen) {
  <div class="ap-backdrop" (click)="cerrar()"></div>

  <section class="ap-dialog" role="dialog" aria-modal="true" aria-labelledby="ac-title">
    <header class="ap-dialog__head">
      <span class="ap-dialog__icon"><i class="fa-solid fa-users-between-lines" aria-hidden="true"></i></span>
      <div class="ap-dialog__heading">
        <span class="ap-dialog__eyebrow">Aprobadores temporales</span>
        <h2 id="ac-title" class="ap-dialog__title">Delegar aprobaciones</h2>
      </div>
      <button type="button" class="ap-dialog__close" (click)="cerrar()" aria-label="Cerrar">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i>
      </button>
    </header>

    <div class="ap-dialog__body">
      <p class="ac-desc">
        Elige quiénes quedarán a cargo de aprobar las solicitudes. Puedes buscarlos por nombre.
      </p>

      <label class="ac-date">
        <span>Fecha máxima de delegación</span>
        <input type="date" [(ngModel)]="fechaMaxima" [class.is-invalid-date]="isDateError()" />
      </label>
      @if (isDateError()) {
        <p class="ac-error" role="alert">
          <i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i>
          La fecha máxima de delegación no puede ser menor a la fecha actual y es obligatoria.
        </p>
      }

      <div class="ap-search">
        <i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i>
        <input type="search" placeholder="Buscar usuario..." [(ngModel)]="filtroUsuario" aria-label="Buscar usuario" />
      </div>

      @if (selectedCount() > 0) {
        <span class="ac-count">
          <i class="fa-solid fa-user-check" aria-hidden="true"></i>
          {{ selectedCount() }} usuario{{ selectedCount() === 1 ? '' : 's' }} seleccionado{{ selectedCount() === 1 ? '' : 's' }}
        </span>
      }

      <div class="ac-users">
        @for (user of filteredUsers(); track user.email) {
          <label class="ac-user" [class.is-selected]="user.selected">
            <input type="checkbox" [(ngModel)]="user.selected" />
            <span class="ac-user__avatar" aria-hidden="true">{{ initials(user.name) }}</span>
            <span class="ac-user__name">{{ user.name }}</span>
            @if (user.selected && delegacionFechaMax) {
              <span class="ac-user__until">
                <i class="fa-solid fa-calendar-day" aria-hidden="true"></i>
                {{ delegacionFechaMax | date: 'dd/MM/yyyy' }}
              </span>
            }
          </label>
        }
        @if (filteredUsers().length === 0) {
          <div class="ac-empty">
            <app-joy-mascot [size]="80" />
            <span>No se encontraron usuarios</span>
          </div>
        }
      </div>
    </div>

    <footer class="ap-dialog__foot">
      <button type="button" class="ap-btn" (click)="cancelar()">Cancelar</button>
      <button type="button" class="ap-btn ap-btn--gold" (click)="delegar()">
        <i class="fa-solid fa-user-check" aria-hidden="true"></i> Delegar
      </button>
    </footer>
  </section>
}
```

### 3.3 `approver-change/approver-change.component.scss`

```scss
@use '../ui/approver-ui' as ap;

:host {
  @include ap.host;
}

@include ap.dialog(34rem);
@include ap.buttons;
@include ap.search;

.ac-desc {
  margin: 0;
  color: var(--pd-muted);
  font-size: 0.85rem;
  line-height: 1.5;
}

.ac-date {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  margin: 0;
  font-size: 0.8rem;
  font-weight: 700;

  input {
    @include ap.input;
    padding: 0.6rem 0.9rem;

    &.is-invalid-date {
      border-color: var(--pd-bad);
    }
  }
}

.ac-error {
  margin: -0.5rem 0 0;
  padding: 0.6rem 0.8rem;
  border-radius: var(--pd-radius-sm);
  background: #fef2f2;
  color: #b91c1c;
  font-size: 0.8rem;
}

.ac-count {
  display: inline-flex;
  align-items: center;
  align-self: flex-start;
  gap: 0.45rem;
  padding: 0.3rem 0.85rem;
  border-radius: 999px;
  background: var(--pd-gold-soft);
  color: #7a5600;
  font-size: 0.78rem;
  font-weight: 800;
}

.ac-users {
  display: grid;
  align-content: start;
  gap: 0.5rem;
  min-height: 8rem;
  max-height: 18rem;
  padding: 0.15rem;
  overflow-y: auto;
}

.ac-user {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin: 0;
  padding: 0.55rem 0.8rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: #fff;
  cursor: pointer;
  transition: border-color 0.18s ease, background-color 0.18s ease;

  &:hover {
    border-color: var(--pd-gold);
  }

  &.is-selected {
    border-color: var(--pd-gold);
    background: #fffbeb;
  }

  input {
    flex: 0 0 auto;
    width: 1.1rem;
    height: 1.1rem;
    accent-color: var(--pd-gold-deep);
  }

  &__avatar {
    @include ap.avatar(2.4rem);
    font-size: 0.82rem;
  }

  &__name {
    flex: 1 1 auto;
    min-width: 0;
    font-size: 0.86rem;
    font-weight: 600;
    overflow-wrap: anywhere;
  }

  &__until {
    padding: 0.2rem 0.6rem;
    border-radius: 999px;
    background: var(--pd-gold-soft);
    color: #7a5600;
    font-size: 0.72rem;
    font-weight: 700;
    white-space: nowrap;
  }
}

.ac-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem;
  color: var(--pd-muted);
  font-size: 0.85rem;
}
```

## Paso 4. Detalle de la solicitud

### 4.1 `approver-history/approver-history.component.ts`

```ts
import { Component, inject, Input, OnChanges, signal, SimpleChanges } from '@angular/core';
import { AttachedDocument, ApproverRequest } from '@features/approver/domain/approver-request';
import { ApproverFacade } from '@features/approver/application/approver.fecade';
import { HistorialItem } from '@features/request/domain/history-item';
import { initials, requestVisual, statusClass } from '../ui/approver-visuals';

type DateIssue = { type: 'invalid'|'order'|'warning'; message: string };
type DateFlags = { invalid: boolean; warning: boolean };

@Component({
  selector: 'app-approver-history',
  standalone: true,
  imports: [],
  templateUrl: './approver-history.component.html',
  styleUrls: ['./approver-history.component.scss'],
})
export class ApproverHistoryComponent implements OnChanges {
  private readonly facade = inject(ApproverFacade);

  readonly visual = requestVisual;
  readonly statusClass = statusClass;
  readonly initials = initials;

  @Input() request?: ApproverRequest;
  @Input() historial: HistorialItem[] = [];

  isOpen = false;
  viewingDoc = signal<string | null>(null);

  private readonly MIN_YEAR = 2000;
  private readonly MAX_YEAR = 2100;
  private readonly warnIfPast = false;
  private readonly warnIfFarFuture = true;
  private readonly farFutureYears = 5;

  dateIssues: DateIssue[] = [];
  hasCriticalDateIssues = false;

  flags: { creation: DateFlags; initial: DateFlags; final: DateFlags } = {
    creation: { invalid: false, warning: false },
    initial: { invalid: false, warning: false },
    final:   { invalid: false, warning: false },
  };

  abrir(requestSelected: ApproverRequest) {
    this.request = requestSelected;
    this.isOpen = true;
    this.validateDates();
  }

  cerrar() {
    this.isOpen = false;
  }

  ngOnChanges(changes: SimpleChanges): void {
    if ('request' in changes && this.isOpen) {
      this.validateDates();
    }
  }

  async openDocument(doc: AttachedDocument): Promise<void> {
    if (!this.request?.requestId || this.viewingDoc()) return;
    this.viewingDoc.set(doc.fileName);
    try {
      const blob = await this.facade.getRequestAttachment(this.request.requestId, doc.description || doc.fileName);
      const objectUrl = URL.createObjectURL(blob);
      const tab = window.open(objectUrl, '_blank', 'noopener,noreferrer');
      // revoke after the tab has had time to load the resource
      setTimeout(() => URL.revokeObjectURL(objectUrl), 10_000);
      if (!tab) console.warn('El navegador bloqueó la apertura de la pestaña.');
    } finally {
      this.viewingDoc.set(null);
    }
  }

  // returns a FA icon class based on the file's MIME type
  getFileIcon(contentType: string): string {
    if (contentType.includes('pdf')) return 'fa-file-pdf';
    if (contentType.startsWith('image/')) return 'fa-file-image';
    return 'fa-file-lines';
  }

  safeFormatDate(input?: string | Date | null): string {
    const d = this.toValidDate(input);
    return d ? new Intl.DateTimeFormat('es-CO', { day: '2-digit', month: '2-digit', year: 'numeric' }).format(d) : '—';
  }

  private validateDates(): void {
    this.dateIssues = [];
    this.hasCriticalDateIssues = false;
    this.flags = {
      creation: { invalid: false, warning: false },
      initial:  { invalid: false, warning: false },
      final:    { invalid: false, warning: false },
    };

    const creation = this.toValidDate(this.request?.creationAt);
    const initial  = this.toValidDate(this.request?.initialTime);
    const final    = this.toValidDate(this.request?.finalTime);

    this.checkDate('creation', creation, 'Fecha de creación');
    this.checkDate('initial', initial, 'Fecha de inicio');
    this.checkDate('final', final, 'Fecha fin');

    if (creation && initial && initial.getTime() < creation.getTime()) {
      this.flags.initial.warning = true;
      this.pushIssue('order', 'La fecha de inicio es anterior a la fecha de creación.');
    }
    if (initial && final && final.getTime() < initial.getTime()) {
      this.flags.final.invalid = true;
      this.pushIssue('invalid', 'La fecha de fin no puede ser anterior a la fecha de inicio.');
    }

    this.hasCriticalDateIssues = this.dateIssues.some(i => i.type === 'invalid');
  }

  private checkDate(flagKey: 'creation'|'initial'|'final', dateVal: Date | null, label: string) {
    if (!dateVal) {
      return;
    }

    const year = dateVal.getUTCFullYear();
    if (year < this.MIN_YEAR || year > this.MAX_YEAR) {
      this.flags[flagKey].invalid = true;
      this.pushIssue('invalid', `${label} fuera de rango (${this.MIN_YEAR}-${this.MAX_YEAR}).`);
      return;
    }

    const now = new Date(); now.setHours(0,0,0,0);
    const farFuture = new Date(now); farFuture.setFullYear(now.getFullYear() + this.farFutureYears);

    if (this.warnIfPast && dateVal.getTime() < now.getTime()) {
      this.flags[flagKey].warning = true;
      this.pushIssue('warning', `${label} está en el pasado.`);
    }

    if (this.warnIfFarFuture && dateVal.getTime() > farFuture.getTime()) {
      this.flags[flagKey].warning = true;
      this.pushIssue('warning', `${label} parece estar demasiado en el futuro.`);
    }
  }

  private pushIssue(type: DateIssue['type'], message: string) {
    this.dateIssues.push({ type, message });
  }

  private toValidDate(input?: string | Date | null): Date | null {
    if (!input) return null;

    const d = (input instanceof Date) ? input : new Date(input);
    if (Number.isNaN(d.getTime())) return null;

    // Evitar 0001-01-01 (caso típico de MinValue)
    const y = d.getUTCFullYear();
    if (y <= 1) return null;

    // Normaliza a medianoche local para evitar flickers por tz
    const normalized = new Date(d);
    normalized.setHours(0,0,0,0);
    return normalized;
  }
}
```

### 4.2 `approver-history/approver-history.component.html`

```html
@if (isOpen) {
  <div class="ap-backdrop" (click)="cerrar()"></div>

  <section class="ap-dialog" role="dialog" aria-modal="true" aria-labelledby="ah-title">
    <header class="ap-dialog__head">
      <span class="ap-dialog__icon">
        <i class="fa-solid {{ visual(request?.type).icon }}" aria-hidden="true"></i>
      </span>
      <div class="ap-dialog__heading">
        <span class="ap-dialog__eyebrow">Detalle de la solicitud</span>
        <h2 id="ah-title" class="ap-dialog__title">{{ request?.type || 'Solicitud' }}</h2>
        @if (request?.statusLabel; as estado) {
          <span class="ap-status" [class]="statusClass(estado)">{{ estado }}</span>
        }
      </div>
      <button type="button" class="ap-dialog__close" (click)="cerrar()" aria-label="Cerrar">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i>
      </button>
    </header>

    <div class="ap-dialog__body">
      <div class="ah-person">
        <span class="ah-person__avatar" aria-hidden="true">{{ initials(request?.userName) }}</span>
        <span class="ah-person__who">
          <small>{{ request?.category || '—' }}</small>
          <strong>{{ request?.userName || '—' }}</strong>
        </span>
      </div>

      <!-- Alertas de fechas -->
      @if (dateIssues.length) {
        <div class="ah-alert" role="alert" [class.is-critical]="hasCriticalDateIssues">
          <i class="fa-solid" [class.fa-triangle-exclamation]="hasCriticalDateIssues"
            [class.fa-circle-exclamation]="!hasCriticalDateIssues" aria-hidden="true"></i>
          <div>
            <strong>{{ hasCriticalDateIssues ? 'Problemas con las fechas' : 'Observaciones sobre las fechas' }}</strong>
            <ul>
              @for (issue of dateIssues; track issue) {
                <li>{{ issue.message }}</li>
              }
            </ul>
          </div>
        </div>
      }

      <dl class="ah-summary">
        <div>
          <dt>Fecha de creación</dt>
          <dd>
            {{ safeFormatDate(request?.creationAt) }}
            @if (flags.creation.invalid) {
              <span class="ah-flag is-error" title="Fecha inválida o fuera de rango">Inválida</span>
            } @else if (flags.creation.warning) {
              <span class="ah-flag">Revisar</span>
            }
          </dd>
        </div>
        <div>
          <dt>Día solicitado</dt>
          <dd>
            {{ safeFormatDate(request?.initialTime) }}
            @if (flags.initial.invalid) {
              <span class="ah-flag is-error" title="Fecha inválida o fuera de rango">Inválida</span>
            } @else if (flags.initial.warning) {
              <span class="ah-flag">Revisar</span>
            }
          </dd>
        </div>
        @if (request?.type !== 'Cumpleaños' && request?.type !== 'Día de la Familia') {
          <div>
            <dt>Fecha fin</dt>
            <dd>
              {{ safeFormatDate(request?.finalTime) }}
              @if (flags.final.invalid) {
                <span class="ah-flag is-error" title="Fecha inválida o fuera de rango">Inválida</span>
              } @else if (flags.final.warning) {
                <span class="ah-flag">Revisar</span>
              }
            </dd>
          </div>
        }
        <!-- LICENCIA-ELECTORAL: jornada -->
      </dl>

      @if (request?.observation) {
        <div>
          <h3 class="ah-label"><i class="fa-solid fa-comment-dots" aria-hidden="true"></i> Observación</h3>
          <blockquote class="ah-quote">{{ request!.observation }}</blockquote>
        </div>
      }

      <!-- LICENCIA-ELECTORAL: validación -->

      @if (request?.attachedDocuments?.length) {
        <div>
          <h3 class="ah-label">
            <i class="fa-solid fa-paperclip" aria-hidden="true"></i> Documentos adjuntos
            <span class="ah-label__count">{{ request!.attachedDocuments!.length }}</span>
          </h3>
          <div class="ah-docs">
            @for (doc of request!.attachedDocuments!; track doc.fileName) {
              <button type="button" class="ah-doc" [class.is-loading]="viewingDoc() === doc.fileName"
                [disabled]="viewingDoc() !== null" (click)="openDocument(doc)">
                <span class="ah-doc__icon">
                  <i class="fa-solid {{ getFileIcon(doc.contentType) }}" aria-hidden="true"></i>
                </span>
                <span class="ah-doc__info">
                  <strong>{{ doc.description || doc.fileName }}</strong>
                  <small>{{ doc.fileName }}</small>
                </span>
                <i class="fa-solid ah-doc__action" [class.fa-eye]="viewingDoc() !== doc.fileName"
                  [class.fa-spinner]="viewingDoc() === doc.fileName" [class.fa-spin]="viewingDoc() === doc.fileName"
                  aria-hidden="true"></i>
              </button>
            }
          </div>
        </div>
      }
    </div>

    <footer class="ap-dialog__foot">
      <button type="button" class="ap-btn" (click)="cerrar()">Cerrar</button>
    </footer>
  </section>
}
```

### 4.3 `approver-history/approver-history.component.scss`

```scss
@use '../ui/approver-ui' as ap;

:host {
  @include ap.host;
}

@include ap.dialog(36rem);
@include ap.buttons;
@include ap.status;

.ah-person {
  display: flex;
  align-items: center;
  gap: 0.75rem;

  &__avatar {
    @include ap.avatar(3.1rem);
  }

  &__who {
    display: flex;
    flex-direction: column;
    min-width: 0;

    small {
      color: var(--pd-muted);
      font-size: 0.72rem;
      font-weight: 600;
    }

    strong {
      color: var(--pd-navy);
      font-size: 1rem;
      overflow-wrap: anywhere;
    }
  }
}

.ah-alert {
  display: flex;
  gap: 0.75rem;
  padding: 0.75rem 1rem;
  border-radius: var(--pd-radius-sm);
  background: var(--pd-gold-soft);
  color: #7a5600;
  font-size: 0.82rem;

  &.is-critical {
    background: #fef2f2;
    color: #b91c1c;
  }

  i {
    margin-top: 0.15rem;
  }

  ul {
    margin: 0.25rem 0 0;
    padding-left: 1.1rem;
  }
}

.ah-summary {
  display: grid;
  gap: 0.5rem;
  margin: 0;

  > div {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 0.35rem 1rem;
    padding: 0.65rem 0.9rem;
    border-radius: var(--pd-radius-sm);
    background: #f5f8ff;
  }

  dt {
    color: var(--pd-muted);
    font-size: 0.83rem;
    font-weight: 600;
  }

  dd {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin: 0;
    font-size: 0.9rem;
    font-weight: 800;
    font-variant-numeric: tabular-nums;
  }
}

.ah-flag {
  padding: 0.1rem 0.55rem;
  border-radius: 999px;
  background: var(--pd-gold-soft);
  color: #7a5600;
  font-size: 0.7rem;

  &.is-error {
    background: #fee2e2;
    color: #b91c1c;
  }
}

.ah-label {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  margin: 0 0 0.5rem;
  color: var(--pd-muted);
  font-size: 0.72rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;

  &__count {
    padding: 0.05rem 0.5rem;
    border-radius: 999px;
    background: var(--pd-gold);
    color: #1b1500;
  }
}

.ah-quote {
  margin: 0;
  padding: 0.75rem 0.9rem;
  border-left: 4px solid var(--pd-gold);
  border-radius: var(--pd-radius-sm);
  background: #fffbeb;
  color: #34476f;
  font-size: 0.9rem;
  font-style: italic;
  line-height: 1.55;
  overflow-wrap: anywhere;
}

// Bloque opcional de la licencia por proceso electoral.
.ah-check {
  padding: 0.75rem 0.9rem;
  border-radius: var(--pd-radius-sm);
  background: #f5f8ff;
  font-size: 0.85rem;

  p {
    margin: 0 0 0.35rem;
  }

  ul {
    margin: 0 0 0.35rem;
    padding-left: 1.1rem;
  }

  > :last-child {
    margin-bottom: 0;
  }
}

.ah-docs {
  display: grid;
  gap: 0.5rem;
}

.ah-doc {
  @include ap.focus-ring;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  width: 100%;
  padding: 0.65rem 0.8rem;
  border: 1px solid var(--pd-line);
  border-radius: 14px;
  background: #fff;
  color: inherit;
  font-family: inherit;
  text-align: left;
  cursor: pointer;
  transition: border-color 0.18s ease, box-shadow 0.18s ease;

  &:hover:not(:disabled) {
    border-color: var(--pd-gold);
    box-shadow: var(--pd-shadow-sm);
  }

  &:disabled {
    cursor: wait;
    opacity: 0.65;
  }

  &.is-loading {
    border-color: var(--pd-gold);
    opacity: 1;
  }

  &__icon {
    @include ap.avatar(2.5rem);
  }

  &__info {
    display: flex;
    flex: 1 1 auto;
    flex-direction: column;
    min-width: 0;

    strong {
      font-size: 0.85rem;
      overflow-wrap: anywhere;
    }

    small {
      overflow: hidden;
      color: var(--pd-muted);
      font-size: 0.74rem;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
  }

  &__action {
    color: var(--pd-gold-deep);
  }
}
```

## Paso 4b. Solo si ya aplicó la licencia electoral

Se hace sobre el `approver-history.component.html` nuevo. El cambio que esa guía hizo en `approver-request.ts` se conserva.

**1.** Reemplace la línea `@if (request?.type !== 'Cumpleaños' && request?.type !== 'Día de la Familia') {` (la de "Fecha fin") por:

```html
@if (request?.type !== 'Cumpleaños' && request?.type !== 'Día de la Familia' && !request?.shift) {
```

**2.** Reemplace el comentario `<!-- LICENCIA-ELECTORAL: jornada -->` por:

```html
@if (request?.shift) {
  <div>
    <dt>Jornada</dt>
    <dd>{{ request!.shift === 'morning' ? 'Mañana' : 'Tarde' }}</dd>
  </div>
}
```

**3.** Reemplace el comentario `<!-- LICENCIA-ELECTORAL: validación -->` por:

```html
@if (request?.electoralValidation; as check) {
  <div>
    <h3 class="ah-label"><i class="fa-solid fa-id-card" aria-hidden="true"></i> Validación del certificado</h3>
    <div class="ah-check">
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
  </div>
}
```

## Paso 5. Ventana de rechazar y devolver

### 5.1 `action-modal/action-modal.component.html`

```html
@if (isOpen()) {
  <div class="ap-backdrop" (click)="cerrar()"></div>

  <section class="ap-dialog" role="dialog" aria-modal="true" aria-labelledby="am-title">
    <header class="ap-dialog__head">
      <span class="ap-dialog__icon"><i class="fa-solid fa-pen-to-square" aria-hidden="true"></i></span>
      <div class="ap-dialog__heading">
        <span class="ap-dialog__eyebrow">Agrega una observación antes de confirmar</span>
        <h2 id="am-title" class="ap-dialog__title">{{ title }}</h2>
      </div>
      <button type="button" class="ap-dialog__close" (click)="cerrar()" aria-label="Cerrar">
        <i class="fa-solid fa-xmark" aria-hidden="true"></i>
      </button>
    </header>

    <div class="ap-dialog__body">
      <label class="am-field">
        <span>Observaciones</span>
        <textarea [(ngModel)]="comments" rows="4" placeholder="Escribe tus observaciones aquí..."></textarea>
      </label>
    </div>

    <footer class="ap-dialog__foot">
      <button type="button" class="ap-btn" (click)="cerrar()">Cancelar</button>
      <button type="button" class="ap-btn ap-btn--gold" (click)="confirm()">
        <i class="fa-solid fa-check" aria-hidden="true"></i> Confirmar
      </button>
    </footer>
  </section>
}
```

### 5.2 `action-modal/action-modal.component.scss`

```scss
@use '../ui/approver-ui' as ap;

:host {
  @include ap.host;
}

@include ap.dialog(30rem);
@include ap.buttons;

.am-field {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin: 0;
  font-size: 0.8rem;
  font-weight: 700;

  textarea {
    @include ap.input;
    min-height: 7rem;
    padding: 0.75rem 0.9rem;
    font-weight: 400;
    resize: vertical;
  }
}
```

## Paso 6. Probar

```powershell
ng build --configuration development
ng serve
```

En `/approvers`:

1. El banner saluda con Joy y muestra cuántas pendientes hay y de cuántas personas.
2. Cada pastilla de estado consulta y marca la elegida.
3. Buscar por nombre y por fechas filtra; **Limpiar** vuelve a la lista completa.
4. El botón **⋯** de cada fila muestra las opciones. Se cierra al elegir una, al hacer clic afuera, al desplazar la página o con Esc.
5. **Ver detalle** abre la solicitud y los adjuntos se abren en otra pestaña. **Aprobar**, **Rechazar** y, en Cesantías, **Devolver** actualizan la lista. Si la solicitud ya no está pendiente, el menú solo ofrece lo que aplica.
6. **Delegar aprobación** carga los usuarios, marca los ya delegados y guarda.
7. **Reporte** descarga el Excel.
8. Con un usuario sin rol de C&B no aparece **Dashboard C&B**.
9. En celular la tabla se desplaza hacia los lados y Joy se oculta del banner.

## Opcional: dos errores que ya existían

No son de estilos. Si quiere corregirlos, es una línea cada uno.

### A. La delegación queda un día antes

`new Date('2026-11-30')` se interpreta en UTC y en Colombia resulta 29 de noviembre. Por eso, elegir hoy muestra error y cualquier otra fecha se guarda con un día menos.

En `approver-change/approver-change.component.ts`, método `delegar`:

```ts
// antes
const fechaMaximaDate = new Date(this.fechaMaxima);
// después
const fechaMaximaDate = new Date(`${this.fechaMaxima}T00:00:00`);
```

### B. El filtro "Hasta" deja por fuera ese día

Se envía la fecha a las 00:00 y el API compara `CreatedDate <= endDate`, tanto en la lista como en el reporte.

En `approver-table/approver-table.component.ts`, método `buildFiltersPayload`:

```ts
// antes
payload.endDate = this.filtroFechaFin();
// después
payload.endDate = this.endOfDay(this.filtroFechaFin()!);
```

> Otro detalle: en "Delegar aprobaciones", el botón **Cancelar** solo desmarca los usuarios y no cierra la ventana. Se dejó igual.
