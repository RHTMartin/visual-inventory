# Visual Inventory — Functional Specification

**Version:** 1.0  
**Phase:** 5 — Functional Specification  
**Date:** 2026-12-31  
**Design reference:** `Visual-Inventory-Prototype-v2.html`  
**Related documents:** `01-problem-statement.md`, `02-product-vision.md`, `03-mvp-scope.md`, `04-ui-design.md`

## 1. Purpose and scope

This specification defines the observable behavior of the Visual Inventory MVP. It is the basis for implementation, API design, acceptance tests and review. It does not prescribe AL codeunits, REST endpoints, authentication mechanisms, polling architecture or specific libraries; these are technical design decisions.

Visual Inventory is an alternative visual user interface for Business Central inventory operations. Business Central (BC) is the authoritative source of posted stock and the executor of the business rules and posting logic. Live mode requires an online connection to BC. Mock mode is an independent simulation using synthetic data.

## 2. Supported environment and business scope

### FS-00 — Eligibility

- Support one selected BC environment and company at a time, with multiple warehouse locations and bins within that company.
- The MVP targets basic warehouse configurations with bins, without directed put-away and pick. The exact combination of supported location setup flags must be verified against BC during technical design; reject configurations outside that explicitly supported set before posting.
- Support inventory-type items and positive movement quantities in their respective base units of measure. Display the corresponding base unit for each item. BC remains responsible for validating units, rounding and item-specific restrictions.
- Items requiring lot, serial or package tracking and items with variants are outside the initial posting scope. Do not silently drop tracking or variant information to process a transaction.
- Viewing an unsupported item or location should be possible if data is available, but unsupported posting actions must be disabled or rejected with an understandable reason.
- Full locations without bins, advanced warehouse processes, multi-stage transfer shipments and receipts, native apps, and an editable spatial layout are outside this MVP.

## 3. Functional requirements

### FS-01 — Connection and company selection

| ID | Requirement |
| --- | --- |
| FS-01.1 | In live mode, establish a connection to a configured BC environment and select an authorized company. |
| FS-01.2 | Display the current company, connection mode and connectivity status. |
| FS-01.3 | Only expose and execute operations authorized for the current user or configured execution identity as defined by the security design. BC permissions and business validations cannot be bypassed. |
| FS-01.4 | Prevent a change of environment or company from carrying drafts into a different data scope. Require explicit review/discard or keep drafts isolated by scope. |
| FS-01.5 | On failed authentication, loss of connectivity or API errors, provide meaningful feedback and prevent new live posting when the service cannot be reached. Do not present cached data as live. |

### FS-02 — Inventory overview and bin contents

| ID | Requirement |
| --- | --- |
| FS-02.1 | Allow the user to select a supported warehouse location and display its bins, including bins with no recorded stock. |
| FS-02.2 | Present a graphical and a list representation of the same inventory scope. |
| FS-02.3 | Use an automatically generated logical arrangement of bins. Sort deterministically; grouping by a meaningful code pattern may be used, with a flat fallback. Do not claim physical shelf positions or distances without layout data. |
| FS-02.4 | Selecting a bin displays its item contents: item number, description, recorded stock quantity and base unit of measure. |
| FS-02.5 | Identify a bin as having recorded stock or no recorded stock. Do not infer physical emptiness, free capacity or available-to-move quantity from recorded quantity alone. |
| FS-02.6 | Provide contextual actions to start a movement or inventory count from a selected bin. |
| FS-02.7 | Preserve selection and active view during data refresh when the selected object still exists; if it no longer exists, inform the user and require a new selection. |

### FS-03 — Search

| ID | Requirement |
| --- | --- |
| FS-03.1 | Search by item number, item description or bin code in the active location. |
| FS-03.2 | Show matching bins and allow their contents to be inspected directly. |
| FS-03.3 | Provide a clear empty-results state. Changing or clearing search restores the appropriate view without modifying inventory. |

### FS-04 — Movement within a location

| ID | Requirement |
| --- | --- |
| FS-04.1 | Start a movement by selecting an item from a source location/bin and selecting a different destination bin in the same location. |
| FS-04.2 | Support visual drag-and-drop as well as an accessible click/touch-based source and destination selection flow. |
| FS-04.3 | Capture a positive quantity in the item's base unit of measure, supporting whole and partial quantities subject to BC validation. |
| FS-04.4 | Before confirmation, show item number/description, source location/bin, destination location/bin, quantity and unit. |
| FS-04.5 | Offer two execution choices: post immediately after explicit confirmation, or add an unposted request to the movement basket. |
| FS-04.6 | When posting immediately, submit the request to BC in live mode and report the confirmed result. Refresh relevant inventory after success. No stock shown as posted may change merely by dragging or staging an item. |
| FS-04.7 | Reject invalid or unsupported source/destination combinations, quantities, tracking, variants, item settings, insufficient movable quantities or violating BC rules. Final validation must occur in BC during execution, not solely in the browser. |

