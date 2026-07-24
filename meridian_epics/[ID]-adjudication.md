# ERXM-903: Claim Adjudication, Eligibility, and Insurance Configuration

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Adjudication
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** -

---

## Overview

This Epic establishes the Adjudication Domain capability for Project Meridian: retrieving patient eligibility, submitting claims to third-party payers, recording payer responses and patient responsibility, handling adjudication failures, reversing claims, and maintaining local insurance configuration.

When `Pricing.RxPriced` is received, the domain retrieves eligibility, submits the claim (`AdjudicateRx`), and records the payer response. On success it emits `Adjudication.RxAdjudicated` to the Verification domain; on failure it records an `AdjudicationException` and routes for resolution.

This Epic does **not** own pricing configuration, insurance master data, or payer rules — it maintains only the local configuration needed for eligibility and claim routing, and records payer responses.

---

## Background & Context

Adjudication is the financial gate of the fill workflow: it determines what the payer will cover and what the patient owes. It depends on a calculated price from the Pricing domain and produces the patient responsibility figure that the Order domain needs before it can complete.

Payer responses are external and non-deterministic — claims may be rejected for coverage, eligibility, or configuration reasons. The domain must capture failures as structured exceptions for pharmacy review and support reversal when an order is cancelled or a prescription is corrected. Reversal affects only the claim transaction; it does not cancel the order or prescription.

**High-level workflow (from sequence diagram):**

`Pricing.RxPriced` received → GetPatientEligibility → ManageInsuranceConfiguration → AdjudicateRx → if succeeded: publish `Adjudication.RxAdjudicated` to Verification; if failed: HandleAdjudicationFailure and route to exception handling.

---

## Business Objectives

- Retrieve accurate pharmacy and medical benefit eligibility for each patient.
- Submit claims and record payer responses and patient responsibility reliably.
- Capture adjudication failures as structured, reviewable exceptions.
- Support claim reversal for cancellation and correction workflows without cancelling orders or prescriptions.
- Maintain accurate local insurance configuration and routing rules.

---

## Functional Scope

### Capabilities In Scope (Commands)

1. **`AdjudicateRx`** — Submit claim data and record the payer response and patient responsibility.
2. **`HandleAdjudicationFailure`** — Record failure reason and route the claim for resolution.
3. **`ReverseAdjudication`** — Send a reversal request and record the reversal result.
4. **`GetPatientEligibility`** — Retrieve pharmacy and medical benefit coverage for the patient.
5. **`ManageInsuranceConfiguration`** — Add, remove, or change insurance plan, payer, or network configuration.

### Core Functional Behavior

On receipt of `Pricing.RxPriced`:

1. Retrieve patient eligibility by pharmacy and medical benefit (`GetPatientEligibility`), emitting `Adjudication.EligibilityRetrieved`.
2. Apply insurance configuration/routing (`ManageInsuranceConfiguration`).
3. Submit the claim (`AdjudicateRx`) and store the payer response and patient responsibility.
4. On success → emit `Adjudication.RxAdjudicated` to Verification.
5. On failure → `HandleAdjudicationFailure` creates an `AdjudicationException` (`Adjudication.AdjudicationFailed`) and routes to exception handling.
6. When cancellation or correction requires it → `ReverseAdjudication` emits `Adjudication.AdjudicationReversed`.

### Events (Outcomes)

- `Adjudication.RxAdjudicated`, `Adjudication.AdjudicationFailed`, `Adjudication.AdjudicationReversed`, `Adjudication.EligibilityRetrieved`, `Adjudication.InsuranceConfigurationChanged`.

### Aggregates Owned

- `Claim`, `AdjudicationException`, `ClaimReversal`, `Eligibility`, `InsuranceConfiguration`.

---

## Technical Considerations

- Adjudication consumes `Pricing.RxPriced` as its trigger; the claim carries the calculated price and product/prescription references.
- Payer integration is external and asynchronous; failure codes returned by the payer must be mapped to actionable exception reasons.
- Reversal (`ReverseAdjudication`) is triggered by upstream cancellation (cancelled order) or corrected prescription; it affects only the claim transaction.
- Insurance configuration changes emit `Adjudication.InsuranceConfigurationChanged` and are managed by an Admin actor; payer master data and payer rules are **not** owned here.
- `Adjudication.RxAdjudicated` / `AdjudicationFailed` are consumed by Verification, CPS integration, CoverMyMeds, Order, and patient communication — payloads must be stable.

---

## Out of Scope

- Pricing configuration, insurance master data, and payer coverage rules.
- Cancelling orders or prescriptions (only the claim transaction is reversed).
- Owning or operating payer systems.
- Determining payer coverage rules (failures are recorded and routed, not resolved here).

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Retrieve eligibility | `Pricing.RxPriced` is received | `GetPatientEligibility` executes | Patient coverage and estimated responsibility are retrieved and `Adjudication.EligibilityRetrieved` is emitted |
| Successful adjudication | A priced prescription with eligibility exists | `AdjudicateRx` submits the claim and the payer approves | `Adjudication.RxAdjudicated` is emitted with payer response and patient responsibility stored |
| Adjudication failure | A claim is submitted | The payer returns a failure code | `HandleAdjudicationFailure` records an `AdjudicationException` and `Adjudication.AdjudicationFailed` is emitted for pharmacy review |
| Store payer response | A claim is adjudicated | The payer responds | The payer response and patient responsibility are stored on the `Claim` |
| Reverse claim | A previously adjudicated claim exists and cancellation/correction requires reversal | `ReverseAdjudication` executes | `Adjudication.AdjudicationReversed` is emitted and the reversal result is recorded |
| Reversal does not cancel order | A claim reversal is requested | `ReverseAdjudication` executes | Only the claim transaction is reversed; the order and prescription are not cancelled by this domain |
| Manage insurance configuration | An Admin needs to change plan/payer/network setup | `ManageInsuranceConfiguration` executes | The configuration is added/removed/updated and `Adjudication.InsuranceConfigurationChanged` is emitted |
| Eligibility by benefit type | A patient has pharmacy and medical benefits | `GetPatientEligibility` runs | Coverage is retrieved for both pharmacy and medical benefit as applicable |
| No payer rule ownership | A payer failure code is received | Failure is processed | The domain records the failure and routes it without determining or owning payer coverage rules |
| Downstream trigger to verification | Adjudication succeeds | `Adjudication.RxAdjudicated` is emitted | Verification consumes the event to begin DUR/verification |
