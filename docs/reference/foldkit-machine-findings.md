# FoldKit and Effect UI: findings for the kit state machine API

Date: 2026-12-02. Scope: how FoldKit models state machines, as input to kit's lifecycle and command design.

## Sources

| Source | Pin |
|---|---|
| `foldkit/foldkit` | commit `fc919b58e85de5603ca20d15ef7900eb43572d5e` (2026-11-30), package `foldkit@0.171.1`, `effect ~4.1.0` |
| `foldkit/src/experimental/machine/machine.ts` | same commit, 1744 lines |
| `examples/state-machine/src/main.ts`, `story.test.ts` | same commit |
| `Effect-TS/ui` | commit `9a74c8278e18ceea2ef0aa153d1b78fb69a8694a` (2026-12-01), `effect ^4.1.6` |
| Blog: Foldkit Joins Effect | `packages/website/src/page/blog/post/foldkit-joins-effect.md`, same FoldKit commit |

## Status

- FoldKit joined the Effect organisation on 2026-11-19 and is to become Effect's full-stack application framework.
- On 2026-11-30, frontend work moved to Effect UI (`@effect/ui`, public preview, experimental, not on npm). New FoldKit 0.x projects are no longer recommended.
- Effect UI at the pinned commit has no state machine module. `Machine` exists only in `foldkit/experimental/machine`, marked experimental.

## FoldKit `Machine`

### 1. States are a tagged union schema with data per state

`defineTaggedUnion({ Cart: { isShippingRequired }, Review: { ..., promo }, Confirmed: { orderId, ... } })`. Each state carries only the fields valid in that state. `Confirmed` has an `orderId`; `Cart` cannot. The union is a field of the Model like any other schema.

### 2. Messages are a second tagged union

`defineMessageUnion({ ClickedContinue: {}, SucceededPlaceOrder: { orderId } })`. Messages are the machine's alphabet.

### 3. Definition is two calls: schemas, then the table

```ts
Machine.define({ state: CheckoutState, message: Message })({
  initial: CheckoutState.Cart({ isShippingRequired: true }),
  shared: [Machine.forStates(["Cart", "Shipping"]).on({ ClickedCancel: to("Cancelled", ...) })],
  states: { Cart: { on: { ClickedContinue: [when(guard, "Shipping", ...), otherwise(to("Payment", ...))] } } },
})
```

- `states.<Tag>.on.<MessageTag>` keys are typed from the two unions.
- `to(target, handler)`: the handler receives `{ state, message }`, with `state` narrowed to the source variant, and returns `{ model, commands? }`. `model` is the target variant.
- `when(predicate, target, handler)` and `otherwise(edge)` form an ordered guard list. A `when` predicate may return a value, passed to the handler as `guardValue`.
- `forStates([...]).on(...)` declares transitions shared by several states. A state-local transition for the same message overrides it. Overlapping shared transitions throw at define time.
- `ignore()` marks a message as explicitly ignored in a state.

### 4. The edge set is data

Every edge names a literal target tag, so the source comments that the edge set is plain data. The compiled `Machine` exposes:

- `edges: EdgeSummary[]`, each `{ from, messageTag, target, guard }`
- `reachableFrom(tag)`, `unreachableStates(extraRoots?)`, `deadTransitions(extraRoots?)` with reasons `UnreachableSource`, `ShadowedByOtherwise`, `ShadowedByIgnore`
- `toMermaid()`

Analysis walks declared edges from `initial`. Other entry points, such as restored persistence, must be passed as `extraRoots`.

### 5. Stepping

- `step(state, message)` returns `Transitioned` (with `from`, `target`, `messageTag`, `commands`) or `Ignored` (with `reason`: `OutOfAlphabet`, `NotApplicable`, `GuardsFellThrough`, `ExplicitlyIgnored`).
- `transition(state, message)` returns an `Update.Return`: next state plus commands.
- The machine is not a runtime. Its state lives in the enclosing Model; `fold` reads and writes it.

### 6. Context

`define({ state, message, context })` declares read-only data outside the machine state. It is passed to guards and handlers per call. It is not stored and is excluded from static analysis. The source states that data the state owns belongs in the state, and facts that tests should see should enter as messages.

### 7. Effects

Edge handlers return `commands`: values describing side effects, run by the runtime. `R` (required services) is inferred from the commands on the table.

### 8. Stories

`story(update, given(model), message(m), Command.expectNone(), model(assert))` runs a sequence in memory and asserts state and emitted commands.

## Effect UI

- `UiSchema.TaggedEnum` takes the same input as `Schema.TaggedUnion` and attaches constructors, `is`, and `match`.
- `Component.define({ name, props, model, message, events }).make({ init, update, view })`. Schemas are declared first; behaviour is supplied second.
- `message` (inbound) and `events` (outbound to the parent) are separate unions.

## What this means for kit

| FoldKit | Kit today | Implication |
|---|---|---|
| States are a tagged union with data per state | `Kit.states` is string literals plus an adjacency list, separate from the model | States become part of the model schema. Data valid only in a state lives on that variant |
| Messages are the alphabet | Commands declare `transition: { from, to }` | Commands become the alphabet; transitions are edges keyed by state and command |
| Literal target tags make the edge set data | Planned: plan-time checks, diagrams | Reachability, dead transitions, and Mermaid come from the same mechanism |
| `when` / `otherwise` ordered guards | Guards are rules attached to commands | Guards sit on edges; kit's `when` takes a rule |
| `context` for read-only outside data, excluded from analysis | Cross-aggregate checks (blockers) | `context` is the analogue of reading referenced aggregates |
| Unmatched message is `Ignored` | Not decided | A command outside its states should fail with a typed error, not be ignored |
| `define(schemas)(table)` | Not decided | The same two-phase split as models before context |
