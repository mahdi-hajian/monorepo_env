# نیازمندی API بک‌اند DM برای TECSDM-161198

تاریخ بررسی: ۲۰۲۶-۱۲-۱۹ · منبع: `LAP.DataModel` @ `origin/master` (`3f53b6d`) · Spec: [`spec.md`](spec.md)

این استوری در UI عمدتاً **state محلی** `mappingDefinition` (با `elementKind: "link"`) می‌سازد؛ لیست اتصال/منبع/ستون را از `ConnectionListPort` می‌گیرد که در `TECSDM-161357` سیم‌کشی می‌شود. با این حال برای **تکمیل end-to-end** و هم‌راستایی با قرارداد، این inventory لازم است.

Gateway: `/gateway/MSSE.DM/api/v1/...`

---

## ۱. چه چیزی این استوری مصرف می‌کند؟

| نیاز UI (فاز ۴ / تب نگاشت روابط) | منبع داده ایده‌آل | الان از کجا؟ |
|---|---|---|
| لیست اتصال برای گام ۲ ویزارد | REST اتصال | `ConnectionListPort` ← استوری `160893` / `161357` |
| لیست منبع + ستون‌ها | REST منابع | همان port |
| فیلتر منابع «فقط منابعی که اطلاعات طرفین رابطه را دارند» (نوتیس Confluence) | **فقط FE** | روی لیست `GetSources`، با شمارش ریزنگاشت‌های دو طرف روی همان منبع (state محلی / بعداً از `mappingDefinition` خوانده‌شده) |
| لیست روابط بین دو موجودیت (گام ۱) | مدل دادهٔ محلی | `DataModelDataManagerService` / روابط تب ۲ — **نیازی به API جدا نیست** |
| مشخصه‌های نوع رابطه (گام ۳) | مدل دادهٔ محلی | attributes روی link — **API جدا لازم نیست** |
| ذخیره / بارگذاری `LinkBinding` (`firstNode`/`secondNode`/`bindingDerived`) | `mapping-definition` | state محلی در scope فعلی؛ persistence جدا |
| اعتبارسنجی کلید دو سمت + قوانین لینک | `validate` یا FE | FE در ویزارد؛ بک‌اند `LinkBindingValidator` دارد |
| تبدیل Gen1 برای BDMP (اختیاری این استوری) | `sources/v1-mappings` | موجود؛ FE این استوری فعلاً لازم ندارد |

---

## ۲. APIهای موجود در DM (پیدا شد)

### A. اتصال / منبع / ستون — مالک سیم‌کشی: `TECSDM-161357`

جزئیات کامل: [`../TECSDM-160893/backend-api-snapshot.md`](../TECSDM-160893/backend-api-snapshot.md)

| Endpoint | وضعیت | نکته برای این استوری |
|---|---|---|
| `GET /api/v1/connection-objects` | REAL (ObjectFramework) | لیست Connection Objectهای قابل‌دسترسی؛ فیلدها `id`/`name`/`server`/`port` |
| `POST /api/v1/sources` | REAL | همهٔ warehouseهای اتصال کانفیگ‌شده؛ **بدنهٔ `connections` برای فیلتر واقعی استفاده نمی‌شود** |
| `POST /api/v1/sources/v1-mappings` | REAL | Gen1؛ خارج از scope UI این استوری مگر بعداً |

### B. Data model + mappingDefinition (شامل link)

Controllers: `DataModelController` — `api/v1/data-model` · `MappingDefinitionController` — `api/v1/mapping-definition`

| Endpoint | Auth | وضعیت | ارتباط با تب ۴ |
|---|---|---|---|
| `GET /api/v1/data-model` | Authorize | REAL retrieve | خواندن ontology |
| `PATCH /api/v1/data-model` | Authorize | REAL | اعمال `DataModelModification` |
| `GET /api/v1/mapping-definition` | Authorize | REAL retrieve | `MappingDefinition` شامل entity **و** link از storage |
| `PUT /api/v1/mapping-definition` | Authorize | REAL | جایگزینی کامل `MappingDefinition` بعد از validate در برابر ontology ذخیره‌شده — **پشتیبانی link در قرارداد و validator** |
| `POST /api/v1/ontology-object-models/migrate-bdmp-mappings` | Authorize | REAL | مهاجرت نگاشت BDMP؛ برای FE این استوری لازم نیست |

قرارداد لینک (موجود):

- `Microservice.DM.Contract/.../LinkBinding.cs` → `firstNode` / `secondNode` (`LinkNode` / `BindingDerivedNode`)
- `LinkMapping` / `ElementKind.link`
- تست‌ها و projectorهای BDMP برای link موجودند

---

## ۳. شکاف‌ها — از تیم بک‌اند بخواه

