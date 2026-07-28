# Epic: Order Management and Order Grouping

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Order Management
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

Once a prescription has been validated, it must be turned into an order that can be priced, adjudicated, verified, and fulfilled. Orders must be grouped, split, merged, cancelled, and completed as operational conditions change. The Order domain owns order state and order grouping for Project Meridian. It is triggered by the `Rx.RxValidated` event and coordinates the lifecycle of an order through to completion when fulfillment finishes and payment conditions are satisfied.

---

## Problem Statement

A validated prescription is not yet an actionable unit of work; it must be grouped into an order that reflects how the patient's prescriptions are actually processed, paid for, and fulfilled together. Without a domain that owns order state and grouping, there is no consistent place to decide when to create a new order, add to an existing one, merge eligible orders, split items that must be handled separately, or cancel work that should no longer proceed. Promise times set at intake drift as inputs and fulfillment conditions change, leaving order-level expectations stale. Order completion is ambiguous when fulfillment status and payment status are tracked in different places, so it is unclear when an order is truly done.

---

## Acceptance Criteria

The Order domain will:

- Create a new order when a validated prescription is received and no eligible open order exists
- Add a prescription to an existing open order when the patient copay has not yet been collected
- Merge eligible orders for the same patient when payment and fulfillment rules allow it, recording `Order.OrderMerged`
- Split one or more items into a new order when fulfillment, timing, or operational rules require it, recording `Order.OrderSplit`
- Cancel an order and record the cancellation reason, initiator, and status when operational, patient, or system conditions require it, recording `Order.OrderCancelled`
- Update the order promise time when patient, product, provider, pharmacy, day, time, delivery type, or fulfillment route inputs change, recording `Order.PromiseTimeUpdated`
- Complete the order only after `Fulfillment.FulfillmentComplete` is received and required patient payment conditions are satisfied, recording `Order.OrderComplete`
- Publish `Order.OrderUpdated` for downstream pricing and other consumers when order details change
- Reference — but never own or mutate — patient, provider, pharmacy, prescription, pricing, payment, or fulfillment execution data

---

## Success Criteria

**Objective:** Provide a single, authoritative owner of order state and grouping so downstream domains and patients see consistent, current order status.

- Orders are grouped, split, merged, cancelled, and completed according to deterministic operational rules
- Order completion occurs only when both fulfillment completion and required payment conditions are met
- Promise times remain current as upstream and fulfillment inputs change
- Downstream consumers (Fulfillment, Verification, CPS, reporting) receive accurate, timely order events

---

## Market Conditions

Order grouping and lifecycle management is a core capability for every pharmacy fulfillment model. The ability to merge, split, and re-promise orders as conditions change is broadly applicable across retail, mail order, and specialty pharmacy customers and is essential to coordinating the rest of the Meridian workflow.

---

## Risks

If not addressed, prescriptions will lack a consistent unit of work to coordinate pricing, adjudication, verification, and fulfillment. Orders will be grouped inconsistently, promise times will go stale, and completion will remain ambiguous — leading to duplicate work, premature or missed completions, patient confusion, and unreliable status across downstream systems.

---

## Impact

**Customer Impact:** All pharmacy customers rely on accurate order grouping and status; inconsistent order state drives manual reconciliation and operational rework.

**Patient Impact:** Patients may see incorrect order contents, stale promise times, or orders completed or cancelled at the wrong time.

**Financial Impact:** Not yet quantified; correct completion gating protects against completing orders before payment conditions are satisfied.

**Safety/Security Impact:** Not yet identified; Incorrect splitting, merging, or cancellation could route the wrong prescriptions to fulfillment; order-level controls mitigate this.

**Regulatory Impact:** None identified beyond correct handling of payment and cancellation records.

---

