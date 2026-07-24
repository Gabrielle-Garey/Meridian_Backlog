# ERXM-908: Inventory Allocation, Replenishment, and Return-to-Stock

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Inventory
**Status:** To Do
**Reporter:** 
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** -

---

## Overview

This Epic establishes the Inventory Domain capability for Project Meridian: allocating and committing inventory for prescriptions and orders, updating on-hand state, generating and placing purchase orders, loading catalog and supplier acknowledgement data, and returning stock after cancellation, undispense, or return-to-stock workflows.

Inventory is reserved when a prescription/order requires it, committed when dispense/fulfillment conditions are met, and returned when upstream cancellation or undispense triggers require it. Replenishment is driven by inventory position and demand signals, with purchase orders placed to suppliers and acknowledgements loaded to update status.

This Epic does **not** maintain product master data or pricing, perform dispensing, or own external wholesaler feeds or supplier fulfillment execution — it references those and tracks request/status.

---

## Background & Context

Inventory is the physical-stock system of record for the fill workflow. Fulfillment depends on committed stock, and cancellation/undispense workflows depend on accurate return-to-stock. Allocation rules must account for local versus offsite dispense, and lot, serial, and expiration must be tracked when required for compliance and recall handling.

Replenishment closes the loop: the domain uses inventory position and demand signals to recommend and place purchase orders, then reconciles supplier acknowledgements. It integrates with external systems (SupplyLogix, Medispan, supplier catalogs) but does not own their data or guarantee supplier acceptance — placement plus acknowledgement is required.

---

## Business Objectives

- Reserve and commit accurate inventory for prescriptions and orders.
- Track lot, serial, and expiration where required for compliance.
- Return stock correctly on cancellation, undispense, or expiration.
- Drive replenishment from inventory position and demand signals.
- Reconcile supplier acknowledgements to keep on-hand state accurate.

---

## Functional Scope

### Capabilities In Scope (Commands)

1. **`AllocateInventory`** — Reserve inventory based on product, quantity, fulfillment route, and local/offsite rules.
2. **`CommitInventory`** — Commit allocated inventory when dispense/fulfillment conditions are met.
3. **`UpdateInventory`** — Adjust on-hand quantity, allocation status, or state from events or external feeds.
4. **`PlacePurchaseOrder`** — Send a replenishment order to a supplier or inventory partner.
5. **`GeneratePurchaseOrder`** — Create a purchase order recommendation from inventory and demand signals.
6. **`LoadCatalog`** — Import catalog data supporting allocation and replenishment.
7. **`ReturnInventory`** — Return stock after cancellation, undispense, or return-to-stock workflow.
8. **`LoadPurchaseOrderAcknowledgement`** — Import supplier acknowledgement and update purchase order status.

### Core Functional Behavior

- On demand for a validated/verified prescription → `AllocateInventory` (emit `Inventory.InventoryAllocated`), applying local vs. offsite rules and tracking lot/serial/expiration when required.
- When dispense/fulfillment criteria are met → `CommitInventory` (emit `Inventory.InventoryCommitted`).
- On supplier confirmation or external feed → `UpdateInventory` (emit `Inventory.InventoryUpdated`).
- On `Verification.RxUndispensed`, order cancellation, or expiration → `ReturnInventory` (emit `Inventory.InventoryReturned`).
- Replenishment: `GeneratePurchaseOrder` (emit `Inventory.PurchaseOrderGenerated`) → `PlacePurchaseOrder` (emit `Inventory.PurchaseOrderPlaced`) → `LoadPurchaseOrderAcknowledgement` (emit `Inventory.PurchaseOrderAcknowledgementLoaded`).
- `LoadCatalog` (emit `Inventory.CatalogLoaded`) must keep catalog current before allocation or PO generation.

### Events (Outcomes)

