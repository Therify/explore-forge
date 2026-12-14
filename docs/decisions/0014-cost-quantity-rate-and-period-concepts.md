# ADR 0014: Cost, money, quantity, rate, and period are separate concepts

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0005 decision 4 in part (token spend as a cost record)
- Cites: ADR 0001 (model fields); ADR 0005 (decisions 3, 4); ADR 0013

## Context

Measures and objectives read quantities, costs, and periods, and a bare integer for any of them gives no guarantee about unit or currency. Stripe expresses amounts in the smallest unit of a currency and uses a decimal string with at most 12 decimal places for sub-unit prices. FOCUS defines billing and charge periods with an inclusive start and an exclusive end. FHIR defines a Period with an inclusive start that may be missing, an end that is inclusive at its stated precision, and a missing end that means ongoing.

Tokens and dollars are different things, and a budget in one is not a budget in the other. Rounding and billing increments are billing rules that providers define, separate from how an amount is represented.

## Decision

We will define each concept as a branded schema type that supplies its own `Reducer` and `Order`. No shared supertype for cost, quantity, and duration exists.

| Concept | Representation | Notes |
|---|---|---|
| `CurrencyCode` | ISO 4217 code, branded | An exponent table (minor-unit digits per currency) sits beside it. |
| `Money<C>` | `bigint` in minor units | The amount a provider charges or pays. Matches the shape of the Stripe `amount` parameter. |
| `Cost<C>` | `BigDecimal` in minor units, scale at most 12 | Accrued and priced spend, including amounts below one minor unit. Matches the shape of the Stripe `unit_amount_decimal` field. The currency is part of the type, and arithmetic across currencies is a compile error. Conversion is explicit and records its rate. |
| `Unit` | branded id with a kind, `counted` or `measured` | A registry. Initial entries: `token.input`, `token.output`, `token.cacheWrite`, `token.cacheRead`. |
| `Quantity<U>` | `BigDecimal` amount, unit in the type | Counted units decode integers only. |
| `Rate<U, C>` | `Cost<C>` for one unit | `Rate.apply` multiplies a quantity by the unit cost and is exact. A rate carries an effective `Period` and a version identity. |
| `Period` | half-open instants, `Bounded` or `Ongoing` | Start inclusive, end exclusive. A start is required. |

We will keep tokens and dollars separate. `Quantity<U>` and `Cost<C>` are distinct nominal types, and neither is assignable to the other. The only crossing is `Rate.apply`.

We will store a usage record as the quantity consumed, and a priced record as the rate identity, the rate version, and the resulting cost. Replaying recorded quantities under a different rate version is a counterfactual run (ADR 0011). ADR 0005 decision 4's statement that model token spend is a cost record whose pricing unit is tokens is refined accordingly.

We will keep rounding and billing increments out of every representation. They are billing rules that apply after `Rate.apply` where a provider defines them. The concepts define no conversion from `Cost` to `Money`.

We will store a rate as the cost of one unit, as a decimal. Multiplication by a decimal is exact, and division by a number that is not a power of ten does not occur in `Rate.apply`.

We will use `Period` as the internal convention and convert at the boundary. The FOCUS codec is the identity. The FHIR codec fails on a missing start, maps a missing end to `Ongoing`, and converts an inclusive end to an exclusive instant. FHIR's invariant compares `start.lowBoundary()` with `end.highBoundary()`.

We will keep the objective windows of ADR 0005 decision 3, `o.rolling(duration)` and `o.calendar(unit, { timeZone })`. `Period` resolves a calendar window to concrete bounds. Retention floors and policy-version validity (ADR 0012, ADR 0006 decision 10) are periods.

## Consequences

`Cost`, `Quantity`, and `Period` are schema types that a model field may use (ADR 0001), and no conflict was found. ADR 0013's cost measures read `Cost` results.

## Evidence

No experiment has been run. Sources read on 2026-12-06: the Stripe currencies page and Price object; the AWS Budgets Budget object; Cloudflare Spend Management and AI Gateway spend limits; the FOCUS specification for versions 1.0 to 1.4 (period bounds and the ConsumedQuantity, ConsumedUnit, PricingQuantity, and PricingUnit columns); the FHIR datatypes page for `Period`; the Effect `BigDecimal` documentation. Anthropic usage fields (input, output, cache creation input, and cache read input tokens) were read as represented in third-party SDK type definitions, and first-party API documentation was not read.

Not confirmed: whether `BigDecimal` equality and hashing normalize scale in Effect v4 (the v3 source normalizes before hashing); the FHIRPath definitions of `lowBoundary()` and `highBoundary()`; Stripe's zero-decimal and three-decimal currency lists; provider billing increments. The `Cost`, `Quantity`, `Rate`, `Period`, and `Unit` signatures are proposals.

## Open questions

1. Whether a token budget may span models. Tokenizers differ by model, so the `Unit` may need a model qualifier, or token budgets may be valid only within one model.
2. How the FHIR codec treats a missing start (fail, or an unknown-start variant), how it resolves offset-less date-times (the stack's declared time zone, or a required offset), and the exact conversion of an inclusive partial-precision end to an exclusive instant.
3. Whether the scale cap of 12 on `Cost`, aligned with Stripe's `unit_amount_decimal`, is adopted.
4. The source of rates: provider price lists, FOCUS `ListCost` from past bills, or contract rates (ADR 0005 open decision 5), and how a rate's effective period and version identity are recorded on the priced record.
5. Where the currency exponent table and Stripe's special cases live: a Kit concepts module or a provider adapter.
