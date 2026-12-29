# Spec: Convert the OM module into extensible, parallelizable pieces (TECSM-29667)

Status: ready-for-agent
Jira: TECSM-29667
Local: `.scratch/TECSM-29667/`
Glossary: `Web/WebUI/dm/CONTEXT.md`
Architecture: `Web/WebUI/dm/ARCHITECTURE.md`
ADRs: `docs/adr/0002-feature-flagged-mapping-tabs.md`, `docs/adr/0003-link-binding-guid-equals-relation-instance.md`

## Problem Statement

A data-model designer uses ontology management to define semantic entities, entities, semantic relations, relations, the shared attribute catalog, micro-mappings on the attribute-mapping tab, and relation mapping records on the relation-mapping tab. Today that work sits on one shared manager that owns state, load, save, dirty tracking, attribute lookup, and many UI helpers. Each of the entity, relation, and attribute pages creates its own copy of that manager, so moving between those pages throws local state away. Tabs, grids, wizard steps, mapping cards, and helper services reach into the manager directly, including a lookup that joins an attribute reference to its full definition. Because of that coupling, two people cannot safely change different tabs at the same time, a child UI piece cannot be mounted without the whole manager, and there is no stable place to add integration tests.

The designer still needs the same pages, the same save and leave warnings, and the same mapping tabs. The team needs the module split so work can proceed in parallel and so integration tests can stub backend traffic without driving the whole page through the old manager.

## Solution

Behind `OntologyNewArchitectureEnabled`, ontology management is split into a client layer and a middle layer.

The client layer keeps six stores, one per concept: semantic entity, entity, semantic relation, relation, mapping (micro-mappings and relation mapping records as two slices), and the shared attribute catalog. One facade is the only client class that talks to those stores. The facade holds no business logic: it only exposes store signals and calls store updaters and dedicated services. Tabs and modal shells read facade signals and call facade actions. Everything below them receives data through inputs and emits outputs. Shared components stay reusable and know nothing about a specific tab.

The middle layer is the only code that talks to the backend for ontology data. It maps client models to wire models and back, decides the save payload, loads data-model and mapping-definition together, and saves data-model before mapping-definition.

When the flag is off or the key is missing, the current manager and pages stay in place and the designer sees today's module. When the flag is on, the designer still uses the same ontology pages, with state that survives route changes among those pages, attribute names and types locked after first save, and save outcomes that keep local work instead of re-fetching.

## User Stories

