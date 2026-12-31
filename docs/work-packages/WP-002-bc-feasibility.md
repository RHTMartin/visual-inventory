# WP-002 — BC technical feasibility spike

## Objective
Produce a sanitized evidence report and recommendations in docs/decisions/wp-002-feasibility.md.

## Context and dependencies
Milestone 1 — Foundation. Dependencies: WP-001.

## Related specifications
06 §§6.1, 6.4–6.8, FS-00, FS-08. Numbers refer to files in docs. FS identifiers refer to 05-functional-specification.md.

## Requirements and constraints
Identify the actual build, symbols, test company configuration and permitted AL ID range. Probe authenticated company discovery through the intended proxy. Verify user identity in BC. Inspect stock calculation, Warehouse Entry version filtering and the safe boundary. Trace standard movement and count codeunits for commits and isolation. Use isolated probes only with authorization.

## Acceptance criteria
- [ ] WP-002-AC1 — Results separate observed, inferred and blocked findings. Document environment prerequisites without identifiers or credentials.
- [ ] WP-002-AC2 — Record a read test and whether Windows or Basic authentication was actually verified. Specify test cases for concurrent versions, empty bins and rollback after posting.
- [ ] WP-002-AC3 — For each unresolved risk name a follow-up check and the package it blocks. Obtain owner review before treating the spike as complete.

## Test evidence and definition of done
Map the criteria above to reproducible checks and actual outcomes in the pull request. Record unavailable checks as unverified. Follow the shared definition of done in 07-implementation-plan.md.

## Out of scope
Production changes, reusable product features and real stock postings. Use explicitly approved disposable test data for any write probe.
