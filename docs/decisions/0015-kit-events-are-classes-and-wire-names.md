# ADR 0015: Kit events are classes that extend `Kit.event`, with derived wire names

- Status: Proposed
- Date: 2026-12-06
- Deciders: Warren Sadler
- Supersedes: none
- Cites: ADR 0002 (decisions 6, 10); ADR 0003 (decisions 1, 2); ADR 0008; ADR 0010; ADR 0013

## Context

The task sketch defines an event as `class TaskCreated extends Kit.event("TaskCreated", { ... }) {}`. A cost record, a decision record, and a domain event are all facts that reach the ledger. An earlier sketch of measures introduced `Kit.record` for the first of these and did not say how it differs from an event. The only difference found is that a domain event is returned by a lifecycle edge and applied by `evolve`, which is a matter of where the struct is used.

The ledger and the log transport need every event written in a consistent format, and the names must work in telemetry. OpenTelemetry's naming guidelines apply to attribute, metric, and event names. Names should be lowercase, with namespaces separated by dots and multi-word components in snake_case, and an event name must identify its structure uniquely. The page `https://opentelemetry.io/docs/specs/semconv/general/naming/` states these as recommendations. How a backend treats a name that does not follow them was not checked.

## Decision

We will define an event as a class that extends `Kit.event`. The class is a tagged Effect schema struct, and its `make` is pure construction (ADR 0016). `Kit.event` adds an action creator, `emit`, that builds the value, validates it against the schema, and logs it through Effect logging with the event name and group as annotations, so that the router and transport (ADR 0010) write every event in one format.

We will drop `Kit.record`. An event, in this sense, is any fact the ledger holds. Its role is set by where the struct is referenced: a context's `events` slot makes it a domain event, a ledger consumer's `records` list or a measure's `reads` makes it a ledger record, and one struct can be both. The word "record" remains the ledger's term for an entry.

We will keep the Pascal case tag as the identity in TypeScript and in `Match`, and derive the wire name at the transport boundary as `{context}.{snake_case(tag)}`, so that the event `TaskClaimed` in the context `Work` is `work.task_claimed`. The ledger record `type` stays the stable tag, because replay and upcasters key on it. An annotation on the event overrides the derived name, which is needed for acronyms such as `HTTPRequestSent`. The build fails when two events derive the same wire name. Measure names use the same transform.

We will carry an event's description and version as schema annotations. The build fails on an event with no description.

## Consequences

ADR 0003 decision 2 and decision 1, step 2, treat events as schemas declared before the context. That remains true: the class is a schema, and its role follows from placement. The `Kit.record` sketches of ADR 0006 R2.1 are not carried into the task sketch, which uses events.

## Evidence

No experiment has been run. `Kit.event`'s `emit`, the annotation names, and the transform are proposals. The OpenTelemetry naming page was read on 2026-12-06.

## Open questions

1. Whether `at` is an envelope field of the ledger record only, in which case a measure's declared read schema is the struct plus the envelope, or whether each event carries `at` in its payload as the earlier sketch does.
2. How field names map to attribute names. `matchId` can only become `match_id` mechanically, and the `{object}.{property}` form (`match.id`) needs author intent.
3. Two routes reach the ledger: an aggregate's command commit, and `emit` for facts outside an aggregate. How they relate depends on ADR 0008 open question 1.
4. Whether a group is declared on the event definition or at the call site.
