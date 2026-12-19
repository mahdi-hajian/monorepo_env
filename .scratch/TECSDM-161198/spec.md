# Spec: فاز ۴ — تب «نگاشت روابط»: گرید + ویزارد ۴گامه + تغییرات تب ۲ (TECSDM-161198)

Status: ready-for-agent
Jira: TECSDM-161198
Local: `.scratch/TECSDM-161198/` · tickets: [`tickets.md`](tickets.md) · prerequisite: [`../TECSDM-160893/`](../TECSDM-160893/)
Stage: 3 (pipeline). Source of truth for this rewrite: Stage-2 brief [`design-brief-pipeline-stage2.md`](design-brief-pipeline-stage2.md), grill Q1–Q25, ADR 0002, ADR 0003, glossary `Web/WebUI/dm/CONTEXT.md`.
Work is **entity module only**. Relation module is a hyperlink destination only.

## رابطه با سایر فازها

این فایل، specِ **فقط TECSDM-161198** از انتقال نگاشت به ماژول مدل‌داده است. مرز با استوری قبلی `TECSDM-160893`:

- **استوری قبلی (`TECSDM-160893`)**: کروم نوار تب، تب ۳ «نگاشت مشخصه‌ها»، حالت‌های خالی تب ۴، `confirmLeaveIfDirty` / `DirtyLeaveConfirmerService`، و سیم‌کشی `ConnectionListPort` در `TECSDM-161357`.
- **این استوری**: تغییرات تب ۲ «روابط»، **کل گرید تب ۴**، **ویزارد ۴گامه نگاشت روابط**، و بستن شکاف‌های بِریف مرحله ۲ روی خط مبنای کد uncommitted (Q1).
- helper تغییرات ذخیره‌نشده از استوری قبلی مصرف می‌شود؛ پیاده‌سازی دوم ساخته نمی‌شود.

## Problem Statement

طراح دیتامدل روی صفحهٔ موجودیت می‌تواند روابط را در تب «روابط» ببیند، اما هنوز نمی‌تواند **نگاشت روابط** را کامل و درست مدیریت کند: شمارندهٔ تب ۴ ممکن است نگاشت‌های کل مدل را بشمارد، ستون «نام منبع» نام انبار را نشان ندهد، هایپرلینک‌ها ظاهر تب ۲ با `termeh-tag` ندارند، ویزارد نگاشت در حالت ویرایش گام ۱ را قفل نمی‌کند، استپر ویزارد نگاشت قابل کلیک و گیت‌دار نیست، گام ۳ گرید AG نیست و خطای بارگذاری ستون را نشان نمی‌دهد، و ذخیره ممکن است برچسب پیش‌نمایش را به‌جای نام نوع رابطه بنویسد. بدون این‌ها، رابطه‌های تعریف‌شده به منبع داده وصل نمی‌شوند و رکورد نگاشت قابل ویرایش/حذف مطمئن نیست.

## Solution

روی ماژول موجودیت، با دو فلگ مستقل:

- تب ۲ و ویزارد ساخت رابطه وقتی `OntologyAttributesAndRelatedTabsNewUiEnabled === true`.
- تب‌های ۳/۴، ویزارد نگاشت، و `+` نوار تب ۴ وقتی `OntologyMappingTabsNewUiEnabled === true` و موجودیت غیرمعنایی است.

1. **تب ۲ «روابط»**: گرید تمام‌قد؛ ستون عملیات آیکونی؛ نام موجودیت غیرجاری و نوع رابطه به‌صورت چیپ `termeh-tag`؛ confirm فقط هنگام dirty؛ ناوبری همان تب با `?guid=`.
2. **ویزارد ساخت رابطه**: همان جریان ۳گامهٔ خط مبنا، اندازهٔ ثابت، اسکرول داخلی؛ گرید مشخصه‌های ماک بازسازی نمی‌شود (Q17).
3. **گرید تب ۴ «نگاشت روابط»**: یک سطر برای هر **نمونه رابطه** این موجودیت؛ شمارنده = رکوردهای نگاشت همین موجودیت؛ «شناسه» = شناسه نوع رابطه؛ «نام منبع» = نام انبار در زمان نمایش؛ حذف فقط رکورد نگاشت، بدون confirm.
4. **ویزارد ۴گامه نگاشت روابط**: تعیین رابطه ← انتخاب منبع ← نگاشت مشخصه‌های رابطه ← پیش‌نمایش؛ `bindingGuid` = guid نمونه رابطه؛ ذخیرهٔ تکراری همان نمونه را بی‌صدا بازنویسی می‌کند.

دادهٔ نگاشت همان `mappingDefinition` محلی است. لیست اتصال/منبع/ستون از `ConnectionListPort` موجود می‌آید. HTTP جدید برای persistence نگاشت در این استوری نیست.

## User Stories

