# Visual Inventory — Market Research

**Date:** 2026-12-30  
**Purpose:** Qualitative competitor and adjacent-solution research to inform product positioning and the MVP.  
**Related documents:** `01-problem-statement.md`, `02-product-vision.md`

## Executive summary

Several products already address elements of the Visual Inventory concept. Some focus on graphical warehouse layouts, including 3D views, while others offer alternative mobile interfaces for operational Business Central workflows. The closest identified competitor combines 3D inventory visualization with actual stock movements and picking in Business Central.

Visual Inventory should therefore not be presented as the first or only visual warehouse interface for Business Central. Its value as an independent portfolio project remains strong: it demonstrates domain knowledge, UX design, full-stack integration, and a disciplined agentic software engineering workflow.

## 1. Direct and adjacent solutions

| Solution | Positioning and publicly documented capabilities | Relevance to Visual Inventory |
| --- | --- | --- |
| Abadyn — 3D Warehouse for Business Central | Browser-based 3D warehouse view deployed as a BC extension; inventory based on warehouse entries; picking routes and stock moves via the standard reclassification journal. Supports viewing multiple locations and uses a racking plan to build the model. | Very close functional overlap. Demonstrates the feasibility of a visual, transactional warehouse interface. The vendor describes initial layout conversion as part of deployment. |
| ElianSolutions — Visual 2D Warehouse | Interactive two-dimensional warehouse layout with storage locations, aisles, product placement and ERP integration. Vendor also describes a separate 3D visualization tool for Dynamics NAV. | Direct overlap with the visual representation concept. The exact available posting workflows and current BC-version support are not established by the public pages alone. |
| Mercurius IT — Virtual Warehouse | NAV/BC mobile add-on for virtual rack views, bin contents, available storage, category assignment and editing rack layouts. | Particularly relevant to shelf-front views and setup of a physical layout. Full movement and inventory posting scope is not established by the cited page. |
| CAP Vision — CAP Logistics / Warehouse Operations | Interactive 3D warehouse visualization, capacity and weight analysis, filters, and picking-route optimization. Listed in Microsoft Marketplace. | Demonstrates visual warehouse navigation and advanced picking optimization. General stock reclassification and inventory-counting functionality were not confirmed by the listing. |
| Tasklet Factory — Mobile WMS | Alternative scanner-oriented UI for receiving, picking, put-away, planned and unplanned moves and counts, and adjustments; real-time BC integration. | Strong operational alternative interface; its documented focus is mobile scanning rather than spatial warehouse interaction. |
| Insight Works — Warehouse Insight | Handheld and mobile workflows, bin inquiry, inventory counting, bin-to-bin movements and support for various BC location configurations. | Strong operational overlap with movement and counting. Useful reference for BC integration and warehouse configuration complexity. |
| eKnowtion — Business Central Warehouse Insights | Power BI reports for occupancy, capacity, replenishment, movement analysis and picking performance. | Adjacent analytics solution. The cited description focuses on insight and reporting rather than posting transactions from a spatial interface. |

## 2. Historical and open-source references

An older project, 3D Virtual Warehouse NAV, described a SketchUp model connected to NAV, with location/bin visualization and commands for stock movements and corrections. This confirms that spatially oriented ERP interaction predates the present project. Current support or commercial availability was not verified.

The public WarehouseControlSystem repository illustrates visual warehouse search and warehouse-structure management through NAV web services and Xamarin. It is an older project for NAV 2016–2018, not a modern BC application. Its existence is relevant to previous approaches; Visual Inventory should be designed and developed independently rather than reproducing its implementation or another product's interface.

## 3. Product implications

- Retain the independently defined vision: a visual alternative user interface for warehouse operations, with BC as the authoritative system.
- Prioritize a practical 2D shelf/bin view, rather than a 3D visualization alone.
- Aim for an immediately usable default layout generated from existing BC warehouse data; offer spatial configuration later where needed.
- Make confirmed moves and counts traceable to actual BC transactions, and show pending, completed and failed states clearly.
- Consider location-to-location workflows and efficient desktop/tablet interaction.
- Treat a 3D representation as a potential future view of the same underlying warehouse model.

These are proposed design priorities, not claims of features unavailable in competitive products. Competitive research did not establish a unique market gap, market share, pricing comparison, customer demand, or commercial viability.

## 4. Portfolio positioning

> An independently developed proof of concept for a browser-based, visual inventory interface for Microsoft Dynamics 365 Business Central, built using spec-driven and agentic software engineering.

The portfolio should show not just the interface, but the development process and technical rigor: initial requirements, independently developed UX, API contracts, BC-standard validations and posting, automated tests, a mock/demo mode, and a live integration demonstration. A convincing end-to-end workflow is more valuable for this project than matching the feature breadth of established commercial warehouse solutions.

No commercial solution needs to be reproduced or visually copied. The research serves as market context and a check on product assumptions.

## 5. Sources

Public provider information, Microsoft Marketplace listings and project pages reviewed on 2026-12-30. Features are provider descriptions, not independently tested results. Absence of a feature in this research means it was not confirmed in the reviewed sources, not that the provider does not offer it.

1. Abadyn / Bramvia — [3D Warehouse for Business Central](https://bramvia.net/apps/3d-warehouse)
2. ElianSolutions — [Visual 2D Warehouse](https://eliansoft.com/visual-2d-warehouse/), [Visual 3D Warehouse](https://eliansoft.com/visual-3d-warehouse/)
3. Mercurius IT — [Virtual Warehouse](https://www.mercuriusit.com/virtual-warehouse/)
4. CAP Vision — [CAP Logistics - Warehouse Operations (Microsoft Marketplace)](https://marketplace.microsoft.com/en-us/product/PUBID.cap_vision%7CAID.5b2a4701-ff55-46c8-8f24-8c6567e149fd%7CPAPPID.5b2a4701-ff55-46c8-8f24-8c6567e149fd)
5. Tasklet Factory — [Mobile WMS for Business Central / NAV](https://taskletfactory.com/solutions/mobile-wms-365-bc-nav)
6. Insight Works — [Warehouse Insight supported BC location configurations](https://insight-works.com/blog/warehouse-insight-business-central-location-configurations/), [Warehouse Insight inventory counting](https://insight-works.com/apps/warehouse-insight/inventory-counting-business-central/), [Warehouse Insight workflows](https://insight-works.com/webcasts/solving-inventory-accuracy-problems-in-business-central-with-mobile-barcoding/)
7. eKnowtion — [Business Central Warehouse Insights (Microsoft Marketplace)](https://marketplace.microsoft.com/en-us/product/eknowtion.business-central-warehouse-insights)
8. [3D Virtual Warehouse NAV — Introduction](https://3dvirtualwarehousenav.blogspot.com/p/introduction-3d-virtual-warehouse-nav.html)
9. Oleg Lobakov — [Warehouse Control System for Microsoft Dynamics NAV (GitHub)](https://github.com/OlegLobakov/WarehouseControlSystem)
