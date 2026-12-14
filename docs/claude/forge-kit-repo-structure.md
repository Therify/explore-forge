# forge-kit repo structure and findings

Status as of 2026-11-29. Scaffolded in a Cowork session; delivered as forge-kit.zip (git history included).

## Zones

| Zone | Purpose | Mutability |
|---|---|---|
| `reference/repos/` | Pinned upstream source, sparse + shallow | Read-only (perms, pre-commit hook, `bun ref:check`) |
| `research/` | `patterns/` (pinned citations), `readings/`, `questions.md` | Curated |
| `sandbox/experiments/NNN-*/` | One question per experiment, findings as `@effect/vitest` assertions | Append-only |
| `decisions/` | ADRs; only route into `packages/forgekit` | Human accepts |
| `packages/forgekit/` | The SDK (empty) | Via accepted ADR |

Stack: Bun 1.4 (workspaces + catalog), TypeScript 7, vitest 5 + `@effect/vitest`, Effect 4.1.7.

## Pins (reference/manifest.lock.json)

- `effect@4.1.7` → `a941c31` (Effect-TS/effect; v4 is `main` since July 2026, effect-smol archived)
- Alchemy `v2.0.0-beta.87` → `33c10dd` (`packages/domain`: aggregates, commands, events, projections over Effect)

## Scripts

`bun ref:sync [--bump]`, `bun ref:check` (SHA, clean, read-only, installed effect == pinned), `bun ref:stale` (citations whose file changed since cited SHA), `bun ref:index` (generates `reference/INDEX.md`), `bun run check`.

Citation format: `effect:packages/effect/src/Layer.ts#L600-L605@a941c31`.

## Findings about Effect v4.1.7 layout

- `LLMS.md` at repo root is maintainer guidance on idiomatic v4; identical to the `AGENTS.md` shipped in the npm package. Also `MIGRATION.md`, `migration/*.md`, `ai-docs/src/<topic>/`, `packages/effect/{SCHEMA,CONFIG,HTTPAPI,OPTIC,MCP}.md`.
- Former ecosystem packages are subpaths of `effect` (`effect/http`, `effect/rpc`, `effect/sql`, `effect/workflow`, `effect/cluster`, `effect/ai`, `effect/schema`, …). Platform adapters, SQL drivers and AI providers are grouped packages: `packages/{platform,sql,ai}/<name>`.
- Every public export has a `@stability stable | experimental | unstable` JSDoc tag. Core: ~4252 stable. Nearly every subpath area is entirely `unstable` (http, rpc, sql, workflow, cluster, schema, cli, eventlog, …).
- Service idiom: `class X extends Context.Service<X, Shape>()("pkg/path/X")` with `static readonly layer`, methods via `Effect.fn("X.method")`.

## Experiments

- 001 layer memoization (confirmed): nested provides reuse; sibling provides rebuild; `Layer.fresh` and `provide(l, { local: true })` force rebuild; composing then providing once builds shared deps once. Pattern: `compose-bindings-then-provide-once` (validated).

## Open questions

- Should ForgeKit own the single `Effect.provide` (an ontology runtime from declared Resources) so duplicate Binding builds are impossible?
- Wrap `@stability unstable` subpaths (workflow, rpc, sql) behind ForgeKit-owned interfaces?
- How does an ontology Operation become a named Effect with a span without hand-written `Effect.fn`?
- Policy as Schema refinement, middleware Layer, or typed predicate over context?
