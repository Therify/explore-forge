# Kit API sketch: shared task application

Status: sketch for API evaluation. Not runnable. Every `Kit.*`, `Work.*`, `WorkGraph.*`, and `Notifications.*` call is a proposed API. Effect imports follow the 4.1.7 idioms recorded in the repo notes and are unverified against the pin.

This is the canonical example for the ADRs. ADRs state decisions and point to a section here. Examples are edited here, in place, so they describe the current design. Revised 2026-12-02 to follow `0001-model-definition-and-order.md`, `0002-relationships-lifecycle-and-guards.md`, `0003-context-contracts-and-provenance.md`, and `0004-expression-vocabulary.md`. Revised 2026-12-06 to follow ADRs 0007 to 0016: `evolve` and event construction follow ADR 0016, the ledger and groups are in sections 18 and 21, measures, objectives, and budgets are in section 19, and the cost and quantity concepts are in section 20. Every expression uses only the operators listed in ADR 0004. Where an ADR leaves a decision open, this sketch uses one option and marks it with the ADR and open decision number.

## Domain summary

- Humans and agents are contributors. An agent has its own identity and may act on behalf of a human.
- Contributors have roles and belong to a team. A team contains groups.
- Project, then task list, then task. A task may have subtasks. The parent task is the aggregate boundary.
- Stages: backlog, todo, ready for work, in progress, in review, done. Tasks can move back.
- A blocker is a kind of task. A task cannot start while any of its blockers is open.
- Model attributes can be hidden from a contributor by rule. Example: a task description hidden from agents outside a project's context groups.
- Overdue, review rejection, and recurring creation are named events. Escalation is a workflow started by an event.
- Notifications are a separate context. It consumes events that Work publishes.
- Durations and thresholds are named terms with descriptions. Every durable step states what it does.
- Tasks are soft deleted.
- Metrics: time in queue, throughput by team and by contributor.
- Governance: every guard evaluation is recorded in the ledger. Objectives: reviews approved within a service-level agreement, and cost per approved task within a budget. Model usage is priced from a rate.

## Definition order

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

## 1. Ids

```ts
// src/work/work.ids.ts
import { Kit } from "@forge/kit"

export const ContributorId = Kit.id("ctr", { generate: "uuidv7" })
export const TeamId = Kit.id("team")
export const GroupId = Kit.id("grp")
export const ProjectId = Kit.id("prj")
export const TaskListId = Kit.id("lst")
export const TaskId = Kit.id("tsk")      // default: ulid
```

- `Kit.id` returns a branded string schema with a prefix check, used for references, events, command inputs, and query contracts. `generate` selects `ulid` (default), `uuidv7`, `uuidv4`, or a custom function.
- `TaskId.key` is the identity field on the model that owns the id (section 3).
- Ids that appear in published schemas are part of the published contract.

## 2. Events, commands, queries, and terms

These are schemas. Their handling is defined after the context exists.

### Events

An event is a class that extends `Kit.event` (ADR 0015). The class is a tagged Effect schema struct. `make` builds a value. `emit` builds, validates, and logs it (section 21). Whether an event is a domain event or a ledger record follows from where it is referenced, not from how it is defined.

```ts
// src/work/task.events.ts
import { Schema as S } from "effect"

export class TaskCreated extends Kit.event("TaskCreated", {
  task: TaskId, title: S.String, listId: TaskListId, parentId: S.optional(TaskId), by: ContributorId, at: S.DateTimeUtc,
}) {}
export class TaskPlanned extends Kit.event("TaskPlanned", { task: TaskId }) {}
export class TaskUnplanned extends Kit.event("TaskUnplanned", { task: TaskId }) {}
export class TaskMadeReady extends Kit.event("TaskMadeReady", { task: TaskId }) {}
export class TaskMadeUnready extends Kit.event("TaskMadeUnready", { task: TaskId }) {}
export class TaskAssigned extends Kit.event("TaskAssigned", { task: TaskId, to: ContributorId }) {}
export class TaskClaimed extends Kit.event("TaskClaimed", { task: TaskId, by: ContributorId, at: S.DateTimeUtc }) {}
export class TaskReleased extends Kit.event("TaskReleased", { task: TaskId }) {}
export class SubmittedForReview extends Kit.event("SubmittedForReview", { task: TaskId, at: S.DateTimeUtc }) {}
export class ReviewApproved extends Kit.event("ReviewApproved", {
  task: TaskId, reviewer: ContributorId, at: S.DateTimeUtc,
}) {}
export class ReviewRejected extends Kit.event("ReviewRejected", {
  task: TaskId, reviewer: ContributorId, reason: S.String, at: S.DateTimeUtc,
}) {}
export class TaskReopened extends Kit.event("TaskReopened", { task: TaskId, at: S.DateTimeUtc }) {}
export class TaskOverdue extends Kit.event("TaskOverdue", { task: TaskId, dueAt: S.DateTimeUtc }) {}
export class RecurringTaskCreated extends Kit.event("RecurringTaskCreated", { task: TaskId, from: TaskId }) {}

// The events that change a task's state, as one union. Unconfirmed: Schema.Union taking an array (ADR 0016).
export const TaskEvent = S.Union([
  TaskCreated, TaskPlanned, TaskUnplanned, TaskMadeReady, TaskMadeUnready, TaskAssigned, TaskClaimed,
  TaskReleased, SubmittedForReview, ReviewApproved, ReviewRejected, TaskReopened,
])
export type TaskEvent = typeof TaskEvent.Type
```

Several events carry `at` in the payload. Whether `at` belongs to the payload or only to the ledger record envelope is open (ADR 0015 open question 1).

### Commands

Commands are the alphabet of the task lifecycle. Every stage change is triggered by a command.

```ts
// src/work/task.commands.ts
export const TaskCommand = Kit.commands("Task", {
  Create: { title: S.String, listId: TaskListId, parentId: S.optional(TaskId) },
  Plan: {},
  Unplan: {},
  MakeReady: {},
  MakeUnready: {},
  Assign: { to: ContributorId },
  Claim: {},
  Release: {},
  SubmitForReview: {},
  Approve: {},
  RejectReview: { reason: S.NonEmptyString },
  Reopen: {},
})
```

### Queries

A query is a read contract. Views answer queries in section 8.

```ts
// src/work/task.queries.ts
export const TaskSummary = S.Struct({
  id: TaskId,
  title: S.String,
  stage: S.String,
  assigneeId: S.optional(ContributorId),
})

export const tasksInReview = Kit.query("tasksInReview", {
  description: "Tasks in a list waiting for review.",
  input: { listId: TaskListId },
  output: S.Array(TaskSummary),
})

export const myTasks = Kit.query("myTasks", {
  description: "Open tasks assigned to the caller.",
  input: {},
  output: S.Array(TaskSummary),
})

export const escalationContacts = Kit.query("escalationContacts", {
  description: "Who to tell, in order, when a task is overdue.",
  input: { task: TaskId },
  output: S.Struct({
    assignee: S.optional(ContributorId),
    lead: ContributorId,
    owner: ContributorId,
  }),
})
```

### Terms

A term is a named business value with its meaning. Terms form the glossary of the context.

