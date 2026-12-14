# ADR 0011: Record reconciliation and replay over the ledger

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0006 decision 4 in part (the orphan job); ADR 0006 decision 6 in part
- Cites: ADR 0006 (decisions 4, 6); ADR 0007; ADR 0008; ADR 0010

## Context

With best-effort delivery as the default (ADR 0010), a record can be missing from the ledger. Completeness has to be established by comparison with the systems that hold the truth: the aggregate stores, billed model calls, and the receipts of providers such as Stripe and Resend. ADR 0006 handled one case of this with a job that found intents with no outcome.

Replay reconstitutes behavior from a log. ADR 0006 decision 6 defined three modes and treated effect results as recorded in a run journal. With a ledger that records that an event happened or was requested (ADR 0009), effect results are in the ledger only where a team defines a receipt event.

## Decision

We will run a level-triggered record reconciler. It compares the ledger with the system of record and fills or reports gaps. Watching the ledger gives low latency, and a periodic full comparison gives correctness. An intent with no outcome is found by this comparison, which replaces the orphan job of ADR 0006 decision 4.

We will have replay reconstitute state from the ledger: aggregates, consumers, and the observed state of the manifest (ADR 0007).

We will keep the exact, counterfactual, and variant modes of ADR 0006 decision 6 for decisions. They apply to effect results only where a team records them as receipt events. Where no receipt event exists, a counterfactual or variant run uses the responses of twins, and the comparison report states that limit.

We will treat a shadow factory as a variant started at the head of the ledger, with its own writer id.

We will keep leases and fencing tokens (ADR 0006 decision 6). Kubernetes leader election provides neither fencing nor exactly-once execution, which is the reason the fencing token is kept.

## Consequences

The comparison reports of ADR 0006 decision 6 carry the twin limit stated above. ADR 0006 open decisions 3 (lease store), 5 (canonicalizers), and 6 (trials per request) remain open and still apply.

## Evidence

No experiment has been run. The Kubernetes lease and audit behavior and Temporal replay come from secondary sources and vendor documentation read in a voice session. The behavior of Graft with in-flight work during a rebuild is not confirmed.

## Open questions

None are new. See ADR 0006 open decisions 3, 5, and 6.
