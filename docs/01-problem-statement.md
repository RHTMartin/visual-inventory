# Visual Inventory — Problem Statement

**Version:** 1.0  
**Phase:** 1 — Problem Discovery  
**Status:** Agreed project baseline  
**Date:** 2026-12-30

## 1. Context and problem

Warehouse employees think in terms of physical items, locations, bins and inventory movements. In Microsoft Dynamics 365 Business Central (BC), journal-based inventory operations are primarily represented in a tabular, transaction-oriented interface. This creates a gap between physical warehouse activities and their digital representation.

For warehouse employees with limited or no BC experience, entering journal lines may feel more like an accounting task than an operational warehouse activity. Experienced BC users may also prefer a more visual way of working and benefit from a more direct interaction with their inventory.

The problem is not a lack of ERP functionality, but the usability of existing operational workflows. Visual Inventory aims to make these workflows more closely resemble real-world warehouse activities without replacing BC as the underlying ERP system.

## 2. Target users and organizations

### Users

- Warehouse employees with limited or no Business Central experience.
- Experienced Business Central users who prefer a visual, intuitive interface or want to perform recurring inventory operations more efficiently.

### Organizations

The long-term target audience is any organization using Business Central for warehouse operations. The initial version will focus on medium-sized companies managing inventory across multiple locations and bins. More complex warehouse structures and processes should be considered when designing the solution but need not be implemented in the first version.

## 3. User needs

Users should be able to:

- Understand where inventory is stored and which items are present at a given location or bin.
- Interact with inventory using visual representations of warehouse locations, shelves and bins.
- Record inventory movements within a location and across locations intuitively.
- Count inventory and record actual quantities without having to understand the underlying journal structures.
- Complete common operations with fewer manual inputs and avoid incorrect item, quantity or location assignments.

## 4. Initial solution hypothesis

A browser-based visual interface that more closely reflects physical warehouse operations may improve usability, speed and accuracy compared with journal-oriented workflows.

| Physical activity | Potential digital interaction |
| --- | --- |
| Locate an item | Search and highlight its storage location |
| Move an item to another bin or location | Select and visually move the item; confirm the quantity and destination |
| Count inventory | Select a bin and record counted quantities |
| Inspect warehouse contents | View stock by location, shelf and bin |

These are solution hypotheses for subsequent design and validation, not a detailed functional specification. BC remains the system of record for inventory and the authoritative executor of business validation and posting logic.

## 5. Scope and evolution

### Initial direction

- A browser-based application designed for desktop and tablet use.
- A graphical shelf/bin view as the initial visual representation.
- Support for the most important operational warehouse workflows; detailed MVP scope will be defined separately.
- Consider movements between bins, transfers across locations and physical inventory as initial candidate workflows.
- Aim for a useful initial visualization without requiring users to configure a complete spatial warehouse model first.

### Long-term direction

- Extend toward a visual interface for the entire operational warehouse management process, potentially including additional receipt, shipment, put-away and picking workflows.
- Support more complex warehouse configurations and individual, configurable spatial layouts.
- Explore a 3D warehouse view as a later extension.
- Consider smartphone applications and mobile scanning workflows after the initial browser-based version.

**Guiding principle:** Design for extensibility, implement for the MVP. The initial design should not unnecessarily restrict later extensions, nor should future ideas introduce avoidable MVP complexity.

## 6. Expected benefits and success criteria

The following benefits are hypotheses and have not yet been empirically validated:

| Success criterion | Suggested way to evaluate |
| --- | --- |
| Fewer interaction steps | Compare the number of user interactions needed to complete the same operation |
| Shorter execution time | Measure task completion time for comparable workflows |
| Fewer manual inputs | Count manually entered values and repeated data entry |
| Reduced error susceptibility | Compare incorrect or rejected operations and input corrections under comparable conditions |
| Reduced training effort | Observe how readily users with different levels of BC experience complete a task |
| Improved inventory visibility | Evaluate how quickly and accurately users can answer stock and storage-location questions |

The baseline for comparison is the corresponding standard Business Central workflow. Quantitative targets and a validation approach can be defined in later phases; no measured improvements are claimed at this stage.

## 7. Core design principle

> Users should interact with their inventory rather than with the underlying posting mechanisms.

The digital interaction should correspond as closely as practical to the user's physical warehouse activity, while preserving Business Central's business rules and transactional integrity.

## 8. Next steps

Product vision, the precise MVP scope, user journeys, UI design, architecture, API contracts and implementation planning will be specified separately. Technology and implementation decisions are deliberately outside the scope of Phase 1.
