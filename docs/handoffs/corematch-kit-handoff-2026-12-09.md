# Handoff: CoreMatch as a Kit and Kiln use case

Date: 2026-12-09. From: a session on 2026-12-08 and 2026-12-09 in the Forge project.

## Next session's focus

Explore the Therify matching use case inline, in Kit and Kiln API sketches, and identify where Kit and Kiln cannot yet represent the complete application today. The output is a gap inventory: each CoreMatch construct mapped to an existing Kit or Kiln construct (with its ADR), to a proposal under discussion (below), or to a gap with no proposal.

Work inline in chat. Warren analyzes design decisions from API sketches shown inline. Do not write ADRs or experiment records in this session unless he asks.

## Read first

| Path (Forge project docs) | Why |
|---|---|
| `reference/corematch-spec-v2.md` | The CoreMatch spec v2.0 being mapped. Sections 12.1 to 12.4 are the Therify configuration. |
| `reference/factory-matching-prior-art-findings.md` | Research written this session: Specifications (Evans and Fowler), Software Factories, Dynamic Software Product Lines, contextual-bandit offline evaluation. Its open questions 1, 2 and 5 are answered below but not yet in the doc. |
| `claude/FORGE.md` | Vocabulary, parts, layering, and the ADR reading list. |
| `claude/kit-todo-sketch.md` | Canonical example of the authoring API. |
| `reference/kit-reference-findings.md` | Where the reference implementation diverged from the ADRs. Findings #9 (every read names its root: `self`, `input`, `actor`) and #24 (views are declared on the graph, not the aggregate) change how sketches must be written. |
| `decisions/0002`, `0003`, `0004`, `0005`, `0006`, `0013` | Rules and guards, views and contracts, expression vocabulary, objectives, Governance naming, measures. |
| `decisions/drafts/draft-gates-severity-and-bypass.md` | Gates reference checks; consumers name rules, not the reverse. |

Project memory files `areas/corematch.md`, `areas/kiln.md`, `areas/forge-kit.md` hold Warren's stated positions on CoreMatch, Kiln and Kit.

## Framing Warren stated

- CoreMatch is a primitive of the software factory, not only a Therify feature. The same match, score and learn loop runs at two levels: need to providers in an application, and phenotype (alleles) to block variants in Kiln. Kiln gains an evolutionary component: producing and iterating blocks against users' needs, with deployment of permutations.
- Scores should support forward and backward passes across several objective dimensions, so learned weights can be defined in a business model in Kit, and Kiln can run product experiments the same way. Goal: the SDLC becomes full value chain delivery.
- Governance policies define the business's invariants. Agents receive those boundaries and are governed by them.
- Scores and parameters can be polynomial. Wants a small arithmetic system, akin to numpy or PyTorch, that takes expressions and scalars.
- `Kit.restricted` should carry its reason: the compliance or governance framework, not a bare marker.
- Storage sizing for decision logs belongs to the infrastructure layer (Alchemy), which Kit informs.
- Multi-party needs: roles and grants should borrow IAM principles, scoped to aggregate roots with individual granularity. Warren referenced a prior IAM discussion or ADR; it was not found among ADRs 0001 to 0016 or the drafts. Ask him where it is.

## Proposals discussed, not recorded in any ADR

These are the current working design. All names are proposals.

