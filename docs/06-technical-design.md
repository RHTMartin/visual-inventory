# Visual Inventory — Technical Design

Version 1.0 · Phase 6 · 2026-12-31

This document records the design for the MVP. Read it alongside 03-mvp-scope.md, 04-ui-design.md and 05-functional-specification.md. Use Visual-Inventory-Prototype-v2.html as the interaction and appearance reference. The functional acceptance criteria govern where the prototype simulates or omits behavior.

The design decisions below guide implementation. Proposed names, paths, defaults and verification steps are identified separately. No live integration or deployment is claimed.

## 6.1 Target environment

Develop and test against the available Business Central on-premises Docker container. Record its actual BC build, country, AL runtime, symbol versions, API endpoint, TLS configuration and authentication method before configuring the AL projects. BC 29 was installed on a different computer. Do not assume the container runs BC 29.

Prepare for BC Online by isolating authentication and URL construction and using cloud-compatible AL where possible. SaaS certification and live SaaS testing are deferred. The MVP supports one company at a time, multiple basic locations with bins, inventory items in base units, and direct relocations. Apply FS-00 exclusions to every write, including tracking, variants and unsupported location setups.

## 6.2 Architecture and trust boundaries

    Browser — Angular SPA
      Components → SignalStores → InventoryApi
        ├── MockInventoryApi → synthetic in-memory data
        └── BcInventoryApi → BcHttp
              ├── On-premises → same-origin IIS / ARR → BC REST APIs
              └── Future SaaS → Entra ID / MSAL → BC REST APIs
    BC → AL API pages and queries → application codeunits → standard posting routines

BC owns posted stock, validation and live drafts. IIS serves the SPA and reverse-proxies requests. There is no separate application server or external inventory database. Inject InventoryApi once for the current connection scope. Keep HTTP, OData and authentication details out of components. A failed live connection stays in live mode and reports the failure.

The earlier dispatch application informed the architecture. Implement this project independently with original source, sample data, assets and configuration. No access to a private repository is required.

## 6.3 Technology and state ownership

| Area | Decision |
| --- | --- |
| Frontend | Angular 22, TypeScript 6, RxJS, Angular HttpClient |
| Presentation | Original semantic HTML and CSS, Angular CDK for drag-and-drop and interaction primitives |
| State and translation | NgRx SignalStore and Transloco |
| Authentication | Browser-integrated Windows authentication or NavUserPassword on-premises, MSAL Browser for future SaaS |
| Backend | AL extension and separate AL test extension |
| Tooling | npm lockfile, ESLint, Prettier, Vitest, Playwright, GitHub Actions |

Verify compatible package versions and Node runtime before scaffolding. Commit the lockfile. Prefer browser primitives and CDK over additional UI suites. Review new dependencies before adding them. Keep code, comments and project documentation in English. Use localizable UI strings and check German terminology against the target BC client.

| Store | Owns |
| --- | --- |
| SessionStore | Environment, company, user, mode, permissions and connection state |
| InventoryStore | Recorded quantities, bin contents, refresh status and cursors per scope |
| MovementStore | Movement editor, persisted basket projections and submission outcomes |
| PhysicalInventoryStore | Count sessions, immutable baseline, entered quantities, exceptions and review state |
| ViewStore | Active task, search, selected bins, graphical/list view |

One shared view model serves mouse, keyboard and touch. Dropping an item opens a draft for review. Users can achieve the same result by selecting source and destination. Use the same data for graphical and list views. Group bins logically by code where useful and fall back to a deterministic flat list. Never sum unrelated units or infer capacity from stock. Keep recorded stock distinct from movable quantity.

## 6.4 BC API surface

Use the Microsoft standard companies endpoint for company discovery. Implement other domain endpoints in an independently versioned AL extension. The following entity names are proposed. Validate the final contract against the target environment's metadata.

