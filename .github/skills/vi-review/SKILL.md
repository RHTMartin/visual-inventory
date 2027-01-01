---
name: vi-review
description: 'Review a package against its acceptance criteria'
argument-hint: '<work package ID, e.g. WP-001>'
disable-model-invocation: true
---
Work package: the ID the user supplies with this invocation, for example `/vi-review WP-001`.

Before doing anything else:

1. Take the ID only from the text of this invocation or from the user's answer to your question. Never infer it from the branch, changed files or earlier conversation.
2. If the ID is missing, is not in the form `WP-` plus three digits, or more than one ID is given, ask which single work package to use and wait for the answer.
3. Verify that exactly one file matches `docs/work-packages/<ID>-*.md`. Otherwise stop and report it. A roadmap entry in `docs/07-implementation-plan.md` without such a file is not a specified work package.

Read the requested package and inspect the branch diff from the merge base with main plus staged, unstaged and relevant new files. Review independently without edits. Look for regressions, missing tests, leakage of private data, false success, stale state and scope creep. Report findings by severity with file and line references. Map each criterion to evidence or gaps. Draft the PR summary including the actual issue number if known. Do not publish.
