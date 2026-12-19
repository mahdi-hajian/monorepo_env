# Design brief — Stage 2 (pipeline) — TECSDM-161198

Status: Stage 2 design-transparency output. **Do not implement from this file until Stage 3.**  
Story: **TECSDM-161198** — entity module only (`dm-entity-view`).  
Design source: local HTML mock `Web-master-html/WebUI/dm/Final version.html` (not Figma).  
Also read: `.scratch/TECSDM-161198/design-brief.md`, `.scratch/TECSDM-161198/spec.md`, Confluence overview `315839399`, mapping contract `315829784`, ADR `0002`, ADR `0003`, glossary `Web/WebUI/dm/CONTEXT.md`.  
Code baseline (Q1): uncommitted WebUI on `feature/TECSDM-161358-relation-mapping-state`.

**Winning rule (apply everywhere):**

1. **User / grill overrides win** over Confluence, spec, mock, and current code.
2. Else **Confluence / spec win** over the mock.
3. Else follow the mock for layout, copy, and interaction.
4. Current uncommitted code is the implementation baseline, not a design authority. Where it already matches the winning rule, keep it. Where it diverges, the winning rule is the target.

Glossary words to use in UI copy and this brief: **ریزنگاشت** (micro-mapping), **منبع داده**, **اتصال**, **رابطه** as a **relation instance**, **طرف اول / طرف دوم**. Never «لایه», «مرتبطین», or «case» in shipped copy.

---

## 0. Settled decisions (Q1–Q25) — not open

| Q | Decision |
|---|---|
| Q1 | Baseline = current uncommitted code. |
| Q2 | Mapping tabs flag = `OntologyMappingTabsNewUiEnabled`. Do not reintroduce `OntologyEntityRelationNewUiEnabled`. |
| Q3 | Tab-4 counter = mapping records of **this entity only**. |
| Q4 | Tab-4 «نام منبع» = warehouse / data-source name. |
| Q5 | Tab-4 «شناسه» = **relation type id** (`LinkWrapper.id`), same numeric id family as tab 2. |
| Q6 | Tab-4 hyperlinks look like entity-module tab 2 and use **`termeh-tag`**. |
| Q7 | Tab 4 has **no** loading/error panel. |
| Q8 | Link-binding `bindingGuid` = relation **instance** guid (ADR 0003). |
| Q9 | Saving a mapping for an already-mapped instance **silently overwrites** that record. |
| Q10 | Show **both** micro-mapping dropdowns only when **at least one side has >1** micro-mapping on the selected source. Auto-resolve a side with exactly 1. Block Next if a side has 0. |
| Q11 | Step-2 source list = warehouses where **both parties** have ≥1 micro-mapping. |
| Q12 | Always show «ایجاد رابطه بدون مشخصه» on wizard step 2, default off. |
| Q13 | Wizard step 3 = `MohaymenAgGrid` with spec columns. |
| Q14 | Preview labels are preview-only. Persist `bindings[].name` as the **relation type name**. |
| Q15 | Edit mode **locks step 1** to the opened relation instance. |
| Q16 | Mapping-wizard stepper stays **clickable**. |
| Q17 | Keep the uncommitted **3-step** create wizard, fixed size, inner scroll. Do **not** restore a missing attributes grid. |
| Q18 | Mapping-wizard other-side select = **non-semantic entities only**. |
| Q19 | Resolve warehouse name at **display** time via `ConnectionListPort`. Unresolved → «—». Do not persist a source name. |
| Q20 | Stepper clickable; **backward** jumps always allowed; **forward** jumps use the same gates as «مرحله بعد». |
| Q21 | `⇄` **disabled in edit**. |
| Q22 | Self-relation (both sides = current entity): **lock both** sides as «موجودیت فعلی». User only picks the relation. |
| Q23 | Step-1 relation labels: type name + first party → second party. If still colliding, append a short instance guid. |
| Q24 | Delete mapping immediately + toast «نگاشت حذف شد». **No confirm**. |
| Q25 | Step 3: inline error + «تلاش مجدد» if columns fail to load. |

Work stays on the **entity module**. The relation module (`dm-link-view`) is a hyperlink destination only.

---

## 1. Scope of this story

| In scope | Out of scope |
|---|---|
| Tab 2 «روابط» chrome + hyperlinks + operations (when the tab-2 new-UI flag is on) | Tab 3 «نگاشت مشخصه‌ها», Data References sidebar, micro-mapping modal |
| Tab 4 grid (all relation instances of this entity) | Relation-module pages beyond hyperlink landing |
| 4-step relation-mapping wizard | Entity-create wizard, flowchart, graph footer |
| Relation-create wizard **layout only** (Q17) | Restoring the mock’s 4-step create wizard / attributes grid |
| Consume existing `ConnectionListPort` | New HTTP for mapping persistence |
| Reuse `confirmLeaveIfDirty` / `DirtyLeaveConfirmerService` | A second leave-confirm implementation |

