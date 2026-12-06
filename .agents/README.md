# `.agents` — analytics workspace agent skills

Skills default **manual** (`disable-model-invocation: true`); invoke with `@skill-name`.
**Model-invoked** stubs — Web: `farsi-rtl-output`, `iap-unit-test-run`, `iap-lap-coding`, `iap-plugin-architecture-frontend`, `add-web-feature-flag`, `webui-coding`, `webui-testing`.
IAP: `farsi-rtl-output`, `lap-fluent-validation`, `lap-language-dictionary`, `lap-feature-flag`, `build-project`, `run-unit-tests`.
**LAP `dotnet test` / build run:** only when user explicitly ask (IAP Karma follow `iap-unit-test-run`).
Routing index: [`../AGENTS.md`](../AGENTS.md) · one router rule: [`.cursor/rules/agent-routing.mdc`](../.cursor/rules/agent-routing.mdc)

**Canonical homes (no duplicate bodies at analytics root):**

- C# / LAP → [`MicroService.IAP/MicroService.IAP/.cursor/`](../MicroService.IAP/MicroService.IAP/.cursor/) (index: nested [`AGENTS.md`](../MicroService.IAP/MicroService.IAP/AGENTS.md))
- WebUI → [`Web/WebUI/`](../Web/WebUI/) (index: [`AGENTS.md`](../Web/WebUI/AGENTS.md), manifest [`skills-lock.json`](../Web/WebUI/skills-lock.json))

Root `skills/<name>/SKILL.md` files are **stubs** — they only point at the originals listed below.

---

## C# / LAP — rules (canonical: `MicroService.IAP/MicroService.IAP/.cursor/rules/`)

| Rule | Injection | Read |
|------|-----------|------|
| `global-workflow` | always | [`global-workflow.mdc`](../MicroService.IAP/MicroService.IAP/.cursor/rules/global-workflow.mdc) — no build/test unless asked; terminal discipline |
| `csharp-production` | auto by glob `*.cs` (IAP, LAP.Config*, LAP.Migration*) | [`csharp-production.mdc`](../MicroService.IAP/MicroService.IAP/.cursor/rules/csharp-production.mdc) — basics, DI, DTOs, ids, async/tracing, TabService |
| `csharp-test-style` | auto `LAP.Tests/**`, `**/*Tests.cs` | [`csharp-test-style.mdc`](../MicroService.IAP/MicroService.IAP/.cursor/rules/csharp-test-style.mdc) — AAA, NSubstitute, FluentAssertions |
| `lap-fluent-validation` | by description (MUST READ) | [`lap-fluent-validation.mdc`](../MicroService.IAP/MicroService.IAP/.cursor/rules/lap-fluent-validation.mdc) — canonical reference for validators |
| `lap-language-dictionary` | by description (MUST READ) | [`lap-language-dictionary.mdc`](../MicroService.IAP/MicroService.IAP/.cursor/rules/lap-language-dictionary.mdc) — canonical reference for translations |

## C# / LAP — skills (canonical: `MicroService.IAP/MicroService.IAP/.cursor/skills/`)

| Skill | When to invoke | Canonical | Root stub |
|-------|----------------|-----------|-----------|
| `build-project` | `dotnet build` (run only if asked) | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/build-project/SKILL.md) | [`skills/build-project`](skills/build-project/SKILL.md) |
| `run-unit-tests` | `dotnet test` (run only if asked) | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/run-unit-tests/SKILL.md) | [`skills/run-unit-tests`](skills/run-unit-tests/SKILL.md) |
| `lap-feature-flag` | Config toggles / `IOptions<T>` | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/lap-feature-flag/SKILL.md) | [`skills/lap-feature-flag`](skills/lap-feature-flag/SKILL.md) |
| `lap-feature-flag-docs` | Admin docs for flags | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/lap-feature-flag-docs/SKILL.md) | [`skills/lap-feature-flag-docs`](skills/lap-feature-flag-docs/SKILL.md) |
| `lap-fluent-validation` | FluentValidation / `IValidator<T>` | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/lap-fluent-validation/SKILL.md) | [`skills/lap-fluent-validation`](skills/lap-fluent-validation/SKILL.md) |
| `lap-language-dictionary` | Translations / dictsource / fa-IR | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/lap-language-dictionary/SKILL.md) | [`skills/lap-language-dictionary`](skills/lap-language-dictionary/SKILL.md) |
| `azure-devops-pr-followup` | Fix ADO PR comment (IAP) | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/azure-devops-pr-followup/SKILL.md) | [`skills/azure-devops-pr-followup`](skills/azure-devops-pr-followup/SKILL.md) |
| `azure-devops-pr-resolve` | Resolve ADO threads only | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/azure-devops-pr-resolve/SKILL.md) | [`skills/azure-devops-pr-resolve`](skills/azure-devops-pr-resolve/SKILL.md) |
| `lap-pr-action` | IAP branch vs master → HTML RTL PR summary | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/lap-pr-action/SKILL.md) | [`skills/lap-pr-action`](skills/lap-pr-action/SKILL.md) |
| `farsi-rtl-output` | Persian / RTL replies (C# side) | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/farsi-rtl-output/SKILL.md) | [`skills/farsi-rtl-output`](skills/farsi-rtl-output/SKILL.md) (points to Web IMAP copy) |
| `trace-inside-methods` | OTel / `ITraceInstrumentation` span placement | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/trace-inside-methods/SKILL.md) | [`skills/trace-inside-methods`](skills/trace-inside-methods/SKILL.md) |
| `ef-sqlite-migrations` | EF / SQLite migration work | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/ef-sqlite-migrations/SKILL.md) | [`skills/ef-sqlite-migrations`](skills/ef-sqlite-migrations/SKILL.md) |
| `mermaid` | Mermaid diagrams | [`SKILL.md`](../MicroService.IAP/MicroService.IAP/.cursor/skills/mermaid/SKILL.md) | [`skills/mermaid`](skills/mermaid/SKILL.md) |

