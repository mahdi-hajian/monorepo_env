# 09: Add DM integration tests for load, edit, and save order

Jira: TECSM-29676

**What to build:** Add the first DM integration-test harness so a mounted entity attributes tab can run with a real facade and stubbed data-model and mapping-definition HTTP. The suite covers load, a local edit, and save order.

**Blocked by:** 02 — Switch ontology shells to the facade, keep unsaved work, join attributes, and lock name and type after first save; 04 — Move the entity attributes tab onto the facade

**Status:** ready-for-agent

- [ ] A DM integration harness can mount one ontology tab without the other tabs
- [ ] The mounted tab uses a real facade and stubbed data-model and mapping-definition HTTP
- [ ] The real facade under test only forwards to stores and services; load, edit, and save rules are not implemented inside the facade
- [ ] A test loads ontology rows plus mappings and shows them on the attributes tab
- [ ] A test makes a local edit on that tab and sees the dirty/save path
- [ ] A test asserts save sends data-model before mapping-definition
- [ ] The suite does not require a live backend