1. As a data-model designer, I want the entity page to keep working from the current uncommitted WebUI baseline, so that this story closes remaining gaps instead of restarting the mapping UI.
2. As a data-model designer, I want mapping tabs to appear only when `OntologyMappingTabsNewUiEnabled` is on, so that the shipped mapping flag stays the single switch for tabs 3 and 4.
3. As a current-module user, I want the old flag key `OntologyEntityRelationNewUiEnabled` to stay unused, so that a removed key cannot silently hide or show mapping tabs.
4. As a data-model designer, I want tab 2 redesign to follow `OntologyAttributesAndRelatedTabsNewUiEnabled` independently of the mapping flag, so that I can see the new relations grid even when mapping tabs are hidden, and the reverse.
5. As a data-model designer, I want a missing flag key to behave as off, so that production stays on today’s UI until the flag is explicitly enabled.
6. As a data-model designer, I want mapping tabs hidden for a semantic entity, so that tab 2’s non-semantic rule also gates tabs 3 and 4 and the mapping wizard.
7. As a current-module user, I want the mapping flag off to render today’s two-tab page with no new mapping DOM, so that saved `mappingDefinition` stays untouched.
8. As a data-model designer, I want the tab strip to show four counted titles when mapping tabs are visible: مشخصه‌ها، روابط، نگاشت مشخصه‌ها، نگاشت روابط, so that I can see how many items each tab holds.
9. As a data-model designer, I want tab 4’s count to equal mapping records of **this entity only**, so that mappings of other entities do not inflate the number.
10. As a data-model designer, I want the strip `+` to sit at the inline-end of the tab row with a 2px vertical bar before it, so that add actions stay in the phase-3 chrome.
11. As a data-model designer, I want tab 2’s strip `+` «افزودن رابطه» to remain available when the tab-2 new UI is on and mapping tabs are off, so that moving add off the column header does not strand me.
12. As a data-model designer, I want tab 4’s strip `+` «افزودن نگاشت رابطه» only when this entity has at least one relation, so that I cannot start a mapping with nothing to map.
13. As a data-model designer, I want tab 4’s strip `+` to open the mapping wizard in create mode with the current entity locked on طرف اول, so that I start from the entity I am viewing.
14. As a data-model designer, I want the selected tab index clamped when hidden tabs shrink the list, so that I never land on a missing tab.
15. As a data-model designer, I want tab 2 with the new-UI flag on to show a full-height RTL `MohaymenAgGrid` with one row per relation instance of the selected entity, so that relations stay scannable.
16. As a data-model designer, I want tab 2 columns `# | شناسه | طرف اول | نوع رابطه | طرف دوم | دو جهته | عملیات`, so that the grid matches the agreed entity-module layout.
17. As a data-model designer, I want tab 2 `#` to be a narrow row number without sort or filter, so that the index stays a display aid.
18. As a data-model designer, I want tab 2 «شناسه» to show the relation type id, so that support can match the same numeric id family used on tab 4.
19. As a data-model designer, I want the current entity on tab 2 to appear as bold non-clickable text, so that I am not offered a link to the page I am already on.
20. As a data-model designer, I want other entity names and the relation type on tab 2 to be clickable `termeh-tag` chips, so that hyperlinks look the same on tab 2 and tab 4.
21. As a data-model designer, I want those chips to ellipsis with a tooltip of the full name, so that long names remain readable.
22. As a data-model designer, I want chip `title` / `aria-label` to say «رفتن به مشخصه‌های {{name}}» for an entity and «رفتن به صفحه رابطه {{name}}» for a relation, so that the destination is announced.
23. As a data-model designer, I want a dirty model to show `window.confirm` with «تغییرات شما ممکن است ذخیره نشده باشد. آیا صفحه را ترک می‌کنید؟» before a hyperlink jump, so that I can stay if I cancel.
24. As a data-model designer, I want a clean model to navigate immediately with no confirm, so that saved work is not interrupted.
25. As a data-model designer, I want hyperlink navigation to stay in the same browser tab, so that I do not lose the designer window.
26. As a data-model designer, I want an entity chip to open `/dm/entities?guid=<entityGuid>` and a relation chip to open `/dm/links?guid=<linkTypeGuid>`, so that the destination page can select that guid on load.
27. As a data-model designer, I want a missing or invalid `guid` on the destination to keep that page’s default selection, so that a bad link does not blank the page.
28. As a data-model designer, I want tab 2 «دو جهته» to show a tick when true and a dash when false, so that direction is visible at a glance.
29. As a data-model designer, I want tab 2 «عملیات» to offer icon-only `✎` «ویرایش» and `✕` «حذف رابطه», so that the old text label «ویرایش» is gone.
30. As a data-model designer, I want tab 2 `✎` to open the existing 3-step relation-create wizard in edit mode with previous values, so that I can change a relation without a new flow.
31. As a data-model designer, I want tab 2 `✕` to delete that relation instance the same way as today, so that relation deletion stays on tab 2 and is distinct from mapping deletion.
32. As a data-model designer, I want tab 2 with no relations to keep the current empty copy «موجودیت «{{name}}» در هیچ رابطه‌ای مشارکت ندارد» plus «افزودن رابطه», so that shipped i18n stays.
33. As a data-model designer, I want the relation-create wizard to stay a 3-step Termeh modal titled «ساخت رابطه جدید» or «ویرایش رابطه {{name}}», so that the product flow is unchanged (Q17).
34. As a data-model designer, I want the relation-create wizard to keep a fixed size across steps with inner scroll of the step body, so that switching steps does not resize the modal.
35. As a data-model designer, I want the relation-create wizard not to restore the mock attributes grid, so that step 2 remains «طرفین ارتباط».
36. As a data-model designer, I want relation-create edit mode to lock the type step while parties stay editable, so that create-wizard edit rules stay distinct from mapping-wizard edit rules.
37. As a data-model designer, I want relation-create `⇄` to move the locked current entity between slots, so that I can still swap parties on a self-relation in the create wizard.
38. As a data-model designer, I want the other-side list in both wizards to offer non-semantic entities only, so that a semantic entity cannot be chosen as a mapping or relation party.
39. As a data-model designer, I want tab 4 with no relation instances to show «هیچ رابطه‌ای برای این موجودیت ثبت نشده است.» and «رفتن به تب روابط», so that I can jump to tab 2 without a route change.
40. As a data-model designer, I want tab 4 with relations but zero mapping records to show only «برای روابط ایجاد شده نگاشت تعریف کنید.» and no add button in the empty body, so that the strip `+` remains the add entry.
41. As a data-model designer, I want tab 4 with at least one mapping record to list **every** relation instance of this entity, mapped or not, so that I can start a mapping from an unmapped row.
42. As a data-model designer, I want tab 4 columns `# | شناسه | طرف اول | نوع رابطه | طرف دوم | نام منبع | عملیات`, so that the grid matches the spec rather than the mock’s shorter mapped-only table.
43. As a data-model designer, I want tab 4 «شناسه» to show the relation type id in a narrow monospace cell that is last to hide on shrink, so that the id stays available for support.
44. As a data-model designer, I want tab 4 party and relation cells to follow the same current-entity / `termeh-tag` / confirm / `?guid=` rules as tab 2, so that hyperlinks behave identically.
45. As a data-model designer, I want tab 4 «نام منبع» to show the warehouse / data-source name resolved at display time, so that I see the source I mapped, not the relation type name.
46. As a data-model designer, I want an unmapped tab 4 row, or a mapped row whose warehouse name cannot be resolved, to show «—» in «نام منبع», so that the grid never blocks on the connection list.
47. As a data-model designer, I want tab 4 to have no loading or error panel, so that local model rows appear immediately (Q7).
48. As a data-model designer, I want a mapped tab 4 row `✎` «ویرایش نگاشت» to open the mapping wizard in edit mode locked to that instance, so that I edit the record I opened.
49. As a data-model designer, I want an unmapped tab 4 row `✎` to open the mapping wizard in create mode prefilled with that instance, so that parties and relation start filled.
50. As a data-model designer, I want `✕` «حذف نگاشت» hidden on an unmapped tab 4 row, so that there is nothing to delete.
51. As a data-model designer, I want mapped-row `✕` to delete only the link binding, leave the relation instance, toast «نگاشت حذف شد», drop the tab 4 counter by one, and mark the model dirty, with no confirm dialog, so that mapping delete is immediate and safe for the relation.
52. As a data-model designer, I want deleting the last mapping of this entity to return tab 4 to the “relations exist, no mappings” empty, so that the empty states stay accurate.
53. As a data-model designer, I want deleting the last relation instance to return tab 4 to the no-relations empty and hide the tab 4 strip `+`, so that add is not offered with nothing to map.
54. As a data-model designer, I want the mapping wizard to be a separate Termeh modal titled «افزودن نگاشت روابط» or «ویرایش نگاشت روابط», with subtitle «گام {{n}} از 4», so that create and edit are distinct.
55. As a data-model designer, I want the mapping wizard size fixed to the tallest step, including step 2 with both micro-mapping dropdowns, so that the special case does not grow the modal.
56. As a data-model designer, I want mapping-wizard footer buttons «مرحله قبل» (hidden on step 1), «مرحله بعد» (hidden on step 4), and «ذخیره» (step 4 only), so that I can move through the four steps.
57. As a data-model designer, I want the mapping-wizard stepper to be clickable, so that I can jump between steps without only using Next/Back (Q16).
58. As a data-model designer, I want a click on the current mapping-wizard step to do nothing, a click on a previous step to always work, and a click on a later step to succeed only when every intervening Next gate would pass, so that forward jumps cannot skip required fields (Q20).
59. As a data-model designer, I want mapping-wizard step 1 titled «تعیین رابطه» with copy «طرفین رابطه و نوع رابطه بین آن‌ها را مشخص کنید.», so that I know I am choosing parties and a relation instance.
60. As a data-model designer, I want step 1 to show طرف اول, `⇄`, and طرف دوم, then «نوع رابطه معتبر بین طرفین», so that I can set direction and pick an existing instance.
61. As a data-model designer, I want the current entity locked by value on whichever side it occupies, with `aria-disabled` and the label «موجودیت فعلی», so that swap moves the lock with the entity rather than unlocking it.
62. As a data-model designer, I want the other side in create mode to be a select of non-semantic entities with placeholder «-- انتخاب طرف اول --» or «-- انتخاب طرف دوم --», so that I can pick the counterpart.
63. As a data-model designer, I want `⇄` in create mode to swap first and second party, rebuild the valid-relation list, and reset the relation selection, so that a stale instance cannot survive a direction change.
64. As a data-model designer, I want any create-mode side change to rebuild the valid-relation list and reset the relation selection, so that the list always matches the two parties.
65. As a data-model designer, I want a self-relation (both sides = current entity) to lock **both** sides as «موجودیت فعلی» and leave only the relation choice, so that I cannot unlock either end (Q22).
66. As a data-model designer, I want the step 1 relation field to list **instances** already defined between the two parties in either orientation, so that I map a concrete relation, not a reusable type.
67. As a data-model designer, I want each step 1 relation option labeled «{{typeName}} — {{firstParty}} → {{secondParty}}», and if two instances still collide, with a short instance guid appended, so that duplicate type names stay distinguishable (Q23).
68. As a data-model designer, I want an empty relation list after both sides are chosen to show «هیچ رابطه‌ای بین این دو موجودیت در تب «روابط» تعریف نشده است.», so that I am sent back to tab 2 rather than the old «مرتبطین» name.
69. As a data-model designer, I want step 1 Next enabled only when the other side is selected and a relation instance is selected (self-relation still needs a relation), so that I cannot continue with an incomplete pair.
70. As a data-model designer, I want mapping-wizard edit mode to lock step 1 to the opened instance: parties, swap, and relation select disabled, while I can still view step 1 and jump forward if later gates pass (Q15, Q21).
71. As a data-model designer, I want opening the wizard from an unmapped row to stay create mode with step 1 editable except the current-entity lock, so that prefill does not freeze a new mapping.
72. As a data-model designer, I want mapping-wizard step 2 titled «انتخاب منبع» with copy «جدول یا منبع داده‌ای که برای نگاشت رابطه استفاده می‌شود را انتخاب کنید.», so that I know I am picking the data source.
73. As a data-model designer, I want step 2 to start with «انتخاب اتصال» using the same ConnectionListPort list as tab 3, placeholder «-- انتخاب اتصال --», and empty hint «هیچ اتصالی تعریف نشده است، لطفا ابتدا اتصال مد نظر خود را تعریف کنید.», so that source fields stay disabled until a connection exists.
74. As a data-model designer, I want «انتخاب جدول / منبع داده» with placeholder «-- انتخاب منبع داده --» and the notice «در این لیست صرفا منابعی که شامل اطلاعات طرفین رابطه انتخابی است، نمایش داده می‌شود.», so that I only see sources that can map both parties.
75. As a data-model designer, I want a warehouse kept in that list only when **both** parties have at least one micro-mapping on it, so that a one-sided source cannot be chosen (Q11).
76. As a data-model designer, I want both micro-mapping dropdowns «طرف اول: {{name}}» and «طرف دوم: {{name}}» shown only when at least one side has more than one micro-mapping on the selected source, with placeholder «-- انتخاب ریزنگاشت --» and the notice «در منبع انتخابی چندین نگاشت مختلف تعریف شده است، لطفا نگاشت مد نظر خود را به ازای هر موجودیت انتخاب کنید.», so that I pick the intended micro-mapping (Q10).
77. As a data-model designer, I want a side with exactly one micro-mapping auto-resolved even while the dropdowns are visible, so that I only choose the ambiguous side.
78. As a data-model designer, I want both dropdowns and the notice hidden when neither side has more than one micro-mapping, with each side’s single micro-mapping auto-resolved, so that the common case stays short.
79. As a data-model designer, I want a side with zero micro-mappings on the selected source to show the inline error «برای این طرف روی منبع انتخابی ریزنگاشتی تعریف نشده است.» and disable Next, so that I cannot continue with an unresolved party.
80. As a data-model designer, I want the switch «ایجاد رابطه بدون مشخصه» always visible on step 2 and off by default, writing `bindingOptions.createWithoutAttributes`, so that I can create a relation mapping without attribute pairs (Q12).
81. As a data-model designer, I want connection or source load failures to show inline in the step body with «تلاش مجدد», so that a page-level spinner is never used.
82. As a data-model designer, I want step 2 Next enabled only when connection, source, and both sides resolve to a micro-mapping guid, so that later steps have a complete source binding.
83. As a data-model designer, I want changing the connection to clear source and bindings, and changing the source to re-resolve bindings, so that stale micro-mappings cannot survive a source change.
84. As a data-model designer, I want mapping-wizard step 3 titled «نگاشت مشخصه‌های رابطه» with copy «مشخصه‌های رابطه را به ستون‌های منبع داده نگاشت کنید.», so that I map the relation’s own attributes.
85. As a data-model designer, I want step 3 to be a `MohaymenAgGrid` with columns `# | شناسه | نام مشخصه | نوع | ستون در منبع داده`, so that attribute mapping uses the same grid family as the rest of the entity page (Q13).
86. As a data-model designer, I want each step 3 column select to offer only type-compatible columns, reusing the phase-3 type bucketer, with placeholder «-- ستون {{type}} ({{count}}) --», so that incompatible columns never appear.
87. As a data-model designer, I want step 3 to show «مشخصه‌ای برای این رابطه تعریف نشده است» when the relation has no attributes, and «منبع داده‌ای انتخاب نشده است» when no source is selected, so that empty cases are explicit.
88. As a data-model designer, I want a step 3 column-load failure to show inline «خطا در دریافت اطلاعات. دوباره تلاش کنید.» and «تلاش مجدد», so that I can retry without leaving the wizard (Q25).
89. As a data-model designer, I want step 3 Next ungated, with unmapped attributes omitted from the saved `attributes[]`, so that partial mapping is allowed.
90. As a data-model designer, I want mapping-wizard step 4 titled «پیش‌نمایش نگاشت رابطه» with eyebrow «گام ۴ • تایید نهایی» and copy «اطلاعات نگاشت را بررسی کرده و در صورت تایید ذخیره کنید.», so that I can review before save.
91. As a data-model designer, I want the preview to show each side’s selected micro-mapping name, an editable label defaulting to the party name, the relation type name in the center, the warehouse name, and «{{count}} مشخصه نگاشت‌شده», so that I can confirm the mapping visually.
92. As a data-model designer, I want those preview labels to stay preview-only, with persisted `bindings[].name` equal to the relation type name, so that renaming a preview label cannot change the stored record (Q14).
93. As a data-model designer, I want Save to require both selected micro-mappings to have at least one `isKey` attribute whose key type is text or integer, otherwise stay on step 4 with «طرف اول و طرف دوم باید کلید داشته باشند.», so that a relation mapping cannot be stored without keys on both sides.
94. As a data-model designer, I want a successful save to upsert the link binding with `bindingGuid` equal to the relation instance guid, close the wizard, toast «نگاشت رابطه ذخیره شد», mark the model dirty, and refresh the entity-scoped tab 4 counter, so that the grid and strip stay in sync (Q8).
95. As a data-model designer, I want saving a mapping for an already-mapped instance to overwrite that record silently, so that each instance keeps at most one mapping record (Q9).
96. As a data-model designer, I want saved `firstNode` / `secondNode` to be `bindingDerived` with each side’s chosen micro-mapping guid, and swap to decide which side is first versus second, so that the mapping contract stays intact.
97. As a data-model designer, I want every tab 4 / wizard mutation to go through the existing store and data-manager handlers, so that toolbar save, `beforeunload`, and `canDeactivate` keep working.
98. As a data-model designer, I want tab 2 and tab 4 hyperlinks to reuse the single `DirtyLeaveConfirmerService` helper, so that leave-confirm is not implemented twice.
99. As a data-model designer, I want all shipped copy to use glossary words ریزنگاشت، منبع داده، اتصال، رابطه as a relation instance، طرف اول / طرف دوم, and never لایه، مرتبطین، or case, so that UI language stays consistent.
100. As a data-model designer, I want all user-visible strings to come from `DataModelDesign.*` i18n keys in fa-IR and en-US, so that templates and TypeScript contain no Persian literals.
101. As a data-model designer, I want grids and wizards to use Termeh, logical CSS, DM tokens, rem sizing, and light/dark themes, so that mock colors and physical `border-left` never ship.
102. As a data-model designer, I want icon buttons to expose `title` and `aria-label` («ویرایش نگاشت»، «حذف نگاشت»، «ویرایش»، «حذف رابطه»), the locked mapping side to announce «موجودیت فعلی», and the stepper to announce «گام n از 4», so that the new UI is usable with assistive tech.
103. As a developer, I want tests at the existing high seams with `SHOULD`/`WHEN` titles, three flag states, and `nx test dm`, so that this story can be verified without new low-level seams.

