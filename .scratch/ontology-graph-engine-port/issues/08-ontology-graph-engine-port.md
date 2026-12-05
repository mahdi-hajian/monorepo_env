# 08 — آماده‌سازی گراف انتولوژی برای تعویض موتور رسم گراف (بدون تغییر ظاهر)

Status: ready-for-agent
Blocked by: None (can start immediately)
Jira: TECSDM-160438 (parent: TECSDM-159350)
Spec: `.scratch/ontology-graph-engine-port/spec.md`

## What to build (for agents)

Technical detail lives in the spec. Summary of the delivery:

1. **Commit 1 — shared engine mock helper:** `createMockOntologyGraphEngine` in a library testing module (not exported publicly); manager spec uses it instead of ad-hoc engine doubles.
2. **Commit 2 — the engine port:**
   - New neutral engine contract family `OntologyGraphEngine*` (`OntologyGraphEngine`, `OntologyGraphEngineFactory`, `OntologyGraphEngineConfig`, `OntologyGraphEngineRawNode/RawEdge/RawGraph`, `OntologyGraphEngineStroke`, `OntologyGraphEngineEdgeShape`, `OntologyGraphEngineSelectableList`) — owned types, zero vendor imports.
   - Hard-delete `OntologyOgmaHost`, `OntologyOgmaFactory`, and the `ogmaFactory` field (no aliases); options field becomes `ontologyGraphEngineFactory`.
   - `OntologyOgmaItemData` → `OntologyGraphItemData`; `OntologyGraphToOgmaMapperService` → `OntologyGraphToEngineMapperService` (module renamed), outputs the neutral raw graph; edge-shape strings unchanged.
   - Ogma adapter module keeps its name and becomes the only vendor-importing module; maps neutral config to vendor config.
   - Manager drops vendor imports; owns engine lifecycle; tooltip DOM-style injection stays manager-side.
   - `dm` touched only for `ogmaFactory: null` → `ontologyGraphEngineFactory: null` (mounter service + its spec). **(Amendment A1: that field was later removed — `dm` now just deletes the line; see spec.)**
3. Behavior-neutral: all values/colors/widths/shapes byte-identical. Boundary check (grep: vendor imports only in the adapter) in the PR.
4. One PR on `feature/TECSDM-160357-fix-distance-between-edge-and-node`; two commits as above; new commit messages carry the `TECSDM-160357` prefix.
5. Final verification on explicit user request: library build, `dm` build, library Karma suite.

## Jira Subtask payload (ready to publish)

- **Parent:** `TECSDM-121817` (`additional_fields`: `{"parent": "TECSDM-121817"}`)
- **Project:** `TECSDM` · **Issue type:** `Subtask`
- **Chapter:** `customfield_18502` = `[{"value": "TD"}]`
- **Labels:** `ready-for-agent`
- **Summary:** `01 — آماده‌سازی گراف انتولوژی برای تعویض موتور رسم گراف (بدون تغییر ظاهر)`

### Description (plain Persian Markdown — paste as-is)

```markdown
## هدف کاربر

کاربر در این تیکت هیچ تغییری نمی‌بیند و نباید ببیند. هدف این است که نمایش گراف انتولوژی (پیش‌نمایش گراف در طراحی مدل داده) طوری آماده شود که در آینده بتوان موتور رسم گراف را عوض یا با موتورهای دیگر مقایسه کرد، بدون اینکه ظاهر یا رفتار گراف تغییر کند یا کار تیم چند هفته طول بکشد.

## چه چیزی تحویل می‌شود

- همان گراف انتولوژی امروز، دقیقاً با همان ظاهر و رفتار: چیدمان سلسله‌مراتبی و شبکه‌ای، جست‌وجو و مکان‌یابی، tooltip گره/یال، رنگ‌های هاور و انتخاب.
- وابستگی به موتور رسم گراف در یک نقطهٔ مشخص و محدود جمع می‌شود؛ هر موتور جدید فقط همان یک نقطه را پر می‌کند.
- آزمون‌های خودکار بدون نیاز به رندر واقعی، رفتار گراف را پوشش می‌دهند.

## خارج از این تیکت

- تعویض واقعی موتور رسم گراف یا افزودن موتور دوم
- هرگونه تغییر ظاهری یا رفتاری در گراف (فاصله‌ها، رنگ‌ها، tooltip، چیدمان)
- تغییر در صفحهٔ طراحی مدل داده به‌جز یک اصلاح داخلی جزئی
- قفل‌کردن خودکار قواعد (در تیکت بعدی)

## وابستگی

ندارد.

## Definition of Done

- [ ] باز کردن پیش‌نمایش گراف از طراحی مدل داده دقیقاً مثل امروز نمایش داده می‌شود
- [ ] چیدمان سلسله‌مراتبی و شبکه‌ای مانند قبل کار می‌کند
- [ ] جست‌وجو و مکان‌یابی نتایج مانند قبل است
- [ ] tooltip گره‌ها و یال‌ها مثل قبل نمایش داده می‌شود
- [ ] رنگ‌های هاور و انتخاب گره/یال تغییری نکرده است
- [ ] باز و بسته کردن چندبارهٔ گراف بدون خطا است
- [ ] آزمون‌های خودکار مرتبط سبز است
```