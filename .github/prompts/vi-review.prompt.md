---
description: 'Review a package against its acceptance criteria'
---

Work package: ${input:package:Enter the work package ID, e.g. WP-001}

Read the requested package and inspect the branch diff from the merge base with main plus staged, unstaged and relevant new files. Review independently without edits. Look for regressions, missing tests, leakage of private data, false success, stale state and scope creep. Report findings by severity with file and line references. Map each criterion to evidence or gaps. Draft the PR summary including the actual issue number if known. Do not publish.
