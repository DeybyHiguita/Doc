# Guía: años disponibles del certificado de ingresos y retenciones (API + Angular)

La pantalla de certificados deja de calcular los años por su cuenta y los consulta en el Data Lake a través de nuestro API.

```text
Angular  →  GET /api/Certificate/income-withholding/available-years
API      →  busca el documento del usuario autenticado (User.UserCode)
API      →  POST /api/v1/consumers/click/income-withholding-certificates/available-years
            { "documentType": "CC", "documentNumber": "900000001" }
Data Lake→  { "taxYears": [2025, 2024, 2023] }
```

El navegador no envía el documento: así nadie puede consultar los años de otra persona.

## Antes de empezar

- Haga un commit.
- **Confirme con el equipo del Data Lake que `User.UserCode` es la cédula.** "Mis Datos" guarda allí el documento, y por eso se envía como `documentNumber`. Ojo: la generación actual del certificado envía ese mismo valor como `employeeCode`.
- El tipo de documento va fijo en `CC`, porque la tabla `User` no lo guarda. Un usuario con cédula de extranjería necesitaría ese dato.
- Si `DataLakeController` no compila por `GetTemplate` (`dataLakeFileClient`), corríjalo primero con la guía `datalake-plantillas-descarga.md`.

# Parte A: API

## 1. Nuevo: `DOCCB.Application/Features/DataLake/Application/DTOs/DataLakeAvailableTaxYearsDtos.cs`

```csharp
namespace DOCCB.Application.Features.DataLake.Application.DTOs;

/// <summary>Cuerpo que recibe el Data Lake para consultar los años disponibles.</summary>
public sealed record DataLakeAvailableTaxYearsRequestDto(
    string DocumentType,
    string DocumentNumber);

/// <summary>Respuesta del Data Lake: { "taxYears": [2025, 2024, 2023] }.</summary>
public sealed record DataLakeAvailableTaxYearsDto(
    IReadOnlyList<int> TaxYears);
```

## 2. `DOCCB.Application/Features/DataLake/Application/Interfaces/IDataLakeEmployeeClient.cs`

Agregue este método al final de la interfaz:

```csharp
    Task<DataLakeAvailableTaxYearsDto> GetIncomeWithholdingAvailableYearsAsync(
        string documentType,
        string documentNumber,
        CancellationToken cancellationToken = default);
```

## 3. `DOCCB.Infraestructure/Features/DataLake/Services/DataLakeEmployeeClient.cs`

**3.1** El cliente solo sabía hacer GET. Reemplace estas líneas (inicio de `GetRequiredAsync`):

```csharp
    private async Task<T> GetRequiredAsync<T>(string path, CancellationToken cancellationToken)
    {
        using var request = new HttpRequestMessage(HttpMethod.Get, path);
```

por estas (el resto del método queda igual):

```csharp
    private Task<T> GetRequiredAsync<T>(string path, CancellationToken cancellationToken) =>
        SendRequiredAsync<T>(new HttpRequestMessage(HttpMethod.Get, path), cancellationToken);

    private async Task<T> SendRequiredAsync<T>(HttpRequestMessage message, CancellationToken cancellationToken)
    {
        using var request = message;
```

**3.2** Agregue el método público justo encima de `private Task<T> GetRequiredAsync`:

```csharp
    public Task<DataLakeAvailableTaxYearsDto> GetIncomeWithholdingAvailableYearsAsync(
        string documentType,
        string documentNumber,
        CancellationToken cancellationToken = default) =>
        SendRequiredAsync<DataLakeAvailableTaxYearsDto>(
            new HttpRequestMessage(
                HttpMethod.Post,
                "api/v1/consumers/click/income-withholding-certificates/available-years")
            {
                Content = JsonContent.Create(
                    new DataLakeAvailableTaxYearsRequestDto(documentType, documentNumber))
            },
            cancellationToken);
```

## 4. `DOCCB.Application/Features/Requests/Application/Services/IncomeWithholdingCertificateGenerationFactory.cs`

Cambie `private` por `internal` para reutilizar la misma regla de años:

```csharp
internal const int MaxYearsBack = 5;
```

## 5. Nuevo: `DOCCB.Application/Features/Requests/Application/Interfaces/IIncomeWithholdingAvailableYearsService.cs`

```csharp
using DOCCB.Application.Features.Common.Application.DTOs;

namespace DOCCB.Application.Features.Requests.Application.Interfaces
{
    public interface IIncomeWithholdingAvailableYearsService
    {
        /// <summary>Años gravables que la persona puede certificar, del más reciente al más antiguo.</summary>
        Task<ResponseDto<List<int>>> GetAvailableYearsAsync(
            string userEmail,
            CancellationToken cancellationToken = default);
    }
}
```

