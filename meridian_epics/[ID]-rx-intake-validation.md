# Epic: Prescription Intake, Validation, and Promise Time

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Rx Intake
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

Prescriptions enter Project Meridian's pharmacy workflow from multiple upstream channels — Surescripts, Vela, and eReferral — carrying NCPDP fields for patient, provider, SIG, pharmacy, notes, and product. The Rx domain is the front door of the workflow: downstream services (Order, Pricing, Adjudication, Verification, Fulfillment) dependd on a signal that an incoming prescription has been checked against the required reference data. This Epic exists to establish that intake and validation capability, and to produce a reliable promise time for the fill.

---

## Problem Statement

Inbound prescriptions arrive with data that may be incomplete, mismatched, or inconsistent with patient, prescriber, pharmacy, and product records. The system needs a consistent gate that confirms a prescription is complete and correct before order, pricing, adjudication, verification, and fulfillment work begins. Invalid intake data that progresses without validation allows defects to cascade through the entire fill lifecycle, surfacing far downstream where they are expensive to diagnose and correct. The system needs to capture every validation failure as a structured, explainable exception, and route it for correction rather than letting it advance. It also needs to give patients ready-time expectations grounded in a calculated, input-driven promise time.

---

## Acceptance Criteria

When a prescription is received, the system will:

- Validate the pharmacy before processing continues
- Match the patient to an existing or new patient record
- Match the prescriber against 3rd party sources (lexis nexis)
- Match the product against the pharmacy catalog
- Validate the SIG against SIG requirements
- Validate fill dates against written date, earliest fill date, and expiration date
- Publish `Rx.RxValidated` when all validations pass, making the prescription available to the Order domain
- Record `Rx.RxNotValidated` as a structured validation exception and route it to exception handling when any validation fails
- Withhold the `Rx.RxValidated` event for any prescription that failed validation
- Calculate and record a promise time (`Rx.PromiseTimeCreated`) using patient, product, provider, pharmacy, day, time, delivery type, and fulfillment path
- Reference — but never modify — patient, prescriber, pharmacy, and product master data owned by other domains

---

## Success Criteria

**Objective:** Ensure every prescription entering the workflow is trustworthy and every failure is traceable, so downstream domains can rely on a single validated intake signal.

- Every prescription is validated against patient, prescriber, pharmacy, product, fill date, and SIG rules before any downstream processing occurs
- 100% of validation failures are captured as structured, resolvable exceptions rather than progressing silently
- Downstream domains consume a stable `Rx.RxValidated` contract without requiring re-validation
- Promise times reflect actual calculation inputs and are available at intake

---

## Market Conditions

Reliable prescription intake and validation is foundational for any pharmacy operating model — retail, mail order, digital, and specialty. A deterministic validation gate with traceable exception handling is broadly reusable across McKesson pharmacy customers and is a prerequisite capability for the rest of the Meridian workflow.

---

## Risks

If not addressed, invalid or incomplete prescriptions will continue to progress through the workflow undetected, causing defects to surface downstream in pricing, adjudication, verification, and fulfillment. Failures will be handled inconsistently, prescriber identity will remain unreliable, and patients will receive ready-time expectations that are not grounded in real calculation inputs — driving rework, delays, and reduced trust in the system of record.

---

## Impact

**Customer Impact:** All pharmacy customers depend on validated intake; without it, every customer inherits downstream defects and manual rework caused by bad data entering the workflow.

**Patient Impact:** Patients may experience delayed fills, inaccurate promise times, and errors that originate from unvalidated prescription data.

**Safety/Security Impact:** Unvalidated prescriber, patient, product, or SIG data progressing downstream introduces clinical and dispensing safety risk.

**Financial Impact:** Not yet quantified; expected to reduce downstream rework and exception-handling cost.

**Regulatory Impact:** Prescriber and fill-date validation support compliance obligations around who may prescribe and when a prescription may be filled.

---

## Cost/Benefit Analysis

To be completed. Include estimated work hours for the intake, validation, and promise-time capability and anticipated benefits to McKesson and/or its customers, including reduced downstream defect rates and exception-handling effort.

---