## Implementation Decisions

### Winning rule and baseline (Q1)

- User / grill overrides win over Confluence, the previous spec, the mock, and current code.
- Else Confluence / this spec win over the mock.
- Else the mock (`Final version.html`) wins for layout, copy, and interaction.
- Current uncommitted WebUI on `feature/TECSDM-161358-relation-mapping-state` is the implementation baseline, not a design authority. Keep what already matches the winning rule; change what diverges.

### Feature flags (Q2, ADR 0002)

- Mapping tabs, mapping wizard, and tab-4 strip `+`: `OntologyMappingTabsNewUiEnabled === true` **and** non-semantic entity (`RelatedTabVisibilityService` / `showRelatedTab`).
- Tab 2 redesigned grid and 3-step create wizard: `OntologyAttributesAndRelatedTabsNewUiEnabled === true`. Tab 2 itself stays hidden for semantic entities.
- The two flags are independent.
- Missing key = `false`. Mapping flag off ⇒ today’s two-tab page, no new mapping DOM, saved `mappingDefinition` untouched.
- Do not reintroduce `OntologyEntityRelationNewUiEnabled`. Do not add a new flag.

### Page chrome and strip

- RTL entity page: existing header, `termeh-tabset`, active tab viewport, existing toolbar / graph overlay. Do not build a second graph viewer.
- Four tabs when the mapping flag is on. Tab 2 title is «روابط».
- Tab 4 counter = mapping records of **this entity only** (Q3). The strip must use the same entity-scoped rule as the tab counter service, not a model-wide sum of link bindings.
- Strip `+` is shown whenever the **active tab’s own flag** requires it. Tab 2 still needs its strip `+` when the mapping flag is off. Extra content must not be gated only on mapping tabs.
- Tab 4 `+` only if this entity has ≥1 relation; opens mapping wizard create mode.
- Clamp `selectedTabIndex` when hidden tabs shrink the list.

