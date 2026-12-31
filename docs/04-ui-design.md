# Visual Inventory — UI Design

**Version:** 1.0  
**Phase:** 4 — Visual Design  
**Date:** 2026-12-31  
**Design reference:** `Visual-Inventory-Prototype-v2.html`  
**Related documents:** `01-problem-statement.md`, `02-product-vision.md`, `03-mvp-scope.md`

## 1. Approved design direction

Visual Inventory is a task-oriented visual workspace for Business Central inventory operations. It uses a common graphical representation of warehouse locations and bins, adapting the available actions to the selected task. The interface should feel like an alternative BC user interface rather than a separate warehouse management system.

The prototype is an independently developed UI design reference, not production code. It uses fictional data and simulated interactions and has no BC connection. Its layout and interaction principles are the reference; the implementer may adapt technical details for accessibility, responsiveness and functional correctness.

## 2. Design principles

- **Functionality over visualization:** every visual element should support a warehouse-related decision or operation.
- **Visual first, not visual only:** retain a list view when it is more efficient for searching, comparison or handling many rows.
- **Logical versus spatial representation:** the MVP uses automatically generated logical bin groups. It must not imply that these are physical racks, dimensions or real-world positions unless the required layout data is available. The prototype illustrates grouping by bin-code prefix; the final default grouping and its fallback must be defined in the functional specification.
- **Accurate quantities:** display quantities and units per item, not meaningless totals across different items or units. Distinguish recorded stock, available stock and physical occupancy. Do not infer availability, capacity utilization or physical emptiness from an unrelated indicator.
- **Independent design:** use an original interface and visual identity derived from warehouse tasks, not competitor screenshots, assets, source code or proprietary layouts.
- **Business Central terminology:** use familiar BC terms in the user interface. User-facing text must be localizable; English is the language of source code and project documentation. Verify precise labels against the supported BC client version and language.
- **Authoritative state:** distinguish prepared operations, pending processing, confirmed BC transactions and failures. Never present unconfirmed quantities as posted inventory.

## 3. Application shell

A consistent application header identifies Visual Inventory and the current connection mode. The primary navigation exposes three task-oriented workspaces:

| German UI label | English concept | Purpose |
| --- | --- | --- |
| Lagerübersicht | Inventory overview | Explore bin contents, search and select items or bins |
| Umbuchung | Stock reclassification / movement | Prepare and post supported movements within or across locations |
| Inventur | Physical inventory | Count by bin, capture differences and track count progress |

Use a restrained, original visual style with a deep-green/teal accent, quiet neutral surfaces, readable typography, clear selection indicators and focused action areas, as illustrated in the prototype. Status color is supplemented with text or another non-color indicator. Avoid decorative metrics, unnecessary chrome and decorative 3D effects that do not support the task.

The layout supports desktop and tablet browser sizes. On narrow screens, panels stack and actions remain accessible. Drag-and-drop must have a functional click/touch alternative.

## 4. Inventory overview

- A location selector establishes context. Search supports item number, item description and bin code.
- The user can switch between graphical and list representations of the same bins.
- Logical bin cards display a bin code and a meaningful summary, for example the number of item entries or recorded absence of stock. Do not display a sum of unrelated quantities. Any empty indication refers to recorded stock, not an independently verified real-world condition.
- Selecting a bin opens its item contents in a detail panel. Show item number, description, stock quantity and unit of measure per item.
- Provide contextual entry points for movement and physical inventory.
- Search and selection should remain usable with larger numbers of bins; exact sorting, paging and filtering behavior will be defined later.

## 5. Movement workspace

- Display source and destination bin selectors side by side where space permits, including independent location selectors. Stack them appropriately on smaller screens.
- Use familiar source and destination labels (e.g. Von Lagerort/Lagerplatz, Nach Lagerort/Lagerplatz).
- A movement requires an item, quantity, unit, source and destination. The source selection presents its relevant contents.
- Drag-and-drop is a primary interaction goal for the final MVP. Selection by click or touch must be equally functional. The current prototype illustrates click-based source/destination selection rather than implementing drag-and-drop.
- The confirmation area summarizes both locations and bins, item and quantity. Offer immediate posting and adding to the movement basket.
- The movement basket lists unposted requests and supports reviewing and removing them. The final implementation should also permit editing a draft request as defined in the MVP scope.
- Show a clear outcome for each submitted movement. A submitted basket is not necessarily atomic; transaction and error semantics are defined in the subsequent functional and technical specifications.
- Reflect actual inventory changes only on confirmation from the authoritative data source. Use separate pending/draft indicators if showing prospective changes.

## 6. Physical inventory workspace

- Select a supported location and bin. Display open, counted and difference states with explicit text and visual indicators.
- Show progress by bins counted, not by an artificial stock-volume or capacity metric.
- Display item number, description, expected quantity and unit alongside the input for the physically counted quantity. The exact support for blind counting is a later decision.
- A blank actual quantity means not counted. A confirmed zero quantity is a valid explicit count. A bin recorded as empty can be confirmed as physically empty only after the user checks it.
- **Unexpected items:** users can add an item that exists in Business Central master data but has no recorded quantity in the selected bin. Its expected quantity is zero; enter the actual counted quantity and show the difference. Prevent duplicate item entries. If a found item has no BC item master record, identify it as an unresolved exception; do not create an item or post a fictitious item automatically. Do not infer an automatic movement from another bin solely from a count difference.
- Counted and difference states describe count preparation/review, not necessarily a posted BC inventory adjustment. Final review, confirmation, posting and error states will be specified later.

The second prototype version illustrates adding a known item found at a bin with zero expected quantity. Inventory posting itself is not simulated in this prototype; the count is only saved. The functional specification will define the supported count lifecycle and actual BC processing.

## 7. Terminology baseline

| English concept | German UI terminology |
| --- | --- |
| Location / Location Code | Lagerort / Lagerortcode |
| Bin / Bin Code | Lagerplatz / Lagerplatzcode |
| Bin Content | Lagerplatzinhalt |
| Item / Item No. | Artikel / Artikelnr. |
| Unit of Measure | Mengeneinheit |
| Inventory / Stock | Lagerbestand / Bestand |
| Reclassification | Umbuchung |
| Physical Inventory | Inventur |
| Post | Buchen |
| Expected / Counted Quantity | Soll-Menge / Ist-Menge |

The labels are working terminology for the design and should be aligned with actual BC captions and meaningful differences between inventory, availability and warehouse processes. A product-specific action such as Buchungskorb is intentionally distinct from the underlying BC journal mechanism.

## 8. Deferred design work

A warehouse layout editor, spatial mapping, 3D visualization, advanced warehouse processes, native mobile applications and offline operations are outside the committed MVP. The UI structure should allow additional views and workflows without forcing premature implementation of them.

The next phase defines detailed functional behavior and acceptance criteria, including supported BC setups, inputs, validation, count differences and posting states.