---

## Web/WebUI — rules & entry points (canonical: `Web/WebUI/`)

**Entry / always-on rules** (`Web/WebUI/.cursor/rules/`):

| Rule | Read |
|------|------|
| `agent-routing-entrypoint` (always) | [`agent-routing-entrypoint.mdc`](../Web/WebUI/.cursor/rules/agent-routing-entrypoint.mdc) — start from `AGENTS.md` + `skills-lock.json` |
| `persian-rtl-responses` (always) | [`persian-rtl-responses.mdc`](../Web/WebUI/.cursor/rules/persian-rtl-responses.mdc) — `<div dir="rtl">` for Persian replies |
| Routing manifest | [`Web/WebUI/AGENTS.md`](../Web/WebUI/AGENTS.md) |
| Shared manifest | [`Web/WebUI/skills-lock.json`](../Web/WebUI/skills-lock.json) |
| Human convention | [`Web/WebUI/convention.md`](../Web/WebUI/convention.md) |

**Scoped rules** (`Web/WebUI/.agents/RULES/`) — load by scope (`coding` / `testing` / `integration`):

| Scope | Read |
|-------|------|
| coding | [`coding/coding-principles.md`](../Web/WebUI/.agents/RULES/coding/coding-principles.md) |
| testing | [`testing/tests-authoring-workflow.md`](../Web/WebUI/.agents/RULES/testing/tests-authoring-workflow.md) → [`testing/tests-writing-principles.md`](../Web/WebUI/.agents/RULES/testing/tests-writing-principles.md) |
| integration | [`integration/integration-authoring-workflow.md`](../Web/WebUI/.agents/RULES/integration/integration-authoring-workflow.md) → [`integration/playwright-writing-principles.md`](../Web/WebUI/.agents/RULES/integration/playwright-writing-principles.md) |

**Team locks + skill catalogs** (`Web/WebUI/.agents/<TEAM>/`) — pick by context (`DIAP` / `PAP` / `IMAP` / `BDMP` / `GLOBAL`; `IMAP`+`BDMP` load both):

| Team | Lock | Catalog |
|------|------|---------|
| `GLOBAL` | [`skill-lock.json`](../Web/WebUI/.agents/GLOBAL/skill-lock.json) | [`GLOBAL-SKILLS.md`](../Web/WebUI/.agents/GLOBAL/SKILLS/GLOBAL-SKILLS.md) |
| `IMAP` | [`skill-lock.json`](../Web/WebUI/.agents/IMAP/skill-lock.json) | [`IMAP-SKILLS.md`](../Web/WebUI/.agents/IMAP/SKILLS/IMAP-SKILLS.md) + [`ADDITIONAL-RULES/`](../Web/WebUI/.agents/IMAP/ADDITIONAL-RULES/) |
| `BDMP` | [`skill-lock.json`](../Web/WebUI/.agents/BDMP/skill-lock.json) | [`BDMP-SKILLS.md`](../Web/WebUI/.agents/BDMP/SKILLS/BDMP-SKILLS.md) |
| `DIAP` | [`skill-lock.json`](../Web/WebUI/.agents/DIAP/skill-lock.json) | [`DIAP-SKILLS.md`](../Web/WebUI/.agents/DIAP/SKILLS/DIAP-SKILLS.md) + [`DIAP-G6-SKILLS.md`](../Web/WebUI/.agents/DIAP/SKILLS/DIAP-G6-SKILLS.md) + [`ADDITIONAL-RULES/`](../Web/WebUI/.agents/DIAP/ADDITIONAL-RULES/) |
| `PAP` | [`skill-lock.json`](../Web/WebUI/.agents/PAP/skill-lock.json) | [`PAP-SKILLS.md`](../Web/WebUI/.agents/PAP/SKILLS/PAP-SKILLS.md) + [`ADDITIONAL-RULES/`](../Web/WebUI/.agents/PAP/ADDITIONAL-RULES/) |