1. As a data-model designer, I want ontology management to keep today's pages and flows when `OntologyNewArchitectureEnabled` is off, so that production users are not moved onto unfinished architecture.
2. As a data-model designer, I want a missing `OntologyNewArchitectureEnabled` key to behave like off, so that an absent config cannot silently enable the new path.
3. As a data-model designer, I want the new architecture when the flag is on in development, so that the team can exercise the split module before it is the default.
4. As a current-module user, I want mapping tabs 3 and 4 to keep following `OntologyMappingTabsNewUiEnabled`, so that the architecture flag does not replace the shipped mapping-tab flag.
5. As a current-module user, I want tabs 1 and 2 redesign flags to keep working independently of the architecture flag, so that UI flags and the architecture split stay separate switches.
6. As a data-model designer, I want to open the entity page and see semantic entities, entities, relations, attributes, and mappings loaded as they are today, so that the split does not change what I start with.
7. As a data-model designer, I want data-model and mapping-definition to load together, so that mapping tabs are not empty while ontology rows are already on screen.
8. As a data-model designer, I want to move from the entity page to the relation page and the attribute page without losing unsaved ontology edits, so that route changes inside ontology management do not discard my work.
9. As a data-model designer, I want semantic entities to remain the reusable base that entities inherit attributes from, so that inheritance still works after the split.
10. As a data-model designer, I want semantic relations to remain the reusable base that relations inherit attributes from, so that relation inheritance still works after the split.
11. As a data-model designer, I want tab 2 to keep listing relation instances, not semantic relations, so that mapping and related grids still talk about the concrete relation between two parties.
12. As a data-model designer, I want the attribute catalog to stay shared by entities and relations, so that one attribute definition is not copied into every owner.
13. As a data-model designer, I want an entity or relation to keep only attribute references plus per-owner settings such as required, use-inherited, and display order, so that editing a catalog definition does not require rewriting every owner row.
14. As a data-model designer, I want grids and tabs to show the joined attribute name and type from the catalog, so that I never see a bare GUID where a name belongs.
15. As a data-model designer, I want to edit an attribute name and type only before that attribute's first save, so that later mapping and inheritance do not go stale.
16. As a data-model designer, I want attribute name and type to lock after first save, so that a saved catalog row cannot be renamed or retyped from the UI.
17. As a data-model designer, I want changing the type of an unsaved attribute to clean incompatible micro-mapping column assignments, so that a type change cannot leave a mapping that no longer matches the source column.
18. As a data-model designer, I want that unsaved type-change cleanup to run whether or not the attributes-tab UI flag is on, so that the flag changes presentation only.
19. As a data-model designer, I want changing an entity's semantic base to add inherited attributes from the new base, mark them inherited, and mark the entity modified, so that inheritance still appears on the child.
20. As a data-model designer, I want changing a relation's semantic base to add inherited attributes the same way, so that relation inheritance matches entity inheritance.
21. As a data-model designer, I want inherited attributes from a previous semantic base to stay when the base changes, so that legacy inheritance behavior is preserved.
22. As a data-model designer, I want to add a semantic entity, entity, semantic relation, or relation and see it in the side list immediately, so that create still feels local until save.
23. As a data-model designer, I want edits on the attributes tab to mark the model dirty, so that save and leave warnings still appear.
24. As a data-model designer, I want edits on the relations tab to mark the model dirty, so that relation work is not lost without a warning.
25. As a data-model designer, I want creating, editing, or deleting a micro-mapping on the attribute-mapping tab to mark the model dirty, so that mapping work participates in the same save.
26. As a data-model designer, I want creating, editing, or deleting a relation mapping record to mark the model dirty, so that tab 4 work participates in the same save.
27. As a data-model designer, I want Map by Name, key checkboxes, and column assignment on the attribute-mapping tab to keep working, so that the architecture split does not regress mapping.
28. As a data-model designer, I want the four-step relation-mapping wizard to keep working, including first party and second party, so that tab 4 still maps a relation instance onto a data source.
29. As a data-model designer, I want a relation mapping record to keep using the relation instance guid as its binding guid, so that ADR 0003 still holds.
30. As a data-model designer, I want the Data References sidebar to keep listing micro-mapping cards for the selected entity, so that tab 3 layout stays familiar.
31. As a data-model designer, I want save to send only modified ontology rows and the current mapping definition, so that unchanged rows are not rewritten.
32. As a data-model designer, I want invalid or duplicate display orders to be recalculated on save as they are today, so that list order stays stable after persist.
33. As a data-model designer, I want save to persist the data-model before mapping-definition, so that mapping records can reference entity guids that did not exist in the backend yet.
34. As a data-model designer, I want mapping-definition not to be sent when data-model save fails, so that mappings cannot point at rows the backend never accepted.
35. As a data-model designer, I want a fully successful save to apply backend ids from the data-model response, clear the modified flags, show the success message, and leave me on the same page, so that I can keep working without a reload.
36. As a data-model designer, I want a fully successful save not to re-fetch ontology or mapping data, so that unsaved local rows created after the request started are not wiped.
37. As a data-model designer, I want a failed data-model save to keep my local state as it is, so that I can fix the problem and save again.
38. As a data-model designer, I want a successful data-model save followed by a failed mapping-definition save to still apply the data-model ids and keep my local mapping state, so that ontology ids are not lost just because mapping persist failed.
39. As a data-model designer, I want both saves failing to keep local state and skip re-fetch, so that a total outage does not erase the page.
40. As a data-model designer, I want backend ids after save to come only from the data-model save response, so that the page does not invent ids or wait for a reload.
41. As a data-model designer, I want the toolbar save button, the unsaved-changes browser warning, and the route leave confirmation to keep today's behavior, so that dirty tracking does not regress.
42. As a data-model designer, I want the icon picker used by ontology rows to keep working, so that entity and relation icons can still be chosen.
43. As a data-model designer, I want import, export, graph view, and side-list search to keep today's visible behavior when the new architecture is on, so that toolbar and list actions are not dropped by the split.
44. As a data-model designer, I want Termeh controls, the approved AG Grid wrapper, the existing DM palette, logical CSS, and rem units to stay in force, so that the split does not restyle the module.
45. As a data-model designer, I want every user-visible string to keep coming from the DM translation catalogs, so that no new locale literals appear in templates or TypeScript.
46. As a developer, I want six stores, one per ontology concept, so that entity work, relation work, attribute work, and mapping work can proceed in parallel.
47. As a developer, I want every store update to go through the shared deep-patch helper, so that store writes stay consistent.
48. As a developer, I want every store read exposed to the rest of the client as a select signal, so that UI code does not subscribe to store observables.
49. As a developer, I want stores provided once for the ontology-management parent route, so that entity, relation, and attribute pages share one in-memory model.
50. As a developer, I want one facade to own all store access, so that no tab, modal, grid, or helper injects a store.
51. As a developer, I want the facade to expose select signals for reads and action methods for writes, so that UI code has one client API.
52. As a developer, I want the facade to contain no business logic and only call stores and dedicated services, so that mapping, save outcomes, and id assignment stay out of the facade.
53. As a developer, I want load and save to go through the facade into the middle layer, so that UI code never builds a wire payload.
54. As a developer, I want dirty tracking and the icon picker exposed through the facade with unchanged behavior, so that page shells do not reach past the facade.
55. As a developer, I want only tabs and modal shells to inject the facade, so that child pieces can be reused and tested with inputs.
56. As a developer, I want page chrome that today owns load, save, and leave warnings to inject the facade as a shell, so that toolbar and side list do not become a second store API.
57. As a developer, I want modal content, wizard steps, grids, tables, cards, and chips to receive data as inputs and emit outputs, so that they do not know about stores or the facade.
58. As a developer, I want shared components to stay free of facade and store injection and free of tab-specific knowledge, so that a new tab can reuse them.
59. As a developer, I want tabs and modals to compose existing or new shared components instead of building new UI inline, so that the module stays extensible.
60. As a developer, I want client models and wire models to stay separate, with an explicit mapper even when the fields look identical, so that a backend rename cannot leak into the UI.
60a. As a developer, I want every frontend model name and every client field name to show what is inside, so that a reader does not have to open the type to learn its contents.
61. As a developer, I want the middle layer to keep attribute references and attribute definitions unjoined, so that joining stays a client select signal.
62. As a developer, I want the middle layer to be the only builder of the save payload, so that tabs cannot send ad-hoc backend bodies.
63. As a developer, I want existing retrieve and replace queries for data-model and mapping-definition to remain the HTTP boundary, so that integration tests can stub those calls.
64. As a developer, I want the legacy manager and its services to stay while the flag is off, so that rollback is a config change.
65. As a developer, I want no new `Dm*` feature flags, so that ontology flags keep the `Ontology*` prefix.
66. As a developer, I want a colocated unit spec for every store, the facade, and every middle-layer mapper and query, so that the new seams are covered before UI migration finishes.
67. As a developer, I want tab and modal-shell tests to stub the facade, so that UI tests no longer mock the whole legacy manager.
68. As a developer, I want child-component tests to pass inputs and assert outputs, so that those tests do not boot stores.
69. As a developer, I want flag tests to cover true, false, and a missing key, so that config absence cannot enable the new path.
70. As a QA engineer, I want an integration-test seam at the middle-layer HTTP boundary, so that a mounted tab can run against stubbed data-model and mapping-definition traffic.
71. As a QA engineer, I want the first integration tests to cover load of ontology plus mappings, a local edit, and save order, so that the new architecture is proven without a live backend.
72. As a QA engineer, I want integration tests to be able to mount one tab with a real facade and stubbed middle layer, so that tab work can be verified without the other tabs.
73. As a developer, I want BDMP's private attribute-merge helper left untouched, so that this story does not spill into warehouse grids.
74. As a developer, I want IAP and BDMP consumers of shared DM mapping widgets left untouched, so that ontology-management internals do not ripple into those modules.
75. As a maintainer, I want the legacy manager deleted only after the new architecture is on everywhere, so that the flag can still restore today's module.