Prerequisite TECSDM-160893 already owns strip chrome, tab-3, tab-4 empty shells, and ConnectionListPort wiring (TECSDM-161357). This story fills tab 2 deltas, the tab-4 grid, and the mapping wizard.

---

## 2. Flags, visibility, page chrome

### 2.1 Flags (ADR 0002 + Q2)

| Surface | Flag | Extra condition |
|---|---|---|
| Tabs 3 and 4, mapping wizard, tab-4 strip `+` | `OntologyMappingTabsNewUiEnabled === true` | Non-semantic entity (`RelatedTabVisibilityService.isRelatedTabVisible` / `showRelatedTab`) |
| Tab 2 redesigned grid + 3-step create wizard | `OntologyAttributesAndRelatedTabsNewUiEnabled === true` | Tab 2 itself still hidden for semantic entities |

Missing key = `false`. Mapping flag off ⇒ today’s two-tab page, **no new mapping DOM**, saved `mappingDefinition` untouched.

Tab 2 redesign and mapping tabs are **independent**. Tab 2 can show the new grid while tabs 3/4 are hidden, and the reverse.

### 2.2 Entity page layout (mock + current)

RTL page. Far-right icon rail, entity sidebar, main stage:

1. Entity header (existing).
2. `termeh-tabset` strip.
3. Active tab viewport, stretched to the bottom of the stage.
4. Existing toolbar (save / graph). Mock footer «دریافت گراف» is chrome only — reuse `toolbar.component` + `ViewGraphOverlayComponent`. Do not build a second graph viewer.

Mock HTML comments still say «THREE TABS: مشخصه‌ها \| نگاشت \| مرتبطین». **Confluence wins:** four tabs when the mapping flag is on, tab 2 named **«روابط»**.

### 2.3 Tab strip

| # | Persian title | Count |
|---|---|---|
| 1 | `مشخصه‌ها ({{count}})` | attributes of the selected entity |
| 2 | `روابط ({{count}})` | relation instances of the selected entity |
| 3 | `نگاشت مشخصه‌ها ({{count}})` | micro-mappings of the selected entity |
| 4 | `نگاشت روابط ({{count}})` | **mapping records of this entity only (Q3)** |

Mock `renderLayerTabsBar` counts tab 4 as relation instances whose **type** has any layer with `sourceId`. That is type-level and wrong. Spec + Q3 win: count link bindings whose `bindingGuid` matches a relation instance of **this** entity.

Current baseline bug: `main-menu` `_relationMappingCount` sums **all** link bindings in the model. Target: entity-scoped count (the tab component already has `RelationMappingCounterService.countForEntity`; the strip must use the same rule).

Strip `+` at the inline-end of the tab row, with a 2px vertical bar before it (mock + Confluence). Per active tab:

| Active tab | Button | Opens |
|---|---|---|
| 1 | add attribute (existing) | add attribute row |
| 2 | `افزودن رابطه` | relation-create wizard |
| 3 | none | — |
| 4 | `افزودن نگاشت رابطه`, **only if this entity has ≥1 relation** | mapping wizard in **create** mode, step 1 empty except current entity locked on طرف اول |

Current baseline: strip extra content is gated on `hasMappingTabs()`. If the tab-2 new-UI flag is on and the mapping flag is off, tab 2 still needs its strip `+` (header `+` is already gone on the new grid). Target: show strip `+` whenever the active tab’s own flag requires it.

Clamp `selectedTabIndex` when hidden tabs shrink the list.

---

## 3. Tab 2 — «روابط» (entity module)

Flag: `OntologyAttributesAndRelatedTabsNewUiEnabled`. When off, keep today’s `relation-table`.

### 3.1 Layout

Full-height `MohaymenAgGrid` (`enableRtl`), one row per relation instance of the selected entity. No `+` / `✕` in the column header (moved to strip / operations).

### 3.2 Columns (mock + Confluence)

| # | Column | Data / behavior |
|---|---|---|
| 1 | `#` | row index + 1; narrow; no sort/filter |
| 2 | `شناسه` | relation type id (`LinkWrapper.id`); narrow |
| 3 | `طرف اول` | current entity → **bold, not clickable**; otherwise hyperlink |
| 4 | `نوع رابطه` | always hyperlink to that relation type page |
| 5 | `طرف دوم` | same rule as طرف اول |
| 6 | `دو جهته` | tick when true, dash when false (Confluence: tick only; mock uses `✓` / `—`) |
| 7 | `عملیات` | icon `✎` «ویرایش» and `✕` «حذف رابطه»; no text label «ویرایش» |

