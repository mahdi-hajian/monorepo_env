# 02: Switch ontology shells to the facade and keep unsaved work across pages

Jira: TECSM-29670

**What to build:** With `OntologyNewArchitectureEnabled` on, the entity, relation, and attribute page shells load ontology data through the facade, keep unsaved edits when moving among those pages, and keep toolbar save, leave warnings, icon picker, side-list create and search, import, export, and graph view. Unmigrated children keep working through a temporary compatibility wrapper. With the flag off, the current manager still owns those pages.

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
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious
