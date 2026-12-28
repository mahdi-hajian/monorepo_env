# 03: Join attribute definitions and lock name and type after first save

Jira: TECSM-29671

**What to build:** With the flag on, entities and relations keep only attribute references. Tabs and grids show the joined catalog name and type. Attribute name and type stay editable only before first save. Changing an unsaved attribute's type always cleans incompatible micro-mapping column assignments, whether or not the attributes-tab UI flag is on.

**Blocked by:** 02 — Switch ontology shells to the facade and keep unsaved work across pages

**Status:** ready-for-agent

- [ ] Flag on: an entity or relation row stores attribute references plus per-owner settings, not a copied catalog definition
- [ ] Flag on: grids and tabs show the joined attribute name and type from the catalog, never a bare GUID where a name belongs
- [ ] Flag on: components read the joined result and do not call a lookup helper
- [ ] The attribute join is not implemented inside `OntologyFacade`; the facade only exposes the joined signal
- [ ] Flag on: name and type can be edited only while the attribute has no backend id
- [ ] Flag on: after first save, name and type are locked
- [ ] Flag on: changing an unsaved attribute's type cleans incompatible micro-mapping columns even when the attributes-tab UI flag is off
- [ ] Middle layer still maps attribute references and definitions separately and does not pre-join them
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious
- [ ] Flag off: current attribute lookup and type-change behavior stay as today