## 6. Nuevo: `DOCCB.Application/Features/Requests/Application/Services/IncomeWithholdingAvailableYearsService.cs`

Solo devuelve años que sí se pueden certificar (cerrados y de máximo 5 años atrás).

```csharp
using System.Net;
using DOCCB.Application.Features.Common.Application.DTOs;
using DOCCB.Application.Features.Common.Application.Helpers;
using DOCCB.Application.Features.Common.Application.Interfaces;
using DOCCB.Application.Features.DataLake.Application.DTOs;
using DOCCB.Application.Features.DataLake.Application.Exceptions;
using DOCCB.Application.Features.DataLake.Application.Interfaces;
using DOCCB.Application.Features.Requests.Application.Constants;
using DOCCB.Application.Features.Requests.Application.Interfaces;
using DOCCB.Domain.Entities;
using Microsoft.Extensions.Logging;

namespace DOCCB.Application.Features.Requests.Application.Services
{
    /// <summary>
    /// Consulta en el maestro (Data Lake) los años gravables que la persona tiene
    /// disponibles para el certificado de ingresos y retenciones.
    /// </summary>
    public class IncomeWithholdingAvailableYearsService(
        ITransactionExecutorHelper transactionHelper,
        IDataLakeEmployeeClient dataLakeEmployeeClient,
        ILogger<IncomeWithholdingAvailableYearsService> logger) : IIncomeWithholdingAvailableYearsService
    {
        /// <summary>El maestro pide tipo y número de documento; la tabla User no guarda el tipo.</summary>
        private const string DocumentType = "CC";

        private readonly ITransactionExecutorHelper _transactionHelper = transactionHelper;
        private readonly IDataLakeEmployeeClient _dataLakeEmployeeClient = dataLakeEmployeeClient;
        private readonly ILogger<IncomeWithholdingAvailableYearsService> _logger = logger;

        public async Task<ResponseDto<List<int>>> GetAvailableYearsAsync(
            string userEmail,
            CancellationToken cancellationToken = default)
        {
            // El documento sale de nuestra base con el correo autenticado: nunca lo envía el cliente.
            var documentNumber = await _transactionHelper.ExecuteQueryAsync<string?>(async unitOfWork =>
                (await unitOfWork.Repository<User>().GetListAsync(
                    u => u.CorportativeEmail == userEmail && u.IsActive,
                    selector: q => q.Select(u => u.UserCode).Take(1)))
                .FirstOrDefault());

            if (string.IsNullOrWhiteSpace(documentNumber))
            {
                return Error(IncomeWithholdingCertificateMessages.UserNotRegistered);
            }

            // Servicio externo, fuera de cualquier transacción.
            DataLakeAvailableTaxYearsDto available;
            try
            {
                available = await _dataLakeEmployeeClient.GetIncomeWithholdingAvailableYearsAsync(
                    DocumentType, documentNumber.Trim(), cancellationToken);
            }
            catch (DataLakeApiException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
            {
                return Error(IncomeWithholdingCertificateMessages.UserNotInMaster);
            }
            catch (Exception ex) when (ex is DataLakeApiException
                or DataLakeConnectionException
                or DataLakeAuthenticationException)
            {
                _logger.LogWarning(ex, "No se pudieron consultar los años del certificado de ingresos y retenciones.");
                return Error(IncomeWithholdingCertificateMessages.MasterUnavailable);
            }

            var currentYear = DateTime.Today.Year;

            // Mismas reglas que al generar el certificado: año cerrado y dentro del límite.
            var years = (available.TaxYears ?? [])
                .Where(year => year < currentYear
                    && year >= currentYear - IncomeWithholdingCertificateGenerationFactory.MaxYearsBack)
                .Distinct()
                .OrderByDescending(year => year)
                .ToList();

            return ResponseDtoHelper.CreateSuccessResponseDto(years);
        }

        private static ResponseDto<List<int>> Error(string message) =>
            ResponseDtoHelper.CreateErrorResponseDto<List<int>>(message);
    }
}
```

## 7. `DOCCB.Application/ApplicationServiceRegistration.cs`

Debajo de `services.AddScoped<IPayrollTaxSummaryService, DataLakePayrollTaxSummaryService>();`:

```csharp
            services.AddScoped<IIncomeWithholdingAvailableYearsService, IncomeWithholdingAvailableYearsService>();
```

## 8. `WebApp/Controllers/CertificateController.cs`

**8.1** Reemplace el campo `_configuration` y el constructor por:

