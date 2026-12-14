# Forge ecosystem context

Date: 2026-12-06. Audience: engineers and agents starting work on Kiln or on any Forge component.

This is a living document. It is edited in place to describe the current design. Decisions are recorded in `decisions/` as immutable ADRs; where this file and an accepted ADR differ, the ADR applies, and the later ADR applies over an earlier one it supersedes.

Forge is an ecosystem for building software that teams own, where a growing share of the application is deterministic, provable, and bounded for agents. It is built on Effect v4 and Alchemy.

## Parts

| Part | Role | Defines | Status |
|---|---|---|---|
| Alchemy | Base | Resources, providers, bindings, and one state graph. Kit and Kiln are expressed on it. | External. Pinned in the repository. |
| Kit | Executable domain specification | A business in code: models, rules, commands, workflows, metrics, objectives. An Alchemy provider. Compiles to a manifest, code, and RPC. | Requirements recorded. API sketched. Decisions proposed in ADRs 0001 to 0016. Nothing built. |
| Blocks | Registry | Packaged, governed units of business functionality that install into a repository. | Vision. No decisions recorded. |
| Kiln | Factory language | A language for defining a software factory from Kit primitives, Blocks, and Alchemy resources. A factory is one application in the graph. Stage exit conditions reference objectives and scenarios. | Decisions proposed in ADRs 0005 to 0013 that Kiln consumes. Holdout store ownership and the default ledger composition are open (ADR 0007). |

Alchemy is the base. Kit nodes and infrastructure nodes live in one graph and one state. The manifest is desired state; the Alchemy state graph is observed state; the kit portion of state is `_kit/state/work.state.json` (ADR 0007).

Dependency: Kiln depends on Blocks and Kit. Blocks depend on Kit. Kit depends on neither. Kit and Kiln both build on Alchemy. Kiln does not own reconciliation or the ledger; the ledger, router, retention, access, and replay sit in Kit and Alchemy (ADR 0007).

## Vocabulary

| Word | Meaning |
|---|---|
| Context | A bounded context. Owns its models, events, commands, queries, and the services its code may use. Declares what it publishes and what it consumes from other contexts. |
| Model | A description and an Effect `Model.Struct` schema. The persisted shape: it holds ids of other models, not references to them. Has `select`, `insert`, `update`, and JSON variants. |
| Aggregate | A consistency boundary around a root model. `contains` what is loaded and saved with it; `references` other aggregates by id. Holds invariants over what it contains. |
| Graph | The relationships of every aggregate in a context, collected. Paths across aggregates are typed against it. |
| Lifecycle | A model field typed as a tagged union of stages, and a transition table keyed by stage, then command. Its edges are data. |
| Command | A request to change an aggregate. The alphabet of a lifecycle. Published as a mutation. |
| Event | A fact that happened. A class that extends `Kit.event`, which is a tagged Effect struct with a pure `make` and an effectful `emit`. Returned by lifecycle edges and applied by `evolve`. Whether it is a domain event or a ledger record follows from where it is referenced (ADR 0015). |
| Query | A read contract: input and output schemas. |
| View | Answers a query from an aggregate's state with a filter and a field selection, written as data. |
| Policy | Reacts to one event by issuing commands, without waiting. Distinct from Governance. |
| Workflow | Durable work triggered by an event: steps, waits, sleeps, and signals. |
| Published surface | What a context exposes to others: queries (`GET`), mutations (`POST`), and events (delivered to consumers). |
| Manifest | The machine-readable graph of everything a context declares. Every output is derived from it and carries its hash. |
| Runnable | Anything callable: a query, mutation, metric, workflow start or signal, or generation contract. Each is one RPC definition. |
| Rule | A named access or business condition, written as an expression so it can be analyzed at plan time. Used as a guard on lifecycle edges and to decide field visibility. |
| Expression | A condition or selection written in kit's fixed operator vocabulary (ADR 0004): `getIn`, comparisons, membership, logic, and collection operators. Used by rules, invariants, views, and schedules. Compiled at the build step to Effect's Predicate, Equivalence, Order, Array, and Optic functions. |
| Decision log | The record of every guard evaluation: rule, command, actor, outcome, and fields read. A record class in the single ledger, separate from the aggregate's event stream (ADR 0002 decision 10, ADR 0008). |
| Term | A named business value with a description, for example an SLA duration. |
| Story | An in-memory run of a command or workflow with a given, when, then. Yields one test and one narrative scenario. |
| Layout | How generated code is laid out on the file system, for example hexagonal. |
| Contract | A generation contract. Bounds agent-authored code: inputs, outputs, events it may emit, guarantees, model reference. |
| Gate | A check that decides whether work is accepted or an operation is admitted. At build and stage time: plan-time rule checks, lifecycle analysis, contract changes, and stories. At runtime: a check that admits or refuses an operation, for example an entitlement check or the optional blocking budget gate (ADR 0013). |
| Provenance | The recorded `source` of each file: `kit` (rewritten every build), `scaffold` (created once), `team`, `agent` (bound to a contract), or `block`. |
| Block | A slice of a context shipped whole: workflows, policies, commands, queries, views, rules, terms, stories, and RPC definitions. |
| Objective | A named, described target over one indicator. `require` is a constraint that must hold; `prefer` is a direction to optimise. A budget is a `require` objective over a cost measure; an SLA is one over a duration measure (ADR 0005, ADR 0013). |
| Measure | A calculation over raw records that declares the schemas it reads and its result schema. Compiles to a sink. The same measure serves as a KPI and as an objective indicator (ADR 0013). |
| Ledger | The single canonical log per stack and stage, a service beside Alchemy `State`. Four operations: append, read, watch, checkpoint. One total order, with a global position assigned at commit (ADR 0008). |
| Ledger consumer | A read-only consumer of the ledger with its own checkpoint, for example audit and budget. At-least-once, idempotent handlers, no effects inside a consumer. Infrastructure, not a published query (ADR 0009). |
| Writer | The identity that appends to the ledger, with a sequence that deduplicates retried appends (ADR 0008). |
| Group | An annotation on logs that selects the transports and the delivery guarantee (`best-effort` or `acknowledged`) a record uses (ADR 0010). |
| Governance | The rule, audit, budget, breaker, retention, and access stack. Therify Policy is the rule library inside it (ADR 0007, ADR 0012). |
| Cost | A decimal amount in minor units of one currency, with the currency in the type (ADR 0014). |
| Money | An integer amount in minor units of one currency, as a provider charges or pays it (ADR 0014). |
| Unit, Quantity | A registered unit, and an amount of that unit, for example `token.input`. A quantity is not assignable to a cost (ADR 0014). |
| Rate | The cost of one unit, with an effective period and a version identity. `Rate.apply` is the only crossing from quantity to cost (ADR 0014). |
| Period | Half-open instants, bounded or ongoing, with a required start (ADR 0014). |

