# Objectives prior art: findings

Status: research input for ADR 0005 (kit objectives, Kiln scenarios and twins)
Date: 2026-12-02

Scope: four references for adding objectives (performance, reliability, cost, quality) to kit. Each section records what the source defines, then what kit should take from it.

| Source | What it gives kit |
|---|---|
| OpenSLO | A spec shape for targets: indicator, window, budgeting method, objective |
| FinOps FOCUS | A schema for cost data: which cost to use, how quantities and units attach, how allocation is recorded |
| Fitness functions (Ford, Parsons, Kua) | A taxonomy for how and when an objective is evaluated |
| ISO/IEC 25010:2023 | A completeness checklist of quality characteristics |

---

## 1. OpenSLO

Primary source: github.com/OpenSLO/OpenSLO (spec README). Released version is `openslo/v1`; `v2alpha` is listed as work in progress.

### Object kinds
`DataSource`, `SLO`, `SLI`, `AlertPolicy`, `AlertCondition`, `AlertNotificationTarget`, `Service`.

- `SLI` describes how to read a metric, as either `thresholdMetric` or `ratioMetric`.
- `SLO` is a target for a service level, described by an SLI, grouped under a `Service`.
- `AlertCondition` is a burn-rate check: `op`, `threshold`, `lookbackWindow`, `alertAfter`.

### SLO fields
- `indicator` (inline) or `indicatorRef` (by name). One is required.
- `timeWindow`: exactly one. Rolling (`isRolling: true`) or calendar-aligned (`calendar` with `startTime`, `timeZone`).
- `budgetingMethod`:
  - `Occurrences`: good events / total events
  - `Timeslices`: good time slices / total slices
  - `RatioTimeslices`: mean of each slice's success ratio
- `objectives`: `target` (0 to 1) or `targetPercent`; `op` and `value` for threshold metrics; `timeSliceTarget` and `timeSliceWindow` for the timeslice methods; `compositeWeight` (default 1).

### SLI fields
- `ratioMetric`: `good` + `total`, `bad` + `total`, or `raw` with `rawType` (`success` | `failure`). `counter` boolean.
- `thresholdMetric`: raw value compared to the objective's `op` / `value`.

### Composite SLOs
Several objectives, each with its own indicator and target, weighted by `compositeWeight`. The composite budget burns when any constituent burns.

### Implications for kit
1. Adopt the indicator / window / budgeting method / objective decomposition directly. These are the right primitives.
2. Replace OpenSLO's string metric sources with ontology references. In kit, `Task.actions.create` is the indicator source: every action is an Effect function with a span, so `good`/`total` and latency distributions are derivable without a `DataSource`.
3. `budgetingMethod` should be a required, explicit choice. Occurrences and Timeslices produce different answers for bursty traffic.
4. Composite weighting is a weighted sum. Kit's `priority` ordering is a separate mechanism; decide whether kit supports both or only one.
5. Exporting kit objectives as OpenSLO YAML at the Alchemy build step gives interop with existing SLO tooling at low cost.

---

## 2. FinOps FOCUS

Primary sources: FOCUS specification v1.3 (focus.finops.org, published December 2025); FOCUS changelog; FinOps Foundation release notes for 1.1 and 1.2.

### Cost columns (all Mandatory metrics)
- `BilledCost`: the basis for invoicing; discounts applied, prepaid purchases not amortized.
- `EffectiveCost`: cost after negotiated and commitment discounts, with the applicable share of prepaid purchases amortized in. (Renamed from `AmortizedCost` in 1.0 preview.)
- `ListCost`: cost at public list price.
- `ContractedCost`: cost at negotiated contract price.

### Quantity and unit columns
- `PricingQuantity` / `PricingUnit` (Mandatory): the quantity the price applies to.
- `ConsumedQuantity` / `ConsumedUnit` (Conditional): the quantity actually used.

### Categorization
- `ChargeCategory`: `Usage`, `Purchase`, `Tax`, `Credit`, `Adjustment`.
- `ChargeClass`: nullable; `Correction` marks corrections.
- `ChargeFrequency`: `One-Time`, `Recurring`, `Usage-Based`.
- `ServiceCategory`: high-level service grouping.
- `Tags`: JSON, row-level metadata.

