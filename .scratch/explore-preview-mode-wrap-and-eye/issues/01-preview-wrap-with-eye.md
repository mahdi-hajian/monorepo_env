# 01: سقفِ کاراکتر و wrap در سلول‌های پیش‌نمایشِ Explore (با دکمهٔ چشم)

Jira: TECSDM-161221 — https://jira.mohaymen.ir/browse/TECSDM-161221
Parent: TECSDM-161190

**What to build:** وقتی «مطالعه» روشن است، سلولِ یک ستونِ متنیِ بلند (حالت `PreviewMode`) به‌جای یک‌خطِ نامرئی، تا ۱۰۰ کاراکترِ اولِ متن را wrap شده نشان می‌دهد و اگر بریده شده `...` می‌گذارد؛ دکمهٔ چشم در بالای سلول می‌ماند و متنِ کامل را در نمایشگر متن باز می‌کند. ستونِ اکستنشن همان رفتار را می‌گیرد. با خاموش بودن «مطالعه»، سقف و `...` اعمال می‌شود ولی wrap نه (رفتار فعلیِ یک‌خط). همهٔ تست‌ها، و docهای Explore به‌روز می‌شوند.

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

---

## دامنهٔ کار (ترتیبِ پیشنهادیِ اجرا)

### A. prefactor — قاعدهٔ بُرشِ مشترک

- تابعِ خالصِ بُرشِ متن در بستهٔ `mohaymen-ag-grid-cell-renderers` پیاده و export شود: ورودی `text` + `maxChars`، خروجی متنِ بریده‌شده با **مرزِ کلمه** و `...` در انتها؛ اگر فاصله‌ای در `maxChars` کاراکتر اول نبود → بُرشِ سخت؛ اگر طول ≤ سقف → متنِ بدون تغییر و بدون `...`.
- فقط یک منبعِ حقیقت: `src/lib/index.ts` +1 خط export (`public-api.ts` دست‌نخورده).

### B. config

- کلید جدید `LAPortalVisualizerExploreAgGridColumnPreviewMaxDisplayChars` در `base-contract/src/lib/web-config/iap/`: `iap-web-configs.ts` + `iap-web-configs-defaults.ts` + `iap-web-configs-dev-defaults.ts`، پیش‌فرض `100`.
- `ExploreColumnLayoutOptionsService`: متدهای خواندنِ کلید با fallback به default + spec.

### C. enricher + composer

- `ExplorePreviewModeColDefEnricherService.enrich()` پارامترِ `readingModeEnabled` می‌گیرد.
- شاخهٔ **رندررِ معمولی**: `wrapText` + `autoHeight` + `cellClass`ِ wrap فقط وقتی `readingModeEnabled`؛ `cellRendererParams.maxDisplayChars` همیشه (برای هر دو حالتِ reading mode).
- `ExploreAgGridColumnDefsService.buildColumnDefs` پاسِ `readingModeEnabled` به `enrich` می‌دهد + spec.

### D. رندررِ پیش‌نمایش (`ag-grid-preview-text-cell-renderer`)

- `models/…params.type.ts`: `maxDisplayChars?: number`.
- جداسازیِ **متنِ نمایشی** از **متنِ کامل**: `previewCellText` / `emitPreviewRequest` همیشه مقدارِ کامل را بفرستد.
- سیگنالِ wrap + کلاس در template + استایلِ wrap در scss؛ چشم `align-items: flex-start` وقتی wrap روشن است.
- نمایش = بُرشِ مشترک؛ `...` فقط وقتی طول > سقف.
- spec: سقف، مرزِ کلمه، `...`، بدون تغییرِ کوتاه‌ها، wrap روشن/خاموش، متنِ کامل به چشم، چشمِ بالا.

### E. اکستنشن

- شاخهٔ **اکستنشن** در همان enricher: `wrapText`/`autoHeight` وقتی `readingModeEnabled`.
- `ExploreExtensionCellStateFactoryService`: اعمالِ سقف روی `extensionText`ِ نمایشی، **بدون** دست زدن به مقدارِ کاملِ رفتەشده به `previewCellText` + spec.

### F. تستِ مؤلفهٔ Playwright

- CT برای `visualizer-text-viewer.component.pw.ts` (یا فایلِ جدیدِ کنارِ آن): سلولِ بلند چندخطی، خطوطِ آخر بریده نشده، چشم بالا دیده می‌شود، کلیکِ چشم متنِ کامل را باز می‌کند — برای هر دو مسیرِ رندرر.

### G. مستندات

- `explore-view/docs/explore-column-text-display-mode-frontend.md` (§2، §8)
- `explore-view/docs/explore-ag-grid-reading-mode-and-columns.md`
- در صورت لزوم `explore-view/docs/AGENTS.md` (خطِ Status)
- docهای `base-utilities` **دست‌نخورده**.

---

## Acceptance criteria

- [ ] با روشن بودن «مطالعه»، سلولِ `PreviewMode` با مقدارِ بلندتر از سقف، `min(N, طول)` کاراکترِ اول را wrap شده نشان می‌دهد و `...` بعد از آن است.
- [ ] بُرش روی مرزِ کلمه است؛ متنِ بدون فاصله درونِ سقف دقیقاً روی `N` بریده می‌شود.
- [ ] طولِ مقدار ≤ سقف → بدون `...` و بدون تغییر.
- [ ] کلیکِ چشم همیشه متنِ کاملِ (نبریده) را در نمایشگر متن باز می‌کند.
- [ ] چشم در سلولِ چندخطی بالای سلول است و هنگام wrap هم دیده می‌شود.
- [ ] با خاموش بودن «مطالعه»: wrap نیست، ولی سقف و `...` اعمال می‌شود.
- [ ] ستونِ اکستنشن دقیقاً همان رفتار (سقف + `...` + wrap با مطالعه + چشم) را دارد.
- [ ] ستون‌های `NormalMode` / `WrapMode` / `HiddenMode` و ستون‌های غیررشته‌ای هیچ تغییری نمی‌کنند.
- [ ] عرضِ ستون، کفِ ۷۰px و سقفِ ۶ کلمه‌ای تغییری نمی‌کنند.
- [ ] `AgGridColumnTextDisplayMode` چهار مقدارِ خود را حفظ می‌کند؛ حالتِ پنجمی اضافه نمی‌شود.
- [ ] کلیدِ config بدون مقدار، به `100` برمی‌گردد (fallback تست شده).
- [ ] `base-utilities` و گرید FileBrowser هیچ تغییری نمی‌کنند.
- [ ] هیچ feature flag ای اضافه نشده.
- [ ] unit test های رندرر، enricher، state factory، adapter و تابعِ بُرش سبز است.
- [ ] CTِ Playwright سبز است.
- [ ] docهای Explore رفتارِ جدید را شرح می‌دهند و docهای `base-utilities` دست‌نخورده‌اند.

## ریسک‌هایی که حینِ اجرا باید چک شوند

1. `autoHeight` باید ارتفاعِ سلولِ رندرِ سفارشی را اندازه بگیرد؛ اگر نگرفت، با پیکربندِ `WrapMode` (که قبلاً تست شده) مقایسه و اصلاح شود.
2. متنِ بریده‌شده نباید هرگز وارد `previewCellText` شود — بالاترین ریسکِ بریکیج.
3. overflowِ کانتینرِ رندررِ اکستنشن نباید آخرین خطِ wrap شده را ببُرد.
