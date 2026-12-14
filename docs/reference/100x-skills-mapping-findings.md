# 100x skills mapped onto Kit and Kiln

- Source: `DeadInternetStudios/100x-engineer-skill`, MIT, package version 0.1.6
- Pin: commit `c14a9a6` (merge of pull request 57), read on 2026-12-06
- Taken: the concrete operations of the 15 skills and the 31 CLI commands, the invariants the CLI enforces, and the grammars they share
- Rejected: the Cursor SDK specifics (`helper`, `review-verify` hook logs) as Kit concepts; they are adapter detail for Kiln's agent provider
- Landed in: draft ADRs in `decisions/drafts/` (evidence, time budgets, checks, gates, iteration). None is numbered or accepted.

Date: 2026-12-06. Audience: the session that maps the 100x skills onto Forge primitives, and the Kit and Kiln authors.

## 1. Summary

The 100x suite is one router skill, 12 mode skills, `prove-it`, the vendored `unslop-text`, and a Node CLI. Read at the operation level, it decomposes into 154 steps: 82 deterministic, 47 codifiable, 22 judgment, and 3 verification. The 129 deterministic and codifiable steps are mapped below. 6 rest on primitives that exist today in Effect or Alchemy, 38 on primitives proposed in ADRs 0001 to 0016 or the task sketch, 18 on Kiln requirements recorded in the Kiln notes with no ADR, and 67 on capabilities that no Forge document proposes.

The operations reduce to twelve grammars: record, lifecycle, clock, evidence, gate, probe, iteration, delegation, intent, projection, configuration, and workspace. Every skill is a composition of their operators (section 5). Record, lifecycle, and projection map onto proposed Kit primitives with little change. Evidence, clock, probe, gate, and iteration do not.

Missing Kit capabilities, by the number of mapped steps that depend on each:

| Rank | Capability | Steps | Nearest proposed base |
|---|---|---|---|
| 1 | Evidence and attestation | 27 | ADR 0012 hash chain; ADR 0003 provenance |
| 2 | Time budgets | 18 | `Kit.term` durations; `W.sleep`; `Work.schedule` |
| 3 | Check contracts | 13 | stories; kit-generated lifecycle and invariant tests |
| 4 | Gates with severity, remediation, and bypass | 10 | rules (ADR 0004); Kiln exit conditions (ADR 0005 decision 5) |
| 5 | Model provenance on agent actors | 9 | `independentReview` rule (sketch section 7); usage records (ADR 0014) |
| 6 | Bounded iteration | 8 | workflow primitives (sketch section 10); `prefer` objectives |
| 6 | Layered term overrides and presets | 8 | `Kit.term`; Alchemy stage configuration |

Kiln requirements that 100x depends on and that have no ADR: a version control provider (9 steps), mode profiles as per-class policy (6), sandbox process supervision (5), and a work queue with caps and retries (5). Five steps belong to a Bench library (sealed assignments, blinding, a sign test), not to Kit.

The first hypothesis in the handoff holds in part. The journal maps onto the ledger. Gates do not map onto objectives: 100x gates read evidence artifacts (signed files, output files, hashes, timestamps), and objectives read measures. The clock is a gap with no proposed base, as stated, and it ranks second by dependent steps; evidence ranks first.

## 2. Method

Each skill's numbered steps, its stage guides in `skills/100x/references/`, and the CLI module behind each command it names were read. A step is one concrete operation. Each was given one class:

| Class | Meaning |
|---|---|
| D, deterministic | Already performed by CLI code |
| C, codifiable | Written as prose today; its outcome can be decided by code |
| J, judgment | Needs a model or a person |
| V, verification | Runs a check and reads its output |

Each deterministic or codifiable step was then given a grammar, a Forge primitive, and a status:

| Status | Meaning |
|---|---|
| Existing | Available in Effect or Alchemy at the pinned versions |
| Proposed | Named in ADRs 0001 to 0016, `claude/kit-todo-sketch.md`, or `claude/FORGE.md` |
| Stated | Recorded in the Kiln notes as a requirement, with no ADR |
| Missing | Named in no Forge document |

The earlier Stage 1 run (commit `f2fba0d`) counted 117 steps: 35 deterministic, 33 codifiable, 41 judgment, 8 verification. This run is finer for the CLI: it lists 25 operations of commands that no single skill owns (`verify`, `shots`, `seal`, `finish` checks, `clock`, `watchdog`, `config`) and splits compound skill steps into their operations. It lists judgment steps only where a skill states one, so its judgment count is not comparable with the earlier run. The Stage 1 prompt was not attached to this session, and its section structure was not reproduced.

| Skill | D | C | J | V | Total |
|---|---|---|---|---|---|
| 100x | 16 | 15 | 8 | 0 | 39 |
| 100x-judge | 8 | 3 | 1 | 1 | 13 |
| 100x-grind | 2 | 4 | 1 | 0 | 7 |
| 100x-mockup | 3 | 3 | 2 | 0 | 8 |
| 100x-overnight | 7 | 3 | 0 | 0 | 10 |
| 100x-report | 3 | 1 | 0 | 0 | 4 |
| 100x-setup | 3 | 2 | 2 | 0 | 7 |
| 100x-solo | 2 | 0 | 1 | 0 | 3 |
| 100x-status | 1 | 1 | 0 | 0 | 2 |
| 100x-wrapup | 1 | 6 | 3 | 0 | 10 |
| 100x-continue | 1 | 5 | 0 | 0 | 6 |
| 100x-adhd | 0 | 2 | 1 | 0 | 3 |
| 100x-bakeoff | 8 | 0 | 0 | 0 | 8 |
| CLI, no single skill | 25 | 0 | 0 | 0 | 25 |
| prove-it | 0 | 2 | 1 | 1 | 4 |
| unslop-text | 2 | 0 | 2 | 1 | 5 |
| Total | 82 | 47 | 22 | 3 | 154 |

## 3. What the code does

The CLI holds every step whose outcome can be checked, so that a skill says "run X" and `100x finish` can refuse a run whose evidence is missing. State lives in files: per project under `.100x/`, globally under `~/.100x/`, and the property ledger under `verify/` in git.

| Store | Shape | Writer | Read by |
|---|---|---|---|
| `.100x/decisions.tsv` | Append-only rows: ts, phase (closed set), decision, why, evidence (prefix `measured.`, `inferred.`, or `guess.`), result | `log` | status, report, finish, in-progress |
| `.100x/run.json` | Closed key set, typed per key; dotted-path `set`, `push`, `unset` | `run` | finish, report, morning |
| `.100x/project.md` | Prompt sections and an Asks ledger: `- [ ]`, `- [x] (evidence: ...)`, `- [~] (dropped: reason)` | the agent | prompt check, finish |
| `.100x/STATE.md` | Stage, Next, Open risks | the agent | continue, status, watchdog tick |
| `.100x/clock.json` | setAt, deadline, fill, stopped | `clock` | finish, review-call, watchdog, status |
| `.100x/watchdog.json` | One scheduled task id, interval, end | `watchdog` | status |
| `.100x/review/rounds.json` | Round entries: slot, lens, severities, ready, findings hash | `brief`, `triage` | finish, grind |
| `.100x/helpers.jsonl` | One row per helper: model, status, seconds, tokens | `helper run` | status, budget gate, closing line |
| `.100x/shots/<label>/matrix.json` and `.seal` | Viewport by state results, signed with HMAC-SHA256 of `~/.100x/audit.key` | `shots` | finish |
| `verify/ledger.tsv`, `history.tsv`, `red/`, `mutation/` | One row per property: kind, covers, covers hash, command, level, red, status | `verify` | finish, status |
| `~/.100x/runs.jsonl` | One row per finished run, upserted by run id | `finish` | morning, registry |
| `~/.100x/night/*.json` | Projects: waiting, running, finished, blocked; attempts; reservedAt | `night` | night, watchdog |

`finished.json` is written only by `100x finish`, and `100x status` trusts it only when its run id matches the run (`docs/design.md`). This single-writer rule recurs: `run.json` is never edited by hand, and solo mode, once set, is lifted only by the owner.

## 4. The twelve grammars

A grammar here is a small set of operators over one kind of value, with the laws the CLI enforces on them. The laws are the part worth carrying into Forge, because each one is a check the code performs today and a build or runtime error in a Forge equivalent.

Steps per grammar, deterministic and codifiable only: gate 20, projection 14, evidence 14, lifecycle 12, delegation 12, workspace 11, probe 11, configuration 10, iteration 8, clock 8, record 7, intent 2. A step that touches several grammars is counted under its main one; the gap counts in section 7 count every dependency.

### 4.1 Record

An append-only journal of typed rows.