### Version history relevant to kit
- 1.2 (ratified May 29, 2025): pricing currencies, including non-monetary units such as credits or tokens: `PricingCurrency`, `PricingCurrencyEffectiveCost`, `PricingCurrencyListUnitPrice`, `PricingCurrencyContractedUnitPrice`.
- 1.3: split cost allocation (`AllocatedMethodId`, `AllocatedMethodDetails`, `AllocatedResourceId`, `AllocatedResourceName`, `AllocatedTags`); contract commitments via `ContractApplied` linking to a separate ContractCommitment dataset; dataset instance and recency metadata.
- No column in the sections read is specific to AI model tokens. Token pricing is expressible through the 1.2 pricing-currency columns.

### Implications for kit
1. Kit cost objectives should default to `EffectiveCost`. `BilledCost` shows lumpy prepaid purchases on the day they occur and misrepresents unit economics.
2. Model kit's `Cost` as a FOCUS-shaped record (cost, quantity, unit, category, tags) so ingestion from cloud bills, Alchemy-provisioned resources and LLM providers lands in one shape.
3. Tags are the join key from bills to the ontology. Alchemy should stamp kit context, aggregate and action identifiers as tags on every provisioned resource.
4. 1.3 split cost allocation matches the unit-economics need directly: shared infrastructure cost allocated to `AllocatedResourceId`, which in kit is an ontology node. "Cost per task created" is an allocation method plus a division by an event count from the semantic layer.
5. Model token spend through the pricing-currency columns (pricing unit = tokens) rather than inventing a token schema.

---

## 3. Fitness functions

