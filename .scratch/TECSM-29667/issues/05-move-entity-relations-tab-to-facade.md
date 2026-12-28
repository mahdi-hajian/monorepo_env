# 05: Move the entity relations tab and relation-create wizard onto the facade

Jira: TECSM-29673

**What to build:** With the flag on, tab 2 still lists relation instances. Creating or editing a relation, including semantic-relation inheritance, goes through the facade. Wizard steps stay input/output only.

**Blocked by:** 02 — Switch ontology shells to the facade, keep unsaved work, join attributes, and lock name and type after first save

**Status:** ready-for-agent

- [ ] Flag on: tab 2 lists relation instances, not semantic relations
- [ ] Flag on: the relations tab and the modal shell that opens the create wizard inject the facade only
- [ ] Flag on: creating or editing a relation marks the model dirty
- [ ] Flag on: changing a relation's semantic base adds inherited attributes the same way entity inheritance does
- [ ] Inheritance runs in a store updater or dedicated service; `OntologyFacade` only calls that updater
- [ ] Flag on: inherited attributes from a previous semantic base stay when the base changes
- [ ] Flag on: wizard steps receive inputs and emit outputs; they do not inject the facade or a store
- [ ] Tab and modal-shell specs stub the facade; wizard-step specs pass inputs and assert outputs
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious
- [ ] Flag off: tab 2 and the create wizard keep today's behavior