Current new grid already has this column set. Bidirectional cell uses a Termeh tick / `-`.

### 3.3 Hyperlinks (Confluence + spec + Q6)

- Clickable chips: entity name (except current) and relation type.
- Visual: same as entity-module tab 2, implemented with **`termeh-tag`** (Q6). Current baseline uses `mohaymen-button` text+external-link icon. Target for **both** tab 2 and tab 4: clickable `termeh-tag` chips, ellipsis + tooltip of the full name, `title` / `aria-label`:
  - entity: `رفتن به مشخصه‌های {{name}}`
  - relation: `رفتن به صفحه رابطه {{name}}`
- Current entity: bold text, not a tag, not clickable.
- Click → `DirtyLeaveConfirmerService.confirmIfDirty()` **only when dirty** → `window.confirm` with `تغییرات شما ممکن است ذخیره نشده باشد. آیا صفحه را ترک می‌کنید؟`. Clean model → navigate immediately.
- Navigate in the **same browser tab** with shared query param `?guid=`:
  - entity name → `/dm/entities?guid=<entityGuid>`
  - relation type → `/dm/links?guid=<linkTypeGuid>`
- Destination page selects that guid on load (`selectByGuidFromRoute`). Invalid / missing guid → page default selection.
- Mock uses English `Leave site?...` and, for some paths, `window.open(..., '_blank')`. **Confluence + spec win:** Persian confirm, same tab, `?guid=`.

### 3.4 Empty / loading / error

| State | Content |
|---|---|
| No relations | Empty title. Mock: `این موجودیت در هیچ رابطه‌ای مشارکت ندارد.` Current i18n: `موجودیت «{{name}}» در هیچ رابطه‌ای مشارکت ندارد` + `افزودن رابطه`. Keep current i18n (baseline + already shipped). |
| Has relations | Grid |
| Loading / error | No dedicated tab-2 panel in mock or spec. Grid is local model data. |

### 3.5 Row actions

- `✎` opens the **existing** relation-create wizard in edit mode, prefilled (Q17: 3-step wizard).
- `✕` deletes **that relation instance** the same way as today (valid-mapping row). This is tab 2, not tab 4. Current delete is immediate (no mock-style «هشدار» impact modal). Keep current delete behavior unless product later asks to restore the mock warning.

### 3.6 Dynamic column size

Confluence: columns size to content; hyperlink chips grow when other columns can shrink; otherwise ellipsis + tooltip with the full name.

---

## 4. Relation-create wizard (tab 2)

**Q17 user override wins over Confluence/spec/mock.** The mock and Confluence describe a **4-step** wizard whose step 2 is a relation-attributes grid that must stretch and scroll. The uncommitted product wizard is **3 steps** and has **no attributes grid**. Keep that.

### 4.1 Shell

- `termeh-modal`, title create `ساخت رابطه جدید` / edit `ویرایش رابطه {{name}}`.
- Vertical `termeh-stepper` on the inline-start side.
- **Fixed size across steps** (current: width `48rem`, body block-size `28rem`, inner content `overflow: auto`). Switching steps must not resize the modal.
- Footer: `مرحله قبل` (hidden on step 1) / `مرحله بعد` (hidden on last step) / `ذخیره` (last step).
- Stepper is clickable in the current baseline. Q16/Q20 apply to the **mapping** wizard; leave create-wizard stepper as in the baseline unless a later stage finds a product conflict.

### 4.2 Steps (shipped 3-step flow)

| Step | Title (current i18n) | Content |
|---|---|---|
| 1 | `نوع ارتباط` | Radio: existing type vs new type. Existing → searchable select of relation types. New → name input. **Edit locks this step.** |
| 2 | `طرفین ارتباط` | طرف اول / `⇄` / طرف دوم. Current entity locked with badge `موجودیت فعلی` (`termeh-tag` already used here). Other side searchable select. Toggle `ارتباط دوطرفه`. |
| 3 | `پیش‌نمایش` | Two party cards, center `termeh-tag` with relation name, connector, `ارتباط دوطرفه` / `ارتباط یک‌طرفه`. Save disabled until both parties and a type/name exist. |

Mock step 2 attributes grid (شناسه، نام، نوع، استفاده، اجباری، محدودیت مقادیر، مقادیر مجاز، عملیات) is **not restored** (Q17). Confluence “stretch the step-2 grid to the footer and scroll inside” therefore has **no grid to apply to**. The remaining layout duties are: **fixed wizard size** and **inner scroll of the step body**.

### 4.3 Parties / lock / swap (create wizard)

