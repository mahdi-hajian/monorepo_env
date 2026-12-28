# 02: Switch ontology shells to the facade, keep unsaved work, join attributes, and lock name and type after first save

Jira: TECSM-29670

**What to build:** With `OntologyNewArchitectureEnabled` on, the entity, relation, and attribute page shells load ontology data through the facade, keep unsaved edits when moving among those pages, and keep toolbar save, leave warnings, icon picker, side-list create and search, import, export, and graph view. Unmigrated children keep working through a temporary compatibility wrapper. Entities and relations keep only attribute references. Tabs and grids show the joined catalog name and type. Attribute name and type stay editable only before first save. Changing an unsaved attribute's type always cleans incompatible micro-mapping column assignments, whether or not the attributes-tab UI flag is on. With the flag off, the current manager still owns those pages, including today's attribute lookup and type-change behavior.

**Blocked by:** 01 — Stand up the new ontology path beside the current module

**Status:** ready-for-agent

- [ ] Flag on: opening the entity page loads semantic entities, entities, relations, attributes, and mappings together
- [ ] Flag on: moving among entity, relation, and attribute pages keeps unsaved ontology edits
- [ ] Flag on: toolbar save, browser leave warning, and route leave confirmation keep today's behavior
- [ ] Flag on: icon picker still works for ontology rows
- [ ] Flag on: adding a semantic entity, entity, semantic relation, or relation still appears in the side list immediately
- [ ] Flag on: import, export, graph view, and side-list search keep today's visible behavior
- [ ] Flag on: page shells inject the facade; they do not inject stores
- [ ] Flag on: facade load and save only call services and store updaters; shells do not rely on business logic inside the facade
- [ ] Unmigrated children still render through the temporary compatibility wrapper
- [ ] Flag off or missing key: shells still use the current manager and today's per-page state
- [ ] Shell specs stub the facade when the flag is on
- [ ] Flag on: an entity or relation row stores attribute references plus per-owner settings, not a copied catalog definition
- [ ] Flag on: grids and tabs show the joined attribute name and type from the catalog, never a bare GUID where a name belongs
- [ ] Flag on: components read the joined result and do not call a lookup helper
- [ ] The attribute join is not implemented inside `OntologyFacade`; the facade only exposes the joined signal
- [ ] Flag on: name and type can be edited only while the attribute has no backend id
- [ ] Flag on: after first save, name and type are locked
- [ ] Flag on: changing an unsaved attribute's type cleans incompatible micro-mapping columns even when the attributes-tab UI flag is off
- [ ] Middle layer still maps attribute references and definitions separately and does not pre-join them
- [ ] Flag off: current attribute lookup and type-change behavior stay as today
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious

## Comments

- Merged former local issue 03 (`TECSM-29671`) into this ticket so shells, unsaved work, attribute join, and name/type lock ship together.
