# ADR 0002: Relationships, lifecycle, commands, and guards

- Status: Proposed. Superseded in part (see below)
- Date: 2026-12-02
- Deciders: Warren Sadler
- Superseded in part by: ADR 0016 (decision 6, the form of `evolve`); ADR 0008 (decision 10, the separate decision log)
- Cites: ADR 0000; ADR 0001 (open decisions 1 and 3)

## Context

ADR 0001 defined models before the context and removed relationships from the model. It left open how relationships are declared, how paths across aggregates are typed, and where the remaining definitions sit in the order.

`kit-todo-sketch.md` declares stages with `Kit.states`: string literals and an adjacency list, separate from the model's data. Commands declare `transition: { from, to }`, and guards include permission strings typed from commands that do not yet exist when roles are defined. The invariant `blockedTasksDoNotAdvance` reads the stage of blocker tasks, which are separate aggregates.

Four primary sources were read for this decision:

| Source | Pin | Findings |
|---|---|---|
| Drizzle ORM relations | `drizzle-orm@1.0.0-rc.6`, commit `f163324` | `drizzle-relations-findings.md` |
| FoldKit `Machine`; Effect UI | `foldkit@0.171.1`, commit `fc919b5`; `Effect-TS/ui` commit `9a74c82` | `foldkit-machine-findings.md` |
| superdiff | `@donedeal0/superdiff@5.0.0`, commit `19f4c1c` | `superdiff-findings.md` |
| Effect `Model`, `SqlModel`, `Schema`, `Arbitrary` | `effect@4.1.7`, commit `a941c31` | `effect-model-findings.md` |

## Decision

### 1. Definition order

Superseded by ADR 0003, decision 1.

```
1. Models              standalone; lifecycle state is a schema on the model
2. Context             registers models and services
3. Aggregates          boundary, contains/references, invariants
4. Graph               collects every aggregate's relationships; typed paths
5. Events, terms       standalone once models exist
6. Rules               over graph paths; named and registered
7. Commands, lifecycle the command alphabet; the transition table on the aggregate
8. Roles               grant commands
9. Workflows, metrics
```

### 2. Aggregate boundaries follow invariants

An aggregate holds only the data a true invariant needs in one transaction. Other aggregates are held by id.

- `contains`: inside the boundary. Loaded, checked, and saved together.
- `references`: outside the boundary, by id.
- An invariant reads only the root and what it contains. A condition that reads a referenced aggregate is a guard, checked at command time.

For the task application, the parent task is the aggregate and subtasks are contained. `blockedTasksDoNotAdvance` becomes the guard `notBlocked`.

### 3. Relationships are declared per aggregate with a builder generated from the context

Following Drizzle's relations v2, relationships are declared after every model is registered, using a builder whose keys come from the registry.

```ts
export const TaskAggregate = Work.aggregate("Task", (a) => ({
  root: a.Task,
  contains: {
    subtasks: a.many.Task({ from: a.Task.id, to: a.Task.parentId }),
  },
  references: {
    list: a.one.TaskList({ from: a.Task.listId, to: a.TaskList.id, optional: false }),
    assignee: a.one.Contributor({ from: a.Task.assigneeId, to: a.Contributor.id }),
    blockedBy: a.many.Task({ from: a.Task.blockedByIds, to: a.Task.id, inverse: "blocks" }),
  },
}))

export const WorkGraph = Work.graph({ TaskAggregate, ListAggregate /* , ... */ })
WorkGraph.path("Task", "list", "project", "team", "lead")
```

Kit's typing goes beyond Drizzle's in three places. Drizzle checks these at runtime or not at all.

- `from` is limited to fields of the root or a contained model.
- `to` is limited to fields of the target model.
- The id types at the two ends must match.

`Work.graph` collects the relationships of every aggregate, in the manner of merging Drizzle's `defineRelationsPart` results. The context's registry already holds every model, so no part needs to list every table.

### 4. Lifecycle state is a tagged union in the model schema

`Kit.states` is removed. A lifecycle is a field whose schema is a tagged union, with data on each variant.

```ts
export const TaskStage = Schema.TaggedUnion({
  Backlog: {},
  Todo: {},
  ReadyForWork: {},
  InProgress: { startedAt: S.DateTimeUtc },
  InReview: { submittedAt: S.DateTimeUtc },
  Done: { approvedBy: ContributorId, doneAt: S.DateTimeUtc },
})
```

A variant carries only the fields valid in that state. A rule such as "a done task records who approved it" is expressed by the schema. Data that outlives a stage, such as the assignee, stays on the root, and rules over it are invariants.

### 5. Commands are the alphabet; the lifecycle is a transition table

