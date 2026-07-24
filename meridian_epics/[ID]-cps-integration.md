# ERXM-907: CPS Integration and Status Synchronization

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** CPS Integration
**Status:** To Do
**Reporter:** 
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** -

---

## Overview

This Epic establishes the CPS Integration Domain capability for Project Meridian: consuming workflow events published by the Rx, Order, Adjudication, Verification, Fulfillment, and Inventory domains and mapping them into CPS status updates and operational routing outcomes.

This domain is intentionally an **integration mapping**, not a full business domain. It owns the mapping, routing, and status-update behavior required to keep CPS synchronized with the state of the fill workflow. It does **not** own the upstream business decisions that produced the events, nor the order, prescription, adjudication, fulfillment, verification, or inventory state itself.

---

## Background & Context

CPS is the operational system pharmacy users rely on for work-queue visibility and status. As the Meridian workflow progresses — validation, order grouping, pricing, adjudication, verification, dispensing, fulfillment, and inventory return — each state change must be reflected in CPS so users can manage queues and exceptions.

Because CPS state is derived entirely from upstream events, this domain must have a deterministic, well-documented mapping from each domain event to its CPS outcome. Missing or incorrect mappings leave CPS out of sync with reality, causing operational confusion and mishandled exceptions. The mapping is the product.

---

## Business Objectives

- Keep CPS status synchronized with the true state of the fill workflow.
- Provide a deterministic, auditable event-to-status mapping for every consumed domain event.
- Route prescriptions and orders to the correct CPS work queues and operational statuses.
- Surface adjudication and validation exceptions into CPS for pharmacy review.
- Preserve strict boundaries — react to events without owning upstream state.

---

## Functional Scope

### Capabilities In Scope

Convert upstream domain events into CPS status updates and routing outcomes according to the mapping below. The system must consume each event, apply the defined CPS outcome, and update the corresponding CPS status or work queue.

### Event-to-Status Mappings

| Event | CPS Outcome |
|-------|-------------|
| `Rx.RxValidated` | Route prescription to Data Entry or VerifyRx processing. |
| `Rx.RxNotValidated` | Route prescription to Data Entry Pending or exception handling. |
| `Adjudication.RxAdjudicated` | Create or update adjudication-complete status in CPS. |
| `Adjudication.AdjudicationFailed` | Create adjudication exception status for pharmacy review. |
| `Order.OrderSplit` | Update CPS order split status and related order API status. |
| `Order.OrderCancelled` | Update CPS to Cancelled/ProfileRx status and notify dependent workflows. |
| `Verification.PreVerification1Complete` | Create or update PV1 completion status. |
| `Verification.PreVerification2Complete` | Create or update PV2 completion status. |
| `Verification.FinalVerificationCompleted` | Create or update final verification completion status. |
| `Verification.RxReleased` | Update CPS to Rx Sold or released status. |
| `Fulfillment.FulfillmentComplete` | Update fulfillment completion, shipped, or ready status. |
| `Fulfillment.ExternalDispensingSent` | Route status to Central Fulfillment. |
| `Fulfillment.LocalDispensingSent` | Route status to local dispensing workflow. |
| `Fulfillment.DispenseCheckedIn` | Update CPS to Rx Ready when check-in criteria are met. |
| `Inventory.InventoryReturned` | Update CPS return-to-stock status. |

### Domain Boundaries

- Owns the mapping, routing, and status-update behavior that keeps CPS synchronized.
- Does **not** own the upstream business decision that created the event.
- Does **not** own order, prescription, adjudication, fulfillment, verification, or inventory state.

---

## Technical Considerations

- The domain subscribes to events from Rx, Order, Adjudication, Verification, Fulfillment, and Inventory.
- Each mapping must be idempotent — replayed or duplicate events must not corrupt CPS status.
- `Fulfillment.DispenseCheckedIn` maps to Rx Ready **only when check-in criteria are met**; the mapping must evaluate that condition.
- Exception events (`Rx.RxNotValidated`, `Adjudication.AdjudicationFailed`) route to CPS exception handling / pending queues for pharmacy review.
- New upstream events require a corresponding mapping entry before they can be reflected in CPS.
- CPS is a downstream consumer only; this domain never writes back to the source domains' state.

---

## Out of Scope

- Any upstream business decision or state ownership (Rx, Order, Adjudication, Verification, Fulfillment, Inventory).
- Creating or modifying prescriptions, orders, claims, or inventory.
- Business rule evaluation beyond what is required to select the correct CPS outcome for an event.

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Validated Rx routing | The workflow is running | `Rx.RxValidated` is consumed | CPS routes the prescription to Data Entry or VerifyRx processing |
| Not-validated Rx routing | The workflow is running | `Rx.RxNotValidated` is consumed | CPS routes the prescription to Data Entry Pending or exception handling |
| Adjudication complete | A claim was adjudicated | `Adjudication.RxAdjudicated` is consumed | CPS adjudication-complete status is created or updated |
| Adjudication exception | A claim failed | `Adjudication.AdjudicationFailed` is consumed | A CPS adjudication exception status is created for pharmacy review |
| Order split | An order was split | `Order.OrderSplit` is consumed | CPS order split status and related order API status are updated |
| Order cancelled | An order was cancelled | `Order.OrderCancelled` is consumed | CPS is updated to Cancelled/ProfileRx and dependent workflows are notified |
| PV1 complete | PV1 finished | `Verification.PreVerification1Complete` is consumed | CPS PV1 completion status is created or updated |
| PV2 complete | PV2 finished | `Verification.PreVerification2Complete` is consumed | CPS PV2 completion status is created or updated |
| Final verification complete | Final verification finished | `Verification.FinalVerificationCompleted` is consumed | CPS final verification completion status is created or updated |
| Rx released | A prescription was released | `Verification.RxReleased` is consumed | CPS is updated to Rx Sold or released status |
| Fulfillment complete | Fulfillment finished | `Fulfillment.FulfillmentComplete` is consumed | CPS fulfillment completion, shipped, or ready status is updated |
| External dispensing | An item was sent externally | `Fulfillment.ExternalDispensingSent` is consumed | CPS status routes to Central Fulfillment |
| Local dispensing | An item was sent locally | `Fulfillment.LocalDispensingSent` is consumed | CPS status routes to the local dispensing workflow |
| Rx ready on check-in | A dispensed item is checked in and check-in criteria are met | `Fulfillment.DispenseCheckedIn` is consumed | CPS is updated to Rx Ready |
| Return to stock | Inventory was returned | `Inventory.InventoryReturned` is consumed | CPS return-to-stock status is updated |
| Idempotent mapping | A CPS status was already updated for an event | A duplicate or replayed event is consumed | CPS status is not corrupted or duplicated |
| No upstream state ownership | Any mapped event is consumed | CPS status is updated | The domain does not modify the originating domain's state |
