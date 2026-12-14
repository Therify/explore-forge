# ADR draft: Gates have severities, remedies, relaxation, and a recorded bypass

- Status: Draft. Proposed number 0020. Not in the decision log until numbered.
- Date: 2026-12-06
- Deciders: Warren Sadler
- Cites: ADR 0002 (guards, decision log); ADR 0004 (expressions); ADR 0005 (decision 5, Kiln exit conditions); ADR 0008 (ledger); ADR 0013 (optional budget gate); draft evidence ADR; draft time budget ADR; `reference/100x-skills-mapping-findings.md`

## Context

`claude/FORGE.md` lists Gate as a word and as a Kiln seam: a check that decides whether work is accepted or an operation is admitted. Guards admit commands on lifecycle edges (ADR 0002), and Kiln exit conditions reference objectives (ADR 0005 decision 5). Neither gives a gate an authoring form.

The 100x suite (commit `c14a9a6`) has ten gates. The largest, `100x finish`, runs about forty checks over run facts, asks, the clock, signed screen runs, output files, the property ledger, loop files, and judge rounds. Each check either refuses or warns, and each refusal names the command that fixes it. A damaged input refuses. Some refusals become warnings in a time phase: fewer polish passes than configured is a warning once 80 percent of the clock is used. A waiver is a recorded decision with a reason. In the mapping, 10 of 129 deterministic and codifiable steps depend on these features beyond what rules provide, and 20 steps are gates of some kind.

## Decision

We will declare a gate on an aggregate or on a Kiln stage. A gate holds named checks in two groups, `refuse` and `warn`. A check is a predicate over aggregate state (ADR 0004), over evidence references (draft evidence ADR), over time budgets (draft time budget ADR), or an objective condition (ADR 0005).

We will give each check a remedy: text that the refusal shows, naming what to do.

We will record every gate evaluation as a `GateEvaluated` record in the ledger, with the outcome of each check, the evidence positions it read, and the time budget state, in the way `GuardEvaluated` records a guard.

We will make gates fail closed. A check whose input cannot be read refuses.

We will let a gate declare `relax`: a refusal becomes a warning while a named time budget phase holds. The relaxation is recorded in the gate evaluation.

We will make a bypass a command. A role granted `Gate.Bypass` for a gate may pass named refusing checks with a reason. The bypass is a ledger record, and projections of the run show it.

We will treat Kiln stage exit conditions as gates. `exit: [o.met(...)]` in ADR 0005 decision 5 is a refusing check of that gate. Guards remain the admission check for commands; gates are the admission check for stage exit and completion. Both use the same expression vocabulary.

The draft fragment is in `reference/100x-skills-mapping-findings.md` section 9.4. It moves to the sketch on acceptance.

## Consequences

The build fails on a check with no remedy, on a `relax` that names an undeclared phase, and on a bypass grant for a check that does not exist. The optional budget gate of ADR 0013 becomes a refusing check over a cost measure. ADR 0005 decision 5 is not superseded; its exit form is read as a gate check. `claude/FORGE.md` replaces its Gate definition with one that points to this decision, an in-place edit.

## Evidence

Read at `c14a9a6`: `lib/finish.mjs` (lines 143 to 296), `lib/review.mjs` (line 120), `lib/prompt.mjs` (line 119), `lib/solo-check.mjs`, `lib/verify.mjs` (line 285), `lib/clock.mjs` (line 132), `lib/spend.mjs` (line 77). The Kiln notes record stage exit conditions with recorded bypass, with no ADR. No experiment has been run. `gate`, `Gate.*`, and `GateEvaluated` are proposals.

## Open questions

1. Whether a warning needs an acknowledgement before completion, or only appears on projections.
2. Whether a gate on a stage can read evidence from an earlier stage of a different work item.
3. How a gate evaluation is replayed when an evidence record it read is later found stale.