Primary source: Ford, Parsons, Kua, *Building Evolutionary Architectures* (O'Reilly, 1st ed. 2017; 2nd ed. 2022), chapter 2. Category descriptions below are from secondary summaries of chapter 2 and should be confirmed against the book.

### Definition
"An architectural fitness function provides an objective integrity assessment of some architectural characteristic(s)." The term is borrowed from genetic algorithm design, where the fitness function defines what "better" means. A system-wide fitness function is the set of individual fitness functions, one or more per dimension.

### Categories
- **Atomic vs holistic.** Atomic: runs against a singular context and exercises one aspect (a type check). Holistic: runs against a shared context and exercises a combination (no PII reaches the logging system; latency does not regress with a code change).
- **Triggered vs continual.** Triggered: runs on an event (a test run, a deployment pipeline). Continual: constant verification in production (monitoring).
- **Static vs dynamic.** Static: fixed result (pass/fail). Dynamic: threshold shifts with context (an acceptable latency that slides with scale).
- **Automated vs manual.**
- The book also describes temporal, intentional vs emergent, and domain-specific fitness functions. Confirm definitions from the text.

### Implications for kit
1. Each kit objective needs an `evaluation` declaration from this taxonomy. It determines where the objective runs:
   - triggered + atomic: Alchemy build step (static analysis of the graph, type checks, estimated cost)
   - triggered + holistic: Kiln stage exit (load scenarios against twins)
   - continual: Signals in production (error budget burn, real cost)
2. Dynamic fitness functions are the formal name for thresholds that scale with load. Kit thresholds should accept a function of a metric (cost per task may rise with volume tier) as well as a constant.
3. The PII-in-logs example is the same class as kit's compliance rules (PHI fields). Compliance declarations are holistic fitness functions and can share the objectives evaluation machinery.
4. Manual fitness functions map to Kiln's human review steps, so human gates have the same representation as automated ones.

---

## 4. ISO/IEC 25010:2023

Primary sources: ISO catalogue entry 78176 (Edition 2, published 2023-11) and the official preview (Foreword). The full text is paywalled; subcharacteristics not shown in the preview are taken from secondary sources and marked †.

### The nine characteristics and subcharacteristics
1. **Functional suitability:** functional completeness, functional correctness, functional appropriateness
2. **Performance efficiency:** time behaviour, resource utilization, capacity
3. **Compatibility:** co-existence, interoperability
4. **Interaction capability** (replaces usability): appropriateness recognizability, learnability, operability, user error protection, user engagement, inclusivity, user assistance, self-descriptiveness
5. **Reliability:** faultlessness (replaces maturity), availability†, fault tolerance†, recoverability†
6. **Security:** confidentiality†, integrity†, non-repudiation†, accountability†, authenticity†, resistance (new)
7. **Maintainability:** modularity†, reusability†, analysability†, modifiability†, testability†
8. **Flexibility** (replaces portability): adaptability†, scalability (new), installability†, replaceability†
9. **Safety** (new): operational constraint, risk identification, fail safe, hazard warning, safe integration

### Changes from the 2011 edition (Foreword)
- Safety added as a characteristic.
- Usability replaced by interaction capability; portability by flexibility.
- Added: inclusivity and self-descriptiveness (interaction capability), resistance (security), scalability (flexibility).
- User interface aesthetics replaced by user engagement; maturity by faultlessness.
- Accessibility split into inclusivity and user assistance.
- Quality-in-use and other parts moved to ISO/IEC 25002 and ISO/IEC 25019.

### Implications for kit
1. Use the nine characteristics as a closed enum on each objective (`characteristic: "performance-efficiency"`). The build step can then report coverage: which characteristics a context has objectives for and which it has none for.
2. Current kit concepts already map to characteristics:
   - SLOs: performance efficiency, reliability
   - cost objectives: performance efficiency (resource utilization)
   - RBAC, guards, compliance rules: security
   - Layout rules, dependency-cruiser: maintainability (modularity, analysability)
   - visible and holdout scenarios: functional suitability
   - digital twins and contract tests: compatibility (interoperability)
3. Safety is new in 2023 and relevant to Therify: crisis routing and clinical escalation fall under operational constraint, hazard warning and fail safe.
4. Cost is not a characteristic in 25010. Treat it as a separate objective family, with resource utilization as the bridge.

---

## Synthesis for ADR 0005

| Kit concept | Taken from |
|---|---|
| Objective = indicator + window + budgeting method + target | OpenSLO |
| Indicator source = ontology node, not a metric string | kit (replaces OpenSLO `DataSource`) |
| Cost record shape, `EffectiveCost` default, allocation to ontology nodes via tags | FOCUS 1.3 |
| Token spend via pricing-currency columns | FOCUS 1.2 |
| `evaluation`: atomic/holistic, triggered/continual, static/dynamic, automated/manual | Fitness functions |
| Where an objective runs (build, Kiln stage, Signals) derived from `evaluation` | Fitness functions mapped to Forge |
| `characteristic` enum and coverage report | ISO/IEC 25010:2023 |
| OpenSLO YAML export at build | OpenSLO interop |

## Open questions
1. Composite weighting (OpenSLO `compositeWeight`) vs explicit priority ordering vs Pareto: which does kit support?
2. Placement: business objectives in the kit context; infrastructure objectives on Alchemy resources. Where is the boundary?
3. Pre-runtime cost estimation: which pricing source does the build step read (provider price lists, FOCUS `ListCost` from past bills)?
4. Holdout objectives: which objectives are hidden from factory agents, and how they are recorded.
5. Confirm fitness function category definitions and the † subcharacteristics against the primary texts.

## Sources
- OpenSLO specification: https://github.com/OpenSLO/OpenSLO
- FOCUS specification v1.3: https://focus.finops.org/wp-content/uploads/2025/12/FOCUS_spec-v1_3.pdf
- FOCUS 1.2 release: https://www.finops.org/insights/focus-1-2-available/
- FOCUS changelog: https://focus.finops.org (Specification Changelog)
- Building Evolutionary Architectures, ch. 2: https://oreilly.com/library/view/building-evolutionary-architectures/9781492097532/ch02.html
- ISO/IEC 25010:2023 catalogue entry: https://www.iso.org/standard/78176.html
- ISO/IEC 25010:2023 preview (Foreword): https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25010%7Bed2.0%7Den.pdf
