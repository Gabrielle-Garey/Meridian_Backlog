# ERXM-904: Prescription Pricing and Price Configuration

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Pricing
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** -

---

## Overview

This Epic establishes the Pricing Domain capability for Project Meridian: calculating the price of a prescription fill using configured formulas and product attributes, providing estimated price quotes, and managing pricing configuration (formulas, tax rules, and product-based rules).

When `Order.OrderUpdated` is received, the domain calculates the fill price (`PriceRxFill`) using quantity, day supply, brand/generic rules, and product attributes, then publishes `Pricing.RxPriced` to the Adjudication domain. Price Admins maintain pricing configuration; users may request non-committal price quotes.

This Epic does **not** own product master data, prescription clinical data, or adjudication claim response data — it references product attributes and acquisition cost for pricing decisions only.

---

## Background & Context

Pricing sits between order grouping and adjudication: it produces the calculated price that a claim is built from. Pricing rules vary by product attributes, quantity, day supply, and brand/generic status, and are governed by configurable formulas (for example, AWP minus a configured percentage). Loss pricing — where the calculated price would fall below acquisition cost — may need to trigger a response or exception.

Because prices depend on configuration that changes over time, the domain must preserve audit history when configuration is added, updated, or removed, and must not silently recalculate historical prices unless a correction workflow explicitly triggers it. Price quotes support inquiry/preview use without committing the workflow.

**High-level workflow (from sequence diagram):**

`Order.OrderUpdated` received → PriceRxFill → (optionally AddPriceConfiguration / RemovePriceConfiguration / UpdatePriceConfiguration) → PriceQuote → publish `Pricing.RxPriced` to Adjudication.

---

## Business Objectives

- Calculate accurate fill prices using configured formulas and product attributes.
- Support flexible, auditable pricing configuration by product attribute, tax, and default formula rules.
- Provide estimated price quotes without committing a transaction.
- Detect and respond to loss pricing conditions.
- Preserve pricing audit history and avoid unintended historical recalculation.

---

## Functional Scope

### Capabilities In Scope (Commands)

1. **`PriceRxFill`** — Calculate price using configured formulas, product attributes, quantity, day supply, and brand/generic rules.
2. **`AddPriceConfiguration`** — Create pricing formulas, tax rules, and product-based pricing rules.
3. **`RemovePriceConfiguration`** — Deactivate pricing configuration no longer valid for use.
4. **`UpdatePriceConfiguration`** — Update formulas, default rules, thresholds, or product attribute rules.
5. **`PriceQuote`** — Calculate an estimated price for inquiry or preview purposes.

### Core Functional Behavior

On receipt of `Order.OrderUpdated`:

1. Calculate the fill price (`PriceRxFill`) using active configuration, product attributes, quantity, day supply, and brand/generic rules.
2. Evaluate loss pricing; trigger a response or exception when the calculated price falls below configured thresholds.
3. Publish `Pricing.RxPriced` to the Adjudication domain.

Configuration management (`Add`/`Update`/`Remove`) is performed by a Price Admin and preserves audit history. `PriceQuote` returns an estimated price using current configuration without creating a final transaction.

### Events (Outcomes)

- `Pricing.RxPriced`, `Pricing.PriceConfigurationAdded`, `Pricing.PriceConfigurationRemoved`, `Pricing.PriceConfigurationUpdated`, `Pricing.PriceQuoted`.

### Aggregates Owned

- `Price`, `PriceConfiguration`, `PriceQuote`.

---

## Technical Considerations

- Pricing consumes `Order.OrderUpdated` and references product data, product catalog, and acquisition cost feeds — none of which it owns.
- The default pricing formula may use AWP minus a configured percentage with brand/generic rules; formulas must be configurable per product attributes.
- Loss pricing detection compares the calculated price against acquisition cost / thresholds and may emit an exception.
- `PriceConfiguration` must retain effective dates, change reason, status, and full audit history; `RemovePriceConfiguration` deactivates rather than deletes.
- Historical prices are not recalculated unless a correction workflow explicitly triggers it.
- `Pricing.RxPriced` is the contract consumed by the Adjudication domain and patient responsibility calculation.

---

## Out of Scope

- Product master data, prescription clinical data, and adjudication claim response data.
- Source product attribute and acquisition cost feed ownership (referenced only).
- Committing adjudication, order, or payment state.
- Recalculating historical prices outside an explicit correction workflow.

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Price a fill | `Order.OrderUpdated` is received | `PriceRxFill` executes | The fill price is calculated and `Pricing.RxPriced` is published to Adjudication |
| Pricing varies by attributes | A prescription with specific quantity, day supply, and brand/generic status | `PriceRxFill` executes | The calculated price reflects quantity, day supply, brand/generic, and product attribute rules |
| Default formula | A product has no override configuration | `PriceRxFill` executes | The default formula (e.g., AWP minus configured percentage) is applied |
| Loss pricing response | The calculated price falls below the configured threshold | `PriceRxFill` evaluates loss pricing | A loss pricing response or exception is triggered |
| Add configuration | A Price Admin needs a new pricing rule | `AddPriceConfiguration` executes | `Pricing.PriceConfigurationAdded` is emitted with effective dates and audit history |
| Update configuration | A Price Admin changes a pricing rule | `UpdatePriceConfiguration` executes | `Pricing.PriceConfigurationUpdated` is emitted and audit history is preserved |
| Remove configuration | A pricing rule is obsolete | `RemovePriceConfiguration` executes | The rule is deactivated (not deleted), audit history is preserved, and `Pricing.PriceConfigurationRemoved` is emitted |
| Price quote | A user requests an estimated price | `PriceQuote` executes | `Pricing.PriceQuoted` is returned using current configuration without creating a final transaction |
| No historical recalculation | Configuration changes after a prior price was calculated | Normal processing occurs | Historical prices are not recalculated unless a correction workflow explicitly triggers it |
| No commitment of downstream state | A price is calculated | `PriceRxFill` completes | No adjudication, order, or payment state is committed by the Pricing domain |
