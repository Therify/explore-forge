# ADR 0006: Governance logs, replay, and the control plane

- Status: Proposed. Superseded in part (see below)
- Date: 2026-12-06
- Deciders: Warren Sadler
- Superseded in part by: ADR 0007 (decision 1); ADR 0008 (decision 2, decision 3); ADR 0009 (decision 2); ADR 0010 (decisions 4 and 8); ADR 0011 (decisions 4 and 6); ADR 0012 (decisions 9, 10, and 12); ADR 0013 (decisions 2 and 5); ADRs 0008, 0009, 0010, and 0012 (the build errors of decision 13)
- Cites: ADR 0000; ADR 0002 (guards and decision log); ADR 0003 (published contracts); ADR 0005 (objectives, cost, twins, holdout scenarios)
- References: Effect `CircuitBreaker` (`effect/persistence`); Effect `EventLog` (`effect/eventlog`); Effect `Logger` and `unstable/observability` (OTLP); LogLayer (loglayer.dev); Graft 0.7.0 (`@graftland/graft`, docs.graft.land); RFC 9162 (Certificate Transparency 2.0); Temporal event history and replay; Kleppmann, *Designing Data-Intensive Applications* (event sourcing, derived data, the end-to-end argument) and "Questioning the Lambda Architecture"; 45 CFR 164.312(b) and 164.316(b)(2); `reference/effect-logger-loglayer-findings.md`

## Context

A Forge-defined factory is a program: stages, rules, budgets, retry schedules, and the agents and services it calls. A managed Forge factory has these requirements:

- Reproduce events: show what the factory decided and why, for any request.
- Reconstitute the factory under new conditions: replay a past request log against a changed rule, budget, breaker, retry schedule, or model.
- Run factories simultaneously: a primary and one or more variants over the same requests, for comparison, canary, auditability, and retry, with durable data and behavior so results stay consistent.
- Meet PHI audit requirements: every governed operation leaves a durable record, the record cannot be altered undetected, and access to the record is itself controlled.
- Keep the developer contract small: application code uses Effect logging, and the system captures logs, metrics, and governance records.

Naming. The stack that meets these requirements is **Forge Governance**. **Therify Policy** (`@therify/policy`) is the rule library inside it. Kit's `policy` (an event-to-commands reaction, ADR 0003 section 8) keeps its meaning in Kit; Forge documents refer to the rule, audit, budget, breaker, retention, and access stack as Governance.

Each requirement has precedent.

| Requirement | Precedent |
|---|---|
| Source of truth with derived views | Event sourcing and change data capture. Derived systems stay current by consuming the log. |
| Reconstitute under new conditions | Reprocessing: processing input data again to re-derive output. Kappa architecture replays the log from an earlier offset through the same job. |
| Replay of steps with side effects | Temporal event history. Replay re-runs workflow code and compares the commands it produces with the recorded history; a mismatch is a determinism violation. |
| Parallel and canary runs | Shadow testing. Mirrored traffic runs outside the production request path; Diffy compares a candidate with a known-good baseline. |
| Stateful and computational separation | Kubernetes: a control plane holds desired state and controllers reconcile it; workers are replaceable. |
| Tamper evidence | Transparency logs. A Merkle tree proves that a later log is a superset of an earlier one and that an entry is included. |
| No duplicate effects across retries | The end-to-end argument: a request identifier passed from the origin to the store. |
| Log routing by group to transports | LogLayer: groups name transports and a level; plugins modify data before it leaves; an OpenTelemetry transport exists. |

## Decision

### 1. Two planes

| Plane | Holds | Properties |
|---|---|---|
| Control plane | the logs (decision 2), budget ledger, breaker store, policy versions, leases, snapshots, signing, anchoring | stateful; durable; the only writer of governance state |
| Factory | stages, agents, tool and model calls | computational; stateless between executions; rehydrates from the control plane |