1. **Score is a manifest node with a numeric expression body.** It carries parameters, a version, per-feature explanations, and a lifecycle. Its `forward` is written in a numeric expression system separate from the ADR 0004 boolean vocabulary but built the same way (data, not closures). The build derives the backward pass (gradients with respect to parameters only; features are constants), per-term attribution (note: under a sigmoid output, contributions add in logit space), and an export graph.
2. **Learned parameters.** `Kit.parameters(...)` with scope (for example per organization) and a prior (CoreMatch 10.1 confidence blend). Training is declared with `learn`: `prefer` objectives are loss terms, `require` objectives are constraints. Weights move through `Candidate`, `Evaluated`, `Active`, `Retired`. Evaluation replays recorded traffic (ADR 0011).
3. **Ranked read is a graph view.** `MatchGraph.view(query, { over, where, orderBy, tieBreak, explore, limit })`. The need enters as query input (it lives in a Vault context; views read graph paths only inside their own context). Registered rules may appear inside `where`, which is new: today rules appear in guards and gates.
4. **Exploration** is declared on the view with a share, a source (for example adjacent), and `only: <rule>`. It chooses only among candidates that passed `where`. Forbidding it in a domain is an ordinary context rule referenced by `only`.
5. **Governance rules are ordinary context rules** (`Graph.rule(name, { description, over, check })`), referenced by whatever uses them. A sketch in this session that introduced `Governance.rule` and an `applies` field was wrong: it invented a parallel constructor and reversed the direction of reference, and made Kit depend on Kiln. If a rule belongs in Therify Policy, its constructor comes from `@therify/policy`, whose extension points ADR 0006 lists as unconfirmed.
6. **Remainder is derived, not stored.** `Kit.remainder(rule, record)` re-evaluates the rule over the `reads` already recorded on `GuardEvaluated` (ADR 0002 decision 10). Condition: rules whose `check` returns an Effect must record what their services returned.
7. **Volume split.** Governed commands: every evaluation, `acknowledged`. Ranked views: one record per query (rule pass and fail counts, the shown set, parameter version, show probabilities), per-candidate detail sampled, `best-effort` with a delivery objective and error budget (ADR 0010, ADR 0013).
8. **Exploration record is required for valid replay.** Offline evaluation of new weights is unbiased only if the shown set and show probabilities were logged (findings doc section 4).
9. **Classification.** `Kit.classified(schema, { category, regimes, purpose, residency? })` replaces bare `Kit.restricted`. Religious context and political leaning are GDPR special categories, not PHI; ethnicity is both. `purpose` follows GDPR purpose limitation.
10. **Kiln as matching.** `Factory.match` over `Phenotype` (need) and `BlockVariant` (resource) with `require`, `rank`, `gap: { below, generate }` (a generation contract when no variant fits), `explore`, and `deploy: permutation`. Binding time per variation point (build, stage, request) from Dynamic Software Product Lines.

## Known defects in CoreMatch spec v2.0 that typed paths would catch

- `exactMatch` on `acceptingNewClients` compares need to provider; the need has no such field.
- `modality_match` reads `modalities` on both sides; the need's field is `preferredModalities`.
- `concern_match` reads `concerns` on both sides; the provider's field is `specialties`.
- Pushdown inspects `policy.config` on closures, and `therifyScores` reads `score.config.key`; closures carry no config.
- `cache.set` writes `network.version`; `MatchingNetwork` has no `version`.
- Naming: CoreMatch "Policy" is a Kit rule. Kit's `policy` is an event-to-command reaction.

## Starting gap list for the next session

Verify each against the ADRs before calling it a gap.

- Numeric expression system (operators, autodiff, export). No ADR. Pending a findings doc: ONNX operator sets, micrograd, JAX tracing, Google SRE error budgets.
- Per-audience explanations (member, navigator, provider) and the navigator comparison output.
- The member-controlled importance multiplier (CoreMatch 2.1).
- Aggregation strategies other than a weighted sum (`geometric_mean`).
- Candidate retrieval: SQL pushdown of expressions, ANN (pgvector) as a derived index or adapter. Findings #25 covers equality indexes only.
- Transformers: concern expansion (concept library), credential normalization (index time), availability enrichment (a consumed query from another context).
- Weight scoping per organization, global pooling and confidence blending, parameter version migration.
- Outcome recording from the Vault to Matching as a published event with no classified fields.
- Principals, grants and consent (IAM). Depends on locating Warren's prior discussion.
- Caching and bloom filters: adapters, outside Kit's domain. Confirm and record as out of scope.
- Kiln: phenotypes, block variants, gap generation, exploration budget, permutation deployment, binding time. No ADR.

## Pending Warren's go-ahead

- Numeric expression findings doc (above), then ADR 0017: scores, parameters, learning, ranked views.
- Experiment `kit/ranked-view` in `github.com/Therify/kit-reference`: an 8-provider, 2-need fixture with expected outputs written first, then a coverage table porting CoreMatch 12.2 to 12.4. Record in the Forge Experiments Notion database (scope, objectives, expected results, actual results, gist).
- Updating the findings doc's open questions with the answers above.

## Conventions

- No em dashes. No editorializing in deliverables.
- API sketches inline; mark every `Kit.*` call as a proposal.
- Effect patterns: optics and reducers, schema structs with `make`, exhaustive `Match` (`reference/effect-authoring-patterns.md`).
- ADRs follow Nygard: immutable, later ADRs name what they supersede; code examples live in `kit-todo-sketch.md` or `FORGE.md`.
- References first: research findings precede an ADR. Do not run experiments for what documentation settles.

## Suggested skills

- `mattpocock-skills:domain-modeling`: mapping CoreMatch terms onto Kit vocabulary and recording any glossary or ADR edits Warren approves.
- `mattpocock-skills:grill-with-docs`: if Warren wants the gap inventory stress-tested against the ADRs.
- `mattpocock-skills:research`: for the numeric expression findings doc, when approved.
- `mattpocock-skills:writing-for-agents`: for the `kit/ranked-view` kickoff prompt, when approved.