Commands are a standalone tagged union. The lifecycle is defined on the aggregate after rules exist. Edges are keyed by state, then command, following FoldKit's `Machine`.

```ts
export const TaskCommand = Kit.commands("Task", {
  Plan: {},
  Ready: {},
  Claim: {},
  SubmitForReview: {},
  Approve: {},
  RejectReview: { reason: S.NonEmptyString },
})

export const TaskLifecycle = TaskAggregate.lifecycle({
  field: "stage",
  commands: TaskCommand,
  context: { blockers: "blockedBy" },
  traits: [Kit.softDelete()],
})({
  initial: "Backlog",
  states: {
    Backlog: { on: { Plan: to("Todo", () => [TaskPlanned()]) } },
    ReadyForWork: {
      on: {
        Claim: when(notBlocked, "InProgress", ({ actor, now }) =>
          [TaskClaimed({ by: actor.id, at: now })]),
      },
    },
    InProgress: { on: { SubmitForReview: to("InReview", ({ now }) => [SubmittedForReview({ at: now })]) } },
    InReview: {
      on: {
        Approve: when(independentReview, "Done", ({ actor, now }) =>
          [ReviewApproved({ by: actor.id, at: now })]),
        RejectReview: when(independentReview, "InProgress", ({ input }) =>
          [ReviewRejected({ reason: input.reason })]),
      },
    },
  },
})
```

- `to(target, handler)`, `when(guard, target, handler)`, `otherwise(edge)`, and `forStates([...]).on(...)` follow FoldKit's semantics.
- Every edge names a literal target, so the edge set is data.
- Every transition is triggered by a command.
- `context` gives guards read-only access to referenced aggregates.

### 6. Edges return events; `evolve` produces the next state

An edge handler returns events. `evolve` maps each event to the next state. `evolve` is any function that returns the next state; mutation style is not required.

```ts
export const evolve = TaskAggregate.evolve({
  TaskClaimed: (task, e) => ({
    ...task,
    assigneeId: e.by,
    stage: TaskStage.InProgress({ startedAt: e.at }),
  }),
})
```

One command is one transaction: the edge's events and the state changes they produce. The aggregate's pattern adapter commits it atomically, or runs it as a saga when it spans aggregates.

Kit's model differs from FoldKit's deliberately. FoldKit steps one in-memory process. Kit models operations that may be distributed, with guarantees set by the pattern adapter.

### 7. The evolution graph is built at the Alchemy build step

Kit runs inside Alchemy's plan phase. For each edge, kit:

1. builds a state in the edge's source variant and each event the edge declares
2. runs `evolve`
3. diffs before and after with superdiff, matching contained collections by id
4. records the changed keys and the resulting variant

Each edge runs with at least two inputs drawn from the schemas with `Arbitrary.schema`. If the results differ in shape, `evolve` branches on data, and the build reports it.

### 8. Misconfiguration fails the build; invalid commands fail at runtime

The build reports:

- unreachable lifecycle states
- edges that can never fire
- an `evolve` whose result is not the edge's target variant
- an event declared on an edge with no `evolve` case
- a command with no edge
- a data-dependent branch in `evolve`

At runtime, a command sent in a state with no matching edge fails with a typed `InvalidTransition` error. The generated client exposes it.

### 9. Soft delete is a schema spread and an aggregate trait

The model spreads the fields into its `Model.Struct`. The aggregate trait requires them at the type level.

```ts
schema: Model.Struct({ ...Kit.SoftDelete.fields, id: TaskId.key, title: S.String, stage: TaskStage })
```

- `Kit.SoftDelete.fields` holds `deletedAt` as a `Model.FieldOption` of a UTC date-time.
- `Kit.softDelete()` on the lifecycle adds `Archive` and `Restore` and a default read filter. A root schema without the fields is a compile error.
- A SQL store adapter may delegate current-state persistence to `SqlModel.makeRepository` with `softDeleteColumn: "deletedAt"`.

### 10. Guards are named rules; every evaluation is recorded

Rules are first-class. A guard is a named, registered rule with a description.

```ts
export const notBlocked = WorkGraph.rule("notBlocked", {
  description: "A task cannot start while any blocker is open.",
  over: "Task",
  check: () => none(getIn("blockedBy"), (b) => not(eq(getIn(b, "stage", "_tag"), lit("Done")))),
})
```

`check` is written in the expression vocabulary of ADR 0004.

Every evaluation produces a record and a span:

```ts
GuardEvaluated {
  rule: "notBlocked", command: "Claim", aggregate: "Task", id, actor,
  outcome: "denied", reads: { "blockedBy.stage._tag": ["InProgress"] }, at,
}
// Task.Claim > guard notBlocked > decide > evolve > commit
```

Guard records are written to a decision log, separate from the aggregate's event stream, and correlated by command id. Rebuilding state never reads the decision log.

