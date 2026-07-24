# ERXM-901: Prescription Intake, Validation, and Promise Time

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Rx Intake
**Status:** To Do
**Reporter:** - 
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** - 
---

## Overview

This Epic establishes the Rx Domain capability for Project Meridian: receiving inbound prescriptions, validating them against required reference data, and calculating a promise time before the prescription is released for downstream processing.

When a prescription is received (via NCPDP fields containing patient, provider, SIG, pharmacy, notes, and product data), the system must validate the prescriber, patient, pharmacy, product, fill dates, and SIG. When validation succeeds, a promise time is calculated and an `Rx.RxValidated` event is published to the Order domain. When validation fails, the failure is recorded as a `ValidationException` and routed to exception handling.

This Epic owns the intake and validation decision. It does **not** own patient, prescriber, pharmacy, or product master data — those are referenced from their owning domains.

---

## Background & Context

Prescriptions enter the pharmacy workflow from multiple upstream sources (Surescripts, Vela, eReferral) and must be validated before any order, pricing, adjudication, or fulfillment work can begin. Incomplete or invalid intake data must not be allowed to silently progress; it must be captured, explained, and routed for correction.

The Rx Domain acts as the front door of the workflow. Every downstream context (Order, Pricing, Verification, Fulfillment) depends on a trustworthy `Rx.RxValidated` event and an accurate promise time. A defect at this stage cascades through the entire fill lifecycle, so validation must be deterministic and every failure must be traceable.

**High-level workflow (from sequence diagram):**

Rx received → ValidateFulfillment → PharmacyValidation → PatientMatch → PrescriberMatch (Lexis Nexis first, prescriber secondary if not found) → PharmacyProductMatch → SIGValidation → Fill date validation → if passed: CreatePromiseTime and publish `Rx.RxValidated`; if failed: RejectRxValidation.

---

## Business Objectives

- Ensure every prescription is validated against patient, prescriber, pharmacy, product, fill date, and SIG rules before downstream processing.
- Guarantee that invalid intake data is captured as a structured exception rather than silently progressing.
- Provide an accurate promise time so downstream domains and patients have reliable ready-time expectations.
- Preserve clear domain boundaries — reference master data, do not own or repair it.
- Emit a reliable `Rx.RxValidated` event as the trusted trigger for the Order domain.

---

## Functional Scope

### Capabilities In Scope (Commands)

The Rx Domain must support:

1. **`ValidateRx`** — Validate prescriber, patient, pharmacy, product, fill dates, and SIG for an inbound prescription.
2. **`RejectRxValidation`** — Record validation failure reasons and route the prescription to exception handling.
3. **`CreatePromiseTime`** — Calculate when the prescription can be ready based on patient, product, provider, pharmacy, day, time, delivery type, and fulfillment path.

### Core Functional Behavior

When a prescription is received:

1. Validate the pharmacy (`PharmacyValidation`).
2. Match the patient to an existing or new patient record (`PatientMatch`).
3. Match the prescriber — attempt Lexis Nexis first; if not found, perform a secondary prescriber match.
4. Match the product to the pharmacy catalog (`PharmacyProductMatch`).
5. Validate the SIG.
6. Validate fill dates against written date, earliest fill date, and expiration date.
7. If all validations pass → calculate promise time (`CreatePromiseTime`), emit `Rx.PromiseTimeCreated`, and publish `Rx.RxValidated` to the Order domain.
8. If any validation fails → create a `ValidationException` (`Rx.RxNotValidated`) and route to exception handling; a pharmacy user corrects intake data when manual intervention is required.

### Events (Outcomes)

- `Rx.RxValidated` — intake passed validation and is ready for downstream processing.
- `Rx.RxNotValidated` — intake failed validation and requires correction or exception handling.
- `Rx.PromiseTimeCreated` — promise time was calculated for the prescription.

### Aggregates Owned

- `Rx` — prescription record (status, written date, earliest fill date, expiration date, SIG, product, patient reference, prescriber reference, pharmacy reference).
- `ValidationException` — failure reason, affected validation rule, source system, resolution status.
- `PromiseTime` — target ready time, calculation inputs, delivery type, fulfillment route, status.

---

## Technical Considerations

- Intake is received via upstream integrations (Surescripts, Vela, eReferral) delivering NCPDP fields.
- Prescriber matching requires a two-tier lookup: Lexis Nexis primary, prescriber secondary fallback.
- Patient, prescriber, pharmacy, and product data are **referenced** from their owning domains/databases (patient database, pharmacy configuration, product data) — the Rx Domain must not persist or mutate that master data.
- Promise time calculation consumes fulfillment capacity and delivery type; the calculation must be re-runnable when inputs change (see Order domain `UpdatePromiseTime`).
- Validation exceptions must carry enough context (failure reason, affected rule, source system) for a pharmacy user to correct and resubmit.
- `Rx.RxValidated` is the contract consumed by the Order domain and CPS integration — its payload must be stable.

---

## Out of Scope

- Ownership or repair of patient, prescriber, pharmacy, or product master data (referenced only).
- Order creation, grouping, pricing, adjudication, verification, or fulfillment logic (downstream domains).
- Resolution of external data defects (recorded as exceptions and routed, not fixed here).
- Fulfillment capacity or inventory truth ownership.

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Successful validation | A prescription is received with complete NCPDP intake data | `ValidateRx` completes all checks successfully | `Rx.RxValidated` is published and the prescription is available to the Order domain |
| Pharmacy validation | A prescription is received | `ValidateRx` performs pharmacy validation | The pharmacy is confirmed valid before processing continues |
| Patient match | A prescription is received | `ValidateRx` performs patient match | The patient is matched to an existing or new patient record |
| Prescriber match via Lexis Nexis | A prescriber exists in Lexis Nexis | Prescriber match is performed | The prescriber is validated from Lexis Nexis |
| Prescriber secondary match | A prescriber is not found in Lexis Nexis | Prescriber match is performed | A secondary prescriber match is attempted |
| Product match | A prescription is received | `ValidateRx` performs product match | The product is matched to the pharmacy catalog |
| SIG validation | A prescription is received | `ValidateRx` validates the SIG | SIG requirements are confirmed valid |
| Fill date validation | A prescription is received | `ValidateRx` validates fill dates | Written date, earliest fill date, and expiration date are confirmed valid |
| Validation failure creates exception | Intake data is missing or invalid | `ValidateRx` fails | `Rx.RxNotValidated` is recorded as a `ValidationException` and routed to exception handling |
| Promise time created on success | Validation has passed | `CreatePromiseTime` executes | `Rx.PromiseTimeCreated` is recorded using patient, product, provider, pharmacy, day, time, delivery type, and fulfillment path |
| No downstream progression on failure | A validation exception exists | Processing continues | No `Rx.RxValidated` event is published for the failed prescription |
| Master data referenced only | A prescription references patient, prescriber, pharmacy, or product data | Validation runs | The Rx Domain references but does not modify master data in the owning domains |
| Exception correction | A validation exception is routed to a pharmacy user | The user corrects the intake data | The prescription can be re-validated |
