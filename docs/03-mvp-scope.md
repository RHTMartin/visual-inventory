# Visual Inventory — MVP Scope

**Version:** 1.0  
**Phase:** 3 — MVP Scope  
**Date:** 2026-12-30  
**Related documents:** `01-problem-statement.md`, `02-product-vision.md`, `02a-market-research.md`

## 1. MVP objective

Deliver a demonstrable browser-based visual alternative to selected Business Central inventory workflows. An employee should be able to open a warehouse location, inspect its bins and inventory, perform a bin-to-bin or location-to-location movement, and carry out a simple physical inventory count. Confirmed operations use Business Central's authoritative validation and posting logic in live mode.

The MVP is intentionally focused on a small, reliable end-to-end implementation rather than the feature breadth of a commercial warehouse management application.

## 2. Scope decisions

| Topic | Decision |
| --- | --- |
| Target organizations | Medium-sized companies with multiple warehouse locations |
| Warehouse configuration | Basic warehouse management with locations and bins; no directed put-away and pick |
| Devices | Desktop and tablet browsers; mouse and touch interaction |
| Integration | Live connection to Business Central plus an independently demonstrable mock mode |
| Movement execution | Both immediate posting after explicit confirmation and a visual movement basket for preparing and submitting multiple operations |
| Visualization | Automatically generated 2D shelf/bin representation from existing BC warehouse data; no required manual layout configuration |
| Spatial configuration | No warehouse layout designer in the MVP |
| Product identity | Original visual design, not a reproduction of existing commercial interfaces |

## 3. Must-have functionality

| ID | Feature | Scope |
| --- | --- | --- |
| MVP-01 | Connect to Business Central | Select or configure the BC environment/company and retrieve relevant warehouse data. Live operations are executed through BC, subject to authorization and supported configuration. |
| MVP-02 | Warehouse location selection | Access multiple supported BC locations and display their bins. |
| MVP-03 | Visual shelf/bin view | Render an automatically generated graphical overview of warehouse bins, including empty bins. The view is a logical representation, not a guaranteed physical or scale-accurate layout. |
| MVP-04 | Current inventory | Show the items and quantities stored in the visible bins, with relevant item information and units of measure. Refresh from the authoritative data source after confirmed operations. |
| MVP-05 | Search | Find items and bins and identify their storage locations visually. |
| MVP-06 | Move stock within a location | Select an item and source bin, choose a destination bin, and confirm a whole or partial quantity. Prioritize direct manipulation such as drag-and-drop, with a usable touch alternative where needed. |
| MVP-07 | Move stock across locations | Select source and destination locations and bins and submit a supported stock movement to BC. Multi-stage transfer shipment, in-transit and receipt workflows are not committed for the MVP. |
| MVP-08 | Immediate movement posting | Allow a prepared movement to be submitted immediately after the user explicitly confirms it. Display the actual result and update the inventory view accordingly. |
| MVP-09 | Visual movement basket | Allow multiple unposted movement requests to be collected, reviewed, edited or removed. Submit them to BC only when explicitly confirmed. Report the result of each operation; the detailed atomicity and retry strategy will be specified later. |
| MVP-10 | Simple physical inventory | Support counting items by location/bin, recording actual quantities, explicitly distinguishing counted zero from not counted, and reviewing differences before submission through supported BC workflows. |
| MVP-11 | Mock/demo mode | Provide synthetic, non-proprietary sample data and working demonstration flows without a BC instance. Clearly distinguish mock and live modes and prevent mock actions from being treated as real BC transactions. |

## 4. Optional capabilities and backlog

### Should have, if the core MVP is complete

- Visual positive and negative inventory adjustments as a dedicated workflow, separate from physical inventory counting.

### Could have, subject to time and complexity

- Inventory movement history.
- Basic support for lot or serial number tracking.
- Barcode-assisted input.

These items are not necessary for MVP acceptance. An unsupported stock configuration, such as an item requiring tracking that the MVP does not support, must not be silently processed through an unsafe shortcut.

### Explicitly outside the committed MVP

- Warehouse layout designer and manual spatial mapping.
- Scale-accurate floor plans and 3D warehouse visualization.
- Directed put-away and pick and other advanced warehouse configurations.
- Operative receipt, shipment, picking and put-away workflows.
- Full multi-stage transfer-order processing, including in-transit warehouse handling.
- Native smartphone apps and offline posting/synchronization.
- Full management of locations without bins; this can be evaluated separately.

These exclusions limit the first implementation, not the long-term product vision.

## 5. Movement execution principles

### Immediate mode

A user selects the item, source, destination and quantity, reviews the details, and explicitly confirms the operation. In live mode, the application submits the operation directly to BC. Success is shown only when BC reports success; the displayed inventory reflects the authoritative result.

### Basket mode

The user may stage multiple movement requests. Draft requests are not posted transactions and must be visibly distinguished from confirmed stock. When the user confirms the basket, the application submits the requested operations for validation and execution. BC changes that occur before submission must be taken into account.

The basket must communicate completed, pending and failed operations accurately. The exact handling of shared quantities, concurrent changes, partial failures, retries and transaction boundaries is a functional/technical design decision, not an assumption that all basket lines are posted atomically.

## 6. MVP quality and demonstration criteria

The MVP can be considered demonstrable when:

- A visitor can launch a clearly identified mock mode and explore multiple locations and bins without a BC system.
- A live BC environment can supply current inventory data to the visual interface.
- A supported within-location and cross-location movement can be demonstrated end-to-end, including verified inventory changes after BC confirmation.
- Both immediate confirmation and submission of multiple prepared movements from the basket can be demonstrated.
- A simple physical count can be entered, reviewed and submitted through the supported BC flow.
- Invalid or unsupported operations produce understandable errors without being presented as successful postings.
- The UI is usable on desktop and a tablet-size viewport, including an alternative to mouse-only controls.
- Representative automated tests cover core movement and inventory behavior, including unsuccessful operations.
- The repository contains sufficient documentation and setup instructions for a reviewer to understand the MVP and run its demo mode.

## 7. Open details for subsequent phases

- Exact supported BC location settings, item setup and quantity/unit rules.
- Visual grouping and default ordering of warehouse bins without spatial metadata.
- User interactions for source and destination selection and basket review.
- Inventory count lifecycle, review and permission requirements.
- API contracts, BC standard processing selection, error handling, concurrency, idempotency and transaction semantics.
- Authentication, security boundaries, mock implementation and test strategy.

The functional and technical specifications will resolve these items before implementation of the corresponding features.
