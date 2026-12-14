# ADR draft: Bounded iteration in workflows

- Status: Draft. Proposed number 0021. Not in the decision log until numbered.
- Date: 2026-12-06
- Deciders: Warren Sadler
- Cites: ADR 0005 (objectives, `prefer`); ADR 0006 (decision 3, attempts; decision 6, replay); ADR 0008 (ledger); draft time budget ADR; sketch section 10; `reference/100x-skills-mapping-findings.md`

## Context

Kit workflows have `step`, `sleep`, `signal`, and `send` (sketch section 10). Objectives have `prefer` with a direction (ADR 0005). Nothing describes work that repeats until it is good enough, which is most of what a software factory does between stage entry and stage exit.

The 100x suite (commit `c14a9a6`) has seven loops. Polish passes measure before, act, measure after, keep or revert, and end each pass with an independent judge. Fill rounds walk ten lenses, keep a change only when a measurement improves, and move a `best` tag to it. Judge rounds move through lenses (code, then product, then the ship test) and skip a lens whose last round found no blocker or major. A grind ends on a green ship test, on three ship tests in a row with no lower count of blockers and majors, at 15 rounds, or when the clock has no room for a judge. Bake-off judging stops when the verdict "ahead" can no longer be reached, and never because of a lead. In the mapping, 8 of 129 deterministic and codifiable steps depend on these rules directly, and the judge, grind, polish, and fill compositions are built on them.

## Decision

We will add `W.iterate` to the workflow primitives. An iteration has a lens schedule (a finite list, optionally repeated in laps), a body that is a durable step, a progress order over body results, and termination terms.

We will provide these termination terms: an objective met (`W.met`), stalled for a number of iterations by the progress order (`W.stalled`), a limit given as a term (`W.limit`), no room on a time budget for a minimum duration (`W.room`), and a predicate that the goal is no longer reachable (`W.unreachable`). The first term to hold ends the iteration.

We will let a lens schedule skip a lens whose previous result met a convergence predicate declared for that lens.

We will record each iteration's result and the termination reason as ledger records. Termination is decided only from recorded results, so an exact replay (ADR 0006 decision 6) ends at the same iteration.

We will provide `W.keepIfBetter`, which compares a measure before and after a body by an order and returns to a checkpoint when the result is not better. The checkpoint is a service the workflow requires, provided by Kiln's version control provider.

We will keep attempts and iterations distinct. An attempt retries the same step under one operation id (ADR 0006 decision 3). An iteration is a new step with its own operation id.

The draft fragment is in `reference/100x-skills-mapping-findings.md` section 9.5. It moves to the sketch on acceptance.

## Consequences

The build fails on an iteration with no termination term that is a limit or a time budget, so every iteration is bounded. The declared workflow form (sketch section 10b) gains the same primitive. Stories can drive an iteration with recorded body results and assert the termination reason. `claude/FORGE.md` gains Iteration and Lens in its vocabulary.

## Evidence

Read at `c14a9a6`: `lib/rounds.mjs` (lines 23 to 120), `skills/100x/references/polish.md`, `skills/100x/references/fill.md`, `skills/100x-grind/SKILL.md`, `skills/100x-bakeoff/SKILL.md`. No experiment has been run. Whether `effect/workflow` supports a durable loop with a checkpoint per iteration at `effect@4.1.7` is unconfirmed. `W.iterate`, `W.keepIfBetter`, and the termination terms are proposals.

## Open questions

1. How a lap raises the bar, which `fill.md` describes as more sizes, a longer soak, and odder data.
2. Whether the independent look at the end of each iteration is part of the primitive or a step in the body.
3. Whether the version control checkpoint is a Kiln service or an Alchemy resource that Kit can name.
