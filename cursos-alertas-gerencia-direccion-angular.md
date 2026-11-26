# Guía Angular: copia a gerencia y dirección en las alertas de cursos

> Primero aplica la guía del API: [cursos-alertas-gerencia-direccion-api.md](cursos-alertas-gerencia-direccion-api.md).
> Rutas relativas a `src/app/features/course-alerts`. Nada de este código está compilado ni probado.

El API ya recibe y guarda `management` y `direction`, así que el formulario y el servicio no cambian: solo se quitan los avisos de "Pronto" y se explica a quién se envía.

## 1. `presentation/alert-recipients/alert-recipients.component.html`

Reemplaza las dos casillas de gerencia y dirección y el párrafo `ar__note`:

```html
<div class="form-check">
  <input class="form-check-input" type="checkbox" [id]="idPrefix() + '-management'" formControlName="management" />
  <label class="form-check-label" [for]="idPrefix() + '-management'">
    {{ mode() === 'copy' ? 'Su gerencia' : 'Gerencia' }}
    <span class="ar__hint">
      {{ mode() === 'copy'
        ? 'Todas las personas de la misma gerencia.'
        : 'Cada persona de la gerencia recibe solo los datos de su gerencia.' }}
    </span>
  </label>
</div>

<div class="form-check">
  <input class="form-check-input" type="checkbox" [id]="idPrefix() + '-direction'" formControlName="direction" />
  <label class="form-check-label" [for]="idPrefix() + '-direction'">
    {{ mode() === 'copy' ? 'Su dirección' : 'Dirección' }}
    <span class="ar__hint">
      {{ mode() === 'copy'
        ? 'Todas las personas de la misma dirección.'
        : 'Cada persona de la dirección recibe solo los datos de su dirección.' }}
    </span>
  </label>
</div>
```

Después del `</div>` que cierra `ar__checks`:

```html
@if (group().controls.management.value || group().controls.direction.value) {
  <p class="ar__note" role="status">
    <i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i>
    {{ mode() === 'copy'
      ? 'Puede ser mucha gente: se copia en cada correo. Si supera el máximo permitido, el correo sale sin esta copia.'
      : 'Puede ser mucha gente: cada persona recibe su propio correo.' }}
  </p>
}
```

## 2. `alert-recipients.component.scss`

Borra el bloque `.ar__soon { ... }` (ya no se usa).

## 3. `domain/course-alerts.model.ts`

Cambia los comentarios de `AlertRecipients`:

```ts
/** Las personas de la gerencia (en el reporte: cada una recibe los datos de su gerencia). */
management: boolean;
/** Las personas de la dirección (en el reporte: cada una recibe los datos de su dirección). */
direction: boolean;
```

## 4. `presentation/course-alerts-course-page/course-alerts-course.page.html`

En el envío manual, reemplaza el texto del párrafo bajo "Incluir los destinatarios configurados del curso":

```html
<p class="cap__meta mt-0 mb-2">
  Para el reporte son sus destinatarios. En recordatorio y urgente, cada persona pendiente lleva siempre las copias configuradas de ese tipo.
</p>
```

## 5. Verificación

1. `ng build`.
2. En la configuración general y en la de un curso no aparece "Pronto".
3. Al marcar gerencia o dirección aparece el aviso, con texto distinto en copias y en reporte.
4. Guarda, recarga y confirma que las casillas siguen marcadas.
5. El resumen del curso sigue mostrando "copia a su líder, gerencia, dirección".
