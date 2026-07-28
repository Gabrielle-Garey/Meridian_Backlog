# Epic: CPS Status Integration and Workflow Routing

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** CPS Integration
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

Pharmacy staff manage their daily work through CPS, which must reflect where each prescription stands as it moves through intake, order, adjudication, verification, and fulfillment. The CPS Integration domain maps upstream workflow events into CPS status updates and operational routing outcomes. It is structured as an integration mapping rather than a full business domain: it consumes events from Rx, Order, Adjudication, Verification, Fulfillment, and Inventory and keeps CPS work queues and statuses synchronized.

---

## Problem Statement

As prescriptions progress through the Meridian workflow, the state that drives operational work lives across many domains and events. Without a dedicated integration that translates those events into CPS statuses and routing outcomes, pharmacy staff lack a single, current view of where each prescription is and what needs attention. Statuses become stale or inconsistent, exceptions are not surfaced into the right work queues, and staff must reconcile across systems manually — slowing operations and increasing the risk of missed work.

---

## Acceptance Criteria

The CPS Integration domain will map upstream events to CPS outcomes so that:

- `Rx.RxValidated` routes the prescription to Data Entry or VerifyRx processing, and `Rx.RxNotValidated` routes it to Data Entry Pending or exception handling
- `Adjudication.RxAdjudicated` creates or updates an adjudication-complete status, and `Adjudication.AdjudicationFailed` creates an adjudication exception status for pharmacy review
- `Order.OrderSplit` updates CPS order split status and related order API status, and `Order.OrderCancelled` updates CPS to Cancelled/ProfileRx status and notifies dependent workflows
- `Verification.PreVerification1Complete`, `Verification.PreVerification2Complete`, and `Verification.FinalVerificationCompleted` create or update the corresponding completion statuses
- `Verification.RxReleased` updates CPS to Rx Sold or released status
- `Fulfillment.FulfillmentComplete` updates fulfillment completion, shipped, or ready status; `Fulfillment.ExternalDispensingSent` routes status to Central Fulfillment; `Fulfillment.LocalDispensingSent` routes status to the local dispensing workflow; and `Fulfillment.DispenseCheckedIn` updates CPS to Rx Ready when check-in criteria are met
- `Inventory.InventoryReturned` updates CPS return-to-stock status
- Owns only the mapping, routing, and status-update behavior — never the upstream business decision or the underlying order, prescription, adjudication, fulfillment, verification, or inventory state

---

## Success Criteria

**Objective:** Keep CPS continuously synchronized with workflow state so pharmacy staff have an accurate, single view of operational status and exceptions.

- Every mapped upstream event results in the correct CPS status update or routing outcome
- Exceptions are surfaced into the appropriate CPS work queues for review
- CPS status reflects current workflow state without manual reconciliation
- The integration introduces no ownership of upstream business state

---

## Market Conditions

CPS is a widely used operational surface across McKesson pharmacy customers. A reliable event-to-status integration that keeps CPS synchronized with a modern workflow is broadly applicable and reduces the operational friction of adopting the Meridian workflow.

---

## Risks

If not addressed, CPS statuses will drift out of sync with the underlying workflow, exceptions will not reliably reach the right work queues, and staff will spend time reconciling across systems — increasing the risk of missed or duplicated work and eroding trust in CPS as the operational view.

---

## Impact

**Customer Impact:** All customers using CPS depend on accurate status; stale or missing updates drive manual reconciliation and missed work.

**Patient Impact:** Delays or errors caused by staff acting on stale status can affect when patients receive their prescriptions.

**Safety/Security Impact:** Acting on inaccurate status could lead to operational errors; accurate synchronization mitigates this.

**Financial Impact:** Not yet quantified; reduced manual reconciliation lowers operational cost.

**Regulatory Impact:** None identified beyond accurate status recordkeeping.

---