| Operator | 100x instance |
|---|---|
| `append(row)` | `100x log <phase> <decision> <why> [evidence] [result]` (`lib/decisions.mjs:L15`) |
| `start(runId)` | `log --start` writes a `start` row that marks where a run begins (`lib/decisions.mjs:L48`) |
| `tail(n)`, `since(t)` | `log --tail`; `in-progress` reads the latest start rows |
| `upsert(key, row)` | registry of finished runs by run id (`lib/registry.mjs:L49`) |

Laws: rows are never edited; `phase` comes from a closed set (`references/decisions.md`); a row with no evidence is stored as `guess, no evidence yet`; a cell that starts with `= + - @` is quoted so the file cannot be read as a formula; the log ends with a `done` row after a clean finish.

Forge home: the ledger (ADR 0008) and `Kit.event` classes with `emit` (ADR 0015). The registry is a ledger consumer with its own checkpoint (ADR 0009). Status: Proposed.

### 4.2 Lifecycle

A field typed as a tagged union of stages, changed only by commands.

| Lifecycle | Stages | Source |
|---|---|---|
| Run | Open, Core, Build, Depth, Polish, Must not break, Review, Ship, Finish; tag `100x/<stage>` at each exit | `skills/100x/SKILL.md:L106` |
| Ask | open, done with evidence, dropped with reason | `lib/finish.mjs` (asks checks) |
| Finding | accept, reject, defer; a blocker cannot be deferred; a finding with no severity word counts as a blocker | `lib/review.mjs:L146` |
| Review round | open, findings written, triaged, closed with a findings hash | `lib/rounds.mjs:L172` |
| Night project | waiting, running, finished, blocked; at most 2 attempts | `lib/night.mjs:L39` |
| Property | added, holds, broken, stale; synced, amended, retired, waived | `lib/verify.mjs:L121` |
| Feature (wrap up) | works, half, broken, not started | `skills/100x-wrapup/SKILL.md:L28` |

Laws: only `100x finish` moves a run to finished; `continue` never creates a second run (`skills/100x-continue/SKILL.md:L27`); a `mode` of solo is sticky.

Forge home: Kit lifecycles, commands, guards, and `evolve` (ADR 0002, ADR 0016). `run set|push|unset` on dotted paths is a command that changes state through optics. Status: Proposed.

### 4.3 Clock

A deadline the owner chose, read back at every boundary, whose fractions change what the run may do.

| Operator | 100x instance |
|---|---|
| `parse(words) -> instant` | `17:30`, `5pm`, `+90m`, `for 10 hours`, `until 6am`, `2 days`; a passed time of day means tomorrow (`lib/clock.mjs:L14`) |
| `set(deadline, fill)` | `clock set`; refused under one minute (`lib/clock.mjs:L53`) |
| `status -> left, used%` | `clock` |
| `reserve(total)` | `min(60, max(1, round(total * 0.1)))` minutes kept for finish on a fill clock |
| `stop(reason)` | the only early exit from a fill clock; the report shows the reason |
| `phase(threshold)` | 20 percent left hands over to wrap up; on a fill clock, 80 percent used with no working version (`references/unattended.md`); wrap up switches to stubs at 50 percent used (`skills/100x-wrapup/SKILL.md:L31`) |
| `room(minimum)` | a judge needs 15 minutes; the deadline given to it is sized to the clock (`lib/review.mjs:L248`) |
| `lastStart(window)` | no new night child in the last 60 minutes (`lib/night.mjs:L11`) |
| `hold(ttl)` | a handed-out child start is held 10 minutes until `night record` confirms it (`lib/night.mjs:L141`) |
| `stale(window)` | STATE.md older than the last decision by 30 minutes is flagged (`lib/status.mjs:L109`); a run idle 90 minutes is shown as idle (`lib/in-progress.mjs:L19`) |
| `lease(end)` | the watchdog: a scheduled message bounded by the clock or the night (`lib/watchdog.mjs:L16`) |

Laws: a scheduled task needs an end the owner chose, and an end more than 7 days away is no end; one watchdog at a time, and the same id again only renews it; a stopped fill clock gives no end to a watchdog; finish refuses on a fill clock until the work time is over; a damaged clock file is reported, never read as no clock; a tick grants no permission and tells the agent to delete the task after the end.

Forge home: none as a whole. `Kit.term` holds durations, `W.sleep` and `W.waitFor` take a term as a timeout, `Work.schedule` runs on an interval (sketch sections 2, 10a, 10d), and objectives have windows (ADR 0005). None expresses a deadline set at run time, a fraction of it, a reserve, or a recurring schedule whose end is another resource's deadline. Status: Missing.

### 4.4 Evidence

A claim, the artifact that backs it, and who vouches for the artifact.

| Operator | 100x instance |
|---|---|
| `classify(claim)` | evidence column prefix `measured.`, `inferred.`, `guess.` |
| `pointsAt(text)` | a reason or ask evidence must name a commit, a path, a command in backticks, or a number (`lib/review.mjs:L94`) |
| `sign(file)` | HMAC-SHA256 with a machine key; `.seal` beside the file (`lib/seal.mjs:L42`) |
| `bind(subject)` | `covers_hash` binds a property to the bytes of its covered files (`lib/verify.mjs:L68`); a red file's header binds it to its command (`lib/verify.mjs:L83`); a closed round stores its findings hash (`lib/rounds.mjs:L137`) |
| `fresh(after)` | the matrix must be from a shots run that began after the run began and looked at the run's own address (`lib/finish.mjs:L48`) |
| `receipt(asked, ran)` | the SDK's report of the model and settings that ran, signed; exit 3 when they differ (`lib/receipt.mjs`) |
| `redProof(check)` | a failing run on a seeded defect, made by the tool (`lib/verify.mjs:L101`) |
| `seal-then-reveal` | the bake-off key hash is logged before any judge starts, and each verdict copies its prefix (`skills/100x-bakeoff/SKILL.md:L32`) |
| `snapshot(before)` | `unslop begin` keeps the text before a rewrite so `check` can compare facts |

Laws: a number typed by hand has no valid signature; a check that never failed proves nothing; a property whose covered code changed since its last sync is stale; a model named in a note is only what someone wrote; a verdict that names an arm is void; evidence that points at nothing a reader can check is refused.

Forge home: in part. ADR 0012 gives the ledger a hash chain and signed heads, and ADR 0003 records the `source` of each file. Neither describes a claim, its class, the artifact behind it, a binding to the subject's bytes, freshness against a run, or an attestation by the tool that measured it. Status: Missing.

### 4.5 Gate

A set of named checks that admit or refuse, each with a severity and a message that names the fix.

| Gate | Reads | Source |
|---|---|---|
| finish | run facts, asks, clock, matrix seal, must-not-break output, ledger rows, loop files, rounds, git status | `lib/finish.mjs:L143` |
| triage | findings and triage lines | `lib/review.mjs:L120` |
| prompt check | prompt sections | `lib/prompt.mjs:L119` |
| solo check | challenge files owed per stage | `lib/solo-check.mjs:L18` |
| ledger check | property rows: stale, broken, never failed, red typed by hand | `lib/verify.mjs:L285` |
| fill gate | the clock | `lib/clock.mjs:L132` |
| budget | helper token total against `budget.tokens` | `lib/spend.mjs:L77` |
| judge room | the clock | `lib/review.mjs:L255` |
| night admission | running count, holds, the clock | `lib/night.mjs:L152` |
| watchdog end | clock and night | `lib/watchdog.mjs:L16` |

Laws: errors refuse and warnings report; a gate fails closed on a damaged input; each refusal names the command that fixes it; some refusals relax under a time phase (fewer polish passes are a warning after 80 percent of the clock, `lib/finish.mjs:L190`); a waiver is a recorded decision with a reason (`verify waive`).

Forge home: in part. Rules compile expressions over aggregate state (ADR 0004), and Kiln exit conditions reference objectives (ADR 0005 decision 5). Neither has severities, remediation text, predicates over artifacts, or a recorded bypass. Status: Missing.

### 4.6 Probe

Run something against the artifact over a parameter matrix, and reduce the results to counts.

| Probe | Matrix | Result |
|---|---|---|
| `shots` | viewports by states by checks; presets standard, phone, tablet, desktop, all, all-rotate | broken, weak, info counts; strings in `texts.txt` (`lib/page-checks.mjs:L2`) |
| `verify run` | one property command | holds or broken, with a level: exhaustive, bounded, sampled |
| `verify mutate` | sites by operator swap, sampled by seed, 300 by default | killed, survived, invalid, timeouts, score (`lib/mutate.mjs:L518`) |
| property checker | every reachable state of a small model | the six kinds: state, transition, precondition, postcondition, invariant, liveness |
| economy simulator, fresh-data, asset check | per kind | pass or fail with numbers |
| `text lint` | profile | slop per 1000 words, clarity |