### Tab 2 «روابط»

- Flag off: keep today’s `relation-table`.
- Flag on: full-height `MohaymenAgGrid` with `enableRtl`, one row per relation instance. No `+` / `✕` in the column header.
- Columns as in user stories 16–18 and 28–29. Bidirectional cell: tick / dash.
- Hyperlink chips: `termeh-tag` (Q6) on tab 2 and tab 4. Current entity: bold text, not a tag.
- Confirm + same-tab `?guid=` navigation as in user stories 23–27. Destination selects by guid on load.
- Empty state keeps current i18n. No dedicated tab-2 loading/error panel.
- `✎` opens the existing create wizard in edit. `✕` deletes the relation instance as today, immediately, with no mock impact modal.
- Columns size to content; chips grow when other columns can shrink; otherwise ellipsis + tooltip.

### Relation-create wizard (Q17)

- Keep the uncommitted **3-step** wizard. Do not restore the mock/Confluence 4-step attributes grid.
- Fixed size across steps; inner scroll of the step body. Remaining layout duty is fixed size + inner scroll, because there is no step-2 attributes grid to stretch.
- Titles and step copy stay on current `DataModelDesign.Relation.CreateWizard.*` keys.
- Lock by current-entity guid, not by slot. Create-wizard self-relation may keep one locked side so swap still works; mapping-wizard self-relation is different (Q22).
- Other-side list: non-semantic entities (Q18).
- Mapping-wizard stepper rules Q16/Q20 do not rewrite the create-wizard stepper; leave it as in the baseline unless a later product conflict appears.
- Edit locks the type step; parties remain editable.

