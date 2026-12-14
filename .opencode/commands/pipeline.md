---
description: Multi-agent delivery pipeline: grill → design → spec → tickets → implement → PR review → dual review → debate → approval
---

# /pipeline

You are the **orchestrator** of a multi-agent delivery pipeline. The user invoked `/pipeline` with:

```text
$ARGUMENTS
```

Reply to the user in **Persian RTL** (`farsi-rtl-output`: one `<div dir="rtl" lang="fa">` container for all Persian prose; code and fences stay LTR, outside the div).

## Ground rules

- Run stages **sequentially**. Each stage runs in its own **subagent** (fresh context) unless this file says otherwise — the orchestrator only coordinates, collects outputs, and shows the user a short Persian progress summary between stages.
- **Standing approval:** invoking this command is the user's explicit approval to (a) create the feature branch and (b) **commit + push once per ticket** in Stage 5, plus review-fix commits in Stages 6 and 9. Nothing else gets committed or pushed; never amend or rebase pushed commits silently.
- **Commit+push gate per ticket/phase:** a ticket (or phase) counts as **done only after its commit is pushed to `origin`**. Never start the next ticket or the next phase until the current one is committed **and** pushed — no "finish first, push later", no working on two tickets at once. Report the pushed SHA to the user before moving on; if a push fails or is pending, stop and fix it (or ask) instead of continuing.
- Load `Web/WebUI/AGENTS.md` context selection (GLOBAL + the user's team) before any WebUI work, and follow `.cursor/rules/` always-apply rules.
- If a stage fails or its output is ambiguous, stop and ask the user — do not skip ahead.

## Stage 0 — Intake

Ask once for anything not present in `$ARGUMENTS`:

1. **Jira story key** (required for Stages 3–4), e.g. `TECSDM-123456`.
2. **Design source:** Figma URL, vibecode link, or `none`.
3. **Team context** (`IMAP` / `BDMP` / `DIAP` / `PAP`) if not detectable from the prompt.

Do not start Stage 1 until the story key and design source (or `none`) are known.

## Stage 1 — Grill (subagent → skill `grill-with-docs`)

Spawn a subagent that loads the skill `grill-with-docs` (it runs `grilling` + `domain-modeling`).

- Goal: a relentless interview that sharpens the plan/design until it is fully transparent — every ambiguity, edge case, and decision forced into the open.
- Capture decisions as docs as we go: ADRs under `docs/adr/` and glossary entries via `CONTEXT-MAP.md` / `CONTEXT.md` where they belong.
- **Returns:** the sharpened plan, the list of resolved open questions, and paths of every doc written.

## Stage 2 — Design transparency (subagent)

Spawn a subagent whose job is to make the design **complete and unambiguous**:

- **Figma URL given** → use the Figma MCP (`create_session` → `get_design_context` + `get_screenshot`), following the `/figma-design-to-code` workflow; for BDMP UI also apply `bdmp-figma-implementation`. Adapt the reference to this repo's components and tokens — do not copy blindly.
- **Vibecode link given** → fetch it and extract layout, states, interactions, and copy.
- **Neither** → interview the user for exactly the explanations needed until nothing about the UI/behaviour is left vague.
- **Returns:** a design brief covering layout, components, states (empty/loading/error), RTL behaviour, data shown, edge cases, and asset/screenshot links.

The orchestrator shows the brief to the user and waits for a short confirmation before Stage 3.

## Stage 3 — Spec (subagent → skill `to-spec`)

Spawn a subagent that loads the skill `to-spec` and:

1. Synthesises the conversation (Stages 1–2) into the spec template — no re-interviewing.
2. Publishes the spec **into the Jira story the user provided** (via the Docker MCP Atlassian tools), applying the `ready-for-agent` triage label where the tracker supports it.
3. **Assigns the task to the current user** (the story to the current MCP user), per the issue-tracker workflow.
- **Returns:** spec location (Jira story + local path if written) and the seam list confirmed with the user.

Check with the user that the testing seams match their expectations before continuing.

## Stage 4 — Tickets (subagent → skills `to-tickets` + `jira-product-subtasks` + `jira-subtask-ops`)

Spawn a subagent that loads `to-tickets` and breaks the spec into **tracer-bullet subtasks created inside the same Jira story**, obeying:

- `jira-product-subtasks`: Sub-task copy in plain **Persian product language** with a clear, transparent **Definition of Done** — less technical, product-focused.
- `jira-subtask-ops`: create via Docker MCP Atlassian (`jira_create_issue`), and **assign every new Sub-task to the current MCP user**.
- Vertical-slice rules and blocking edges from `to-tickets`; dependency order (blockers first).
- Apply `ready-for-agent` unless told otherwise. Do **not** modify or close the parent story.

The subagent must present the proposed breakdown (title / blocked-by / what it delivers per ticket) and **iterate with the user until the granularity and edges are approved** before creating anything in Jira.

- **Returns:** the approved list of subtask keys with their blocking edges.

## Stage 5 — Implement, one commit+push per ticket (subagent per ticket → skill `implement`)

Work the **frontier** (every subtask whose blockers are all done), in dependency order. For **each ticket**, spawn a fresh subagent that loads the skill `implement` and:

1. States the ticket key + title before starting (fetch it from Jira if the reference is ambiguous).
2. Creates the branch **once**, before the first ticket: `feature/<issuecode>-<title>` from `master` (per repo ticket-workflow rules). Reuse it for all tickets.
3. Implements with TDD at the pre-agreed seams where possible; runs typechecking and single test files regularly, full suite once at the end.
4. Loads `webui-coding` / `iap-lap-coding` (and the team's rules) for anything under `Web/WebUI`.
5. **Commits and pushes exactly once for this ticket** — message references the subtask key. Then reports: files touched, tests run, commit SHA.
6. Marks the subtask done in Jira if a transition is available; otherwise reports it for the user to move.

The orchestrator confirms each ticket's push to the user in one short Persian line and only then starts the next ticket.

## Stage 6 — PR + convention review

1. After **all** tickets are pushed, create the PR with the skill `azure-devops-create-pr` (Persian RTL title/description, Summary bullets, issue attached, **no Test plan**).
2. Run the pr-review workflow: load and follow `Web\WebUI\.cursor\commands\pr-review.md` **verbatim** against this PR (context `GLOBAL`, the three rule sources, `AI Code Review:` thread format). It only posts threads — it does not fix.
3. Then **fix** every finding: all **Must** items, and every **suggestion** the user agrees to (ask once, batch the list). Skip `optional` unless the user asks.
4. Commit + push the fixes (one commit, message `fix: pr-review findings (<PR id>)`), and reply `done with AI` / resolve threads only if the user asks.

## Stage 7 — Dual parallel review (two subagents, issued together)

Issue **both** subagent calls in the same turn, with a fresh context each. Give both: the diff command `git diff master...HEAD`, the commit list, the spec location, and the subtask keys.

- **Reviewer A — correctness:** bugs, wrong logic, unhandled edge cases, broken error paths, missing tests. Critique only; cite file + line.
- **Reviewer B — regression:** does this PR break previous behaviour, side-effect existing features, change defaults/contracts, or silently alter flows that existed before? Critique only; cite file + line and the prior behaviour.

Both must **criticise hard** — findings as concrete issues, not vague notes. Aggregate their two reports verbatim under `## Correctness` and `## Regression` headings; do not merge or rerank.

## Stage 8 — Debate + adjudication (subagent)

Spawn an adjudicator subagent with the two reports. It must:

1. Send the critiques back to the two reviewer sessions (follow-up messages) and **debate each finding** — challenge, defend, request evidence from the diff — until they converge on agreement per finding (accept / reject / needs-fix).
2. **Document the converged results** to `.scratch/<feature-slug>/review-decisions.md`: one entry per finding — verdict, rationale, agreed action, who argued what.
3. Return the decision doc path + a summary of accepted fixes.

The orchestrator then presents the doc to the user and **waits for explicit approval** — no fixes before approval.

## Stage 9 — Approval + landing

- On approval: apply the accepted fixes, run the test suite, commit + push (`fix: review decisions (<issuecode>)`), and update the decision doc with what landed.
- On rejection: apply only what the user countersmands, or stop if they say stop.
- Final report to the user (Persian RTL): ticket keys → commit SHAs, PR link, pr-review status, decision-doc path, and anything left open.

## Anti-goals

- Do not skip a stage "because it looks unnecessary" — only the user may waive a stage, explicitly.
- Do not create Jira issues outside the given story; do not touch the parent story's fields.
- Do not push anything that is not per the standing approval above.
- Do not let reviewers implement fixes — critique only (Stage 8 decides, Stage 9 applies).
