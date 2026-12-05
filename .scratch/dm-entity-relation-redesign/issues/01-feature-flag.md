# 01: فیچر فلگ OntologyEntityRelationNewUiEnabled

Jira: TECSDM-160821

**What to build:** کلید بولین `OntologyEntityRelationNewUiEnabled` به پیکربندی UI پایه (`base-contract/src/lib/BaseWebUiData.ts`) با پیشفرض کد `false` اضافه شود و مقدار `true` در `main/src/assets/configs/web.uiconfig` (بخش `<!-- Ontology Flags -->`) قرار گیرد. مصرف با الگوی `BaseConfiguration.webConfig?.OntologyEntityRelationNewUiEnabled === true`. این تیکت فقط مکانیزم را آماده می‌کند (پیش‌فکتورینگ برای ۰۲–۰۷)؛ هیچ رفتار UI تغییر نمی‌کند.

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

- [ ] کلید در کلاس پیکربندی UI پایه با مقدار پیشفرض `false` هست
- [ ] کلید در `web.uiconfig` محیط توسعه با مقدار `true` هست
- [ ] الگوی مصرف `=== true` است (نبودِ کلید یعنی UI قدیمی)
- [ ] تست: کلید غایب → false؛ کلید `true` → true؛ کلید `false` → false
- [ ] فلگ خاموش/غایب هیچ تفاوتی با رفتار فعلی اپ ایجاد نمی‌کند