```ts
// src/work/work.terms.ts
import { Duration } from "effect"

export const AssigneeGrace = Kit.term("AssigneeGrace", {
  value: Duration.hours(24),
  description: "Time the assignee has to finish before the team lead is told.",
})

export const LeadResponseSla = Kit.term("LeadResponseSla", {
  value: Duration.hours(48),
  description: "Time the team lead has to act before the project owner is told.",
})

export const OverdueSweep = Kit.term("OverdueSweep", {
  value: Duration.minutes(15),
  description: "How often open tasks are checked against their due date.",
})
```

## 3. Models

A model is a description and a schema. The schema is an Effect `Model.Struct`, so each model has `select`, `insert`, `update`, `json`, `jsonCreate`, and `jsonUpdate` variants. It is the persisted shape: it holds ids of other models, never references to them.

```ts
// src/work/work.models.ts
import { Model } from "effect/schema"

export const Contributor = Kit.model("Contributor", {
  description: "A person or an agent who does work.",
  schema: Model.Struct({
    id: ContributorId.key,
    name: S.String,
    kind: S.Literals(["human", "agent"]),
    teamId: TeamId,
    groupIds: S.Array(GroupId),
    onBehalfOfId: S.optional(ContributorId),
  }),
})

export const Team = Kit.model("Team", {
  description: "Owns projects. The unit for metrics.",
  schema: Model.Struct({ id: TeamId.key, name: S.String, leadId: ContributorId }),
})

export const Group = Kit.model("Group", {
  description: "A subdivision of a team. Used to grant visibility.",
  schema: Model.Struct({ id: GroupId.key, name: S.String, teamId: TeamId }),
})

export const Project = Kit.model("Project", {
  description: "A body of work owned by one team.",
  schema: Model.Struct({
    id: ProjectId.key,
    name: S.String,
    teamId: TeamId,
    ownerId: ContributorId,
    contextGroupIds: S.Array(GroupId),
  }),
})

export const TaskList = Kit.model("TaskList", {
  description: "An ordered list of tasks inside a project.",
  schema: Model.Struct({ id: TaskListId.key, name: S.String, projectId: ProjectId }),
})
```

The task's lifecycle is a tagged union. Each variant carries only the data valid in that stage.

```ts
// src/work/task.model.ts
export const TaskStage = S.TaggedUnion({
  Backlog: {},
  Todo: {},
  ReadyForWork: {},
  InProgress: { startedAt: S.DateTimeUtc },
  InReview: { submittedAt: S.DateTimeUtc },
  Done: { approvedBy: ContributorId, doneAt: S.DateTimeUtc },
})

export const Task = Kit.model("Task", {
  description: "A unit of work. A task with a parent is a subtask.",
  schema: Model.Struct({
    ...Kit.SoftDelete.fields,
    ...Kit.Timestamps.fields,
    id: TaskId.key,
    title: S.String,
    description: Kit.restricted(S.String),
    kind: S.Literals(["work", "blocker"]),
    stage: TaskStage,
    priority: S.Literals(["low", "normal", "high", "urgent"]),
    dueAt: S.optional(S.DateTimeUtc),
    recurrence: S.optional(Kit.Recurrence),
    listId: TaskListId,
    parentId: S.optional(TaskId),
    assigneeId: S.optional(ContributorId),
    blockedByIds: S.Array(TaskId),
  }),
})
```

- `TaskId.key` is omitted from `jsonCreate` and `jsonUpdate`; its insert default comes from the `IdGenerator` service. Stories provide a deterministic generator.
- `stage` is omitted from `jsonCreate` and `jsonUpdate`, since only commands change it.
- `Kit.restricted` classifies a field. Its `json` variant is the value or `Kit.Redacted`; the rule that decides which is attached in section 7.
- `Kit.SoftDelete.fields` (`deletedAt`, a `Model.FieldOption`) and `Kit.Timestamps.fields` (`Model.DateTimeInsert`, `Model.DateTimeUpdate`) are `Model` fields spread into the struct. Kit does not wrap the schema.
- `Task.schema` is the aggregate's state. `Task.schema.json` is the read shape.

## 4. Contexts

A context declares its contract: what it owns, what it publishes, and what it consumes. Everything defined afterwards is checked against it.

```ts
// src/work/work.context.ts
import { Context } from "effect"

export class CurrentActor extends Context.Service<CurrentActor, {
  readonly id: string
  readonly kind: "human" | "agent"
  readonly roles: ReadonlyArray<string>
  readonly groups: ReadonlyArray<string>
}>()("work/CurrentActor") {}

export const Work = Kit.context("Work", {
  description: "Projects, task lists and tasks worked by humans and agents.",
  models: { Contributor, Team, Group, Project, TaskList, Task },
  events: {
    TaskCreated, TaskPlanned, TaskUnplanned, TaskMadeReady, TaskMadeUnready, TaskAssigned, TaskClaimed,
    TaskReleased, SubmittedForReview, ReviewApproved, ReviewRejected, TaskReopened, TaskOverdue, RecurringTaskCreated,
  },
  commands: { TaskCommand },
  queries: { tasksInReview, myTasks, escalationContacts },
  services: { CurrentActor },
  publishes: {
    queries: { tasksInReview, myTasks, escalationContacts },
    mutations: {
      Create: TaskCommand.Create,
      Claim: TaskCommand.Claim,
      SubmitForReview: TaskCommand.SubmitForReview,
      Approve: TaskCommand.Approve,
      RejectReview: TaskCommand.RejectReview,
    },
    events: {
      TaskOverdue: Kit.durable,
      ReviewApproved: Kit.durable,
    },
  },
})
```

Notifications is a second context. It consumes Work's published events and query, and translates `TaskOverdue` into its own event.

```ts
// src/notifications/notifications.context.ts
export const NotificationId = Kit.id("ntf")

export class FollowUpDue extends Kit.event("FollowUpDue", { subject: TaskId, at: S.DateTimeUtc }) {}
export class NotificationQueued extends Kit.event("NotificationQueued", {
  notification: NotificationId, recipient: ContributorId, subject: TaskId, kind: S.String,
}) {}
export class NotificationSent extends Kit.event("NotificationSent", { notification: NotificationId, at: S.DateTimeUtc }) {}
export class NotificationFailed extends Kit.event("NotificationFailed", { notification: NotificationId, reason: S.String }) {}

export const NotificationCommand = Kit.commands("Notification", {
  Queue: { recipient: ContributorId, subject: TaskId, kind: S.Literals(["overdue", "escalated", "approved"]) },
  MarkSent: {},
  MarkFailed: { reason: S.String },
})

export const NotificationStage = S.TaggedUnion({
  Queued: {},
  Sent: { sentAt: S.DateTimeUtc },
  Failed: { reason: S.String },
})

export const Notification = Kit.model("Notification", {
  description: "A message sent to a contributor about a task.",
  schema: Model.Struct({
    ...Kit.Timestamps.fields,
    id: NotificationId.key,
    recipientId: ContributorId,
    subjectId: TaskId,
    kind: S.Literals(["overdue", "escalated", "approved"]),
    stage: NotificationStage,
  }),
})

export class Mailer extends Context.Service<Mailer, {
  readonly send: (to: string, message: string) => Effect.Effect<void, MailError>
}>()("notifications/Mailer") {}

export const Notifications = Kit.context("Notifications", {
  description: "Tells people about work that needs them.",
  models: { Notification },
  events: { FollowUpDue, NotificationQueued, NotificationSent, NotificationFailed },
  commands: { NotificationCommand },
  services: { Mailer },
  consumes: {
    Work: Work.select({
      events: ["TaskOverdue", "ReviewApproved"],
      queries: ["escalationContacts"],
    }).translate({
      TaskOverdue: (e) => FollowUpDue.make({ subject: e.task, at: e.dueAt }),
    }),
  },
})
```

