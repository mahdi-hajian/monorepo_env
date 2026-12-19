# Backend API snapshot (updated 2026-12-19)

Repo: `LAP.DataModel` @ `origin/master` (`3f53b6d`).

Relevant merges since the previous snapshot (`ab6d1d6` / PR 53627):

- `c41de28` Merged PR **53727**: اضافه کردن نام به اتصال
- `c00e353` Merged PR **53752**: Use ASP.NET Core camelCase JSON for controllers
- `3cc759d` Merged PR **53736**: جدا کردن api mapping — **مسیر منابع از `bdmp/sources` به `sources` عوض شد**
- `3f53b6d` Merged PR **53798**: افزودن زیرساخت شی اتصال به DM — `GET connection-objects` از ObjectFramework خوانده می‌شود

Gateway FE: `/gateway/MSSE.DM/api/v1/...`

---

## Controllers (MicroService.DM.Service, v1)

### 1. `ConnectionObjectController` — route `api/v1/connection-objects`

| Endpoint | Auth | Status | Behavior |
|---|---|---|---|
| `GET /api/v1/connection-objects` | **[Authorize]** | **REAL (ObjectFramework)** | لیست Connection Objectهای قابل‌دسترسی کاربر؛ فیلدهای پاسخ: `id`, `name`, `server`, `port` |

Response: `IReadOnlyList<ConnectionObjectResponse>`.

**مصرف FE (زیرمجموعهٔ ۰۴ / `TECSDM-161357` همین استوری):** `ConnectionListPortService.loadConnections()` ← map به `ConnectionOption { id, name }`.

مسیر: `MicroService.DM.Service/Controllers/v1/ConnectionObjects/ConnectionObjectController.cs`

---

### 2. `BdmpSourcesController` — route `api/v1/sources`

| Endpoint | Auth | Status | Behavior |
|---|---|---|---|
| `POST /api/v1/sources` | **[Authorize]** | **REAL** | `GetSourcesAsync` → `WarehouseRetrieveOrchestrator` همهٔ warehouseهای اتصال کانفیگ‌شده را لود می‌کند (بدنهٔ `Connections` روی master فعلاً برای فیلتر سخت استفاده نمی‌شود) |
| `POST /api/v1/sources/v1-mappings` | **[Authorize]** | **REAL** (conversion) | نگاشت ذخیره‌شدهٔ Gen2 → Gen1 per warehouse; unknown ids حذف می‌شوند |

#### `POST /api/v1/sources` — GetSources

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

#### `POST /api/v1/sources/v1-mappings`

Body: `{ "warehouseIds": [88, 999] }` — numeric `WarehouseLongId`.  
Doc: `…/Controllers/v1/Sources/bdmp-source-v1-mapping.md`  
**خارج از scope سیم‌کشی مودال اتصال/منبع/ستون** (نگاشت Gen1؛ در صورت نیاز persistence جدا).

---

### 3. Mapping / data-model split (PR 53736) — خارج از سیم‌کشی ۰۴

| Endpoint | Auth | وضعیت |
|---|---|---|
| `GET /api/v1/data-model` | **[Authorize]** | خواندن مدل داده |
| `PATCH /api/v1/data-model` | **[Authorize]** | اعمال تغییر روی مدل داده |
| `GET /api/v1/mapping-definition` | **[Authorize]** | خواندن mappingDefinition |
| `PUT /api/v1/mapping-definition` | **[Authorize]** | جایگزینی کامل mappingDefinition |
| `POST /api/v1/ontology-object-models/migrate-bdmp-mappings` | **[Authorize]** | مهاجرت نگاشت BDMP |

**توجه:** سیم‌کشی read/update برای persistence مدل خارج از این استوری است (`mappingDefinition` محلی). در **زیرمجموعهٔ ۰۴ همین استوری (`TECSDM-161357`)** فقط **ConnectionListPort** به APIهای اتصال/منبع وصل می‌شود.

---

## Removed / superseded

- `GET /api/v1/bdmp/warehouses` (`BdmpWarehousesController`) — **حذف‌شده در PR 53627**؛ جایگزین: `POST /api/v1/sources`.
- `POST /api/v1/bdmp/sources` و `POST /api/v1/bdmp/sources/v1-mappings` — **مسیر عوض‌شده در PR 53736**؛ جایگزین: `POST /api/v1/sources` و `POST /api/v1/sources/v1-mappings`.
- `POST /api/v1/ontology-object-models` retrieve/update/validate ترکیبی — **جداشده در PR 53736** به `data-model` و `mapping-definition`.

---

## Frontend seam (امروز)

`Web/WebUI/dm/app/data-model-design/services/connection-list-port/connection-list-port.service.ts`:

- `loadConnections()` / `loadSources()` / `loadColumns()` به HTTP واقعی وصل شده‌اند
- URL منبع در `dm-api-configs.ts`: `api/v1/sources`

Gateway موجود dm: `date-model-api.ts` / `ServiceBaseIISGateway('MSSE.DM', …)` — الگوی REST جدید را در همان پکیج MSSE.DM اضافه کنید.

---

## Mapping summary (TECSDM-161357)

| Stub method | HTTP | Response field |
|---|---|---|
| `loadConnections()` | `GET …/connection-objects` | list → `ConnectionOption[]` |
| `loadSources(connectionId)` | `POST …/sources` | `connections[].sources` → `SourceOption[]` |
| `loadColumns(warehouseId)` | همان پاسخ GetSources (cache/reuse) | `sources[].columns` where `warehouseLongId` matches |
