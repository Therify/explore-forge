# ADR 0005: Objectives, verification, and projections of the application graph

- Status: Proposed. Superseded in part (see below)
- Date: 2026-12-02
- Deciders: Warren Sadler
- Superseded in part by: ADR 0013 (decision 2, custom measures); ADR 0014 (decision 4, token spend as a cost record)
- Cites: ADR 0000; ADR 0002 (guards and decision log); ADR 0003 (published contracts); ADR 0004 (expression vocabulary, metric measures as sinks)
- References: `reference/objectives-prior-art-findings.md`

## Context

Kit describes a business: models, contexts, aggregates, rules, lifecycles, workflows, metrics. It does not yet describe what good looks like for that business in operation: how fast, how reliable, how costly. Kiln needs that description to gate stages, and agents need it to know what they are optimising.

Three further needs arose with it:

- Kiln's agents write both code and tests. Verification that agents can read can be satisfied without the behaviour being correct. Published factory accounts address this with scenarios held outside the codebase and with behavioural clones of external services.
- Diagrams beyond the lifecycle and context map are wanted: C4 levels and logical diagrams.
- Cost has to be attributed to business units (cost per task done), not only to cloud resources.

Kit is built in Alchemy and runs with it. An application is one program that describes the business conceptually (kit) and specifically (Alchemy resources). Each need above is resolved against that single program.

## Decision

### 1. One application graph

An application is one graph with two kinds of node:

| Kind | Examples | Defined by |
|---|---|---|
| Conceptual | contexts, models, aggregates, commands, events, rules, workflows, metrics, objectives | kit |
| Specific | Workers, databases, branches, queues, buckets, secrets, stages | Alchemy |

Edges between the two kinds are Alchemy bindings: a context runs on a Worker, an aggregate persists to a database, a durable event travels on a queue.

Kit nodes are Alchemy custom resources. Alchemy's plan, diff, and state therefore cover both kinds of node, and every kit output in this ADR is a projection of the one graph.

```ts
// sketch
const db = yield* Neon.Database("work-db")
const queue = yield* Queue("work-events")
const api = yield* Worker("work-api", { bindings: { db, queue } })

yield* Kit.deploy(Work, {
  runsOn: api,
  store: Kit.store.postgres(db),
  events: Kit.transport.queue(queue),
})
```

### 2. Indicators are metrics

An objective's indicator is a `Work.metric`. Metric measures gain:

| Measure | Reads |
|---|---|
| `m.latency(command)` | the command's span, from receipt to commit |
| `m.issued(command)` | commands received |
| `m.resolved(command)` | commands that committed or were refused by a rule |
| `m.failed(command)` | commands that ended in a defect or infrastructure error |
| `m.ratio({ good, total })` | a ratio of two counts |
| `m.cost({ of \| allocatedTo, basis })` | cost records (decision 4) |
| `m.per(numerator, denominator)` | a unit rate, such as cost per task done |

A guard denial is a resolved outcome, not a failure. Kit distinguishes the two from the decision log (ADR 0002).

Measures compile to sinks, as ADR 0004 decision 7 sets out for metrics.

```ts
export const claimLatency = Work.metric("claimLatency", {
  description: "Time from a Claim command to commit.",
  measure: m.latency(TaskCommand.Claim),
  dimensions: byTeamAndContributor,
})

export const claimSucceeds = Work.metric("claimSucceeds", {
  description: "Claims that commit or are refused by a rule, out of all claims.",
  measure: m.ratio({ good: m.resolved(TaskCommand.Claim), total: m.issued(TaskCommand.Claim) }),
})

export const costPerTaskDone = Work.metric("costPerTaskDone", {
  description: "Effective cost per task that reaches done.",
  measure: m.per(
    m.cost({ allocatedTo: TaskAggregate, basis: "effective" }),
    m.count(m.entered(TaskLifecycle, "Done")),
  ),
  per: "month",
})
```

### 3. Objectives

An objective is a named, described target over one indicator. It has one of two forms:

- `require`: a constraint that must hold. A budget is a `require` on a cost metric.
- `prefer`: a direction to optimise, `o.minimize()` or `o.maximize()`.

Thresholds are `Kit.term` values, so they appear in the glossary and narrative.

