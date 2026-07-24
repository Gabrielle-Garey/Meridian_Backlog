# ERXM-906: Fulfillment Execution, Dispensing, and Bin Management

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Fulfillment
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** -

---

## Overview

This Epic establishes the Fulfillment Domain capability for Project Meridian: routing prescription items to local or external dispensing, assigning bins, checking in dispensed items, printing labels and fulfillment documents, and completing fulfillment so the Order domain can complete the order.

When `Verification.PreVerification2Complete` is received, the domain routes the item to local or external dispensing based on configuration, assigns a bin, checks in the dispensed item, and signals dispense completion back to Verification for final verification. After `Verification.RxReleased`, it prints the label and completes fulfillment (`Fulfillment.FulfillmentComplete`) to the Order domain.

This Epic owns fulfillment execution and central fill information. It does **not** own prescription clinical data, order ownership, verification approval, or inventory master data.

---

## Background & Context

Fulfillment is the physical execution stage of the workflow: it stages, dispenses, and prepares prescriptions for pickup or shipment. Items may be filled locally or routed to central/external fulfillment based on product, site, or fulfillment rules. The domain tracks each item through bin assignment, check-in, labeling, and completion.

Fulfillment coordinates closely with Verification (which gates dispense with PV2 and gates release with final verification) and with the Order domain (which completes the order on `Fulfillment.FulfillmentComplete`). After handoff to an external provider, the domain tracks request and status updates but does not own the external execution.

**High-level workflow (from sequence diagram):**

`Verification.PreVerification2Complete` received → SendToLocalDispensing or SendToExternalDispensing → AssignBin → CheckInDispense → local dispense complete to Verification. After `Verification.RxReleased` → PrintLabel → CompleteFulfillment → `Fulfillment.FulfillmentComplete` to Order.

---

## Business Objectives

- Route prescription items to the correct dispensing path (local or external) per configuration.
- Track physical staging through bin assignment and check-in.
- Produce required labels and fulfillment documents.
- Signal dispense completion to Verification and fulfillment completion to Order.
- Track external fulfillment requests and status after handoff without owning external execution.

---

## Functional Scope

### Capabilities In Scope (Commands)

1. **`SendToExternalDispensing`** — Route items to central or external fulfillment.
2. **`SendToLocalDispensing`** — Route items for local dispense.
3. **`AssignBin`** — Assign a bin location for grouped or ready items.
4. **`CheckInDispense`** — Record receipt/check-in of a dispensed item.
5. **`PrintLabel`** — Print a label or required fulfillment document.
6. **`CompleteFulfillment`** — Confirm fulfillment completion and record final status.

### Core Functional Behavior

On receipt of `Verification.PreVerification2Complete`:

1. Route the item — `SendToLocalDispensing` (emit `Fulfillment.LocalDispensingSent`) or `SendToExternalDispensing` (emit `Fulfillment.ExternalDispensingSent`) per product/site/fulfillment rules.
2. `AssignBin` when the item is ready for grouping/staging → `Fulfillment.BinAssigned`.
3. `CheckInDispense` moves the item to ready/next state → `Fulfillment.DispenseCheckedIn`; signal local dispense complete to Verification.
4. After `Verification.RxReleased` → `PrintLabel` (emit `Fulfillment.LabelPrinted`) and `CompleteFulfillment`.
5. `CompleteFulfillment` emits `Fulfillment.FulfillmentComplete` to the Order domain when all items reach required grouping/dispense/check-in/shipment state.

### Events (Outcomes)

- `Fulfillment.FulfillmentComplete`, `Fulfillment.ExternalDispensingSent`, `Fulfillment.LocalDispensingSent`, `Fulfillment.BinAssigned`, `Fulfillment.DispenseCheckedIn`, `Fulfillment.LabelPrinted`.

### Aggregates Owned

- `Fulfillment`, `ExternalDispenseRequest`, `LocalDispenseRequest`, `BinAssignment`, `DispenseCheckIn`, `PrintJob`.

---

## Technical Considerations

- Fulfillment consumes `Verification.PreVerification2Complete` to begin dispensing and `Verification.RxReleased` to begin labeling/completion.
- Routing (local vs. external) is configured by product, site, or fulfillment rules; the domain determines physical staging, not clinical eligibility.
- After external handoff, the domain tracks `ExternalDispenseRequest` status but does not own external fulfillment execution.
- Inventory adjustment is **not** owned here unless paired with an inventory event; the domain commits/consumes stock via the Inventory domain.
- `Fulfillment.FulfillmentComplete` is the contract consumed by the Order domain (`CompleteOrder`); dispensing/check-in events are consumed by CPS integration for Rx Ready/Shipped status.

---

## Out of Scope

- Prescription clinical data, order ownership, and verification approval.
- Inventory master data and inventory adjustment (unless paired with an inventory event).
- External fulfillment execution after handoff (tracked, not owned).
- Determining clinical eligibility (manages physical staging and location assignment).

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Route to local dispensing | `Verification.PreVerification2Complete` is received and local dispense is configured/required | `SendToLocalDispensing` executes | `Fulfillment.LocalDispensingSent` is emitted and the item enters local dispense |
| Route to external dispensing | `Verification.PreVerification2Complete` is received and external dispense is configured | `SendToExternalDispensing` executes | `Fulfillment.ExternalDispensingSent` is emitted and the request is routed to central/external fulfillment |
| Assign bin | An item is ready for grouping, staging, pickup, or shipment | `AssignBin` executes | `Fulfillment.BinAssigned` is emitted with the assigned location |
| Check in dispense | A dispensed item is received | `CheckInDispense` executes | `Fulfillment.DispenseCheckedIn` is emitted and the item moves to the next fulfillment state |
| Signal dispense complete | Local dispense and check-in are complete | Check-in finishes | Local dispense complete is signaled to Verification for final verification |
| Print label | `Verification.RxReleased` is received | `PrintLabel` executes | `Fulfillment.LabelPrinted` is emitted for the vial label or required document |
| Complete fulfillment | All items reach required grouping, dispense, check-in, or shipment state | `CompleteFulfillment` executes | `Fulfillment.FulfillmentComplete` is emitted to the Order domain |
| External execution tracked not owned | An item was sent to external fulfillment | Status updates arrive after handoff | The domain updates request status but does not own external execution |
| Inventory not adjusted alone | An item is dispensed | Fulfillment processes the item | Inventory is adjusted only when paired with an inventory event, not by Fulfillment alone |
| Completion gated by state | Not all items have reached required state | `CompleteFulfillment` is attempted | Fulfillment does not complete until all required states are met |