They are separate deployment targets in one Alchemy application (ADR 0005 decision 1). A factory worker keeps nothing that its next execution depends on. At start it loads the policy version, a snapshot, and the log tail for its partitions from the control plane. This is the same mechanism as replay (decision 6).

Services cross the boundary by publication. The control plane publishes `AuditSink`, `BudgetLedger`, `PolicyVersion`, and `BreakerStore`. A factory mount declares them as requirements. Graft provides this wiring: a mount is built while its required services are available, a changed publication rebuilds its dependents, and a withdrawn service stops its dependents first. A governed factory with no audit sink does not run; the gate's fail-closed rule holds by construction as well as by the gate.

```ts
// sketch: Graft names are from its documentation; signatures not yet checked
export const factoryV8 = Graft.mount({
  name: "factory-v8",
  requires: [AuditSink, BudgetLedger, PolicyVersion, BreakerStore],
  layer: FactoryLive,
})
```

Graft documents no durability, persistence, ordering of in-flight work during a rebuild, or behavior of remote services on disconnect. Durability stays in the logs, leases, and idempotency keys below. Graft is the wiring and lifecycle layer. Graft is 0.7.0, its API is incompatible with earlier versions, and its former `@graftland/*` packages are unmaintained.

### 2. Three logs, separate by concern

| Log | Concern | Consistency | Retention basis | Readers |
|---|---|---|---|---|
| Audit | who did what, under which rules, with what outcome | durable append; observational | 45 CFR 164.316(b)(2)(i) floor | auditor, compliance officer |
| Budget | reserve, settle, release against a limit | conditional write: a reservation is admitted only if the remaining limit allows it, serialized per budget scope | finance and contract terms | finance, operator |
| Run journal | inputs, decisions, effect results for replay | durable append; large | replay window | operator, replay |

Audit and budget do not share a stream, group, or projection. Each log has its own partitioning, hash chain, signed head, retention, and access commands. A single writer per partition holds in all three. Logs link only by `operationId`.

The budget log is not a view of the audit log. A reservation requires a check against current state before it is written; an audit entry does not.

All log entries carry a schema version, `operationId`, partition key, actor, and factory manifest hash. Payloads hold identifiers and references. PHI is stored by vault reference and appears in no entry and no breaker key.

```ts
// sketch: signatures follow the EventLog documentation page and are not yet compiled
export const AuditEvents = EventGroup.empty
  .add({
    tag: "DecisionRecorded",
    primaryKey: (p) => p.operationId,
    payload: Schema.Struct({
      version: Schema.Literal(1),
      operationId: Schema.String,
      policyVersion: Schema.String,
      actor: Schema.String,
      rules: Schema.Array(RuleEvaluation), // same fields as GuardEvaluated, ADR 0002
      outcome: Schema.Literal("admitted", "denied"),
    }),
  })
  .add({
    tag: "AttemptRecorded",
    primaryKey: (p) => `${p.operationId}:${p.attempt}`,
    payload: Schema.Struct({ version: Schema.Literal(1), operationId: Schema.String, attempt: Schema.Number, exit: ExitSummary }),
  })
  .add({
    tag: "OutcomeRecorded",
    primaryKey: (p) => p.operationId,
    payload: Schema.Struct({ version: Schema.Literal(1), operationId: Schema.String, exit: ExitSummary }),
  })

export const BudgetEvents = EventGroup.empty
  .add({ tag: "BudgetReserved", primaryKey: (p) => p.operationId, payload: ReservationPayload })
  .add({ tag: "BudgetSettled", primaryKey: (p) => `${p.operationId}:${p.attempt}`, payload: SettlementPayload })
  .add({ tag: "BudgetReleased", primaryKey: (p) => p.operationId, payload: ReleasePayload })
```

### 3. Identities and idempotency

Three identifiers, with different lifetimes.

