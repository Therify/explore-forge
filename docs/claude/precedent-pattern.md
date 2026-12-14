# Precedent: a document architecture for consistent design work

Date: 2026-12-06. Audience: anyone, human or agent, who makes or reviews design decisions in Forge, and the Kiln authors who consume this pattern.

This is a living document. It describes the pattern as proposed. Nothing here is built, and the template and index changes in "Authoring rules" are not yet applied.

## Purpose

Design conversations repeat when a settled question cannot be found quickly, or when the reasons a option lost are not recorded. Precedent organizes a project's documents by how they change, so that each question is answered by one document, loaded in one step, with the alternatives that were rejected stated beside the conclusion.

## Name

The pattern is named Precedent. A ruling binds later work until a later ruling names it and replaces it. The arguments that lost are recorded with the ruling. The evidence a ruling rests on is kept after the ruling is replaced. Names considered and not chosen: Strata (describes layering only, not the binding or routing behavior) and Canon (implies a fixed set, where the set here grows by supersession).

## The four classes

| Class | Holds | Changes by | Forge location | Loaded |
|---|---|---|---|---|
| Ruling | One decision, its context, alternatives rejected, consequences, evidence | Immutable. Only Status, Superseded by, and Date lines change. | `decisions/` (ADRs) | On demand, by ADR number from the digest |
| Evidence | A reading of an external source: what was taken, what was rejected, which ruling it landed in | Never pruned. A source that changes gets a new findings document at the new pin. | `reference/` | On demand, by citation from a ruling |
| Brief | The current design, in prose, pointing to rulings | Edited in place | `claude/FORGE.md` | At session start for a new contributor; otherwise on demand |
| Digest | One row per decision: topic, conclusion, ADR, rejected alternatives, status | Edited in place, in the same change as the ruling it summarizes | New: `decisions/digest.md` | In full, every session |

The digest is the only document loaded in full each session. Its size is the context budget for the pattern, so each row is one line.

## Routing

A design question is routed in this order.

1. Find the topic in the digest. If a live row states the conclusion, answer from the row and cite the ADR. The question is not reopened.
2. If the row's one line is not enough, read the ruling by number.
3. If the ruling's reasoning depends on an outside source, read the findings document it cites.
4. For the current shape of the whole system, read the brief.

A settled question is reopened only by a new ruling that names the row's ADR in its Supersedes line. Without that ruling, the digest row stands.

## Digest format

Live rows are grouped by topic. Superseded rows move to a separate section and keep a pointer to the ruling that replaced them.

| Topic | Conclusion | ADR | Rejected | Status |
|---|---|---|---|---|
| Ledger shape | One canonical ledger per stack and stage, with one total order. Audit, budget, and the run journal are consumers of it. | 0008 | Three separate logs for audit, budget, and the run journal (ADR 0006 decision 2) | Proposed |
| Production durability | The provider store is the only production store. The local file store is for development and CI, and a production stage that resolves to it fails the build. | 0008 | A local outbox and relay that drains the file store to a provider store | Proposed |
| Append deduplication | An append carries writer id and writer sequence; the ledger accepts a record only if the sequence is one above the writer's high-water mark. | 0008 | Comparing each append against a shared head | Proposed |

These three rows are taken from ADR 0008 as written. The other fifteen ADRs have not been summarized into rows.

## Authoring rules

These rules extend `decisions/template.md`. Each is a proposal until the template is edited.

1. Add a "Rejected alternatives" section to the ADR template. For each alternative it states what it was, why it lost, and the evidence. ADR 0008 states its rejected alternatives inside Context, which makes them hard to extract for the digest.
2. Add a "Digest entry" block at the end of the ADR template with the topic, the conclusion in one sentence, and the rejected alternatives in one line. The author of the ADR writes the digest row in the same change.
3. A supersession edits the digest in the same change: the new row replaces the old row in the live section, and the old row moves to the superseded section with a pointer.
4. A findings document opens with a header that states the source, the pin (version and commit, or retrieval date), what was taken, what was rejected, and a "Landed in" line naming the ADR. A findings document that a later reading replaces gains a "Superseded by" line and is kept.
5. A ruling cites findings by file name and pin. A ruling does not restate a findings document.
6. The existing rules stand: one decision per ADR, one to two pages, code samples in the canonical sketch, no em-dashes, no conjecture, no internal commentary.

## Retiring a technology

When Forge moves past a technology it used as a reference, for example Kubernetes or Kafka, nothing is deleted.

1. A new findings document records the reading at the new pin, or a "Superseded by" line is added to the old one.
2. A new ADR supersedes the rulings that depended on it, naming each decision number.
3. The digest replaces the affected rows. The superseded rows remain in their section.

An agent that follows the routing order sees only live rows by default, so retired material does not enter the context unless a question asks for history.

## Comparison with OpenSpec

OpenSpec's public documentation, read on 2026-12-06, describes `openspec/specs/` as the current source of truth, `openspec/changes/` as proposed updates (proposal, delta specs, design, tasks), and an archive step that merges the deltas into the specs and moves the change folder to `archive/`. Its unit is a requirement of the system, and the specs are rewritten as changes merge.

| Aspect | OpenSpec | Precedent |
|---|---|---|
| Unit | A requirement or capability spec | A decision |
| Current state | Specs, rewritten when a change archives | Brief and digest, edited in place |
| History | Archived change folders | Rulings, kept as written and linked by supersession |
| External sources | No class described in the documentation read | Evidence class, pinned, cited by rulings |
| Rejected alternatives | No field described in the documentation read | Required section in the ruling, and a column in the digest |
| Routing | Agent reads specs and the active change | Digest first, then ruling, then evidence |

The two are compatible. OpenSpec governs what a change must satisfy; Precedent governs which design decisions already bind it. The comparison rests on documentation and the schema excerpt, not on running OpenSpec or reading its source.

## Mapping to Kit and Kiln

This mapping is a proposal and has not been modeled.

- A Ruling is an aggregate with a lifecycle of Proposed, Accepted, and Superseded. Its status edges are commands, and supersession is a command that names the decisions it replaces.
- The digest is a projection of rulings. As a ledger consumer (ADR 0009) with its own checkpoint, it is rebuilt from ruling records and cannot drift from them.
- Findings are records identified by source and pin.
- A Kiln stage contract declares the digest rows relevant to its topics as the context an agent receives. A gate rejects an ADR that lacks a rejected-alternatives section or a digest entry, in the manner of the plan-time checks already defined for contracts.
- Superseding a ruling in a factory is an operation recorded in the ledger, so replay can reconstruct which rulings were live when an agent produced a given change.

## Open questions

1. `reference/` is currently edited in place so it describes the current state (`decisions/template.md`). Precedent keeps findings for retired sources. The convention for `reference/` needs one rule that covers both.
2. The digest can be maintained by hand or generated from ADR front matter and the digest-entry block. Generation removes drift and requires the block to be machine-readable.
3. ADRs 0001 to 0016 have no rejected-alternatives section. Retrofitting the digest means reading each ADR and extracting the alternatives from Context. This has not been done.
4. Whether the brief carries a pointer to the digest, and whether `claude/FORGE.md` or the digest is the first document a new contributor reads.
