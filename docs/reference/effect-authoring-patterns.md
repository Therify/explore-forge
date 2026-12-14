# Preferred patterns for Forge-generated logic

Use this reference when describing, generating, or editing Forge TypeScript domain/service logic. These are authoring preferences, not a new runtime API. Prefer native Effect operations parameterized by named domain definitions; keep simple pure calculations as ordinary functions. Extract names where they communicate reusable domain meaning, rather than naming every callback or forcing point-free code.

Kit compiles its declared expressions to the same primitives at the build step (ADR 0004, decision 7). This reference governs logic the team or an agent writes by hand. The conventions for aggregate logic in the last section follow ADR 0016.

**Version:** examples type-checked against `effect@4.1.7` with TypeScript 7.0.2 on 2026-12-02, and run on sample data. Before generating code, resolve Effect from the target package. Public v4 API pages move with releases; the target installation's `effect/src/` and `effect/ai-docs/` establish available signatures. Do not change dependencies to fit a sketch.

## Describe the logic with this grammar

| Component | Responsibility | Example |
| --- | --- | --- |
| Schema | Runtime value/representation contract; derive its TypeScript type | `OpenTask` |
| Rule | Domain predicate, identity, ordering, or constraint | `canClaim`, `sameTask`, `mostUrgentFirst` |
| Optic | Reusable focus into a structure | `queueCandidates` |
| Operation | Transformation or interaction with an explicit contract | `nextTasks`, `loadOpenTasks` |
| Composition | Connect operations into a domain outcome | `nextTasksOnBoard` |

Describe behavior through input/output schemas, meaningful domain names, failures/dependencies for effects, and relevant guarantees: order/ties, identity/winner, cardinality, missingness, buffering, termination, and side effects. Record which scenarios establish the important guarantees. This vocabulary does not require a manifest, wrapper, registry entry, or trace span for every pure function.

## Choose the native pattern