### 11. Command execution

1. Resolve the actor's grant for the command.
2. Find the edge for the current state and command. None: `InvalidTransition`.
3. Evaluate the edge's guards in order. Record each evaluation.
4. Run the handler. It returns events.
5. Apply `evolve` for each event.
6. Check every invariant against the root and what it contains.
7. The pattern and store adapters commit the state and events.

### 12. Identity

`Kit.id` returns a branded string schema (`Schema.brand`) with a prefix check, a generation method, and an annotation the build reads. It is used as-is wherever an id refers to another model: reference fields, events, command inputs.

`TaskId.key` is the identity field for the model that owns the id. It is an Effect `Model` field present in every variant except `jsonCreate` and `jsonUpdate`, in the manner of `Model.GeneratedByApp`, and its insert default comes from the `IdGenerator` service.

```ts
schema: Model.Struct({ id: TaskId.key, listId: TaskListId, ... })
```

```ts
export const TaskId = Kit.id("tsk")                                        // default: ulid
export const TaskListId = Kit.id("lst", { generate: "uuidv7" })
export const ContributorId = Kit.id("ctr", { generate: "uuidv4" })
export const InvoiceId = Kit.id("inv", { generate: (seq) => `INV-${seq}` })  // custom
```

- **Brand.** Each id is a distinct type. A relationship whose ends have different id types is a compile error.
- **Prefix.** An id names its model wherever it appears: logs, the decision log, MCP calls, errors.
- **Annotation.** The build reads it to identify each model's identity field and each relationship's target field.
- **Method.** `ulid` (default), `uuidv7`, `uuidv4`, or a custom function. The decode check follows the method. Store adapters may read it to choose a column type.
- **Generation through a service.** `TaskId.make()` reads an `IdGenerator` service. The default layer generates by method. Stories provide a deterministic generator, alongside the virtual clock.
- **Kit mints ids.** A `Create` handler receives its id before any event exists, so ids assigned by the database are not supported. `Model.GeneratedByDb` on an identity field is a build error.
- **Effect's generator is not used directly.** `Model.UuidV7WithGenerate` takes its timestamp from `Clock` but its random bytes from `SecureRandom.randomBytesUnsafe`, so its output is not reproducible in stories.

### 13. Kit adjusts Effect's model variants in three places

Models use Effect's six variants (ADR 0001, decision 2). Kit changes them only where its own decisions require it.

| Field | Adjustment | Reason |
|---|---|---|
| Lifecycle field (`stage`) | Omitted from `jsonCreate` and `jsonUpdate` | Only commands change it (decision 5) |
| Identity field (`TaskId.key`) | Omitted from `jsonCreate` and `jsonUpdate`; insert default from `IdGenerator` | Kit mints ids (decision 12) |
| `Kit.restricted(s)` | `json` variant is `s` or `Kit.Redacted`; database variants are `s` | Visibility is decided per caller by rule |

`Model.Sensitive` remains available for values that never appear in any JSON variant. `Kit.restricted` is for values visible to some callers and not others.

## Evidence

The source findings are listed under Context. No type test has been run for this decision.

## Consequences

- `Kit.states` and the model `traits` slot are removed.
- Lifecycle diagrams, reachability checks, and narrative derive from the edge set.
- Metrics measure lifecycle variants: `m.entered(TaskLifecycle, "ReadyForWork")`.
- `kit-todo-sketch.md` is revised to follow ADRs 0001 to 0004. Where an open decision below affects it, the sketch uses one option and marks it.

## Open decisions

1. Relationship declaration: a builder callback, as above, or keyed strings, as in the tested ADR 0001 fallback.
2. Inverse naming: `inverse` on the forward side, derived and unnamed, or declared on both sides.
3. Many-to-many across aggregates: an array of ids on the root, a junction model with `.through`, or both.
4. Permissions: whether each command implies its own permission and roles grant command values instead of strings.
5. Whether a compile-time check that `evolve` produces the edge's target variant is achievable, in addition to the build-step check.
6. Partly resolved 2026-12-02 against `effect@4.1.7`: `Schema.TaggedUnion` exists with cases as field records (stable); `Schema.brand` exists; `Arbitrary.schema` generates values from a schema (unstable), and the build-time evolution graph draws sample states from it. Remaining: the check API for `Kit.id`'s prefix and format.
7. Typing of cross-aggregate paths over the collected graph (ADR 0001, open decision 2).

## Next

A type-check prototype on the repository's TypeScript with real Effect schemas covering: the relationship builder, a self reference and a mutual reference, id type compatibility, a cross-aggregate path, source-variant narrowing in edge handlers, and rejection of an edge that names a command outside the alphabet.
