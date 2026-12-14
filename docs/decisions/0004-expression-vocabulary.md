# ADR 0004: Expression vocabulary

- Status: Proposed
- Date: 2026-12-02
- Deciders: Warren Sadler
- Cites: ADR 0000; ADR 0002 (decisions 2, 7, 10); ADR 0003 (decision 7)

## Context

Rules, invariants, views, schedules, and declared workflows are written as expressions, so kit can analyse them at plan time, record what a guard read, and render them as narrative.

`kit-todo-sketch.md` accumulated operators without a defined vocabulary:

- three ways to read a value: `field("assigneeId")`, `path("list", "project")`, and a dotted string, `field("stage._tag")`
- a domain-specific operator, `isStage`, named after the task application's lifecycle field
- two ways to read the actor: `actor("id")` in views and `lit(actor.kind)` over the `CurrentActor` service in rules
- inputs read as JavaScript values (`input.listId`) inside views, which are meant to be data

The split between `field` and `path` encoded whether a read crosses an aggregate boundary. The build can determine that from the keys, because it knows which keys are references.

## Decision

### 1. Every operator is listed here

An operator exists only if this ADR lists it. Adding one requires an amendment that states why it is generic.

An operator qualifies when it:

- uses no word from any one domain
- is typed against the schemas it reads, so a misspelled key or a value of the wrong type is a compile error
- has a narrative rendering
- can be evaluated in memory and translated by store adapters

### 2. One accessor: `getIn`

```ts
getIn("assigneeId")                                // the implicit root
getIn("stage", "_tag")                             // nested keys
getIn("list", "project", "team", "lead", "id")    // keys that follow references
getIn(actor, "groups")                             // an explicit root
```

- Keys are separate arguments. Each step is typed, and a misspelled key fails at that step.
- There is no dotted-string form.
- The build classifies each read as inside the aggregate or crossing a reference, from the keys. An invariant that crosses a reference is a build error (ADR 0002, decision 2). Guards and views may cross.
- `WorkGraph.path(...)` remains, as a path value used where a path is named rather than read: metric dimensions.

### 3. Roots

| Root | Available in | Bound to |
|---|---|---|
| Implicit | Every expression | The subject: the aggregate root in invariants, guards, views, and schedules |
| `actor` | Guards, views | The context's current actor service |
| `input` | Views | The query's input |
| `event` | Policies, declared workflows | The triggering event |
| Bound item | `every`, `some`, `none`, `match` callbacks | The element or event under test |
| Query result | Declared workflows | The result of a consumed query |

An expression slot is a function that receives the roots it may use:

```ts
require: () => ...
check: ({ actor }) => ...
where: ({ input, actor }) => ...
```

### 4. Operators

| Group | Operators |
|---|---|
| Access | `getIn` |
| Value | `lit(value)`, `now()` |
| Comparison | `eq`, `lt`, `lte`, `gt`, `gte` |
| Membership | `oneOf(value, values)`, where `values` is a list of literals; `intersects(a, b)` |
| Logic | `and`, `or`, `not` |
| Collections | `every(collection, predicate)`, `some(collection, predicate)`, `none(collection, predicate)` |

### 5. Tagged unions use the generic operators

A lifecycle is a tagged union field. Its stage is read with `getIn(field, "_tag")` and compared with `eq` or `oneOf`. Kit has no lifecycle-specific operator.

```ts
oneOf(getIn("stage", "_tag"), ["InProgress", "InReview"])
```

`getIn("stage", "_tag")` is typed as the union of tag names, so a misspelled stage is a compile error. The narrative generator renders a tag comparison on a lifecycle field as a stage: "the task is in progress or in review".

### 6. Rules that need services

A rule's `check` returns an expression. When it needs a service beyond the roots, it returns an Effect that yields the expression. The Effect runs per request, and the values it reads enter the expression through `lit`.

```ts
check: ({ actor }) => eq(getIn("assigneeId"), getIn(actor, "id"))

check: () =>
  Effect.gen(function* () {
    const flags = yield* FeatureFlags
    return lit(flags.reviewRequired)
  })
```

Reading the actor through the `actor` root keeps the comparison in the expression, so a `GuardEvaluated` record names the value that decided the outcome.

