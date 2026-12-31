# WP-001 — Repository setup and project scaffolding

## Objective
Establish a buildable frontend with one passing smoke test and GitHub Actions checks.

## Context and dependencies
Milestone 1 — Foundation. Dependencies: None after planning files are merged.

## Related specifications
06 §§6.2–6.3, 6.10. Numbers refer to files in docs. FS identifiers refer to 05-functional-specification.md.

## Requirements and constraints
Verify Node/npm compatibility and record exact versions. Scaffold Angular under frontend with strict TypeScript and CSS. Configure lint, formatting, Vitest and a lockfile. Add the agreed frontend dependencies when first used. Add PR and main verification jobs with minimal permissions and document local commands.

## Acceptance criteria
- [ ] WP-001-AC1 — A clean checkout supports npm ci, lint, formatting check, non-watch tests and production build from the documented location.
- [ ] WP-001-AC2 — A smoke test mounts the app. A deliberately broken local assertion is detected and then restored.
- [ ] WP-001-AC3 — CI runs checks without BC secrets or deployment. README documents setup and the actual commands.

## Test evidence and definition of done
Map the criteria above to reproducible checks and actual outcomes in the pull request. Record unavailable checks as unverified. Follow the shared definition of done in 07-implementation-plan.md.

## Out of scope
BC connection, business features, publication and placeholder AL projects.
