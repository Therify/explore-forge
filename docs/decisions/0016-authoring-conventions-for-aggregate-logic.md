# ADR 0016: Authoring conventions for aggregate logic

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0002 decision 6 in part (the form of `evolve`)
- Cites: ADR 0002 (decisions 6, 7, 8); ADR 0015; `reference/effect-authoring-patterns.md`

## Context

Kit generates aggregate logic and teams and agents write it by hand. ADR 0002 decision 6 allowed `evolve` to be any function that returns the next state and showed object spread. Generated code is a system artifact that agents edit, so it should follow established Effect patterns, and the compiler should catch a union that has grown without its handler. Hand-written tag literals, loops over `Object.values`, and `switch` statements in `evolve` do not give that.

## Decision

We will build events and commands as schema primitives (tagged structs or classes) with their `make` function. No hand-written tag literals.

We will make state changes through optics, and folds through named reducers. No `Object.values` over records.

We will write `evolve` as an exhaustive `Match` function, defined as a standalone function and tested on its own. Adding an event to a union is a compile error until the new case exists.

We will express rejections as tagged errors, and `decide` returns an `Effect`.

## Consequences

`reference/effect-authoring-patterns.md` records these conventions and is edited in place. The task sketch's `evolve` examples follow them. ADR 0002 decision 8's build check for a data-dependent branch in `evolve` remains. ADR 0002 decision 6's statement that mutation style is not required is replaced for generated code and for sketches by the conventions above.

## Evidence

Type-checked against `effect@4.1.7` on 2026-12-02, as recorded in `reference/effect-authoring-patterns.md`: `Optic.id().key().modify`, `Predicate.and`, `Equivalence.mapInput`, `Order.combine`, `Order.mapInput`, `Order.flip`, `Array.filter`, `Array.dedupeWith`, `Array.sort`, `Array.take`, and the `Sink` and `Stream` names used there.

Not confirmed against `effect@4.1.7`: `Optic.at`, `replace`, and `remove`; `Number.ReducerSum`; the `Record.reduce` signature with a reducer; `Schema.TaggedStruct(...).make`; `Schema.Union` taking an array; `Schema.Record` positional arguments; `Schema.TaggedErrorClass`; `Schema.BigDecimal` encoding; `Match.tagsExhaustive`; `DateTime` interval support. Nothing was compiled for this decision.

## Open questions

1. Whether the authoring API for `evolve` is a map keyed by event tag that compiles to a `Match`, a `Match` function, or both.