- Lock by **value** (current entity guid), not by slot. `⇄` moves the locked entity between slots.
- Self-relation: current create wizard keeps one locked side via `_lockedSidePreference` so the user can still swap. Mapping-wizard self-relation is different (Q22).
- Other-side list: `getValidMappingParties()` already returns non-semantic entities on the entity page (Q18 aligned).
- Edit: type step locked; parties remain editable in the current create wizard (this is **not** mapping-wizard Q15).

### 4.4 Copy still used

Keep current `DataModelDesign.Relation.CreateWizard.*` keys. Do not switch titles back to mock «نوع رابطه» unless i18n is intentionally revised; baseline copy is already in product.

---

## 5. Tab 4 — «نگاشت روابط»

Container: `app-relation-mapping-tab` + `app-relation-mapping-grid`. Visible only with mapping flag + non-semantic entity.

### 5.1 When the grid appears

| Condition | UI |
|---|---|
| Entity has **no** relation instances | `هیچ رابطه‌ای برای این موجودیت ثبت نشده است.` + button `رفتن به تب روابط` (switch strip index; no route change) |
| Relations exist, **zero** mapping records | Title only: `برای روابط ایجاد شده نگاشت تعریف کنید.` **No button** (spec/Confluence). Mock adds `+ افزودن نگاشت رابطه` here — **spec wins**. Strip `+` remains the add entry. |
| ≥1 mapping record | Grid of **all** relation instances of this entity, mapped or not |

Mock grid lists **only mapped** instances. **Spec wins:** one row per relation instance.

### 5.2 Columns (spec + Q4 + Q5)

| # | Column | Behavior |
|---|---|---|
| 1 | `#` | row number, narrow, no sort/filter |
| 2 | `شناسه` | **relation type id** (Q5), monospace, narrow; last candidate to hide on shrink |
| 3 | `طرف اول` | hyperlink `termeh-tag` unless current entity → bold plain text |
| 4 | `نوع رابطه` | hyperlink `termeh-tag` → relation type page |
| 5 | `طرف دوم` | same as طرف اول |
| 6 | `نام منبع` | warehouse/source **name** resolved at display (Q4, Q19); unmapped or unresolved → `—` |
| 7 | `عملیات` | `✎` `ویرایش نگاشت`; `✕` `حذف نگاشت` **only if the row has a mapping** |

Mock live grid columns are `# | رابطه | طرف اول | طرف دوم | منبع داده | عملیات` and only mapped rows. **Spec wins** on columns and row set.

Hyperlink flow = tab 2 (same confirm, same `?guid=`, same `termeh-tag` look). Dynamic chip size = Confluence.

### 5.3 Row actions

- Mapped row `✎` → mapping wizard **edit**, step 1 locked to that instance (Q15), fields prefilled from the link binding.
- Unmapped row `✎` → mapping wizard **create**, prefilled with that instance (parties + relation).
- Unmapped row: hide `✕`.
- Mapped row `✕` → delete **only** the link binding (`bindingGuid` = instance guid). Relation instance stays. Toast `نگاشت حذف شد`. Counter −1. Model dirty. **No confirm** (Q24). Mock toast is `نگاشت رابطه حذف شد`; **spec wins:** `نگاشت حذف شد`.
- Mock `deleteRelationMapping(relTypeId)` clears **all layers of the type**. Dead / wrong. Spec + ADR 0003 win: delete one instance mapping.

### 5.4 Loading / error (Q7 override)

Spec US 22 asked for inline skeleton + error/retry on tab 4. **Q7 wins:** no tab-4 loading/error panel. Rows come from local model state. Warehouse names resolve asynchronously (Q19); until resolved, or if lookup fails, show `—`. Do not block the grid on ConnectionListPort.

### 5.5 Source name resolution (Q4, Q19)

Binding stores `sourceDetails.warehouseId` (and `connectionId`). It does **not** store a warehouse name.  
Current baseline `RelationMappingGridRowsBuilderService` puts `mapping.name` into `sourceDisplayName`. That is wrong after Q14 (`name` = relation type name). Target: look up warehouse name from ConnectionListPort (cache allowed); fallback `—`.

---

## 6. Four-step relation-mapping wizard

Component: `app-relation-mapping-wizard`. Opened from tab-4 strip `+` (create) or grid `✎` (edit or create-prefilled).

### 6.1 Shell