| Identifier | Scope | Stable across |
|---|---|---|
| `operationId` | one logical governed operation | retries, replays, failover to another worker |
| `attempt` | one try of that operation; `operationId:attempt` | one attempt only |
| effect idempotency key | one call to an external service | attempts, when the service supports keys; the key is `operationId` |

Rules:

- Every log write uses a `primaryKey` built from these identifiers. A repeated write with the same key is a no-op.
- A budget reservation is idempotent on `operationId`: a second reserve for the same operation returns the first reservation. Settlement is idempotent on `operationId:attempt`.
- A decision is recorded once. A retry or a resumed operation reads the recorded `DecisionRecorded` for its `operationId` and does not evaluate again, so a changed policy version cannot flip an operation already admitted. The recorded `policyVersion` governs until the operation completes.
- An effect that the called service does not deduplicate records its result as an `EffectResult` in the run journal before the operation proceeds; a resumed operation reads the recorded result.
- Handlers may run more than once during replay and must be idempotent on these keys.

### 4. Two-phase records

A governed operation writes `DecisionRecorded` before it runs. If this write fails, the gate denies. After the operation it writes `OutcomeRecorded` with the `Exit`. The `after` phase of the rule library never fails the caller, so a failed write is queued and retried. An intent with no outcome is an orphan. A reconciliation job in the control plane finds orphans and either resumes them under their lease (decision 5) or records the observed outcome.

### 5. Retry, breaker, and attempts

The pattern is `enforce(retry(breaker(attempt)))`.

```ts
// sketch
Governance.enforce(operation, { operationId })(
  Effect.retry(
    Breaker.execute(modelBreaker, { key: "provider:model" })(callModel(operationId)),
    retrySchedule, // waits on CircuitOpen.retryAfter
  ),
)
```

- `enforce` wraps the logical operation once: one `DecisionRecorded`, one `OutcomeRecorded`, one budget reservation.
- Each attempt passes through the breaker. The breaker counts attempts, because attempts are the load the dependency experiences. An open circuit refuses the attempt, and the retry schedule waits for `retryAfter`.
- Each attempt writes `AttemptRecorded` to the audit log and `BudgetSettled` to the budget log, because a failed attempt can still be billed.
- The breaker documentation recommends retry inside the breaker so the breaker sees one outcome per call. This ADR places retry outside, so the breaker sees one outcome per attempt. The trade-off: under a retry storm the breaker trips sooner, and trip policies are sized with that in mind. This placement was not verified against the breaker source.

### 6. Replay and simultaneous factories

Replay modes:

| Mode | Inputs | Decisions | Effect results | Use |
|---|---|---|---|---|
| Exact | from the log | recomputed; a divergence is a determinism violation | reused from the journal | verify a new factory version against history; CI replay test |
| Counterfactual | from the log | recomputed under changed conditions (rule, budget, breaker, retry, model) | reused when the canonical request hash matches; otherwise produced anew | what a changed condition would have done |
| Variant | forked from the base log at an offset | recomputed | produced anew into the variant's own journal | canary and parallel runs |

A variant started at an offset in the past is a replay. A variant started at the head of the log and left running is a live shadow factory. They are the same mechanism with different start offsets. A shadow factory consumes the same requests as the primary and writes its own journal, audit, and budget partitions under its own factory id.

Effects are governed by capability. The control plane grants the primary live effect bindings and grants shadow factories twin bindings only (ADR 0005 decision 8). Production services are not called by a shadow. PHI fields are synthetic in twins, so a shadow cannot reproduce behavior that depends on real PHI content; each comparison report states that limit.

Failover and retry use the same log. A worker claims an operation by lease and holds it with a heartbeat. When the lease expires, another worker resumes the operation under the same `operationId`. Every effect call carries a fencing token issued with the lease, and the called service or the effect adapter rejects a token older than the newest it has seen. This prevents two workers from both applying a live effect for one operation. Computation may run in several factories at once; live effects for one operation have one holder.