Other canonical WebUI homes: Cursor agents/commands — [`Web/WebUI/.cursor/agents/`](../Web/WebUI/.cursor/agents/) (dia-*), [`Web/WebUI/.cursor/commands/`](../Web/WebUI/.cursor/commands/), [`Web/WebUI/.cursor/skills/web-pr-action`](../Web/WebUI/.cursor/skills/web-pr-action/SKILL.md).

## Web/WebUI — root stub skills

| Skill | When to invoke | Canonical (behind the stub) |
|-------|----------------|------------------------------|
| [`webui-coding`](skills/webui-coding/SKILL.md) | `Web/WebUI` TS/HTML/SCSS | [`convention.md`](../Web/WebUI/convention.md) + [`coding-principles.md`](../Web/WebUI/.agents/RULES/coding/coding-principles.md) |
| [`webui-testing`](skills/webui-testing/SKILL.md) | `*.spec.ts` | [`tests-authoring-workflow.md`](../Web/WebUI/.agents/RULES/testing/tests-authoring-workflow.md) + [`tests-writing-principles.md`](../Web/WebUI/.agents/RULES/testing/tests-writing-principles.md) |
| [`iap-lap-coding`](skills/iap-lap-coding/SKILL.md) | `iap/**` LAP / explore | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/iap-lap-coding/iap-lap-coding.md) |
| [`iap-plugin-architecture-frontend`](skills/iap-plugin-architecture-frontend/SKILL.md) | Visualizer plugins | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/iap-plugin-architecture-frontend/iap-plugin-architecture-frontend.md) |
| [`iap-unit-test-run`](skills/iap-unit-test-run/SKILL.md) | Run `iap` Karma specs | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/iap-unit-test-run/iap-unit-test-run.md) |
| [`add-web-feature-flag`](skills/add-web-feature-flag/SKILL.md) | New `web.uiconfig` flag + optional `WEB__` | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/add-web-feature-flag/add-web-feature-flag.md) |
| [`document-web-feature-flag`](skills/document-web-feature-flag/SKILL.md) | Document web flag | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/document-web-feature-flag/document-web-feature-flag.md) |
| [`iap-ogma-decoupling`](skills/iap-ogma-decoupling/SKILL.md) | Ogma decoupling plan | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/iap-ogma-decoupling/iap-ogma-decoupling.md) |
| [`iap-branch-change-html-doc`](skills/iap-branch-change-html-doc/SKILL.md) | Branch HTML doc | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/iap-branch-change-html-doc/iap-branch-change-html-doc.md) |
| [`farsi-rtl-output`](skills/farsi-rtl-output/SKILL.md) | Persian RTL replies | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/farsi-rtl-output/farsi-rtl-output.md) |
| [`web-azure-devops-pr-followup`](skills/web-azure-devops-pr-followup/SKILL.md) | ADO PR on **Web** repo | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/azure-devops-pr-followup/azure-devops-pr-followup.md) |
| [`web-pr-action`](skills/web-pr-action/SKILL.md) | WebUI branch vs master → HTML RTL PR summary | [`Web/.cursor/skills/web-pr-action`](../Web/WebUI/.cursor/skills/web-pr-action/SKILL.md) |
| [`jira-subtask-ops`](skills/jira-subtask-ops/SKILL.md) | Create/rename TECSDM Subtasks via MCP | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/jira-subtask-ops/SKILL.md) |
| [`jira-product-subtasks`](skills/jira-product-subtasks/SKILL.md) | Persian product copy + DoD for Jira | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/jira-product-subtasks/SKILL.md) |
| [`review-incident`](skills/review-incident/SKILL.md) | User-invoked `/review-incident` intake | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/review-incident/SKILL.md) |
| [`review-incident-continue`](skills/review-incident-continue/SKILL.md) | Continue after GLOBAL intake (IMAP body; BDMP sibling inside) | [`IMAP skill`](../Web/WebUI/.agents/IMAP/SKILLS/review-incident-continue/SKILL.md) |
| [`azure-devops-create-pr`](skills/azure-devops-create-pr/SKILL.md) | Open ADO PR for Web («PR بزن») | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/azure-devops-create-pr/SKILL.md) |
| [`iap-visualizer-playwright-ct`](skills/iap-visualizer-playwright-ct/SKILL.md) | `visualizer/**/*.component.pw.ts` harness | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/iap-visualizer-playwright-ct/iap-visualizer-playwright-ct.md) |
| [`imap-product-doc-prestart`](skills/imap-product-doc-prestart/SKILL.md) | Gate Confluence story doc before FE start | [`IMAP reference`](../Web/WebUI/.agents/IMAP/SKILLS/reference/imap-product-doc-prestart/imap-product-doc-prestart.md) |
| [`bdmp-figma-implementation`](skills/bdmp-figma-implementation/SKILL.md) | BDMP UI vs Figma (Termeh/AG Grid/RTL) | [`BDMP reference`](../Web/WebUI/.agents/BDMP/SKILLS/reference/bdmp-figma-implementation.md) |
| [`cypress-to-playwright-ct`](skills/cypress-to-playwright-ct/SKILL.md) | Convert `*.component.cy.ts` → `*.pw.ts` | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/cypress-to-playwright-ct/SKILL.md) |
| [`mcp`](skills/mcp/SKILL.md) | Playwright MCP live loops | [`GLOBAL playwright`](../Web/WebUI/.agents/GLOBAL/SKILLS/playwright/mcp.md) |
| [`running-and-debugging`](skills/running-and-debugging/SKILL.md) | Run/debug Playwright CT/e2e | [`GLOBAL playwright`](../Web/WebUI/.agents/GLOBAL/SKILLS/playwright/running-and-debugging.md) |
| [`request-mocking`](skills/request-mocking/SKILL.md) | `page.route` mocks for CT/e2e | [`GLOBAL playwright`](../Web/WebUI/.agents/GLOBAL/SKILLS/playwright/request-mocking.md) |
| [`running-code`](skills/running-code/SKILL.md) | Advanced waits/permissions/frames | [`GLOBAL playwright`](../Web/WebUI/.agents/GLOBAL/SKILLS/playwright/running-code.md) |
| [`test-generation`](skills/test-generation/SKILL.md) | Plan → generate → heal Playwright CT | [`GLOBAL playwright`](../Web/WebUI/.agents/GLOBAL/SKILLS/playwright/test-generation.md) |
| [`tracing`](skills/tracing/SKILL.md) | Trace capture for failed/flaky tests | [`GLOBAL playwright`](../Web/WebUI/.agents/GLOBAL/SKILLS/playwright/tracing.md) |
| [`inspecting-element-attributes`](skills/inspecting-element-attributes/SKILL.md) | Discover `data-testid` / DOM attrs | [`GLOBAL playwright`](../Web/WebUI/.agents/GLOBAL/SKILLS/playwright/inspecting-element-attributes.md) |
| [`add-new-platform`](skills/add-new-platform/SKILL.md) | New portal platform wiring | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/add-new-platform/SKILL.md) |
| [`add-shared-library`](skills/add-shared-library/SKILL.md) | New/extended publishable Angular lib | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/add-shared-library/SKILL.md) |
| [`angular-lazy-routing`](skills/angular-lazy-routing/SKILL.md) | Lazy routes / route refactors | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/angular-lazy-routing/angular-lazy-routing.md) |
| [`architecture-review-html-fa`](skills/architecture-review-html-fa/SKILL.md) | Persian RTL HTML review docs | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/architecture-review-html-fa/SKILL.md) |
| [`compare-endpoint-chunks`](skills/compare-endpoint-chunks/SKILL.md) | Compare JS chunk metrics | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/compare-endpoint-chunks/compare-endpoint-chunks.md) |
| [`update-node-pnpm`](skills/update-node-pnpm/SKILL.md) | Bump Node/pnpm pins + Harbor images | [`GLOBAL skill`](../Web/WebUI/.agents/GLOBAL/SKILLS/update-node-pnpm/SKILL.md) |

**Catalog-only Web skills (no root stub by design):** all `DIAP` (incl. G6) and `PAP` skills — open from their catalogs (`DIAP-SKILLS.md`, `DIAP-G6-SKILLS.md`, `PAP-SKILLS.md`) after context selection.

---

## Workspace-generic skills (root-owned, no external canonical)

`code-review`, `codebase-design`, `css-logical-properties-bidi`, `debug-mode`, `domain-modeling`, `grill-me`, `grill-with-docs`, `grilling`, `handoff`, `implement`, `implement-spec`, `to-spec`, `to-tickets` — see [`skills/`](skills/).
