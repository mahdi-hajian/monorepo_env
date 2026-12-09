# Spec — Explore: حالت چشم با wrap تا ۱۰۰ کاراکتر

Status: ready-for-agent
Jira (parent): [TECSDM-161190](https://jira.mohaymen.ir/browse/TECSDM-161190)
Jira (ticket): [TECSDM-161221](https://jira.mohaymen.ir/browse/TECSDM-161221)
Team: IMAP
Area: Explore grid — column text display modes

---

## Problem Statement

کاربرِ گریدِ Explore وقتی با یک ستونِ متنیِ خیلی بلند روبه‌رو می‌شود (طولِ مقدار از `previewThreshold` بیشتر است)، فقط یک خط می‌بیند که وسطش با بُرشِ CSS نامرئی شده و کنارش یک دکمهٔ چشم است. حتی وقتی «مطالعه» (reading mode) را روشن می‌کند، همین ستون هرگز wrap نمی‌شود — یعنی برای خواندنِ حتی چند کلمهٔ اول باید روی چشم کلیک کند و در سایدبار برود، و هنگام مرورِ سریعِ ردیف‌ها هیچ‌چیز در خودِ سلول خوانا نیست.

کاربر می‌خواهد در خودِ سلول، **تا ۱۰۰ کاراکترِ اول** را **wrap شده** ببیند تا بتواند بدون خروج از گرید متن را بخواند، و در عین حال **دکمهٔ چشم سر جایش بماند** تا متنِ کامل را باز کند.

---

## Solution

وقتی «مطالعه» روشن است، ستون‌های `PreviewMode` (یعنی ستون‌هایی که طولِ مقدارشان از آستانهٔ پیش‌نمایش بیشتر است) به‌جای یک‌خطِ نامرئی، **۱۰۰ کاراکترِ اولِ متن را wrap شده** نشان می‌دهند؛ اگر متن از ۱۰۰ کاراکتر بیشتر بود، **`...`** بعدِ آن می‌آید و بُرش روی **مرزِ کلمه** انجام می‌شود. دکمهٔ چشم همچنان در **بالای سلول** می‌ماند و با کلیک، **متنِ کامل** (نه بریده‌شده) را در نمایشگرِ متن باز می‌کند.

تعداد کاراکتر از تنظیماتِ وب خوانده می‌شود و مقدار پیش‌فرضِ آن ۱۰۰ است.

رفتارِ ستون‌های دیگر — `NormalMode`، `WrapMode`، `HiddenMode`، ستون‌های غیررشته‌ای، و رفتارِ «مطالعه خاموش» — **کاملاً بدون تغییر** می‌ماند.

---

## User Stories

1. As an Explore grid user, I want the first 100 characters of a very long text value to be shown wrapped across several lines in the cell when reading mode is on, so that I can read the beginning of the value without leaving the grid.
2. As an Explore grid user, I want an ellipsis marker (`...`) after the shown text when the value is longer than the cap, so that I can tell the value continues and what I see is not the whole value.
3. As an Explore grid user, I want the cut to happen on a word boundary so that the last visible word is never broken in half.
4. As an Explore grid user, I want a value with no spaces in the first 100 characters (a URL, a GUID, a run-on token) to be cut at exactly the cap rather than being dropped or shown in full.
5. As an Explore grid user, I want the eye button to stay visible on the same cell while the text is wrapped, so that the full value is still one click away.
6. As an Explore grid user, I want the eye button to sit at the top of a multi-line cell, so that I can find it quickly while scrolling vertically.
7. As an Explore grid user, I want clicking the eye to open the complete untruncated value in the text viewer, so that the cap never hides data from me.
8. As an Explore grid user, I want the same wrap-plus-eye behaviour on the extension column as on ordinary text columns, so that two preview columns next to each other behave identically.
9. As an Explore grid user, I want columns whose values are short or medium (below the preview threshold) to keep exactly their current look, so that nothing I am used to changes.
10. As an Explore grid user, I want columns in `WrapMode` to keep showing their full value wrapped as they do today, so that the existing reading experience is untouched.
11. As an Explore grid user, I want non-text columns (dates, numbers, booleans, files) to be unaffected, so that the grid stays consistent across types.
12. As an Explore grid user, I want the wrapped preview to appear only when reading mode is on, so that the default compact single-line grid is preserved.
13. As an Explore grid user, I want the wrapped text to respect the cell direction (RTL/LTR) like the rest of the grid, so that Persian values read correctly.
14. As an Explore grid user, I want rows to grow tall enough for the wrapped lines instead of clipping them, so that no line is hidden behind the row boundary.
15. As an Explore grid user, I want no hard limit on the number of wrapped lines, so that the 100-character cap alone decides how tall the cell gets.
16. As an Explore grid user, I want an empty value to show no ellipsis marker and no eye button, so that blank cells stay blank.
17. As a portal administrator, I want the character cap to be a web configuration value rather than a hard-coded constant, so that I can tune it per environment without a code change.
18. As a portal administrator, I want the configuration value to default to 100 when it is absent, so that upgrading does not change behaviour until I opt in to a different value.
19. As a portal administrator, I want no separate on/off switch for this behaviour, so that the configuration surface stays small.
20. As a QA engineer, I want the cap to be observable through the grid's column definition contract, so that I can verify wiring without pixel comparisons.
21. As a QA engineer, I want the truncation rule covered by a single shared implementation test, so that the standard and extension paths cannot drift apart.
22. As a QA engineer, I want a component test proving wrap and eye coexist on one cell, so that the visual combination is protected.
23. As a developer, I want the display text and the value handed to the text viewer kept as two separate values in the renderers, so that the cap can never leak into the preview.
24. As a developer, I want the truncation rule exported once from the shared cell-renderer package, so that there is exactly one source of truth for word-boundary cutting.
25. As a developer, I want the wrap patch applied in the Explore adapter rather than in the shared layout library, so that other consumers of that library are unaffected.
26. As a developer, I want the existing display-mode enum left at four values, so that classification, width calculation and layout caching keep working unchanged.
27. As a developer, I want the existing Explore documentation updated to describe the new preview presentation, so that the next reader is not misled by the old "single line plus eye" description.
28. As a developer, I want the shared library's own documentation left alone, because the library's behaviour does not change.

---

## Implementation Decisions

### Display behaviour

- The cap applies only to columns classified as `PreviewMode` (maximum display value length greater than the preview threshold) on string-typed columns. `NormalMode`, `WrapMode`, `HiddenMode` and all non-string columns are untouched.
- Displayed text = first `N` characters of the value. `N` comes from web configuration; default `100`.
- When the value length exceeds `N`, the marker `...` is appended after the shown text.
- The cut is made on a word boundary: the last whitespace-separated word that still fits entirely is kept. If no whitespace occurs within the first `N` characters, the cut is made at exactly `N`.
- The complete, untruncated value is what the eye action sends to the text viewer. The cap must never reach the preview payload.
- No line clamp / no maximum line count. Row height grows through AG Grid auto-height.
- Wrap is enabled only while reading mode is on; with reading mode off the current single-line presentation plus eye is preserved.
- The eye button is top-aligned in a multi-line cell.
- The cap is applied identically to the extension column.

### Configuration

- One new Explore web-config numeric entry: `LAPortalVisualizerExploreAgGridColumnPreviewMaxDisplayChars`, default `100`, added alongside the existing Explore grid column entries with both default and dev-default values.
- No feature flag / no kill switch was chosen deliberately.
- The value is read through the existing Explore column-layout options adapter (which already resolves Explore web-config values with fallbacks), and is handed to the renderers through cell renderer parameters. It is deliberately **not** added to the shared layout-options type.

### Where the wrap patch is applied

- The Explore preview-mode column enricher gains a `readingModeEnabled` input. For preview-mode string columns it now also sets wrap text, auto-height and the display cap on the resulting column definitions — for both the standard preview renderer and the extension-column path.
- The Explore column-defs composer forwards reading mode into that enricher.
- The shared presentation applier in the shared layout library is **not** modified; it continues to wrap only `WrapMode` columns. Patching preview columns in the Explore adapter keeps the shared library and the file-browser grid untouched.
- The shared display-mode enum stays at four values; no fifth mode is introduced.

### Extension column

- The extension cell state factory applies the same cap to the extension text it reports for display, while continuing to report the full value for the preview action.
- Because the extension renderer already supports wrap and preview presentation together, no renderer-level structural change is needed there beyond consuming the shared cap.

### Shared cell-renderer package

- A single pure truncation helper (cap + word boundary + `...`) is exported from the shared cell-renderer package and used by both the preview text renderer and the Explore extension state factory. This was chosen over duplicating the rule in two places so that the rule has exactly one implementation and one test.
- The preview text renderer gains a wrap presentation state (driven by cell renderer parameters) and top-aligns the eye when wrapped, while keeping the full value separate from the displayed value.

---

## Testing Decisions

### What makes a good test

- Assert **external, observable behaviour only**: what a consumer of the seam can see (column definitions produced, text rendered into the DOM, payload emitted by the eye action). Never assert private fields, internal method calls, or CSS class names chosen for styling reasons.
- The truncation rule itself is a pure function and is tested directly through its exported contract: cap applied, word boundary respected, `...` appended only when truncation happened, hard cut when no space exists, unchanged input when shorter than the cap.
- Every assertion must state the reading-mode on/off condition, because that condition gates the whole feature.

### Seams

| Seam | Why | Prior art |
|------|-----|-----------|
| **Primary — Explore column-defs composer** (`buildColumnDefs` → `ColDef[]`) | Highest seam in the feature. Verifies which columns receive wrap/auto-height/cap, that the cap reaches both renderer paths, that the extension column is covered, and that non-preview columns are untouched. | Existing column-defs composer spec already asserts preview renderer selection and preview params |
| **Preview text renderer** (`agInit` → rendered DOM) | Display behaviour (cap, word boundary, `...`, wrap presentation, eye position) and the payload sent by the eye are only observable here. | Existing preview text renderer spec |
| **Extension cell state factory** (`buildIconTextPreview`) | Extension truncation lives in a different module than the renderer, so it is not reachable from either of the other seams. | Existing extension state factory spec |
| **Playwright component test** | Wrap + eye coexisting with a real grown row height cannot be seen in unit tests. | Existing text-viewer component test that drives the eye path |

- The column-layout options adapter's fallback behaviour is covered by its existing spec pattern (config present / config missing → default).
- Tests follow the project's existing Jasmine/TestBed style for services and components, and the existing Playwright component-test harness for the visual combination.

### Modules under test

1. Preview text renderer — display vs. full value, cap, wrap state, eye payload.
2. Explore preview-mode column enricher — wrap/auto-height/cap applied for both renderer paths, gated by reading mode, preview columns only.
3. Explore extension cell state factory — capped display text, uncapped preview text.
4. Explore column-layout options adapter — new setting with default fallback.
5. Shared truncation helper — the rule in isolation.
6. Explore column-defs composer — reading mode forwarded to the enricher (covered by the primary seam).

---

## Out of Scope

- Any change to the shared layout library (`base-utilities`): no changes to its public API, its display-mode enum, its presentation applier, its width calculator, or its documentation.
- Any change to the file-browser grid or its preview cell renderer.
- Introducing a fifth display mode.
- Changing `WrapMode`, `NormalMode` or `HiddenMode` behaviour — including applying the cap to `WrapMode`.
- Changing column width formulas, the minimum width floor, or the word-count width cap.
- A feature flag or on/off switch.
- A maximum line count / line clamp.
- Backend or statistics-endpoint changes (the existing `GetColumnDisplayStats` contract is unchanged).
- Stats refetch behaviour, caching keys, or prefetch timing.

---

## Further Notes

### Accepted trade-off (recorded deliberately)

A 300-character column sits in `WrapMode` and shows all 300 characters, while a 500-character column sits in `PreviewMode` and shows only the cap. Longer values therefore show fewer characters. This was accepted: `WrapMode` already has a natural ceiling at the preview threshold, whereas `PreviewMode` has none (a value can be arbitrarily long) and is exactly where the unbounded growth needs controlling. Changing `WrapMode` is a separate concern.

### Technical risks to verify during implementation

1. **Auto-height with a custom cell renderer.** AG Grid must measure the rendered cell height for the row to grow. The existing `WrapMode` path proves auto-height works with the default renderer; it must be verified with the custom preview renderer. If measurement fails, fall back to confirming the behaviour against the already-proven `WrapMode` configuration.
2. **Display value vs. preview payload.** Both renderers currently use a single value for both display and the preview action. The cap must be introduced without letting the truncated value reach the text viewer — this is the highest-risk regression in the feature.
3. **Container overflow with wrap and preview together.** The extension renderer already stacks wrap and preview presentation; verify the last wrapped line is not clipped by the preview container's overflow rule.

### Related documentation to update after implementation

- Explore column text display modes (frontend) — product decision table and the preview/sidebar section.
- Explore reading mode and columns — wrap behaviour description.

Shared library documentation stays as-is: its behaviour does not change.