### 7. Expressions compile to Effect primitives at the build step

An expression is a declaration. During the Alchemy build, kit compiles each expression into generated code (`source: "kit"`) that uses Effect's data primitives:

| Kit | Generated Effect code |
|---|---|
| `getIn` on any root (subject, `actor`, `input`, `event`, bound item, query result) | `Optic.id<S>().key(...)` over that root's schema, composed per key; `optionalKey` for optional fields |
| `getIn` across a reference | An Effect that loads the referenced aggregate through the store adapter, then applies the optic |
| `and`, `or`, `not` | `Predicate.and`, `Predicate.or`, `Predicate.not` |
| `eq` | The field schema's equivalence (`Schema.toEquivalence`), lifted with `Equivalence.mapInput` |
| `lt`, `lte`, `gt`, `gte` | `Order.isLessThan`, `isLessThanOrEqualTo`, `isGreaterThan`, `isGreaterThanOrEqualTo` over `Order.mapInput` |
| `oneOf` | `Array.containsWith` with the field's equivalence |
| `intersects` | `Array.intersectionWith` with the element equivalence, tested for non-empty |
| `every`, `some`, `none` | `Array.every`, `Array.some`, and `Predicate.not` over `Array.some` |
| `lit` | A constant |
| `now` | `DateTime.now`, which makes the compiled expression an Effect |

`getIn` is syntax over optics. Every read compiles to a lens or optional over the root's schema.

Consequences of the mapping:

- An invariant reads only inside the aggregate, so it compiles to a pure `Predicate`.
- A guard or view that crosses a reference compiles to an Effect that requires the store adapter.
- A view also compiles to the store adapter's query language where the adapter supports it, and to `Array.filter` over loaded state otherwise.
- Metric measures compile to sinks: `m.count` to `Sink.count`, sums to `Sink.sum`, adapted with `Sink.mapInput`.
- No transducer abstraction is introduced. Stream and Sink composition covers the current cases.

Hand-written and agent-written logic (`source: "team"` and `source: "agent"`) follows the same Effect patterns, recorded in `reference/effect-authoring-patterns.md`. That reference is not a runtime API, and pure functions written by the team need no declaration.

## Evidence

No type test has been run for this decision.

Every Effect function named in decision 7, and every function used in `reference/effect-authoring-patterns.md`, exists as an export at `effect@4.1.7` (`a941c31`): `Predicate.and`, `or`, `not`; `Equivalence.mapInput`; `Order.mapInput`, `flip`, `isLessThan`, `isLessThanOrEqualTo`, `isGreaterThan`, `isGreaterThanOrEqualTo`; `Array.dedupeWith`, `intersectionWith`, `containsWith`, `every`, `some`, `sort`, `take`; `Optic.id` with `key`, `optionalKey`, `compose`, `modify`; `Sink.fromTransform`, `sum`, `count`, `collect`, `mapInput`; `Stream.fromPull`, `transduce`; `Schema.toEquivalence`; `DateTime.now`. Signatures were not checked. The reference itself was written against `effect@4.1.2`.

## Consequences

- `field`, `path` inside expressions, `contained`, dotted strings, and `isStage` are removed from the sketch and ADRs 0002 and 0003.
- Rules in the sketch read the actor through the `actor` root.

## Open decisions

1. Whether plain values are lifted automatically, so `eq(getIn(actor, "kind"), "human")` needs no `lit`.
2. Decided in decision 7 at the level of exports. Remaining: signature checks against `effect@4.1.7`, and a test that each compiled expression matches in-memory evaluation.
3. Whether `getIn` with a variable number of keys can be typed to any depth on the repository's TypeScript, or needs a depth limit.
4. Ordering, limits, and deduplication in views: whether views gain `orderBy`, `take`, and `distinctBy` clauses compiled to `Order.mapInput`, `Array.take`, and `Array.dedupeWith`.
5. Naming: `reference/effect-authoring-patterns.md` uses "Rule" for any pure predicate, ordering, or equivalence. In kit, a Rule is a named, registered condition with a decision log. The reference's term needs a distinct name or an explicit mapping.