- `TaskOverdue` reaches Notifications as its own `FollowUpDue`. `ReviewApproved` is not translated and is handled in Work's published schema.
- Selecting an event or query that Work does not publish is a compile error. Removing `TaskOverdue` from Work's `publishes` breaks Notifications at compile time.
- Notifications may import only what it selected from Work. Layout derives the import constraints from the selection.
- Notifications is defined after Work. Contexts form a graph with no cycles.

## 5. Aggregates

An aggregate holds only what an invariant needs in one transaction. Other aggregates are held by id. Relationships use a builder generated from the context's models (ADR 0002 open decision 1). Inverses are named on the forward side (ADR 0002 open decision 2). Many-to-many across aggregates uses an array of ids (ADR 0002 open decision 3).

```ts
// src/work/work.aggregates.ts
export const ContributorAggregate = Work.aggregate("Contributor", (a) => ({
  root: a.Contributor,
  references: {
    team: a.one.Team({ from: a.Contributor.teamId, to: a.Team.id, optional: false, inverse: "members" }),
    groups: a.many.Group({ from: a.Contributor.groupIds, to: a.Group.id, inverse: "members" }),
    onBehalfOf: a.one.Contributor({ from: a.Contributor.onBehalfOfId, to: a.Contributor.id, inverse: "agents" }),
  },
}))

export const TeamAggregate = Work.aggregate("Team", (a) => ({
  root: a.Team,
  references: {
    lead: a.one.Contributor({ from: a.Team.leadId, to: a.Contributor.id, optional: false, inverse: "leads" }),
  },
}))

export const GroupAggregate = Work.aggregate("Group", (a) => ({
  root: a.Group,
  references: {
    team: a.one.Team({ from: a.Group.teamId, to: a.Team.id, optional: false, inverse: "groups" }),
  },
}))

export const ProjectAggregate = Work.aggregate("Project", (a) => ({
  root: a.Project,
  references: {
    team: a.one.Team({ from: a.Project.teamId, to: a.Team.id, optional: false, inverse: "projects" }),
    owner: a.one.Contributor({ from: a.Project.ownerId, to: a.Contributor.id, optional: false, inverse: "ownedProjects" }),
    contextGroups: a.many.Group({ from: a.Project.contextGroupIds, to: a.Group.id, inverse: "contextFor" }),
  },
}))

export const TaskListAggregate = Work.aggregate("TaskList", (a) => ({
  root: a.TaskList,
  references: {
    project: a.one.Project({ from: a.TaskList.projectId, to: a.Project.id, optional: false, inverse: "lists" }),
  },
}))
```

The parent task is the boundary. Subtasks are contained: loaded, checked, and saved with the parent. The invariants read only the root and its subtasks.

```ts
// src/work/task.aggregate.ts
import { eq, every, getIn, lit, not, oneOf, or } from "@forge/kit/expr"

export const TaskAggregate = Work.aggregate("Task", (a) => ({
  root: a.Task,
  contains: {
    subtasks: a.many.Task({ from: a.Task.id, to: a.Task.parentId }),
  },
  references: {
    list: a.one.TaskList({ from: a.Task.listId, to: a.TaskList.id, optional: false, inverse: "tasks" }),
    assignee: a.one.Contributor({ from: a.Task.assigneeId, to: a.Contributor.id, inverse: "assigned" }),
    blockedBy: a.many.Task({ from: a.Task.blockedByIds, to: a.Task.id, inverse: "blocks" }),
  },
  invariants: {
    activeWorkHasAssignee: {
      description: "A task in progress or in review has an assignee.",
      require: () =>
        or(not(oneOf(getIn("stage", "_tag"), ["InProgress", "InReview"])), not(eq(getIn("assigneeId"), lit(undefined)))),
    },
    parentClosesLast: {
      description: "A parent task reaches done only after every subtask is done.",
      require: () =>
        or(
          not(eq(getIn("stage", "_tag"), lit("Done"))),
          every(getIn("subtasks"), (s) => eq(getIn(s, "stage", "_tag"), lit("Done"))),
        ),
    },
  },
}))
```

```ts
// src/notifications/notification.aggregate.ts
export const NotificationAggregate = Notifications.aggregate("Notification", (a) => ({
  root: a.Notification,
}))
```

`recipientId` and `subjectId` hold Work ids. Notifications declares no relationships to Work's models; it reads Work only through the published `escalationContacts` query.

## 6. Graph

`Work.graph` collects every aggregate's relationships. Paths that cross aggregates are typed against it.

```ts
// src/work/work.graph.ts
export const WorkGraph = Work.graph({
  ContributorAggregate,
  TeamAggregate,
  GroupAggregate,
  ProjectAggregate,
  TaskListAggregate,
  TaskAggregate,
})

WorkGraph.path("Task", "list", "project", "team", "lead")
WorkGraph.path("Team", "members")   // inverse of Contributor.team
```

## 7. Rules

A rule is named, described, and registered. Its `check` returns an expression in the vocabulary of ADR 0004. The build reads the expression at plan time to record which fields and references the rule reads. When a rule needs a service beyond the expression roots, `check` returns an Effect that yields the expression. Every evaluation of a rule used as a guard is recorded as a `GuardEvaluated` record in the ledger (ADR 0008).

```ts
// src/work/work.rules.ts
import { and, eq, getIn, intersects, lit, none, not, or } from "@forge/kit/expr"

export const canSeeDescription = WorkGraph.rule("canSeeDescription", {
  description: "Humans see task descriptions. Agents see them only in the project's context groups.",
  over: "Task",
  check: ({ actor }) =>
    or(
      eq(getIn(actor, "kind"), lit("human")),
      intersects(getIn("list", "project", "contextGroups", "id"), getIn(actor, "groups")),
    ),
})

export const notBlocked = WorkGraph.rule("notBlocked", {
  description: "A task cannot start while any blocker is open.",
  over: "Task",
  check: () =>
    none(getIn("blockedBy"), (b) => not(eq(getIn(b, "stage", "_tag"), lit("Done")))),
})

export const isAssigneeOrUnassigned = WorkGraph.rule("isAssigneeOrUnassigned", {
  description: "Only the assignee, or anyone when no one is assigned, may claim a task.",
  over: "Task",
  check: ({ actor }) =>
    or(eq(getIn("assigneeId"), lit(undefined)), eq(getIn("assigneeId"), getIn(actor, "id"))),
})

export const independentReview = WorkGraph.rule("independentReview", {
  description: "A contributor does not review their own work, and an agent's work is reviewed by a human.",
  over: "Task",
  check: ({ actor }) =>
    and(
      not(eq(getIn("assignee", "id"), getIn(actor, "id"))),
      or(eq(getIn("assignee", "kind"), lit("human")), eq(getIn(actor, "kind"), lit("human"))),
    ),
})

// The classified field from section 3 is governed by a rule
WorkGraph.visibility("Task", { description: canSeeDescription })
```

