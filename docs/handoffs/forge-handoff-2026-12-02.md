# Handoff: Forge monorepo plan and kit build

Date: 2026-12-02. Owner: Warren Sadler.

## What the next session is for

Plan the build of the Forge monorepo and the first kit work, then run it with a model team:

| Role | Model | Responsibility |
|---|---|---|
| Planner | Fable (this session's successor) | Turn the ADRs into a working plan and task list |
| Orchestrator and verifier | A second Fable | Assign tasks, check results against the ADRs, accept or reject |
| Implementer | Opus | Writes the code |
| Researcher | Sonnet | Reconnaissance on tools and APIs before tasks that depend on them |

The plan has two parts: establish the monorepo and its tooling, then implement kit against ADRs 0001 to 0004, starting with the type prototypes each ADR names as its next step.

## Read these first

The design is settled in these files. This handoff does not repeat them. All were delivered to Warren from `/mnt/user-data/outputs/` for placing in the repo.

| File | Goes in | Holds |
|---|---|---|
| `FORGE.md` | repo root | Ecosystem brief, vocabulary, reading order, build order, verified and unverified claims |
| `0000-founding-requirements.md` | `decisions/` | Purpose, F1 to F9, N1 to N9. The authority. Not changed in this session |
| `0001-model-definition-and-order.md` | `decisions/` | Models before context; `Model.Struct` schema slot |
| `0002-relationships-lifecycle-and-guards.md` | `decisions/` | Relationships, lifecycle, `evolve`, build-time evolution graph, guards, decision log, identity, variant adjustments |
| `0003-context-contracts-and-provenance.md` | `decisions/` | Definition order (current), context contracts, publish and consume, versioned events, queries and views, policies, `source` vocabulary, generated hooks |
| `0004-expression-vocabulary.md` | `decisions/` | The fixed operator list, `getIn`, roots, compilation to Effect primitives |
| `kit-todo-sketch.md` | repo root or `docs/` | The full proposed API on the task application, two contexts. Follows ADRs 0001 to 0004 |
| `effect-authoring-patterns.md` | `reference/` | Effect patterns for hand-written logic. Examples type-checked on `effect@4.1.7` and TypeScript 7.0.2 |
| `drizzle-relations-findings.md`, `foldkit-machine-findings.md`, `superdiff-findings.md`, `effect-model-findings.md` | `reference/` | Pinned source readings behind ADRs 0002 to 0004 |
| Project doc `claude/forge-kit-repo-structure.md` | claude.ai Project "Forge" | Earlier repo zones, pins, scripts, experiment 001. Predates this session; reconcile with the monorepo plan |

Pins in use: `effect@4.1.7` (`a941c31`), Alchemy `v2.0.0-beta.87` (`33c10dd`), Drizzle `1.0.0-rc.6` (`f163324`), FoldKit `fc919b5`, Effect UI `9a74c82`, superdiff `5.0.0` (`19f4c1c`).

## Monorepo requirements (from Warren)

- Turborepo monorepo on Bun workspaces.
- Effect and Alchemy source on disk as references (`reference/repos/`, pinned), so agents read source, not memory.
- Alchemy included as a dependency.
- Tooling:
  - Ultracite, which installs and configures oxlint, oxfmt, and lefthook. Do not install or configure those three separately.
  - commitlint, added to Ultracite's lefthook configuration as a `commit-msg` hook.
  - knip, vitest, `sshkeda/check` (https://github.com/sshkeda/check), Effect language service.
- TypeScript 7 (the repo's version; this session's checks used 7.0.2).

Reconnaissance needed before setup tasks (Sonnet):

1. `sshkeda/check`: what it does and how it is configured. Not read in this session.
2. Ultracite's current setup flow for oxlint, oxfmt, and lefthook: the files it generates, and where commitlint's `commit-msg` hook is added without being overwritten on update.
3. Turborepo with Bun workspaces: the task pipeline for lint, typecheck, test, and the kit build step; caching of generated `source: "kit"` outputs.
4. Effect language service: package name and support for Effect 4.1.7 and TypeScript 7.
5. knip with Turborepo, Bun workspaces, and Effect's subpath imports (`effect/schema`).
6. Alchemy `v2.0.0-beta.87`: introspection kit needs at plan time (listed as unverified in FORGE.md).

## First implementation targets

From the ADRs' Next and Open decisions sections. Each is a type prototype before any runtime.

1. ADR 0002 Next: relationship builder, self and mutual references, id type compatibility, cross-aggregate `getIn`, source-variant narrowing in lifecycle handlers, rejection of a command outside the alphabet.
2. ADR 0004 open decisions 2 and 3: `getIn` typed to depth; each operator compiled to its Effect primitive and checked against in-memory evaluation.
3. ADR 0001: `Kit.model` over `Model.Struct`, with `TaskId.key` and the three variant adjustments of ADR 0002 decision 13.
4. ADR 0003: `Work.select` from a published surface, with compile errors on unpublished selections.

A working type-check environment exists in this session at `/home/claude/tc` (`effect@4.1.7`, TypeScript 7.0.2, strict, `exactOptionalPropertyTypes`). It does not persist; recreate it in the repo.

## Open decisions still with Warren

Listed in each ADR's Open decisions section. The ones that block implementation:

- ADR 0002 open decision 1: relationship builder callback vs keyed strings. The sketch uses the builder.
- ADR 0003 open decision 1: named queries only vs an opt-in generic list.
- ADR 0004 open decisions 1, 4, 5: automatic lifting of plain values; `orderBy`, `take`, `distinctBy` view clauses; the two meanings of "Rule" between ADR 0004 and `effect-authoring-patterns.md`.

## Lessons from this session

- Read primary sources before designing on them; three designs here changed after reading source (Drizzle inverses, FoldKit machines, Effect `Model`).
- Kit's grammar must stay domain-agnostic and small. `isStage` and three competing accessors entered the sketch through local edits; ADR 0004 now gates every operator.
- The build step runs user code (Alchemy plan phase). Prefer running declared code at build time over static analysis.
- After any decision, update every dependent document in the same pass: ADRs, sketch, FORGE.md, findings.

## Working preferences

- No em-dashes. Short replies. Lists of pros and cons when comparing options.
- Show API code inline before proposing an experiment.
- No editorializing in deliverables.
- Onto is a separate project. The architecture module is named Layout.
- Experiments are tracked in the Notion database "Forge Experiments".
- The workspace cannot write to the forge-kit repo directly; deliver files for Warren to place, unless the next session is given repo access.

## Suggested skills

- `mattpocock-skills:wayfinder`: plan work larger than one session as decision tickets.
- `mattpocock-skills:to-tickets`: break the plan into tasks with blocking edges for the orchestrator.
- `mattpocock-skills:research`: Sonnet's reconnaissance against primary sources, captured in `reference/`.
- `mattpocock-skills:prototype`: the type prototypes listed above.
- `mattpocock-skills:tdd`: implementation tasks after the prototypes hold.
- `mattpocock-skills:implement`: Opus implementing a ticket.
- `mattpocock-skills:code-review`: the verifier's acceptance check against ADRs and standards.
- `mattpocock-skills:setup-ts-deep-modules`: dependency-cruiser boundaries, relevant to Layout constraints.
- Not `mattpocock-skills:setup-pre-commit`: it installs Husky and lint-staged, which conflict with Ultracite's lefthook setup.
- `mattpocock-skills:domain-modeling`: recording new ADRs.
- `mattpocock-skills:grilling`: resolving the open decisions with Warren before dependent tasks start.
