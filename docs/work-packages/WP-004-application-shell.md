# WP-004 — Application shell and navigation

## Objective
Implement the original responsive shell with explicit demo status and three workspaces.

## Context and dependencies
Milestone 1 — Foundation. Dependencies: WP-003.

## Related specifications
04 §§2–4, FS-01, FS-09. Numbers refer to files in docs. FS identifiers refer to 05-functional-specification.md.

## Requirements and constraints
Set up navigation, localization, state boundaries and an injectable session context. Match the design reference for desktop and tablet. Render intentional empty states for unfinished workflows. Keep live actions unavailable until the adapter exists.

## Acceptance criteria
- [ ] WP-004-AC1 — Lagerübersicht, Umbuchung and Inventur can be reached by keyboard and touch, with clear active state.
- [ ] WP-004-AC2 — Demo identity is visible in each workspace. No URL parameter enables a live connection in the demo build.
- [ ] WP-004-AC3 — Component tests cover navigation and mode display. Record desktop and tablet viewport checks for overflow and focus.

## Test evidence and definition of done
Map the criteria above to reproducible checks and actual outcomes in the pull request. Record unavailable checks as unverified. Follow the shared definition of done in 07-implementation-plan.md.

## Out of scope
Stock grids, external authentication, posting and layout designer.