```csharp
        private readonly IConfiguration _configuration;
        private readonly IIncomeWithholdingAvailableYearsService _availableYearsService;

        public CertificateController(
            IRequestService requestService,
            ICesantiasCertificateGenerationService cesantiasService,
            ILaborCertificateGenerationService laborCertificateGenerationService,
            IConfiguration configuration,
            IIncomeWithholdingAvailableYearsService availableYearsService)
        {
            _requestService = requestService;
            _cesantiasService = cesantiasService;
            _laborCertificateGenerationService = laborCertificateGenerationService;
            _configuration = configuration;
            _availableYearsService = availableYearsService;
        }
```

**8.2** Agregue la acción justo encima de `[HttpPost("user/requests-by-email")]`:

```csharp
        /// <summary>
        /// Años gravables que el usuario autenticado tiene disponibles para el certificado de ingresos y retenciones.
        /// </summary>
        [HttpGet("income-withholding/available-years")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status401Unauthorized)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        public async Task<IActionResult> GetIncomeWithholdingAvailableYears(CancellationToken cancellationToken)
        {
            try
            {
                var authenticatedUserInfo = MicrosoftUserAuthenticatorHelper.GetAuthenticatedUserInfo(User);

                if (string.IsNullOrEmpty(authenticatedUserInfo.Email))
                {
                    return Unauthorized(new { message = ApiResponseConstants.NotAuthenticatedUserMessage });
                }

                var result = await _availableYearsService.GetAvailableYearsAsync(
                    authenticatedUserInfo.Email, cancellationToken);
                return Ok(result);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(new { message = "Error de validación al consultar los años disponibles", error = ex.Message });
            }
            catch (UnauthorizedAccessException)
            {
                return Unauthorized(new { message = ApiResponseConstants.UnauthorizedUserMessage });
            }
            catch (Exception)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Error al consultar los años disponibles" });
            }
        }
```

## 9. Pruebas

**9.1 Obligatorio** (si no, el proyecto de pruebas no compila). En `DOCCB.Infraestructure.Tests/Features/IncomeWithholding/DataLakeIncomeWithholdingTests.cs`, dentro de `FakeDataLakeClient`:

```csharp
        public Task<DataLakeAvailableTaxYearsDto> GetIncomeWithholdingAvailableYearsAsync(string documentType, string documentNumber, CancellationToken cancellationToken = default) => throw new NotSupportedException();
```

**9.2** En `DOCCB.Infraestructure.Tests/Features/DataLake/DataLakeEmployeeClientTests.cs`, encima de `private const string EmploymentCertificateJson`:

```csharp
    [Fact]
    public async Task GetIncomeWithholdingAvailableYearsAsync_PostsTheDocumentAndReadsTheYears()
    {
        HttpMethod? method = null;
        string? path = null;
        string? token = null;
        string? body = null;
        var handler = new StubHttpMessageHandler(request =>
        {
            method = request.Method;
            path = request.RequestUri?.PathAndQuery;
            token = request.Headers.Authorization?.Parameter;
            body = request.Content!.ReadAsStringAsync().GetAwaiter().GetResult();
            return JsonResponse("""{"taxYears":[2025,2024,2023]}""");
        });
        var client = CreateClient(handler);

        var result = await client.GetIncomeWithholdingAvailableYearsAsync("CC", "900000001");

        Assert.Equal(HttpMethod.Post, method);
        Assert.Equal("/api/v1/consumers/click/income-withholding-certificates/available-years", path);
        Assert.Equal("test-token", token);
        Assert.Equal("""{"documentType":"CC","documentNumber":"900000001"}""", body);
        Assert.Equal(new[] { 2025, 2024, 2023 }, result.TaxYears);
    }
```

```powershell
dotnet build
dotnet test
```

Respuesta de nuestro API:

```json
{ "response": [2025, 2024, 2023], "hasError": false, "errors": [] }
```

# Parte B: Angular

Todas las rutas parten de `src/app/features/certificates/`.

## 10. `infraestructure/certificate.service.ts`

Encima de `async deleteRequest(...)`:

```ts
  async getIncomeWithholdingYears(): Promise<Observable<ResponseDto<number[]>>> {
    const url = `${this.apiUrl}/income-withholding/available-years`;
    const token = await this.authService.getAccessToken(environment.api.apiScopes);
    const headers = new HttpHeaders({ Authorization: `Bearer ${token}` });
    return this.http.get<ResponseDto<number[]>>(url, { headers })
      .pipe(
        catchError((error: HttpErrorResponse) =>
          this.errorHandler.handleHttpError(error, 'consultar los años disponibles')
        )
      );
  }
```