```ts
// sketch
const report = yield* Replay.compare({
  journal: RunJournal,
  requests: Replay.window({ from: "2026-11-01", to: "2026-11-30" }), // or Replay.fromHead for a live shadow
  variants: { base: FactoryV7, candidate: FactoryV8 },
  effects: Replay.twins,
  clock: Replay.virtualClock,
  trials: 5,
  metrics: [gateAcceptance, costPerTaskDone, claimLatency, breakerTrips, denials],
})
```

Comparison reports, per variant: gate acceptance and denial counts, cost (FOCUS `EffectiveCost`), latency distributions, breaker trips and open time, and objective results (ADR 0005 decisions 3 and 5). Model output varies between runs, so each request runs for several trials and the report gives distributions. Judged comparisons use the satisfaction scenario mechanism in ADR 0005 decision 7.

Effect reuse is keyed by a canonical request hash. Each effect type declares a canonicalizer that excludes volatile fields (timestamps, request ids, session ids). The canonicalizer's version is recorded with each entry. When one hash has several recorded trials, each is stored with its trial index and a replay selects trial n. In exact mode a hash miss is a determinism violation.

### 7. Breakers are defined in code

A breaker is an ordinary value composed by the developer. Governance provides defaults as an overridable module.

| Dependency | Breaker key | Trip policy | Classification |
|---|---|---|---|
| Model provider | provider and model | `rate` over a window with a minimum call count | rate limit responses are failures carrying `retryAfter`; content refusals are ignored; a call that exceeds its cost bound is a failure |
| Sandbox and tool execution | tool | `consecutive(3)` | process failure and timeout are failures |
| Deploy and ship | target | `consecutive(1)` with a long open duration | any failed deploy |
| Entitlement and ledger checks | dependency | `consecutive(5)` | store and network errors are failures |
| Audit write | log | none: `onRejection: "allow"` | the write is never refused by an open circuit |

- Gates set `onStoreError: "fail"`. The documented default is `"allow"`, which runs the call unrecorded when the store cannot admit it.
- Every breaker transition from the `transitions` stream is written to the audit log and recorded as an Effect Metric.
- A recorded provider outage can be replayed against different trip policies, retry schedules, and budgets on a virtual clock. Teams tune breaker values by replay.

```ts
// sketch
const modelBreaker = CircuitBreaker.make({
  tripPolicy: CircuitBreaker.rate({ threshold: 0.5, size: 20, minimumCalls: 10 }),
  openDuration: Schedule.exponential("10 seconds").pipe(Schedule.upTo("5 minutes")),
  onStoreError: "fail",
})
```

### 8. Logging contract and router

**Contract.** Application code uses Effect logging: `Effect.log*`, `Effect.annotateLogs`, `Effect.withLogSpan`, and Effect `Metric`. It holds no handle to a log, sink, or transport. Governance captures the logs, metrics, and governance records.

**Groups.** A log group names where records go. A group is set by annotation at a function or service boundary and is inherited by every log inside it. `Governance.group(name)` adds the annotation `forge.group` and opens a span. Logs outside any group belong to the group `app`.

```ts
// sketch: application code only logs
const claim = Effect.fn("Task.claim")(
  function* (id: TaskId) {
    yield* Effect.logInfo("claim requested")
    // ...
  },
  Governance.group("claims"),
)

// service boundary: every method of the service inherits the group
export const TaskServiceLive = Governance.boundary(TaskService, { group: "claims" })
```

**Router.** One logger, installed as a layer. It reads the group from the fiber's annotations (`fiber.getRef(CurrentLogAnnotations)`), applies the processors, and hands the record to each transport the group names. The logger runs synchronously and cannot fail the caller, so transports write through queues drained by background fibers, in the manner of `Logger.batched`.

