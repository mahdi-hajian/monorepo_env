# 10: Remove the temporary compatibility wrapper

Jira: TECSM-29678

**What to build:** After every ontology surface has moved, remove the temporary compatibility wrapper. With the flag on, no ontology child still talks to the current manager. The current manager remains only for flag off. Deleting the manager and the flag stays out of this ticket. With the flag on, ontology data is loaded once from the parent route shell (`AppComponent`); the entity, relation, and attribute pages do not start their own load, hydrate, or capture.

**Blocked by:** 04 — Move the entity attributes tab onto the facade; 05 — Move the entity relations tab and relation-create wizard onto the facade; 06 — Move the attribute-mapping tab onto the facade; 07 — Move the relation-mapping tab and four-step wizard onto the facade; 08 — Move the relation page and attribute page onto the facade

**Status:** ready-for-agent

- [ ] Flag on: tabs, modal shells, and page chrome inject the facade only
- [ ] Flag on: `OntologyFacade` still holds no business logic and only calls stores and dedicated services
- [ ] Flag on: modal content, wizard steps, grids, tables, cards, chips, and shared components do not inject the facade, a store, or the current manager
- [ ] Flag on: the compatibility wrapper is gone
- [ ] Flag on: ontology load runs once from the parent route shell (`AppComponent`), through the facade
- [ ] Flag on: entity, relation, and attribute page shells do not call load, hydrate, or capture
- [ ] Flag on: moving among entity, relation, and attribute pages reuses the already loaded stores and keeps unsaved edits
- [ ] Flag on: opening settings, recycle bin, connections, or views does not have to own ontology page load
- [ ] Flag off: the current manager still owns ontology management
- [ ] Flag off: entity, relation, and attribute pages still load through the current manager as today
- [ ] The current manager and `OntologyNewArchitectureEnabled` are not deleted in this ticket