### Tab 4 «نگاشت روابط»

- Visible only with mapping flag + non-semantic entity.
- Empty states as in user stories 39–41. Spec wins over the mock’s add button on the “no mappings” empty.
- One row per relation instance of this entity when at least one mapping record exists.
- «شناسه» = relation type id (`LinkWrapper.id`), same numeric family as tab 2 (Q5).
- «نام منبع» = warehouse / data-source name (Q4), resolved at display time via `ConnectionListPort` (Q19). Binding stores `warehouseId` / `connectionId`, not a source name. Do not persist a source name. Unresolved or unmapped → «—». Cache of the connection list is allowed. Do not block the grid on the lookup.
- No tab-4 loading/error panel (Q7). Warehouse names may resolve asynchronously; until then show «—».
- Row actions as in user stories 48–51. Delete removes only the link binding whose `bindingGuid` is the instance guid. Toast «نگاشت حذف شد». No confirm (Q24).
- Hyperlink flow equals tab 2.

### Four-step mapping wizard

- Separate component, Termeh modal, vertical stepper, labels «تعیین رابطه» / «انتخاب منبع» / «نگاشت مشخصه‌های رابطه» / «پیش‌نمایش».
- Fixed size equal to the tallest step. Keep the baseline fixed width/body and inner scroll. Product footer uses Termeh buttons without mock arrows.
- Stepper clickable and gated (Q16, Q20). Current baseline is not clickable; target is clickable **and** gated.
- **Create step 1:** current entity locked by value; other side = non-semantic entities (Q18); `⇄` swaps and resets relation selection; self-relation locks both sides (Q22); options are instances; labels follow Q23; empty copy uses «روابط».
- **Edit step 1 (Q15, Q21):** lock parties, swap, and relation select when a mapping record is present. Unmapped-row open is create, not edit.
- **Step 2:** connection then filtered sources (Q11); special-case dropdowns (Q10); always-visible create-without-attributes default off (Q12); inline load/error/retry; Next gated on connection + source + both micro-mapping guids.
- **Step 3:** rows = relation-type attributes; `MohaymenAgGrid` (Q13); type-compatible columns via the existing phase-3 bucketer; text-family columns (`ngramText`, `keywordText`, `notIndexedText`) also count as `text`; Next ungated; column-load error + retry (Q25). Replace the baseline hand-rolled list.
- **Step 4:** preview layout as in user stories 90–92. Persist `name` as relation type name (Q14). Stop persisting edited preview labels.
- Save: both-sides keys; upsert; silent overwrite (Q9); toast; dirty; entity-scoped counter.

