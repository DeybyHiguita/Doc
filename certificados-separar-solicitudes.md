# Guía: separar certificados de solicitudes y ocultar historial

Aplica con la pantalla actual o con la del rediseño. Nada de este código está compilado ni probado.

## 1. Cómo se diferencian

Todo se guarda en la misma tabla, `requests`. La diferencia la da el tipo, en `request_types`:

| `name` | `type` | Pantalla | Historial |
|---|---|---|---|
| Cumpleaños, Permiso, Licencia, Día de la Familia | `common` | Solicitudes | Sí |
| Cesantias | `certificate` | Certificados | Sí |
| Certificado Laboral | `certificate` | Certificados | **No** |
| Certificado de Ingresos y Retenciones | `certificate` | Certificados | **No** |

- **Al crear:** el formulario de solicitudes envía `type: 'common'` y el de certificados `type: 'certificate'`. Con `type` + `name` el API busca el tipo.
- **Al listar:** `GetRequestsByUserEmailAsync(email, isCertificate)` trae lo que **no** es `common` si es `true`, y solo `common` si es `false`.

**El error:** los dos controladores envían `false`.

## 2. API: `WebApp/Controllers/CertificateController.cs`

En `GetRequestsByUserEmail`:

```csharp
var requests = await _requestService.GetRequestsByUserEmailAsync(dto.Email, true);
```

`RequestController` **se queda en `false`**.

## 3. Revisa los datos

```sql
SELECT name, type, active
FROM dbo.request_types
ORDER BY type, name;
```

Cada fila debe tener el `type` de la tabla de la sección 1. Un certificado marcado como `common` saldría en Solicitudes.

## 4. Angular: sin historial para laboral e ingresos y retenciones

Rutas relativas a `src/app/features/certificates`.

### 4.1 `domain/certificates.ts`

Agrega el import y la función:

```ts
import { ConstanValues } from '@shared/common/constant-values';

/** El laboral y el de ingresos y retenciones se aprueban solos y llegan al correo: sin historial. */
export function hasCertificateHistory(type: string): boolean {
  return type !== ConstanValues.EmploymentRequestName
    && type !== ConstanValues.IncomeWithholdingRequestName;
}
```

### 4.2 Tabla actual

> Si ya pusiste la tabla del rediseño, salta este paso: la guía de rediseño ya usa `hasCertificateHistory`.

En `presentation/certificate-table/certificate-table.component.ts`:

```ts
import { Certificate, hasCertificateHistory } from '@features/certificates/domain/certificates';
```

y dentro de la clase:

```ts
readonly hasHistory = hasCertificateHistory;
```

En `certificate-table.component.html`, reemplaza el bloque `@if (certificate.tipo === incomeWithholdingType) { … } @else { … }` **y el botón "Ver historial" que está debajo** (está repetido) por:

```html
@if (certificate.tipo === incomeWithholdingType) {
  <span class="sent-to-email" title="Enviado a tu correo corporativo">
    <i class="fa-solid fa-envelope-circle-check" aria-hidden="true"></i> Enviado a tu correo
  </span>
}
@if (hasHistory(certificate.tipo)) {
  <button class="btn btn-sm btn-yellow" title="Ver historial" (click)="openHistoryModal(certificate)">
    <i class="fa-solid fa-eye"></i>
  </button>
}
```

El laboral aprobado conserva su botón de descarga.

### 4.3 `presentation/certificate-page/certificate-page.component.ts`

Al abrir desde una notificación tampoco se debe mostrar el historial.

```ts
import { Certificate, hasCertificateHistory } from '@features/certificates/domain/certificates';
```

En `handleHistoryDeepLink`, cambia la condición:

```ts
if (match && hasCertificateHistory(match.type)) {
  this.openCertificateHistory(this.mapRequestToCertificate(match));
}
```

## 5. Opcional: bloquear también en el API

El API ya niega el historial del de ingresos y retenciones. Para negar el del laboral, en `RequestService.GetRequestHistoryAsync` reemplaza la primera consulta y su `if`:

```csharp
// El laboral y el de ingresos y retenciones se aprueban solos: no muestran historial.
var hasNoHistory = await _transactionHelper.ExecuteQueryAsync<bool>(async unitOfWork =>
    await unitOfWork.Repository<Request>().AnyAsync(r =>
        r.Id == requestId
        && (r.RequestType.Name == ConstantsValues.CertificateRequestTypeLabor
            || r.RequestType.Name == ConstantsValues.CertificateRequestTypeIncomeWithholding)));

if (hasNoHistory == true)
{
    return ResponseDtoHelper.CreateErrorResponseDto<List<RequestHistoryResponseDto>>("Este certificado no tiene historial.");
}
```

El historial se sigue **guardando** en `request_history`; solo deja de mostrarse. Si hay una prueba que compare el mensaje anterior, ajústala.

## 6. Verificación

1. `/certificates`: solo Cesantías, Certificado Laboral e Ingresos y Retenciones.
2. `/requests`: ningún certificado.
3. Laboral e ingresos y retenciones sin "Ver historial"; cesantías con uno solo.
4. El laboral aprobado se sigue descargando.
5. Abre la notificación de un laboral: lleva a Certificados sin abrir el historial.
