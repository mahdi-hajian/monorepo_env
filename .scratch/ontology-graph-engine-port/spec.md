# Spec: Ontology Graph — Vendor-Neutral Engine Port

Status: ready-for-agent
Jira: TECSDM-121817 (parent story; implementation Subtask is created by the developer when work starts)
Domain glossary: `GLOSSARY.md` (View Graph / OntologyGraphManager / Ontology Graph Engine)

## Problem Statement

View Graph renders the Data Model Design ontology through the thin `mohaymen-ontology-ogma` library, but that library is welded to one specific graph-engine vendor (Ogma). Engine types leak into the library's own public contract (the engine instance interface imports the vendor's raw-graph type; the factory type is derived from the vendor constructor), and vendor names appear in the public API (`ogmaFactory`, `OntologyOgmaHost`, `OntologyOgmaItemData`). As a result, evaluating or swapping the graph engine would mean rewriting library internals and touching product code, and nobody can state in one place what the library actually needs from an engine.

The sibling G6/DIA stack shows what happens without such a contract: hundreds of concrete engine-prefixed services, a global holder service for the raw engine instance, vendor types flowing into product code, and a second engine (X6) with no shared seam. We want the opposite: one small, vendor-neutral engine contract so that a future swap is "write one adapter", not "rewrite the feature".

## Solution

Introduce a **vendor-neutral engine port** inside `mohaymen-ontology-ogma`: a single interface `OntologyGraphEngine` (plus its factory and neutral raw-graph/stroke/shape/config types) describing exactly the operations `OntologyGraphManager` consumes today. The vendor library is confined to one adapter module that implements the port and maps neutral config to vendor config. The manager, the domain-to-graph mapper, and `dm` never see vendor types or names again. This is a behavior-neutral refactor: same rendering, same values, same colors — only ownership of types changes. Delivered as one PR (two commits) on the current phase-7 branch.

## User Stories

1. As a library maintainer, I want a single vendor-neutral engine interface (`OntologyGraphEngine`), so that swapping the graph engine only requires writing a new adapter.
2. As a future engine implementer, I want the port to list exactly what the library needs from an engine (load graph, layouts, locate, selection, interaction styles, tooltip hooks, destroy), so that I can size up an engine candidate against one document.
3. As a View Graph developer, I want the library's public contract free of vendor names and vendor types, so that the API describes what the library does instead of which product it happens to use.
4. As a library maintainer, I want vendor imports confined to one adapter module, so that the boundary is enforceable and greppable.
5. As a View Graph developer, I want the manager options field renamed from `ogmaFactory` to `ontologyGraphEngineFactory`, so that injecting a custom engine reads as a domain concept. **(superseded by Amendment A1)**
6. As a library maintainer, I want the engine instance created, owned, and destroyed by `OntologyGraphManager` via the injected factory, so that there is no global service-locator holding a live engine.
7. As a reviewer, I want the refactor to be behavior-neutral (identical numbers, colors, widths, and shapes), so that review stays mechanical and regression risk stays near zero.
8. As a test author, I want a shared `createMockOntologyGraphEngine` helper, so that manager tests fake the port instead of building ad-hoc engine doubles seventeen times.
9. As a test author, I want that helper kept internal to the library (not exported in the public API), so that the public surface stays production-only.
10. As a library maintainer, I want the item-data type renamed to `OntologyGraphItemData`, so that no public type carries a vendor name.
11. As a library maintainer, I want the domain-to-graph mapper renamed to `OntologyGraphToEngineMapperService` (with its constants module), so that its name stays true now that its output is the neutral engine graph.
12. As a library maintainer, I want the old vendor-named types (`OntologyOgmaHost`, `OntologyOgmaFactory`) and the old field name removed without compatibility aliases, so that the API surface does not accumulate dead names.
13. As a maintainer, I want the neutral raw-graph node data typing fixed to `OntologyGraphItemData` (not generic), so that the contract stays simple until a second consumer actually exists.
14. As a reviewer, I want the work delivered as one pull request with two commits (test scaffolding first, then the engine port), so that each commit is reviewable on its own while the PR stays atomic.
15. As a View Graph developer, I want `dm` changes limited to the option rename, so that product code is untouched apart from following the contract. **(superseded by Amendment A1 — `dm` now drops the field entirely)**
16. As a reviewer, I want a boundary check in the PR proving vendor imports exist only in the adapter module, so that the seam does not silently erode.
17. As a QA, I want the library build, the `dm` build, and the library Karma suite green at the end, so that "behavior-neutral" is proven, not promised.
18. As a library maintainer, I want the port to contain only operations actually consumed today (no speculative capabilities), so that the contract stays deep and small (YAGNI).
19. As a library maintainer, I want neutral types defined as owned declarations (not aliases over vendor types), so that a vendor type change cannot leak through the contract again.
20. As a future consumer, I want tooltip DOM-style injection to stay in the manager (an app-DOM concern), so that adapters stay purely about the engine.
21. As a developer, I want new commits on this branch to carry the `TECSDM-160357` ticket prefix, so that history stays traceable per review findings.
22. As a maintainer, I want the design decisions recorded in this spec (since no repo doc artifact is wanted), so that the rationale survives the conversation that produced it.

