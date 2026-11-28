# 05: Floating View Graph chrome on canvas

**What to build:** View Graph top controls (layout, search, close) float over the graph canvas instead of occupying a separate chrome strip that shrinks the canvas. Match Figma: controls sit on the graph, not in a white bar above it.

**Blocked by:** 03 — Overlay layout + search chrome (done)

**Status:** done

**Jira:** TECSDM-160215

- [x] Overlay chrome does not reserve a full-width white strip above the canvas.
- [x] Layout / search / close controls render over the graph surface.
- [x] Graph remains visible under/around chrome to the edges of the overlay.
- [x] Existing layout / search / close behavior still works.
