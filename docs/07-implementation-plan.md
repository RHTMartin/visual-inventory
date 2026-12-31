# Visual Inventory — Implementation plan
Hybrid delivery starts with a working mock overview and an early, isolated BC feasibility spike. After live reads, deliver each workflow across the UI, mock, AL and tests. The scope and acceptance criteria in [the functional specification](05-functional-specification.md) govern each increment. See [technical design](06-technical-design.md) for boundaries.

## Roadmap
Only milestone 1 has detailed work packages. Expand later entries before starting them. Dependencies are prerequisites, not GitHub issue numbers.

| ID | Deliverable | Depends on |
|---|---|---|
| **M1** | **Foundation** | |
| WP-001 | Scaffold and baseline CI | Initial documentation |
| WP-002 | BC feasibility report and risk probes | WP-001 |
| WP-003 | Domain and API contracts | WP-001, WP-002 findings |
| WP-004 | Application shell and navigation | WP-003 |
| WP-005 | Mock backend and demo data | WP-003, WP-004 |
| **M2** | **Inventory visibility** | |
| WP-006 | Graphical bin overview with mock inventory | WP-005 |
| WP-007 | List view and item/bin search | WP-006 |
| WP-008 | AL read APIs and permission foundation | WP-002, WP-003 |
| WP-009 | Authentication and live inventory overview | WP-007, WP-008 |
| WP-010 | Inventory change detection and polling | WP-009 |
| **M3** | **Inventory movements** | |
| WP-011 | Draft lifecycle and validation | WP-010 |
| WP-012 | Drag-and-drop and touch/keyboard equivalents | WP-011 |
| WP-013 | Synchronous posting with replay protection | WP-011, WP-012, verified BC transaction behavior |
| WP-014 | Persistent user basket and partial outcomes | WP-013 |
| WP-015 | Concurrency, lost responses and recovery testing | WP-014 |
| **M4** | **Physical inventory** | |
| WP-016 | Persistent sessions and stock baseline | WP-010, WP-015 |
| WP-017 | Counting UI including explicit zero and empty bins | WP-016 |
| WP-018 | Differences, additional items and unresolved finds | WP-017 |
| WP-019 | Review, conflict detection and confirmed posting | WP-018, verified count scope |
| **M5** | **Quality and delivery** | |
| WP-020 | Demo simulation panel | WP-019 |
| WP-021 | Cross-workflow regression and hardening | WP-020 |
| WP-022 | CI completion and mock-only Pages deployment | WP-021 |
| WP-023 | Portfolio documentation and release | WP-022 |

## GitHub Flow
1. Keep the specification in docs/work-packages. Create one GitHub issue per scheduled package with its ID, link, milestone and dependencies. Keep status and discussion in the issue. Avoid maintaining two copies of acceptance criteria.
2. Start a short-lived branch from current main. Example: feat/wp-001-project-setup. Plan with Copilot, review assumptions and approve the plan explicitly.
3. Implement in reviewable increments. Use Conventional Commits for meaningful changes. Run tests and inspect the diff before committing. Keep main green.
4. Open a PR targeting main with the actual issue number in the closing keyword. Run checks, inspect Copilot's self-review and perform a human review. Use Create a merge commit to retain branch commits. A solo maintainer reviews the diff without requiring independent approval from themselves.
5. Verify the merged result, issue closure and milestone progress. Record lessons and material design changes in docs/decisions. Use tags for tested releases.
6. Refine later specifications in small documentation PRs as evidence becomes available. Do not start a package merely because its predecessor merged.

## Definition of done
Every applicable acceptance criterion has evidence. Relevant tests and configured checks pass. The PR describes scope, changes, limitations and manual verification. Security, permissions and simulation boundaries are reviewed. Missing BC access is reported as an unverified dependency. Mock success does not prove live behavior. The owner performs the merge.
