# 08: Move the relation page and attribute page onto the facade

Jira: TECSM-29675

**What to build:** With the flag on, the relation page and the attribute catalog page use the same facade, dirty tracking, and save path as the entity page. Their child tables no longer inject the current manager.

**Blocked by:** 02 — Switch ontology shells to the facade, keep unsaved work, join attributes, and lock name and type after first save; 05 — Move the entity relations tab and relation-create wizard onto the facade

**Status:** ready-for-agent

- [ ] Flag on: the relation page loads and edits semantic relations and relations through the facade
- [ ] Flag on: the attribute page loads and edits the shared attribute catalog through the facade
- [ ] Flag on: edits on those pages mark the model dirty and use the same save and leave warnings
- [ ] Flag on: child tables on those pages receive inputs and emit outputs
- [ ] Those pages use facade actions that only call stores or dedicated services; the facade holds no business logic
- [ ] Flag on: moving from those pages back to the entity page keeps unsaved work
- [ ] Page specs stub the facade; child specs pass inputs and assert outputs
- [ ] Any new frontend model or client field added here has a name that makes its contents obvious
- [ ] Flag off: both pages keep today's behavior