## Implementation Decisions

- **Port shape:** one interface `OntologyGraphEngine` with operation groups mirroring today's manager consumption exactly: graph load/clear, selection clearing and selection lists (nodes/edges, selected nodes/edges), hierarchical and grid layout, view locate (padding/duration), interaction style setters (hovered/selected node and edge), tooltip hooks (node/edge hover renderer with class/delay, hide), and destroy. No split into sub-interfaces: a single consumer exists and repo rules prefer minimal structure.
- **Naming family:** all engine contract types live under the `OntologyGraphEngine*` family — `OntologyGraphEngine`, `OntologyGraphEngineFactory`, `OntologyGraphEngineConfig`, `OntologyGraphEngineRawNode/RawEdge/RawGraph`, `OntologyGraphEngineStroke`, `OntologyGraphEngineEdgeShape`, `OntologyGraphEngineSelectableList`. The manager options field becomes `ontologyGraphEngineFactory` **(superseded by Amendment A1)**. Domain types keep the existing `OntologyGraph*` family; item data becomes `OntologyGraphItemData`.
- **Type ownership:** every neutral type is defined from scratch in the library's engine model area with zero vendor imports. Deliberately not type-aliases over vendor declarations (the G6 stack's `OgmaRawGraph = RawGraph<...>` pattern re-introduces the leak under a new name).
- **Data typing:** node/edge data on the raw graph is fixed to `OntologyGraphItemData` (label + tooltip lines). Not generic; a generic parameter can be added later without breaking callers if a real need appears.
- **Adapter:** the existing Ogma adapter module (factory service) keeps its vendor-honest name and becomes the only module allowed to import the vendor package. It implements `OntologyGraphEngineFactory`, mapping `OntologyGraphEngineConfig` onto the vendor constructor config one-to-one (container, renderer, background, font). The vendor-instance cast stays inside the adapter, where it is confined.
- **Mapper:** the domain-to-graph mapper is renamed `OntologyGraphToEngineMapperService` (module renamed accordingly) and emits `OntologyGraphEngineRawGraph`. Edge shape strings map one-to-one to what the current engine accepts; no shape semantics change. Its constants module is renamed with it and types its interaction stroke as `OntologyGraphEngineStroke`.
- **Manager:** `OntologyGraphManager` drops all vendor imports; it types its config as `OntologyGraphEngineConfig`, its engine as `OntologyGraphEngine`, and owns the engine lifecycle (create via factory in initialize, destroy in destroy). Tooltip DOM-style injection (style element id/content constants) stays in the manager; the tooltip constants module stays separate as decided earlier.
- **Old names:** `OntologyOgmaHost`, `OntologyOgmaFactory`, and the `ogmaFactory` field are hard-deleted with no aliases. Known consumers are only inside the library plus two `dm` lines (`ogmaFactory: null`), all updated in the same PR.
- **Test scaffolding:** `createMockOntologyGraphEngine` lives in a library testing module; it returns a jasmine-spy engine implementing `OntologyGraphEngine` with per-test overrides. Not exported from the public API. The `dm` mounter spec keeps its own manager spy (its subject is the manager, not the engine).
- **Behavior neutrality:** all constants, colors, widths, layout distances, and shape strings stay byte-identical; the tooltip style content is unchanged. This PR is a seam/refactor PR only.
- **Process:** same branch `feature/TECSDM-160357-fix-distance-between-edge-and-node`; one PR; two commits — (1) shared engine mock helper and its use in specs, (2) the engine port (types, adapter, mapper, manager, spec updates, `dm` rename). New commit messages carry the `TECSDM-160357` prefix. The earlier commit message without the prefix is left as-is (tracked separately).
- **Rationale from the G6/DIA review (why not that shape):** no per-operation concrete service sprawl (one port instead of hundreds of services); no global engine holder (explicit ownership in the manager); no vendor types in product code; vendor-neutral public names; barrel exports stay production-only; and a shared contract is what makes a second engine an adapter rather than a rewrite.

### Approved test seams (from design review)

