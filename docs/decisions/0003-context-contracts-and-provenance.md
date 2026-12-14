# ADR 0003: Context contracts, publication, and provenance

- Status: Proposed
- Date: 2026-12-02
- Deciders: Warren Sadler
- Cites: ADR 0000; ADR 0001; ADR 0002 (decision 1 superseded)

## Context

ADR 0002 placed the context at step 2 of the definition order and events at step 5. An earlier Layout specification sketched contexts that declare the queries and events they publish and select from other contexts' published surfaces. Under ADR 0002's order, a context could not name its events, because they did not yet exist.

Events, command inputs, and query contracts are schemas. They depend on ids, not on handlers or on the context. Their handling is defined separately: lifecycle edges, `evolve`, view definitions, policies, and workflows.

The sketch's `Work` context depends on a `Notifier` service, which is a dependency on another context expressed as a service. Its client offers a generic `list` read that is not declared in the manifest.

The Layout specification and FORGE.md use different words for who or what produced a file: `generated` and `scaffolded`; `authored`, `scaffolded`, and `AI-generated`; `scaffolded`, `hand-written`, `AI-generated`, and `installed from a block`.

## Decision

### 1. Definition order

This replaces ADR 0002 decision 1.

```
1. Ids
2. Events, command contracts, query contracts, terms   schemas only
3. Models
4. Context            models, events, commands, queries, services, publishes, consumes
5. Aggregates         boundary, contains/references, invariants
6. Graph              collects every aggregate's relationships; typed paths
7. Rules              over graph paths; named and registered
8. Lifecycle, views, policies
9. Roles
10. Workflows, metrics, generation contracts
```

The order follows event storming: events and commands are named before the models and aggregates that carry them.

### 2. A context declares its contract

```ts
export const Work = Kit.context("Work", {
  description: "Projects, task lists and tasks worked by humans and agents.",
  models: { Contributor, Team, Group, Project, TaskList, Task },
  events: { TaskCreated, TaskClaimed, SubmittedForReview, ReviewApproved, ReviewRejected, TaskOverdue /* , ... */ },
  commands: { TaskCommand },
  queries: { tasksInReview, myTasks },
  services: { CurrentActor },
  publishes: {
    queries: { tasksInReview },
    mutations: { Claim: TaskCommand.Claim, Approve: TaskCommand.Approve },
    events: { TaskOverdue: Kit.durable, ReviewApproved: Kit.durable },
  },
})
```

Everything defined from the context afterwards is checked against it:

- A lifecycle edge that returns an event not in `events` is a compile error.
- A view for a query not in `queries` is a compile error.
- A workflow or policy triggered by an event the context neither owns nor consumes is a compile error.

### 3. The published surface has three kinds

| Domain definition | Published as | Transport |
|---|---|---|
| Query contract | `queries` | `GET` |
| Command | `mutations` | `POST`, returning success or a typed error |
| Event | `events` | Delivered to consumers: webhook, stream, or server-sent events |

The domain vocabulary stays commands and events. The published surface uses query and mutation for requests, so the mapping to HTTP is derived without further declaration. Events are not requests and are published as events.

### 4. Published events are versioned contracts

By default, a published event is the internal event at version 1. When the internal event changes, the published contract stays fixed through a mapping:

```ts
publishes: {
  events: {
    TaskOverdue: Kit.publish(TaskOverdue, {
      version: 1,
      schema: { task: TaskId, dueAt: S.DateTimeUtc },
      map: (e) => ({ task: e.taskId, dueAt: e.dueAt }),
      durability: Kit.durable,
    }),
  },
}
```

- A change that breaks consumers is published as a new version alongside the existing one. Both are mapped from the internal event.
- A version is retired when no consumer selects it.
- `durability` is `Kit.durable` or `Kit.ephemeral`. Durable events are delivered through the outbox pattern adapter.

### 5. Consumers select from published surfaces and may translate

```ts
export const Notifications = Kit.context("Notifications", {
  description: "Tells people about work that needs them.",
  models: { Notification },
  events: { FollowUpDue, NotificationSent },
  services: { Mailer },
  consumes: {
    Work: Work.select({ events: ["TaskOverdue", "ReviewApproved"] }).translate({
      TaskOverdue: (e) => new FollowUpDue({ subject: e.task, at: e.dueAt }),
    }),
  },
})
```

