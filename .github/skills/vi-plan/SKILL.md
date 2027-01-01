---
name: vi-plan
description: 'Prepare a read-only implementation plan'
argument-hint: '<work package ID, e.g. WP-001>'
disable-model-invocation: true
---
Work package: the ID the user supplies with this invocation, for example `/vi-plan WP-001`.

Before doing anything else:

1. Take the ID only from the text of this invocation or from the user's answer to your question. Never infer it from the branch, changed files or earlier conversation.
2. If the ID is missing, is not in the form `WP-` plus three digits, or more than one ID is given, ask which single work package to use and wait for the answer.
3. Verify that exactly one file matches `docs/work-packages/<ID>-*.md`. Otherwise stop and report it. A roadmap entry in `docs/07-implementation-plan.md` without such a file is not a specified work package.

Read the requested package, relevant specifications and scoped instructions. Inspect the current branch and working tree without edits. Map each criterion to likely files, tests and risks. List dependencies and decisions that require my input. Propose a small commit sequence. Stop before editing and wait for approval.