این‌ها یا نیستند، یا برای نیاز UI تب ۴ کافی/درست نیستند:

### ~~Gap 1~~ — فیلتر منابع بر اساس طرفین رابطه → **فرانتی، نه بک‌اند**

نوتیس Confluence و فیلتر لیست منبع در گام ۲ ویزارد با دادهٔ محلی انجام می‌شود؛ از تیم بک‌اند چیزی برای این فیلتر نخواه.

### Gap 2 — احترام به فیلتر `warehouseIds` / `connectionId` در GetSources

**الان:** `WarehouseRetrieveOrchestrator` همیشه `BdmpWarehouseListRequest()` خالی می‌فرستد و `connectionId` را از `BdmpOptions` می‌گذارد؛ ورودی `SourcesRequest.Connections` نادیده گرفته می‌شود.

**درخواست:** اگر محصول چند اتصال یا subset warehouse می‌خواهد، orchestrator باید `WarehouseIds` و connection درخواستی را اعمال کند (یا صریحاً در قرارداد بگوید فقط اتصال کانفیگ پشتیبانی می‌شود).

### Gap 3 — لیست اتصال‌های واقعی (نه فقط config تک‌اتصال)

**الان:** `GET /api/v1/connection-objects` لیست Connection Objectهای قابل‌دسترسی را از ObjectFramework برمی‌گرداند (`id`/`name`/`server`/`port`). GetSources روی master هنوز warehouseهای اتصال کانفیگ‌شده را لود می‌کند.

**نیاز احتمالی UI:** چند اتصال قابل‌نوشتن (قبلاً فرض D2: `RetrieveWritableConnectionList`).

**درخواست:** اگر محصول بیش از یک اتصال BDMP می‌خواهد، GetSources باید همان connection انتخاب‌شده را اعمال کند.

### Gap 4 — نام نمایشی اتصال

**الان:** پاسخ `GET /api/v1/connection-objects` فیلد `name` دارد و FE همان را برای dropdown می‌خواند.

**درخواست:** برای این استوری بسته است مگر محصول label دیگری بخواهد.

### Gap 5 — (اختیاری / مرحله persistence) مستندسازی قرارداد update برای فقط-mapping بدون DataModelModification کامل

**الان:** `PUT /api/v1/mapping-definition` برای ذخیرهٔ نگاشت جدا شده است.

**نیاز احتمالی FE:** ذخیرهٔ فقط نگاشت روابط بدون تغییر ontology.

**درخواست:** persistence این استوری هنوز خارج از scope است؛ قرارداد `PUT mapping-definition` را در زمان سیم‌کشی ذخیره مصرف کنید.

### Gap 6 — (غیرمسدودکننده این استوری) فیلتر GetSources نسبت به «وجود ستون سازگار با مشخصه‌های رابطه»

لازم نیست API جدا؛ FE با `columns` + type-compat انجام می‌دهد. فقط اگر عملکرد ضعیف شد، می‌توان بعداً سمت سرور پیشنهاد داد.

---

## ۴. جمع‌بندی برای تیم بک‌اند (پیام کوتاه)

**داریم و برای link کافی به نظر می‌رسد:**  
`GET data-model` / `GET|PUT mapping-definition` با `LinkBinding` + `LinkBindingValidator`؛  
`connection-objects` + `sources` (+ `v1-mappings`).

**لطفاً پیاده / تکمیل کنید (فقط اگر محصول لازم بداند):**

1. اعمال فیلتر request در GetSources یا مستند کردن محدودیت تک‌اتصال (Gap 2)  
2. لیست چند اتصال + نام نمایشی (Gap 3–4)  
3. قرارداد `PUT mapping-definition` در زمان persistence (Gap 5)

فیلتر منابع طرفین رابطه بک‌اند نیست. برای scope فعلی (state محلی) مسدودکنندهٔ سخت از سمت API نیست.

---

## ۵. ارجاع فایل‌های بک‌اند

| موضوع | مسیر تقریبی روی master |
|---|---|
| Sources controller | `…/Controllers/v1/Sources/BdmpSourcesController.cs` |
| Connection controller | `…/Controllers/v1/ConnectionObjects/ConnectionObjectController.cs` |
| Ontology controller | `…/Controllers/v1/OntologyObjectModels/OntologyObjectModelController.cs` |
| GetSources orch | `…/Integrations/Bdmp/Sources/WarehouseRetrieveOrchestrator.cs` |
| Link contract | `…/Contract/Ontology/Mapping/Bindings/LinkBinding.cs` |
| Link validate | `…/MappingValidation/Validators/LinkBindingValidator.cs` |
| Persist mapping | `…/OntologyPersistence/Orchestrators/OntologyModificationOrchestrator.cs` |
