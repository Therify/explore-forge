# ADR 0009: Audit, budget, and the run journal are ledger consumers

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0006 decision 2 in part (the three separate logs)
- Cites: ADR 0003 (decisions 4, 7); ADR 0006 (decision 2, open decision 1); ADR 0008

## Context

ADR 0006 gave audit, budget, and the run journal a log each. With one ledger (ADR 0008) these become views over it. A view needs a position it has read to, a way to be rebuilt, and a rule about what it may do, because a view that performs effects turns replay into a source of duplicate side effects.

ADR 0003 decision 7 rejects projections as domain read models built from events. A view of the ledger is infrastructure and a different thing.

## Decision

We will make audit, budget, and the run journal read-only consumers of the ledger. Each filters by record type and keeps its own checkpoint. A consumer is rebuilt by replaying the ledger from position zero.

We will deliver records to consumers at least once. Handlers are idempotent, keyed by global position. Checkpoint and output are written in one transaction as an opt-in for a consumer whose output store can join the transaction.

We will not run side effects inside a consumer. They run as workflow steps, and a consumer at most issues the command that starts one.

We will keep the ledger to records that an event happened or was requested. A receipt, such as an order delivered, an email sent, or a payment confirmed, is a separate event that a team chooses to define, for example from a provider webhook. A missing receipt is found by the record reconciler (ADR 0011).

We will let a team that wants its workflows split into several views declare more consumers, and not more logs.

We will call this construct a ledger consumer and use that term for the infrastructure sense. A ledger consumer is not published as a query.

```ts
export const AuditConsumer = Kit.ledgerConsumer("audit", {
  records: [DecisionRecorded, GuardEvaluated, OutcomeRecorded, AttemptRecorded],
  handler: writeAuditIndex, // idempotent, keyed by global position
})
```

## Consequences

ADR 0006 open decision 1, whether the run journal stays separate from the audit log, is answered: it is a consumer. The build fails on a ledger consumer with no checkpoint and on a ledger consumer that declares an effect. ADR 0003 decision 4 says durable events are delivered through the outbox pattern adapter. Delivery can be a ledger consumer, and whether the outbox remains for stores that share a backend is open. ADR 0003 open decision 3, the delivery transport, is unchanged.

## Evidence

No experiment has been run. The checkpointing and at-least-once behavior is taken from secondary descriptions of Spark checkpointing. `Kit.ledgerConsumer` is a proposal and has not been compiled.

## Open questions

1. Whether "ledger consumer" is the name for the infrastructure read-only view of the ledger.
2. Whether the outbox of ADR 0003 decision 4 remains for aggregates whose store shares a backend with the ledger.
