# Epic: Clinical Verification, DUR, Edits, and Release

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Verification
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

Before a prescription can be dispensed and released to a patient, it must pass drug utilization review and the pharmacy's configured verification steps, and any edits made along the way must re-trigger the dependent workflow. The Verification domain owns DUR screening, pre-verification steps, final pharmacist verification, prescription edits, release, and undispense. It is triggered by `Adjudication.RxAdjudicated` and `Pricing.RxPriced` and coordinates release into fulfillment and the patient pickup or shipment workflow.

---

## Problem Statement

Clinical safety checks and verification approvals are the last line of defense before a prescription reaches a patient. The domain needs to sequence DUR screening, first and second pre-verification, and final pharmacist verification so that each step completes in the required order for every prescription. When a prescription is edited mid-workflow, the domain needs to re-trigger pricing, adjudication, and the verification steps that depend on the changed data so that no approval is based on stale information. It also needs to release a prescription only after its required verification conditions are met, and to reverse a dispense and coordinate the resulting inventory and workflow corrections when work must be undone.

---

## Acceptance Criteria

The Verification domain will:

- Call the designated DUR service (Shield) and record the DUR outcome for the prescription (`Verification.DURComplete`)
- Perform first pre-verification as a data validation step (`Verification.PreVerification1Complete`)
- Perform second pre-verification only when workflow configuration requires it (`Verification.PreVerification2Complete`)
- Record final pharmacist verification after required dispense or workflow steps are complete (`Verification.FinalVerificationCompleted`)
- Re-trigger pricing, adjudication, and the required verification steps when a prescription is edited (`Verification.RxEdited`)
- Release a prescription for sale, pickup, shipment, or the next operational step only after required verification conditions are satisfied, by user or system trigger (`Verification.RxReleased`)
- Reverse a dispensed prescription and trigger inventory or workflow corrections when required (`Verification.RxUndispensed`)
- Retrieve DUR results from Shield rather than owning DUR clinical data, and coordinate — not perform — dispensing and inventory adjustments

---

## Success Criteria

**Objective:** Ensure no prescription reaches a patient without required clinical review and verification, and that edits and reversals are handled safely and consistently.

- DUR and configured verification steps are completed in the correct sequence for every prescription
- Edits deterministically re-trigger the dependent pricing, adjudication, and verification steps
- Release occurs only when all required approval conditions are met
- Undispense reliably triggers inventory and workflow corrections

---

## Market Conditions

Clinical verification and DUR are mandatory across all pharmacy markets. A configurable verification workflow with reliable edit-reprocessing and release controls is broadly reusable across retail, mail order, and specialty customers and is central to safe dispensing.

---

## Risks

If not addressed, prescriptions could be released without complete clinical review, edits could bypass required re-verification, and dispense reversals could leave inventory and workflow state inconsistent — creating direct patient-safety risk, compliance exposure, and operational errors.

---

## Impact

**Customer Impact:** All pharmacy customers depend on consistent verification; gaps create safety incidents and manual rework.

**Patient Impact:** Patients could receive prescriptions that were not fully reviewed, or experience delays when edits and reversals are handled inconsistently.

**Safety/Security Impact:** This domain is a primary clinical-safety control; incomplete DUR or verification directly endangers patients.

**Financial Impact:** Not yet quantified; safety incidents and rework carry significant cost.

**Regulatory Impact:** Pharmacist verification and DUR are regulatory requirements; approvals and reversals must be auditable.

---