# 01: Stand up the new ontology path beside the current module

Jira: TECSM-29669

**What to build:** Add `OntologyNewArchitectureEnabled` and stand up the new client and middle layers beside the current manager. With the flag off or the key missing, ontology management behaves exactly as today. With the flag on, the six stores, the facade, and the middle layer can load data-model together with mapping-definition and can save data-model before mapping-definition. Pages still render through the current manager until later tickets switch the shells.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] Code default of `OntologyNewArchitectureEnabled` is `false`; development default is `true`; a missing key behaves as `false`; the key is not added to `web.uiconfig`
- [ ] Flag tests cover `true`, `false`, and a missing key
- [ ] Six stores exist for semantic entity, entity, semantic relation, relation, mapping, and the attribute catalog; mapping keeps micro-mappings and relation mapping records as two slices
- [ ] Stores update with the shared deep-patch helper and expose select signals only
- [ ] One facade is the only client class that injects a store; it exposes select signals and action methods
- [ ] `OntologyFacade` holds no business logic: it only exposes store signals and calls store updaters and dedicated services
- [ ] Mapping, id assignment, clearing modified flags, invalid-order detection, payload building, and save-outcome branching live outside the facade
- [ ] Provider lists are split by category, one file per category, under `ontology-client-providers` and `ontology-api-providers`
- [ ] `OntologyFacade` is provided directly on `AppComponent`; it has no separate provider category
- [ ] Stateful services, and any service that injects a stateful service, are provided on `AppComponent`
- [ ] Stateless services whose collaborators are root-resolvable use `providedIn: 'root'`
- [ ] DM HTTP providers (`ApiInformationService`, `HttpClientHandlerService`, `API_CONFIGS`, `VERSION_STRATEGY`), ontology queries, loader, saver, and the connection/source API services are provided on `AppComponent`
- [ ] Empty provider categories exist for later tickets: dirty tracking, attribute, mapping, compatibility, attribute API, and mapping API
- [ ] Client models and wire models stay separate, with an explicit mapper even when fields look identical
- [ ] Every frontend model name and every client field name makes the contents obvious; client models do not reuse vague backend field names such as `idByGuid`
- [ ] Wire field names stay as the backend contract after camelCase; wire type names still describe the payload and keep the `Wire` suffix
- [ ] Middle-layer load fetches data-model and mapping-definition together, maps each, and fills the stores
- [ ] Middle-layer save builds the payload, sends data-model first, and sends mapping-definition only if data-model succeeded
- [ ] Save-outcome tests cover both succeed, data-model fails, only mapping-definition fails, and both fail, including applying data-model ids when only mapping-definition fails
- [ ] Colocated unit specs exist for every new store, the facade, and every new middle-layer mapper and query
- [ ] With the flag off, entity, relation, and attribute pages still load and save through the current manager