Laws: a check shows it can fail before it counts; a level states what the check really does, and `run` refuses `exhaustive` when the checker says bounded; a check runs after the last edit; probes run in copies and leave the project's files untouched.

Forge home: in part. Measures read records and reduce them (ADR 0013), and stories run in memory (sketch section 10e). There is no declaration of a check: its subject, its matrix, its level, its command, and the strength it must show. Status: Missing.

### 4.7 Iteration

Repeat a body over a schedule of lenses until a termination condition holds, keeping the best result.

| Loop | Body | Ends when | Source |
|---|---|---|---|
| polish passes | shoot before, act, shoot after, keep or revert, tag, loop judge | `polish.passes` reached | `references/polish.md` |
| fill rounds | lens 1 to 10, measure, change one kind of thing, measure, keep with `tag -f 100x/best` or revert | work time over | `references/fill.md` |
| judge rounds | brief, judge, triage, fix | rounds done; a lens that converged is skipped | `lib/rounds.mjs:L69` |
| grind | judge rounds | green, stalled after 3 ship tests with no lower worry, 15 rounds, or no room on the clock | `lib/rounds.mjs:L85` |
| core pivots | rebuild the riskiest slice | at most two pivots | `references/core.md` |
| failure | retry one thing | three attempts, then simplify | `skills/100x/SKILL.md:L135` |
| bake-off judging | judge one folder | every verdict in, or "ahead" no longer reachable | `skills/100x-bakeoff/SKILL.md:L36` |

Laws: every loop ends with an independent look before the next one starts; a stall is measured on a lexicographic order (blockers plus majors first, findings second); a lead is never a reason to stop, unreachability is; a finding that comes back means a different fix.

Forge home: none. Workflows have `step`, `sleep`, `signal`, and `send` (sketch section 10), and objectives have `prefer` with a direction (ADR 0005). There is no loop with a lens schedule, a progress order, a checkpoint to revert to, or termination terms. Status: Missing.

### 4.8 Delegation

Start another agent with a role, a model, a task, and a deadline; wait; collect its file; confirm who ran.

| Operator | 100x instance |
|---|---|
| `plan(role)` | `review-call`: via command, harness, none, or self (`lib/review.mjs:L463`) |
| `spawn(task, model, cwd, deadline)` | `review-run`, `helper run --minutes`, `night next` hands out a `delegateTask` |
| `await(file or exit)` | findings.md ends with a Verdict section, or the process exits |
| `cap(atOnce)` | children only; judges and the thread do not count |
| `retry(max)`, `block(reason)` | night children, 2 attempts |
| `verify(asked, ran)` | receipt or app hook log |
| `spend(tokens)` | `helpers.jsonl`, refused past `budget.tokens` |

Laws: the judge is never the builder's model when another vendor exists; a judge sees only the task and the brief; a call that waits for a long review is never used, because it gives up after about a minute; the cap is about the same time, never a total.

Forge home: generation contracts declare the agent-authored unit with a model reference and a budget (sketch section 12, ADR 0005); Kiln executes contracts and resolves the model (`claude/FORGE.md`); attempts and operation ids are in ADR 0006 decision 3; budgets in ADR 0013. Queues, caps, and agent dispatch are Kiln requirements with no ADR. Model provenance on the acting agent is Missing.

### 4.9 Intent

Turn the owner's words into typed values.

Instances: number phrases detected by regex (`lib/triggers.mjs:L15`), briefs split on `---`, a wake time from words, a setup answer sorted into five roles. The regex parts are deterministic; the sorting is judgment.

Forge home: a generation contract with an output schema (sketch section 12) for the judged part; a deterministic parser in front of it for the rest. Status: Proposed.

### 4.10 Projection

Pure functions from state and records to text with a fixed shape.

Instances: the pre-flight (at most 12 lines), status (at most 6), continue (at most 3), the final message, the closing line (under 200 characters, with a light computed from the run), the morning ranking (mockups last, then verdict, then outcomes), the report, the plain-words table that maps setting names to the owner's words. `finish` refuses facts longer than their caps (title 70, pitch 240, verdictWhy 320).

Forge home: views and queries (ADR 0003), `Order` for rankings (ADR 0004), narrative output (ADR 0005 decision 10), Effect Schema length constraints. The plain-words table is a display label per term. Status: Proposed.

### 4.11 Configuration

Defaults, then global, then project; objects merge and arrays replace; a preset moves several keys; a role is a provider, a model, and options, and writing a role nulls options the new model lacks.

Forge home: Alchemy stage configuration holds per-stage values, and `Kit.term` holds named values. Overriding a term per run or per project, and a named bundle of overrides, are not described. Status: Missing.

### 4.12 Workspace

Version control and processes on the machine: `git init`, exclude, branch `100x/<slug>`, tags per stage, a movable `100x/best`, stash, a detached worktree for a clean check, copies of tracked files for mutation, a free port, a dev server supervised in the background, a token-guarded local server.

Forge home: the Kiln notes require a version control provider and a sandbox; no ADR records either. Status: Stated.

## 5. Skills as compositions

Each skill is a sequence of grammar operators with judgment steps between them. `J(...)` marks a step a model performs. The notation is `grammar.operator`.

| Skill | Composition |
|---|---|
| 100x, Stage 0 | `intent.parse(brief)` → `J(read)` → `lifecycle.create(Run)` → `config.resolve` → `J(prompt)` → `gate(prompt)` → `config.override(number phrases)` → `clock.set` → `clock.lease(watchdog)` → `record.start` → `projection(pre-flight)` |
| 100x, each stage exit | `evidence.attach(asks)` → `gate(asks closed with evidence)` → `lifecycle.transition(stage)` → `workspace.commit` → `workspace.tag` → `record.append` |
| 100x, polish pass | `probe(shots, before)` → `J(act)` → `probe(shots, after)` → `iteration.keep or revert` → `workspace.tag` → `delegation.spawn(loop judge)` → `gate(judge.md shape)` → `J(answers)` |
| 100x, must not break | `J(write check)` → `probe.redProof` → `probe.run` → `evidence.attach(output, numbers)` → `lifecycle.set(mustNotBreak)` |
| 100x-judge, one round | `clock.room(15 min)` → `delegation.plan` → `workspace.commit` → `iteration.carry(brief)` → `record.append` → `delegation.spawn` → `evidence.receipt` → `delegation.await` → `J(triage)` → `gate(triage references)` → `iteration.advance(skip converged lens)` → `lifecycle.set(review)` |
| 100x-grind | `iteration.until(green, stalled(3, worry), limit(15), clock.room)` around the judge round |
| 100x-mockup | `lifecycle.create(Run, profile mockup)` → `clock.set(15 min)` → `J(build)` → `probe(shots, 2 viewports, key step)` → `lifecycle.set(unreviewed)` → `gate(mockup profile)` |
| 100x-wrapup | `clock.parse` → `workspace.branch` → `J(path)` → `lifecycle.classify(features)` → `clock.phase(50%)` → `J(stubs)` → `probe(clean worktree)` → `workspace.tag` → `record.append(done)` |
| 100x-overnight | `intent.parse(briefs, wake time)` → `clock.set` → `clock.lease(watchdog)` → `delegation.enqueue` → loop of `delegation.admit(cap, hold, clock.lastStart)` → `delegation.spawn` → `projection(status)` → `delegation.retry or block` → `projection(ranking)` |
| 100x-continue | `projection(status)` → `lifecycle.match(stage)` → `record.append(resume)` → resume under the run's profile → `workspace.stash` when a step is half made |
| 100x-status | `projection(status)` with `clock.stale(30 min)` → `projection(six lines)` |
| 100x-report | `projection(rank)` with `clock.stale(90 min)` → `workspace.serve` → `projection(ranking words)` |
| 100x-setup | `config.resolve` → `J(sort roles)` → `gate(judge vendor differs)` → `gate(id pattern)` → `config.override(roles, preset)` → `gate(schema)` |
| 100x-solo | the 100x composition with `delegation` removed by profile and each judge replaced by `J(challenge)` → `gate(challenge files)` |
| 100x-bakeoff | `probe.design` → per arm: `delegation.spawn` → `evidence.receipt` → `evidence.seal(key)` → per folder: `delegation.spawn(blind)` → `gate(sign test)` → `iteration.until(every verdict, ahead unreachable)` → `projection(gallery)` |
| finish (CLI) | `gate(refuse: [...], warn: [...])` over `evidence`, `clock`, `lifecycle`, and `workspace` → `lifecycle.transition(finished)` → `record.upsert(registry)` → `projection(final message, closing line)` |
| verify procedure | `J(extract six properties)` → `probe.declare(check)` → `evidence.attest(run)` → `probe.strength(mutate)` → `evidence.fresh(covers hash)` |
| prove-it | `evidence.claim` → `J(smallest falsifying check)` → `probe.run` after the last edit → `evidence.scope` → `evidence.unverified` |

