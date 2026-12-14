# ADR 0010: Logging contract, log groups, and delivery

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0006 decision 8 in part (the two paths and the per-log transports); ADR 0006 decision 4 in part
- Cites: ADR 0006 (decisions 4, 8); ADR 0008

## Context

Application code should keep its logging contract small: Effect logging, with the system capturing logs, metrics, and governance records. ADR 0006 split delivery into an observational path through the logger and a governed path through `Router.emit` that waits for an acknowledgment. Two paths with different guarantees make it easy to log a governance fact on the wrong one, and a logger that blocks cannot also be a logger that cannot fail the caller.

Effect's `Logger.make` is synchronous and cannot fail the caller, annotations are read from the fiber, and `Logger.layer` replaces the logger set unless `mergeWithExisting` is set. Details are in `reference/effect-logger-loglayer-findings.md`.

## Decision

We will have application code use Effect logging only: `Effect.log*`, `Effect.annotateLogs`, `Effect.withLogSpan`, and Effect `Metric`. It holds no handle to a log, sink, or transport.

We will name where records go with log groups. A group is set by annotation at a function or service boundary and inherited by every log inside it. `Governance.group(name)` adds the annotation `forge.group` and opens a span. Logs outside any group belong to the group `app`. A group's level comes from configuration, such as a `FORGE_GROUPS` setting of `audit:info,claims:debug`.

We will install one router logger as a layer with `mergeWithExisting: true`. It reads the group from the fiber's annotations, applies the processors in order (redaction of PHI-classified values, then validation against the group's schema), and hands the record to each transport the group names. A record that fails validation is dropped and counted. Transports write through queues drained by background fibers, so the logger never blocks. A record id is assigned synchronously when the log call runs, and a flush retry reuses it.

We will give a transport an id, an effectful write, an optional schema, and a retention declaration (ADR 0012). `Transport.ledger` appends a group's records to the ledger and replaces the per-log EventLog transports of ADR 0006.

We will have one path. `Router.emit` and the two-path distinction are removed. Governance decisions are published into groups like any other record, a gate that denies or defers publishes that decision as a record, and governance does not block logging.

We will declare delivery per group. The default is `best-effort`: records are appended in batches with retry, and completeness is checked by reconciliation (ADR 0011). A group whose records are the only evidence of an action, such as reads of protected data, declares `acknowledged`. The operation waits for the append acknowledgment, expressed as a gate whose dependency is the ledger service, so the logger itself never blocks. Two-phase recording (a `DecisionRecorded` record before the operation) applies only in an `acknowledged` group.

```ts
groups: {
  app:   { transports: ["console", "otlp"], delivery: "best-effort" },
  audit: { transports: ["ledger", "otlp"], delivery: "best-effort", reconcile: Reconcile.against(AggregateEvents) },
  phi:   { transports: ["ledger"], delivery: "acknowledged" },
}
```

We will export logs, metrics, and traces through Effect's `Otlp.layer`, which the router does not replace. Governance signals are Effect Metrics. Effect's OTLP logger reads annotations from the fiber, so router processors cannot redact before it, and PHI must not enter annotations, messages, or span attributes. `Governance.annotate` accepts only values whose schema carries no PHI classification.

## Consequences

The build fails on a log group that names an undeclared transport, on a group routed to the ledger with no schema, on a group routed to the ledger with no `delivery` declaration for a protected-data class, and on a PHI-classified field passed to a log call, a log annotation, or a span attribute. ADR 0006 decision 4 no longer applies by default: `DecisionRecorded` is a record type that precedes an operation only in an `acknowledged` group.

## Evidence

No experiment has been run. The Effect `Logger` and OTLP behavior is taken from documentation and source reading recorded in `reference/effect-logger-loglayer-findings.md`. Not confirmed against `effect@4.1.7`: whether reading `CurrentLogAnnotations` from `options.fiber` is stable public API, whether the runtime reads `CurrentLoggers` on every log call, and whether Effect's OTLP logger output can be filtered or redacted before export. The LogLayer plugin hooks beyond `onBeforeDataOut`, its transport interface, and its handling of logs with no group are not confirmed. `Transport.ledger` and the group `delivery` setting are proposals and have not been compiled.

## Open questions

1. How PHI is kept out of OTLP: source-side typing and build checks only, or a custom OTLP transport that exports processed records (ADR 0006 open decision 8).
2. Whether a custom router is needed at all, or whether Effect's logger set with `Logger.batched` per transport is enough, or whether LogLayer is used behind a transport (ADR 0006 open decision 9).
3. The delivery setting of the group that carries `GuardEvaluated` (ADR 0002 decision 10).