```ts
// sketch
export const GovernanceRouter = Router.make({
  transports: {
    console: Transport.console,
    otlp: Transport.otlp,
    auditLog: Transport.eventLog(AuditLog),
    budgetLog: Transport.eventLog(BudgetLog),
    journal: Transport.eventLog(RunJournal),
  },
  groups: {
    app:    { transports: ["console", "otlp"], level: "Info" },
    claims: { transports: ["otlp"], level: "Info" },
    audit:  { transports: ["auditLog", "otlp"], level: "Info", schema: AuditEvents },
    budget: { transports: ["budgetLog", "otlp"], level: "Info", schema: BudgetEvents },
  },
  processors: [Redact.phi, Validate.schema],
})

export const RouterLive = Logger.layer([GovernanceRouter.logger], { mergeWithExisting: true })
```

- `mergeWithExisting: true` keeps the default logger and `tracerLogger`. The default is to replace the logger set.
- A group's level comes from configuration (a `FORGE_GROUPS` setting such as `audit:info,claims:debug`), so levels change without a deploy.
- A transport has an id, an effectful write, an optional schema, and a retention declaration. Retention is a decorator, `Retention.floor(duration)`, applied to a transport. It rejects a declaration shorter than the platform floor at build time and when the layer is constructed. A team may lengthen retention.
- Processors run in order before any transport: redaction of PHI-classified values, then validation against the group's event group. A record that fails validation is dropped and counted.
- A record id is assigned synchronously when the log call runs. A flush retry reuses the id. EventLog transports deduplicate on `primaryKey`. OTLP delivery is at-least-once.

**Two paths.** The logger path is for observational records: application logs, boundary logs, `explain` output, breaker transitions. Governance records whose loss would break an audit or budget claim do not use the logger path. `Router.emit(record)` is an `Effect` that returns when the transport has acknowledged the write. Governance constructors call it for `DecisionRecorded` and `BudgetReserved` (a failed write denies the operation) and for `OutcomeRecorded`, `AttemptRecorded`, and `BudgetSettled` (a failed write is retried from the `after` phase). Both paths use the same groups, processors, schemas, and transports. An application log annotated into the `audit` group produces an observational record and does not satisfy a governance requirement.

**OpenTelemetry.** Effect's `Otlp.layer` exports logs, metrics, and traces over OTLP/HTTP. Its logger carries trace and span ids when present. The router does not replace it:

- Logs, spans, and Effect Metrics reach the OTLP endpoint through Effect's own layer.
- Governance signals are Effect Metrics: gate denials, breaker state, budget remaining, orphan count, outbox depth.
- `Transport.otlp` in the router is the OTLP logger layer for groups that name it.

Effect's OTLP logger reads annotations from the fiber, so router processors cannot redact before it. PHI must not enter annotations, messages, or span attributes. `Governance.annotate` accepts only values whose schema carries no PHI classification, and a build check rejects a PHI-classified field passed to a log call or a span attribute (decision 13).

### 9. Integrity and anchoring

EventLog does not describe tamper evidence. This ADR adds it in three layers, per log.

- **Chain.** Each entry in a partition carries the hash of its predecessor, computed in the append handler.
- **Signed heads.** At a fixed interval, a Merkle tree head over each sealed segment is signed and anchored outside the factory's account. Auditors receive inclusion and consistency proofs against the anchored heads, following RFC 9162. Each log has its own signed head.
- **Signing.** An asymmetric key held by a signing service in the control plane. A factory worker cannot sign its own history.

Anchoring is a scheduled durable job in the control plane. Publishing a head is idempotent on (log, tree size): a repeated publish is a no-op, and a verifier checks consistency between consecutive anchored heads. The anchor target is a write-once store that the factory runtime has no permission to write, such as an object store with retention lock.

EventLog `Identity` binds the first signing key presented for a public key unless the server's authorization checks the key. Remote sync is not enabled until that check exists.

### 10. Retention