| Field | Values | Source |
|---|---|---|
| `characteristic` | the nine ISO/IEC 25010:2023 characteristics, or `"cost"` | ISO/IEC 25010 |
| `indicator` | a metric | kit |
| `require` / `prefer` | `o.below(term, { percentile })`, `o.atMost`, `o.atLeast`, `o.minimize`, `o.maximize` | |
| `target` | 0 to 1, for percentile and ratio constraints | OpenSLO |
| `window` | `o.rolling(duration)`, `o.calendar(unit, { timeZone })` | OpenSLO |
| `budgeting` | `o.occurrences()`, `o.timeslices({ slice, sliceTarget })`, `o.ratioTimeslices({ slice })`. Required when `window` is set | OpenSLO |
| `visibility` | `"visible"` (default) or `"holdout"` | decision 7 |
| `evaluate` | optional override of decision 5 | fitness functions |

An objective attaches to the node its indicator measures. Command latency attaches to a command; cold start attaches to a Worker; monthly spend attaches to a stage or the stack.

```ts
export const ClaimLatencyP99 = Kit.term("ClaimLatencyP99", {
  value: Duration.millis(200),
  description: "Slowest acceptable claim at the 99th percentile.",
})

export const claimsAreFast = Work.objective("claimsAreFast", {
  description: "Claims respond quickly for nearly every request.",
  characteristic: "performance-efficiency",
  indicator: claimLatency,
  require: o.below(ClaimLatencyP99, { percentile: 99 }),
  target: 0.999,
  window: o.rolling(Duration.days(28)),
  budgeting: o.occurrences(),
})

export const cheapTasks = Work.objective("cheapTasks", {
  description: "Tasks get cheaper to complete.",
  characteristic: "cost",
  indicator: costPerTaskDone,
  prefer: o.minimize(),
})

export const triageWithinBudget = Work.objective("triageWithinBudget", {
  description: "Requirements gathering stays within its monthly budget.",
  characteristic: "cost",
  indicator: triageSpend,
  require: o.atMost(TriageMonthlyBudget),
  visibility: "holdout",
})
```

A generation contract may name its budget:

```ts
export const gatherRequirements = Work.generate("gatherRequirements", {
  // as in kit-todo-sketch.md section 12
  budget: triageWithinBudget,
})
```

### 4. Cost

Cost records follow the FOCUS 1.3 shape: cost, pricing quantity and unit, charge category, tags.

- `basis` defaults to `"effective"` (FOCUS `EffectiveCost`). `"billed"`, `"list"`, and `"contracted"` are available.
- Allocation follows the graph. A resource's cost is allocated to the kit nodes bound to it; a resource shared by several contexts is split by a declared allocation method, recorded as FOCUS 1.3 split cost allocation.
- Model token spend is a cost record whose pricing unit is tokens (FOCUS 1.2 pricing currency columns).
- Alchemy stamps each resource with its resource id and the kit nodes bound to it. These tags join provider bills to the graph. Attribution within the graph does not depend on them.

### 5. Where an objective is evaluated

Kit infers the evaluation sites from the indicator's measure. The categories follow the fitness function taxonomy.

| Measure | Build (triggered, atomic) | Kiln stage (triggered, holistic) | Production (continual) |
|---|---|---|---|
| `m.cost` of resources or generation contracts | estimated | measured against twins | measured |
| `m.latency`, `m.ratio`, `m.failed` | no | load scenarios against twins | measured by Signals |
| Structural measures over the graph or Layout | measured | no | no |

`evaluate: o.triggered({ in: [...] })` or `o.continual()` overrides the inference.

Kiln references objectives in stage exit conditions:

```ts
exit: [o.met(claimsAreFast, { on: "twins" })]
```

### 6. Tradeoffs

A context declares the order in which its objectives prevail when they conflict:

```ts
Work.tradeoffs({ order: [claimsSucceed, claimsAreFast, triageWithinBudget, cheapTasks] })
```

Kit does not combine objectives into a weighted score.

### 7. Scenarios

A scenario is a story (kit-todo-sketch.md section 10e): given, when, then, run in memory with a virtual clock and a deterministic id generator.

- **Visible scenarios** are the stories in the repository. They yield the generated narrative and are readable by agents.
- **Holdout scenarios** have the same type and compile against the same manifest. They are stored in Kiln's store, outside the repository and outside any agent sandbox.
- A holdout failure returns to the agent only its outcome and a category. The scenario's text, inputs, and expectations are not returned.
- Scenarios over user-level behaviour may be judged. A judged scenario runs N times and reports satisfaction: the fraction of runs a judge accepts. `o.satisfaction(scenarios, { runs, judge, threshold })` is a Kiln exit condition.
- A failure found in production by Signals may be recorded as a new holdout scenario.

Objectives with `visibility: "holdout"` follow the same rules: excluded from the MCP tools, the knowledge outputs, and the manifest that agents read, and evaluated by Kiln.

### 8. Digital twins

