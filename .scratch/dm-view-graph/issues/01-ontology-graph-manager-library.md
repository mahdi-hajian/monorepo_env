# 01: OntologyGraphManager library

**What to build:** Ship the thin `mohaymen-ontology-ogma` library with OntologyGraphManager so callers can set an ontology graph, run hierarchical/grid layout, search-and-locate by label, show simple tooltips, and destroy the engine—without visualizer GraphManager or pattern-drawing.

**Blocked by:** None (can start immediately).

**Status:** done

**Note (2026-12-05):** the library was later split — `OntologyGraphManager` and the engine port now live in **`ontology-graph-contract`**; `mohaymen-ontology-ogma` keeps only the Ogma adapter (`OntologyOgmaHostFactoryService` + `ONTOLOGY_OGMA_ENGINE_PROVIDER`). See `spec.md` Amendment B1. Do not scaffold the manager into `mohaymen-ontology-ogma` again.

**Jira:** TECSDM-159413

- [x] Library is wired into the WebUI workspace like sibling Mohaymen libs and exports OntologyGraphManager plus its thin graph DTO.
- [x] Manager supports setGraph, hierarchical layout, grid layout, search-and-locate, tooltips, clear/destroy without wiring/markers/fade/grouping APIs.
- [x] Unit tests cover the public contract / pure DTO→Ogma mapping at the secondary seam (no requirement for full WebGL CI canvas).
