# ADR 0012: Integrity, retention, and access of the ledger

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: ADR 0006 decisions 9, 10, and 12 in part
- Cites: ADR 0002 (roles grant commands); ADR 0005 (decision 9); ADR 0006 (decisions 9, 10, 12); ADR 0008

## Context

ADR 0006 gave each of three logs its own hash chain, signed head, retention, and access commands. With one ledger (ADR 0008) these properties belong to the one log. Tamper evidence needs one sequencer to assign positions and compute the chain, retention differs by record class, and access is by command granted to roles.

The requirement behind retention is 45 CFR 164.316(b)(2)(i), which requires documentation of actions, activities, and assessments to be kept for six years from creation or the date last in effect, whichever is later. The platform floor is not legal advice and is reviewed by counsel before use with PHI.

## Decision

We will cover the ledger with one hash chain. The sequencer that assigns the global position computes it at commit, so the chain is a property of the store layer and not of writers. Signed heads and anchoring (ADR 0006 decision 9) apply to the one ledger, and signing stays in the control plane.

We will propose integrity as an opt-in layer that composes onto any ledger store, in the manner of `StateEncryption` on a state store. The build requires it for a stage that carries audit-class records. This is a proposal and not a settled decision.

We will declare retention per record class, as in ADR 0006 decision 10. `Retention.floor` remains a decorator, applied to the ledger store layer. One log can expire a record class before another only if segments are tiered by class. Without tiering, the ledger's retention floor is the longest floor of any class it holds.

We will make log commands scopes over the one ledger.

| Command | Scope |
|---|---|
| `Log.Append` | factory writer identity only |
| `Log.Read(scope)` | a record class, a consumer, a writer, or a position range |
| `Log.Replay(mode, scope)` | as above |
| `Log.Export(scope)` | as above |
| `Log.Compact`, `Log.Destroy` | granted to no role |

Separation of duties, the meta stream for log reads, and break-glass access are unchanged from ADR 0006 decision 12.

## Consequences

ADR 0005 decision 9's permission matrix includes the log commands. ADR 0006 decisions 9, 10, and 12 apply to the one ledger as stated here. A DynamoDB store needs a conditional-write counter to act as a single sequencer, which reintroduces a contended head. A Durable Object fits as a sequencer.

## Evidence

No experiment has been run. RFC 9162 describes Merkle tree inclusion and consistency proofs. Whether a hash chain can be computed inside an `EventLog` handler transaction is not confirmed. Whether Alchemy provides a write-once store resource for anchoring is not confirmed.

## Open questions

1. Whether integrity is an opt-in layer or a requirement of every store layer.
2. Whether segments are tiered by record class, or the ledger keeps the longest retention floor of any class.
3. Whether `StateEncryption` is reused unchanged for the ledger, with field-level classification from the models added on top.
4. The anchor target: a customer-held store, a managed store, or both (ADR 0006 open decision 4).
