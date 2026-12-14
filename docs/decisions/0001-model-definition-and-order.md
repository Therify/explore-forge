# ADR 0001: Model definition and definition order

- Status: Proposed
- Date: 2026-12-01
- Revised: 2026-12-02. Decision 2: the `schema` slot takes an Effect `Model.Struct`. Open decision 4 resolved.
- Deciders: Warren Sadler
- Cites: ADR 0000 (F1, F9, N5)

## Context

The first API sketch (`kit-todo-sketch.md`, section 2) created the bounded context first and defined models on it with `Work.model(...)`. Each model had a `fields` key and an inline `links` key that referenced other models lazily.

Writing models by hand against that shape showed two problems. Objects created from the context had weak type support, because the context's type was fixed before any model existed. The `fields` key duplicated what an Effect `Schema.Struct` already provides.

## Decision

### 1. Models are defined before the context

Models are standalone values. The context registers them. Everything created from the context afterwards (aggregates, commands, rules, roles) is typed against the registered models.

```ts
const Task = Kit.model("Task", { ... })
const TaskList = Kit.model("TaskList", { ... })

const Work = Kit.context("Work", {
  models: { Task, TaskList },
  services: { CurrentActor },
})
```

### 2. A model is a description and a schema

```ts
import { Model } from "effect/schema"

const Task = Kit.model("Task", {
  description: "A unit of work. A task with a parent is a subtask.",
  schema: Model.Struct({
    ...Kit.Timestamps.fields,
    id: TaskId.key,
    title: S.String,
    listId: TaskListId,
    parentId: S.optional(TaskId),
  }),
})

Task.schema          // select: the aggregate's state
Task.schema.insert   // used by current-state store adapters
Task.schema.json     // the client's read shape
```

- The `schema` slot takes an Effect `Model.Struct` from `effect/schema`. Kit does not wrap it and adds no `fields` key.
- A plain `Schema.Struct` is also accepted. Each of its fields is present in every variant.
- Kit uses Effect's six variants unchanged: `select`, `insert`, `update`, `json`, `jsonCreate`, `jsonUpdate`. `select` is the aggregate's state.
- Effect's field helpers (`Model.FieldOption`, `Model.DateTimeInsert`, `Model.Sensitive`, and others) are used directly. Kit's reusable fields (`Kit.SoftDelete.fields`, `Kit.Timestamps.fields`) are `Model` fields spread into the struct.
- The struct is the persisted shape. It holds ids of other models, not references to them.
- `Task` is a kit model. Its schema is `Task.schema`.
- The model's `description` and a schema field named `description` are at different levels and do not collide.
- Kit adjusts variants only where its own decisions require it. ADR 0002 records each case.

### 3. Relationships are not declared on the model

A model does not reference other models. Relationships are declared after models are registered.

## Evidence

Type-checked with `tsc --strict`, using stand-in helpers:

| Case | Result |
|---|---|
| A `const` model whose links lazily reference itself | Error TS7022: implicit `any` |
| Two `const` models that lazily reference each other | Error TS7022 on both |
| A model that references another, with no reference back | Passes |
| Links declared on the context, keyed by model name, with the target limited to registered models and the backing field limited to that model's schema fields | Passes. A misspelled target or field is a compile error |

The test ran on the current npm TypeScript. It has not been run on the repository's TypeScript 7 with real Effect schemas.

`Model`, `VariantSchema`, and `SqlModel` were read at `effect@4.1.7`, commit `a941c31`. Findings: `effect-model-findings.md`. `Model` and `SqlModel` are `@stability unstable`.

## Consequences

- A model has no dependency on a context or on another model. It can be shared across contexts and shipped in a block (F9).
- Field-level classification, for example `Kit.restricted`, stays on the schema. The rule that governs who may see a classified field is attached after rules exist (`WorkGraph.visibility`), because a rule cannot exist before the context.
- `kit-todo-sketch.md` is revised to follow ADRs 0001 to 0004.

## Open decisions

1. Answered by ADR 0002, decision 3: relationships are declared per aggregate with a builder generated from the context. Its own open decisions 1 to 3 remain.
2. Open, carried as ADR 0002 open decision 7. Paths are read with `getIn` (ADR 0004).
3. Answered by ADR 0003, decision 1.
4. Resolved 2026-12-02: the `schema` slot takes `Model.Struct` (decision 2).
