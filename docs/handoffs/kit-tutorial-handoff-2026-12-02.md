# Handoff: an interactive tutorial for building kit

Date: 2026-12-02. Learner and owner: Warren Sadler.

## What the next session is for

Create an interactive tutorial, in the manner of effect.institute, that teaches Warren to build kit himself from the architecture recorded in ADRs 0001 to 0004. The session runs in Claude Code.

The tutorial teaches implementation, not design. The design is settled in the ADRs and the sketch. Each lesson takes one decision, explains the Effect and TypeScript machinery behind it, and has Warren build that piece against a check that fails until it is right.

## The reference: effect.institute

- Site: https://effect.institute. Source: https://github.com/kitlangton/effect-institute.
- From its home page: semi-interactive lessons for Effect, narrated, autoplaying, moving between segments without reloading, progress saved in the browser, keyboard navigation, free and open source.
- Format recorded in `reference/effect-institute-findings.md` (`4826cce`). It has no exercises or checks: narrated code animation driven by the audio clock, plus demo components.

## Read these first

The design is in these files, delivered to Warren from `/mnt/user-data/outputs/`. This handoff does not repeat them.

| File | Holds |
|---|---|
| `FORGE.md` | Ecosystem brief, vocabulary, reading order, verified and unverified claims |
| `0000-founding-requirements.md` | Purpose and requirements. The authority. Not changed in the last session |
| `0001-model-definition-and-order.md` | Models before context; `Model.Struct` schema slot |
| `0002-relationships-lifecycle-and-guards.md` | Relationships, lifecycle, `evolve`, build-time evolution graph, guards, decision log, identity, variant adjustments |
| `0003-context-contracts-and-provenance.md` | Definition order (current), context contracts, publish and consume, versioned events, views, policies, provenance, hooks |
| `0004-expression-vocabulary.md` | Operator list, `getIn` as syntax over optics, compilation to Effect primitives |
| `kit-todo-sketch.md` | The full proposed API on the task application, two contexts. The tutorial's running example |
| `effect-authoring-patterns.md` | Effect patterns for hand-written logic, on the task domain. Type-checked on `effect@4.1.7`, TypeScript 7.0.2 |
| `drizzle-relations-findings.md`, `foldkit-machine-findings.md`, `superdiff-findings.md`, `effect-model-findings.md` | Pinned source readings behind the ADRs. Each lesson cites the relevant one |
| `forge-handoff-2026-12-02.md` | The separate plan to build the monorepo with a Fable, Opus, and Sonnet team. Tooling and reconnaissance list |

Pins: `effect@4.1.7` (`a941c31`), Alchemy `v2.0.0-beta.87` (`33c10dd`), TypeScript 7.

## A starting curriculum

Ordered by ADR 0003's definition order, so each lesson builds on the previous one. A starting outline to refine with Warren, not a decision.

| # | Lesson | Builds | Source |
|---|---|---|---|
| 0 | Workspace | Bun, `effect@4.1.7`, TypeScript 7, a type-test and vitest harness | Monorepo handoff |
| 1 | Ids | `Kit.id`: brand, prefix check, `.key`, `IdGenerator` service | ADR 0002 decision 12 |
| 2 | Models | `Kit.model` over `Model.Struct`; the three variant adjustments | ADR 0001; ADR 0002 decision 13; Effect Model findings |
| 3 | Contracts | Events, commands, and queries as schemas; `Kit.context` with its declared contract | ADR 0003 decisions 1 and 2 |
| 4 | Aggregates | The relationship builder; `from`/`to` limited by type; id compatibility | ADR 0002 decisions 2 and 3; Drizzle findings |
| 5 | The graph | Collecting relationships; typing `getIn` across references | ADR 0002 open decision 7; ADR 0004 |
| 6 | Expressions | The operator algebra as data; compiling to `Optic`, `Predicate`, `Order` | ADR 0004 decision 7; authoring patterns |
| 7 | Lifecycle | Tagged-union stages; the transition table; narrowing per edge | ADR 0002 decisions 4 and 5; FoldKit findings |
| 8 | Evolve | `evolve`; the build-time evolution graph with `Arbitrary.schema` and superdiff | ADR 0002 decisions 6 to 8; superdiff findings |
| 9 | Guards | Named rules; the decision log; command execution order | ADR 0002 decisions 10 and 11 |
| 10 | Reads and reactions | Views compiled from expressions; policies | ADR 0003 decisions 7 and 8 |
| 11 | Between contexts | Publish, select, translate; versions; the changelog and impact report | ADR 0003 decisions 3 to 6 |
| 12 | Provenance | `source`; generated harness hooks and the CI check | ADR 0003 decisions 9 and 10 |

