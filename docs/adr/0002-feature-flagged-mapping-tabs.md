# Feature-flagged delivery of the entity-page mapping tabs

Status: **amended 2026-12-19** (TECSDM-161198 Stage-1: shipped flag key is `OntologyMappingTabsNewUiEnabled`; previous ADR text named a key that is no longer in WebUI).

The mapping tabs of the entity page — tab 3 «نگاشت مشخصه‌ها» (TECSDM-160893) and tab 4 «نگاشت روابط» (TECSDM-161198) — ship behind the typed web-config feature flag **`OntologyMappingTabsNewUiEnabled`**. Tabs 1–2 (attributes / related) use a separate flag: **`OntologyAttributesAndRelatedTabsNewUiEnabled`**.

Flag rules:

- Code default `false` in `base-contract/src/lib/web-config/dm/dm-web-configs-defaults.ts`; development default `true` in `dm-web-configs-dev-defaults.ts`. Do not add this key to `web.uiconfig`.
- Consumed as `WebConfigService.getWebConfig()?.OntologyMappingTabsNewUiEnabled === true` (missing key behaves as `false`).
- Flag off — or key missing — must render **exactly** today's two-tab page with **no new DOM**: tabs 3/4 not registered, no strip `+` button, mapping state untouched (saved mappings are never dropped by toggling the flag).
- Visibility of tabs 3/4 additionally requires the same condition as tab 2 (non-semantic entity).

**Considered options**:

1. **One dedicated flag per phase** (initial Stage-1 proposal — rejected): `OntologyAttributeMappingTabEnabled` + `OntologyRelationMappingTabEnabled`.
2. **No flag** (rejected): the phase-3 Confluence spec mandates development behind a flag.
3. **Reuse `OntologyEntityRelationNewUiEnabled`** (earlier ADR text — superseded): that key is gone from WebUI. Tabs 3–4 already ship on `OntologyMappingTabsNewUiEnabled`.
4. **Chosen: keep shipped `OntologyMappingTabsNewUiEnabled` for tabs 3–4.** Tabs 1–2 stay on `OntologyAttributesAndRelatedTabsNewUiEnabled`.

Consequences:

- Tabs 3–4: `OntologyMappingTabsNewUiEnabled === true` (plus non-semantic entity).
- Tabs 1–2 redesign: `OntologyAttributesAndRelatedTabsNewUiEnabled === true` (independent).
- Tests must cover flag `true`, `false`, and missing key (mocking `WebConfigService.getWebConfig()`).
- Do not reintroduce `OntologyEntityRelationNewUiEnabled`.
