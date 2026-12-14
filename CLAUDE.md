# explore-forge

Design repository for Forge: Kit (executable domain specification), Blocks (registry), and Kiln (software factory language), built on Effect v4 and Alchemy. Nothing here is built yet. The repository holds the design record.

## Start here

1. Read `docs/claude/FORGE.md`. It is the brief: parts, vocabulary, layering, build order, and what is verified and unverified.
2. Read `docs/claude/kit-todo-sketch.md` when you need the proposed authoring API. ADRs point to its sections instead of carrying code.
3. Read `docs/reference/effect-authoring-patterns.md` before writing or generating domain logic.

Paths inside the docs are relative to `docs/`. `decisions/0004-expression-vocabulary.md` means `docs/decisions/0004-expression-vocabulary.md`.

## How the documents change

| Folder | Class | Rule |
|---|---|---|
| `docs/decisions/` | ADRs (rulings) | Immutable. Only the Status, Superseded by, and Date lines change. A later ADR names what it supersedes. Format and rules: `docs/decisions/template.md`. |
| `docs/decisions/drafts/` | Draft ADRs | Not numbered, not in force. Each states its proposed number. |
| `docs/reference/` | Findings (evidence) | Readings of external sources at a pin. Cited by ADRs. |
| `docs/claude/` | Living documents | Edited in place to describe the current design. No revision tables. |
| `docs/handoffs/` | Session handoffs | Point-in-time briefs for a new session. Not updated after the fact. |

Where two ADRs disagree, the later one applies. Where `FORGE.md` and an accepted ADR disagree, the ADR applies. When a decision changes, update every dependent document in the same change: ADRs, the sketch, `FORGE.md`, and findings.

## ADRs

All are Proposed. Names in them are proposals.

| ADR | Topic | Superseded in part by |
|---|---|---|
| 0001 | Model definition and definition order | |
| 0002 | Relationships, lifecycle, commands, guards, identity | 0003 (d1), 0008 (d10), 0016 (d6) |
| 0003 | Context contracts, publication, provenance; current definition order | |
| 0004 | Expression vocabulary and compilation to Effect primitives | |
| 0005 | Objectives, verification, projections of the application graph | 0013 (d2), 0014 (d4) |
| 0006 | Governance logs, replay, control plane | 0007 to 0013; decisions 3, 5, 7, 11 remain live |
| 0007 | Alchemy as base, Kit as provider, Kiln as peer; desired and observed state | |
| 0008 | One ledger per stack and stage | |
| 0009 | Ledger consumers (audit, budget, run journal) | |
| 0010 | Logging contract, groups, delivery | |
| 0011 | Record reconciliation and replay | |
| 0012 | Ledger integrity, retention, access | |
| 0013 | Measures declare schemas; budgets are objectives | |
| 0014 | Cost, money, quantity, rate, period | |
| 0015 | Events as classes; wire names | |
| 0016 | Authoring conventions for aggregate logic | |

`decisions/0000-founding-requirements.md` (requirements F1 to F9, N1 to N9) is cited by `FORGE.md` and several ADRs but is not in this repository.

Drafts in `docs/decisions/drafts/`: evidence and attestation (proposed 0017), time budgets (0018), check contracts (0019), gates with severity and bypass (0020), bounded iteration (0021).

## Reference findings

| File | Covers |
|---|---|
| `effect-authoring-patterns.md` | Preferred Effect patterns and aggregate conventions |
| `effect-model-findings.md` | Effect `Model`, `VariantSchema`, `SqlModel` at `effect@4.1.7` |
| `drizzle-relations-findings.md` | Drizzle relations v2, behind ADR 0002 |
| `foldkit-machine-findings.md` | FoldKit `Machine` and Effect UI, behind lifecycles |
| `superdiff-findings.md` | superdiff, behind the evolution graph |
| `kit-reference-findings.md` | 29 places the reference implementation diverged from the ADRs |
| `objectives-prior-art-findings.md` | OpenSLO, FOCUS, fitness functions, ISO/IEC 25010 |
| `effect-logger-loglayer-findings.md` | Effect Logger, OTLP, LogLayer |
| `effect-institute-findings.md` | effect.institute tutorial format |
| `100x-skills-mapping-findings.md` | 100x skills mapped onto Kit and Kiln; source of the drafts |
| `alchemy-worker-internals-tutorial.md` | Alchemy Effect Workers, plan and runtime phases |
| `routing-prior-art-findings.md` | Routing and router assessment |
| `factory-matching-prior-art-findings.md` | Specifications, Software Factories, DSPL, bandit evaluation |
| `corematch-spec-v2.md` | CoreMatch matching engine spec v2.0 |

## Pins

`effect@4.1.7` (`a941c31`), Alchemy `v2.0.0-beta.87` (`33c10dd`), TypeScript 7. Resolve Effect and Alchemy signatures from source at the pin, not from memory.

## Writing rules

- No em dashes. Use full stops, colons, or semicolons.
- No conjecture, editorializing, or internal commentary in deliverables.
- One decision per ADR, one to two pages. Code samples live in the sketch.
- Mark every `Kit.*` call in a sketch as a proposal.
- Read primary sources before designing on them; record the reading in `docs/reference/` with its pin.
- Onto is a separate project. The architecture module is named Layout.