## Implementation Decisions

- Scope is ontology management: semantic entities, entities, semantic relations, relations, the shared attribute catalog, micro-mappings, and relation mapping records. Connection objects, view designer, recycle bin, and admin settings stay outside this split.
- Delivery is gated by `OntologyNewArchitectureEnabled`. Code default is `false`. Development default is `true`. Consumption is `WebConfigService.getWebConfig().OntologyNewArchitectureEnabled === true`. A missing key behaves as `false`. The key is not added to `web.uiconfig`.
- Existing UI flags stay independent: `OntologyMappingTabsNewUiEnabled` still gates tabs 3 and 4; attributes and related redesign flags still gate those UIs. ADR 0002 is unchanged.
- While the flag is off, the legacy manager remains the owner of state, dirty tracking, save, leave warnings, and backend calls. No dual-write.
- While the flag is on, the client layer and the middle layer each own their models. The client never imports wire models. The middle layer never imports client models. Every conversion is an explicit mapper, including identical field sets.
- Every frontend model name, and every client field name, must make the contents obvious from the name alone. Client models do not reuse vague backend field names. The data-model save response ids live on the client as `ontologyElementIdByGuid`. Wire field names stay as the backend contract after camelCase; wire type names still describe the payload and keep the `Wire` suffix.
- Six component stores hold semantic entities, entities, semantic relations, relations, mappings, and the attribute catalog. Mapping state keeps micro-mappings and relation mapping records as two slices. Architecture load text that says "five stores" is read as filling every ontology store, including mappings.
- Stores are provided on the ontology-management parent route, not per page and not on the DM module. They survive changes among the entity, relation, and attribute pages. They are filled by the initial load and changed only through updaters. Save does not re-fetch or rebuild them. After the compatibility wrapper is removed, the parent route shell starts that initial load once; the entity, relation, and attribute pages do not load again.
- Every store write uses the shared deep-patch helper. Every store output used by the client is a select signal.
- One facade owns all store access. It is provided directly with the stores on `AppComponent`. It exposes select signals and action methods. Load, save, dirty tracking, and the icon picker go through it.
- Provider lists are split by category, one file per category. Stateful services and any service that injects a stateful service stay on `AppComponent`. Stateless services whose collaborators are root-resolvable use `providedIn: 'root'`. DM HTTP providers, ontology queries, loader, saver, and connection/source API services are provided on `AppComponent`. Empty provider categories exist for later tickets.
- `OntologyFacade` holds no business logic. It only forwards: expose store select signals, call store updaters, and call dedicated services. Mapping, joining, filtering, id assignment, clearing modified flags, invalid-order detection, payload building, and save-outcome branching live in stores or dedicated services. A facade method is a short call list.
- Tabs and modal shells may inject the facade and read its signals. Page chrome that today owns load, save, and leave warnings is treated as a shell and may inject the facade. Modal content, wizard steps, and any child of a tab or modal may not inject the facade or a store; they use inputs and outputs. Shared components follow the same child rule.
- Tabs and modals do not create new UI elements inline. Missing pieces are added as reusable shared components.
- Entities and relations store attribute references only. A select signal joins each reference with the catalog definition. Components read that joined result and do not call a lookup helper. The middle layer maps references and definitions separately and does not pre-join them.
- Attribute name and type are editable only while the row has no backend id. After save they are locked. Because of that lock, joined results do not need a later name/type propagation pass.
- When an unsaved attribute's type changes, incompatible micro-mapping column assignments are cleaned regardless of the attributes-tab UI flag.
- Changing a semantic base runs a store updater through the facade. Inherited attributes are added as inherited, the child is marked modified, and attributes inherited from a previous base are not removed.
- Load fetches data-model and mapping-definition together, maps each through the middle layer, and fills the stores. Attribute-reference resolution for display happens in the client join, not by mutating wire payloads.
- Save builds the payload in the middle layer from facade state, keeping today's modified-row, order-recalculation, and attribute rules. Data-model is sent first. Mapping-definition is sent only if data-model succeeded.
- Save outcomes: both succeed — apply data-model response ids, clear modified flags, emit saved, show success, no re-fetch. Data-model fails — keep local state, do not send mapping-definition, no re-fetch. Only mapping-definition fails — apply data-model response ids, keep local mapping state, no re-fetch. Both fail — keep local state, no re-fetch. There is no merge function. This mapping-definition-only failure path differs from legacy, where ids were applied only after both calls succeeded.
- Import, export, graph view, and side-list search keep current user-visible behavior. Under the flag they go through the facade or remain behind the same shell, and they do not reintroduce direct store access in children.
- UI rules from the DM agent guide remain: Termeh first, approved AG Grid wrapper, existing DM palette, logical CSS, rem units, translation catalogs only.
- No new `Dm*` flags. After the new architecture is on everywhere, delete the legacy services and `OntologyNewArchitectureEnabled`.
- Parallel work is possible because stores, facade, middle-layer mappers, and each tab/shell can move independently once the facade contract exists. Child UI migration can follow tab by tab.

