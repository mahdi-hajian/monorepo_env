# Backend API snapshot (re-checked after user update)

Repo: `LAP.DataModel` @ origin/master, latest merge: `7de9b5c Merged PR 53381: Add mock API for BDMP source generation-1 mapping (TECSDM-161131)` (fetched this session).

## Controllers (MicroService.DM.Service, v1)

### 1. `OntologyObjectModelController` — route `api/v1/ontology-object-models`

| Endpoint | Auth | Status | Behavior |
|---|---|---|---|
| `POST /api/v1/ontology-object-models` | no | **MOCK** | returns static `s_example` (`OntologyObjectModelExampleFactory.CreateModel()`), ignores request |
| `POST /api/v1/ontology-object-models/update` | no | **MOCK** | returns static example `OntologyObjectModelUpdateResponse`, no persistence |
| `POST /api/v1/ontology-object-models/validate` | **[Authorize]** | **REAL** | `IMappingDefinitionValidationOrchestrator.ValidateAsync` against saved ontology; 200 or validation error |
| `POST /api/v1/ontology-object-models/bdmp-warehouse-conversion` | no | example | converts example mapping → BDMP warehouses |

Requests/responses (contract lib `Microservice.DM.Contract`):

```jsonc
// POST /  body: OntologyObjectModelRequest
{ "ontologyModelConfig": { "CacheModel": true, "LoadElementIcons": false, ... } }

// response: OntologyObjectModel
{ "dataModel": {...}, "mappingDefinition": { "elements": [ ElementMapping... ] } }

// POST /update  body: OntologyObjectModelUpdateRequest
{ "ontologyObjectModel": OntologyObjectModel, "dataModelModification": DataModelModification }
// response: { "ontologyObjectModel": ..., "ontologyModelSaveParameter": ... }
```

### 2. `BdmpWarehousesController` — route `api/v1/bdmp/warehouses`

- `GET /api/v1/bdmp/warehouses?WarehouseIds=...` — **[Authorize]**, REAL loader (`IBdmpWarehouseListLoader`).
- Response `BdmpWarehouseListResponse`: `{ "Objects": [ BdmpWarehouse ], "CustomMetadataList": [...], "Warnings": [...] }`
- `BdmpWarehouse` = `{ id: guid-string, name, warehouseLongId: 88, columns: Column[], createEntityWithNoAttributes, createLinkWithNoAttributes, map: MapStruct? }`

### 3. `BdmpSourcesController` — route `api/v1/bdmp/sources`

- `POST /api/v1/bdmp/sources/v1-mappings` body `{ "warehouseIds": [88, 999] }` — **MOCK** generation-1 map per warehouse (known ids only, in request order). Documented in `Controllers/v1/Sources/bdmp-source-v1-mapping.md`, sample calls in `.http`.
- Mock catalog: warehouse id `88` = "Orders".

## Contract types (new lib `Microservice.DM.Contract`)

- `OntologyObjectModel { dataModel, mappingDefinition }`
- `MappingDefinition { elements: ElementMapping[] }` — `ElementKind: "entity" | "link"`
- Bindings: `EntityBinding`, `LinkBinding` with `bindingGuid`, `name`, `position: PointV2?` (`X`,`Y`), `bindingOptions { createWithoutAttributes }`, `sourceDetails` (polymorphic, discriminator `sourceKind: "bdmp"` → `BdmpWarehouseDetails { connectionId: guid, warehouseId: long }`), `conditions[]` (`conditionKind: "regex"` → `RegexCondition`), `attributes[]` (`AttributeBinding { attributeGuid, columnId, isKey? }`), link adds `firstNode`/`secondNode` (`BindingDerivedNode { linkNodeKind: "bindingDerived", bindingGuid }`).
- Identifiers: `ConnectionId`, `WarehouseId`, `ColumnId`, `BindingGuid`, `AttributeGuid`, `ElementGuid`.

## Frontend status

- `Web/WebUI` has **no** client for any of these endpoints yet (grep for `ontology-object-models`, `bdmp/sources`, `bdmp/warehouses` in `*.ts` → only unrelated bdmp route specs).
- dm data-model API entry is still `app/data-model-design/services/date-model-api.ts` (`ServiceBaseIISGateway('MSSE.DM', ...)`) with `UpdateDataModel` — mappingDefinition not in dm wire models (`app/models/data-model/`).
- Gateway pattern for REST in this workspace: `/gateway/<MSSE package>/api/v1/...` (e.g. `MSSE.DFB`).

## Implication for pipeline

- Q1 answered "yes API active" by user, but reality: **read/update = mock, validate = real**. Frontend should be built against the contract above; persistence wired by backend later — confirm with user (this is the local-state-vs-API decision).
- Q2 (connection store): new candidate found — `GET /api/v1/bdmp/warehouses` gives warehouses (with `warehouseLongId`), but nothing lists **connections**; `connectionId` must come from somewhere else (existing `RetrieveWritableConnectionList` in `dia-core/api-database` or BDMP file-manager connection configs).