### FS-05 — Movement across locations

| ID | Requirement |
| --- | --- |
| FS-05.1 | Allow source and destination locations and bins to be selected independently. |
| FS-05.2 | Apply the same quantity, confirmation, validation and result rules as FS-04. |
| FS-05.3 | Support immediate/direct stock relocation only where the BC configuration permits the selected operation. Multi-stage shipment/in-transit/receipt processing is outside the MVP. |
| FS-05.4 | If the requested movement cannot be executed through a supported BC process, reject it with a clear reason rather than substituting an unsupported posting path. |

### FS-06 — Movement basket

| ID | Requirement |
| --- | --- |
| FS-06.1 | Store multiple unposted movement requests in the active company scope. Each draft shows its item, source, destination, quantity and unit. |
| FS-06.2 | Allow the user to edit or remove a draft before submitting it and review the complete basket before explicit confirmation. |
| FS-06.3 | Draft requests do not reserve or modify authoritative BC stock merely by being added to the basket. If the UI shows prospective quantities, label them as projected. |
| FS-06.4 | On confirmation, process requests individually in a deterministic order, using current BC data and validating each request at execution time. Later requests may encounter changes made by earlier requests. |
| FS-06.5 | Successfully completed requests are marked as posted and removed from the unposted basket. Failed requests remain available for correction, with an understandable error. Continue processing remaining independent requests when safe to do so. |
| FS-06.6 | Do not assume basket-wide atomicity. A failed movement must not cause another successfully posted movement to be presented as unposted or automatically reversed. |
| FS-06.7 | Prevent unintended duplicate posting from repeated clicks, retry or an ambiguous network response. A request with an unknown outcome is not automatically retried; reconcile its status with BC before offering a safe retry. |
| FS-06.8 | Refresh affected inventory scopes after confirmed postings and display a submission summary containing posted, failed and unresolved requests. |

### FS-07 — Physical inventory

| ID | Requirement |
| --- | --- |
| FS-07.1 | Start an inventory count by selecting a location and the bins to count. Retrieve and retain an expected stock baseline for the selected scope, including a reference to when the baseline was established. |
| FS-07.2 | Present the expected item numbers, descriptions, quantities and base units for each bin. Record actual quantities explicitly; blank means not counted, zero is a valid counted quantity. |
| FS-07.3 | Display bin-level count progress and statuses such as Open, Counted, Difference and Recount Required. Do not equate any of these preparation states with a successful BC posting. |
| FS-07.4 | For a bin without recorded stock, require explicit confirmation that the bin was checked. The user must also be able to add found items rather than having to confirm it empty. |
| FS-07.5 | Allow the user to add a catalog item that exists in BC but is not expected in the selected bin. Its expected quantity is zero. Prevent duplicate item entries; reject unsupported tracking/variant configurations for posting. |
| FS-07.6 | For an item found physically but not identifiable in BC master data, allow the user to indicate an unresolved exception. Do not create a new item, assign a fictitious item number or automatically post an adjustment. Resolve the exception before posting the affected count scope. |
| FS-07.7 | Calculate and display differences per item and bin: counted quantity minus expected quantity. A difference alone must not trigger an assumed movement from another bin. |
| FS-07.8 | Allow review and correction of entered actual quantities before confirmation. Require all count lines and selected bins in the submitted scope to be explicitly completed, with no unresolved exceptions. |
| FS-07.9 | Store the count baseline and entered actual quantities separately from the live overview. A periodic refresh must not overwrite them. If a relevant recorded stock change is detected after the baseline, mark the affected count scope as requiring review/recount rather than silently recalculating it. |
| FS-07.10 | Before final submission, revalidate the baseline and count scope against current BC stock. If a relevant intervening change is detected, prevent an unsafe adjustment and require the affected scope to be recalculated and counted/reviewed again. The backend must enforce this protection during execution; a client-side refresh alone is insufficient. |
| FS-07.11 | After explicit final confirmation, submit the supported inventory operation to BC through its standard validation and posting process. Saving a count or entering quantities does not itself post adjustments. |
| FS-07.12 | Display actual confirmed posting results. If a submission fails or its outcome is uncertain, preserve the count information for review and prevent an unsafe duplicate posting. Refresh confirmed stock from the authoritative data source. |

The detailed BC count document/journal lifecycle, persistence of count sessions, supported adjustment rules and posting transaction boundaries must be resolved during technical design. The MVP does not assume that one API call or journal posting is necessarily atomic across every selected bin.

