# 04: Move the entity attributes tab onto the facade

Jira: TECSM-29672

**What to build:** With the flag on, the entity-page attributes tab reads and writes through the facade. Changing a semantic base still inherits attributes, marks the entity modified, and keeps attributes inherited from a previous base. Child grids receive inputs and emit outputs.

**Blocked by:** 02 — Switch ontology shells to the facade, keep unsaved work, join attributes, and lock name and type after first save

**Status:** ready-for-agent

- [ ] Flag on: the attributes tab injects the facade and does not inject a store or the current manager
- [ ] Flag on: attribute edits on that tab mark the model dirty
- [ ] Flag on: changing an entity's semantic base adds inherited attributes, marks them inherited, and marks the entity modified
- [ ] Inheritance runs in a store updater or dedicated service; `OntologyFacade` only calls that updater
- [ ] Flag on: inherited attributes from a previous semantic base stay when the base changes
- [ ] Flag on: child grids, cells, and tables receive inputs and emit outputs
- [ ] Flag on: the tab does not create new UI elements inline
- [ ] Tab specs stub the facade; child specs pass inputs and assert outputs
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious
- [ ] Flag off: the attributes tab keeps today's behavior