## Kit

Kit turns definitions into one manifest and derives every output from it: code on the file system, an isomorphic RPC client, an MCP surface, narrative, tests, diagrams, a semantic layer, a knowledge base, evidence, and provenance.

Decisions are recorded as ADRs in `decisions/`. They are immutable except for their Status, Superseded by, and Date lines. Read `decisions/template.md` for the format and rules. A later ADR names what it supersedes, so read the later ADR where two disagree.

- Read `decisions/0000-founding-requirements.md` for why kit exists, its requirements (F1 to F9, N1 to N9), the assurance levels, and the open decisions.
- Read `claude/kit-todo-sketch.md` for the canonical example: the proposed authoring API on a shared task application, including governance, measures, and budgets. ADRs point to it instead of carrying code. Every `Kit.*` call in it is a proposal, and it marks where it uses an option for an open decision.
- Read `decisions/0001-model-definition-and-order.md` for how models are defined.
- Read `decisions/0002-relationships-lifecycle-and-guards.md` for relationships, lifecycles, commands, guards, and identity. Its decision 6 is superseded in part by ADR 0016 and its decision 10 by ADR 0008. Its source findings are in `reference/`.
- Read `decisions/0003-context-contracts-and-provenance.md` for the current definition order, what a context publishes and consumes, versioned events, queries and views, policies, and file provenance.
- Read `decisions/0004-expression-vocabulary.md` for the operators that rules, invariants, views, and schedules may use, how a new operator is added, and the Effect primitives each operator compiles to.
- Read `decisions/0005-objectives-verification-and-projections.md` for objectives, indicators, cost records, scenarios, twins, and the diagrams projected from the application graph. Decision 2 is superseded in part by ADR 0013 and decision 4 by ADR 0014.
- Read `decisions/0006-factory-log-replay-and-audit.md` for the original factory log decisions. It is superseded in part by ADRs 0007 to 0013; its decisions 3 (operation id, attempt, idempotency key), 5, 7, and 11 remain live.
- Read `decisions/0007-layering-and-desired-observed-state.md` for the layering of Alchemy, Kit, and Kiln, and the manifest as desired state.
- Read `decisions/0008-single-ledger-and-contract.md` for the single ledger and its four operations.
- Read `decisions/0009-ledger-consumers.md` for read-only ledger consumers.
- Read `decisions/0010-logging-contract-groups-and-delivery.md` for Effect logging, groups, the router, and delivery guarantees.
- Read `decisions/0011-record-reconciliation-and-replay.md` for the record reconciler and replay modes.
- Read `decisions/0012-ledger-integrity-retention-and-access.md` for the hash chain, retention per record class, and `Log.*` command scopes.
- Read `decisions/0013-measures-declare-schemas-budgets-are-objectives.md` for measures, budgets and SLAs as objectives, and breach records.
- Read `decisions/0014-cost-quantity-rate-and-period-concepts.md` for the cost, quantity, rate, and period concepts.
- Read `decisions/0015-kit-events-are-classes-and-wire-names.md` for events as classes and the wire name convention.
- Read `decisions/0016-authoring-conventions-for-aggregate-logic.md` for the conventions on `make`, optics, reducers, exhaustive `Match` in `evolve`, tagged errors, and `decide`.
- Read `reference/effect-authoring-patterns.md` before writing or generating hand-written domain logic. It records the preferred Effect patterns (Predicate, Equivalence, Order, Array, Optic, Sink) and the conventions for aggregate logic that kit's generated code also uses.
- Read `claude/forge-kit-repo-structure.md` for the repository zones, pins, and scripts.

