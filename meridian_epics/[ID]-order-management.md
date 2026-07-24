# ERXM-902: Order Creation, Grouping, and Lifecycle Management

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Order Management
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** -

---

## Overview

This Epic establishes the Order Domain capability for Project Meridian: creating and managing orders from validated prescriptions, grouping prescription items through split and merge operations, maintaining promise time at the order level, and completing or cancelling orders as fulfillment and payment conditions dictate.

When `Rx.RxValidated` is received, the Order domain creates a new order or updates an existing open order for the patient. Orders may be split, merged, or cancelled based on operational rules. When `Fulfillment.FulfillmentComplete` is received and required payment conditions are satisfied, the order is completed.

This Epic owns **order state and order grouping only**. It does not own patient, provider, pharmacy, prescription, pricing, payment, or fulfillment execution data.

---

## Background & Context

A single patient may have multiple prescriptions arriving at different times that should be fulfilled and paid for together — or, conversely, items on one order may need to be separated because of differing fulfillment routes or timing. The Order domain is the coordination point that groups prescription items into orders and tracks each order's lifecycle from creation to completion or cancellation.

Order grouping decisions have downstream financial and operational consequences: merging affects copay collection, splitting affects fulfillment routing, and cancellation must coordinate reversal with the owning domains (adjudication, payment, inventory) rather than performing those reversals directly.

**High-level workflow (from sequence diagram):**

`Rx.RxValidated` received → if cancellation required: CancelOrder; else if active: CreateOrder / UpdateOrder / MergeOrder / SplitOrder → UpdatePromiseTime → publish `Order.OrderUpdated` to Pricing. Later, on `Fulfillment.FulfillmentComplete` → CompleteOrder → `Order.OrderCompleted`.

---

## Business Objectives

- Create and maintain accurate order state for every validated prescription.
- Support order grouping (split/merge) driven by operational, timing, and fulfillment rules.
- Keep promise time current at the order level as inputs change.
- Complete orders only when fulfillment and required payment conditions are satisfied.
- Coordinate cancellations with owning domains without directly reversing adjudication, payment, or inventory.

---

## Functional Scope

### Capabilities In Scope (Commands)

1. **`CreateOrder`** — Create an order for validated prescriptions when no eligible open order exists.
2. **`UpdateOrder`** — Add prescription items or update details on an open order when patient copay has not been collected.
3. **`CompleteOrder`** — Complete the order when `Fulfillment.FulfillmentComplete` is received and payment conditions are satisfied.
4. **`SplitOrder`** — Separate items into a new order when fulfillment, timing, or operational rules require it.
5. **`MergeOrder`** — Combine eligible orders for the same patient when payment and fulfillment rules allow.
6. **`CancelOrder`** — Cancel an order and record the cancellation reason and status.
7. **`UpdatePromiseTime`** — Update order promise time when inputs or fulfillment conditions change.

### Core Functional Behavior

On receipt of `Rx.RxValidated`:

1. Determine whether the order must be cancelled, or whether an active order applies.
2. For active orders: create a new order when no eligible open order exists; otherwise update, merge, or split the existing order per grouping rules.
3. Recalculate and update promise time.
4. Publish `Order.OrderUpdated` (or `Order.OrderProcessed` on creation) to the Pricing domain.
5. On `Fulfillment.FulfillmentComplete` with payment satisfied → `CompleteOrder` and emit `Order.OrderCompleted`.

### Events (Outcomes)

- `Order.OrderProcessed`, `Order.OrderUpdated`, `Order.OrderComplete`, `Order.OrderSplit`, `Order.OrderMerged`, `Order.OrderCancelled`, `Order.PromiseTimeUpdated`.

### Aggregates Owned

- `Order`, `OrderCompletion`, `OrderSplit`, `OrderMerge`, `OrderCancellation`, `PromiseTime`.

---

## Technical Considerations

- The Order domain consumes `Rx.RxValidated` as its intake trigger and `Fulfillment.FulfillmentComplete` as its completion trigger.
- Copay/payment state is **referenced** (from Adjudication/payment) to gate `UpdateOrder` and `CompleteOrder`; the Order domain does not collect payment.
- Split and merge must maintain a full audit trail (source orders, target order, affected items, reason, timestamps).
- Cancellation publishes `Order.OrderCancelled` and coordinates downstream reversal (inventory return, adjudication reversal) via events — it does not perform the reversals itself.
- Promise time updates must publish `Order.PromiseTimeUpdated` and coordinate with patient communication.
- `Order.OrderUpdated` is the contract consumed by the Pricing domain; `Order.OrderSplit` / `Order.OrderCancelled` are consumed by CPS integration.

---

## Out of Scope

- Patient, provider, pharmacy, or prescription master data ownership.
- Pricing calculation, payment collection, and fulfillment execution.
- Merging patient or prescription records (only order grouping is consolidated).
- Direct reversal of adjudication, payment, or inventory.

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Create new order | `Rx.RxValidated` is received and no eligible open order exists | `CreateOrder` executes | A new order is created and `Order.OrderProcessed` is emitted |
| Update existing open order | An open order exists and patient copay has not been collected | `UpdateOrder` adds a validated prescription | The order is updated and `Order.OrderUpdated` is published to Pricing |
| Update blocked after copay collected | An open order exists and copay has already been collected | `UpdateOrder` is attempted | The item is not added to the existing order |
| Split order | An order exists and operational rules require separation | `SplitOrder` executes | A new order is created for the affected items and `Order.OrderSplit` is emitted |
| Merge orders | Two eligible orders exist for the same patient and payment/fulfillment rules allow | `MergeOrder` executes | The orders are combined and `Order.OrderMerged` is emitted |
| Cancel order | Operational, patient, or system conditions require cancellation | `CancelOrder` executes | The order is cancelled and `Order.OrderCancelled` is emitted with reason and status |
| Cancellation coordinates reversal | An order with adjudicated/allocated items is cancelled | `Order.OrderCancelled` is published | Reversal is coordinated via downstream events; the Order domain does not reverse adjudication, payment, or inventory itself |
| Update promise time | Inputs or fulfillment conditions change after order creation | `UpdatePromiseTime` executes | `Order.PromiseTimeUpdated` is emitted with prior and current promise time |
| Complete order | `Fulfillment.FulfillmentComplete` is received and required payment conditions are satisfied | `CompleteOrder` executes | `Order.OrderComplete` is emitted |
| Completion blocked without payment | `Fulfillment.FulfillmentComplete` is received but payment conditions are not satisfied | `CompleteOrder` is attempted | The order is not completed |
| No master data ownership | An order references patient, prescription, pricing, or fulfillment data | Any order command executes | The order references but does not own or modify that data |