Three compositions recur and are candidates for named building blocks: the stage exit (evidence, gate, transition, checkpoint, record), the measured change (probe before, act, probe after, keep or revert), and the independent look (spawn, receipt, await, gate on the judge's file).

## 6. Mapping table

One row per deterministic or codifiable step. Source is the file and line read at `c14a9a6`. Basis names the ADR, sketch section, or document the primitive comes from; for a Missing row it names the nearest proposed base. Gaps name the capabilities in section 7 that the row depends on: EVI evidence, CLK time budgets, CHK check contracts, GATE gates, IND model provenance, LOOP iteration, CFG term overrides, VCS version control, PROF profiles, PROC processes, QUEUE work queue, BENCH bench.

| # | Skill | Source | Step | Class | Grammar | Forge primitive | Layer | Status | Basis | Gaps |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 100x | `lib/triggers.mjs:L15` | Detect number phrases (versions, length of work, rounds, no verification, max subagents) with the line of each | D | Intent | Kit generation contract output schema; deterministic parser in front of it | Kit | Proposed | sketch s12 |  |
| 2 | 100x | `lib/night.mjs:L21` | Derive the slug: goal in at most four words, filler removed; reuse it for folder, branch and run id | C | Projection | Kit.id with a custom generate function | Kit | Proposed | sketch s1 |  |
| 3 | 100x | `skills/100x/SKILL.md:L89` | Work on branch 100x/<slug> and stage only files this run changed | C | Workspace | Kiln version control provider | Kiln | Stated | Kiln notes | VCS |
| 4 | 100x | `lib/init.mjs` | init: create the run folder, exclude it from git, git init, detect stack; --fresh archives the earlier run and its stage tags | D | Lifecycle | Run aggregate create command; archive is a new Run instance | Kit | Proposed | 0002 | VCS |
| 5 | 100x | `skills/100x/SKILL.md:L94` | Read profile and effective settings | D | Configuration | Alchemy stage config plus Kit terms | Alchemy | Missing |  | CFG |
| 6 | 100x | `lib/prompt.mjs:L119` | prompt check: every section present once, not the template hint, minimum lines, asks and judge questions, none with a reason | D | Gate | Effect Schema struct with refinements over the prompt model | Effect | Existing |  |  |
| 7 | 100x | `skills/100x/SKILL.md:L96` | Apply number phrases: config set lines, clock set --fill, watchdog, Mode lines | C | Configuration | Term overrides per run plus a time budget | Kit | Missing |  | CFG, CLK |
| 8 | 100x | `skills/100x/SKILL.md:L97` | log --start and the start row | D | Record | Kit.event emit to the ledger | Kit | Proposed | 0008, 0015 |  |
| 9 | 100x | `skills/100x/SKILL.md:L98` | Pre-flight: at most 12 lines, seven fixed lines, at most three assumptions | C | Projection | View output schema with Schema length constraints | Kit | Proposed | 0003 |  |
| 10 | 100x | `skills/100x/references/core.md:L42` | Map the total to a verdict: 5 or 6 ship, 3 or 4 fine, 0 to 2 needs work | C | Gate | Rule written in the expression vocabulary | Kit | Proposed | 0004 |  |
| 11 | 100x | `skills/100x/references/core.md` | Pivot at most twice on a needs-work verdict, then finish cheaply | C | Iteration | Bounded iteration with a limit | Kit | Missing |  | LOOP |
| 12 | 100x | `skills/100x/references/depth.md` | Cut test: turn the feature off, start the app, run quick shots | C | Probe | Check contract over a feature seam | Kit | Missing |  | CHK |
| 13 | 100x | `skills/100x/references/depth.md` | Record the feature and its cut hint (run push features) | D | Lifecycle | Run aggregate command, state changed through optics | Kit | Proposed | 0016 |  |
| 14 | 100x | `skills/100x/references/polish.md` | Shoot before and after each pass with the same steps | D | Probe | Check contract executed in a Kiln sandbox; result read by a measure | Kit | Missing | 0013 (measure) | CHK |
| 15 | 100x | `skills/100x/references/polish.md` | Log broken and weak counts before and after; keep or revert | C | Iteration | Iteration step with before and after measures and a checkpoint | Kit | Missing |  | LOOP, EVI |
| 16 | 100x | `skills/100x/references/polish.md` | Tag 100x/polish-N | C | Workspace | Kiln version control provider | Kiln | Stated | Kiln notes | VCS |
| 17 | 100x | `skills/100x/references/polish.md` | Loop judge: write ask.md, start with review-call --loop | D | Delegation | Generation contract run by a Kiln agent | Kit | Proposed | sketch s12 |  |
| 18 | 100x | `lib/finish.mjs:L243` | Loop judge file must start with Judged by and end with Drifting and Better lines | D | Gate | Gate over an evidence artifact | Kit | Missing |  | GATE, EVI |
| 19 | 100x | `skills/100x/references/must-not-break.md` | Red run: plant one defect in a throwaway copy and watch the check fail | C | Probe | Check contract with a required red proof | Kit | Missing |  | CHK, EVI |
| 20 | 100x | `lib/must-not-break.mjs:L29` | Save the passing output; summary must carry numbers; a FAIL line in a pass is refused | D | Evidence | Evidence record bound to an output artifact | Kit | Missing |  | EVI |
| 21 | 100x | `skills/100x/references/ship.md` | Preview deploy only when configured, never production | C | Workspace | Kiln preview concept | Kiln | Stated | Kiln notes |  |
| 22 | 100x | `lib/finish.mjs:L143` | finish: about forty checks, split into refusals and warnings | D | Gate | Stage exit gate with severities | Kit | Missing | 0005 d5 (exit) | GATE, EVI |
| 23 | 100x | `skills/100x/SKILL.md:L119` | End of stage: STATE.md, close asks with evidence, commit, tag, log | C | Lifecycle | Run lifecycle edge; policies issue the commit and tag; asks gate on evidence | Kit | Proposed | 0002, 0003 | EVI, VCS |
| 24 | 100x | `skills/100x/SKILL.md:L124` | Dev server on a free port, poll until it answers, stop before review and finish | C | Workspace | Kiln sandbox process supervision | Kiln | Stated | Kiln notes | PROC |
| 25 | 100x | `lib/runfile.mjs:L92` | run set, push, unset on dotted paths over a closed key set with typed values | D | Lifecycle | Model schema plus commands that change state through optics | Kit | Proposed | 0001, 0016 |  |
| 26 | 100x | `lib/verify.mjs:L250` | verify cover before changing logic; NO RULE starts the procedure | D | Gate | Property coverage for code outside kit generation | Kit | Missing | 0003 (provenance) | CHK |
| 27 | 100x | `skills/100x/SKILL.md:L130` | Mark each claim measured, inferred or guess | C | Evidence | Evidence class on a claim | Kit | Missing |  | EVI |
| 28 | 100x | `skills/100x/SKILL.md:L133` | UNREVIEWED only after a logged judge attempt | D | Gate | Gate that reads the ledger for an attempt record | Kit | Missing | 0006 d3 (attempt) | GATE |
| 29 | 100x | `skills/100x/SKILL.md:L134` | At most subagents.atOnce children at the same time | D | Delegation | Kiln queue with a concurrency cap | Kiln | Stated | Kiln notes | QUEUE |
| 30 | 100x | `skills/100x/SKILL.md:L135` | Three failed attempts at one thing: simplify and move on | C | Iteration | Attempt count with a limit | Kit | Missing | 0006 d3 (attempt) | LOOP |
| 31 | 100x | `lib/commands/helper.mjs` | Helpers start through the SDK at a named window, never MAX; ids checked against the catalog | D | Delegation | Kiln resolves a contract's model reference | Kiln | Proposed | FORGE.md (Kiln provides) | IND |
| 32 | 100x-judge | `lib/review.mjs:L463` | review-call: via command, harness, none or self; deadline sized to the clock; no room under 15 minutes | D | Delegation | Delegation sized against a time budget | Kit | Missing |  | CLK |
| 33 | 100x-judge | `skills/100x-judge/SKILL.md:L31` | Commit all work and stop the dev server before the judge starts | C | Workspace | Kiln version control and sandbox | Kiln | Stated | Kiln notes | VCS, PROC |
| 34 | 100x-judge | `lib/review.mjs:L265` | brief: built from project files and earlier findings with the builder's answers; lens by round | D | Iteration | Iteration state carried between rounds | Kit | Missing |  | LOOP |
| 35 | 100x-judge | `skills/100x-judge/SKILL.md:L33` | Log the review start row | D | Record | Ledger append | Kit | Proposed | 0008 |  |
| 36 | 100x-judge | `lib/review-run.mjs` | Start the judge in the background; status running, exited or died; stop | D | Delegation | Kiln agent dispatch (Vulcan) | Kiln | Stated | Kiln notes | QUEUE |
| 37 | 100x-judge | `lib/provenance.mjs:L86` | Check the model that ran: receipt or app hook log; mismatch voids the round | D | Evidence | Receipt as evidence on the agent actor | Kit | Missing | 0014 (usage) | EVI, IND |
| 38 | 100x-judge | `skills/100x-judge/SKILL.md:L39` | Wait: poll findings.md for a Verdict section or the process exit | C | Delegation | Workflow signal await with a timeout | Kit | Proposed | sketch s10a |  |
| 39 | 100x-judge | `lib/review.mjs:L120` | triage check: every finding decided, reason points at a commit, path, command or number, minimum length, blocker not deferred | D | Gate | Gate over evidence references | Kit | Missing |  | GATE, EVI |
| 40 | 100x-judge | `lib/rounds.mjs:L172` | Close the round: hash findings, archive round-N, next slot skips a lens that converged | D | Iteration | Iteration over a lens schedule with a convergence rule | Kit | Missing |  | LOOP, EVI |
| 41 | 100x-judge | `skills/100x-judge/SKILL.md:L45` | Record review reviewed with the verified model | D | Lifecycle | Run aggregate command | Kit | Proposed | 0016 | IND |
| 42 | 100x-judge | `skills/100x-judge/SKILL.md:L46` | Log counts of findings, accepted, rejected, deferred | C | Projection | Measure over triage records | Kit | Proposed | 0013 |  |
| 43 | 100x-grind | `skills/100x-grind/SKILL.md:L24` | Refuse to grind a solo run | C | Gate | Rule over Run.mode | Kit | Proposed | 0004 | PROF |
| 44 | 100x-grind | `skills/100x-grind/SKILL.md:L28` | Turn the grind on: setting, Modifiers line, log | C | Configuration | Term override per run | Kit | Missing |  | CFG |
| 45 | 100x-grind | `lib/rounds.mjs:L85` | Grind verdict: green, stalled after 3 ship tests with no better worry, limit 15 | D | Iteration | Iteration terminated by objective, stall over an order, limit | Kit | Missing | 0005 (objective) | LOOP |
| 46 | 100x-grind | `lib/rounds.mjs:L137` | Detect findings.md edited after its round closed | D | Evidence | Content hash bound to a closed record | Kit | Missing | 0012 (chain) | EVI |
| 47 | 100x-grind | `skills/100x-grind/SKILL.md:L42` | Green: shoot again, update facts that changed, finish, turn the grind off | C | Lifecycle | Run lifecycle edge with policies | Kit | Proposed | 0002, 0003 |  |
| 48 | 100x-grind | `skills/100x-grind/SKILL.md:L43` | Stalled, limit or no room: finish with the judge's no on the report | C | Iteration | Iteration termination outcome recorded | Kit | Missing |  | LOOP, CLK |
| 49 | 100x-mockup | `skills/100x-mockup/SKILL.md:L24` | Compare this thread's model with the quick role and say so | C | Configuration | Agent actor model provenance | Kit | Missing |  | IND, CFG |
| 50 | 100x-mockup | `skills/100x-mockup/SKILL.md:L25` | init, clock set +15m, run set mode mockup | C | Lifecycle | Run create under a mode profile with a time budget | Kiln | Stated | Kiln notes (per-class policy) | PROF, CLK |
| 51 | 100x-mockup | `skills/100x-mockup/SKILL.md:L26` | Log start and write a short project.md with an Asks ledger | C | Record | Ledger append; Ask aggregate | Kit | Proposed | 0008, 0002 |  |
| 52 | 100x-mockup | `skills/100x-mockup/SKILL.md:L29` | Shots at two viewports and a key-moment step run | D | Probe | Check contract | Kit | Missing |  | CHK |
| 53 | 100x-mockup | `skills/100x-mockup/SKILL.md:L30` | Mark unreviewed with the mockup note | D | Lifecycle | Run aggregate command | Kit | Proposed | 0016 |  |
| 54 | 100x-mockup | `lib/finish.mjs:L129` | Mockup gates: MOCKUP.md present, no polish, short clock set in its first 20 minutes, at most 45 | D | Gate | Profile-specific gate over the time budget | Kit | Missing |  | GATE, CLK, PROF |
| 55 | 100x-overnight | `lib/night.mjs:L24` | Split briefs on --- and read the wake time; default 07:00 and log it | D | Intent | Intent parse into a deadline | Kit | Missing |  | CLK |
| 56 | 100x-overnight | `skills/100x-overnight/SKILL.md:L23` | Children's model from the overnight role | D | Configuration | Kiln agent role model | Kiln | Stated | Kiln notes | CFG |
| 57 | 100x-overnight | `lib/watchdog.mjs:L16` | Arm the watchdog only when the owner gave an end; end is the clock or the night, at most 7 days | D | Clock | Recurring schedule bounded by an owner-chosen end | Kit | Missing | sketch s10d (schedule) | CLK |
| 58 | 100x-overnight | `lib/night.mjs:L52` | night start: one folder per brief, parallel, fill needs every child at once | D | Delegation | Kiln work queue | Kiln | Stated | Kiln notes | QUEUE |
| 59 | 100x-overnight | `lib/night.mjs:L152` | night next: cap, 10 minute hold, no start in the last 60 minutes; record the task id | D | Delegation | Kiln queue admission with a time-budget rule | Kiln | Stated | Kiln notes | QUEUE, CLK |
| 60 | 100x-overnight | `lib/night.mjs:L12` | Retry a dead child once, then block with a reason | D | Delegation | Attempt identity and retry cap | Kit | Proposed | 0006 d3 | QUEUE |
| 61 | 100x-overnight | `lib/night.mjs:L96` | night status reads each project folder, so a finished child shows finished | D | Projection | Query over Run aggregates | Kit | Proposed | 0003 |  |
| 62 | 100x-overnight | `skills/100x-overnight/SKILL.md:L34` | night end, disarm, ranking, overnight closing light | C | Projection | View plus a rule for the light | Kit | Proposed | 0003, 0004 |  |
| 63 | 100x-overnight | `skills/100x/references/unattended.md` | At 20 percent left (fill: 80 percent used with no working version) hand over to wrap up | C | Clock | Time budget phase that triggers a policy | Kit | Missing |  | CLK |
| 64 | 100x-overnight | `skills/100x/references/unattended.md` | About 90 minutes in one stage: ship what exists and move on | C | Clock | Timebox on a lifecycle stage | Kit | Missing |  | CLK |
| 65 | 100x-report | `lib/score.mjs:L31` | morning: rank finished runs, mockups last, then verdict and outcomes; window 18 hours | D | Projection | Query with an Order over Run state | Kit | Proposed | 0003, 0004 |  |
| 66 | 100x-report | `skills/100x-report/SKILL.md:L29` | Serve the gallery on 127.0.0.1 with a token; Run and Stop start prototypes | D | Workspace | Kiln sandbox process supervision | Kiln | Stated | Kiln notes | PROC |
| 67 | 100x-report | `skills/100x-report/SKILL.md:L30` | Reply from the ranking in its words and order | C | Projection | View output | Kit | Proposed | 0003 |  |
| 68 | 100x-report | `lib/in-progress.mjs:L19` | In progress block: idle after 90 minutes, older unfinished runs counted | D | Clock | Staleness window over the last record time | Kit | Missing |  | CLK |
| 69 | 100x-setup | `skills/100x-setup/SKILL.md:L32` | config print --sources and the app's model list | D | Configuration | Layered configuration | Alchemy | Missing |  | CFG |
| 70 | 100x-setup | `skills/100x-setup/SKILL.md:L72` | The judge is never the builder's model when another vendor exists | C | Gate | Rule over agent actor provenance | Kit | Missing | sketch s7 (independentReview) | IND |
| 71 | 100x-setup | `skills/100x-setup/SKILL.md:L26` | An id enters a command only if it matches the id pattern (prose only) | C | Gate | Effect Schema pattern on the role schema | Effect | Existing |  |  |
| 72 | 100x-setup | `lib/config.mjs` | config role writes a whole role and nulls options the new model lacks; preset lite, medium, standard | D | Configuration | Named term bundle applied to a layer | Kit | Missing |  | CFG |
| 73 | 100x-setup | `skills/100x-setup/SKILL.md:L95` | config validate | D | Configuration | Effect Schema decode of the settings | Effect | Existing |  |  |
| 74 | 100x-solo | `lib/solo-check.mjs:L18` | Challenges owed per stage (plan, core, build, depth, properties); new from template; check | D | Gate | Profile-specific stage gate over evidence files | Kit | Missing |  | GATE, EVI, PROF |
| 75 | 100x-solo | `lib/review.mjs:L451` | No helper starts; review-call returns via self | D | Delegation | Mode profile disables delegation | Kiln | Stated | Kiln notes (per-class policy) | PROF |
| 76 | 100x-status | `lib/status.mjs:L52` | status: stage and next, asks, decisions, git, judge state, clock, spend, watchdog; STATE.md stale after 30 minutes | D | Projection | Query over Run state plus a staleness window | Kit | Proposed | 0003 | CLK |
| 77 | 100x-status | `skills/100x-status/SKILL.md:L21` | Answer in at most six lines with plain words | C | Projection | View with Schema length limits; terms carry display labels | Kit | Proposed | 0003, sketch s2 (terms) |  |
| 78 | 100x-wrapup | `skills/100x-wrapup/SKILL.md:L24` | Compare model with the quick role | C | Configuration | Agent actor model provenance | Kit | Missing |  | IND |
| 79 | 100x-wrapup | `skills/100x-wrapup/SKILL.md:L25` | Deadline from words in digits; default 60 minutes, logged | D | Clock | Deadline from intent | Kit | Missing |  | CLK |
| 80 | 100x-wrapup | `skills/100x-wrapup/SKILL.md:L26` | Branch 100x/wrapup-<date>; stage only own files | C | Workspace | Kiln version control provider | Kiln | Stated | Kiln notes | VCS |
| 81 | 100x-wrapup | `skills/100x-wrapup/SKILL.md:L28` | Inventory each feature by running: works, half, broken, not started | C | Lifecycle | Feature lifecycle stage as a tagged union | Kit | Proposed | 0002 |  |
| 82 | 100x-wrapup | `skills/100x-wrapup/SKILL.md:L31` | At 50 percent used and the path still broken, switch to stubs | C | Clock | Time budget phase that triggers a policy | Kit | Missing |  | CLK |
| 83 | 100x-wrapup | `skills/100x-wrapup/SKILL.md:L32` | Verify from a clean worktree of the commit: install, build, start, run the path | C | Probe | Check contract run against a commit in a fresh checkout | Kit | Missing |  | CHK, VCS |
| 84 | 100x-wrapup | `skills/100x-wrapup/SKILL.md:L34` | Commit, tag 100x/wrapup, stop servers, log done | C | Workspace | Run lifecycle edge with policies for VCS and processes | Kit | Proposed | 0002, 0003 | VCS, PROC |
| 85 | 100x-continue | `skills/100x-continue/SKILL.md:L22` | Read status, STATE.md, project.md, last ten decisions, git log | D | Projection | Query over Run state and ledger | Kit | Proposed | 0003, 0008 |  |
| 86 | 100x-continue | `skills/100x-continue/SKILL.md:L23` | Branch on none, FINISHED, NOT FINISHED | C | Lifecycle | Exhaustive Match over the Run stage | Kit | Proposed | 0016 |  |
| 87 | 100x-continue | `skills/100x-continue/SKILL.md:L27` | Log a resume row; never init or log --start again | C | Record | Workflow resume; resume is not create | Effect | Existing | effect/workflow |  |
| 88 | 100x-continue | `skills/100x-continue/SKILL.md:L28` | Resume by mode: rearm watchdog, keep mockup clock, grind on, solo challenges | C | Lifecycle | Durable workflow resume under the run's profile | Kiln | Stated | Kiln notes (per-class policy) | PROF, CLK |
| 89 | 100x-continue | `skills/100x-continue/SKILL.md:L29` | Finish the half-made step or stash -u; never reset | C | Workspace | Kiln version control provider | Kiln | Stated | Kiln notes | VCS |
| 90 | 100x-continue | `skills/100x-continue/SKILL.md:L30` | Reply in at most three lines | C | Projection | View with Schema length limits | Kit | Proposed | 0003 |  |
| 91 | 100x-adhd | `skills/100x-adhd/SKILL.md:L31` | Turn shape: at most three points, one question with a guess | C | Projection | Output schema for a reply | Kit | Proposed | 0003 |  |
| 92 | 100x-adhd | `skills/100x-adhd/SKILL.md:L35` | Log each owner decision and the parked tangents | C | Record | Ledger append | Kit | Proposed | 0008 |  |
| 93 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L24` | helper models, setup, login until the catalog lists models | D | Delegation | Kiln agent provider | Kiln | Stated | Kiln notes |  |
| 94 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L27` | init: tasks per brief and arm, pinned skill, seed, cost estimate | D | Probe | Bench trial design | Bench | Missing | 0006 d6 (trials) | BENCH |
| 95 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L28` | Arm runs: mark start and stop with signed receipts; minutes from the clock | D | Evidence | Receipt as evidence | Kit | Missing | 0014 (usage) | EVI, IND |
| 96 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L32` | pairs: blinding scan, two controls, seal the key hash and sign it | D | Evidence | Commit then reveal on a sealed assignment | Bench | Missing |  | EVI, BENCH |
| 97 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L34` | One fresh judge per folder; verdict carries the sealed hash prefix | D | Delegation | Independent agent run bound to a seal | Kit | Missing |  | IND, EVI |
| 98 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L37` | score: exact sign test, at least 6 decisive pairs, p under 0.05, withhold with reasons | D | Gate | Bench decision rule | Bench | Missing | 0006 d6 (open) | BENCH |
| 99 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L36` | Reach line: stop judging when ahead can no longer be reached | D | Iteration | Iteration terminated when the objective is unreachable | Kit | Missing |  | LOOP |
| 100 | 100x-bakeoff | `skills/100x-bakeoff/SKILL.md:L38` | gallery with arms named after judging | D | Projection | View output | Bench | Missing |  | BENCH |
| 101 | cli | `lib/verify.mjs:L148` | verify add: kind in six, level in three, covers paths and their hash, command | D | Probe | Check contract with subject, level and command | Kit | Missing | 0002 (lifecycle tests) | CHK, EVI |
| 102 | cli | `lib/verify.mjs:L198` | verify run: run the command, record status, commit and ran hash | D | Evidence | Evidence record of a check run | Kit | Missing |  | EVI, CHK |
| 103 | cli | `lib/verify.mjs:L121` | verify status: stale when the covered code hash changed, broken, never failed | D | Evidence | Hash binding and freshness on evidence | Kit | Missing |  | EVI |
| 104 | cli | `lib/mutate.mjs:L518` | verify mutate: plant operator swaps by seed, count killed, survived, timeouts; first caught becomes the red file | D | Probe | Check strength: red proof and mutation score floor | Kit | Missing |  | CHK, EVI |
| 105 | cli | `lib/verify.mjs:L161` | verify waive: a path with a reason | D | Gate | Recorded bypass for coverage | Kit | Missing |  | CHK, GATE |
| 106 | cli | `lib/verify.mjs:L275` | verify gaps: changed code files with no rule since a base ref | D | Gate | Coverage gate over files outside kit generation | Kit | Missing | 0003 (provenance) | CHK |
| 107 | cli | `lib/verify.mjs:L225` | verify sync, amend, retire with evidence; history appended | D | Lifecycle | Property lifecycle and its records | Kit | Proposed | 0002, 0008 | EVI |
| 108 | cli | `lib/page-checks.mjs:L2` | shots checks: overflow, truncated, spill, overlap, offscreen, blank, canvas, tap size, font size, viewport meta, console and request errors; strings saved | D | Probe | Check contract implemented by a Block | Kit | Missing | FORGE.md (Blocks) | CHK |
| 109 | cli | `lib/seal.mjs:L42` | Seal tool-written files with an HMAC of a machine key; unsigned or changed is refused | D | Evidence | Attestation by a writer identity | Kit | Missing | 0012 (integrity) | EVI |
| 110 | cli | `lib/finish.mjs:L26` | Hero: 8-bit PNG inside the project, at least 200 by 200, not one flat color | D | Gate | Gate predicate over an artifact | Kit | Missing |  | GATE, EVI |
| 111 | cli | `lib/finish.mjs:L48` | Matrix: latest shots run, started after the run, signed, looked at the run's url | D | Evidence | Evidence freshness relative to a run | Kit | Missing |  | EVI |
| 112 | cli | `lib/finish.mjs:L106` | Readable facts: title 70, pitch and moment 240, verdictWhy 320, step 200 | D | Gate | Effect Schema maxLength | Effect | Existing |  |  |
| 113 | cli | `lib/finish.mjs:L164` | runCmd must start the project from its folder and must not call 100x | D | Gate | Gate predicate over the workspace | Kit | Missing |  | GATE |
| 114 | cli | `lib/registry.mjs:L49` | Registry upsert of finished runs and list by window | D | Record | Ledger consumer with its own checkpoint | Kit | Proposed | 0009 |  |
| 115 | cli | `lib/report.mjs` | report: REPORT.md and REPORT.html from facts, asks, matrix and log | D | Projection | Narrative output and views | Kit | Proposed | 0005 d10, 0003 |  |
| 116 | cli | `lib/spend.mjs:L77` | spend: tokens and seconds per helper; budget.tokens refuses the next helper | D | Gate | Usage records and the optional cumulative budget gate | Kit | Proposed | 0013, 0014 |  |
| 117 | cli | `lib/commands/helper.mjs` | helper run receipt: asked and ran model, settings, tokens, signed; exit 3 on mismatch | D | Evidence | Receipt as evidence on the agent actor | Kit | Missing | 0014 (usage) | EVI, IND |
| 118 | cli | `lib/clock.mjs:L53` | clock set from words; status left and used percent; fill reserve min(60, 10 percent); stop with reason | D | Clock | Time budget aggregate | Kit | Missing |  | CLK |
| 119 | cli | `lib/clock.mjs:L132` | fillGate: finish refused until the work time is over | D | Gate | Gate over the time budget | Kit | Missing |  | CLK, GATE |
| 120 | cli | `lib/watchdog.mjs:L84` | watchdog record: one task at a time; the tick text grants no permission and deletes itself after the end | D | Clock | Singleton bounded schedule | Kit | Missing |  | CLK |
| 121 | cli | `lib/config.mjs` | Config layers: defaults, global, local; objects merge, arrays replace | D | Configuration | Layered term overrides | Alchemy | Missing |  | CFG |
| 122 | cli | `lib/commands/port.mjs` | port: a free local port | D | Workspace | Kiln sandbox | Kiln | Stated | Kiln notes | PROC |
| 123 | cli | `lib/commands/log.mjs` | log --tail in local time | D | Record | Ledger read | Kit | Proposed | 0008 |  |
| 124 | cli | `lib/eval` | eval triggers: stage and score a routing test against held-out sets | D | Probe | Bench trial over skill routing | Bench | Missing |  | BENCH |
| 125 | cli | `lib/commands/install.mjs` | install, browsers, doctor, validate, upstream, text: packaging and health | D | Workspace | Alchemy resources for tool installs; outside Kit | Alchemy | Existing |  |  |
| 126 | prove-it | `standalone/prove-it/SKILL.md:L22` | Name the claim in one sentence | C | Evidence | Claim record | Kit | Missing |  | EVI |
| 127 | prove-it | `standalone/prove-it/SKILL.md:L32` | State scope and what is unverified | C | Evidence | Evidence scope and unverified list | Kit | Missing |  | EVI |
| 128 | unslop-text | `vendor/unslop-text/SKILL.md:L25` | lint with a profile | D | Probe | Check contract implemented by a Block | Kit | Missing |  | CHK |
| 129 | unslop-text | `vendor/unslop-text/SKILL.md:L26` | begin: snapshot before edits | D | Evidence | Before and after evidence pair | Kit | Missing |  | EVI |
## 7. Missing capabilities

Counts are deterministic and codifiable steps that depend on the capability. A step that depends on two capabilities counts for both.

### 7.1 Kit

| Rank | Capability | Steps | What 100x needs | Nearest base | Draft |
|---|---|---|---|---|---|
| 1 | Evidence and attestation | 27 | A claim with a class (measured, inferred, guess); a reference a reader can check; a binding to the subject's bytes; freshness against a run; an attestation by the writer that measured it; receipts for agent runs | ADR 0012 chain and heads; ADR 0003 provenance; ADR 0014 usage records | `decisions/drafts/draft-evidence-and-attestation.md` |
| 2 | Time budgets | 18 | A deadline set at run time from a command; phases as fractions or remainders that rules and workflows read; a reserve; stop with a reason; a recurring schedule bounded by a deadline, singleton; holds with a time to live; staleness windows | `Kit.term` durations; `W.sleep`; `Work.schedule`; objective windows | `decisions/drafts/draft-time-budgets.md` |
| 3 | Check contracts | 13 | A declared check: subject paths, property kind, assurance level, the command or Block that runs it, the evidence it produces, the strength it must show (red proof, mutation score floor); coverage and waivers for code outside kit generation | stories; kit-generated lifecycle, guard, and invariant tests | `decisions/drafts/draft-check-contracts.md` |
| 4 | Gates with severity | 10 | Named checks that refuse or warn, each with a remedy; predicates over evidence and time budgets as well as aggregate state; a refusal that relaxes in a named time phase; a recorded bypass | rules (ADR 0004); Kiln exit conditions (ADR 0005 decision 5); the optional budget gate (ADR 0013) | `decisions/drafts/draft-gates-severity-and-bypass.md` |
| 5 | Model provenance on agent actors | 9 | The acting agent carries the model and vendor that ran, from a receipt, so a rule can require a judge from another vendor | `independentReview` (sketch section 7); `CurrentActor` | Folded into the evidence draft, decision 5 |
| 6 | Bounded iteration | 8 | A workflow loop over a lens schedule, with a progress order, a checkpoint to revert to, and termination terms: objective met, stalled, limit, no room on a time budget, unreachable | workflow primitives (sketch section 10); `prefer` objectives | `decisions/drafts/draft-bounded-iteration.md` |
| 6 | Layered term overrides | 8 | A term's value overridden per stage, per project, and per run, with named bundles (presets) | `Kit.term`; Alchemy stage configuration | None |

### 7.2 Kiln requirements with no ADR

| Requirement | Steps | 100x operations |
|---|---|---|
| Version control provider | 9 | branch per run, stage-only-own-files, tag per stage, movable best tag, stash, detached worktree for a clean check |
| Mode profiles (per-class policy) | 6 | mockup, solo, grind, wrap up change which gates, delegations, and time budgets apply |
| Sandbox process supervision | 5 | free port, background dev server, poll until it answers, stop before review and finish, token-guarded local server |
| Work queue with caps and retries | 5 | `night` start, next, record, retry, block; `subagents.atOnce` |

### 7.3 Outside Kit and Kiln

Bench (5 steps): trial design with a pinned skill and seed, sealed assignment with commit then reveal, a blinding scan, controls, an exact sign test with a minimum of decisive pairs, and verdicts withheld with reasons. ADR 0006 decision 6 leaves the comparison statistic open; a Bench library would answer it.

## 8. What Kiln needs from Kit to host 100x

| 100x concept | Kiln and Kit form | Status |
|---|---|---|
| Stages 0 to 8 and their tags | Kiln stages over a `Run` lifecycle; tags are version control effects issued by policies | Lifecycle Proposed; stages Stated |
| `finish` and each stage's "ends when" | Stage exit gate | Missing (gates) |
| Mode skills | Profiles that select gates, delegations, and budgets | Stated |
| `decisions.tsv` | Ledger records | Proposed |
| `run.json` | `Run` aggregate state | Proposed |
| `STATE.md` | Not needed: durable workflow state and the lifecycle stage hold it | Existing (`effect/workflow`) |
| Asks ledger | `Ask` lifecycle; closing requires evidence | Lifecycle Proposed; evidence Missing |
| Judge and loop judge | A generation contract run by an agent of another vendor | Contract Proposed; provenance Missing |
| Judge rounds and grind | Bounded iteration | Missing |
| `clock`, fill, wrap up at 80 percent | Time budget with phases | Missing |
| Watchdog | Schedule bounded by the time budget | Missing |
| `night` | Kiln work queue of work items | Stated |
| `shots`, `verify`, `mutate` | Check contracts, implemented by Blocks, executed in the Kiln sandbox | Missing (checks); sandbox Stated |
| Signed matrix, receipts, red files | Evidence attested by a writer identity | Missing |
| `morning`, registry | Ledger consumer and a ranked view | Proposed |
| Budget cap on helper tokens | Usage records and the optional cumulative gate | Proposed (ADR 0013, ADR 0014) |

Kiln uses five Kit seams today (`claude/FORGE.md`): manifest, contracts, gates, provenance, RPC definitions. 100x adds two more that Kit would publish: evidence and time budgets. Gates are listed as a seam with no authoring API.

## 9. Draft API fragments

These fragments are proposals for discussion. None is compiled. They follow the style of the task sketch: `Kit.*`, a context's builders, `W.*` for workflows, `o.*` for objectives. They model the 100x run as a kit domain named `Factory` with a `Run` aggregate. On acceptance of a draft ADR, its fragment moves into `claude/kit-todo-sketch.md` as a new section, and this section is cut.

### 9.1 Evidence

```ts
// An evidence class is a Kit.event that names its subject, the fields its hash binds,
// the writer that attests it, and the record its freshness is measured against.
export class ShotsRun extends Kit.evidence("ShotsRun", {
  subject: { run: RunId, url: S.String, commit: CommitSha },
  result: S.Struct({ broken: S.Int, weak: S.Int, examined: S.Int, viewports: S.Int }),
}, {
  class: "measured",
  attestedBy: Kit.writer("check/shots"),
  binds: Evidence.bytes("commit"),
  fresh: Evidence.after(RunStarted),
}) {}

export class AgentReceipt extends Kit.evidence("AgentReceipt", {
  subject: { operation: OperationId, attempt: S.Int },
  result: S.Struct({ asked: ModelRef, ran: ModelRef, usage: Quantity.schema(Unit.token.total) }),
}, { class: "measured", attestedBy: Kit.writer("kiln/agent-provider") }) {}

// Closing an ask takes a reference to evidence, not free text.
AskCommand.Close({ evidence: Evidence.ref(ShotsRun, { label: "final" }) })
```

### 9.2 Time budgets

```ts
export const RunClock = Kit.clock("RunClock", {
  description: "The owner's deadline for one run.",
  of: RunAggregate,
  reserve: Clock.reserve({ share: 0.1, atMost: Duration.hours(1) }),
  phases: {
    stubs: Clock.used(0.5),
    wrapUp: Clock.used(0.8),
    noNewChild: Clock.left(Duration.minutes(60)),
  },
})
// Set by a command: RunCommand.SetDeadline({ at, fill: true }); stopped by RunCommand.StopClock({ reason }).

export const watchdog = Factory.schedule("watchdog", {
  description: "Revive a stalled run until its deadline.",
  every: WatchdogInterval,
  until: Clock.deadline(RunClock), // a schedule with no end is a build error
  singleton: true,
  emit: (run) => RunStalled.make({ run: run.id }),
})
```

### 9.3 Check contracts

```ts
export const ledgerBalances = Factory.check("ledgerBalances", {
  description: "The balance after 24 months matches a hand-worked ledger to the cent.",
  kind: "invariant", // state | transition | precondition | postcondition | invariant | liveness
  level: "sampled", // exhaustive | bounded | sampled
  covers: Layout.paths("src/ledger/**"),
  run: Check.command("node verify/ledger.check.mjs"),
  produces: CheckRun,
  strength: { redProof: true, mutation: Check.atLeast(0.8) },
})

export const screens = Factory.check("screens", {
  description: "No screen size breaks the prototype's key states.",
  kind: "invariant",
  level: "bounded",
  run: Check.block(ShotsBlock, { matrix: "all-rotate", steps: KeyMoment }),
  produces: ShotsRun,
})
```

### 9.4 Gates

```ts
export const finishGate = RunAggregate.gate("finish", {
  description: "A run closes only on evidence it can show.",
  refuse: {
    heroIsAScreen: Gate.has(HeroShot, { fresh: true, remedy: "Shoot the final screens and pick a hero." }),
    shipHasNoBrokenScreen: Gate.when(
      eq(getIn("verdict"), lit("ship")),
      Gate.latest(ShotsRun, (r) => eq(getIn(r, "broken"), lit(0))),
      { remedy: "Fix the broken screens, or call the verdict fine." },
    ),
    asksClosedWithEvidence: Gate.every("asks", Gate.closedWith(Evidence.checkable)),
    workTimeOver: Gate.clock(RunClock, Clock.workOver, { remedy: "Run the next fill round." }),
  },
  warn: {
    featuresHaveCutHints: Gate.every("features", (f) => not(eq(getIn(f, "cutHint"), lit(undefined)))),
  },
  relax: { polishPassesReached: Clock.inPhase(RunClock, "wrapUp") },
  bypass: Gate.bypass({ grantedTo: [owner], reason: "required" }),
})
```

### 9.5 Bounded iteration

```ts
export const grind = Factory.workflow("grind", {
  description: "Judge, fix, and judge again until a fresh judge says ready to ship.",
  on: GrindStarted,
  run: Effect.gen(function* () {
    const round = yield* W.step("round", holdJudgeRound)
    return (event) =>
      W.iterate("rounds", {
        lenses: W.lenses(["code", "product", "ship"], { skipConverged: true }),
        body: (lens) => round({ run: event.run, lens, describe: "Hold one judge round" }),
        progress: worry, // an Order over round results: blockers and majors, then findings
        until: [
          W.met(readyToShip),
          W.stalled({ by: worry, after: 3 }),
          W.limit(GrindLimit),
          W.room(RunClock, JudgeMinimum),
        ],
        describe: "Rounds until green, stalled, the limit, or no room on the clock",
      })
  }),
})

// The measured change: keep the result when the measure improves, otherwise return to the checkpoint.
W.keepIfBetter({ measure: shotsCounts, by: fewerBroken, checkpoint: Vcs.ref("best") })
```

## 10. Not checked

- No fragment in section 9 was compiled or type-checked. Every `Kit.*`, `Clock.*`, `Evidence.*`, `Check.*`, `Gate.*`, and `W.*` name in it is a proposal.
- The 1134-test suite was not run in this session. The earlier session recorded 1124 passing, 8 failing, 2 skipped at commit `f2fba0d`.
- `lib/eval/` (the bake-off implementation) and `lib/matrix.mjs` were read only at the level of their exports and the lines cited.
- `decisions/0000-founding-requirements.md` is named in `claude/FORGE.md` and is not in the project, so the assurance levels it describes were not compared with 100x's exhaustive, bounded, and sampled levels.
- Whether `effect/workflow` can express `W.iterate` as a durable loop with a checkpoint per iteration is unconfirmed against `effect@4.1.7`.
- Clock phases used inside expressions require new expression roots, which ADR 0004 gates. That amendment is not drafted.

## Appendix A. Judgment and verification steps

| Skill | Source | Step | Class |
|---|---|---|---|
| 100x | `skills/100x/SKILL.md:L85` | Decide whether the message is a brief, a question or a mode name | J |
| 100x | `skills/100x/SKILL.md:L89` | Choose new project, big change or small edit | J |
| 100x | `skills/100x/SKILL.md:L94` | Sort the owner's rule files into minor and major conflicts | J |
| 100x | `skills/100x/SKILL.md:L95` | Write the prompt sections in project.md | J |
| 100x | `skills/100x/references/core.md:L36` | Score first minute, screenshot, second day 0 to 2 | J |
| 100x | `skills/100x/SKILL.md:L109` | Build the first full version | J |
| 100x | `skills/100x/references/depth.md` | Rank predicted next asks by likelihood and cost of adding later | J |
| 100x | `skills/100x/references/must-not-break.md` | Name the one thing and write the check | J |
| 100x-judge | `skills/100x-judge/SKILL.md:L40` | Decide accept, reject or defer for each finding | J |
| 100x-judge | `skills/100x-judge/SKILL.md:L44` | Fix accepted findings and re-run the touched checks | V |
| 100x-grind | `skills/100x-grind/SKILL.md:L35` | Fix at the cause; a returning finding means a different fix | J |
| 100x-mockup | `skills/100x-mockup/SKILL.md:L27` | Build the smallest stack and fake the rest | J |
| 100x-mockup | `skills/100x-mockup/SKILL.md:L31` | MOCKUP.md verdict: holds, unclear, does not hold | J |
| 100x-setup | `skills/100x-setup/SKILL.md:L34` | Ask the one question in the plan shape | J |
| 100x-setup | `skills/100x-setup/SKILL.md:L72` | Sort models into five jobs | J |
| 100x-solo | `skills/100x-solo/SKILL.md:L42` | Write each challenge in another chair, with proof from running | J |
| 100x-wrapup | `skills/100x-wrapup/SKILL.md:L27` | Name the one path in verbs | J |
| 100x-wrapup | `skills/100x-wrapup/SKILL.md:L29` | Cut plan: hide what is off the path | J |
| 100x-wrapup | `skills/100x-wrapup/SKILL.md:L33` | Write WRAPUP.md: works, cut, known problems | J |
| 100x-adhd | `skills/100x-adhd/SKILL.md:L33` | Shape an idea into a brief, four questions at most | J |
| prove-it | `standalone/prove-it/SKILL.md:L25` | Pick the smallest check that could prove it wrong | J |
| prove-it | `standalone/prove-it/SKILL.md:L29` | Run it after the last edit and show the output | V |
| unslop-text | `vendor/unslop-text/SKILL.md:L24` | Classify profile and level | J |
| unslop-text | `vendor/unslop-text/SKILL.md:L27` | Rewrite by function | J |
| unslop-text | `vendor/unslop-text/SKILL.md:L28` | check and finish: facts kept across the rewrite | V |