- The default floor is six years. 45 CFR 164.316(b)(2)(i) requires documentation of actions, activities, and assessments to be kept for six years from creation or the date last in effect, whichever is later. 45 CFR 164.312(b) requires recording and examining activity and sets no period.
- Policy versions are documentation. A policy version is kept for six years after it was last in effect.
- The budget log follows finance and contract terms, never less than the platform floor when it supports an audit claim. The run journal follows its replay window.
- State law, payer rules, and customer agreements can require longer periods. The platform floor is not legal advice and is reviewed by counsel before use with PHI.
- Sealed segments are retired only after the retention period. Their signed heads are kept as tombstones.

### 11. Schema evolution

EventLog does not detect a change in a field's meaning between schema versions.

- Every entry carries an explicit version. Upcasters run at read time and are covered by replay tests.
- The audit and journal groups register no compactors. Compaction drops entries that are neither forwarded nor replaced.
- Rehydration uses snapshots plus a tail. Snapshots are derived entries and never replace the segment they summarize.

### 12. Access to the logs

Log operations are commands, so roles grant them by value as in ADR 0002.

| Command | Meaning |
|---|---|
| `Log.Append` | control plane identity only |
| `Log.Read(log, scope)` | read entries in a partition scope |
| `Log.Replay(mode, scope)` | replay into twins or sandbox |
| `Log.Export(log, scope)` | export entries and proofs |
| `Log.Compact` | granted to no role |
| `Log.Destroy` | granted to no role; not expressible in a production stage |

```ts
// sketch: form follows roles in ADR 0002; syntax illustrative
export const auditor = Work.role("auditor", {
  grants: [Log.Read(AuditLog, allPartitions), Log.Export(AuditLog, allPartitions)],
})
export const finance = Work.role("finance", {
  grants: [Log.Read(BudgetLog, allPartitions), Log.Export(BudgetLog, allPartitions)],
})
export const operator = Work.role("operator", {
  grants: [Log.Read(RunJournal, ownPartitions), Log.Replay("exact", ownPartitions)],
})
export const factoryOwner = Work.role("factoryOwner", {
  grants: [Governance.AuthorPolicy],
})
```

- Groups scope partition prefixes by team or tenant.
- A role that can author policy cannot read, replay, or alter any governance log.
- Reads of the logs are appended to a separate meta stream, which is not readable through `Log.Read`.
- Break-glass access is a gate that returns `Pending` until a second role approves.
- The permission matrix output (ADR 0005 decision 9) includes the log commands.

### 13. Outputs and build errors

New outputs:

```
_kit/
  governance/
    factory.logs.json          kit: logs, event groups, versions, upcasters, partitioning
    factory.groups.json        kit: log groups, transports, levels, schemas, processors
    factory.retention.json     kit: retention per log and partition
    factory.access.md          kit: log commands by role and group
    factory.breakers.json      kit: breaker keys, trip policies, classifications
    factory.planes.json        kit: control plane services and the factory mounts that require them
```

The build fails on:

- a governed operation with no `DecisionRecorded` binding
- a gate with `onStoreError: "allow"`
- two concerns (audit and budget) declared against one log
- an audit or journal group with a compactor
- a retention declaration below the platform floor
- a role that grants both policy authoring and any log command
- a role that grants `Log.Compact` or `Log.Destroy`
- an event payload or breaker key containing a field classified as PHI
- a PHI-classified field passed to a log call, a log annotation, or a span attribute
- a log group that names an undeclared transport
- a group routed to an audit or budget transport with no schema
- an event group change with no version increment and no upcaster
- an effect with no idempotency key and no recorded-result strategy
- a shadow factory bound to a live effect capability
- a factory mount that requires a control plane service no control plane publishes

## Evidence

No experiment has been run for this decision.

Taken from documentation, with sources listed in References:

