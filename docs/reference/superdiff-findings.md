# superdiff: findings for kit's evolution graph

Date: 2026-12-02. Scope: whether superdiff can produce the evolution graph for `evolve`.

## Source

| Source | Pin |
|---|---|
| `DoneDeal0/superdiff` | commit `19f4c1cd4c5a6c69d83b6ec3bc9648fec995a2bd` (2026-11-20), package `@donedeal0/superdiff@5.0.0`, ISC, no runtime dependencies |

## Findings

1. **It diffs two values.** `getObjectDiff(prev, next, options)` returns `{ type: "object", status, diff: Diff[] }`. Each `Diff` is `{ key, value, previousValue, status, diff? }`, with `diff` holding nested keys. Status is `added`, `equal`, `deleted`, or `updated` (`src/models/object/index.ts`).
2. **Lists are diffed by identity.** `getListDiff(prev, next, { referenceKey })` matches entries on a stable key such as `id`, and reports `moved` as well as the four object statuses. `considerMoveAsUpdate` folds moves into updates (`src/models/list/index.ts`, `src/lib/list-diff/index.ts`).
3. **Output can be filtered** by status, with `basic` or `deep` granularity (`showOnly`).
4. **It does not record operations.** It needs a concrete before and after. It does not observe how the change was made.
5. Other exports (text, code, geo diff, streaming list diff) are not relevant to kit.

## Compared with immer patches

| | immer patches | superdiff |
|---|---|---|
| Input | Mutations recorded through a draft | Two snapshots |
| Output | Ordered operations: `op`, `path`, `value` | Structural diff tree per key, with previous and next values |
| Authoring constraint | `evolve` written in mutation style | Any `evolve` that returns the next state, including `Struct.evolve` or a constructor |
| Collections | Index paths | Entities matched by `referenceKey`, with moves detected |
| Available at plan time | No. Produced per call | No. Needs two values |

## What this means for kit

- Neither library yields a static graph by itself. Both describe a change after `evolve` runs.
- A plan-time evolution graph can be built by sampling: generate a source state for each lifecycle variant from its schema, apply each event, diff before and after, and record which keys and which variant tag change. This is a sampled analysis, not a proof.
- superdiff removes the mutation-style constraint on `evolve`, and its `referenceKey` list diff fits contained collections such as subtasks.
- Effect 4.1.7 generates sample values from a schema with `Arbitrary.schema` (see `effect-model-findings.md`).
