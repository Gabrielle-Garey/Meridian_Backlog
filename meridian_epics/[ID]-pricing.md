# Epic: Prescription Fill Pricing and Price Configuration

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Pricing
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

Before a claim can be adjudicated, each prescription fill must be priced using configured formulas, product attributes, and brand/generic rules. The Pricing domain owns the calculation of fill prices and the configuration that drives them, and it can return estimated price quotes without committing the full workflow. It is triggered by the `Rx.RxValidated` event and publishes `Pricing.RxPriced` to the Adjudication domain.

---

## Problem Statement

Prescription pricing depends on many interacting inputs — quantity, day supply, brand versus generic status, product attributes, tax rules, and acquisition cost — and these rules change over time. Without a domain that owns price calculation and configuration, pricing is applied inconsistently, obsolete rules cannot be retired while preserving history, and there is no reliable way to produce an estimated price for inquiry or preview without committing a transaction. Loss pricing situations, where a calculated price would fall below cost, are not consistently detected or surfaced for review, exposing the pharmacy to unmanaged margin risk.

---

## Acceptance Criteria

The Pricing domain will:

- Calculate a fill price using configured formulas, product attributes, quantity, day supply, and brand/generic rules, recording `Pricing.RxPriced`
- Apply a default pricing formula (for example, AWP minus a configured percentage) with brand/generic rules where configured
- Detect loss pricing and trigger a response or exception when a calculated price would fall below acquisition cost
- Create new price configuration for product attributes, tax, and default formula rules (`Pricing.PriceConfigurationAdded`)
- Update pricing formulas, default rules, thresholds, or product-attribute rules (`Pricing.PriceConfigurationUpdated`)
- Deactivate obsolete price configuration while preserving audit history (`Pricing.PriceConfigurationRemoved`)
- Return an estimated price for inquiry or preview using current configuration without creating a final transaction (`Pricing.PriceQuoted`)
- Reference — but never own — product master data, acquisition cost feeds, and adjudication claim responses, and not commit adjudication, order, or payment state
- Not recalculate historical prices unless explicitly triggered by a correction workflow

---

## Success Criteria

**Objective:** Produce accurate, configurable, auditable fill prices and quotes so adjudication and patient communication are reliable and margin risk is controlled.

- Fill prices reflect quantity, day supply, brand/generic status, and product attributes per active configuration
- Loss pricing conditions are consistently detected and surfaced
- Obsolete configuration can be retired without losing audit history
- Price quotes can be produced on demand without committing a transaction

---

## Market Conditions

Configurable prescription pricing with quoting is valuable to every pharmacy customer and can be tailored per market — retail, mail order, and specialty. The ability to preview prices and manage configuration with full audit history is a differentiating, broadly reusable capability.

---

## Risks

If not addressed, prices will be calculated inconsistently, obsolete rules will linger without traceability, loss-pricing situations will go undetected, and there will be no safe way to quote a price without committing a transaction — resulting in margin erosion, adjudication rejections, and reduced pricing agility.

---

## Impact

**Customer Impact:** All pharmacy customers depend on accurate, configurable pricing; inconsistent pricing drives claim rejections and manual correction.

**Patient Impact:** Patients may be quoted or charged incorrect amounts when pricing is applied inconsistently.

**Financial Impact:** Not yet quantified; loss-pricing detection and accurate configuration directly protect margin.

**Safety/Security Impact:** None identified beyond protecting configuration integrity.

**Regulatory Impact:** Tax rules and pricing records must be maintained accurately with audit history.

---

## Cost/Benefit Analysis

To be completed. Include estimated work hours for pricing calculation, configuration management, loss-pricing detection, and quoting, and anticipated benefits from protected margin and reduced pricing-related rework.

---