- `termeh-modal`. Titles: create `افزودن نگاشت روابط`, edit `ویرایش نگاشت روابط`.
- Subtitle `گام {{n}} از 4`.
- Vertical clickable stepper (Q16) with labels `تعیین رابطه` / `انتخاب منبع` / `نگاشت مشخصه‌های رابطه` / `پیش‌نمایش`.
- **Fixed size** equal to the tallest step (step 2 with both micro-mapping dropdowns + notice + createWithoutAttributes). Current baseline: width `52rem`, body `32rem`, inner scroll. Keep fixed; do not grow when the special case appears.
- Footer: `مرحله قبل` hidden on step 1; `مرحله بعد` hidden on step 4; `ذخیره` only on step 4.
- Mock footer uses `→ مرحله قبل` / `مرحله بعد ←`. Product uses Termeh buttons without those arrows. Keep Termeh.

### 6.2 Stepper jumps (Q16 + Q20)

- Clicking the current step: no-op.
- Clicking a **previous** step: always allowed.
- Clicking a **later** step: allowed only if every intervening «مرحله بعد» gate would pass. Otherwise stay put (same as a disabled Next).
- Current baseline: `[clickable]="false"` and `onStepIndexChange` jumps freely if it were enabled. Target: clickable **and** gated.

### 6.3 Step 1 — «تعیین رابطه»

Header copy (mock = spec):  
`گام ۱` / `تعیین رابطه` / `طرفین رابطه و نوع رابطه بین آن‌ها را مشخص کنید.`

Layout: `طرف اول` | `⇄` | `طرف دوم`, then `نوع رابطه معتبر بین طرفین`.

**Create mode**

- Current entity locked on whichever side it occupies: locked box, `aria-disabled`, label `موجودیت فعلی`. Mock also shows `❖` and `🔒`. Product: locked field + Termeh lock affordance; badge may reuse `termeh-tag` as on the create wizard.
- Other side: select of **non-semantic entities** (Q18), placeholder `-- انتخاب طرف اول --` / `-- انتخاب طرف دوم --`.
- `⇄` swaps first/second (contract `firstNode`/`secondNode`). Does not unlock the current entity. After swap **or** any side change: rebuild the valid-relation list **and reset** the relation selection. Mock swap does **not** reset — spec bugfix wins.
- Self-relation (Q22): if both sides are the current entity, **lock both**. User only chooses the relation. Mock/create-wizard “one locked side” rule does not apply here.
- Relation field lists **instances** already defined between the two parties, either orientation (Confluence §90). Options are instances, not types.
- Duplicate type names (Q23): label `{{typeName}} — {{firstParty}} → {{secondParty}}`. If two instances still collide, append a short instance guid.
- Empty list after both sides chosen: `هیچ رابطه‌ای بین این دو موجودیت در تب «روابط» تعریف نشده است.` Mock still says «مرتبطین» — **Confluence wins**.
- Next gate: other side selected **and** a relation instance selected. Self-relation: both sides already filled; still need a relation.

**Edit mode (Q15, Q21)**

- Step 1 locked to the opened instance: parties, swap, and relation select disabled / non-interactive.
- `⇄` disabled.
- User may still **view** step 1 and jump forward if later gates pass.
- Opening from an unmapped row is **create**, not edit: step 1 stays editable except the current-entity lock.

Current baseline: `isEdit` is inferred from `request.mapping`, but step 1 controls are not disabled and swap stays enabled. Target: lock when `request.mapping` is present.

### 6.4 Step 2 — «انتخاب منبع»

Header: `گام ۲` / `انتخاب منبع` / `جدول یا منبع داده‌ای که برای نگاشت رابطه استفاده می‌شود را انتخاب کنید.`

Field order:

1. `انتخاب اتصال` — same ConnectionListPort list as tab 3. Placeholder `-- انتخاب اتصال --`. Empty list hint: `هیچ اتصالی تعریف نشده است، لطفا ابتدا اتصال مد نظر خود را تعریف کنید.` Everything below stays disabled until a connection is chosen.
2. `انتخاب جدول / منبع داده` — placeholder `-- انتخاب منبع داده --`. Notice: `در این لیست صرفا منابعی که شامل اطلاعات طرفین رابطه انتخابی است، نمایش داده می‌شود.`  
   **Q11:** keep a warehouse only if **both** parties have ≥1 micro-mapping on it. Mock lists every `DATA_SOURCES` row unfiltered — spec + Q11 win.
3. **Special case (Q10)** — after a source is chosen:
   - If **either** side has **>1** micro-mapping on that source → show **both** dropdowns `طرف اول: {{name}}` and `طرف دوم: {{name}}` with `-- انتخاب ریزنگاشت --`, then the verbatim notice  
     `در منبع انتخابی چندین نگاشت مختلف تعریف شده است، لطفا نگاشت مد نظر خود را به ازای هر موجودیت انتخاب کنید.`
   - A side with exactly 1 micro-mapping is auto-selected even while the dropdowns are visible.
   - A side with 0 → inline error (current copy: `برای این طرف روی منبع انتخابی ریزنگاشتی تعریف نشده است.`) and Next disabled.
   - If **neither** side has >1 → hide both dropdowns and the notice; auto-resolve each side’s single micro-mapping.
   - Mock always shows the two dropdowns and lists **all** layers of the entity, not source-filtered. **Spec + Q10 win.**
