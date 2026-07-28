# Epic: Inventory Allocation, Replenishment, and Return-to-Stock

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Inventory
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

Fulfilling prescriptions depends on having the right stock reserved, committed, and replenished — with lot, serial, and expiration tracked where required — and on returning stock accurately when work is cancelled or reversed. The Inventory domain owns allocation, commitment, on-hand updates, purchase-order generation and placement, catalog loading, supplier acknowledgements, and return-to-stock. It consumes upstream signals such as validated prescriptions, verification and dispense status, `Verification.RxUndispensed`, and supplier confirmations, and supports Fulfillment and inventory reporting downstream.

---

## Problem Statement

Inventory must be reserved and committed in step with the fill workflow, replenished before it runs out, and returned accurately when orders are cancelled or dispenses reversed — all while tracking lot, serial, and expiration where required and reconciling against supplier acknowledgements. Without a domain that owns this, stock is allocated and committed inconsistently, replenishment is reactive rather than driven by inventory position and demand, catalog data may be stale at the moment of allocation, and returns after cancellation or undispense are not reliably reflected in on-hand quantities. Supplier acknowledgements are not consistently reconciled, so purchase-order status and expected receipts drift from reality.

---

## Acceptance Criteria

The Inventory domain will:

- Allocate inventory based on product, quantity, fulfillment route, and local/offsite rules, tracking lot, serial, and expiration where required (`Inventory.InventoryAllocated`)
- Commit allocated inventory only after required verification or dispense criteria are satisfied (`Inventory.InventoryCommitted`)
- Update on-hand quantity, allocation status, or inventory state from events and external feeds, including on `Verification.RxUndispensed` and supplier confirmation (`Inventory.InventoryUpdated`)
- Generate a purchase-order recommendation from inventory position and demand signals (`Inventory.PurchaseOrderGenerated`) and place a replenishment order when rules require additional stock (`Inventory.PurchaseOrderPlaced`)
- Load catalog data and require it to be current before allocation or purchase-order generation (`Inventory.CatalogLoaded`)
- Load supplier acknowledgements and update purchase-order status, accepted/rejected quantities, and expected receipts (`Inventory.PurchaseOrderAcknowledgementLoaded`)
- Return stock when cancellation, undispense, or expiration rules require it (`Inventory.InventoryReturned`)
- Reference — but never own — product master data, product pricing, external wholesaler feeds, and supplier execution, and adjust inventory state only from upstream triggers rather than cancelling prescriptions or orders itself

---

## Success Criteria

**Objective:** Keep inventory accurate and available in step with the fill workflow, with proactive replenishment and reliable returns.

- Allocation and commitment stay synchronized with verification and dispense state
- Lot, serial, and expiration are tracked wherever required
- Replenishment is driven by inventory position and demand, with purchase-order status reconciled against supplier acknowledgements
- Cancellations, undispenses, and expirations reliably return stock to on-hand

---

## Market Conditions

Accurate inventory management with lot/serial/expiration tracking and demand-driven replenishment is essential across all pharmacy markets and integrates with partners such as SupplyLogix and Medispan. It is a broadly reusable capability for retail, mail order, and specialty customers.

---

## Risks

If not addressed, stock will be allocated and committed inconsistently, replenishment will be reactive and error-prone, catalog data may be stale at allocation, returns will not reliably update on-hand quantities, and supplier acknowledgements will go unreconciled — leading to stockouts, overstock, expired product, and inaccurate inventory positions.

---

## Impact

**Customer Impact:** All pharmacy customers depend on accurate inventory; poor accuracy causes stockouts, overstock, and manual reconciliation.

**Patient Impact:** Patients may face delays when required stock is unavailable due to inaccurate allocation or replenishment.

**Safety/Security Impact:** Lot, serial, and expiration tracking supports recall and dispensing safety; gaps introduce risk.

**Financial Impact:** Not yet quantified; better replenishment and returns reduce carrying cost, waste, and lost sales.

**Regulatory Impact:** Lot, serial, and expiration tracking support traceability and recall compliance obligations.

---

## Cost/Benefit Analysis

To be completed. Include estimated work hours for allocation, commitment, replenishment, catalog and acknowledgement loading, and return-to-stock, and anticipated benefits from reduced stockouts, waste, and reconciliation effort.

---