### Data and persistence (ADR 0003, Q8)

Local `mappingDefinition` only. No mapping HTTP in this story. All mutations go through store/service handlers.

| UI | Stored as |
|---|---|
| Tab-4 row | One relation instance ± its link binding |
| Tab-4 counter | Count of those instances that have a binding (this entity) |
| Wizard save | `elements[]` `elementKind:"link"`, `elementGuid` = relation **type** guid; one binding per mapped **instance** |
| `bindingGuid` | relation **instance** guid |
| `name` | relation type name |
| `sourceDetails` | `{ sourceKind:"bdmp", connectionId, warehouseId }` |
| `firstNode` / `secondNode` | `bindingDerived` + chosen micro-mapping `bindingGuid` |
| Step-3 pairs | `{ attributeGuid, columnId }` (link attributes have no `isKey` requirement) |
| Create-without-attributes | `bindingOptions.createWithoutAttributes` |
| `position` | omit |

One mapping record per instance. Second save replaces the first. Incompatible column after a type change: drop that pair (same rule as tab 3) and mark dirty.

### RTL, Termeh, theme, a11y, i18n

- Page and grids RTL. Logical CSS only. Do not copy mock physical borders or mock colors.
- Termeh first: tabset, modal, stepper, select, toggle, **`termeh-tag`** for hyperlink chips, Termeh buttons/icons.
- Grids: `MohaymenAgGrid` only. No hand-rolled step-3 table.
- Colors: DM / Termeh tokens. Type: rem, base 14. Light and dark. No hardcoded `#fff` in new styles.
- a11y as in user story 102. Focus order follows field order.
- i18n under `DataModelDesign.*`. Add keys for Q23 labels and any missing step-3 column-error copy. Reuse existing MappingTabs keys where they already match.