- `select` names published queries, mutations, and events. Selecting anything unpublished is a compile error.
- `translate` is optional. It maps another context's published events into the consumer's own events, in the manner of an anti-corruption layer. Untranslated events are handled in the publisher's published schema.
- A context selects only from a context defined before it. Contexts therefore form a graph with no cycles.
- A workflow that requires durable execution and is triggered by an `ephemeral` event is a build error.
- Import constraints follow from selection: a consumer may import only what it selected. Layout derives `isolate` and `publicOnly` constraints from it.

### 6. The build reports changes to published contracts

At each build, kit compares the published surface of every context with the previous build and produces:

- a changelog of published queries, mutations, and events: added, changed, deprecated, retired
- an impact report per change, naming each consuming context and the `select` that depends on it
- a failure when a published schema changes incompatibly without a new version

### 7. Queries are contracts; views answer them from aggregate state

A query contract is a schema declared at step 2. A view answers a query from an aggregate's state.

```ts
export const tasksInReview = Kit.query("tasksInReview", {
  description: "Tasks in a list waiting for review.",
  input: { listId: TaskListId },
  output: S.Array(TaskSummary),
})

TaskAggregate.view(tasksInReview, {
  where: ({ input }) =>
    and(eq(getIn("listId"), getIn(input, "listId")), eq(getIn("stage", "_tag"), lit("InReview"))),
  select: () => ({ id: getIn("id"), title: getIn("title"), assigneeId: getIn("assigneeId") }),
})
```

A view is data: a filter and a selection, written in the expression vocabulary of ADR 0004. Both may follow references. The build:

- applies visibility rules and the soft delete filter
- types restricted fields from the model's `json` variant
- derives the indexes the view needs
- exposes the view as an MCP tool scoped by rules

Projections (read models built from events) are rejected. Measures derived from events are metrics.

### 8. Policies turn events into commands

```ts
Work.policy("closeSubtasksOnArchive", {
  description: "When a parent is archived, archive its open subtasks.",
  on: TaskArchived,
  issue: (e) => e.subtaskIds.map((id) => TaskLifecycle.Archive({ task: id })),
})
```

A policy reacts to one event and issues commands, without waiting. Work that waits, sleeps, or spans time is a workflow. A policy's commands pass through the same grants, guards, and decision log as any other command.

### 9. Files record their source

`source` replaces `owner` in Layout and the provenance vocabulary in FORGE.md.

| `source` | Created by | On rebuild |
|---|---|---|
| `kit` | The build | Rewritten. Not edited directly |
| `scaffold` | The build, once | Left alone. The team owns it |
| `team` | People | Never touched |
| `agent` | An agent, bound to a generation contract | Checked against the contract |
| `block` | A block install | Diffed on upgrade |

### 10. Kit generates harness hooks from provenance

From each file's recorded `source` and the manifest hash, kit generates:

- a pre-edit hook for coding harnesses (for example, a Claude Code `PreToolUse` hook) that blocks edits to `source: "kit"` files and names the definition file to edit instead
- a CI check that fails when a `source: "kit"` file differs from what the manifest produces

## Evidence

No type test has been run for this decision.

## Consequences

- ADR 0002 decision 1 is superseded by decision 1 above.
- Dependencies on other contexts are expressed through `consumes`, not services. The sketch's `Notifier` service becomes a `Notifications` context consuming `TaskOverdue`.
- The sketch's generic `work.Task.list` read is replaced by named queries.
- FORGE.md's provenance vocabulary and the Layout specification's `owner` are replaced by `source`.
- Blocks use the same mechanism in reverse: a block declares what it selects, and the installing context's published surface satisfies it.

## Open decisions

1. Whether reads are limited to named queries, or an aggregate may opt in to a generic list read.
2. How a query is answered when a view cannot express it: an Effect implementation against declared services, and how it is analysed.
3. Delivery transport for published events per adapter: webhook, stream, server-sent events.
4. Layout alignment: node vocabulary after ADR 0002 and this ADR, `source`, and renaming `Layout.toNarrative` to a guide for agents. To be recorded in a Layout ADR.
5. Hook formats for harnesses other than Claude Code.