`notBlocked` reads referenced aggregates, so it is a guard checked at command time, not an invariant.

## 8. Lifecycle, views, and policies

### Lifecycle

The lifecycle is the transition table. Edges are keyed by stage, then command. Each edge names a literal target, so the edge set is data. Handlers return events, which must be declared in the context's `events`. Events are built with `make` (ADR 0016).

```ts
// src/work/task.lifecycle.ts
import { to, when } from "@forge/kit/lifecycle"

export const TaskLifecycle = TaskAggregate.lifecycle({
  field: "stage",
  commands: TaskCommand,
  context: { blockers: "blockedBy", assignee: "assignee" },
  traits: [Kit.softDelete()],
})({
  initial: "Backlog",
  create: {
    Create: ({ input, actor, now, id }) => [
      TaskCreated.make({
        task: id, title: input.title, listId: input.listId, parentId: input.parentId, by: actor.id, at: now,
      }),
    ],
  },
  states: {
    Backlog: {
      on: {
        Plan: to("Todo", ({ id }) => [TaskPlanned.make({ task: id })]),
      },
    },
    Todo: {
      on: {
        Unplan: to("Backlog", ({ id }) => [TaskUnplanned.make({ task: id })]),
        MakeReady: to("ReadyForWork", ({ id }) => [TaskMadeReady.make({ task: id })]),
        Assign: to("Todo", ({ id, input }) => [TaskAssigned.make({ task: id, to: input.to })]),
      },
    },
    ReadyForWork: {
      on: {
        MakeUnready: to("Todo", ({ id }) => [TaskMadeUnready.make({ task: id })]),
        Assign: to("ReadyForWork", ({ id, input }) => [TaskAssigned.make({ task: id, to: input.to })]),
        Claim: when([notBlocked, isAssigneeOrUnassigned], "InProgress", ({ id, actor, now }) =>
          [TaskClaimed.make({ task: id, by: actor.id, at: now })]),
      },
    },
    InProgress: {
      on: {
        Release: to("ReadyForWork", ({ id }) => [TaskReleased.make({ task: id })]),
        SubmitForReview: to("InReview", ({ id, now }) => [SubmittedForReview.make({ task: id, at: now })]),
      },
    },
    InReview: {
      on: {
        Approve: when(independentReview, "Done", ({ id, actor, now }) =>
          [ReviewApproved.make({ task: id, reviewer: actor.id, at: now })]),
        RejectReview: when(independentReview, "InProgress", ({ id, actor, input, now }) =>
          [ReviewRejected.make({ task: id, reviewer: actor.id, reason: input.reason, at: now })]),
      },
    },
    Done: {
      on: {
        Reopen: to("InProgress", ({ id, now }) => [TaskReopened.make({ task: id, at: now })]),
      },
    },
  },
})
```

- `Kit.softDelete()` adds `Archive` and `Restore` from every live stage and a default filter on every read. It requires `Kit.SoftDelete.fields` on the root schema; without them the trait is a compile error.
- `TaskAssigned` is emitted from two edges with different targets. Its `evolve` case preserves the stage, so both edges check.
- A command sent in a stage with no matching edge fails with `InvalidTransition`.

`evolve` maps each event to the next state. It is an exhaustive `Match` over the event union, written as a standalone function and tested on its own, and it changes state through optics (ADR 0016). Adding an event to `TaskEvent` is a compile error until the new case exists. The build runs `evolve` for every edge, with sample states drawn by `Arbitrary.schema`, and checks that the result is the edge's target variant.

```ts
// src/work/task.evolve.ts
import { Match, Optic, pipe } from "effect"

const stage = Optic.id<Task>().key("stage")
const assignee = Optic.id<Task>().key("assigneeId")

export const evolve = (task: Task, event: TaskEvent): Task =>
  Match.value(event).pipe(
    Match.tagsExhaustive({
      TaskCreated: (e) =>
        Task.make({
          id: e.task, title: e.title, listId: e.listId, parentId: e.parentId,
          description: "", kind: "work", priority: "normal",
          stage: TaskStage.Backlog(), blockedByIds: [], createdAt: e.at, updatedAt: e.at,
        }),
      TaskPlanned: () => stage.modify(() => TaskStage.Todo())(task),
      TaskUnplanned: () => stage.modify(() => TaskStage.Backlog())(task),
      TaskMadeReady: () => stage.modify(() => TaskStage.ReadyForWork())(task),
      TaskMadeUnready: () => stage.modify(() => TaskStage.Todo())(task),
      TaskAssigned: (e) => assignee.modify(() => e.to)(task),
      TaskClaimed: (e) =>
        pipe(
          task,
          assignee.modify(() => e.by),
          stage.modify(() => TaskStage.InProgress({ startedAt: e.at })),
        ),
      TaskReleased: () =>
        pipe(
          task,
          assignee.modify(() => undefined),
          stage.modify(() => TaskStage.ReadyForWork()),
        ),
      SubmittedForReview: (e) => stage.modify(() => TaskStage.InReview({ submittedAt: e.at }))(task),
      ReviewApproved: (e) => stage.modify(() => TaskStage.Done({ approvedBy: e.reviewer, doneAt: e.at }))(task),
      ReviewRejected: (e) => stage.modify(() => TaskStage.InProgress({ startedAt: e.at }))(task),
      TaskReopened: (e) => stage.modify(() => TaskStage.InProgress({ startedAt: e.at }))(task),
    }),
  )
```

The authoring API for `evolve` (a map keyed by event tag that compiles to a `Match`, a `Match` function as above, or both) is open (ADR 0016 open question 1). `Match.tagsExhaustive`, `Task.make`, and applying `Optic.key` to an optional field are unconfirmed against `effect@4.1.7`.

The Notifications lifecycle is smaller:

```ts
// src/notifications/notification.lifecycle.ts
export const NotificationLifecycle = NotificationAggregate.lifecycle({
  field: "stage",
  commands: NotificationCommand,
})({
  initial: "Queued",
  create: {
    Queue: ({ input, id }) => [
      NotificationQueued.make({ notification: id, recipient: input.recipient, subject: input.subject, kind: input.kind }),
    ],
  },
  states: {
    Queued: {
      on: {
        MarkSent: to("Sent", ({ id, now }) => [NotificationSent.make({ notification: id, at: now })]),
        MarkFailed: to("Failed", ({ id, input }) => [NotificationFailed.make({ notification: id, reason: input.reason })]),
      },
    },
  },
})
```

### Command execution

1. Resolve the actor's grant for the command.
2. Find the edge for the current stage and command. None: `InvalidTransition`.
3. Evaluate the edge's guards in order. Record each evaluation as a `GuardEvaluated` record in the ledger.
4. Run the handler. It returns events.
5. Apply `evolve` for each event.
6. Check the aggregate's invariants.
7. The pattern and store adapters commit the state and events as one transaction. The relation between this commit and the ledger append is open (ADR 0008 open question 1).