4. Switch `ایجاد رابطه بدون مشخصه`, default off, **always visible** (Q12) → `bindingOptions.createWithoutAttributes`.

Loading / error for connections and sources: **inline in the step body** (spinner/text + `تلاش مجدد`). No page-level spinner.

Next gate: connection + source + both sides resolved to a micro-mapping guid.

Changing connection clears source and bindings. Changing source re-resolves bindings.

### 6.5 Step 3 — «نگاشت مشخصه‌های رابطه»

Header: `گام ۳` / `نگاشت مشخصه‌های رابطه` / `مشخصه‌های رابطه را به ستون‌های منبع داده نگاشت کنید.`

- Rows = attributes of the **relation type**, not either entity (glossary).
- Grid = `MohaymenAgGrid` (Q13), `enableRtl`. Current baseline is a hand-rolled name/type/select list — replace it.
- Columns: `#` | `شناسه` | `نام مشخصه` | `نوع` | `ستون در منبع داده`.
- Column select: **type-compatible columns only**, reuse phase-3 `MappingColumnTypeBucketerService` (do not reimplement). Placeholder `-- ستون {{type}} ({{count}}) --`.
- Empty: no relation attributes → `مشخصه‌ای برای این رابطه تعریف نشده است`. No source → `منبع داده‌ای انتخاب نشده است`.
- Column load failure (Q25): inline `خطا در دریافت اطلاعات. دوباره تلاش کنید.` + `تلاش مجدد`. Current `loadColumns` has no error path.
- Next is **not** gated. Partial mapping allowed. Unmapped attributes are omitted from `attributes[]`.

### 6.6 Step 4 — «پیش‌نمایش»

Header: `گام ۴ • تایید نهایی` / `پیش‌نمایش نگاشت رابطه` / `اطلاعات نگاشت را بررسی کرده و در صورت تایید ذخیره کنید.`

Preview (mock layout, product tokens):

- Box `طرف اول`: selected micro-mapping **name** of that side; editable label input, default = party name.
- Center pill: relation **type** name; connector + arrow; warehouse name in monospace; `{{count}} مشخصه نگاشت‌شده`.
- Box `طرف دوم`: mirrored.

**Q14:** label inputs are preview-only. Persist `bindings[].name` = relation type name. Current baseline `buildDraft` uses `firstLabel || relation.linkName` — stop persisting the edited labels.

Save:

1. Validate **both** selected micro-mappings have ≥1 `isKey` attribute; keys only text/integer. Fail → inline `طرف اول و طرف دوم باید کلید داشته باشند.` Stay on step 4.
2. Upsert link binding (`bindingGuid` = instance guid). If that instance already has a mapping, **overwrite silently** (Q9).
3. Close wizard, toast `نگاشت رابطه ذخیره شد`, mark dirty, refresh entity-scoped tab-4 counter.
4. Mock toast `نگاشت مرتبطین ذخیره شد` — spec wins.

`firstNode` / `secondNode` = `{ linkNodeKind: "bindingDerived", bindingGuid: <that side’s micro-mapping guid> }`. Swap changes which side is first vs second.

---

## 7. Data shown and persistence

Local `mappingDefinition` only. No mapping HTTP in this story. All mutations go through store/service handlers so toolbar save, `beforeunload`, and `canDeactivate` keep working.

| UI | Stored as |
|---|---|
| Tab-4 row | One relation **instance** (`LinkWrapper.guid`) ± its link binding |
| Tab-4 counter | Count of those instances that have a binding (this entity) |
| Wizard save | `elements[]` `elementKind:"link"`, `elementGuid` = **relation type** guid; one binding per mapped **instance** |
| `bindingGuid` | **instance guid** (Q8 / ADR 0003) |
| `name` | relation type name (Q14) |
| `sourceDetails` | `{ sourceKind:"bdmp", connectionId, warehouseId }` |
| `firstNode` / `secondNode` | `bindingDerived` + chosen micro-mapping `bindingGuid` |
| Step-3 pairs | `{ attributeGuid, columnId }` (link attributes have no `isKey` requirement) |
| Create-without-attributes | `bindingOptions.createWithoutAttributes` |
| `position` | omit |

One mapping record per instance. Second save replaces the first.

Type compatibility (reuse phase 3): bucket columns by `column.type`; text-family columns (`ngramText`, `keywordText`, `notIndexedText`) also count as `text`. Selects never offer incompatible columns.

---

## 8. Empty / loading / error summary

