# ADR 0008: One ledger per stack and stage

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0006 decision 2; ADR 0006 decision 3 in part; ADR 0002 decision 10 in part
- Cites: ADR 0002 (decisions 6, 10, 11); ADR 0006 (decisions 2, 3); ADR 0007

## Context

ADR 0006 proposed three logs for audit, budget, and the run journal, each with its own partitioning, hash chain, signed head, and retention. Replay needs one canonical order across everything a factory decided and did, and three logs give three orders. Alchemy's `State` is keyed get and set, which does not fit an append-only log with ordered reads.

A durable log needs a way to reject a retried append without a shared head that every writer contends on. Aggregates already protect themselves with an expected-version check in command execution (ADR 0002), so the ledger does not need to repeat that check.

## Decision

We will keep one canonical log, the ledger, for each stack and stage. It has one total order. Audit, budget, and the run journal are consumers of it (ADR 0009).

We will make `Ledger` its own service beside Alchemy's `State`. It follows the pattern of Alchemy's state stores: a service provided by an Effect `Layer`, one store layer per backend, lazy initialization, encryption as a separate layer, and a store that provisions itself from Alchemy resources on first deploy, with CI failing when a required store is missing. Kit composes it with `Kit.ledger()` from Alchemy resources, and the stack declares it next to `state`.

We will use the local file store for development and CI only. It is not a write-through cache and does not drain to another store. A production stage that resolves to the local store fails the build. In production the named provider store is the only store. The local outbox and relay of the earlier text are removed, and durability in production is the provider store's guarantee. Consensus is an explicit configuration. The default is a single-writer store, and a consensus store, with etcd as a candidate, is an opt-in binding.

We will give the ledger four operations.

```ts
interface Ledger {
  readonly append: (input: {
    readonly writer: WriterId
    readonly sequence: number // exactly one above the writer's high-water mark
    readonly records: ReadonlyArray<LedgerRecord>
  }) => Effect.Effect<{ readonly firstPosition: Position }, LedgerError>
  readonly read: (from: Position) => Stream.Stream<Positioned<LedgerRecord>, LedgerError>
  readonly watch: (from: Position) => Stream.Stream<Positioned<LedgerRecord>, LedgerError>
  readonly checkpoint: {
    readonly get: (consumer: ConsumerName) => Effect.Effect<Position | undefined, LedgerError>
    readonly set: (consumer: ConsumerName, position: Position) => Effect.Effect<void, LedgerError>
  }
}
```

An append is keyed by writer id and writer sequence. The ledger tracks a high-water mark per writer and accepts a record only if its sequence is exactly one above the mark, so a retried append is dropped and not duplicated, and no writer compares against a shared head. This is the idempotent producer pattern of Kafka. The ledger assigns the global position at commit and may batch appends into one commit. A record carries `writer`, `sequence`, `position`, `at`, a type, a schema version, and a payload. The wall clock stamp `at` is a field of the record, recorded when the event is created. Order comes from the writer sequence and the global position. A checkpoint is stored for each named consumer beside the log and never inside it.

We will keep compare-and-swap on an aggregate's expected version in Kit's command execution. The ledger does not perform it.

We will keep `operationId` (ADR 0006 decision 3) as the identity of a logical operation, of the recorded decision, and of the effect idempotency key. The writer id and sequence deduplicate appends.

We will treat the decision log of ADR 0002 decision 10 as a record class in the ledger. Correlation by command id is unchanged, and rebuilding an aggregate's state never reads it.

## Consequences

The build fails on a production stage whose ledger resolves to the local file store, on a writer with no identity, and on a record class with no schema. ADR 0006's statement that Kit commits gain an outbox write to the control plane no longer holds. ADR 0002 decisions 6 and 11, which say that an aggregate's pattern adapter commits state and events atomically, remain in force for the aggregate, and the relation between that commit and the ledger append is open.

## Evidence

No experiment has been run. The Kafka idempotent producer and etcd batching come from secondary sources and vendor documentation read in a voice session, and the defaults quoted there are approximate. The `Ledger` interface and `Kit.ledger` are proposals and have not been compiled.

## Open questions

1. The relation between the ledger and an aggregate's store. An event-sourced pattern adapter can use the ledger as the aggregate's event store. A current-state adapter that keeps state in its own store needs the ledger append and the state commit in one transaction, or a mechanism that closes the gap between them.
2. Writer id granularity: one id per factory, or one per factory instance with an epoch that fences an older instance after failover.