A guard evaluation is recorded as:

```ts
GuardEvaluated {
  rule: "notBlocked", command: "Claim", aggregate: "Task", id: "tsk_1", actor: "ctr_ada",
  outcome: "denied", reads: { "blockedBy.stage._tag": ["InProgress"] }, at,
}
// Span tree: Task.Claim > guard notBlocked > guard isAssigneeOrUnassigned > decide > evolve > commit
```

### Views

A view answers a query from aggregate state. It is data: a filter and a field selection, over fields and graph paths.

```ts
// src/work/task.views.ts
import { and, eq, getIn, lit, not } from "@forge/kit/expr"

const summary = () => ({
  id: getIn("id"),
  title: getIn("title"),
  stage: getIn("stage", "_tag"),
  assigneeId: getIn("assigneeId"),
})

TaskAggregate.view(tasksInReview, {
  where: ({ input }) =>
    and(eq(getIn("listId"), getIn(input, "listId")), eq(getIn("stage", "_tag"), lit("InReview"))),
  select: summary,
})

TaskAggregate.view(myTasks, {
  where: ({ actor }) =>
    and(eq(getIn("assigneeId"), getIn(actor, "id")), not(eq(getIn("stage", "_tag"), lit("Done")))),
  select: summary,
})

TaskAggregate.view(escalationContacts, {
  where: ({ input }) => eq(getIn("id"), getIn(input, "task")),
  select: () => ({
    assignee: getIn("assigneeId"),
    lead: getIn("list", "project", "team", "lead", "id"),
    owner: getIn("list", "project", "owner", "id"),
  }),
})
```

For each view the build applies visibility rules and the soft delete filter, types restricted fields from the `json` variant, derives the indexes the view needs, and exposes the view as an MCP tool scoped by rules. Reads are named queries only (ADR 0003 open decision 1).

### Policies

A policy reacts to one event by issuing commands, without waiting.

```ts
// src/notifications/notification.policies.ts
export const confirmApproval = Notifications.policy("confirmApproval", {
  description: "When work is approved, tell the assignee.",
  on: Work.events.ReviewApproved,
  issue: (e, { query }) =>
    Effect.gen(function* () {
      const contacts = yield* query(escalationContacts, { task: e.task })
      return contacts.assignee
        ? [NotificationCommand.Queue({ recipient: contacts.assignee, subject: e.task, kind: "approved" })]
        : []
    }),
})
```

`ReviewApproved` is consumed without translation, so the policy receives Work's published schema. A policy's commands pass through the same grants, guards, and decision log as any other command.

## 9. Roles

Roles grant commands by value (ADR 0002 open decision 4). A command that does not exist is a compile error.

```ts
// src/work/work.roles.ts
export const member = Work.role("member", {
  description: "Creates tasks and works them up to review.",
  grants: [
    TaskCommand.Create, TaskCommand.Plan, TaskCommand.Unplan, TaskCommand.MakeReady,
    TaskCommand.MakeUnready, TaskCommand.Claim, TaskCommand.Release, TaskCommand.SubmitForReview,
  ],
})

export const reviewer = Work.role("reviewer", {
  extends: member,
  description: "Approves or rejects work in review.",
  grants: [TaskCommand.Approve, TaskCommand.RejectReview, TaskCommand.Reopen],
})

export const lead = Work.role("lead", {
  extends: reviewer,
  description: "Assigns work and archives tasks.",
  grants: [TaskCommand.Assign, TaskLifecycle.Archive, TaskLifecycle.Restore],
})
```

## 10. Workflows

Workflows have two forms that share the same primitives: `step`, `sleep`, `signal`, `send`. The effectful form is the default. Both run on `effect/workflow` unless another engine is specified. `describe` is required on every durable step.

Escalation belongs to Notifications. It starts on the translated `FollowUpDue`, waits for Work's published `ReviewApproved`, and reads contacts through Work's published `escalationContacts` query.

### 10a. Effectful form (default)

The outer Effect declares the steps, signals, and queries the workflow uses. Kit reads that inventory at plan time. The inner Effect is ordinary Effect code that is durable at each yield.

```ts
// src/notifications/escalation.workflow.ts
import { Effect, Option } from "effect"
import { W } from "@forge/kit/workflow"

export const escalateOverdue = Notifications.workflow("escalateOverdue", {
  description: "Notify up the chain until the work is approved.",
  on: FollowUpDue,
  run: Effect.gen(function* () {
    const notify = yield* W.step("notify", NotificationCommand.Queue)
    const approved = yield* W.signal(Work.events.ReviewApproved)
    const contacts = yield* W.query(escalationContacts)

    return (event) =>
      Effect.gen(function* () {
        const who = yield* contacts({ task: event.subject })

        if (who.assignee) {
          yield* notify({
            input: { recipient: who.assignee, subject: event.subject, kind: "overdue" },
            describe: "Tell the assignee the task is overdue",
          })
        }

        const done = yield* approved.await({
          match: (e) => e.task === event.subject,
          timeout: AssigneeGrace,
          describe: "Wait for the work to be approved",
        })
        if (Option.isSome(done)) return

        yield* notify({
          input: { recipient: who.lead, subject: event.subject, kind: "escalated" },
          describe: "Escalate to the team lead",
        })

        yield* W.sleep(LeadResponseSla, {
          describe: "Give the team lead time to respond",
        })

        yield* notify({
          input: { recipient: who.owner, subject: event.subject, kind: "escalated" },
          describe: "Escalate to the project owner",
        })
      })
  }),
})
```

`FollowUpDue` comes from a `durable` published event, so durable execution is valid. Triggering the workflow from an `ephemeral` event would be a build error.

### 10b. Declared form

The same workflow with its control flow written as data.

```ts
export const escalateOverdueDeclared = Notifications.flow("escalateOverdue", {
  description: "Notify up the chain until the work is approved.",
  on: FollowUpDue,
  run: ({ event, query }) => {
    const subject = getIn(event, "subject")
    const who = query(escalationContacts, { task: subject })
    return [
      W.step("notifyAssignee", queue(getIn(who, "assignee"), subject, "overdue"), {
        describe: "Tell the assignee the task is overdue",
      }),
      W.waitFor(Work.events.ReviewApproved, {
        match: (e) => eq(getIn(e, "task"), subject),
        timeout: AssigneeGrace,
        describe: "Wait for the work to be approved",
        onTimeout: [
          W.step("notifyLead", queue(getIn(who, "lead"), subject, "escalated"), {
            describe: "Escalate to the team lead",
          }),
          W.sleep(LeadResponseSla, {
            describe: "Give the team lead time to respond",
          }),
          W.step("notifyOwner", queue(getIn(who, "owner"), subject, "escalated"), {
            describe: "Escalate to the project owner",
          }),
        ],
      }),
    ]
  },
})
```

### 10c. Delivery

Sending is a workflow over the Notifications lifecycle, so retries and failures are durable and recorded.

