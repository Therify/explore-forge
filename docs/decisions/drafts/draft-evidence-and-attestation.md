# ADR draft: Evidence records, attestation, binding, and freshness

- Status: Draft. Proposed number 0017. Not in the decision log until numbered.
- Date: 2026-12-06
- Deciders: Warren Sadler
- Cites: ADR 0002 (decision log); ADR 0003 (provenance); ADR 0005 (decision 7, holdout outcomes); ADR 0006 (decision 3, attempt); ADR 0008 (writer identity); ADR 0012 (hash chain and signed heads); ADR 0014 (usage records); ADR 0015 (events as classes); `reference/100x-skills-mapping-findings.md`

## Context

Kiln gates accept or refuse produced work, and Kit's governance records what was decided. Neither describes the thing a gate most often reads in a software factory: a claim that something was checked, and the artifact that backs it.

The 100x suite (commit `c14a9a6`) refuses to close a run on unbacked claims. It does so with five mechanisms. Claims carry a class: measured, inferred, or guess. A reason must point at a commit, a path, a command, or a number. Files its tools write are signed with an HMAC of a machine key, so a number typed by hand has no valid signature. A property row stores the hash of the code it covers and is stale when that hash changes. A screen run counts only if it began after the run began and looked at the run's own address. A helper's receipt records the model asked for and the model that ran, and a mismatch voids the round. In the mapping, 27 of 129 deterministic and codifiable steps depend on these mechanisms, more than on any other missing capability.

ADR 0003 records which source wrote each file. ADR 0012 makes the ledger tamper evident. Neither binds a claim to an artifact, to the bytes of its subject, or to a time window. The 100x code states the limit of its own approach: a machine key stops evidence made up out of convenience, not someone who signs a file on purpose. The ledger's writer identity and signed heads are stronger than a shared machine key, because a factory worker cannot sign its own history (ADR 0006 decision 9, carried by ADR 0012).

## Decision

We will define evidence as a record class. An evidence class is declared with `Kit.evidence`, which returns a `Kit.event` class (ADR 0015) and adds five declarations: a subject schema, a result schema, a class (`measured`, `inferred`, or `guess`), the writer identity that attests it, and optionally the subject fields whose content it binds and the record its freshness is measured against.

We will treat attestation as authorship in the ledger. An evidence record of class `measured` is accepted only from its declared writer (ADR 0008). An append of that record type by any other writer is refused. A Kiln check runner, the Kiln agent provider, and Kit's own build are writers.

We will bind evidence to its subject by content hash. The record stores the hash of each bound subject: the files a check covers at a commit, a command's text, or an artifact's bytes. Evidence whose stored hash differs from the subject's current hash is stale, and stale evidence satisfies no gate.

We will make freshness relative to a record, not to the wall clock. A reference with a freshness anchor resolves only to evidence whose `at` is later than the anchor record for the same subject, for example the run's start.

We will reference evidence by type. A claim that needs backing, such as closing an ask or answering a finding, takes `Evidence.ref`, which resolves to a ledger position. Free text has no evidential standing.

We will record an agent run's receipt as evidence. The Kiln agent provider appends an `AgentReceipt` with the model and settings asked for and the model and settings that ran. An attempt (ADR 0006 decision 3) whose receipt shows a different model fails. `CurrentActor` for an agent carries the model and vendor from the receipt, so a rule can require that a reviewer's vendor differs from the author's.

The draft fragment is in `reference/100x-skills-mapping-findings.md` section 9.1. It moves to the sketch on acceptance.

## Consequences

The build fails on a `measured` evidence class with no writer, on a bound field that is not in the subject schema, and on a freshness anchor that is not a declared record. Kiln exit conditions and the gates draft read evidence by reference. Holdout scenario outcomes (ADR 0005 decision 7) become evidence records attested by Kiln. `claude/FORGE.md` gains the words Evidence, Attestation, Binding, and Freshness in its vocabulary, an in-place edit. ADR 0003 provenance is unchanged: it records who wrote a file, and evidence records what was shown about it.

## Evidence

Read at `c14a9a6`: `lib/seal.mjs`, `lib/receipt.mjs`, `lib/verify.mjs` (lines 68, 83, 101, 121), `lib/finish.mjs` (lines 26, 48), `lib/review.mjs` (line 94), `lib/rounds.mjs` (line 137), `skills/100x-bakeoff/SKILL.md`. No experiment has been run. `Kit.evidence`, `Evidence.ref`, `AgentReceipt`, and the actor fields are proposals and have not been compiled.

## Open questions

1. Artifacts that do not fit in a record, such as screenshots, need a blob store reference and a hash. Which store holds them is not decided.
2. Whether evidence of class `inferred` must reference the evidence it was inferred from.
3. The tolerance for clock difference between writers when freshness compares records from two writers (ADR 0013 open question 2).
4. Whether a holdout evidence record exposes only its outcome and category to agents, as ADR 0005 decision 7 requires of holdout scenarios.
