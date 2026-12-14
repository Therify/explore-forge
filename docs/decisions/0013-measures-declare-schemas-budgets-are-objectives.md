# ADR 0013: Measures declare the schemas they read, and budgets are objectives

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0006 decision 2 in part (the budget log); ADR 0006 decision 5 in part (settlement per attempt); ADR 0005 decision 2 in part
- Cites: ADR 0003 (decision 8); ADR 0004 (decision 7); ADR 0005 (decisions 2, 3, open decision 1); ADR 0006 (decisions 2, 5); ADR 0008; ADR 0009; ADR 0014

## Context

A budget needs a measurement and a consequence. ADR 0006 treated a budget as a conditional-write log with reserve, settle, and release, because blocking admission requires a serialization point. ADR 0005 already defines a budget as a `require` objective on a cost metric and an indicator as a metric with a fixed set of built-in measures.

Measures that operate on named domain objects such as a budget cannot serve other uses. A measure that reads raw records and declares what it reads can serve a service-level agreement on elapsed time, a cost per unit of work, and a key performance indicator alike.

Cloudflare AI Gateway evaluates every applicable spend rule before it sends a request and calculates cost afterward. Its documentation describes no reservation step, and it states that a spending limit does not guarantee a maximum invoice amount. AWS Budgets separates the budget kind, the reset cadence, the covered period, the limit, and per-period limits.

## Decision

We will define a measure as a calculation over raw records: events, spans, and cost records. A measure declares the schemas it reads and the schema of its result, in the way an `effect/HttpApi` endpoint declares its request and success schemas. A team defines a custom measure by supplying those schemas and a calculation composed of measure primitives. The build expands each measure into code in the Alchemy build, and measures compile to sinks (ADR 0004 decision 7). A measure that serves as a key performance indicator and a measure that serves as an objective indicator are the same measure.

We will read time from the recorded `at` field of a ledger record (ADR 0008). Ordering comes from the writer sequence and the global position. A measure that joins records from different writers inherits the clock difference between them.

We will treat a budget as a `require` objective over a measure whose result is a cost. A service-level agreement on elapsed time is a `require` objective over a measure whose result is a duration. Both have the same form: indicator, threshold, window. A threshold is a `Kit.term` whose schema equals the measure's result schema. A duration measure cannot be compared with a cost term, and the build fails on a threshold whose schema differs from the indicator's result schema.

We will separate the consequence of a breach from the measurement. A breach is a ledger record. A Kit `policy` (ADR 0003 decision 8) reacts to the record with a command, for example a notification. Key performance indicator views are ledger consumers (ADR 0009).

We will make blocking admission an optional gate in Governance. The gate reads the current value of a cost measure and refuses work when a limit is reached. A reservation-based gate is stricter and adds a release command and an abandoned-reservation case. A reservation aggregate, with commands that reserve, settle, and release and an invariant that the remainder is not negative, applies only to a gate that declares reservation. `BudgetReserved`, `BudgetSettled`, and `BudgetReleased` exist as record types only in that case.

We will record per-attempt cost as a usage record and a priced cost record (ADR 0014). Per-attempt settlement events apply only when a reservation gate is declared.

We will say "error-budget method" for the objective field `budgeting`, which is the OpenSLO term, and "cost budget" for a spend limit.

## Consequences

ADR 0005 open decision 1, whether budgets need their own form beyond `require` and `prefer`, receives the answer no. ADR 0005's measure table is extended by custom measures, and `m.elapsed` and `m.sum` are proposed additions. ADR 0005's examples already use `m.count` and `m.entered`, which its measure table does not list. ADR 0006 decision 2's budget log and decision 5's `BudgetSettled` per attempt no longer apply by default.

## Evidence

No experiment has been run. The Cloudflare Spend Management and AI Gateway documentation and the AWS Budgets Budget object were read on 2026-12-06. Provider billing increments and AWS budget notification and action objects are not confirmed. `Work.measure`, `m.elapsed`, `m.sum`, and the optional gate are proposals and have not been compiled.

## Open questions

1. The admission mode of an optional blocking gate: cumulative check as in Cloudflare AI Gateway, reservation, or both.
2. The tolerance for clock difference when a measure joins records from different writers.
3. Whether custom measure calculations are limited to the expression vocabulary of ADR 0004 plus the measure primitives, and which primitives (`m.elapsed`, `m.sum`, `m.count`, `m.entered`) join the set of ADR 0005.
4. The relation between `Work.metric` and `Work.measure`.
5. Whether a breach record is an event that a context owns or consumes, as ADR 0003 decision 2 requires of a policy's trigger.