| Surface | Empty | Loading | Error |
|---|---|---|---|
| Tab 2 | no-relations empty + add | none (local) | none |
| Tab 4 | two distinct empties (§5.1) | **none (Q7)** | **none (Q7)**; unresolved source name `—` |
| Create wizard | n/a | n/a | save gated on preview |
| Mapping step 2 | empty connection hint; 0-micro-mapping side error | inline in step | inline + retry |
| Mapping step 3 | no attributes / no source | optional inline while columns load | inline + retry (Q25) |
| Mapping step 4 | — | — | both-sides keys message |

---

## 9. RTL, Termeh, theme, a11y

- Page and grids are RTL (`enableRtl` on AG Grid). Use logical CSS (`margin-inline-start`, `inset-inline-end`). Mock `border-left` on the wizard nav is physical — do not copy.
- Termeh first: `termeh-tabset`, `termeh-modal`, `termeh-stepper`, `termeh-select`, `termeh-toggle`, **`termeh-tag`** for hyperlink chips (Q6), Termeh buttons/icons.
- Grids: `MohaymenAgGridComponent` only. No hand-rolled step-3 table.
- Colors: DM / Termeh tokens only. Never copy mock `#0f172a`, `#2d7098`, `#fffbeb`, gradients.
- Type: `rem`, base 14. Light and dark must work; no hardcoded `#fff` in new styles.
- a11y: icon buttons need `title` + `aria-label` (`ویرایش نگاشت`, `حذف نگاشت`, `ویرایش`, `حذف رابطه`). Locked mapping side: `aria-disabled` + `موجودیت فعلی`. Ellipsis cells: tooltip with full value. Stepper announces `گام n از 4`. Focus order follows field order.
- i18n: all strings in `dm/assets/i18n/dm/fa-IR.json` + `en-US.json` under `DataModelDesign.*`. No Persian literals in templates/TS. Add keys for Q23 labels and any missing step-3 column-error copy. Reuse existing MappingTabs keys listed in the earlier brief §9 where they already match.

---

## 10. Edge cases

- Semantic entity: tab 2 hidden; tabs 3/4 hidden; mapping wizard unreachable.
- Mapping flag off: no tab 4, no mapping wizard, no tab-4 `+`. Tab 2 follows its own flag.
- Self-relation mapping: both sides locked; relation list = instances whose both parties are this entity.
- Other side is semantic: not offered (Q18).
- Source with micro-mappings on only one party: excluded from the list (Q11).
- 1+1 micro-mappings: no dropdowns; auto-resolve (Q10).
- 2+1: both dropdowns; side with 1 preselected.
- 0 on a side after a source somehow selected: inline error, Next blocked.
- Edit mapping: step 1 frozen; later steps editable; save overwrites the same `bindingGuid`.
- Create from `+` and pick an already-mapped instance: silent overwrite (Q9).
- Delete mapping: instance remains on tab 2 and as an unmapped tab-4 row (if at least one other mapping still exists; if it was the last mapping, tab 4 returns to the “relations exist, no mappings” empty).
- Delete last relation instance: tab 4 returns to the no-relations empty; strip `+` hides.
- Preview label edits discarded on close/save (Q14).
- Warehouse renamed or list unavailable: tab 4 shows `—` until/unless the name resolves (Q19).
- Incompatible column after a type change: drop that pair (same rule as tab 3) and mark dirty.
- Hyperlink while dirty: confirm; Cancel stays on the page.
- `?guid=` missing/invalid: destination keeps its default selection.

---

## 11. Mock vs spec vs grill — conflict table

