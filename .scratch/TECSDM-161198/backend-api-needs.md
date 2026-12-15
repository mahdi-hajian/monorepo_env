# نیازمندی API بک‌اند DM برای TECSDM-161198

تاریخ بررسی: ۲۰۲۶-۱۲-۱۵ · منبع: `LAP.DataModel` @ `origin/master` · Spec: [`spec.md`](spec.md)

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
| ذخیره / بارگذاری `LinkBinding` (`firstNode`/`secondNode`/`bindingDerived`) | `ontology-object-models` | state محلی در scope فعلی؛ persistence جدا |
| اعتبارسنجی کلید دو سمت + قوانین لینک | `validate` یا FE | FE در ویزارد؛ بک‌اند `LinkBindingValidator` دارد |
| تبدیل Gen1 برای BDMP (اختیاری این استوری) | `bdmp/sources/v1-mappings` | موجود؛ FE این استوری فعلاً لازم ندارد |

---

## ۲. APIهای موجود در DM (پیدا شد)

### A. اتصال / منبع / ستون — مالک سیم‌کشی: `TECSDM-161357`

جزئیات کامل: [`../TECSDM-160893/backend-api-snapshot.md`](../TECSDM-160893/backend-api-snapshot.md)

| Endpoint | وضعیت | نکته برای این استوری |
|---|---|---|
| `GET /api/v1/connection-objects` | REAL (از config) | فقط **یک** اتصال `BdmpOptions`؛ فیلد نمایشی `Name` غنی نیست (Id/Server/Port) |
| `POST /api/v1/bdmp/sources` | REAL | همهٔ warehouseهای همان اتصال؛ **بدنهٔ `connections` برای فیلتر واقعی استفاده نمی‌شود** |
| `POST /api/v1/bdmp/sources/v1-mappings` | REAL | Gen1؛ خارج از scope UI این استوری مگر بعداً |

### B. Ontology + mappingDefinition (شامل link)

Controller: `OntologyObjectModelController` — `api/v1/ontology-object-models`

| Endpoint | Auth | وضعیت | ارتباط با تب ۴ |
|---|---|---|---|
| `POST /api/v1/ontology-object-models` | Authorize | REAL retrieve | `MappingDefinition` شامل entity **و** link از storage |
| `POST /api/v1/ontology-object-models/update` | Authorize | REAL | ذخیره کامل `MappingDefinition` (replace) بعد از validate — **پشتیبانی link در قرارداد و validator** |
| `POST /api/v1/ontology-object-models/validate` | Authorize | REAL | `LinkBindingValidator`: بدون `isKey` روی attributes لینک؛ `firstNode`/`secondNode` باید binding معتبر، منبع یکسان، کلید روی endpointها، و جفت طرفین مجاز برای نوع رابطه |
| `POST …/bdmp-warehouse-conversion` | — | example | فقط نمونه؛ برای FE کاربردی نیست |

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

**الان:** `GET connection-objects` یک آبجکت از `BdmpOptions` می‌سازد.

**نیاز احتمالی UI:** چند اتصال قابل‌نوشتن (قبلاً فرض D2: `RetrieveWritableConnectionList`).

**درخواست:** اگر محصول بیش از یک اتصال BDMP می‌خواهد، API باید لیست واقعی اتصالات (با `Id` + عنوان قابل‌نمایش) برگرداند، نه فقط اتصال کانفیگ اپ.

### Gap 4 — نام نمایشی اتصال

**الان:** مدل `ConnectionObjectModel` بیشتر Server/Port/Id دارد؛ برای dropdown «انتخاب اتصال» عنوان واضح (`Name`/`Title`) مشخص نیست.

**درخواست:** فیلد پایدار برای label در UI (مثلاً `Name` یا `DisplayName`).

### Gap 5 — (اختیاری / مرحله persistence) مستندسازی قرارداد update برای فقط-mapping بدون DataModelModification کامل

**الان:** `update` هم `DataModelModification` و هم `MappingDefinition` می‌گیرد.

**نیاز احتمالی FE:** ذخیرهٔ فقط نگاشت روابط بدون تغییر ontology.

**درخواست:** تأیید محصول که همان endpoint کافی است، یا endpoint سبک‌تر `PUT mapping-definition`؛ در غیر این صورت FE باید همیشه modification خالی/سازگار بفرستد — تیم بک‌اند قرارداد دقیق body را مشخص کند.

### Gap 6 — (غیرمسدودکننده این استوری) فیلتر GetSources نسبت به «وجود ستون سازگار با مشخصه‌های رابطه»

لازم نیست API جدا؛ FE با `columns` + type-compat انجام می‌دهد. فقط اگر عملکرد ضعیف شد، می‌توان بعداً سمت سرور پیشنهاد داد.

---

## ۴. جمع‌بندی برای تیم بک‌اند (پیام کوتاه)

**داریم و برای link کافی به نظر می‌رسد:**  
`ontology-object-models` read / update / validate با `LinkBinding` + `LinkBindingValidator`؛  
`connection-objects` + `bdmp/sources` (+ `v1-mappings`).

**لطفاً پیاده / تکمیل کنید (فقط اگر محصول لازم بداند):**

1. اعمال فیلتر request در GetSources یا مستند کردن محدودیت تک‌اتصال (Gap 2)  
2. لیست چند اتصال + نام نمایشی (Gap 3–4)  
3. قرارداد دقیق ذخیرهٔ فقط-mapping در صورت نیاز FE (Gap 5)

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