| Entity set | BC source | Access and purpose |
| --- | --- | --- |
| locations | Location | Read codes, names and supported warehouse features |
| bins | Bin | Read bin identity, location, restrictions and empty bins |
| binContents | Bin Content and calculated quantities | Read current contents per bin with item, unit and eligibility |
| items | Item and related setup | Search catalog independently of bin contents, include posting eligibility and reason |
| unitsOfMeasure | Unit of Measure | Read unit codes and descriptions |
| warehouseChanges | Warehouse Entry | Read affected location/bin keys in a bounded version interval |
| inventoryMovements | VI Inventory Movement | Create, retrieve, edit or discard eligible drafts and invoke post |
| physicalInventories | VI Phys. Inventory Header | Start, resume, calculate baseline, review and post |
| physicalInventoryLines | VI Phys. Inventory Line | Read expected stock and record actual counts or unexpected known items |

Use SystemId as the external resource key where appropriate. Carry location identity with each bin code. Ensure read projections preserve unsupported stock information without misrepresenting variants or units. A lack of content rows does not remove a bin. Use explicit field selection and follow all pages within the configured origin and API path.

## 6.5 Persistent resources and bound actions

Provide CRUD operations on custom API pages and expose explicit bound actions through AL service-enabled methods. Place business orchestration in codeunits. Verify action names and HTTP results against metadata. The proposed relative routes below assume a company-scoped custom API root.

| Operation | Proposed request |
| --- | --- |
| Create a draft | POST inventoryMovements |
| Edit a draft | PATCH inventoryMovements({id}) with the current ETag |
| Discard an unposted draft | DELETE inventoryMovements({id}) with the current ETag |
| Confirm one movement | POST inventoryMovements({id})/Microsoft.NAV.post |
| Create a count with selected scope | POST physicalInventories |
| Establish the baseline | POST physicalInventories({id})/Microsoft.NAV.calculateInventory |
| Retrieve count lines | GET physicalInventories({id})/physicalInventoryLines |
| Add a known item found in the bin | POST physicalInventories({id})/physicalInventoryLines |
| Enter an actual quantity | PATCH physicalInventoryLines({id}) with the current ETag |
| Confirm reviewed inventory | POST physicalInventories({id})/Microsoft.NAV.post |

### Movements

Both modes create a persisted movement request with a client-generated request ID. Immediate mode invokes post after user confirmation. Basket mode keeps unposted requests in BC under the current company and user. Reload them after a browser restart. Drafts do not reserve inventory. Show a movement summary before posting.

Store item, base unit, quantity, source and destination location/bin, posting date, status, owner, request ID, result reference and timestamps. Let BC derive identity and controlled fields. Reject direct edits to ownership, posting state and results. Persist posted records for reconciliation. Define retention before any cleanup.

### Physical inventory

Persist selected bins including empty ones, the baseline and its capture time, count lines and explicit empty-bin checks. Keep a separate counted flag so blank and zero are distinguishable. Capture exceptions against the count and bin even when the item is unknown. A known unexpected item starts at expected quantity zero after checking the original scope. Prevent duplicate lines. Block submission for unknown items, incomplete counts or unresolved changes. Never infer a transfer from offsetting differences.

Polling must preserve entered quantities and original expectations. Flag affected bins for review, including newly appearing or disappearing items. Recheck the selected scope on the server at posting time. Re-establish the affected baseline only through an explicit review/recount step. Saving actuals never posts adjustments. Verify that the chosen standard count routine handles the selected scope correctly before enabling live posting.

## 6.6 Authentication, launch and authorization