```ts
export const deliver = Notifications.workflow("deliver", {
  description: "Send a queued notification and record the outcome.",
  on: NotificationQueued,
  run: Effect.gen(function* () {
    const send = yield* W.step("send", sendMail)
    const markSent = yield* W.step("markSent", NotificationCommand.MarkSent)
    const markFailed = yield* W.step("markFailed", NotificationCommand.MarkFailed)

    return (event) =>
      send({ to: event.recipient, notification: event.notification, describe: "Send the message" }).pipe(
        Effect.andThen(markSent({ notification: event.notification, describe: "Record that it was sent" })),
        Effect.catchTag("MailError", (e) =>
          markFailed({ notification: event.notification, input: { reason: e.message }, describe: "Record the failure" })),
      )
  }),
})
```

### 10d. Schedules and recurrence

```ts
// src/work/task.schedules.ts
import { and, eq, getIn, lit, lt, not, now } from "@forge/kit/expr"

export const detectOverdue = Work.schedule("detectOverdue", {
  description: "Emit TaskOverdue once for each open task past its due date.",
  every: OverdueSweep,
  over: TaskAggregate,
  where: () => and(lt(getIn("dueAt"), now()), not(eq(getIn("stage", "_tag"), lit("Done")))),
  emit: (task) => TaskOverdue.make({ task: task.id, dueAt: task.dueAt }),
  once: true,
})

export const recur = Work.recurrence("recur", {
  description: "Create the next task when a recurring task comes due.",
  over: TaskAggregate,
  by: "recurrence",
  issue: TaskCommand.Create,
  emit: (next, previous) => RecurringTaskCreated.make({ task: next.id, from: previous.id }),
})
```

### 10e. Stories

A story runs a workflow or command in memory and asserts the outcome. Each story yields one scenario in the generated narrative. Stories always run on the in-memory Effect engine with a virtual clock and a deterministic `IdGenerator`, whatever engine the workflow deploys to. Queries consumed from another context are stubbed with `given`.

```ts
// src/notifications/escalation.stories.ts
export const assigneeDoesNotFinish = Notifications.story("The assignee does not finish in time", {
  of: escalateOverdue,
  given: [
    W.answers(escalationContacts, { assignee: "ctr_ada", lead: "ctr_lin", owner: "ctr_sam" }),
    FollowUpDue.make({ subject: "tsk_1", at }),
  ],
  when: W.advance(AssigneeGrace),
  then: [queued("ctr_ada", "overdue"), queued("ctr_lin", "escalated")],
})

export const approvedInTime = Notifications.story("The work is approved in time", {
  of: escalateOverdue,
  given: [
    W.answers(escalationContacts, { assignee: "ctr_ada", lead: "ctr_lin", owner: "ctr_sam" }),
    FollowUpDue.make({ subject: "tsk_1", at }),
  ],
  when: ReviewApproved.make({ task: "tsk_1", reviewer: "ctr_lin", at }),
  then: [queued("ctr_ada", "overdue"), W.completed()],
})

// src/work/task.stories.ts
export const blockedTaskCannotStart = Work.story("A blocked task cannot be claimed", {
  of: TaskLifecycle,
  given: [taskInStage("tsk_1", "ReadyForWork"), blockedBy("tsk_1", "tsk_2", "InProgress")],
  when: TaskCommand.Claim({ task: "tsk_1" }),
  then: [W.denied(notBlocked), stageIs("tsk_1", "ReadyForWork")],
})
```

## 11. Metrics

Metrics measure lifecycle variants and decisions. Dimensions are graph paths.

```ts
// src/work/work.metrics.ts
import { m } from "@forge/kit/metric"

const byTeamAndContributor = {
  team: WorkGraph.path("Task", "list", "project", "team"),
  contributor: WorkGraph.path("Task", "assignee"),
}

export const timeInQueue = Work.metric("timeInQueue", {
  description: "Time a task waits in ready for work before it is claimed.",
  measure: m.duration({
    from: m.entered(TaskLifecycle, "ReadyForWork"),
    to: m.entered(TaskLifecycle, "InProgress"),
  }),
  dimensions: byTeamAndContributor,
})

export const throughput = Work.metric("throughput", {
  description: "Tasks reaching done per week.",
  measure: m.count(m.entered(TaskLifecycle, "Done")),
  per: "week",
  dimensions: byTeamAndContributor,
})

export const blockedClaims = Work.metric("blockedClaims", {
  description: "Claims denied because the task had an open blocker.",
  measure: m.count(m.denied(notBlocked)),
  per: "week",
  dimensions: { team: WorkGraph.path("Task", "list", "project", "team") },
})
```

`blockedClaims` reads the `GuardEvaluated` records in the ledger.

## 12. Generation contract

```ts
// src/work/task.agents.ts
export const SubtaskDraft = S.Struct({
  title: S.String,
  acceptance: S.Array(S.String),
})

export const gatherRequirements = Work.generate("gatherRequirements", {
  description: "Turn a backlog task into subtasks with acceptance criteria.",
  input: { task: TaskId },
  reads: { Task: ["title", "description"] },
  output: S.Array(SubtaskDraft),
  mayIssue: [TaskCommand.Create],
  guarantees: {
    maxCommands: 10,
    createdIn: "Backlog",
    approval: "human",
  },
  model: Kit.modelRef("default"),
})
```

`reads` is subject to rules. If `canSeeDescription` fails for the agent, the contract receives the description as `Kit.Redacted`.

## 13. Configuration

```ts
// kit.config.ts
import { Kit, Layout } from "@forge/kit"
import { Work } from "./src/work/work.context"
import { Notifications } from "./src/notifications/notifications.context"

export default Kit.define({
  contexts: [Work, Notifications],
  layout: Layout.hexagonal({ root: "src" }),
  target: Kit.target.domain(),
  workflows: { engine: Kit.workflow.effect() },
  outputs: ["code", "narrative", "tests", "diagrams", "semantic", "knowledge", "evidence", "changelog"],
  provenance: true,
  hooks: ["claude-code", "ci"],
})
```

A single workflow can name a different engine with `engine: Kit.workflow.<name>()`.

## 14. Output on disk

Every output derives from one manifest and carries its hash. Each file records its `source`: `kit` (rewritten every build), `scaffold` (created once), `team`, `agent`, or `block`. The tree below is what `Layout.hexagonal` projects from the manifest.