A twin is a stateful implementation of a service interface that a context declares (`services` in `Kit.context`), provided as an Effect Layer.

```ts
export const SlackTwin = Kit.twin(Messaging, {
  description: "Behavioural clone of Slack messaging for factory runs.",
  layer: SlackTwinLive,
  fidelity: Kit.contract.recorded({ from: "slack-traffic", every: Duration.days(1) }),
  data: Kit.data.synthetic(),
})
```

- Alchemy provisions twins in preview and factory stages alongside branches and seeds.
- `fidelity` is a scheduled contract test that replays recorded calls against the real service and the twin and reports differences. A twin without a passing fidelity check is reported in Kiln's exit conditions as unverified.
- `Kit.data.synthetic()` generates data from the model schemas. Fields classified by compliance rules (PHI) are always synthetic in twins.
- Twins may be published as Blocks.

### 9. Diagrams

Diagrams are projections of the application graph.

| Output | Projection |
|---|---|
| C4 system context | the application, roles as actors, external services consumed by contexts |
| C4 container | Alchemy resources and the contexts bound to them |
| C4 component | per context: aggregates, views, policies, workflows, generation contracts, published surface |
| C4 code | Layout output, with each file's `source` |
| C4 dynamic | one per story or declared workflow |
| C4 deployment | Alchemy stages and their resources |
| Logical data model | models, contained and referenced relationships, inverses, aggregate boundaries |
| Domain model | contexts, aggregates, commands, and events |
| Rule map | guards on lifecycle edges and the paths each rule reads |
| Permission matrix | roles by commands, from `grants` |

C4 views are emitted as a Structurizr DSL workspace and exported to Mermaid and PlantUML with the Structurizr CLI. Logical diagrams are emitted as Mermaid.

Objectives are overlays on C4 views: each container and component shows its objectives, the declared targets, and, where Signals has data, the measured values and the error budget remaining. Alchemy state supplies the deployed graph, so a view can show declared and deployed nodes side by side.

### 10. Outputs and build errors

New outputs:

```
_kit/
  objectives/
    work.openslo.yaml        kit: OpenSLO v1 export of require objectives with a window
    work.coverage.json       kit: objectives per ISO/IEC 25010 characteristic, per context
    work.cost-tags.json      kit: tags Alchemy stamps on each resource
  architecture/
    workspace.dsl            kit: C4 model and views
    mermaid/                 kit: exported views
  diagrams/
    work.logical.mermaid     kit
    work.domain.mermaid      kit
    work.rules.mermaid       kit
    work.permissions.md      kit
  narrative/
    objectives.feature       kit: one entry per objective
```

The build fails on:

- an objective whose indicator reads a command, event, or resource not declared in the graph
- a percentile on a measure without a distribution
- a `window` without `budgeting`, or a window shorter than the indicator's `per`
- a `require` that conflicts with an objective on a node it is bound to (a command latency below the cold start objective of its Worker)
- a holdout objective or scenario reachable from an agent-visible output
- a durable workflow bound to a container with no workflow engine
- a published durable event with no transport binding
- a twin for a service no context declares

## Evidence

No experiment has been run for this decision. Field names and categories taken from OpenSLO, FOCUS, fitness functions, and ISO/IEC 25010 are recorded with their sources in `reference/objectives-prior-art-findings.md`, including the items there marked for confirmation.

## Consequences

- `Kit.metric` measures extend with the measures in decision 2.
- The definition order gains objectives and tradeoffs at step 10, after metrics.
- `Kit.define` outputs gain `"objectives"` and `"architecture"`.
- Kiln stage exit conditions reference kit objectives and scenarios by value.
- Kit nodes are Alchemy custom resources. This fixes the direction recorded earlier that kit is defined with Alchemy's resource lifecycle primitives.
- Holdout scenarios and objectives require a store outside the repository, owned by Kiln.

## Open decisions

1. Whether two forms (`require`, `prefer`) suffice, or budgets need their own form. Answered by ADR 0013: no.
2. Thresholds that vary with load would need an operator outside ADR 0004. This requires an amendment there.
3. Whether `tradeoffs` remains a priority order or also supports weights or a Pareto front.
4. The binding API between kit nodes and Alchemy resources: `Kit.deploy` as sketched, bindings declared on the Worker, or both.
5. The price source for build-time cost estimates: provider price lists or `ListCost` from past bills.
6. Who authors holdout scenarios: humans only, generated from production Signals, or both with separate provenance.
7. The judge for satisfaction scenarios: which model, how it is versioned, and whether the judge is itself a Forge Prompt resource.
8. Whether OpenSLO export targets `v1` only or also `v2alpha`.