## Testing Decisions

- A good test asserts external behavior at a seam: facade signals and actions, middle-layer load/save results, or child inputs and outputs. Tests do not assert private store internals, mapper helper names, or legacy manager fields.
- Primary client seam: the facade. Load, edit, inheritance, attribute join, dirty tracking, and save outcomes are observed through facade signals and actions. The rules themselves are tested on the stores and dedicated services. Facade specs assert forwarding calls, not business logic inside the facade. Tab and modal-shell specs stub the facade.
- Backend seam: the middle layer. Mapper round-trips, load of data-model plus mapping-definition, save order, and the four save outcomes are tested with HTTP queries stubbed. Existing retrieve, modification, mapping retrieve, and mapping replacement query specs are the prior art.
- Child seam is not a third architecture seam: grids, cards, wizard steps, and shared components are tested with inputs and outputs only.
- Stores get colocated unit specs because the architecture requires them, covering deep-patch updates and select-signal reads. Those specs support the facade seam; they are not the feature contract.
- Flag specs cover `true`, `false`, and a missing key by mocking web config.
- Spec titles use `SHOULD` / `WHEN`. Structure is AAA. Branch coverage stays at or above 80 percent.
- Prior art for unit tests: current DM manager, mapper, query, mapping-tab, and wizard specs.
- Integration tests are newly enabled by the middle-layer HTTP seam. DM has no Playwright or Cypress component tests today. The first integration suite mounts one ontology tab with a real facade, stubbed data-model and mapping-definition HTTP, and covers load, a local edit, and save order. IAP visualizer Playwright component tests and DIAP plugin integration tests are the workspace prior art for harness shape; DM needs its own harness because none exists.
- Tests are written with the new units. This spec does not require running the suite until implementation asks for it.