- `EventLog`: typed groups, `primaryKey`, handler-before-commit, `HandlerTransaction`, replay, compaction behavior, `Identity` key binding.
- `CircuitBreaker`: `tripPolicy`, `openDuration`, `classify`, `onRejection`, `onStoreError` default, `transitions`, retry placement recommendation.
- Effect `Logger`: `Logger.make` is synchronous and cannot fail the caller; annotations are read from the fiber; `Logger.batched` flushes from a background fiber through an `Effect`; `Logger.layer` replaces the logger set unless `mergeWithExisting` is set. Details in `reference/effect-logger-loglayer-findings.md`.
- Effect OTLP modules: one layer for logs, metrics, and traces; the logger reads annotations and trace ids from the fiber.
- LogLayer: groups with `transports` and `level`, `withGroup`, `onBeforeDataOut`, transports with ids, an OpenTelemetry transport.
- Graft: mounts built while requirements are available, rebuild on publication change, consumers stop before providers, atomic publication and withdrawal, remote services over `effect/rpc`.
- RFC 9162: Merkle tree inclusion and consistency proofs.
- Temporal: history replay and determinism errors.
- 45 CFR 164.312(b) and 164.316(b)(2)(i).

Not yet confirmed:

- `EventLog`, `CircuitBreaker`, `Logger` annotation access through `options.fiber`, and Graft against the pinned `effect@4.1.7`. The `EventLog` and `Logger` pages are written for v4.2.0, and `EventLog` is marked unstable.
- Whether reading `CurrentLogAnnotations` from `options.fiber` is stable public API. The Logger page does not document it; the source shows it.
- Whether the runtime reads `CurrentLoggers` on every log call.
- Whether Effect's OTLP logger output can be filtered or redacted before export.
- What Graft does with in-flight work during a rebuild, and how its remote services behave on disconnect and reconnect.
- Whether a hash chain can be computed inside an `EventLog` handler transaction.
- Whether `CircuitBreakerStore` operations (`admit`, `record`, `state`) are public.
- LogLayer plugin hooks beyond `onBeforeDataOut`, its transport interface, its OpenTelemetry option names, and its handling of logs with no group.
- The extension points of `@therify/policy`. Its API reference page was unavailable, so constructor signatures in this ADR are proposals.
- Whether Alchemy provides a write-once store resource for anchoring.
- The text of *Designing Data-Intensive Applications*. Its pattern descriptions here come from secondary summaries and Kleppmann's published essays.

## Consequences

- Governance gains audit, budget, and breaker constructors, a log router with groups, transports, and processors, and retention decorators, backed by `EventLog` and `CircuitBreaker`. Therify Policy remains the rule library.
- Application code depends only on Effect logging and `Governance.group` annotations. It holds no log or transport handle.
- Kit commits gain an outbox write to the control plane.
- A factory is deployed as a computational target separate from the control plane. Redis or another shared breaker store, the log stores, the lease store, the signing service, and the anchor are control plane resources that the stack provisions and governs.
- Kiln stage exit conditions can reference replay comparisons.
- Replay and shadow factories depend on twins (ADR 0005 decision 8) and inherit the PHI limit stated in decision 6.
- Operations carry stable identifiers, so retry, replay, and failover resolve to the same recorded decision and the same effects.
- Telemetry (logs, metrics, traces) leaves through Effect's OTLP layer, with the PHI restriction in decision 8.

## Open decisions

1. Whether the run journal stays separate from the audit log (this ADR separates them, since size, retention, and readers differ). Answered by ADR 0009.
2. Whether Graft is the wiring layer or a smaller mechanism suffices, pending the in-flight and remote-service behavior above.
3. The lease store, lease duration, heartbeat interval, and the effect adapter that enforces fencing tokens.
4. The anchor target: a customer-held store, a managed store, or both.
5. The canonicalizer for each effect type, and how volatile fields are chosen.
6. The number of trials per request and the statistic used to call a variant better, set by objective.
7. Whether the breaker's counting of attempts holds up once the breaker source has been read.
8. How PHI is kept out of OTLP: source-side typing and build checks only, or a custom OTLP transport that exports processed records.
9. Whether a custom router is needed at all if Effect's logger set plus `Logger.batched` per transport is enough, or whether LogLayer itself is used behind a transport.
