# Epic: Fulfillment Execution and Dispensing Coordination

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Fulfillment
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

Once a prescription has cleared pre-verification, the physical work of dispensing, staging, labeling, and completing fulfillment must be coordinated across local and external/central fill paths. The Fulfillment domain owns fulfillment execution and central fill information for Project Meridian. It is triggered by `Verification.PreVerification2Complete`, routes work to the correct dispensing path, and publishes `Fulfillment.FulfillmentComplete` back to the Order domain.

---

## Problem Statement

Fulfilling a prescription involves multiple physical and routing steps — sending items to local or external dispensing, assigning bins, printing labels, checking in dispensed items, and confirming completion — and these must stay coordinated with verification and order state. Without a domain that owns fulfillment execution, routing decisions between local and central fill are inconsistent, items are staged and checked in without a reliable status trail, labels are produced ad hoc, and there is no clear definition of when all required fulfillment work is complete. Handoffs to external fulfillment providers lose visibility once the item leaves, and inventory effects of dispensing are not consistently coordinated.

---

## Acceptance Criteria

The Fulfillment domain will:

- Route prescription items to local dispensing when local dispense is required or configured (`Fulfillment.LocalDispensingSent`)
- Route prescription items to central or external fulfillment when configured by product, site, or fulfillment rules (`Fulfillment.ExternalDispensingSent`)
- Assign a bin or holding location when an item is ready for grouping, staging, pickup, or shipment (`Fulfillment.BinAssigned`)
- Print labels or required fulfillment documents when a vial or artifact must be labeled (`Fulfillment.LabelPrinted`)
- Record check-in/receipt of dispensed items, moving them to the ready or next fulfillment state (`Fulfillment.DispenseCheckedIn`)
- Confirm fulfillment completion only when all items reach the required grouping, dispense, check-in, or shipment state, and publish `Fulfillment.FulfillmentComplete` to the Order domain
- Track external fulfillment requests and status updates after handoff without owning external execution
- Coordinate inventory effects through paired inventory events rather than owning inventory master data

---

## Success Criteria

**Objective:** Coordinate all physical fulfillment work with a reliable status trail so orders complete only when fulfillment is truly done.

- Items are routed to the correct local or external path per configuration
- Every staging, labeling, and check-in step produces a trackable status update
- `Fulfillment.FulfillmentComplete` is published only when all required states are reached
- External handoffs retain request and status visibility

---

## Market Conditions

Coordinated fulfillment across local and central fill is essential to modern pharmacy operations and is directly applicable to retail, mail order, and specialty customers. Reliable routing, staging, and completion tracking is a broadly reusable operational capability.

---

## Risks

If not addressed, fulfillment routing and staging will remain inconsistent, items will move without a reliable status trail, external handoffs will lose visibility, and orders may complete before fulfillment is truly finished — causing misplaced items, shipment errors, and inaccurate downstream status.

---

## Impact

**Customer Impact:** All pharmacy customers depend on coordinated fulfillment; gaps drive lost items, rework, and operational delays.

**Patient Impact:** Patients may experience delayed or misrouted prescriptions when fulfillment steps are not reliably tracked.

**Safety/Security Impact:** Incorrect labeling, bin assignment, or check-in can lead to the wrong medication reaching a patient; status controls mitigate this.

**Financial Impact:** Not yet quantified; reduced misfills and rework lower operational cost.

**Regulatory Impact:** Labeling and dispensing records must be accurate and auditable.

---

## Cost/Benefit Analysis

To be completed. Include estimated work hours for dispensing routing, bin assignment, labeling, check-in, and completion, and anticipated benefits from reduced misfills and improved fulfillment throughput.

---