- Support launch from BC with a validated company and connection context, standalone launch with connection and company selection, and an explicit demo entry point. Resolve connection identifiers against trusted deployment configuration. Reject arbitrary API hosts and never accept credentials in URLs.
- In production, host Angular and the API routes under one HTTPS origin. Proposed mappings are /bc/companies for discovery and /bc/inventory/ for the custom API. Route API requests before the SPA fallback. Restrict upstream destinations and paths, preserve API errors and concurrency headers, and verify authentication, identity forwarding and request timeouts through IIS URL Rewrite and ARR.
- Use browser-managed Windows authentication with credentials enabled where needed. For NavUserPassword, verify Basic authentication against the chosen instance over TLS. Keep credentials out of configuration committed to Git, logs, URLs and persistent browser storage. Verify CSRF protections for credentialed writes, including origin validation at the trusted boundary. Same-origin routing alone does not establish authorization.
- For future SaaS support, isolate the MSAL Browser authorization-code flow with PKCE and delegated access. The MVP does not require a live SaaS tenant.
- Use separate AL permissions for viewing, moving, entering counts, posting counts and administration. Proposed names are VI VIEW, VI MOVE, VI COUNT, VI POST COUNT and VI ADMIN. Enforce permissions and company/user isolation in BC for reads, edits and bound actions. Validate access by object ID as well as by list filter. Verify that BC receives the expected individual identity through the proxy.
- Stop polling on session change, discard stale responses and isolate each company's persisted drafts. Warn before losing unsaved input.

## 6.7 Near-live refresh

Use Warehouse Entry as the movement change source without a new change-log table. Bin Content quantities are calculated, so a change to the stock can occur without a matching update to its parent row.

1. Maintain a cursor per environment, company and monitored location. Include both locations in the movement view. Treat row versions as lossless decimal strings on the wire. Avoid JS Number conversion.
2. Before loading an initial snapshot, capture a safe boundary from BC. Load all relevant bins and contents, then catch up from that boundary. Repeat the bootstrap when the monitored scope changes or a cursor is invalid.
3. On each poll obtain an upper boundary U from Database.MinimumActiveRowVersion() in AL. For the saved cursor L, read all relevant entries with SystemRowVersion >= L and SystemRowVersion < U. Keep U fixed through pagination. Return the new boundary even for an empty result. The contract needs a way to return this boundary, such as a separate read-only sync-state resource. Verify the AL exposure during the integration spike.
4. Deduplicate location/bin pairs and reload each affected bin's complete contents, preferably in batches. Replace old contents even when the new result is empty. Preserve drafts, counts, filters and active selection. Mark impacted count sessions for review.
5. Advance L to U only after every page and every affected reload succeeds for the same scope. Retain the old cursor if the update fails, is skipped or cannot be applied during a drag or write. Repeating the interval must be safe. Ignore stale responses after a company or context switch.
6. Refresh affected bins immediately after a confirmed write. A targeted refresh cannot advance an unrelated polling cursor. Reconcile all bins on recovery or suspected data loss. Periodically perform a full comparison to catch deletions or compression that leave no surviving change row. Refresh master data separately.

Default interval is 10 seconds, configurable. Skip overlapping cycles, pause while hidden and refresh on return. Offer manual refresh, show the last successful refresh time and mark stale data on failure. Retry reads with backoff. Measure query cost and latency on representative data. A long-running transaction can delay the safe boundary. Polling is an aid to visibility and never replaces posting-time validation.

## 6.8 Posting consistency and failure handling

Use synchronous bound actions in the MVP. Job queue processing is a possible future extension. Process confirmed basket entries individually in deterministic order. Successful requests leave the active basket. Failed drafts remain editable with a diagnostic. Report posted, rejected and unresolved counts. Continue independent requests when safe.

- Enforce unique request identity in BC, scoped to company and owner. Repeated creation with the same identity and payload resolves to the same resource. Reject conflicting reuse. Serialize competing post attempts against the same persisted record and return a confirmed result for a previously completed operation.
- Recheck ownership, permissions, draft version, quantities, units, bin restrictions, supported setup and current stock inside the server operation. Prevent posting an intervening edit that the user never confirmed. Include a concurrency test for simultaneous attempts. Use dedicated journal batches or otherwise isolate unrelated lines.
- Aim for one transaction covering standard posting and the durable success marker. Inspect the actual target codeunits for internal commits, available commit suppression and error propagation. Prove behavior with failure injection. If atomicity cannot be guaranteed, design durable reconciliation against posted evidence before allowing a retry. A request ID alone is insufficient.
- Proposed persisted states are Draft, Processing, Posted and Failed. A timeout produces an unresolved client outcome. Query BC by request ID before allowing further action. Never blindly repeat a write or treat an uncertain outcome as a definite failure. Ensure failures rolled back by BC are still reported correctly. Apply equivalent duplicate protection to inventory posting.
- Test count conflicts with external activity after baseline capture, including changes between final review and posting. If an inventory posting spans multiple transactions, report the confirmed scope and block unsafe resubmission. Use actionable localized messages and sanitized diagnostic references.