### FS-08 — Near-live inventory refresh and validation

| ID | Requirement |
| --- | --- |
| FS-08.1 | In live mode, periodically poll Business Central for relevant stock changes in the active warehouse view(s), including both source and destination when working across locations. |
| FS-08.2 | Allow a manual refresh and show the time of the last successful stock refresh. The UI offers near-live visibility, not a guarantee of zero-latency or continuously consistent stock. |
| FS-08.3 | The refresh interval must be configurable. The default interval, change detection mechanism, refresh scope, scheduling, throttling and error backoff are technical design decisions. |
| FS-08.4 | Update displayed authoritative stock and bin-content indicators when a successful refresh detects changes. Do not reset the current navigation, search or selected context unnecessarily. |
| FS-08.5 | Do not overwrite draft movement quantities, basket contents, actual count values or count baselines during polling. Clearly signal relevant changes that may affect prepared operations. |
| FS-08.6 | If a refresh fails, retain usable last-known data where appropriate but mark it as stale or disconnected; never update the last-successful-refresh indicator on failure. Show recovery when a subsequent refresh succeeds. |
| FS-08.7 | Revalidate every operation at posting time in BC. Polling, cached data and a client-side validation are not guarantees that a requested quantity remains movable or that an expected stock baseline is still valid. |
| FS-08.8 | Display validation and posting errors in terms meaningful to the warehouse user. Retain the original diagnostic information in an appropriate technical context without exposing secrets. |

### FS-09 — Mock/demo mode

| ID | Requirement |
| --- | --- |
| FS-09.1 | Provide a standalone demo that needs no BC credentials or installation and uses fictional warehouse locations, bins and items. |
| FS-09.2 | Clearly identify mock mode in the UI and distinguish simulated results from confirmed live BC transactions. |
| FS-09.3 | Demonstrate inventory overview, search, within-location and cross-location movement, immediate processing, basket processing, and physical inventory including unexpected items. |
| FS-09.4 | Simulate representative success and error cases, and provide sufficient deterministic test data to verify the core workflows. A demo must not send mutations to any real BC environment. |

## 4. Representative acceptance criteria (Gherkin)

These scenarios are a starting test contract. Additional boundary, integration and BC-specific cases are expected during technical design and implementation.

### AC-01 — Scope and data loading (FS-01, FS-02)

```gherkin
Scenario: Open a warehouse location
  Given the user has connected to an authorized company in live mode
  And the selected location contains bins with and without recorded stock
  When the user opens the location
  Then both stocked and empty-recorded-stock bins are shown
  And selecting a bin shows its items and quantities in their base units
  And the graphical and list views represent the same inventory scope

Scenario: Unsupported warehouse configuration
  Given a selected location is outside the supported MVP warehouse configuration
  When the user attempts to initiate a posting operation
  Then the application explains that the configuration is not supported
  And no stock movement or adjustment is posted
```

### AC-02 — Search (FS-03)

```gherkin
Scenario: Locate an item
  Given an item is recorded in two bins at the active location
  When the user searches for its item number
  Then both matching bins can be identified and selected
  And no unrelated inventory data is changed
```

### AC-03 — Immediate movement (FS-04)

```gherkin
Scenario: Move a partial quantity within a location
  Given bin A-01 has 120 units of item 1000
  And bin A-02 has 10 units of item 1000
  And the requested movement is permitted by Business Central
  When the user prepares a movement of 20 units from A-01 to A-02
  And the user explicitly confirms immediate posting
  And Business Central reports success
  Then refreshed stock is 100 units in A-01 and 30 units in A-02
  And the movement is presented as successfully posted

Scenario: Invalid movement is not posted
  Given a requested movement exceeds the quantity that BC permits to be moved
  When the user confirms the movement
  Then the operation fails with a meaningful error
  And no success is reported for that operation

Scenario: Unsupported tracked item or variant
  Given the item requires tracking or a variant outside the MVP scope
  When the user attempts to post a movement
  Then the operation is prevented or rejected with an explanation
  And tracking or variant information is not silently discarded
```

### AC-04 — Cross-location movement (FS-05)

```gherkin
Scenario: Move an item between locations
  Given two supported locations MAIN and OUT contain the selected source and destination bins
  And their BC configuration permits direct relocation
  When the user confirms a transfer of 10 units from MAIN to OUT
  And BC reports success
  Then the source bin stock decreases by 10 units
  And the destination bin stock increases by 10 units
  And the operation remains within the selected BC company
```

### AC-05 — Basket processing (FS-06)

