---
name: azure-devops-create-pr
description: >-
  Creates an Azure DevOps pull request for Web/WebUI work: feature branch naming
  from the Jira issue key, commit only the intended files, push to origin, then
  open a PR into master with an RTL Persian title/description that has Summary
  bullets only by default, attaches the issue (Jira browse URL + ADO workItems
  when known), and never includes a Test plan. When the caller is /review-incident,
  also include How the bug was created, Code changes, and Suggested solution.
  Use when the user asks to open/create a PR, push a PR, or «PR بزن», or when
  /review-incident hands off after fix-approval (not GitHub `gh`).
scope: GLOBAL
globs: ""
use_when: User asks to open/create an Azure DevOps PR for this Web repo («PR بزن»), or /review-incident continues after fix-approval; not GitHub gh.
disable-model-invocation: false
---

# Azure DevOps create PR (Web)

**Canonical source:** [`Web/WebUI/.agents/GLOBAL/SKILLS/azure-devops-create-pr/SKILL.md`](../../../Web/WebUI/.agents/GLOBAL/SKILLS/azure-devops-create-pr/SKILL.md)

Read that file **full**. Do what it says.
