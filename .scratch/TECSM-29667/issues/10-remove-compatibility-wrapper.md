# 10: Remove the temporary compatibility wrapper

Jira: TECSM-29678

**What to build:** After every ontology surface has moved, remove the temporary compatibility wrapper. With the flag on, no ontology child still talks to the current manager. The current manager remains only for flag off. Deleting the manager and the flag stays out of this ticket.

**Blocked by:** 04 — Move the entity attributes tab onto the facade; 05 — Move the entity relations tab and relation-create wizard onto the facade; 06 — Move the attribute-mapping tab onto the facade; 07 — Move the relation-mapping tab and four-step wizard onto the facade; 08 — Move the relation page and attribute page onto the facade

**Status:** ready-for-agent

- [ ] Flag on: tabs, modal shells, and page chrome inject the facade only
- [ ] Flag on: `OntologyFacade` still holds no business logic and only calls stores and dedicated services
- [ ] Flag on: modal content, wizard steps, grids, tables, cards, chips, and shared components do not inject the facade, a store, or the current manager
- [ ] Flag on: the compatibility wrapper is gone
- [ ] Flag off: the current manager still owns ontology management
- [ ] The current manager and `OntologyNewArchitectureEnabled` are not deleted in this ticket
