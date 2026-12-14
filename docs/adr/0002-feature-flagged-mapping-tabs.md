# Feature-flagged delivery of the entity-page mapping tabs

Status: **amended 2026-12-12** (Stage-2 review of the `/pipeline` run for TECSDM-160893 + TECSDM-161198).

The mapping tabs of the entity page — tab 3 «نگاشت مشخصه‌ها» (TECSDM-160893) and tab 4 «نگاشت روابط» (TECSDM-161198) — ship behind the **existing** web-config feature flag **`OntologyEntityRelationNewUiEnabled`** (the same flag that gates the entity/relation new-UI redesign). Both tabs are part of that same redesign surface, so a single flag toggles the whole new UI.

Flag rules (unchanged from module convention):

- Code default `false`; dev value `true` in `main/src/assets/configs/web.uiconfig` under `<!-- Ontology Flags -->`; consumed as `WebConfigService.getWebConfig()?.OntologyEntityRelationNewUiEnabled === true` (missing key behaves as `false`).
- Flag off — or key missing — must render **exactly** today's two-tab page with **no new DOM**: tabs 3/4 not registered, no strip `+` button, mapping state untouched (saved mappings are never dropped by toggling the flag).
- Visibility of tabs 3/4 additionally requires the same condition as tab 2 (non-semantic entity).

**Considered options**:

1. **One dedicated flag per phase** (initial Stage-1 proposal — rejected): `OntologyAttributeMappingTabEnabled` + `OntologyRelationMappingTabEnabled`. Rejected because the user explicitly decided both tabs follow the pre-existing `OntologyEntityRelationNewUiEnabled` flag — fewer flags, one switch for the whole redesigned entity page, no per-phase release dance.
2. **No flag** (rejected): the phase-3 Confluence spec mandates development behind a flag — the change affects current ontology-module users ("حتماً باید پشت فلگ توسعه یابد").
3. **Chosen: reuse `OntologyEntityRelationNewUiEnabled`** — couples mapping tabs to the relation-UI rollout deliberately: they ship as one UI generation.

Consequences:

- `web.uiconfig` / `BaseWebUiData` need **no changes** (flag already exists).
- Enabling the flag also enables phases 1–2 (tab 1/2 redesign) — accepted; phases 1–2 are already behind it.
- Tests must cover flag `true`, `false`, and missing key (mocking `WebConfigService.getWebConfig()`).