1. **Primary:** `ontologyGraphEngineFactory` injection on manager options — `OntologyGraphManager` external behavior against a mock engine (via `createMockOntologyGraphEngine`). **(superseded by Amendment A1 — the seam is now the `ONTOLOGY_GRAPH_ENGINE_FACTORY` token)**
2. **Secondary:** `OntologyGraphToEngineMapperService.map()` — deterministic domain-to-neutral-graph mapping.
3. **Vendor-boundary:** the adapter factory service — neutral-config to vendor-config mapping (the only test touching vendor types).

## Testing Decisions

- Test **external behavior** only: what the manager does with the engine (which operations are called with which arguments), not private structure. Asserting engine call arguments (e.g. interaction stroke shapes `{color, width, minVisibleSize}`) is behavior; asserting private method names is not.
- The manager seam needs no canvas/WebGL: the mock engine stands in for the whole renderer, matching how the manager spec already fakes the engine today.
- The mapper seam is a deterministic pure mapping: same input DTO → same neutral raw graph; cover fallbacks (null color → white default, edge style/shape resolution) as the current mapper spec does.
- The adapter seam covers the neutral-to-vendor config mapping and instance creation; it is the only place a vendor type may appear in a test.
- Prior art: the existing manager, mapper, and host-factory specs in the library (updated mechanically); the `dm-view-graph` spec's testing decisions (façade-first, no brittle WebGL in CI).
- Boundary check: a grep in the PR showing the vendor package is imported only by the adapter module.
- Final verification (only on explicit user request): library build, `dm` build, and the library Karma suite.

## Out of Scope

