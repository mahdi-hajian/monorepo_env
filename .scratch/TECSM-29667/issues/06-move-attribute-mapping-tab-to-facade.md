# 06: Move the attribute-mapping tab onto the facade

Jira: TECSM-29674

**What to build:** With the flag on, the attribute-mapping tab keeps Data References, micro-mapping create/edit/delete, Map by Name, key checkboxes, and column assignment. Those edits mark the model dirty and go through the facade. Mapping tabs 3 and 4 still appear only when `OntologyMappingTabsNewUiEnabled` is on.

**Blocked by:** 02 — Switch ontology shells to the facade, keep unsaved work, join attributes, and lock name and type after first save; 04 — Move the entity attributes tab onto the facade

**Status:** ready-for-agent

- [ ] Flag on: Data References still lists micro-mapping cards for the selected entity
- [ ] Flag on: creating, editing, or deleting a micro-mapping marks the model dirty
- [ ] Flag on: Map by Name, key checkboxes, and column assignment keep today's behavior
- [ ] Flag on: the attribute-mapping tab and micro-mapping modal shell inject the facade only
- [ ] Mapping edits go through facade actions that only call stores or dedicated services; the facade holds no mapping logic
- [ ] Flag on: cards, grids, and modal content receive inputs and emit outputs
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious
- [ ] `OntologyMappingTabsNewUiEnabled` still gates tabs 3 and 4 independently of the architecture flag
- [ ] Tab specs stub the facade; child specs pass inputs and assert outputs
- [ ] Flag off: the attribute-mapping tab keeps today's behavior
