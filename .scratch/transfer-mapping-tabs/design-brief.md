# Design brief — mapping tabs (phase 3 + phase 4)

Status: ready-for-agent (design transparency output, Stage 2)
Stories: **TECSDM-160893** (phase 3, tab «نگاشت مشخصه‌ها») · **TECSDM-161198** (phase 4, tab «نگاشت روابط»)
Sources: mock `Web/WebUI/dm/ontology-ui-updated(77).html`, Confluence 315836384 (فاز ۳, authoritative), 315839399 (overview incl. tab-4), 315829784 (mapping contract), `backend-api-snapshot.md`, ADR `docs/adr/0002-feature-flagged-mapping-tabs.md`, glossary `Web/WebUI/dm/CONTEXT.md`.

Rule applied throughout: **where the HTML mock and Confluence conflict, Confluence wins** — every such conflict is called out explicitly below. All Stage-1 resolved decisions are treated as given (see §0).

---

## 0. Fixed decisions (not open for re-discussion)

| # | Decision |
|---|---|
| D1 | **Persistence**: backend `read`/`update` are MOCK, `validate` is REAL; no frontend client yet. Build UI state through `DataModelDataManagerService` as local state shaped exactly like the `mappingDefinition` contract; wire API in a later stage. |
| D2 | «انتخاب اتصال» options come from the existing connection list service (`RetrieveWritableConnectionList`, `dia-core/api-database`). **Assumption** — verify the exact service/observable at implementation time; if it does not exist in dm's reach, surface a small `ConnectionListPort` seam and adapt. |
| D3 | Tab-1/tab-2 changes (see §1) are in scope of these two stories; ownership split below. |
| D4 | **One existing flag only**: `OntologyEntityRelationNewUiEnabled` (no new flags, no phase-specific flags). ⚠ Housekeeping: ADR 0002 still describes per-phase flags — the ADR must be amended to match D4 by the doc owner; this brief follows D4. |
| D5 | Tabs 3 + 4 visible **only** when flag === true **AND** the entity is non-semantic (same condition as tab 2: `RelatedTabVisibilityService.isRelatedTabVisible(selectedDataType)` / `showRelatedTab` pipe). |
| D6 | Counters: tab 3 = number of ریزنگاشت‌ها (layers.length → `bindings.length`), tab 4 = number of mapping records (0 initially). Per mock: `نگاشت مشخصه‌ها (layers.length)`, `نگاشت روابط (mappingCount)`. |
| D7 | All 13 Stage-1 defaults approved, incl.: `master_detail` layout, sidebar «مراجع داده», local state, `window.confirm`-based alert, type compatibility = borrow `columnItemsByTypeMap` logic (not component reuse), map-by-name exact + case-insensitive + compatible-only + overwrite, separate wizard component following `TermehStepperComponent`, tests `nx test dm` / 3 flag states / ≥80% branch. |
| D8 | **(added in Stage-2 review, user approved)** The entity-sidebar add button is **in scope for TECSDM-160893** per Confluence overview user case «ایجاد موجودیت جدید» (§1.1 below). The buttons themselves already exist (`SideMenuComponent` → `addNewEntity()`/`addNewSemanticEntity()`); the delta is the **split-button + type dropdown** UI. |
| D9 | **(added in Stage-2 review, user directive)** Any graph affordance referenced by the mock (footer «دریافت گراف» / «مشاهه گراف») **reuses the existing components** — `toolbar.component` (view-graph dropdown + `getGraph` button), `ViewGraphFacadeService`, `ViewGraphOverlayComponent`, `ViewGraphMounterService`. Never build a second graph viewer; mock footer graph buttons are chrome only. |

### Conflicts resolved in Confluence's favor

| Topic | Mock says | **Confluence wins** |
|---|---|---|
| Regex condition | Multi-rule list with «افزودن شرط» affordances (`addModalRegexRule`) | **Switch + exactly ONE condition**, no way to add more (faz3 §26). Also only **text attributes** selectable (faz3 §25). |
| Tab-4 grid ✕ | `deleteEntityRelationInstance(...)` — deletes a relation instance (dead code) | ✕ **deletes the mapping record only**, never the relation instance (overview «حذف … نگاشت»). |
| Sidebar «مراجع داده», button «نگاشت بر اساس نام» | Absent from mock | **Included** (faz3 §27, §31). Sidebar name exactly **«مراجع داده»** — not the mock's card header «ریزنگاشت» (glossary confirms). |
| Key column type / both-side keys / create-without-attributes | Not modeled | Technical review: **keys only for text-or-integer** attributes; **relation mapping requires keys on BOTH sides**; **«ایجاد موجودیت/رابطه بدون مشخصه» are ریزنگاشت (binding) options** → `bindingOptions.createWithoutAttributes`. |
| Tab-2 name | Mock still says «مرتبطین» in places | Tab 2 renamed to **«روابط»** (overview §102) — all new copy uses روابط. |

---

## 1. Scope map

| Story | Owns | Exact UI surfaces |
|---|---|---|
| **TECSDM-160893 (phase 3)** | **Shared tab-strip chrome + tab-1 changes + the whole of tab 3 + entity-sidebar add button** | `main-menu.component.html/ts`: add tabs 3 & 4 to the strip (with counters), the strip-level `+` button pattern (vertical bar), tab-1 «+» relocation + `عملیات` column with ✕ (tab-1 grid), tab-3 viewport (sidebar «مراجع داده» + `master_detail` grid), add/edit-ریزنگاشت modal, delete-confirm modal, «نگاشت بر اساس نام», tab-4 **empty states + strip button visibility** (chrome only, so the tab renders correctly from day one of phase 3 behind the flag), **`side-menu.component`: split add-button + entity-type dropdown (§1.1)**. |
| **TECSDM-161198 (phase 4)** | **Tab-2 (relations) changes + all of tab 4 including the wizard** | Tab-2 grid chrome (`عملیات` ✕ column, icon-only ✕/✎, hyperlink boxes + unsaved-changes alert), tab-2 rename already reflected in strip titles, **tab-4 grid (all rows, ✕/✎, ↗ hyperlinks + confirm)**, **relation-mapping wizard (steps 1..4)**, tab-2 relation-create-wizard fixes that Confluence files under the same overview (step-2 grid stretched to wizard bottom with internal scroll; **constant wizard size across steps**), unsaved-changes `window.confirm` shared helper. |

