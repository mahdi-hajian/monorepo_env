# Feature-flagged delivery of the entity-page mapping tabs

Status: **amended 2026-12-12** (Stage-2 review of the `/pipeline` run for TECSDM-160893 + TECSDM-161198).

The mapping tabs of the entity page — tab 3 «نگاشت مشخصه‌ها» (TECSDM-160893) and tab 4 «نگاشت روابط» (TECSDM-161198) — ship behind the web-config feature flag **`OntologyEntityRelationNewUiEnabled`**. Tabs 1–2 (attributes / related) use a separate flag: **`OntologyAttributesAndRelatedTabsNewUiEnabled`**.

Flag rules (unchanged from module convention):

- Code default `false`; dev value `true` in `main/src/assets/configs/web.uiconfig` under `<!-- Ontology Flags -->`; consumed as `WebConfigService.getWebConfig()?.OntologyEntityRelationNewUiEnabled === true` (missing key behaves as `false`).
- Flag off — or key missing — must render **exactly** today's two-tab page with **no new DOM**: tabs 3/4 not registered, no strip `+` button, mapping state untouched (saved mappings are never dropped by toggling the flag).
- Visibility of tabs 3/4 additionally requires the same condition as tab 2 (non-semantic entity).

**Considered options**:

1. **One dedicated flag per phase** (initial Stage-1 proposal — rejected): `OntologyAttributeMappingTabEnabled` + `OntologyRelationMappingTabEnabled`. Rejected because the user explicitly decided both tabs follow the pre-existing `OntologyEntityRelationNewUiEnabled` flag — fewer flags, one switch for the whole redesigned entity page, no per-phase release dance.
2. **No flag** (rejected): the phase-3 Confluence spec mandates development behind a flag — the change affects current ontology-module users ("حتماً باید پشت فلگ توسعه یابد").
3. **Chosen: reuse `OntologyEntityRelationNewUiEnabled` for tabs 3–4** — mapping tabs stay on this flag. Tabs 1–2 later moved to `OntologyAttributesAndRelatedTabsNewUiEnabled` so they can ship independently.

Consequences:

- Tabs 3–4: `OntologyEntityRelationNewUiEnabled === true` (plus non-semantic entity).
- Tabs 1–2 redesign: `OntologyAttributesAndRelatedTabsNewUiEnabled === true` (independent).
- Tests must cover flag `true`, `false`, and missing key (mocking `WebConfigService.getWebConfig()`).