## 11. `application/certificate.fecade.ts`

Encima de `async getRequestHistory(...)`:

```ts
    async getIncomeWithholdingYears(): Promise<Observable<ResponseDto<number[]>>> {
        return await this.certificateService.getIncomeWithholdingYears();
    }
```

## 12. `presentation/certification-form/certification-form.component.ts`

**12.1** El import de `certificates` queda así:

```ts
import { Certificate } from '@features/certificates/domain/certificates';
```

**12.2** Reemplace `readonly taxYears = incomeWithholdingYears();` por:

```ts
  readonly taxYears = signal<number[]>([]);
  readonly taxYearsStatus = signal<'idle' | 'loading' | 'ready' | 'error'>('idle');
  readonly taxYearsError = signal<string>('');
```

**12.3** En `registerTypeEffect`, debajo de la línea `const isIncomeWithholding = ...`:

```ts
    if (isIncomeWithholding) {
      void this.loadTaxYears();
    }
```

**12.4** Encima de `private async transformToRequest()`:

```ts
  /** Años disponibles en el Data Lake. Se consultan una vez, al elegir el certificado. */
  async loadTaxYears(): Promise<void> {
    if (this.taxYearsStatus() === 'loading' || this.taxYearsStatus() === 'ready') {
      return;
    }

    this.taxYearsStatus.set('loading');

    try {
      const request = await this.fecade.getIncomeWithholdingYears();

      request.subscribe({
        next: result => {
          if (result.hasError) {
            this.showTaxYearsError(result.errors?.join(', '));
            return;
          }

          this.taxYears.set(result.response ?? []);
          this.taxYearsStatus.set('ready');
        },
        error: () => this.showTaxYearsError(),
      });
    } catch {
      this.showTaxYearsError();
    }
  }

  private showTaxYearsError(message?: string): void {
    this.taxYearsError.set(message || 'No pudimos consultar tus años disponibles.');
    this.taxYearsStatus.set('error');
  }
```

## 13. `presentation/certification-form/certification-form.component.html`

Reemplace todo el `<div class="col-md-6">` que contiene el `<select id="taxYear">` (si ya aplicó el rediseño, es el mismo bloque):

```html
          <div class="col-md-6">
            <label for="taxYear" class="form-label">Año gravable</label>
            <div class="field-wrap">
              <select id="taxYear" class="form-select" formControlName="taxYear"
                [attr.aria-busy]="taxYearsStatus() === 'loading'"
                [class.is-invalid]="form.get('taxYear')?.invalid && form.get('taxYear')?.touched">
                <option [ngValue]="null">{{ taxYearsStatus() === 'loading' ? 'Consultando años…' : 'Seleccione' }}</option>
                @for (year of taxYears(); track year) {
                <option [ngValue]="year">{{ year }}</option>
                }
              </select>
              <i class="fa-solid fa-circle-exclamation field-icon-error" aria-hidden="true"></i>
            </div>
            @if (taxYearsStatus() === 'error') {
            <div class="field-error" role="alert">
              {{ taxYearsError() }}
              <button type="button" class="btn btn-link btn-sm p-0 align-baseline" (click)="loadTaxYears()">
                Reintentar
              </button>
            </div>
            } @else if (taxYearsStatus() === 'ready' && taxYears().length === 0) {
            <div class="field-error" role="status">No tienes años disponibles para este certificado.</div>
            } @else if (form.get('taxYear')?.invalid && form.get('taxYear')?.touched) {
            <div class="field-error">Selecciona el año gravable.</div>
            }
          </div>
```

## 14. `domain/certificates.ts`

Borre la función `incomeWithholdingYears`; ya nadie la usa.

```powershell
ng build --configuration development
ng serve
```

## 15. Probar

Con `DataLakeApi:Enabled` en `true`:

1. En Swagger, `GET /api/Certificate/income-withholding/available-years` devuelve los años del usuario.
2. En **Nuevo Certificado**, al elegir Ingresos y Retenciones aparece "Consultando años…" y luego la lista.
3. Elija un año y solicite: el certificado se genera como antes.

| Situación | Lo que ve la persona |
|---|---|
| Sin documento en "Mis Datos" | Mensaje para ingresar su información |
| El Data Lake responde 404 | "No encontramos tu información en el maestro de empleados." |
| El Data Lake falla o no entrega token | "El maestro de empleados no está disponible…" y **Reintentar** |
| Sin años disponibles | "No tienes años disponibles para este certificado." |

> Cada año que ofrezca la lista debe tener sus topes en `IncomeWithholdingCertificate:ThresholdsByYear`. Si falta, al solicitar sale "No hay topes UVT configurados".