```gherkin
Scenario: Staging does not change posted stock
  Given an item has 100 units of recorded stock
  When the user adds a request for 25 units to the movement basket
  Then the basket shows the unposted request
  And the recorded stock remains 100 units

Scenario: A basket contains one failed movement
  Given five independent requests have been prepared and confirmed
  And four requests are accepted by BC while the other is rejected
  When the individual processing completes
  Then the four confirmed requests are reported as posted
  And the failed request remains in the basket with its error
  And the failed request is not presented as posted
  And the four posted requests are not automatically reversed

Scenario: Ambiguous response after submission
  Given a request was sent to BC and no definitive result reached the application
  When the user reviews the movement
  Then its status is unresolved rather than failed or posted
  And the system does not automatically resubmit it until its outcome is reconciled
```

### AC-06 — Physical inventory (FS-07)

```gherkin
Scenario: Count existing inventory
  Given a bin has 120 expected units of item 1000
  When the user records a physical count of 118 units
  Then the difference is shown as minus 2
  And the authoritative stock remains unchanged until posting is confirmed

Scenario: Counted zero is different from not counted
  Given two expected item lines in an open count
  When one actual quantity is entered as 0 and the other is left blank
  Then the first item is considered counted
  And the second item remains not counted
  And the incomplete selected scope cannot be posted

Scenario: Find an additional known item
  Given item 1004 exists in Business Central but is not expected in the selected bin
  When the user adds item 1004 and enters 5 counted units
  Then a count line with expected quantity 0 and counted quantity 5 is shown
  And its difference is plus 5
  And adding the same item again does not create a duplicate

Scenario: Find an item absent from master data
  Given a physical item cannot be identified in BC master data
  When the user records it as an unresolved exception
  Then no item or stock adjustment is created automatically
  And the affected count scope must be resolved before posting

Scenario: Stock changes after the count baseline
  Given the expected quantity for a count line was 120
  And the user has started a count using that baseline
  When a relevant external BC stock change is detected
  Then the baseline and entered count values are preserved for review
  And the affected scope is marked as requiring review or recount
  And an unsafe posting based on the old baseline is prevented

Scenario: Final count posting
  Given every line in the selected count scope is explicitly counted
  And the scope has no unresolved exceptions or invalidated baseline
  When the user reviews the differences and confirms posting
  And Business Central confirms the successful posting
  Then the result is reported as posted
  And current stock is refreshed from Business Central
```

### AC-07 — Near-live refresh (FS-08)

```gherkin
Scenario: A different user changes stock in BC
  Given the active view last displayed 120 units at a bin
  When another BC user posts a valid change to 110 units
  And a subsequent periodic refresh succeeds
  Then the active view shows 110 units
  And updates its last-successful-refresh time

Scenario: Polling does not overwrite work in progress
  Given a user has entered a draft movement or physical count
  When an inventory refresh detects a relevant stock change
  Then the current recorded stock is updated where applicable
  And the user's draft values and count baseline are retained
  And the relevant change is indicated before the user posts

Scenario: Refresh fails
  Given the application last refreshed stock successfully
  When subsequent polling fails because BC is unreachable
  Then the displayed stock is clearly marked as stale or disconnected
  And the last-successful-refresh timestamp is not advanced
  And no live posting is falsely reported as successful
```

### AC-08 — Demo separation (FS-09)

```gherkin
Scenario: Run the application without a BC instance
  Given the user starts explicitly in mock mode
  When the user explores stock and confirms a simulated movement
  Then the demo stock reflects the simulated result
  And the application visibly indicates that the operation was simulated
  And no live BC mutation is issued
```

## 5. Traceability to MVP scope

| MVP feature | Functional area |
| --- | --- |
| MVP-01 — BC connection | FS-01 |
| MVP-02 to MVP-04 — Locations, visualization, stock | FS-02, FS-08 |
| MVP-05 — Search | FS-03 |
| MVP-06 to MVP-08 — Movements and immediate posting | FS-04, FS-05, FS-08 |
| MVP-09 — Basket | FS-06, FS-08 |
| MVP-10 — Physical inventory | FS-07, FS-08 |
| MVP-11 — Demo mode | FS-09 |

## 6. Open technical design decisions

- Verify supported BC version, warehouse location flags, item types, units and exclusions in the test environment.
- Define the BC API contract, data access, standard posting integration, permission and authentication model.
- Define near-live polling interval and efficient change detection, data caching, stale-state rules and recovery; verify any BC API limitations.
- Determine how to enforce stock baseline checks and validation at the posting boundary despite concurrent BC activity.
- Define draft and count-session persistence, individual request identity, idempotency, ambiguous outcome reconciliation and auditability.
- Specify how the mock demonstrates the same domain contract without accessing BC.
- Define unit, integration, end-to-end and BC-side tests, including non-happy paths.

Do not treat these unresolved implementation details as permission to bypass the functional requirements. Record and review technical decisions before implementing the relevant features.