| Intent | Preferred expression and API reference |
| --- | --- |
| Feed outputs into subsequent functions | `pipe(value, ...)` or `flow(...)`: [Function](https://effect.website/docs/v4/api/effect/Function) |
| Shared-input fan-out (`juxt`) | Plain function returning a tuple or named record; for effectful branches use `Effect.all` with explicit concurrency: [Effect](https://effect.website/docs/v4/api/effect/Effect) |
| Conditional behavior | Ordinary conditionals for small decisions; exhaustive tagged-union handling where useful: [Match](https://effect.website/docs/v4/api/effect/Match) |
| Compose predicates | `Predicate.and`, `or`, `not`: [Predicate](https://effect.website/docs/v4/api/effect/Predicate) |
| Share identity and ordering | `Equivalence.mapInput`, `Order.mapInput`/`flip`/`combine`: [Equivalence](https://effect.website/docs/v4/api/effect/Equivalence), [Order](https://effect.website/docs/v4/api/effect/Order) |
| Transform/select finite collections | `Array.map`, `filter`, `flatMap`, `findFirst`, `partition`, `groupBy`, `dedupeWith`, `sort`, `take`: [Array](https://effect.website/docs/v4/api/effect/Array) |
| Pair corresponding sequences (`zip`) | `Array.zip`/`zipWith`; positional alignment must be meaningful; array zip truncates at the shorter input: [Array](https://effect.website/docs/v4/api/effect/Array) |
| Accumulate / expose successive states | `Array.reduce` / `scan`; fold need not imply associative or parallel-safe combination: [Array](https://effect.website/docs/v4/api/effect/Array) |
| Lazy synchronous processing | `Iterable.map`, `filter`, `take`, `reduce`: [Iterable](https://effect.website/docs/v4/api/effect/Iterable) |
| Generate or page through values | `Array.unfold`, `Stream.unfold`/`paginate`: [Array](https://effect.website/docs/v4/api/effect/Array), [Stream](https://effect.website/docs/v4/api/effect/Stream) |
| Focused immutable reads/updates | `Optic.id().key()`, `compose`, `forEach`, `modify`, `modifyAll`: [Optic](https://effect.website/docs/v4/api/effect/Optic) |
| Reusable consuming/reducing behavior | `Sink.reduce`, `sum`, `count`, `collect`, `mapInput`: [Sink](https://effect.website/docs/v4/api/effect/Sink) |
| Effectful orchestration/traversal | `Effect.gen`, `forEach`, `all`; reusable functions may use `Effect.fn` when tracing helps: [Effect](https://effect.website/docs/v4/api/effect/Effect) |
| Boundary validation and dependency injection | Decode with [Schema](https://effect.website/docs/v4/api/effect/Schema); declare services with [Context](https://effect.website/docs/v4/api/effect/Context), supply implementations with [Layer](https://effect.website/docs/v4/api/effect/Layer) |

`juxt` means several functions receive the same input; it does not imply concurrency. Zip pairs by position; joining records by identity is a different operation. `Array.map` transforms elements; `Effect.map` transforms an Effect's successful result. Array pipelines, lazy iterators, and effectful streams have different evaluation costs; similar operator names do not establish fusion or identical behavior.

## Name domain meaning; compose native mechanics

The example suggests the next tasks a contributor could claim. The rules are illustrative. Input is newest-first; filtering precedes first-representative deduplication, so the newest record of a task is kept; retained records are then ranked by priority, then due date, and bounded. Tie behavior beyond those two keys belongs in the actual domain contract.

`OpenTask` is a read shape of the kind a kit view returns: `blocked` is computed by the view, not stored on the task. In kit, the declared rules `notBlocked` and `isAssigneeOrUnassigned` compile to predicates like `isUnblocked` and `isOpenTo`.

```ts
import { Array, Effect, Equivalence, Optic, Order, Predicate, Schema, Sink, Stream, pipe } from "effect"

const OpenTask = Schema.Struct({
  id: Schema.String,
  stage: Schema.Literals(["Backlog", "Todo", "ReadyForWork", "InProgress", "InReview", "Done"]),
  blocked: Schema.Boolean,
  assigneeId: Schema.NullOr(Schema.String),
  priority: Schema.Literals(["low", "normal", "high", "urgent"]),
  dueAt: Schema.Number
})
type OpenTask = typeof OpenTask.Type

const isReadyForWork = (t: OpenTask) => t.stage === "ReadyForWork"
const isUnblocked = (t: OpenTask) => !t.blocked
const isOpenTo = (actorId: string) => (t: OpenTask) => t.assigneeId === null || t.assigneeId === actorId
const canClaim = (actorId: string) =>
  Predicate.and(Predicate.and(isReadyForWork, isUnblocked), isOpenTo(actorId))

const priorityWeight = (t: OpenTask): number =>
  ({ low: 0, normal: 1, high: 2, urgent: 3 } as const)[t.priority]
const sameTask = Equivalence.mapInput(Equivalence.String, (t: OpenTask) => t.id)
const mostUrgentFirst = Order.combine(
  Order.flip(Order.mapInput(Order.Number, priorityWeight)),
  Order.mapInput(Order.Number, (t: OpenTask) => t.dueAt)
)

const nextTasks = (actorId: string) => (newestFirst: ReadonlyArray<OpenTask>) => pipe(
  newestFirst,
  Array.filter(canClaim(actorId)),
  Array.dedupeWith(sameTask),
  Array.sort(mostUrgentFirst),
  Array.take(5)
)

type Board = { listId: string; queue: { candidates: ReadonlyArray<OpenTask> } }
const queueCandidates = Optic.id<Board>().key("queue").key("candidates")
const nextTasksOnBoard = (actorId: string) => queueCandidates.modify(nextTasks(actorId))
```

An optic lifts `A => A` into `Whole => Whole`. Lens: one focus; optional/prism: a potentially absent focus; traversal: multiple focuses; iso: reversible conversion. Optional `modify` can return the original on a missing focus; use `getResult`/`replaceResult` when absence must be reported. Optics do not establish authorization, aggregate invariants, or persistence.

## Compose consumers before introducing a transducer protocol

A Clojure transducer transforms a reducing process independently of its accumulator. Effect's [Reducer](https://effect.website/docs/v4/api/effect/Reducer) is a same-type combiner with an identity; it is not that protocol. `Sink.mapInput` directly adapts a consumer's inputs. For a complete recipe, a small native sink adapter can keep the result, failure, and service types generic:

```ts
const firstTwoClaimableWeights = (actorId: string) => <A, E, R>(
  downstream: Sink.Sink<A, number, never, E, R>
): Sink.Sink<A, OpenTask, never, E, R> =>
  Sink.fromTransform<OpenTask, A, E, R>((upstream) =>
    Stream.fromPull(Effect.succeed(upstream)).pipe(
      Stream.filter(canClaim(actorId)),
      Stream.map(priorityWeight),
      Stream.take(2),
      Stream.run(downstream),
      Effect.map(result => [result] as const)
    )
  )

const collectWeights = firstTwoClaimableWeights("ctr_ada")(Sink.collect<number>())
const totalWeight = firstTwoClaimableWeights("ctr_ada")(Sink.sum)
const countClaimable = firstTwoClaimableWeights("ctr_ada")(Sink.count)
// Execute one consumer with Stream.run(openTaskSource, totalWeight).
```

This adapter is for terminal consumption: it reports no leftovers for subsequent consumers. `take` selects the first two claimable inputs, not the two most urgent; stream operators may process pulled batches ahead. Effect's `Stream.transduce` repeatedly applies a sink and emits its results; it is not Clojure's reducer-transforming protocol. See [Sink API](https://effect.website/docs/v4/api/effect/Sink), [Stream API](https://effect.website/docs/v4/api/effect/Stream), and [Clojure's protocol](https://clojure.org/reference/transducers).

Prefer ordinary Stream/Sink composition when it suffices. Introduce a separate transducer abstraction when the requirement is to reuse the same reducer transformers with plain reducing functions or other hosts. Its contract must cover initialization, stepping, completion/flushing, early termination, and fresh state for each reduction.

## Execution and distribution

- Pure rules stay pure. Interactions declare `Effect<Output, Failure, Requirements>`; adapters supply I/O. Use native scope/resource and recovery facilities rather than hiding them in collection helpers: [Effect](https://effect.website/docs/v4/api/effect/Effect).
- Preserve observable behavior when extracting a pattern: encounter order, duplicate winner, missing-value handling, failure/partial-effect behavior, and transaction boundaries. Retry only where repeating the interaction is valid.
- For stateful consumer changes, verify reuse across runs and relevant termination, failure, and cleanup behavior. Type checking alone does not establish those semantics.
- When distributing generated source, include this reference and merge a scoped pointer into the recipient's existing agent instructions. Resolve API signatures against that recipient's dependency version. This document does not implement generator/installer distribution.

## Conventions for aggregate logic

Source: ADR 0016. These conventions apply to the code Kit generates and to hand-written aggregate logic: events, commands, `evolve`, and `decide`. Where a convention below is stricter than a pattern above, the convention applies to this code. A worked example is in `claude/kit-todo-sketch.md`, section 8.

| Convention | In place of | Effect names involved |
| --- | --- | --- |
| Events and commands are schema primitives (tagged structs or classes) built with their `make` function | Hand-written `_tag` literals | `Schema.TaggedStruct(...).make` |
| State changes go through optics | Object spread and manual path copying | `Optic` (`id`, `key`, `at`, `replace`, `modify`, `remove`) |
| Folds go through named reducers | `Object.values` over a record, then an inline fold | `Reducer`, `Number.ReducerSum`, `Record.reduce` with a reducer |
| `evolve` is an exhaustive `Match` function, defined as a standalone function and tested on its own | A `switch` statement, or a handler map that is not checked for exhaustiveness | `Match`, `Match.tagsExhaustive` |
| Rejections are tagged errors, and `decide` returns an `Effect` | Thrown errors, and `decide` returning a plain value | `Schema.TaggedErrorClass` |

- Adding an event to a union is a compile error until the new case exists in `evolve`. This is the property the exhaustive `Match` supplies to agents that edit the union.
- `Match` supports matching on union types and on tags, so one `evolve` case is one event type.
- `Object.values` over a record is replaced because generated code is a system artifact: a named reducer states what is folded and carries its identity value.

Status of the names:

- Used by the examples in this document and type-checked against `effect@4.1.7` on 2026-12-02: `Optic.id().key().modify`, `Predicate.and`, `Equivalence.mapInput`, `Order.combine`, `Order.mapInput`, `Order.flip`, `Array.filter`, `Array.dedupeWith`, `Array.sort`, `Array.take`, `Sink.fromTransform`, `Sink.collect`, `Sink.sum`, `Sink.count`, `Stream.fromPull`, `Stream.filter`, `Stream.map`, `Stream.take`, `Stream.run`.
- Named in the text of this document and not used by its examples: `Optic.compose`, `forEach`, `modifyAll`; `Reducer`; `Match`.
- Not confirmed against `effect@4.1.7` (listed in ADR 0016): `Optic.at`, `replace`, `remove`; `Number.ReducerSum`; the `Record.reduce` signature with a reducer; `Schema.TaggedStruct(...).make`; `Schema.Union` taking an array; `Schema.Record` positional arguments; `Schema.TaggedErrorClass`; `Schema.BigDecimal` encoding; `Match.tagsExhaustive`; `DateTime` interval support.

Resolve each unconfirmed name from the target package before generating code. The sketch in `kit-todo-sketch.md` uses them and was not compiled.
