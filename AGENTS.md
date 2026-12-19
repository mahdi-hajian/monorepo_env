# Agent instructions (analytics workspace)

**One Cursor rule** routes work: [`.cursor/rules/agent-routing.mdc`](.cursor/rules/agent-routing.mdc) — if you need to do X, read doc/skill Y.  
**Skills:** default **manual** (`disable-model-invocation: true`) via `@skill-name`.  
**Model-invoked (auto read):**  
- Web: `farsi-rtl-output`, `iap-unit-test-run`, `iap-lap-coding`, `iap-plugin-architecture-frontend`, `add-web-feature-flag`, `webui-coding`, `webui-testing`  
- IAP: `farsi-rtl-output`, `lap-fluent-validation`, `lap-language-dictionary`, `lap-feature-flag`, `build-project`, `run-unit-tests`, `trace-inside-methods`  
**Build / LAP `dotnet test` execution:** only when the user explicitly asks (IAP Karma may auto-run per `iap-unit-test-run`).

## Code discovery — use codebase-memory (required)

Use the **codebase-memory MCP graph** (codebase-memory-mcp tools) as the **first** tool for any code-discovery question in this monorepo — finding a symbol/class/service, who calls it, what it calls, call chains, dependencies, impact analysis, dead code, or architecture overview:

1. `search_graph` → find functions/classes/routes by pattern (also load the `codebase-memory` skill for the query syntax).
2. `trace_path` → callers / callees of a symbol.
3. `get_code_snippet` → read the exact source of a symbol.
4. `query_graph` / `get_architecture` → multi-hop questions and high-level structure.
5. Fall back to `read` / `grep` / `glob` only for string literals, error messages, config values, non-code files (Dockerfiles, shell scripts, configs), or when the graph returns nothing — then report that fallback.

Do **not** start with blind `grep`/`glob` for things the graph already indexes. Check `check_index_coverage` before making negative or exhaustive claims ("nothing calls X").

| Area | Canonical folder |
|------|------------------|
| C# rules + IAP skills | `MicroService.IAP/MicroService.IAP/.cursor/` (`rules/`, `skills/`) |
| WebUI RULES + team skills | `Web/WebUI/.agents/` (`RULES/`, `GLOBAL/IMAP/BDMP/DIAP/PAP/`) + `Web/WebUI/.cursor/rules/` |

**Full current index** (every skill stub + canonical reference): [`.agents/README.md`](.agents/README.md)

## Rules (C#) — via agent-routing

| Topic | Rule / skill |
|-------|--------------|
| Production C# (index: basics / DI / async / DTOs / TabService) | [`…/.cursor/rules/csharp-production.mdc`](MicroService.IAP/MicroService.IAP/.cursor/rules/csharp-production.mdc) (auto by `*.cs` globs) |
| Unit tests | [`…/.cursor/rules/csharp-test-style.mdc`](MicroService.IAP/MicroService.IAP/.cursor/rules/csharp-test-style.mdc) |
| Build / test / terminal (always) | [`…/.cursor/rules/global-workflow.mdc`](MicroService.IAP/MicroService.IAP/.cursor/rules/global-workflow.mdc) |
| FluentValidation | [`…/rules/lap-fluent-validation.mdc`](MicroService.IAP/MicroService.IAP/.cursor/rules/lap-fluent-validation.mdc) + [`…/skills/lap-fluent-validation`](MicroService.IAP/MicroService.IAP/.cursor/skills/lap-fluent-validation/SKILL.md) |
| Translations | [`…/rules/lap-language-dictionary.mdc`](MicroService.IAP/MicroService.IAP/.cursor/rules/lap-language-dictionary.mdc) + [`…/skills/lap-language-dictionary`](MicroService.IAP/MicroService.IAP/.cursor/skills/lap-language-dictionary/SKILL.md) |

**IAP project root:** `MicroService.IAP/MicroService.IAP` (SDK 8.0.x). Prefer `--no-restore`.

## Manual skills index (WebUI)

