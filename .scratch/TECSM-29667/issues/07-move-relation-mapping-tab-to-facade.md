# 07: Move the relation-mapping tab and four-step wizard onto the facade

Jira: TECSM-29677

**What to build:** With the flag on, the relation-mapping tab still maps one relation instance onto a data source through the four-step wizard. First party and second party stay as they are. The relation mapping record still uses the relation instance guid as its binding guid.

**Blocked by:** 05 — Move the entity relations tab and relation-create wizard onto the facade; 06 — Move the attribute-mapping tab onto the facade

**Status:** ready-for-agent

- [ ] Flag on: tab 4 still shows one mapping record per relation instance
- [ ] Flag on: creating, editing, or deleting a relation mapping record marks the model dirty
- [ ] Flag on: the four-step wizard still runs relation, source, relation-attribute mapping, then preview
- [ ] Flag on: first party and second party keep today's locked-side behavior on the entity page
- [ ] Flag on: `bindingGuid` remains the relation instance guid
- [ ] Flag on: the tab and wizard modal shell inject the facade only; wizard steps use inputs and outputs
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious
- [ ] Relation-mapping writes go through facade actions that only call stores or dedicated services; the facade holds no mapping logic
- [ ] Tab specs stub the facade; wizard-step specs pass inputs and assert outputs
- [ ] Flag off: tab 4 and the mapping wizard keep today's behavior
