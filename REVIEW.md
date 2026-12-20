# Review

This review runs inside the delivery pipeline. The PR under review is already known. Do not ask for a PR id or URL. Do not explain how to invoke `/pr-review`.

## Required behaviour

- Be precise. Read the full PR delta and the rule sources before writing any finding.
- Take time. Do not skim, sample, or stop after the first few files. Review every new production and test change this PR actually adds.
- Apply `/pr-review` in full. Follow `Web/WebUI/.cursor/commands/pr-review.md` for review criteria, scope, severity, and comment shape. Do not invent a private checklist or replace that command with a summary review.

## MCP

This run has no MCP access. Do not call Azure DevOps MCP tools. Do not try to fetch the PR, post threads, list threads, or update the PR through MCP.

Inspect the PR from the local checkout and git history instead: the branch diff against `master`, the changed files, and the new-side line content.

## What to apply from `/pr-review`

1. Start with context `GLOBAL`.
2. Load and apply only these sources, in full, before writing findings:
   - `Web/WebUI/convention.md`
   - `Web/WebUI/.agents/RULES/coding/coding-principles.md`
   - `Web/WebUI/.agents/RULES/testing/tests-authoring-workflow.md`
   - `Web/WebUI/.agents/RULES/testing/tests-writing-principles.md`
3. Comment only on **new** code this PR adds. Map each finding to a concrete file and line range on the new side.
4. Write one finding per issue, using the `/pr-review` comment shape: first line exactly `` `AI Code Review:` ``, then **Must** / **suggestion** / **optional**, Persian RTL explanation, and the matching rule source.
5. Do not implement fixes, do not mark anything Fixed, and do not change PR labels or tags.

## Quality bar

- Prefer a slower, complete review over a fast, partial one.
- Cite the matching rule source in every finding.
- Return the findings to the pipeline. Do not paste a vague summary in place of file-and-line findings.