## Blocks

A block packages one business operation, for example handling a referral or checking insurance eligibility, as kit grammar. It installs into the repository in the manner of a component registry, and its runnables are published over RPC, MCP, CLI, and HTTP.

A block ships:

- its workflows, policies, commands, queries, and views
- the rules, terms, and data classifications it relies on
- its stories, which carry its tests and narrative
- its RPC definitions

Three design points are open:

1. **Interfaces.** A block declares the model shapes it requires. The installing context maps its own models onto them. The mapping is checked at plan time.
2. **Upgrades.** A file installed from a block records its registry and version in provenance. An upgrade is a planned diff. Files changed since install are flagged before anything is overwritten.
3. **Obligations.** A block that handles classified data carries its regime requirements. Installing it into a context that does not meet them fails the plan.

## Kiln

Kiln is a language for defining a software factory in code that the team owns and manages, from Kit primitives, Blocks, and Alchemy resources. Forge technologies are first-class citizens in it. Blocks and kit runnables are hosted resources of a Kiln factory.

### What Kiln builds against

Kit's authoring API is still changing. These five seams are the stable interface:

| Seam | Kiln uses it to |
|---|---|
| Manifest | Know what exists in a business: models, runnables, rules, terms. |
| Contracts | Receive bounded units of work to hand to an agent. |
| Gates | Decide whether produced work is accepted. |
| Provenance | Record what the factory produced, in the format kit defines. |
| RPC definitions | Host runnables and blocks over RPC, MCP, CLI, and HTTP. |

### What Kiln provides

- Execution of contracts: the agent, the sandbox, and the model. A contract names a model reference; Kiln resolves it.
- The infrastructure the factory runs on, declared as Alchemy resources.
- Hosting for runnables and installed blocks.
- Stage exit conditions that reference kit objectives, scenarios, and replay comparisons.

### The factory as a domain

The task application in `kit-todo-sketch.md` models agents as contributors, a six-stage Kanban flow, human review of agent work, context hidden by rule, and escalation. Read with "task" as "work item" and "review" as "gate", it is a candidate domain model for a Kiln factory.

## Build order

1. Fix kit's manifest and contract formats as plain schemas.
2. Build Kiln on Alchemy against those formats. The ledger, router, retention, access, and replay are built in Kit and Alchemy, not in Kiln.
3. Move Kiln's own domain into kit once kit can compile it.

## Verified and unverified

Verified by reading public documentation on 2026-11-29:

- Alchemy's two phases (construction at plan time and cold start, runtime per request), the resource lifecycle (plan, reconcile, replace, delete), and custom providers.
- Alchemy Domain's building blocks (command, event, aggregate, view, projection, policy, saga, Api) and its typed client.
- SegmentStream's Ontology SDK grammar (entities, relationships, actions, roles, connections, metrics), written with Effect.

Verified by reading source on 2026-12-01 and 2026-12-02, with findings in `reference/`:

- Drizzle's relations v2 at `drizzle-orm@1.0.0-rc.6` (`f163324`): `drizzle-relations-findings.md`.
- FoldKit's `Machine` at `fc919b5` and Effect UI at `9a74c82`: `foldkit-machine-findings.md`.
- superdiff at `5.0.0` (`19f4c1c`): `superdiff-findings.md`.
- At `effect@4.1.7` (`a941c31`): `Model`, `VariantSchema`, `SqlModel`, `Schema.TaggedUnion`, `Schema.brand`, and `Arbitrary.schema`: `effect-model-findings.md`.

Unverified against the pinned sources (`effect@4.1.7` at `a941c31`, Alchemy `v2.0.0-beta.87` at `33c10dd`):

- `effect/rpc`: streaming RPCs, the worker protocol, and middleware that provides a service to handlers.
- `effect/workflow`: an in-memory engine with a virtual clock for stories.
- Alchemy Domain: the introspection surface kit needs to read a model at plan time.
- Every Effect import and signature in `kit-todo-sketch.md`.
- The Effect names listed as unconfirmed in ADR 0016 and in the Evidence of ADR 0014.

All of ADRs 0001 to 0016 are Proposed. Names in them are proposals.
