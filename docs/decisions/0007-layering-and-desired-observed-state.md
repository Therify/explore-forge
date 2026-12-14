# ADR 0007: Alchemy is the base, Kit is an Alchemy provider, and Kiln is a peer

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0006 decision 1 in part
- Cites: ADR 0005 (decision 1); ADR 0006 (decision 1)

## Context

ADR 0005 decided that kit nodes are Alchemy custom resources, so that one plan, one diff, and one state cover the conceptual and the specific parts of an application. ADR 0006 then described a control plane and a factory as two planes, and `claude/FORGE.md` described Kiln as the part that depends on Kit, builds on Alchemy, and hosts Forge resources. These descriptions left open who owns reconciliation, the ledger, and the stores that Kiln needs, and they did not say how the Kit manifest relates to Alchemy state.

Two reconciliations are easy to confuse. One compares what the application declares with what the code base implements. The other compares what the system recorded with what actually happened in the systems of record.

## Decision

We will treat Alchemy as the base layer: resources, providers, bindings, and one state graph. Infrastructure is defined first as Alchemy resources.

We will treat Kit as the executable domain specification and as an Alchemy provider. Kit nodes and infrastructure nodes live in one graph and one state. Kit composes Alchemy resources into resources with sensible defaults.

We will treat Kiln as a language for defining a software factory from Kit primitives, Blocks, and Alchemy resources. A factory is one application in the graph. Kiln is a peer consumer of the layers below it and does not own reconciliation or the ledger. Kiln supplies stages and exit conditions that reference the governance capabilities of Kit and Alchemy, and it may supply factory defaults by overriding a layer, in the way a stack overrides `state`.

We will keep the separation of a control plane from a factory (ADR 0006 decision 1) as a deployment separation. The control plane hosts the ledger (ADR 0008).

We will treat the Kit manifest as the desired state of the application and the Alchemy state graph as the observed state for kit nodes and infrastructure nodes alike. The build emits the kit portion of that state as an artifact carrying the manifest hash, with one entry for each context, aggregate, lifecycle, rule, workflow, and objective, recording what the code base implements. Drift has two forms: declared and not implemented, and implemented and not declared. Alchemy plan, diff, and apply close the difference. The ledger records what happened. It does not hold state.

| Reconciliation | Compares | Performed by |
|---|---|---|
| Desired against observed | manifest against the state graph | Alchemy plan, diff, and apply |
| Records against the system of record | ledger against aggregate stores, billed model calls, and provider receipts | the record reconciler (ADR 0011) |

The state artifact is written to `_kit/state/work.state.json`.

## Consequences

`claude/FORGE.md` is edited in place: the parts table, the dependency statement, and the build order describe the layering above. ADR 0005's output list in decision 10 gains the state artifact. ADR 0005's statement that holdout scenarios are stored in a store owned by Kiln no longer holds as written, because a store is an Alchemy resource. Ownership of the store is open.

## Evidence

The Alchemy state store pages (the state overview and custom state store) were read in a voice session on 2026-12-06 and were not re-read in a text session. No experiment has been run.

## Open questions

1. Whether the holdout store is owned by Kit or by Kiln.
2. Whether Kiln ships a default ledger composition for a factory.