| Skill | When to `@` invoke | Path |
|-------|-------------------|------|
| `webui-coding` | WebUI TS/HTML/SCSS | `.agents/skills/webui-coding/SKILL.md` |
| `webui-testing` | WebUI `*.spec.ts` | `.agents/skills/webui-testing/SKILL.md` |
| `iap-lap-coding` | `iap/**` visualizer / explore | `.agents/skills/iap-lap-coding/SKILL.md` |
| `iap-plugin-architecture-frontend` | Visualizer plugins / MountPoint | `.agents/skills/iap-plugin-architecture-frontend/SKILL.md` |
| `iap-unit-test-run` | Run `iap/**` Karma specs | `.agents/skills/iap-unit-test-run/SKILL.md` |
| `add-web-feature-flag` | New typed web feature flag | `.agents/skills/add-web-feature-flag/SKILL.md` → GLOBAL |
| `document-web-feature-flag` | Document web feature flag | `.agents/skills/document-web-feature-flag/SKILL.md` |
| `iap-ogma-decoupling` | Ogma decoupling plan | `.agents/skills/iap-ogma-decoupling/SKILL.md` |
| `iap-branch-change-html-doc` | Branch → HTML doc | `.agents/skills/iap-branch-change-html-doc/SKILL.md` |
| `farsi-rtl-output` | Persian / RTL replies | `.agents/skills/farsi-rtl-output/SKILL.md` |
| `web-azure-devops-pr-followup` | ADO PR on **Web** | `.agents/skills/web-azure-devops-pr-followup/SKILL.md` |
| `web-pr-action` | WebUI branch vs master → HTML RTL PR summary | `.agents/skills/web-pr-action/SKILL.md` |
| `jira-product-subtasks` | Jira Sub-task copy: Persian product + DoD | `.agents/skills/jira-product-subtasks/SKILL.md` → GLOBAL |
| `jira-subtask-ops` | Create / rename TECSDM Subtasks via MCP (assign to me) | `.agents/skills/jira-subtask-ops/SKILL.md` → GLOBAL |
| `review-incident` | User-invoked `/review-incident` intake | `.agents/skills/review-incident/SKILL.md` → GLOBAL |
| `review-incident-continue` | Continue after GLOBAL intake (IMAP + BDMP) | `.agents/skills/review-incident-continue/SKILL.md` → IMAP |
| `azure-devops-create-pr` | Open ADO PR for Web («PR بزن») | `.agents/skills/azure-devops-create-pr/SKILL.md` → GLOBAL |
| `iap-visualizer-playwright-ct` | `visualizer/**/*.component.pw.ts` harness | `.agents/skills/iap-visualizer-playwright-ct/SKILL.md` → IMAP |
| `imap-product-doc-prestart` | Gate Confluence story doc before FE start | `.agents/skills/imap-product-doc-prestart/SKILL.md` → IMAP |
| `bdmp-figma-implementation` | BDMP UI vs Figma (Termeh / AG Grid / RTL) | `.agents/skills/bdmp-figma-implementation/SKILL.md` → BDMP |

**GLOBAL stubs** (all `.agents/skills/<name>/`): `cypress-to-playwright-ct`, `mcp`, `running-and-debugging`, `request-mocking`, `running-code`, `test-generation`, `tracing`, `inspecting-element-attributes`, `add-new-platform`, `add-shared-library`, `add-web-feature-flag`, `angular-lazy-routing`, `architecture-review-html-fa`, `compare-endpoint-chunks`, `update-node-pnpm`.
**Catalog-only (no stub by design):** `DIAP` (incl. G6) and `PAP` skills — open from their team catalogs after context selection. Full index: [`.agents/README.md`](.agents/README.md).

## Manual skills index (C# / LAP)

| Skill | When to `@` invoke | Canonical |
|-------|-------------------|-----------|
| `build-project` | Build / compile | `…/skills/build-project/` |
| `run-unit-tests` | Run LAP.Tests | `…/skills/run-unit-tests/` |
| `lap-feature-flag` | Backend `Enable*` / `IOptions<T>` | `…/skills/lap-feature-flag/` |
| `lap-feature-flag-docs` | Document backend flag | `…/skills/lap-feature-flag-docs/` |
| `lap-fluent-validation` | FluentValidation / `IValidator<T>` | `…/skills/lap-fluent-validation/` |
| `lap-language-dictionary` | Translations / dictsource / fa-IR | `…/skills/lap-language-dictionary/` |
| `azure-devops-pr-followup` | ADO PR on **MicroService.IAP** | `…/skills/azure-devops-pr-followup/` |
| `azure-devops-pr-resolve` | Resolve IAP PR threads only | `…/skills/azure-devops-pr-resolve/` |
| `lap-pr-action` | IAP branch vs master → HTML RTL PR summary | `…/skills/lap-pr-action/` |
| `ef-sqlite-migrations` | EF Core SQLite dataset migrations | `…/skills/ef-sqlite-migrations/` |
| `mermaid` | Mermaid diagrams | `…/skills/mermaid/` |

`trace-inside-methods` (OTel span placement) is **model-invoked** — no `@` needed.

## Agent skills

### Issue tracker

Dual: local markdown under `.scratch/` plus Jira Subtasks via MCP (`user-MCP_DOCKER`), default parent [TECSDM-121817](https://jira.mohaymen.ir/browse/TECSDM-121817). See `Web/WebUI/.agents/GLOBAL/SKILLS/jira-subtask-ops/issue-tracker.md` (companion of the `jira-subtask-ops` skill).

### Ticket workflow

When a ticket's implementation is complete, ask the user first — never branch, commit, or push silently. On the user's approval, create a branch from `master` named `feature/<issuecode>-<title>` (e.g. `feature/TECSDM-160859-add-button-implimentations`). Commit, push, and PR only happen with explicit approval.

While implementing any ticket:

- Obey the project's coding rules and conventions (see the routing above: `.cursor/rules/`, `Web/WebUI/convention.md`, `.agents/RULES/`, team skill catalogs).
- Use codebase-memory (codebase-memory-mcp graph tools) where needed — prefer graph queries for code discovery and verification, with source read/grep fallback per the tool guidance.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Multi-context: root `CONTEXT-MAP.md` points at per-context `CONTEXT.md` files; system ADRs in `docs/adr/`. See `docs/agents/domain.md`.

## Related docs

- Nested IAP agents: `MicroService.IAP/MicroService.IAP/AGENTS.md`
- WebUI routing: `Web/WebUI/AGENTS.md`
