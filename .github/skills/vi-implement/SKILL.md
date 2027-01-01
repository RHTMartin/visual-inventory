---
name: vi-implement
description: 'Implement an approved package'
argument-hint: '<work package ID, e.g. WP-001>'
disable-model-invocation: true
---
Work package: the ID the user supplies with this invocation, for example `/vi-implement WP-001`.

Before doing anything else:

1. Take the ID only from the text of this invocation or from the user's answer to your question. Never infer it from the branch, changed files or earlier conversation.
2. If the ID is missing, is not in the form `WP-` plus three digits, or more than one ID is given, ask which single work package to use and wait for the answer.
3. Verify that exactly one file matches `docs/work-packages/<ID>-*.md`. Otherwise stop and report it. A roadmap entry in `docs/07-implementation-plan.md` without such a file is not a specified work package.

Check that the current conversation contains an approved plan for the requested package. If missing, stop and request it. Follow the plan and project instructions. Test first as agreed, make only scoped changes, run checks and self-review the diff. Report evidence by criterion and any residual risks. Leave changes for my review without committing or publishing.
