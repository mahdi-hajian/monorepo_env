# Backend API snapshot (updated 2026-12-15)

Repo: `LAP.DataModel` @ `origin/master`.

Relevant merges:

- `ab6d1d6` Merged PR **53627**: اضافه کردن دریافت اتصال و منبع — `ConnectionObjectController` + `POST /bdmp/sources` (`GetSourcesAsync`); **حذف** `BdmpWarehousesController`
- `7318fa8` Merged PR **53544**: پیاده‌سازی اصلی `GetSourceV1MappingsAsync`
- `7de9b5c` Merged PR **53381**: mock اولیه BDMP source generation-1 mapping (TECSDM-161131)

Gateway FE: `/gateway/MSSE.DM/api/v1/...`

---

## Controllers (MicroService.DM.Service, v1)

### 1. `ConnectionObjectController` — route `api/v1/connection-objects`

| Endpoint | Auth | Status | Behavior |
|---|---|---|---|
| `GET /api/v1/connection-objects` | **[Authorize]** | **REAL (config)** | یک اتصال از `BdmpOptions` (`ConnectionId` + `Server`/`Port` از `BaseUrl`) |

Response: `IReadOnlyList<ConnectionObjectModel>` — حداقل فیلدهای مفید برای UI: `Id`, `Server`, `Port` (و بقیه فیلدهای connection object).

**مصرف FE (زیرمجموعهٔ ۰۴ / `TECSDM-161357` همین استوری):** `ConnectionListPortService.loadConnections()` ← map به `ConnectionOption { id, name }` (مثلاً `id = Id`, `name` از Server/Port یا Id).

مسیر: `MicroService.DM.Service/Controllers/v1/ConnectionObjects/ConnectionObjectController.cs`

---

### 2. `BdmpSourcesController` — route `api/v1/bdmp/sources`

| Endpoint | Auth | Status | Behavior |
|---|---|---|---|
| `POST /api/v1/bdmp/sources` | **[Authorize]** | **REAL** | `GetSourcesAsync` → `WarehouseRetrieveOrchestrator` همهٔ warehouseهای اتصال کانفیگ‌شده را لود می‌کند (بدنهٔ `Connections` فعلاً برای فیلتر سخت استفاده نمی‌شود؛ loader با `WarehouseIds == null`) |
| `POST /api/v1/bdmp/sources/v1-mappings` | **[Authorize]** | **REAL** (conversion) | نگاشت ذخیره‌شدهٔ Gen2 → Gen1 per warehouse; unknown ids حذف می‌شوند |

#### `POST /api/v1/bdmp/sources` — GetSources

Request (`SourcesRequest`):

```jsonc
{ "connections": [ { "connectionId": "<guid>", "warehouseIds": ["…"] } ] }
```

Response (`SourcesResponse`):

```jsonc
{
  "connections": [
    {
      "connectionId": "<configured BdmpOptions.ConnectionId>",
      "sources": [
        {
          "id": "<warehouse guid string>",
          "name": "Orders",
          "warehouseLongId": 88,
          "columns": [ /* Column from EventStore contract */ ]
        }
      ]
    }
  ]
}
```

**مصرف FE (زیرمجموعهٔ ۰۴ / `TECSDM-161357` همین استوری):**

| `ConnectionListPort` | منبع داده |
|---|---|
| `loadSources(connectionId)` | `sources[]` همان connection (یا کل پاسخ اگر یک connection کانفیگ است) → `SourceOption { id: warehouseLongId, name }` |
| `loadColumns(warehouseId)` | `columns` همان source با `warehouseLongId === warehouseId` → `IMappingColumn[]` |

مسیرها:

- Controller: `…/Controllers/v1/Sources/BdmpSourcesController.cs`
- Orchestrator: `…/Integrations/Bdmp/Sources/WarehouseRetrieveOrchestrator.cs`
- Adapter: `…/Integrations/Bdmp/Sources/BdmpSourcesResponseAdapter.cs`
- Models: `…/Integrations/Bdmp/Models/v1/Sources/*`

#### `POST /api/v1/bdmp/sources/v1-mappings`

Body: `{ "warehouseIds": [88, 999] }` — numeric `WarehouseLongId`.  
Doc: `…/Controllers/v1/Sources/bdmp-source-v1-mapping.md`  
**خارج از scope سیم‌کشی مودال اتصال/منبع/ستون** (نگاشت Gen1؛ در صورت نیاز persistence جدا).

---

### 3. `OntologyObjectModelController` — route `api/v1/ontology-object-models`

| Endpoint | Auth | Status | Behavior |
|---|---|---|---|
| `POST /api/v1/ontology-object-models` | **[Authorize]** | retrieve orchestrator | خواندن ontology + mappingDefinition |
| `POST /api/v1/ontology-object-models/update` | **[Authorize]** | modification orchestrator | ذخیره |
| `POST /api/v1/ontology-object-models/validate` | **[Authorize]** | **REAL** | validate mapping |
| `POST /…/bdmp-warehouse-conversion` | — | example | تبدیل نمونه |

**توجه:** سیم‌کشی read/update/validate برای persistence مدل خارج از این استوری است (`mappingDefinition` محلی). در **زیرمجموعهٔ ۰۴ همین استوری (`TECSDM-161357`)** فقط **ConnectionListPort** به APIهای اتصال/منبع وصل می‌شود.

---

## Removed / superseded

- `GET /api/v1/bdmp/warehouses` (`BdmpWarehousesController`) — **حذف‌شده در PR 53627**؛ جایگزین: `POST /api/v1/bdmp/sources`.

---

## Frontend seam (امروز)

`Web/WebUI/dm/app/data-model-design/services/connection-list-port/connection-list-port.service.ts`:

- `loadConnections()` / `loadSources()` / `loadColumns()` → فعلاً `of([])` (stub زیرمجموعه‌های ۰۱–۰۳)
- **زیرمجموعهٔ ۰۴ (`TECSDM-161357`):** پیاده‌سازی HTTP روی سه endpoint بالا بدون تغییر قرارداد مودال

Gateway موجود dm: `date-model-api.ts` / `ServiceBaseIISGateway('MSSE.DM', …)` — الگوی REST جدید را در همان پکیج MSSE.DM اضافه کنید.

---

## Mapping summary (TECSDM-161357)

| Stub method | HTTP | Response field |
|---|---|---|
| `loadConnections()` | `GET …/connection-objects` | list → `ConnectionOption[]` |
| `loadSources(connectionId)` | `POST …/bdmp/sources` | `connections[].sources` → `SourceOption[]` |
| `loadColumns(warehouseId)` | همان پاسخ GetSources (cache/reuse) | `sources[].columns` where `warehouseLongId` matches |