No overlap: phase 3 delivers the strip + tab 1 + tab 3 + tab-4 empty states; phase 4 delivers tab 2 chrome + tab-4 grid + wizard. The unsaved-changes helper is **implemented** in phase 3 (tab 3/4 need it) as a shared service method, **used** additionally by phase 4's tab-2 hyperlinks.

### 1.1 Entity-sidebar add button (added in Stage-2 review — TECSDM-160893)

Source: Confluence overview user case **«ایجاد موجودیت جدید»** (§1–7) + mock lines 2101–2116 (entity sidebar).

**Current code** (`side-menu.component`): one button whose label flips between `AddNewEntity` / `AddNewSemanticEntity` depending on the selected accordion section (`toggleAccordion` / `refreshAccordionListForSelectedDataType`); click → `DataModelDataManagerService.addNewEntity()` / `addNewSemanticEntity()` — creates an empty entity, **prepends** it to the list (`unshift`), default name `«موجودیت جدید N»`, marks dirty, emits `justAddedNewItemEmitter`.

**Delta (in scope):**
1. Replace the single button with a **split button**: main part «+ افزودن موجودیت جدید» → immediately creates a **normal** entity (existing `addNewEntity()`); a `▾` part opens a dropdown with the two options per Confluence: **«موجودیت عادی»** and **«موجودیت معنایی»** (Confluence wording wins over the mock's single «موجودیت معنایی جدید» item) → normal / semantic creation respectively.
2. Behavior otherwise **unchanged**: empty entity created immediately, card lands **at the top** of the sidebar list, all tabs show blank/empty state, model marked dirty — all through the existing `DataModelDataManagerService` handlers (no new state path, save/dirty/canDeactivate keep working).
3. Dropdown closed on selection and on outside click (mock `closeEntityTypeMenu` pattern); keyboard: `aria-haspopup`, `aria-expanded`, Esc closes; termeh dropdown component (D7 termeh-first rule), DM palette only.
4. Visible **only on the entity page** (endpoint `DataModelViews.EntityPage`) — the relation-page side-menu («افزودن رابطه جدید»/semantic link) is untouched.

**Explicitly NOT part of §1.1** (existing header behavior, only verified not rebuilt): default name text edit in header, semantic-type dropdown in header, event (رخداد) switch — Confluence user-case items 5–7. If any of them is already implemented it stays as-is; if missing, it is a separate concern, not this delta.

**Default name conflict → OPEN-7**: Confluence/mock default is plain «موجودیت جدید» / «موجودیت معنایی جدید» (no number), current code appends an index («موجودیت جدید 1»).

**Strictly out of scope** — see §10.

---

## 2. Tab strip

Location: `Web/WebUI/dm/app/data-model-design/dm-entity-view/main-menu/main-menu.component.html` — extend the existing `termeh-tabset`.

Tabs (labels i18n'd, count from local state):

| # | Title key (pattern follows existing `...HeaderWithCount` + `{{count}}`) | Persian | Count |
|---|---|---|---|
| 1 | existing `DataModelDesign.Existence.AttributeTable.HeaderWithCount` | `مشخصه‌ها ({{count}})` | attributes length (existing) |
| 2 | existing `DataModelDesign.Relation.Header.Title.ValueWithCount` | `روابط ({{count}})` | relation links (existing) |
| 3 | **new** `DataModelDesign.MappingTabs.AttributeMapping.TitleWithCount` | `نگاشت مشخصه‌ها ({{count}})` | **number of ریزنگاشت‌ها (bindings) of the selected entity** |
| 4 | **new** `DataModelDesign.MappingTabs.RelationMapping.TitleWithCount` | `نگاشت روابط ({{count}})` | **number of mapping records (link bindings) — 0 initially** |

**Visibility**: tabs 3 and 4 render only when `isNewRelationUiEnabled() === true` (i.e. `WebConfigService.getWebConfig()?.OntologyEntityRelationNewUiEnabled === true`) **AND** `selectedDataType | showRelatedTab` (non-semantic). Missing key behaves as `false`. Flag off ⇒ byte-for-byte today's two-tab page, **no new DOM**.

**`+` button in the strip** (mock `renderLayerTabsBar`, matches Confluence overview §94–96): placed at the end of the tab row with a **2px vertical bar** before it; per active tab:

| Active tab | Button | Opens |
|---|---|---|
| 1 | `+ افزودن مشخصه` (existing behavior/key) | add attribute row |
| 2 | `+ افزودن رابطه` (existing behavior/key) | relation create wizard |
| 3 | **none** — Confluence faz3 §18: the add entry points are the **empty-state button** and the **sidebar header button** («+ افزودن» in «مراجع داده»). Do not add a strip button for tab 3. | — |
| 4 | `+ افزودن نگاشت رابطه`, **shown only when the entity has ≥1 relation** (mock condition `relCount > 0`) | relation-mapping wizard (create) |

Empty-state behaviors of tabs 3/4 are in §3/§4 (the strip itself always renders — buttons are conditional, tabs are not).

Tab switching must clamp `selectedTabIndex` when hidden tabs shrink the list (existing `clampSelectedTabIndex` pattern).

---

## 3. Tab 3 — «نگاشت مشخصه‌ها» (TECSDM-160893)

Layout: **`master_detail` only** (the m1–m5 model switcher in the mock is reference; we hardcode model A). Proposed container component: `app/data-model-design/components/attribute-mapping-tab/` (do **not** modify `app/components/attribute-mapping/` — it is consumed by `iap`/`bdmp`).

### 3.1 Empty state (no ریزنگاشت yet)

- Title: **«هنوز ریزنگاشتی برای این موجودیت تعریف نشده است.»**
- Button: **«+ افزودن ریزنگاشت»** → opens the add modal (§3.3).

### 3.2 Sidebar «مراجع داده» (right panel; Confluence §27)

- Section header exactly **«مراجع داده»** (NOT the mock's «ریزنگاشت» — glossary forbids it) + button **«+ افزودن»** (second add entry point).
- List of ریزنگاشت **cards**, **stretched to the bottom of the page** (flex column, scroll inside).
- Card content: title (ریزنگاشت name), source line (`sourceName` or **«بدون منبع»**), and when a condition exists one chip row per condition: attribute name + regex badge (mock `.m3-card-regex-row`).
- Hover actions (icon buttons with `title`/`aria-label`): **«ویرایش ریزنگاشت»** (pencil) → edit modal; **«حذف»** (trash) → delete confirm (§3.5). Click on card body = select as active ریزنگاشت.

### 3.3 Add / edit modal «افزودن ریزنگاشت جدید» / «ویرایش ریزنگاشت «{{name}}»»

Field order and enabling rules (Confluence faz3 §19–26 — **this ordering is authoritative**; the mock's modal is explicitly incomplete):

1. **«انتخاب اتصال»** — first field; options from `RetrieveWritableConnectionList` (D2), placeholder `-- انتخاب اتصال --`. If the list is empty: inline red hint **«هیچ اتصالی تعریف نشده است، لطفا ابتدا اتصال مد نظر خود را تعریف کنید.»**.
   **Everything below stays disabled until a connection is selected** (faz3 §21).
2. **«انتخاب جدول / منبع داده»** — options = data sources/warehouses of the chosen connection (placeholder `-- انتخاب منبع داده --`); enabled only after step 1. Selecting a source also refreshes field 3 (see below).
3. **«عنوان نمایشی»** — placeholder `عنوان نمایشی ریزنگاشت...`. **If left empty, the data-source name becomes the ریزنگاشت name** (faz3 §23; mock `saveLayerFromModal` fallback). Editing an existing ریزنگاشت pre-fills the saved title; changing the source re-suggests the source name only while the title is empty or untouched (mock behavior: only when title === default).
4. **«شرط تفسیر(موجودیت پویا)»** — a **switch** (default off). When ON, show **exactly one condition row**: attribute `<select>` **filtered to text (متن) attributes only** + regex `<input>` (`direction: ltr`, placeholder `عبارت منظم (Regex)`). **No add/remove-rule affordances** (Confluence wins over the mock's multi-rule UI — conflict table). Turning the switch off clears the condition.
   - Validation: **see OPEN-1 (Q9)** — recommended: validate on blur **and** block save; error text `عبارت منظم معتبر نیست.`.
5. **«ایجاد موجودیت بدون مشخصه»** switch (technical review: this is a ریزنگاشت option → `bindingOptions.createWithoutAttributes`, default off). Not in the mock; rendered as a termeh switch under the condition card with helper text. See OPEN-4.
6. Footer: **«ایجاد»** (create) / **«ذخیره»** (edit) + **«لغو»**.

Loading of connection/source lists shows **inside the modal** (spinner row), failure shows an inline error row with retry **inside the modal** — no global spinner (D7).

### 3.4 Main panel (left) — mapping grid

- If the active ریزنگاشت has **no data source yet**: top bar **«انتخاب جدول:»** + inline source `<select>` (same options as field 2); grid renders with the column select disabled showing **«ابتدا منبع داده را انتخاب کنید»**.
- If the entity has **no attributes**: empty box — **«مشخصه‌ای برای نگاشت وجود ندارد»** / **«ابتدا در تب «مشخصه‌ها» ویژگی‌های موجودیت را تعریف کنید.»** / button **«رفتن به تب مشخصه‌ها»** (switches tab index, no route change).
- Grid via **`MohaymenAgGridComponent`**, one row per entity attribute. Columns (mock `renderMappingTableHtml`):

| # | Column | Width / behavior |
|---|---|---|
| 1 | `#` (rowIndex+1) | fixed ~50px, not sortable/filterable |
| 2 | **«کلید»** | **checkbox** (faz3 §29 — converted from radio), multi-select allowed, width ~60px |
| 3 | «شناسه» | ~80px |
| 4 | «نام مشخصه» | flexible |
| 5 | «نوع» | ~100px |
| 6 | **«ستون در {{sourceName}}»** (fallback «ستون منبع داده») | flexible; `<select>` of **type-compatible columns only** (§3.6), placeholder `-- ستون {{type}} ({{count}}) --` |

  Dynamic sizing (overview §71): auto-size to content with **ellipsis + tooltip carrying the full value** for overlong cells; hyperlink-style boxes get the width freed by shrinking other columns first (§4). Never copy mock pixel colors — DM palette only (§8).
- **«نگاشت بر اساس نام»** button: **above the mapping column** (faz3 §31) — rendered in a slim toolbar directly over column 6's header area. Behavior (D7): match attribute name ↔ column name **exactly, case-insensitively**; **only** over type-compatible columns; **overwrites** any existing match on that attribute; attributes without a match are left untouched. Toast reports result count.
- Header pills (optional, from mock toolbar): «نگاشت: **X از Y**» and «N شرط ریجکس» / «بدون شرط».
- States: **loading** → inline skeleton/spinner inside the panel; **error** → inline error + retry inside the panel (never a page-level spinner).

### 3.5 Delete confirm «حذف ریزنگاشت» (mock modal 2)

- Title: **«حذف ریزنگاشت»** (mock says «حذف لایه منبع داده» — لایه is a mock-only word, glossary forbids it).
- Body: **«آیا از حذف ریزنگاشت «{{name}}» اطمینان دارید؟»** + **«با حذف این ریزنگاشت، نگاشت ستون‌های تعریف‌شده روی این منبع نیز حذف خواهند شد.»**
- Buttons: **«بله، حذف شود»** / **«انصراف»**. After delete, select the first remaining ریزنگاشت (or show empty state). Marks model dirty (service handler, so existing save/`beforeunload`/`canDeactivate` keep working).

### 3.6 Type compatibility (Q11) — borrowed logic, not the component

Source of truth: `dm/app/components/attribute-mapping/warehouse-attribute-mapping-grid/warehouse-attribute-mapping-grid.component.ts` (`setColumnItemsByTypeMap` + `isColumnTypeText`). Re-implement as a small shared pipe/service (e.g. `dm/app/pipes/compatible-source-columns.pipe.ts` + `TypeCompatibilityService`) — **do not import the component**:

1. Build `Map<enums.baseColumnType, columnItem[]>` by iterating source columns and keying each column under **its own `column.type`**.
2. If the column type is a **text family** — `ngramText`, `keywordText`, `notIndexedText` (`isColumnTypeText`) — **also** register it under `text`.
3. Attribute types are `enums.baseColumnType` (`AttributeElement.dataType`). Compatible columns for attribute type `T` = `map.get(T)`; each bucket starts with an empty entry `['']` = unmapped.

Concrete result: متن/text attributes can map to `text` **and** `ngramText|keywordText|notIndexedText` columns; integer→integer; اعشاری→float; تاریخ→`date|time|dateTime` only if explicitly keyed the same way in the borrowed pattern (borrowed pattern maps **only** exact type + the text-family aliasing — follow it literally; do not invent extra families).

Key column constraint (technical review): a «کلید» checkbox is only enabled when the attribute type is **text or integer** (mirror the existing `IsKeyDisabledPipe` idea — `binary`/`location`/unmapped are disabled; extend to the full non-(text|integer) set).

---

## 4. Tab 4 — «نگاشت روابط» (TECSDM-161198, grid part)

Container: `app/data-model-design/components/relation-mapping-tab/`.

**Row semantics**: the grid lists **ALL relations of the selected entity (mapped or not)** — one row per relation instance (mock `getRelationsForEntity(ent)`), enriched with its mapping record if one exists. **Counter** in the tab title = number of **mapping records** (link bindings), starts at 0.

**Empty states** (Confluence overview §46–47 — both distinct):

| Condition | Content |
|---|---|
| Entity has **no relations at all** | **«هیچ رابطه‌ای برای این موجودیت ثبت نشده است.»** + button **«رفتن به تب روابط»** (switches strip index to tab 2) |
| Relations exist, **no mapping records** | **«برای روابط ایجاد شده نگاشت تعریف کنید.»** (title only, no button) |
| ≥1 mapping record | the grid |

Columns (mock dead code, refreshed per Confluence semantics):

| # | Column | Behavior |
|---|---|---|
| 1 | `#` | row number, fixed narrow, no sort/filter |
| 2 | `شناسه` | relation-instance id, monospace, narrow (mock has it — see OPEN-5) |
| 3 | **«طرف اول»** | **hyperlink box** unless the value equals the current entity (then plain **bold text**, not clickable) |
| 4 | **«نوع رابطه»** | **hyperlink box** → relations page of that relation type |
| 5 | **«طرف دوم»** | hyperlink box (same rule as طرف اول) |
| 6 | **«نام منبع»** | source/warehouse name of the mapping record; **«—»** when the row has no mapping |
| 7 | **«عملیات»** | **✎ «ویرایش نگاشت»** (opens wizard in **edit** mode for that row) and **✕ «حذف نگاشت»** — **✕ deletes the MAPPING record only, never the relation instance** (Confluence wins; conflict table). On rows **without** a mapping, ✕ is hidden/disabled (nothing to delete) and ✎ opens the wizard in **create** mode pre-filled with that relation. |

- **Hyperlink flow** (overview §56–60 + §110): click → `window.confirm` **only when the model is dirty** (D7: "based on current dirty"); confirm → navigate **in the same browser tab** (entity name → that entity's attribute page; نوع رابطه → relations page of that relation type). Recommended exact Persian text (replaces the mock's English `Leave site?\nChanges you made may not be saved.`): **«تغییرات شما ممکن است ذخیره نشده باشد. آیا صفحه را ترک می‌کنید؟»** (OK=«ترک», Cancel=«ادامه»). Implement once as a shared helper (e.g. `confirmLeaveIfDirty(): boolean` on `DataModelDataManagerService` or a small `UnsavedChangesGuard`), reused by tab 2 (phase 4) — see OPEN-6 for scope of hyperlink targets.
- **Dynamic box sizing** (overview §60): hyperlink boxes grow when other columns can shrink; otherwise ellipsis + tooltip with the full name.
- Grid: `MohaymenAgGridComponent`, `enableRtl`, auto-size on ready; **loading/error inline** in the tab panel (error + retry, no global spinner).

---

## 5. Wizard — «افزودن/ویرایش نگاشت روابط»

Component: **`app/data-model-design/components/relation-mapping-wizard/`** — a separate component following the **`TermehStepperComponent`** pattern (D7), used from tab 4 (strip `+` and row ✎). Termeh modal shell; **fixed size across steps** (overview §84–87): the modal is always as tall as the tallest (special-case) step — step 2 with the extra dropdowns — so switching steps never resizes it. Subtitle **«گام {{n}} از 4»**; footer **«مرحله قبل»** (hidden on step 1) / **«مرحله بعد»** (hidden on step 4) / **«ذخیره»** (step 4 only).

Titles: create **«افزودن نگاشت روابط»**, edit **«ویرایش نگاشت روابط»**.

### Step 1 — «تعیین رابطه» (Q7 answered)

Header: «گام ۱» / **«تعیین رابطه»** / «طرفین رابطه و نوع رابطه بین آن‌ها را مشخص کنید.»

- **«طرف اول»** and **«طرف دوم»** side-by-side with **⇄ swap** button between them.
  - The side holding the **current entity** is rendered as a **locked box** (mock: `❖ name` + `🔒`, `cursor:not-allowed`), not a select — «طرف جاری قفل است» (overview §50).
  - The other side is a `<select>` of entity names (`-- انتخاب طرف اول/دوم --`).
- **Q7 — is «رابطه» an instance or a type?** It is a **relation instance (a relation previously created in tab 2)**: Confluence overview §90 says the last field shows «صرفا روابط معتبری که بین دو موجودیت انتخابی قبلا تعریف کرده‌ایم» — relations *we have defined* between the two chosen entities. Field label: **«نوع رابطه معتبر بین طرفین»**, options = valid relation instances (`getValidRelationsBetween(first, second)` — matches either orientation).
- **Q7 — ⇄ swap semantics**: it exchanges **طرف اول/طرف دوم**, i.e. it flips which endpoint will become `firstNode` vs `secondNode` in the contract; it does **not** unlock anything. The current entity stays locked, whichever slot it lands in (locked render is by value comparison, not by slot). **On swap (and on any side change): re-derive the valid-relation list AND reset the relation selection** (the mock resets only on select change — implement the reset in both places; fix of a mock bug).
- Empty list after both sides chosen: **«هیچ رابطه‌ای بین این دو موجودیت در تب «روابط» تعریف نشده است.»** (mock says تب مرتبطین — outdated by the tab rename).
- **Next gating**: other side non-empty **and** relation instance selected.

### Step 2 — «انتخاب منبع»

Header: «گام ۲» / **«انتخاب منبع»** / «جدول یا منبع داده‌ای که برای نگاشت رابطه استفاده می‌شود را انتخاب کنید.»

1. **«انتخاب اتصال»** — same connection list as §3.3 (same empty-list hint).
2. **«انتخاب جدول / منبع داده»** — sources of that connection, with the notice: **«در این لیست صرفا منابعی که شامل اطلاعات طرفین رابطه انتخابی است، نمایش داده می‌شود.»**
3. **Special case (Q8)**: shown **only when the selected source has more than one ریزنگاشت defined for the involved endpoint entities** (Confluence overview §74: «در آن منبع بیشتر از یک ریزنگاشت تعریف شده باشد»). Then render **two dropdowns** — **«طرف اول: {{name}}»** and **«طرف دوم: {{name}}»**, each listing that side entity's ریزنگاشت‌ها (`-- انتخاب ریزنگاشت --`) — and, **below them, exactly this notice** (overview §76, verbatim from the mock):

   > **«در منبع انتخابی چندین نگاشت مختلف تعریف شده است، لطفا نگاشت مد نظر خود را به ازای هر موجودیت انتخاب کنید.»**

   If the user is **not** in the special case, neither the dropdowns nor the notice appear (overview §78) — the binding for each side is auto-resolved (the side's single ریزنگاشت on that source). **If a side has zero ریزنگاشت‌ها on the source, Next is blocked with an inline error** (each side must resolve to a binding guid — see §6). Recommended default for borderline counts: count **only the two endpoint entities' ریزنگاشت‌ها bound to the selected source** (not the whole model) — see OPEN-2.
   - Mock's grid-height note (overview §80–82) belongs to the **tab-2** relation wizard → phase 4 (§1).

**Next gating**: connection + source selected + both sides resolvable.

### Step 3 — «نگاشت مشخصه‌های رابطه»

Header: «گام ۳» / **«نگاشت مشخصه‌های رابطه»** / «مشخصه‌های رابطه را به ستون‌های منبع داده نگاشت کنید.»

- Table columns: `#` | «شناسه» | «نام مشخصه» | «نوع» | **«ستون در منبع داده»** (select, **type-compatible columns only** — §3.6 shared pipe, placeholder `-- ستون {{type}} ({{count}}) --`).
- Rows = the **relation type's own attributes** (not either entity's — glossary «نگاشت مشخصه‌های رابطه»).
- Empty states: no relation attributes → **«مشخصه‌ای برای این رابطه تعریف نشده است»**; no source → **«منبع داده‌ای انتخاب نشده است»**.
- Next gating: none (partial mapping allowed) — see OPEN-3 for key requirements.

### Step 4 — «پیش‌نمایش»

- «گام ۴ • تایید نهایی» / **«پیش‌نمایش نگاشت رابطه»** / «اطلاعات نگاشت را بررسی کرده و در صورت تایید ذخیره کنید.»
- Preview: box **«طرف اول»** containing the **selected ریزنگاشت name** of that side, an editable label input (default = side name), a center pill with the **relation type name**, a connector line + arrow, the source name (monospace), and **«{{count}} مشخصه نگاشت‌شده»**; box **«طرف دوم»** mirrored.
- **«ذخیره»** → writes the link binding through the service (§6), closes, toast **«نگاشت رابطه ذخیره شد»**, marks dirty. Validation run before close: both-side keys (§6) + (per OPEN-3) any required attributes.

---

## 6. Data & persistence mapping

Local state lives **inside `DataModelDataManagerService`** (single owner of model state/dirty/save): a `mappingDefinition: { elements: ElementMapping[] }` object shaped exactly like the contract, initialized empty, mutated only through service handlers, participating in the existing dirty → save → `beforeunload`/`canDeactivate` flow. **No HTTP calls in these stories** (read/update are mock; client doesn't exist). API wiring is a later stage against the same shape.

| UI field / action | Contract field |
|---|---|
| ریزنگاشт card (tab 3) | `elements[]` entry `elementKind:"entity"` for this entity (`elementGuid` = **entity type guid**) → one `bindings[]` item per ریزنگاشت |
| عنوان نمایشی (fallback = source name) | `bindings[].name` |
| (generated) | `bindings[].bindingGuid` (uuid) |
| انتخاب اتصال | `bindings[].sourceDetails.connectionId` (+ `sourceKind:"bdmp"`) |
| انتخاب جدول / منبع داده | `bindings[].sourceDetails.warehouseId` (= `warehouseLongId`, e.g. mock warehouse 88) |
| condition switch + (text attribute, regex) | `bindings[].conditions[]` = exactly 0 or 1 `{conditionKind:"regex", columnId, regex}` — **columnId = the source column the chosen text attribute maps to** (contract only stores column ids; resolution deferred to save time) → **OPEN-1b** |
| «کلید» checkboxes | `bindings[].attributes[].isKey` — **per attribute, multi-key supported** (contract sample has 2); type-gated to text/integer |
| column `<select>` per attribute | `bindings[].attributes[] = { attributeGuid, columnId, isKey }` (unmapped rows are **omitted**, not stored with null) |
| «ایجاد موجودیت بدون مشخصه» switch | `bindings[].bindingOptions.createWithoutAttributes` (default `false`) |
| `position` | **not written** — contract says it can be dropped (D7: omit) |
| Wizard save (tab 4) | `elements[]` entry `elementKind:"link"` (`elementGuid` = **relation type guid**) → `bindings[]` item per mapped relation instance: `{ bindingGuid, name, sourceDetails{connectionId, warehouseId}, attributes[]{attributeGuid, columnId}, firstNode, secondNode }` |
| Wizard step-1 sides + step-2 ریزنگاشت selections | `firstNode` / `secondNode` = `{ linkNodeKind:"bindingDerived", bindingGuid: <selected ریزنگاشت's bindingGuid on that side> }` — **swap (⇄) swaps which side goes to firstNode vs secondNode**; `attributes[]` = step-3 relation-attribute → column pairs |
| Wizard `ایجاد رابطه بدون مشخصه` (if exposed) | link binding `bindingOptions.createWithoutAttributes` |
| Tab-3 counter | `elements[entity].bindings.length` |
| Tab-4 counter | count of link bindings across the entity's relation types (mapping records) |
| Tab-4 row delete ✕ | remove that link binding from `elements[]` (relation instance untouched) |

Key requirements (technical review): **key attributes must be text or integer**; **for relation mapping, keys are required on BOTH sides** — i.e. each side's selected ریزنگاشت must contain ≥1 `isKey:true` attribute before the wizard can save (inline error on step 4 / blocked save). See OPEN-3 for tab-3 minimums.

---

## 7. States & edge cases

| Surface | Empty | Loading | Error |
|---|---|---|---|
| Tab 3 viewport | «هنوز ریزنگاشتی برای این موجودیت تعریف نشده است.» + «+ افزودن ریزنگاشت» | — | — |
| Add/edit modal | empty connection list hint (§3.3) | inline spinner rows for connection/source lists | inline error + retry **inside the modal** (no global spinner, D7) |
| Tab 3 grid panel | «مشخصه‌ای برای نگاشت وجود ندارد» + jump button | inline skeleton in panel | inline error + retry in panel |
| Tab 4 grid | two distinct empties (§4) | inline skeleton | inline error + retry |
| Wizard step 2 | connection/source empties | inline in step body | inline in step body |

Edge cases:

- **Flag off / key missing**: only tabs 3 & 4 disappear; saved `mappingDefinition` data untouched (D4/Q14 — **confirmed**: flag gates rendering only; no data migration, no read, no write).
- **Semantic entity**: tabs 3 & 4 hidden (same condition as tab 2, `showRelatedTab`).
- **Relation with no keys on one side**: tab-4 save blocked with inline message (§6).
- **Incompatible types**: column selects never offer them (§3.6); map-by-name skips them; if an attribute's **type changes after mapping** and the mapped column becomes incompatible, drop that mapping (mock `updateAttrType` behavior) and mark dirty.
- **Duplicate mapping**: creating a second mapping for the same relation instance overwrites the existing link binding (single record per relation instance — ✎ and the strip `+` for an already-mapped relation both target the same record); ریزنگاشت‌ها in tab 3 are freely duplicable (many bindings per entity by design).
- **Deleting the active ریزنگاشت**: select the first remaining, else fall back to empty state.
- **Regex condition on an unmapped attribute**: see OPEN-1b.

---

## 8. RTL / a11y / theming

- **Logical CSS properties only** (`margin-inline-start`, `inset-inline-end`, …); layouts that mirror in RTL (sidebar right / grid left) must use direction-aware properties, not hardcoded left/right.
- **Termeh first**: `termeh-tabset`, `termeh-modal`, termeh button/switch/checkbox/select/inputs; grids via `MohaymenAgGridComponent` (AG Grid v36 wrapper, `enableRtl: true`). If Termeh lacks an equivalent (e.g. stepper scaffolding), wrap the ng-zorro counterpart **inside the `termeh` project** — no direct `ng-zorro-antd` imports in dm feature code.
- **Colors**: DM palette only — `--tr-color-*` termeh tokens plus established hard-codes (`hsl(202,52%,44%)` add button, `#367fa9` selection, `#f2f6f8` page background). **Never copy colors from the HTML mock** (`#0f172a`, `#2d7098`, `#fffbeb`, gradients, etc. are mock-only).
- **Typography**: `rem`, base font-size **14**; both light and dark themes must render correctly (no `#fff` hardcodes in new styles).
- **a11y**: icon-only buttons need `title` + `aria-label` (mock precedent: «ویرایش», «حذف»); locked wizard side announced (e.g. `aria-disabled` + «موجودیت فعلی»); ellipsis cells carry full value in tooltip; focus order in the modal follows field order; stepper steps announce «گام n از 4».

---

## 9. i18n

All strings in `Web/WebUI/dm/assets/i18n/dm/fa-IR.json` + `en-US.json` under `DataModelDesign.*`; **no Persian/locale literals in templates or TS** (existing keys reused where noted). New key list (Persian value → key):

**Strip**
- `مشخصه‌ها ({{count}})` → existing `Existence.AttributeTable.HeaderWithCount`
- `روابط ({{count}})` → existing `Relation.Header.Title.ValueWithCount`
- `نگاشت مشخصه‌ها ({{count}})` → `MappingTabs.AttributeMapping.TitleWithCount` (plain `Title` without count for non-counted contexts)
- `نگاشت روابط ({{count}})` → `MappingTabs.RelationMapping.TitleWithCount` (+ `.Title`)
- `+ افزودن مشخصه` / `+ افزودن رابطه` → existing add keys if present, else `MappingTabs.AddAttribute` / `MappingTabs.AddRelation`
- `+ افزودن نگاشت رابطه` → `MappingTabs.RelationMapping.Add`

**Entity sidebar add button (§1.1)**
- `+ افزودن موجودیت جدید` → existing `Existence.Accordion.AddNewEntity`
- `موجودیت عادی` → `Existence.Accordion.AddEntityTypeNormal` (new)
- `موجودیت معنایی` → `Existence.Accordion.AddEntityTypeSemantic` (new)
- Existing `AddNewSemanticEntity` stays as the semantic creation label where already used elsewhere.

**Tab 3** (`MappingTabs.AttributeMapping.*`)
- `هنوز ریزنگاشتی برای این موجودیت تعریف نشده است.` → `.Empty.Title`
- `+ افزودن ریزنگاشت` → `.Empty.Add`
- `مراجع داده` → `.Sidebar.Title`
- `+ افزودن` → `.Sidebar.Add`
- `بدون منبع` → `.Card.NoSource`
- `ویرایش ریزنگاشت` / `حذف` → `.Card.Edit` / `.Card.Delete`
- `انتخاب جدول:` → `.SourcePicker.Label` ; `-- انتخاب منبع داده --` → `.SourcePicker.Placeholder`
- `ابتدا منبع داده را انتخاب کنید` → `.Grid.SelectSourceFirst`
- `مشخصه‌ای برای نگاشت وجود ندارد` → `.Grid.NoAttributes.Title`
- `ابتدا در تب «مشخصه‌ها» ویژگی‌های موجودیت را تعریف کنید.` → `.Grid.NoAttributes.Desc`
- `رفتن به تب مشخصه‌ها` → `.Grid.NoAttributes.Action`
- Grid headers `#`, `کلید`, `شناسه`, `نام مشخصه`, `نوع` → `.Grid.Col.*` (`Key`, `Code`, `Name`, `Type`)
- `ستون در {{source}}` / `ستون منبع داده` → `.Grid.Col.SourceColumn` / `.Grid.Col.SourceColumnFallback`
- `-- ستون {{type}} ({{count}}) --` → `.Grid.ColumnPlaceholder`
- `نگاشت بر اساس نام` → `.MapByName`
- `{{count}} مشخصه بر اساس نام نگاشت شد` → `.MapByName.Result`
- `نگاشت: {{mapped}} از {{total}}` → `.Grid.MappedCount` ; `{{count}} شرط ریجکس` / `بدون شرط` → `.Grid.RegexCount` / `.Grid.NoCondition`
- Modal: `افزودن ریزنگاشت جدید` → `.Modal.CreateTitle` ; `ویرایش ریزنگاشت «{{name}}»` → `.Modal.EditTitle`
- `انتخاب اتصال` → `.Modal.Connection.Label` ; `-- انتخاب اتصال --` → `.Modal.Connection.Placeholder`
- `هیچ اتصالی تعریف نشده است، لطفا ابتدا اتصال مد نظر خود را تعریف کنید.` → `.Modal.Connection.Empty`
- `انتخاب جدول / منبع داده` → `.Modal.Source.Label`
- `عنوان نمایشی` → `.Modal.Title.Label` ; `عنوان نمایشی ریزنگاشت...` → `.Modal.Title.Placeholder`
- `شرط تفسیر(موجودیت پویا)` → `.Modal.Condition.Label`
- `عبارت منظم (Regex)` → `.Modal.Condition.Placeholder` ; `شرطی تعریف نشده` → `.Modal.Condition.None`
- `عبارت منظم معتبر نیست.` → `.Modal.Condition.Invalid` (OPEN-1)
- `ایجاد موجودیت بدون مشخصه` → `.Modal.CreateWithoutAttributes`
- `ایجاد` / `ذخیره` / `لغو` → `.Modal.Create` / `.Modal.Save` / `.Modal.Cancel`
- Delete: `حذف ریزنگاشت` → `.Delete.Title` ; `آیا از حذف ریزنگاشت «{{name}}» اطمینان دارید؟` → `.Delete.Body` ; `با حذف این ریزنگاشت، نگاشت ستون‌های تعریف‌شده روی این منبع نیز حذف خواهند شد.` → `.Delete.Warning` ; `بله، حذف شود` / `انصراف` → `.Delete.Confirm` / `.Delete.Cancel`
- States: `در حال بارگذاری...` → `.Loading` ; `خطا در دریاط اطلاعات. دوباره تلاش کنید.` → `.Error` (fix wording: `خطا در دریافت اطلاعات`) ; `تلاش مجدد` → `.Retry`

**Tab 4** (`MappingTabs.RelationMapping.*`)
- `هیچ رابطه‌ای برای این موجودیت ثبت نشده است.` → `.Empty.NoRelations.Title`
- `رفتن به تب روابط` → `.Empty.NoRelations.Action`
- `برای روابط ایجاد شده نگاشت تعریف کنید.` → `.Empty.NoMappings`
- Columns `شناسه`, `طرف اول`, `نوع رابطه`, `طرف دوم`, `نام منبع`, `عملیات` → `.Grid.Col.*`
- `ویرایش نگاشت` / `حذف نگاشت` → `.Grid.Edit` / `.Grid.Delete`
- `رفتن به مشخصه‌های {{name}}` → `.Grid.EntityLinkTitle` ; `رفتن به صفحه رابطه {{name}}` → `.Grid.RelationLinkTitle`
- `نگاشت حذف شد` → `.Grid.DeletedToast`

**Wizard** (`MappingTabs.Wizard.*`)
- `افزودن نگاشت روابط` / `ویرایش نگاشت روابط` → `.CreateTitle` / `.EditTitle` ; `گام {{n}} از 4` → `.StepOf`
- Steps: `تعیین رابطه`, `انتخاب منبع`, `نگاشت مشخصه‌های رابطه`, `پیش‌نمایش` → `.Step1.Title` … `.Step4.Title`
- `طرفین رابطه و نوع رابطه بین آن‌ها را مشخص کنید.` → `.Step1.Desc` ; `طرف اول`/`طرف دوم` → `.FirstSide`/`.SecondSide`
- `-- انتخاب طرف اول --` / `-- انتخاب طرف دوم --` → `.FirstSide.Placeholder` / `.SecondSide.Placeholder`
- `نوع رابطه معتبر بین طرفین` → `.Step1.Relation.Label` ; `-- انتخاب رابطه --` → `.Step1.Relation.Placeholder`
- `هیچ رابطه‌ای بین این دو موجودیت در تب «روابط» تعریف نشده است.` → `.Step1.Relation.Empty`
- `موجودیت فعلی` → `.Step1.SideLocked` (aria)
- `جدول یا منبع داده‌ای که برای نگاشت رابطه استفاده می‌شود را انتخاب کنید.` → `.Step2.Desc`
- `در این لیست صرفا منابعی که شامل اطلاعات طرفین رابطه انتخابی است، نمایش داده می‌شود.` → `.Step2.SourceHint`
- `طرف اول: {{name}}` / `طرف دوم: {{name}}` → `.Step2.FirstSideLabel` / `.Step2.SecondSideLabel`
- `-- انتخاب ریزنگاشت --` → `.Step2.MicroMapping.Placeholder`
- `در منبع انتخابی چندین نگاشت مختلف تعریف شده است، لطفا نگاشت مد نظر خود را به ازای هر موجودیت انتخاب کنید.` → `.Step2.MultipleMicroMappingsHint`
- `مشخصه‌های رابطه را به ستون‌های منبع داده نگاشت کنید.` → `.Step3.Desc` ; `مشخصه‌ای برای این رابطه تعریف نشده است` → `.Step3.NoAttributes` ; `منبع داده‌ای انتخاب نشده است` → `.Step3.NoSource`
- `گام ۴ • تایید نهایی` → `.Step4.Eyebrow` ; `پیش‌نمایش نگاشت رابطه` → `.Step4.Title` ; `اطلاعات نگاشت را بررسی کرده و در صورت تایید ذخیره کنید.` → `.Step4.Desc`
- `{{count}} مشخصه نگاشت‌شده` → `.Step4.MappedCount` ; `ایجاد رابطه بدون مشخصه` → `.Step2.CreateWithoutAttributes` (if exposed)
- `طرف اول/دوم باید کلید داشته باشند...` → `.ValidationError.BothSidesKeys`
- `مرحله قبل` / `مرحله بعد` / `ذخیره` → `.Prev` / `.Next` / `.Save` ; `نگاشت رابطه ذخیره شد` → `.SavedToast`

**Shared**
- `تغییرات شما ممکن است ذخیره نشده باشد. آیا صفحه را ترک می‌کنید؟` → `MappingTabs.UnsavedChanges.Confirm` (§4)

---

## 10. Out of scope (explicit)

- Graph/flowchart chrome, breadcrumbs, entity header, **m1–m5 model switcher** (only `master_detail` ships), entity-create wizard (the 3-step «ساخت موجودیت جدید» modal — only the sidebar split button of §1.1 is in scope), relation **page** tabs (`dm-link-view`, `dm-attribute-view` beyond the hyperlink target), the entity sidebar **beyond §1.1** (search box, list cards, reorder — existing behavior kept as-is), toolbar/save button behavior changes.
- **Graph affordances**: mock footer buttons «دریافت گراف» / «مشاهه گراف» are **chrome only** — the existing `toolbar.component` view-graph dropdown + `getGraph` button (`ViewGraphFacadeService` / `ViewGraphOverlayComponent`) is reused unchanged (D9). No new graph UI, no changes to the graph components.
- **Backend/API wiring**: no HTTP client for `ontology-object-models` read/update/validate, no `bdmp/warehouses`/`bdmp/sources` calls — local state only (D1). Contract `position` field is not written.
- **New feature flags** — none (D4); `web.uiconfig`/`BaseWebUiData` untouched.
- Changes to `app/components/attribute-mapping/**` and `pattern-drawing-for-mapping/**` (consumed by `iap`/`bdmp`) — logic is **re-implemented**, not imported.
- The relation-create wizard's step-2 **content** changes (attributes grid) other than the two overview fixes assigned to phase 4 (§1); relation page empty-state.
- Colors/theming rework, `canDeactivate`/`beforeunload` changes (only reuse), i18n re-organization, other modules (`iap`, `bdmp`, `bdmp` UI).
- Mock-only models: `accordion`/`single` layouts, `CONNECTIONS = []` mock data, toasts other than the listed ones.

---

## 11. OPEN items (with recommended defaults)

1. **OPEN-1 (Q9) — regex validation timing.** Neither mock nor Confluence specifies when «عبارت منظم» is validated (mock never validates; Confluence silent). **Recommended default**: validate on blur and again at save; block save with inline error `عبارت منظم معتبر نیست.` next to the input (browser `RegExp` compile check). Turning the switch off bypasses validation entirely.
   **OPEN-1b — condition `columnId` resolution**: the contract stores only `columnId` (a *source column*), but the UI picks an *entity text attribute*. **Recommended default**: local state keeps `{attributeGuid, regex}`; at persistence time resolve `columnId` from that attribute's current column mapping in the same binding; if the attribute is not (yet) mapped, persist the condition **without** dropping the micro-mapping by deferring: keep condition in local state and surface a save-time warning («شرط تفسیر برای مشخصهٔ بدون ستون ذخیره نشد.») rather than blocking creation of the ریزنگاشت. Flag for product confirmation at API-wiring stage.
2. **OPEN-2 (Q8 boundary) — special-case criterion precision.** Confluence: «در آن منبع بیشتر از یک ریزنگاشت تعریف شده باشد». **Recommended default**: count ریزنگاشت‌ها of the **two endpoint entities** that are bound to the **selected source**; if that count > 1 → show both dropdowns + the verbatim notice; count = 1 → auto-resolve silently; count = 0 for either side → inline error, Next disabled. (Mock shows the section unconditionally — that is a mock bug.)
3. **OPEN-3 (Q12) — key requirements beyond "both sides".** Contract permits multi-key (`isKey` per attribute, sample has 2) and imposes no minimum; technical review requires text/integer key types and both-side keys for relation mapping. **Recommended default**: tab 3 — allow zero keys at ریزنگاشت level (no artificial minimum; keys become mandatory only when a relation mapping consumes that ریزنگاشت, per the both-sides rule); tab 4 — block save if either side's selected ریزنگاشت has zero `isKey` attributes. **No upper limit** on key count.
4. **OPEN-4 — placement of «ایجاد موجودیت/رابطه بدون مشخصه».** Technical review says it is a ریزنگاشت option but neither Confluence faz3 nor the mock renders it. **Recommended default**: one switch in the tab-3 add/edit modal (entity case) and the same switch on wizard step 2 (relation case), default off, stored as `bindingOptions.createWithoutAttributes`; if product prefers, it can be dropped from phase 3 UI and kept as a state-only field (contract-compatible either way).
5. **OPEN-5 — `شناسه` column in the tab-4 grid.** The mock's (dead) grid includes a `شنасه`/`caseId` column after `#`; the target column list in the brief's brief omitted it. **Recommended default**: **include it** (parity with the phase-2 tab-2 grid and useful for support), narrow, monospace, non-essential (hide behind responsive shrink last).
6. **OPEN-6 — confirm text and dirty rule for hyperlinks.** Mock always confirms with an English browser-style string; Confluence only says «الرت مرورگر برای تغییرات ذخیره نشده»; Stage-1 approved `window.confirm` **based on current dirty**. **Recommended default (already applied in §4)**: confirm **only when dirty**, with the Persian text `MappingTabs.UnsavedChanges.Confirm`; never confirm when clean. Applies to tab-4 hyperlinks now and tab-2 hyperlinks in phase 4.
7. **OPEN-7 (§1.1) — default entity name.** Confluence «ایجاد موجودیت جدید» step 5 and the mock use plain **«موجودیت جدید» / «موجودیت معنایی جدید»** (no counter), while the current service appends an index («موجودیت جدید 1», `newEntityIndex`). **Recommended default**: keep the **existing indexed naming** (avoids duplicate names in the list and matches current behavior users already see); the Confluence wording describes the editable header default, which the user can rename anyway. Flag: if product wants exact Confluence wording, switch is one line in `addNewEntity()`/`addNewSemanticEntity()` but duplicates become possible.