### Baseline gaps this story must close

Keep what already matches. Close at least:

1. Tab-4 strip counter is model-wide; make it entity-scoped (Q3).
2. Tab-4 «نام منبع» currently shows mapping `name`; resolve warehouse name, fallback «—» (Q4, Q14, Q19).
3. Hyperlink cells use a text button; switch tab 2 and tab 4 to `termeh-tag` chips (Q6).
4. Mapping wizard stepper is not clickable (Q16/Q20).
5. Edit mode does not lock step 1 or disable swap (Q15, Q21).
6. Step-1 option labels are type name only (Q23).
7. Step 3 is a list, not AG Grid; column load has no error/retry (Q13, Q25).
8. Save persists preview first-side label (Q14).
9. Confirm Q22 self-relation: lock-by-guid already locks both sides if both guids equal the current entity; keep that and disable swap in edit.
10. Strip `+` extra content is tied to the mapping flag; tab-2 new UI still needs its own strip add when mapping tabs are off.
11. Do not add a tab-4 loading/error panel even though the previous spec asked for one (Q7).
12. Do not restore the create-wizard attributes grid (Q17).
13. Tab 2 / tab 4 grids must set `enableRtl`.

## Testing Decisions

A good test checks external behavior only: visible text and elements, wizard open/close, Next/Save enablement, dirty confirm, same-tab navigation, grid columns from colDef, toast, counter, and the payload handed to the mapping store. It does not assert private fields, pixel layout, or mock colors. Titles use `SHOULD`/`WHEN`. Specs stay colocated. Flag tests cover `true`, `false`, and missing key via `WebConfigService.getWebConfig()`. Run with `nx test dm`.

Modules under test: entity-page strip, tab 2 new grid, relation-create wizard layout, tab 4 container+grid, mapping wizard, mapping store / data manager (upsert, delete, dirty, `?guid=`).