- ESLint (or other) lock-in rule enforcing the vendor boundary — recorded follow-up
- Implementing a second engine adapter (G6, X6, or anything else)
- Aligning with the `LaGraph` contract in `base-contract` (iap's decoupling track) or cross-product engine unification
- Renaming the Ogma adapter module/class (it is vendor-honest; rename is optional follow-up)
- Cleaning the direct vendor `EdgeShape` import in `dm` pattern-drawing (separate feature)
- Any runtime or visual change: layout distances, colors, widths, tooltip look, behavior
- Rewriting the previous commit message to add the ticket prefix
- A repo doc/HTML artifact for the plan (spec in `.scratch/` is the record)
- Exporting the engine mock helper from the public API
- Generic typing of the raw-graph node data

## Further Notes

- Decisions were stress-tested in a design-tree review (grilling) and every branch was explicitly decided: naming family, hard deletion, single-interface port, mirror-current-shapes fidelity, mock helper placement, two-commit/one-PR delivery, and end-of-work verification.
- The G6/DIA problem list that motivated this shape (service sprawl, service-locator instance holder, vendor type leakage into product code, vendor-prefixed public names, open export surface, multiple engines without a shared contract) is summarized in the Solution and Implementation Decisions as rationale.
- Implementation starts only on the developer's go; the developer creates the Jira Subtask for it. The high-level narrative for the parent Story (TECSDM-121817) is prepared but pending: the Jira MCP tools were not connected in the session that produced this spec.

## Amendment A1 — engine factory moves from options field to DI token

Date: 2026-12-05 · Approved by developer · Scope: `mohaymen-ontology-ogma`, `dm`

**What changed.** The `ontologyGraphEngineFactory` field on `OntologyGraphManagerOptions` was **removed**. Engine selection now happens exclusively through a new `InjectionToken`:

```typescript
// mohaymen-ontology-ogma/src/lib/models/ontology-graph-engine-factory.token.ts
export const ONTOLOGY_GRAPH_ENGINE_FACTORY = new InjectionToken<OntologyGraphEngineFactory>(
    'ONTOLOGY_GRAPH_ENGINE_FACTORY',
    {providedIn: 'root', factory: () => { /* delegates to OntologyOgmaHostFactoryService */ }}
);
```

- `OntologyGraphManager` injects the token (`private readonly _ontologyGraphEngineFactory = inject(ONTOLOGY_GRAPH_ENGINE_FACTORY)`) and drops its last vendor-named dependency.
- Swapping the engine is now one `provide:` at the injector root; `dm` never names an engine and passes no factory.
- The default token factory still resolves to `OntologyOgmaHostFactoryService`, so behavior is unchanged.

**Superseded items:** user story 5, user story 15, the Naming-family implementation decision, and approved test seam 1 (see markers above).

**Rationale.** The options field was never used: its only consumer (`ViewGraphMounterService`) always passed `null`. A single DI path removes the ambiguity between "options override" and "default", and makes `dm` engine-agnostic. The per-call override capability is knowingly given up; only one consumer exists today.

**Boundary after this amendment.** `OntologyOgmaHostFactoryService` is referenced by exactly two things: the adapter module it lives in, and the token that wires it as default. No other module imports it.

**Still out of scope:** implementing a second engine adapter; the ESLint lock-in rule for the vendor boundary (recorded follow-up); any change under `dm/app/components/**` (pattern-drawing and visual-query remain directly coupled to Ogma).

## Amendment A2 — contract library split (`ontology-graph-contract`)

Date: 2026-12-05 · Approved by developer · Scope: `ontology-graph-contract` (new), `mohaymen-ontology-ogma`, `dm`

**What changed.** Everything engine-neutral that `dm` consumes moved out of `mohaymen-ontology-ogma` into a new Nx library **`ontology-graph-contract`** (path alias `@mohaymen/ontology-graph-contract`), while `mohaymen-ontology-ogma` keeps only the Ogma adapter.

- **`ontology-graph-contract`**: `models/` (incl. the engine port `OntologyGraphEngine*` and the token), `mappers/`, `ontology-graph-manager/`, `testing/`, and the engine-neutral `services/` (edge-label visibility, to-engine mapper).
- **`mohaymen-ontology-ogma`**: `OntologyOgmaHostFactoryService` + the new `ONTOLOGY_OGMA_ENGINE_PROVIDER`.
- The token **no longer has a default factory** (`new InjectionToken<OntologyGraphEngineFactory>('ONTOLOGY_GRAPH_ENGINE_FACTORY')` — no `providedIn`/`factory`). A default would force `contract → ogma`, a circular dependency.
- Engine wiring is now an explicit `Provider` in the adapter library:

```typescript
// mohaymen-ontology-ogma/src/lib/services/ontology-ogma-engine/ontology-ogma-engine.provider.ts
export const ONTOLOGY_OGMA_ENGINE_PROVIDER: Provider = {
    provide: ONTOLOGY_GRAPH_ENGINE_FACTORY,
    useFactory: (svc: OntologyOgmaHostFactoryService) => (config) => svc.create(config),
    deps: [OntologyOgmaHostFactoryService],
};
```

- `dm` provides it on the only mount point: `ViewGraphOverlayComponent.providers` (the decision the developer chose over app-root wiring). `dm` now has exactly **one** import from `@mohaymen-ontology-ogma` — that provider line.

**Supersedes from A1:** the token file path (`mohaymen-ontology-ogma/src/lib/models/…` → `ontology-graph-contract/src/lib/models/…`), the "`providedIn: 'root', factory:` default" shape, and the "boundary = two references" claim (the token no longer references the adapter at all).

**Behavior note.** Swapping engines is now `{provide: ONTOLOGY_GRAPH_ENGINE_FACTORY, useClass: …}` at the consuming injector; forgetting it yields a `NullInjectorError` at the mount point (covered by `ontology-graph-engine-factory.token.spec.ts`), instead of silently falling back to Ogma.

**Still out of scope:** same as A1, plus `dm/app/components/**` remains on Ogma and `pattern-drawing` / `visual-query` are untouched.

## Amendment A3 — port shaped as a method, provider without `useFactory`

Date: 2026-12-05 · Approved by developer · Scope: `ontology-graph-contract`, `mohaymen-ontology-ogma`

**What changed.** The engine port is no longer a function type; it is now a method on an abstract class, and the adapter provider no longer uses `useFactory`/`deps`:

```typescript
// contract — ontology-graph-engine-factory.ts
export abstract class OntologyGraphEngineFactory {
    public abstract create(config: OntologyGraphEngineConfig): OntologyGraphEngine;
}

// ogma — no useFactory, no deps
export const ONTOLOGY_OGMA_ENGINE_PROVIDER: Provider = {
    provide: ONTOLOGY_GRAPH_ENGINE_FACTORY,
    useExisting: OntologyOgmaHostFactoryService,
};

// manager
this._engine = this._ontologyGraphEngineFactory.create(engineConfig);
```

**Why (developer's objection to the previous shape):** `deps: [...]` is `any[]` — a mismatch between the factory signature and its dependencies surfaces only at runtime, with no compile error. A method call is checked by `tsc`.

**Guarantee added:** `OntologyOgmaHostFactoryService implements OntologyGraphEngineFactory`, so a signature change on either side is a **compile error** — the adapter can no longer drift from the port silently.

**Supersedes from A2:** the provider snippet in A2 (the `useFactory` closure + `deps`). The rest of A2 (token without default, provider registered on `ViewGraphOverlayComponent`, one `dm` import) stands.

**Cost accepted:** the port shape changed (`(config) => engine` → `.create(config)`), so this is not behavior-neutral in the strict "type-identical" sense — call sites inside the two libraries were updated in the same change (manager + its spec + adapter spec). `dm` needed **zero** edits.