- `Inventory.InventoryAllocated`, `Inventory.InventoryCommitted`, `Inventory.InventoryUpdated`, `Inventory.PurchaseOrderPlaced`, `Inventory.PurchaseOrderGenerated`, `Inventory.CatalogLoaded`, `Inventory.InventoryReturned`, `Inventory.PurchaseOrderAcknowledgementLoaded`.

### Aggregates Owned

- `InventoryAllocation`, `InventoryCommitment`, `Inventory`, `PurchaseOrder`, `PurchaseOrderDraft`, `CatalogItem`, `InventoryReturn`, `PurchaseOrderAcknowledgement`.

---

## Technical Considerations

- Inventory consumes Rx-validated, verification-complete, and dispense-workflow signals for allocation/commit, and `Verification.RxUndispensed`, order cancellation, and fulfillment return for return-to-stock.
- Allocation rules must branch on local versus offsite dispense and must capture lot, serial, and expiration when required.
- Commit occurs only after required verification/dispense criteria are satisfied — allocation alone does not decrement committed stock.
- Replenishment integrates with SupplyLogix, Medispan, product/supplier catalogs; the domain references but does not own those feeds.
- Purchase order lifecycle requires both placement and acknowledgement — supplier acceptance is not guaranteed by placement alone.
- Catalog data must be current (`LoadCatalog`) before allocation or PO generation.
- `Inventory.InventoryReturned` is consumed by CPS integration (return-to-stock status) and reporting.

---

## Out of Scope

- Product master data and product pricing (referenced only).
- Performing dispensing (commits stock for the owning fulfillment process).
- Upstream product catalog and external wholesaler feed ownership.
- Supplier fulfillment execution (tracks request and status only).
- Cancelling prescriptions or orders (adjusts inventory state from upstream return triggers).

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Allocate inventory | A prescription/order requires stock | `AllocateInventory` executes | Inventory is reserved and `Inventory.InventoryAllocated` is emitted |
| Local vs offsite allocation | A dispense route is local or offsite | `AllocateInventory` evaluates rules | Allocation reflects the correct local versus offsite rule |
| Lot/serial/expiration tracked | A product requires lot, serial, and expiration tracking | `AllocateInventory` executes | Lot, serial, and expiration are captured on the allocation |
| Commit inventory | Required verification/dispense criteria are satisfied | `CommitInventory` executes | Allocated stock is committed and `Inventory.InventoryCommitted` is emitted |
| Commit gated by criteria | Verification/dispense criteria are not yet met | `CommitInventory` is attempted | Inventory is not committed |
| Update on supplier confirmation | A supplier confirmation or external feed arrives | `UpdateInventory` executes | On-hand state is adjusted and `Inventory.InventoryUpdated` is emitted |
| Update on undispense | `Verification.RxUndispensed` is received | `UpdateInventory` / `ReturnInventory` executes | Inventory state is updated to reflect returned stock |
| Return to stock | Cancellation, undispense, or expiration requires return | `ReturnInventory` executes | Stock is returned and `Inventory.InventoryReturned` is emitted |
| Generate purchase order | Inventory position and demand signals indicate replenishment | `GeneratePurchaseOrder` executes | A PO recommendation is created and `Inventory.PurchaseOrderGenerated` is emitted |
| Place purchase order | Replenishment rules require additional stock | `PlacePurchaseOrder` executes | The order is sent to the supplier and `Inventory.PurchaseOrderPlaced` is emitted |
| Load acknowledgement | A supplier acknowledgement is received | `LoadPurchaseOrderAcknowledgement` executes | PO status is updated and `Inventory.PurchaseOrderAcknowledgementLoaded` is emitted |
| Catalog current before allocation | Catalog data is stale | Allocation or PO generation is attempted | `LoadCatalog` must complete and `Inventory.CatalogLoaded` be current first |
| No prescription/order cancellation | An upstream return trigger is received | Inventory processes the return | The domain adjusts inventory state but does not cancel the prescription or order |