```
src/work/
  work.ids.ts                  team
  task.events.ts               team
  task.commands.ts             team
  task.queries.ts              team
  work.terms.ts                team
  work.models.ts               team
  task.model.ts                team
  work.context.ts              team
  work.aggregates.ts           team
  task.aggregate.ts            team
  work.graph.ts                team
  work.rules.ts                team
  task.lifecycle.ts            team
  task.evolve.ts               team
  task.views.ts                team
  work.roles.ts                team
  task.schedules.ts            team
  task.stories.ts              team
  work.metrics.ts              team
  work.measures.ts             team
  work.objectives.ts           team
  work.usage.ts                team
  _kit/
    work.manifest.json         kit: full business graph
    work.graph.json            kit: collected relationships and inverses
    task.lifecycle.json        kit: edge set and evolution graph
    work.published.json        kit: published queries, mutations, and events with versions
    work.client.ts             kit: typed client for the published surface
    work.mcp.ts                kit: agent tools, scoped by rules
    work.provenance.json       kit: source of every file
    work.evidence.json         kit: plan-time rule, field, and lifecycle report
    state/
      work.state.json          kit: the kit portion of Alchemy state, with the manifest hash
    narrative/
      task.feature             kit: commands, guards, and invariants
      glossary.md              kit: terms and descriptions
    diagrams/
      work.graph.mermaid       kit: aggregates, contains, and references
      task.lifecycle.mermaid   kit: lifecycle edges labelled by command
    tests/
      task.lifecycle.test.ts   kit: each edge, and InvalidTransition off every edge
      task.evolve.test.ts      kit: each event yields its edge's target variant
      task.guards.test.ts      kit: each guard denies and records the decision
      task.invariants.test.ts  kit: each invariant holds
      task.views.test.ts       kit: each view applies visibility and soft delete
    semantic/
      work.metrics.json        kit: measures and dimensions
    knowledge/
      work.ontology.json       kit: models, relationships, terms
  ports/
    task.port.ts               scaffold
  adapters/
    task.domain.adapter.ts     scaffold: dispatches to Alchemy Domain
  agents/
    gather-requirements.ts     agent: bound to its contract
src/notifications/
  notifications.context.ts     team
  notification.aggregate.ts    team
  notification.lifecycle.ts    team
  notification.policies.ts     team
  escalation.workflow.ts       team
  escalation.stories.ts        team
  _kit/
    notifications.manifest.json kit
    work.selection.ts          kit: typed view of what Notifications selected from Work
    narrative/
      escalate-overdue.feature kit: one scenario per story
    diagrams/
      escalate-overdue.mermaid kit: sequence, from flow or story
_kit/
  context-map.mermaid          kit: contexts, what each publishes, and who consumes it
  changelog.md                 kit: changes to published contracts since the last build
  impact.json                  kit: consumers affected by each change
.claude/
  settings.json                kit: PreToolUse hook blocking edits to source "kit" files
.github/workflows/
  kit-check.yml                kit: fails when a source "kit" file differs from the manifest
```

The build fails on: an unreachable stage, an edge that can never fire, an `evolve` whose result is not the edge's target variant, an event with no `evolve` case, a command with no edge, a data-dependent branch in `evolve`, an event or query used without being declared or consumed, a durable workflow triggered by an ephemeral event, or an incompatible change to a published schema without a new version.

## 15. Client usage

The client exposes the published surface: queries and mutations. Events are delivered to consuming contexts, not called.

```ts
const work = yield* WorkClient

yield* work.RejectReview({ task: taskId, reason: "Missing tests" })

yield* work.Claim({ task: taskId }).pipe(
  Effect.catchTag("InvalidTransition", (e) => Effect.log(`${e.command} is not allowed in ${e.stage}`)),
  Effect.catchTag("GuardDenied", (e) => Effect.log(`Denied by ${e.rule}`)),
)

const inReview = yield* work.tasksInReview({ listId })
const mine = yield* work.myTasks({})
```

| Published | HTTP |
|---|---|
| `tasksInReview`, `myTasks`, `escalationContacts` | `GET /work/tasks-in-review`, `GET /work/my-tasks`, `GET /work/escalation-contacts` |
| `Create`, `Claim`, `SubmitForReview`, `Approve`, `RejectReview` | `POST /work/create`, `POST /work/claim`, and so on |
| `TaskOverdue`, `ReviewApproved` | Delivered to consumers |

Reads return the `json` variant, where `description` is typed `string | Kit.Redacted` for every caller.

## 16. Generated narrative

From the `escalateOverdue` workflow, its terms, and its stories:

```gherkin
Feature: Escalate overdue tasks
  Notify up the chain until the work is approved.

  Scenario: The assignee does not finish in time
    Given a task is overdue
    When the assignee is told the task is overdue
    And the assignee grace period (24 hours) passes without approval
    Then the team lead is told
    And the team lead has the lead response SLA (48 hours) to respond

  Scenario: The work is approved in time
    Given a task is overdue
    When the assignee is told the task is overdue
    And the work is approved within the assignee grace period (24 hours)
    Then nothing further happens
```

From the `RejectReview` edge, its guard, and its target:

```gherkin
Feature: Reject reviewed work
  Send reviewed work back to in progress with a reason.

  Scenario: A reviewer rejects another contributor's work
    Given a task in review
    And the actor has the reviewer role
    And the actor is not the assignee
    When the actor rejects the review with a reason
    Then the task moves to in progress
    And a ReviewRejected event is recorded with the reason

  Scenario: A contributor tries to reject their own work
    Given a task in review
    And the actor is the assignee
    When the actor rejects the review
    Then the command is refused by the independent review rule
    And the decision is recorded

  Scenario: An agent tries to reject another agent's work
    Given a task in review assigned to an agent
    And the actor is an agent
    When the actor rejects the review
    Then the command is refused by the independent review rule
    And the decision is recorded

  Scenario: A task not in review cannot be rejected
    Given a task in progress
    When the actor rejects the review
    Then the command is refused as an invalid transition
```

From the `blockedTaskCannotStart` story:

```gherkin
Feature: Claim a task
  Take a task that is ready for work.

  Scenario: A blocked task cannot be claimed
    Given a task ready for work
    And it is blocked by a task in progress
    When a contributor claims the task
    Then the claim is refused by the not blocked rule
    And the decision is recorded
    And the task stays ready for work
```

## 17. Generated diagrams

From the edges of `TaskLifecycle`, labelled by command and guard:

```mermaid
stateDiagram-v2
  [*] --> Backlog: Create
  Backlog --> Todo: Plan
  Todo --> Backlog: Unplan
  Todo --> ReadyForWork: MakeReady
  Todo --> Todo: Assign
  ReadyForWork --> Todo: MakeUnready
  ReadyForWork --> ReadyForWork: Assign
  ReadyForWork --> InProgress: Claim [notBlocked, isAssigneeOrUnassigned]
  InProgress --> ReadyForWork: Release
  InProgress --> InReview: SubmitForReview
  InReview --> Done: Approve [independentReview]
  InReview --> InProgress: RejectReview [independentReview]
  Done --> InProgress: Reopen
```

From each context's `publishes` and `consumes`:

```mermaid
flowchart LR
  Work -- "TaskOverdue v1 (durable), translated to FollowUpDue" --> Notifications
  Work -- "ReviewApproved v1 (durable)" --> Notifications
  Notifications -- "escalationContacts (query)" --> Work
```

## 18. Governance: the ledger, consumers, and roles

The stack declares the ledger next to `state` (ADR 0008). The local file store serves development and CI. A production stage that resolves to it fails the build.

```ts
// alchemy.run.ts
export default Alchemy.Stack("work", {
  providers: Cloudflare.providers(),
  state: Cloudflare.state(),
  ledger: Kit.ledger(Cloudflare.ledgerStore()), // local file in development and CI
}, Effect.gen(function* () { /* ... */ }))
```

Audit is a ledger consumer (ADR 0009). It reads the guard records of section 8 and keeps its own checkpoint.

