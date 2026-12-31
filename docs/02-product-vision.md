# Visual Inventory — Product Vision

**Version:** 1.0  
**Phase:** 2 — Product Vision  
**Date:** 2026-12-30  
**Related document:** `01-problem-statement.md`

## 1. Vision statement

Bring a What You See Is What You Get experience to warehouse operations in Microsoft Dynamics 365 Business Central — from simple inventory structures to complex multi-location warehouses.

Visual Inventory is an alternative, visually oriented user interface for Business Central's inventory and operational warehouse management functionality. It enables users to interact directly with a visual representation of their inventory and to perform warehouse operations through an online connection to Business Central.

**Tagline:** See your warehouse. Move your inventory.

## 2. Product positioning

Visual Inventory complements Business Central rather than replacing it. It is not a standalone ERP system, an independent inventory database or a competing warehouse management system.

Business Central remains the authoritative source of inventory, locations, bins, business rules and transaction results. Visual Inventory provides a different way to view that information and initiate the corresponding standard business processes.

The term *online connection* means a live connection to a Business Central environment; it does not, by itself, restrict the product to Business Central SaaS rather than on-premises environments.

## 3. Product principles

### Visual first

Provide graphical representations of inventory, storage locations and warehouse structures as an alternative to primarily tabular and journal-oriented interaction.

### Reality-oriented interaction

Make digital operations resemble the physical warehouse activities they represent. Where appropriate, users should select, move, inspect and count items through direct visual interaction.

### Live Business Central integration

- Display inventory data obtained from Business Central.
- Submit confirmed warehouse operations directly to Business Central for validation and execution.
- Reflect successful changes in the visual interface using the authoritative result from Business Central.
- Clearly distinguish a pending or failed operation from an operation successfully completed in Business Central.
- Do not maintain a separate authoritative inventory database or rely on delayed synchronization of warehouse postings.

Immediate integration means that the action is submitted to BC when confirmed. A physical transfer with shipment, transit and receipt stages must still respect the underlying BC workflow; immediate integration does not mean that goods are automatically received at their destination.

### Extensibility

Support simple and complex warehouse structures over time. Design the product to accommodate more warehouse processes, additional visual representations and devices without implementing all future capabilities in the MVP.

### Consistency and reliability

Visual Inventory must respect Business Central's inventory and warehouse rules, permissions and transaction integrity. A visual representation must not imply that an unconfirmed change has already been posted.

## 4. Long-term product capabilities

- Visual inventory overview across locations, zones and bins.
- Intuitive item movement within and between locations.
- Visual physical inventory and stock corrections.
- Broader operational warehouse workflows, potentially including receipts, shipments, picking and put-away.
- Configurable warehouse layouts and a future spatial or 3D warehouse view.
- Browser-based access on desktop and tablets, with potential smartphone and mobile scanning applications in later versions.

These capabilities express the direction of the product, not the scope of its first release. The initial version will prioritize the most important processes for medium-sized companies managing multiple locations and bins.

## 5. Intended user experience

The user works with inventory and warehouse locations rather than the underlying journal structures. When the user confirms an operation, Business Central determines whether and how the operation can be executed. The interface then communicates the actual outcome.

The visual layer should make warehouse operations easier to understand, faster to perform and less prone to manual input errors. These benefits are hypotheses to be assessed against standard Business Central workflows as described in the problem statement.

## 6. Scope boundaries

- The product does not replace Business Central's inventory accounting or posting mechanisms.
- The product does not replace Business Central as the system of record.
- The initial product is online and browser-based; offline posting and synchronization are not part of the initial direction.
- Accurate spatial layouts and 3D visualization are future opportunities, not prerequisites for initial usability.
- Technical architecture, precise MVP functionality and user interface design are defined in subsequent project documents.

## 7. Guiding design principle

> What users see and do should correspond as closely as practical to their warehouse activities, while Business Central remains the authoritative system behind every confirmed operation.