| Topic | Mock | Spec / Confluence | Grill / user | **Winner** |
|---|---|---|---|---|
| Design file | `Final version.html` | earlier briefs cited `ontology-ui-updated(77).html` | this stage uses Final version | Final version mock, then winning rule |
| Tab-2 name | leftover «مرتبطین» in comments / empty wizard copy | «روابط» | — | Confluence |
| Tab-4 flag name in old spec | — | `OntologyEntityRelationNewUiEnabled` | `OntologyMappingTabsNewUiEnabled` | Q2 / ADR 0002 |
| Tab-4 counter | instances whose **type** has a sourced layer | mapping records | this entity only | Q3 |
| Tab-4 rows | mapped instances only | all instances of this entity | — | Spec |
| Tab-4 columns | `# رابطه طرف اول طرف دوم منبع داده عملیات` | `# شناسه طرف اول نوع رابطه طرف دوم نام منبع عملیات` | شناسه = type id; نام منبع = warehouse name | Spec + Q4 + Q5 |
| Tab-4 empty “no mappings” | title + add button | title only | — | Spec |
| Tab-4 ✕ | clears type layers | delete mapping record only | toast only, no confirm | Spec + Q24 |
| Tab-4 loading/error | none | inline skeleton + retry | no panel | **Q7** |
| Hyperlink confirm | English, dirty-only | Persian, dirty-only, same tab | look like tab 2 + `termeh-tag` | Spec + Q6 |
| Hyperlink target | mock sometimes new tab | same tab `?guid=` | — | Spec |
| Create wizard steps | 4, with attributes grid | 4 + stretch/scroll step-2 grid | keep 3-step, fixed size/scroll, no attributes grid | **Q17** |
| Mapping wizard size | ~780px, content-driven | fixed = tallest step | keep baseline fixed 52rem / 32rem | Spec + Q17 spirit |
| Step-1 empty copy | «تب مرتبطین» | «تب روابط» | — | Confluence |
| Step-1 swap reset | swap does not reset relation | reset on swap and side change | edit disables swap | Spec + Q21 |
| Step-1 other side | all entity names | entity names | non-semantic only | Q18 |
| Self-relation | lock by current name, one side | lock by value | both sides locked | **Q22** |
| Duplicate relation names | type title only | instance list | disambiguate parties (+ guid) | Q23 |
| Step-2 sources | unfiltered `DATA_SOURCES` | filter to parties’ sources | both parties ≥1 micro-mapping | Q11 |
| Step-2 dropdowns | always shown, all layers | only if >1 micro-mapping | per-side >1 rule | Q10 |
| createWithoutAttributes | absent | “if shown” | always show, default off | **Q12** |
| Step 3 UI | HTML table | spec columns | AG Grid | Q13 |
| Step 3 column errors | none | silent in spec | error + retry | **Q25** |
| Preview labels | editable | editable in spec | not persisted; name = type name | **Q14** |
| Save toast | `نگاشت مرتبطین ذخیره شد` | `نگاشت رابطه ذخیره شد` | — | Spec |
| Overwrite | type-level layer upsert | one record per relation | silent overwrite | Spec + Q9 |
| `bindingGuid` | mock layer id | spec earlier said uuid | instance guid | **Q8 / ADR 0003** |
| Mapping stepper | freely clickable, Next ungated | Next gated | clickable + forward gated | Q16 + Q20 |
| Edit step 1 | mock still editable | spec silent | lock step 1 | **Q15** |
| Colors / لایه / case | mock chrome | glossary | — | Glossary + DM palette |

---

## 12. Baseline gaps (uncommitted code vs this brief)

Keep what already matches. Stage 3+ must close at least:

1. Tab-4 **strip counter** is model-wide; make it entity-scoped (Q3).
2. Tab-4 **نام منبع** currently shows `mapping.name`; resolve warehouse name, fallback `—` (Q4, Q19).
3. Hyperlink cells use `mohaymen-button`; switch tab 2 and tab 4 to **`termeh-tag`** chips (Q6).
4. Mapping wizard stepper is not clickable (Q16/Q20).
5. Edit mode does not lock step 1 or disable swap (Q15, Q21).
6. Step-1 option labels are type name only (Q23).
7. Step 3 is a list, not AG Grid; `loadColumns` has no error/retry (Q13, Q25).
8. Save persists preview `firstLabel` (Q14).
9. Confirm Q22 self-relation: baseline lock-by-guid already locks both sides if both guids equal the current entity; keep that and disable swap in edit.
10. Strip `+` extra content is tied to the mapping flag; tab-2 new UI still needs its own strip add when mapping tabs are off.
11. Do not add a tab-4 loading/error panel even though spec US 22 asked for one (Q7).
12. Do not restore the create-wizard attributes grid (Q17).

---

## 13. Components (target map)

| Surface | Component |
|---|---|
| Strip | `main-menu` + `termeh-tabset` |
| Tab 2 new | `entity-relation-grid` + hyperlink cell (`termeh-tag`) + bidirectional cell + action buttons |
| Tab 2 legacy | `relation-table` (flag off) |
| Create wizard | `relation-create-wizard` (3 steps) |
| Tab 4 | `relation-mapping-tab` + `relation-mapping-grid` |
| Mapping wizard | `relation-mapping-wizard` + `termeh-stepper` + step-3 AG Grid |
| Leave confirm | `DirtyLeaveConfirmerService` + `MappingHyperlinkNavigatorService` |
| Lists | `ConnectionListPortService` |
| State | `MicroMappingDefinitionStoreService` / link upsert + delete services |

---

## 14. Out of scope (explicit)

Relation-module redesign, tab 3, new flags, mapping persistence HTTP, graph UI, mock m1–m5 switcher, mock colors, restoring create-wizard attributes, tab-4 loading panel, confirm-on-delete-mapping, persisting preview labels.
