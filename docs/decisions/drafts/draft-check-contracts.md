# ADR draft: Check contracts declare subject, level, and strength

- Status: Draft. Proposed number 0019. Not in the decision log until numbered.
- Date: 2026-12-06
- Deciders: Warren Sadler
- Cites: ADR 0002 (lifecycle checks at the build); ADR 0003 (provenance); ADR 0005 (decision 7, scenarios); ADR 0013 (measures); draft evidence ADR; sketch sections 10e and 14; `reference/100x-skills-mapping-findings.md`

## Context

Kit generates tests for what it defines: each lifecycle edge, each `evolve` case, each guard, each invariant, each view (sketch section 14). Code a team or an agent writes outside those definitions is covered by no declared check, and a generated test says nothing about its own strength.

The 100x suite (commit `c14a9a6`) keeps a ledger of properties for exactly that code. A property has one of six kinds (state, transition, precondition, postcondition, invariant, liveness), one of three levels (exhaustive, bounded, sampled), the paths it covers with their hash, and the command that checks it. It counts only after it has failed on a seeded defect, and `verify mutate` measures how many planted defects it catches. `run` refuses a check declared exhaustive when the checker reports bounded. `verify gaps` lists changed code with no property, and `verify waive` records a reason for code with nothing to state. Screen runs, simulators, and the prose lint are checks of the same shape with a parameter matrix. In the mapping, 13 of 129 deterministic and codifiable steps depend on a declared check.

## Decision

We will declare checks with `check` on a context. A check has a description, a kind from the six above, a level from the three above, the paths or kit nodes it covers, what runs it (a command, a Block, or a story), the evidence class it produces, and the strength it must show.

We will require strength to be shown before a check's evidence counts. `redProof` requires a failing run on a seeded defect, recorded before the first passing run. A mutation floor requires a mutation report whose score meets the floor. Both are evidence records attested by the Kiln check runner, which runs mutations in copies and leaves the workspace untouched.

We will refuse a check result whose reported level is weaker than its declared level.

We will compute coverage at the build. Files whose source is `team` or `agent` (ADR 0003) are covered by the checks whose paths include them. A changed file with no check is reported. A waiver is a command with a reason, recorded in the ledger. Files whose source is `kit` are covered by kit's generated tests.

We will give kit's generated tests a kind and a level, so that generated and declared checks enter one ledger and one coverage report. A story is a check of kind `transition` or `liveness` at level `bounded`.

The draft fragment is in `reference/100x-skills-mapping-findings.md` section 9.3. It moves to the sketch on acceptance.

## Consequences

The build fails on a check with no evidence class, on a `redProof` check with no seeding method, and on a covered path outside the Layout. Blocks may ship checks, for example a screen matrix. Kiln stage exit conditions reference checks through the gates draft. `claude/FORGE.md` gains Check, Level, and Red proof in its vocabulary.

## Evidence

Read at `c14a9a6`: `lib/verify.mjs`, `lib/mutate.mjs` (line 518), `lib/mutate-all.mjs`, `lib/page-checks.mjs`, `skills/100x/references/properties.md`, `skills/100x/references/must-not-break.md`. An outside test recorded in `properties.md` planted 92 single-edit defects in a 100x run and 7 passed its checks; that report was not read. No experiment has been run. `Context.check`, `Check.command`, `Check.block`, and `Check.atLeast` are proposals.

## Open questions

1. How a seeded defect is made for languages other than JavaScript and TypeScript, which `verify mutate` handles today.
2. Whether `decisions/0000-founding-requirements.md` defines assurance levels that should replace exhaustive, bounded, and sampled. That file is named in `claude/FORGE.md` and is not in the project.
3. Whether a liveness check needs declared fairness assumptions, as the 100x property checker requires.
