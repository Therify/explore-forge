# ADR draft: Time budgets with phases, and schedules with an end

- Status: Draft. Proposed number 0018. Not in the decision log until numbered.
- Date: 2026-12-06
- Deciders: Warren Sadler
- Cites: ADR 0004 (expression vocabulary); ADR 0005 (objective windows); ADR 0008 (ledger records); ADR 0013 (duration measures); sketch sections 2, 10a, 10d, 10e; `reference/100x-skills-mapping-findings.md`

## Context

Kit describes time as constants. A `Kit.term` holds a duration, `W.sleep` and `W.waitFor` take a term as a timeout, `Work.schedule` runs on an interval, and objectives have windows. None describes a deadline chosen at run time and the behavior that changes as it approaches.

The 100x suite (commit `c14a9a6`) keeps a deadline the owner gave in words, reads it back at every stage boundary, and changes what the run may do by fractions of it. A fill clock reserves the last tenth, at most an hour, for finishing, and refuses to finish before the work time is over. At 80 percent used, an unattended run hands over to wrap up. Wrap up switches to stubs at 50 percent. A judge needs 15 minutes, and its deadline is sized to what is left. No night child starts in the last hour. A watchdog is a recurring message that must have an end the owner chose, at most 7 days away, one at a time. In the mapping, 18 of 129 deterministic and codifiable steps depend on these rules. No Forge document proposes a base for them.

## Decision

We will define a time budget with `Kit.clock`. A time budget is owned by an aggregate, one per instance. It declares a reserve rule and named phases. A phase is a fraction of the budget used or a duration left.

We will set and stop a time budget only by commands on the owning aggregate. Setting records the start and the deadline as a ledger record. A budget set with `fill` forbids completion before the work time, the deadline less the reserve, is over. Stopping a fill budget requires a reason, recorded in the ledger.

We will emit `ClockPhaseEntered` when a budget enters a phase, so that policies react to it, for example by handing a run over to wrap up.

We will make time budget state readable in rules, gates, and workflow conditions through new expression roots: time left, fraction used, and whether a phase holds. This amends ADR 0004 by adding operators, which ADR 0004 requires to be recorded.

We will let a schedule declare `until`, an end that is a term or a time budget's deadline, and `singleton`, which allows one active instance per owner. A schedule scoped to an aggregate instance must declare `until`.

We will run time budgets on the virtual clock in stories, so that a story can advance a budget into a phase.

The draft fragment is in `reference/100x-skills-mapping-findings.md` section 9.2. It moves to the sketch on acceptance.

## Consequences

The build fails on a phase that names no threshold, on a fill budget with no reserve, and on an instance-scoped schedule with no `until`. Staleness (a run idle for 90 minutes) is a duration measure over the last record (ADR 0013) and needs no new primitive. Holds with a time to live on queue hand-outs belong to Kiln's work queue. ADR 0004 gains operators, an in-place change recorded by this decision. `claude/FORGE.md` gains Time budget and Phase in its vocabulary.

## Evidence

Read at `c14a9a6`: `lib/clock.mjs`, `lib/watchdog.mjs`, `lib/night.mjs` (lines 11, 141, 152), `lib/review.mjs` (lines 248 to 255), `lib/finish.mjs` (line 190), `skills/100x/references/unattended.md`, `skills/100x/references/fill.md`, `skills/100x-wrapup/SKILL.md`. No experiment has been run. Whether `effect/workflow` exposes the virtual clock a story needs is unconfirmed (it is listed unverified in `claude/FORGE.md`). `Kit.clock` and the expression roots are proposals.

## Open questions

1. Parsing a deadline from words (`until 6am`, `for 10 hours`) is intent, not configuration. Whether Kit ships a parser or leaves it to a generation contract.
2. The time zone a time of day is read in.
3. Whether phase thresholds are terms, so that they appear in the glossary and can be overridden per stage.
4. The longest `until` allowed for an instance-scoped schedule, and whether it is a platform floor or a team term.