## 6.9 Demo backend

Implement MockInventoryApi against the same InventoryApi interface. Use synthetic in-memory data and a reset action. Reloading or resetting the demo restores deterministic fixtures. Simulate persisted drafts within a demo session. Browser-restart persistence is tested in live mode.

An optional demo-only panel triggers an external movement, a validation failure and an interrupted response after simulated posting. Use it to demonstrate refresh, count conflicts, partial basket success and recovery. The public build must remain mock-only regardless of launch parameters. Exclude real endpoints, credentials, tenant details and company data.

## 6.10 Tests and deployment

Use test-first development for domain rules, stores and API behavior. Iterate on UI components and protect agreed interactions with automated tests. Trace tests to FS-00 through FS-09 and AC-01 through AC-08.

| Layer | Tests and execution |
| --- | --- |
| Vitest and Angular TestBed | Unit, component, store and API contract tests, including empty bins, zero counts, stale data and pagination failures |
| Playwright browser tests | Mock workflows across desktop and tablet layouts, drag/drop, touch alternative, basket, count exceptions, reset and recovery |
| AL test extension | Standard posting, rollback, access control, baseline conflicts, duplicate submissions and user isolation |
| Playwright API and live browser tests | Local container, dedicated test company, real API metadata, authorization, proxy and posted stock verification |

### Monorepo and delivery

    .github/workflows/
    .github/instructions/
    .github/copilot-instructions.md
    frontend/
    bc-extension/
    bc-test-extension/
    e2e/
    docs/design/
    deployment/
    README.md
    LICENSE

License choice remains open. Keep live deployment settings outside version control.

| Target | Delivery decision |
| --- | --- |
| Development | Angular development server with mock data or same-origin proxy to the BC container. Verify Windows authentication through the development proxy. Use local IIS if needed. Keep normal browser security enabled. |
| Pull requests | GitHub Actions installs locked dependencies, runs ESLint and Prettier checks, frontend tests, production demo build and Playwright mock E2E tests. No deployment or live BC credentials. |
| Main branch | Repeat checks on the merged revision. Deploy the tested, mock-only static build to GitHub Pages after success. Configure the repository base path and test page reloads, routing and assets. Give Pages deployment permissions only to the deploy job. |
| On-premises | Build the live SPA and provision IIS/ARR locally. Compile and install the AL extensions locally, then run AL and real container integration tests against isolated test data. |

The Pages job publishes only frontend artifacts. A green frontend workflow does not establish BC compatibility. Document the locally verified BC version, auth modes and live results separately. Automating the BC environment in CI is deferred.

## Implementation checkpoints

Before enabling live writes, demonstrate an authenticated read and a controlled posting through the actual proxy, a safe replay after a lost response and a successful stock refresh after a concurrent BC change. Verify the row-version interval with an open transaction, an empty interval and multiple pages. Check supported inventory scope, standard posting transaction boundaries and permission separation against installed symbols. Record unresolved issues instead of simulating a successful integration.

## Technical references

- [Microsoft Learn — Table system fields](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-table-system-fields)
- [Microsoft Learn — MinimumActiveRowVersion](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/methods-auto/database/database-minimumactiverowversion-method)
- [Microsoft Learn — ServiceEnabled](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/attributes/devenv-serviceenabled-attribute)
- [GitHub Docs — Custom workflows for Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