## Out of Scope

- Changing the product behavior of the attribute-mapping tab, the relation-mapping tab, or the relation-create wizard, except for routing their data through the new seams.
- New mapping persistence APIs or contract fields. ADR 0003 stays as it is.
- Connection-module CRUD, view designer, recycle bin, metadata, and admin settings.
- IAP visualizer mapping widgets and BDMP warehouse mapping, including BDMP's private attribute-merge helper.
- Turning `OntologyNewArchitectureEnabled` on in production, or deleting the legacy manager, before the new path is on everywhere.
- Redesigning Termeh, AG Grid, or the DM palette.
- Backend LAP changes, unless a later ticket proves the current data-model or mapping-definition contract cannot support the save-order rules.
- Writing the implementation tickets. This document is the spec only.

## Further Notes

- Ticket TECSM-29667 asks to turn the OM module into extensible pieces, make parallel work possible, and make integration tests possible. The architecture docs are the agreed design for that ticket.
- Glossary terms to keep: semantic entity, entity, semantic relation, relation, relation instance, micro-mapping, connection, data source, attribute-mapping tab, relation-mapping tab, Data References, Map by Name, relation-attribute mapping, relation mapping record, first party, second party. Do not use "relation type" or wire names such as link / instance entity in product language.
- Confirmed test seams: facade as the primary client seam; middle layer as the backend and integration-test seam.
- `OntologyFacade` is a pass-through. Do not put mapping, id assignment, dirty-flag clearing, order checks, payload building, or save-outcome branching in the facade.
- Page chrome injecting the facade is an explicit implementation decision so toolbar and side list do not violate the "only facade talks to stores" rule while still owning load, save, and leave warnings.
- After the temporary compatibility wrapper is removed, initial ontology load is owned once by the parent route shell (`AppComponent`). Entity, relation, and attribute pages do not start their own load.
- Legacy save applies ids only after both data-model and mapping-definition succeed. The new mapping-definition-only failure rule is intentional and must be covered by tests.
