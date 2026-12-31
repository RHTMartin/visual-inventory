# WP-003 — Domain models and API contracts

## Objective
Specify a typed InventoryApi boundary shared by live and mock implementations.

## Context and dependencies
Milestone 1 — Foundation. Dependencies: WP-001 and reviewed WP-002 findings.

## Related specifications
FS-00 through FS-09, 06 §§6.3–6.8. Numbers refer to files in docs. FS identifiers refer to 05-functional-specification.md.

## Requirements and constraints
Model scoped identities, quantities, units, bin contents, draft and count states, outcome uncertainty and lossless cursors. Define the operations, inputs, errors and return types. Document proposed wire mappings separately from verified BC behavior. Include examples for both movement modes and count exceptions.

## Acceptance criteria
- [ ] WP-003-AC1 — Tests distinguish zero from missing counts and preserve identical bin codes at different locations.
- [ ] WP-003-AC2 — A row version above the JavaScript safe integer range survives a round trip. Unknown outcomes cannot be treated as success.
- [ ] WP-003-AC3 — Domain and interface types compile without Angular or HTTP imports. A typed test double exercises representative reads and failures.

## Test evidence and definition of done
Map the criteria above to reproducible checks and actual outcomes in the pull request. Record unavailable checks as unverified. Follow the shared definition of done in 07-implementation-plan.md.

## Out of scope
Production adapters, real posting and full workflow UI.