Layout is not in the outline: its alignment with the ADRs is ADR 0003 open decision 4, unrecorded.

Each lesson's shape, to confirm against effect.institute:

1. The decision, in a few sentences, linked to its ADR.
2. The Effect or TypeScript mechanism, shown in the pinned source.
3. An exercise: a stub with failing type tests (`@ts-expect-error`, `expectTypeOf`) and vitest specs.
4. The reference solution, revealed after the checks pass.

## Decisions settled with Warren (2026-12-02)

1. Sequence. Claude builds kit as defined in ADRs 0001 to 0004 and the sketch: a reference implementation. The tutorial is built afterwards from that implementation and teaches Warren to build kit in his own repository.
2. Repository. The reference implementation and the tutorial share one repository, separate from the Forge monorepo. Exercises live in their own folder in it; each lesson's solution is the reference implementation's code for that piece.
3. Explanations. A fork of effect.institute carries each lesson's decision and mechanism (shape steps 1 and 2) with its animation DSL.
4. No narration. The fork gets a step-driven mode that advances by keypress without audio, in place of the audio clock.
5. Exercises run locally: stubs with failing `tsc` type tests and vitest specs (shape steps 3 and 4).
6. Open ADR decisions. Lessons teach the option chosen in `kit-todo-sketch.md` and name the alternative in one line.

## Verified evidence to reuse

- `effect-authoring-patterns.md` examples type-check on `effect@4.1.7` with TypeScript 7.0.2, strict, `exactOptionalPropertyTypes`, and run correctly on sample data. The same setup suits lesson checks.
- Every Effect export named in ADR 0004 decision 7 exists at `effect@4.1.7`. Signatures were not checked.
- Nothing in the ADRs or sketch has been type-checked as a kit API. Lessons will be the first type tests of the design. A lesson that cannot be made to type-check is a finding about the design: record it as an ADR amendment, not a workaround.

## Lessons from the design sessions

- Read primary sources before teaching from them; several designs changed after reading source.
- Kit's grammar is small and domain-agnostic. ADR 0004 gates every operator; lessons must not introduce operators outside it.
- When a decision changes, update every dependent document in the same pass.

## Working preferences

- No em-dashes. Short replies. Lists of pros and cons when comparing options.
- Show API code inline before proposing an experiment.
- No editorializing in deliverables.
- Onto is a separate project. The architecture module is named Layout.

## Suggested skills

- `mattpocock-skills:teach`: the core loop for teaching Warren within the workspace.
- `mattpocock-skills:scaffold-exercises`: problem, solution, and explainer directories per lesson.
- `mattpocock-skills:prototype`: confirm each lesson's solution type-checks before writing the lesson.
- `mattpocock-skills:tdd`: write each lesson's failing checks first.
- `mattpocock-skills:writing-beats`: sequence each lesson's explanation.
- `anthropic-skills:frontend-design`: if the tutorial has a web interface.
- `mattpocock-skills:domain-modeling`: record any ADR amendment a lesson exposes.

## Status (2026-12-02, end of session)

Repository: `Therify/kit-reference` (not yet pushed from the session: the Claude GitHub App lacks access to the repo; a git bundle was delivered).

- `packages/kit`: reference implementation of lessons 0 to 12. 141 tests; TypeScript 7.0.2 strict. Differences from the ADRs and sketch are recorded as 29 proposed amendments in `FINDINGS.md`, mirrored to `reference/kit-reference-findings.md`.
- `example/`: the task application (Work, Notifications) on the reference kit. `bun run kit:build` writes the manifest, published surface, diagrams, provenance, the Claude Code pre-edit hook, and the CI check.
- `exercises/`: 12 exercises. `bun run exercises:verify` confirms each solution passes and each problem fails.
- `tutorial/`: the effect.institute fork. Silent narration (estimated timings, a clock-based player, arrow keys move by step), 13 chapters, rebranded. Its tests, lint, typecheck, and production build pass.

Not built: workflows, schedules, stories, metrics, generation contracts, store and pattern adapters, Layout.
