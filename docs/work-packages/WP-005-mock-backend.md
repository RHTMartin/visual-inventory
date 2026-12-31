# WP-005 — Mock backend and deterministic demo data

## Objective
Connect the shell to a repeatable, in-memory inventory data source.

## Context and dependencies
Milestone 1 — Foundation. Dependencies: WP-003, WP-004.

## Related specifications
FS-02, FS-03, FS-09, 06 §6.9. Numbers refer to files in docs. FS identifiers refer to 05-functional-specification.md.

## Requirements and constraints
Implement the read operations needed for WP-006 and WP-007. Provide two locations, empty bins, mixed units, repeated item numbers across bins and a catalog item absent from a bin. Use isolated fixture copies and reset behavior. Explicitly signal unsupported operations until their vertical slices implement them.

## Acceptance criteria
- [ ] WP-005-AC1 — A demo starts without credentials or network calls to BC. Reload and reset restore the original fixtures.
- [ ] WP-005-AC2 — Tests cover empty bins, two locations, catalog search, a missing item and mixed units without invalid totals.
- [ ] WP-005-AC3 — Repeated runs are independent. Unimplemented writes cannot report a successful posting. Document how to run and reset the demo.

## Test evidence and definition of done
Map the criteria above to reproducible checks and actual outcomes in the pull request. Record unavailable checks as unverified. Follow the shared definition of done in 07-implementation-plan.md.

## Out of scope
Live API calls, movement or count logic assigned to later slices and the WP-020 simulation panel.