```ts
// src/work/work.governance.ts
export const AuditConsumer = Kit.ledgerConsumer("audit", {
  records: [DecisionRecorded, GuardEvaluated, OutcomeRecorded, AttemptRecorded],
  handler: writeAuditIndex, // idempotent, keyed by global position
})
```

Application code only logs. A function or service boundary names the group, and the router sends the record to the transports the group declares (ADR 0010).

```ts
// src/work/task.service.ts
const claim = Effect.fn("Task.claim")(
  function* (id: TaskId) {
    yield* Effect.logInfo("claim requested")
    // ...
  },
  Governance.group("claims"),
)

export const TaskServiceLive = Governance.boundary(TaskService, { group: "claims" })

// groups, in the router configuration
groups: {
  app:    { transports: ["console", "otlp"], delivery: "best-effort" },
  claims: { transports: ["otlp"], delivery: "best-effort" },
  audit:  { transports: ["ledger", "otlp"], delivery: "best-effort", reconcile: Reconcile.against(AggregateEvents) },
  phi:    { transports: ["ledger"], delivery: "acknowledged" },
}
```

Log commands are granted to roles by value, with a scope over the ledger (ADR 0012). The scope syntax below is illustrative.

```ts
// src/work/work.governance.roles.ts
export const auditor = Work.role("auditor", {
  grants: [Log.Read(Scope.records(DecisionRecorded, GuardEvaluated)), Log.Export(Scope.records(DecisionRecorded, GuardEvaluated))],
})
export const operator = Work.role("operator", {
  grants: [Log.Read(Scope.writer(ownFactory)), Log.Replay("exact", Scope.writer(ownFactory))],
})
```

## 19. Measures, objectives, and budgets

A measure reads raw records and declares the schemas it reads and its result schema (ADR 0013). The measures below read events from section 2 and the priced cost record of section 20. `m.elapsed`, `m.sum`, `m.count`, and `m.per` are proposed primitives. Each takes a `Reducer` for the schema of the field it reads.

```ts
// src/work/work.measures.ts
export const timeToApproval = Work.measure("timeToApproval", {
  description: "Time from submission for review to approval.",
  reads: { start: SubmittedForReview, end: ReviewApproved },
  by: "task",
  calculate: m.elapsed({ from: "start.at", to: "end.at" }),
  result: S.Duration,
})

export const costPerApprovedTask = Work.measure("costPerApprovedTask", {
  description: "Effective cost incurred per task that reaches approval.",
  reads: { cost: CostPriced, approved: ReviewApproved },
  calculate: m.per(m.sum("cost.cost"), m.count("approved")),
  result: Cost.schema("USD"),
})
```

`SubmittedForReview` and `ReviewApproved` carry `at` in their payloads. Whether a measure reads that field or the `at` of the ledger record envelope is open (ADR 0015 open question 1). A measure that joins records from different writers inherits the clock difference between them (ADR 0013 open question 2).

A service-level agreement is a `require` objective over a duration measure. A budget is a `require` objective over a cost measure. The threshold is a `Kit.term` whose schema equals the measure's result schema, so a duration measure cannot be compared with a cost term. The window is the objective window of ADR 0005 decision 3.

```ts
// src/work/work.objectives.ts
export const ReviewSla = Kit.term("ReviewSla", {
  value: Duration.hours(24),
  description: "Time a task may wait in review before it is approved.",
})

export const MaxApprovedTaskCost = Kit.term("MaxApprovedTaskCost", {
  value: Cost.of("USD", "1.50"), // major units in, minor units stored
  description: "Most a task may cost on average before it reaches approval.",
})

export const reviewsAreTimely = Work.objective("reviewsAreTimely", {
  description: "Reviews finish within the service-level agreement for nearly every task.",
  characteristic: "performance-efficiency",
  indicator: timeToApproval,
  require: o.below(ReviewSla, { percentile: 95 }),
  target: 0.99,
  window: o.rolling(Duration.days(28)),
  budgeting: o.occurrences(), // the error-budget method
})

export const tasksAreAffordable = Work.objective("tasksAreAffordable", {
  description: "Average cost per approved task stays within the cost budget.",
  characteristic: "cost",
  indicator: costPerApprovedTask,
  require: o.atMost(MaxApprovedTaskCost),
})
```

A breach is a ledger record. A policy reacts to it with a command. Whether `ObjectiveBreached` is an event that the context owns or consumes, as section 8 requires of a policy's trigger, is open (ADR 0013 open question 5).

```ts
// src/notifications/breach.policies.ts
export const notifyOnBreach = Notifications.policy("notifyOnBreach", {
  description: "When an objective is breached, tell the owner.",
  on: ObjectiveBreached,
  issue: (e) => [BreachCommand.NotifyOwner({ objective: e.objective })], // BreachCommand is declared in Notifications
})
```

Blocking admission against a cost measure is an optional Governance gate. It is not sketched here, because its admission mode is open (ADR 0013 open question 1).

## 20. Concepts: usage, rate, cost, and period

Model usage is recorded as a quantity of a unit. A rate prices it. The only crossing from quantity to cost is `Rate.apply` (ADR 0014). The rate below is illustrative and is not a provider price.

```ts
// src/work/work.usage.ts
export class UsageRecorded extends Kit.event("UsageRecorded", {
  task: TaskId,
  usage: Quantity.schema(Unit.token.input),
}) {}

export class CostPriced extends Kit.event("CostPriced", {
  task: TaskId,
  rate: S.Struct({ id: S.String, version: S.String }),
  cost: Cost.schema("USD"),
}) {}

const inputRate = Rate.of(Unit.token.input, Cost.of("USD", "0.000003"))

const priced = Rate.apply(inputRate, Quantity.of(Unit.token.input, 12000)) // Cost<"USD">
// Quantity and Cost are not assignable to one another. Rounding and billing increments are billing rules
// that apply after Rate.apply, and are not part of either type.
```

A priced record carries the rate identity and version. Replaying the recorded quantities under a different rate version is a counterfactual run (ADR 0011). The open questions on token budgets across models, the FHIR period codec, the scale cap, and the rate source are in ADR 0014.

## 21. Event emission and wire names

A fact outside an aggregate reaches the ledger through `emit` (ADR 0015). `emit` builds the value, validates it against the schema, and logs it through Effect logging with the event name and group as annotations.

```ts
// src/work/work.usage.ts
yield* CostPriced.emit({
  task,
  rate: { id: "model.input", version: "2026-12-01" },
  cost: priced,
})
```

The class tag is the identity in TypeScript and in `Match`. The wire name is derived at the transport boundary as `{context}.{snake_case(tag)}`.

| Tag | Context | Wire name |
|---|---|---|
| `TaskClaimed` | `Work` | `work.task_claimed` |
| `CostPriced` | `Work` | `work.cost_priced` |
| `FollowUpDue` | `Notifications` | `notifications.follow_up_due` |

The ledger record `type` stays the stable tag. An annotation on the event overrides the derived name, and the build fails when two events derive the same wire name. Field names map to attribute names mechanically (`task` stays `task`); a mapping such as `matchId` to `match.id` needs author intent and is open (ADR 0015 open question 2).
