# 07: Edge-to-node gap in View Graph like visualizer

**What to build:** In View Graph, edges should meet the entity circle the same way as in the visualizer. Always show the node frame circle (not only on hover). Hover/select must draw the highlight on the circle itself, not an outer ring that changes perceived gap. Align label hide zoom with visualizer default.

**Blocked by:** 01 — OntologyGraphManager library (done)

**Status:** ready-for-human

**Jira:** TECSDM-160357

## Notes for agent

- Permanent `innerStroke` frame (`#bcbcbc`) on mapped nodes; `outline: false`, `outerStroke: null`.
- Override Ogma default hover/select to red `innerStroke` (no outerStroke), same idea as visualizer `graph-core` styles.
- Label `minVisibleSize` derived from zoom `0.45` × node diameter / edge width.
- Node radius 25 + layout distances already scaled; keep edge shape as before.

## Acceptance

- [ ] Without hover, edges meet the visible node circle (no extra empty gap vs the frame).
- [ ] Hover/select highlight sits on the node circle, not as an outer ring that changes the gap.
- [ ] Gap looks consistent with visualizer at comparable zoom.
- [ ] Labels hide at roughly the same zoom threshold as visualizer.