Prior art: `main-menu.component.spec.ts`, `entity-relation-grid.component.spec.ts`, `relation-create-wizard.component.spec.ts`, `relation-mapping-tab.component.spec.ts`, `relation-mapping-grid.component.spec.ts`, `relation-mapping-wizard.component.spec.ts`, `data-model-data-manager.service.spec.ts`, `link-mapping-upserter.service.spec.ts`, `mapping-hyperlink-navigator.service.spec.ts`.

**Seams (existing, highest, fewest — six):**

1. **Seam 1 — `main-menu` (existing):** flags and independent tab-2 vs mapping visibility; four counted titles; tab-4 counter = this entity’s mapping records only; strip `+` per active tab, including tab 2 when mapping tabs are off; tab-4 `+` only with ≥1 relation and opens create wizard; clamp selected index; three flag states.
2. **Seam 2 — `entity-relation-grid` (existing):** tab-2 new grid columns and operations; current entity bold non-clickable; other names and relation type as `termeh-tag` chips; dirty-only confirm; same-tab `?guid=` navigation; empty state; `✎` emits edit; `✕` deletes the relation instance. Legacy `relation-table` stays covered by its existing spec when the tab-2 flag is off.
3. **Seam 3 — `relation-create-wizard` (existing):** 3-step shell; create/edit titles; fixed size across steps; inner scroll of the step body; no attributes grid. Assert classes/styles, not pixels.
4. **Seam 4 — `relation-mapping-tab` (existing; grid is a child of this seam):** two empty states; grid of all relation instances once any mapping exists; columns including type-id «شناسه» and warehouse «نام منبع» / «—»; current-party bold; `termeh-tag` hyperlinks with dirty-only confirm; mapped `✎` edit vs unmapped `✎` create; unmapped `✕` hidden; mapped `✕` deletes mapping only, toast, counter −1, no confirm; no loading/error panel.
5. **Seam 5 — `relation-mapping-wizard` (existing):** create/edit titles and «گام n از 4»; fixed size; clickable gated stepper; step 1 lock / swap-reset / instance labels / self-relation both locked / edit freeze; step 2 connection→filtered sources, Q10 dropdowns, Q12 switch, inline retry, Next gate; step 3 AG Grid, compatible columns, empty states, column error+retry, ungated Next; step 4 preview, keys validation, save payload with instance `bindingGuid` and type-name `name`.
6. **Seam 6 — mapping store + `DataModelDataManagerService` (existing):** link-binding upsert overwrite by instance guid; delete mapping without deleting the relation; dirty → save → `beforeunload` / `canDeactivate`; `selectByGuidFromRoute` valid vs missing/invalid. Hyperlink confirm/navigation may be asserted through the existing navigator spec as part of this persistence/navigation seam, not as a seventh seam.

Do not add new seams for row builders, col-def builders, or cell renderers; cover them through seams 2, 4, and 5.

## Out of Scope

- Relation-module redesign (`dm-link-view`) beyond hyperlink landing and `?guid=` selection.
- Tab 3 «نگاشت مشخصه‌ها», Data References sidebar, micro-mapping modal, map-by-name.
- Tab strip chrome owned by TECSDM-160893, except the deltas this story needs: entity-scoped tab-4 counter, strip `+` when mapping tabs are off, opening the mapping wizard from tab-4 `+`.
- `ConnectionListPort` HTTP wiring (`TECSDM-161357`).
- Mapping persistence HTTP (`ontology-object-models` / `v1-mappings`). `position` is not written.
- New feature flags; `web.uiconfig` / config defaults stay as ADR 0002.
- Entity-create wizard, flowchart, graph footer, mock m1–m5 switcher, mock colors.
- Restoring the mock 4-step create wizard or its attributes grid.
- Tab-4 loading/error panel.
- Confirm-on-delete-mapping.
- Persisting preview labels.
- A second leave-confirm implementation.
- Changes to `app/components/attribute-mapping/**` and `pattern-drawing-for-mapping/**`.
- Other modules (`iap`, `bdmp`).

## Further Notes

### Settled decisions Q1–Q25 (not open)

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

### Conflicts resolved

- Tab 2 name is «روابط», never «مرتبطین».
- Tab 4 rows = all instances of this entity, not mapped-only.
- Tab 4 delete removes one instance mapping, never all layers of a type.
- Create wizard stays 3-step (Q17 wins over Confluence/mock 4-step).
- Tab 4 has no loading panel (Q7 wins over the previous spec).
- Hyperlinks: Persian confirm, same tab, `?guid=`, `termeh-tag`.

### Coordination

Mapping wizard and relation-create wizard are separate components. Prerequisite TECSDM-160893 must already provide strip chrome, tab-3, tab-4 empty shells, leave-confirm, type bucketing, and ConnectionListPort. Tickets `TECSDM-161358` → `TECSDM-161359` → `TECSDM-161360` remain the implementation split; where a ticket still mentions tab-4 loading/retry or the create-wizard attributes grid, **this spec wins**.

Triage label: `ready-for-agent`.
