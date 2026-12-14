# Factory matching prior art: findings

Status: research input for ADR 0017 (scores, parameters, and learning) and the Kiln ADR on the factory as a matching system
Date: 2026-12-08

Scope: the references behind treating CoreMatch as a primitive of Kit and Kiln. Each section records what the source defines, then what Kit or Kiln should take from it. Sections 1 and 2 are the references Warren named. Sections 3 and 4 cover gaps those references leave: binding variants at runtime, and evaluating a learned selector before it is deployed.

| Source | What it gives Forge |
|---|---|
| Evans and Fowler, *Specifications* (PLoP 1997) | Rules as composable specifications; three uses (validation, selection, building to order); explaining the unmet remainder; subsumption |
| Greenfield, Short, Cook, Kent, *Software Factories* (2004) and the related Microsoft papers | Economies of scope; product lines with known variation; schema and template; completion at variability points; factories that build factories |
| Dynamic Software Product Lines (Hallsteinsen, Hinchey, Park, Schmid, 2008) | Binding variation points at runtime; monitoring and adaptation control as the central tasks |
| Li, Chu, Langford, Wang, *Unbiased Offline Evaluation of Contextual-bandit-based News Article Recommendation Algorithms* (WSDM 2011) | Exploration and exploitation as a contextual bandit; replaying logs to evaluate a new selector without live traffic, and the condition that makes that replay unbiased |

Related: `objectives-prior-art-findings.md` section 3 records fitness functions (Ford, Parsons, Kua), the taxonomy for how and when an objective is evaluated. It is not repeated here.

---

## 1. Specifications (Evans and Fowler)

Primary source: Eric Evans and Martin Fowler, *Specifications*, PLoP 1997, martinfowler.com/apsupp/spec.pdf. Read in full via a fetched copy on 2026-12-08.

Not read: *Domain-Driven Design* (Evans, 2003). Secondary sources say the book carries the pattern into its chapters on making implicit concepts explicit and on supple design, where specifications are combined with logical operators. Confirm against the book before an ADR cites it.

### Central idea
Separate the statement of how to match a candidate from the candidate it is matched against. The paper names three uses for the same test:

- **Validation:** check that only suitable objects are used for a purpose.
- **Selection:** pick the subset of a collection that meets the criteria, and refresh it over time.
- **Building to order:** describe what a candidate must do, without how, so that a candidate can be built to meet it.

### Patterns in the paper
- **Specification:** a test object with `isSatisfiedBy(candidate)`. It decouples the requirement from both fulfilment and validation.
- **Hard Coded Specification:** criteria written directly into `isSatisfiedBy`. Expressive, but each new criterion needs a new class and cannot be created at runtime.
- **Parameterized Specification:** values that commonly vary become attributes. More flexible, but limited to the parameters provided.
- **Composite Specification:** an interpreter with leaf tests and `and`, `or`, `not` nodes. Very flexible at the cost of building a framework.
- **Subsumption:** `isSpecialCaseOf` and `isGeneralizationOf`, which compare two specifications without a candidate.
- **Partially Satisfied Specification:** `remainderUnsatisfiedBy(candidate)` returns a specification of only what is unmet. It is used to explain a failure, or to meet a requirement with more than one object. It works best with Composite Specification.

### What the paper does not cover
- **Ranking or degrees of satisfaction.** Matching is boolean throughout. The paper mentions prioritizing between overlapping sales territories but gives no general mechanism, and it states that a need for other kinds of matching means the specification is the wrong model.
- **Compiling to queries.** It notes a selection may be derived by a query each time it is used, and that candidates may need indexing, but gives no compilation.

### Implications for Kit
1. Kit rules are Composite Specifications, and the ADR 0004 expression vocabulary is the interpreter the paper calls for. Kit's choice of data over closures matches the paper's reason for the composite form: criteria can be built and inspected at runtime.
2. The three uses map onto Kit and Kiln:
   - validation: guards on lifecycle edges, and aggregate invariants
   - selection: view `where`, and the `require` list of a rank
   - building to order: a generation contract. A Kiln gap, where no block variant meets a phenotype's need, is building to order: the unmet specification becomes the contract's input.
3. `remainderUnsatisfiedBy` is the precedent for attribution on hard constraints. Because rules are expressions, the build can compute the remainder from the AST. It gives CoreMatch's `PolicyResult.reason`, the navigator's `gaps` list, and the input to a generation contract from one operation.
4. Subsumption is a plan-time check Kit can offer over expressions. Two uses: a block declares the specification it requires and the installing context's rules must be at least as strict; and duplicate or contained rules are removed before they are pushed down to SQL.
5. Ranking is outside the pattern by the paper's own account. This supports keeping scores a separate primitive from rules, which is also CoreMatch's separation of policies (filter) from scores (rank). A score should not be modelled as a rule that returns a number.
6. Compiling expressions to SQL is new to Kit, not borrowed. The paper only flags that selection needs indexing.

---

## 2. Software Factories (Greenfield, Short, Cook, Kent)

Primary sources read:
- Greenfield and Short, *Software Factories: Assembling Applications with Patterns, Models, Frameworks and Tools*, OOPSLA 2003 companion. Read via a hosted copy of uncertain completeness; figures were not available.
- Greenfield, *The Case for Software Factories*, Microsoft, July 2004.
- Greenfield and Short, *Moving to Software Factories*, Microsoft (archived).
- Springer abstract of the 2004 talk on the methodology.

Not read: the book (Wiley, 2004). Its chapters on feature modelling, product line evolution, and the full schema are the sections an ADR would cite. Confirm against the book.

### Definitions
- **Economies of scope vs scale.** Scale: many identical copies of one design. Scope: many similar but distinct designs produced together. The 2004 paper argues software development can exploit scope, not scale, and that enterprise software shows only scope economics.
- **Software product line.** A family of products built around common features and known variation. Product line developers build production assets (architecture, components, process, tools); product developers assemble family members from them.
- **Domain model.** Describes a domain's common features and how they vary. It defines the scope of the product line and decides whether a prospective product belongs to the family.
- **Software schema.** A graph of viewpoints, generalized from a grid of concerns and levels of abstraction, describing the specifications needed to produce a product. The Springer abstract calls it the central concept.
- **Software template.** The schema plus the processes and tools that implement it, loaded into an IDE. The later article frames schema and template as a recipe and the ingredients it lists.
- **Software factory.** A model-driven product line automated by metadata captured in models written in domain-specific languages.
- **Variability.** Product lines manage known forms of variation. Selecting feature variations configures a family member's project structure, components, viewpoints, and constraints. The later article says the schema may use feature models to represent configurable requirements and specifies the variations permitted.
- **Development by assembly and framework completion.** The paper's vision has developers writing a minority of each application, completing frameworks at variability points with minimal generated code rather than generating everything.
- **Mass customization and value chains.** Variants produced quickly and cheaply on demand. The 2003 paper says this requires a value chain integrated from customer relationship management through product assembly, and does not expect it soon.
- **Bootstrapping.** Software factories can be used to build other software factories.

### What the sources read do not cover
- Feedback from deployed products into the factory's assets. The 2003 paper mentions using data from customer and supplier interactions to plan future offerings, but describes no mechanism.
- Variation not known in advance. Every source frames variation as designed by product line developers before products are built.
- Binding variants at runtime, per user.

### Implications for Kiln and Kit
1. Economies of scope is the economic case for a phenotype-aware factory: Kiln produces similar but distinct variants per phenotype, not more copies of one product.
2. The software schema corresponds to the Kit manifest: one graph of viewpoints from which every artefact is derived (ADR 0005, ADR 0007). The template corresponds to Layout templates and installed Blocks.
3. Variability points correspond to the places generation contracts are allowed. Framework completion at those points is the same commitment as Kit's founding goal of a bounded, shrinking generative portion.
4. A requirements model that selects feature variations corresponds to a need selecting block variants. In Software Factories a person configures the family member once. In Kiln a phenotype selects variants through a match, per phenotype and at deployment or request time.
5. The value chain from customer relationship management to assembly is the precedent for Kiln taking commercial signal (objections, client interactions, prioritization) as input. Forge's claim is that this chain can be automated where the 2003 paper did not expect it to be.
6. Bootstrapping corresponds to step 3 of the build order in `FORGE.md`: Kiln's own domain moves into Kit once Kit can compile it.
7. The evolutionary claim is new. These sources assume known variation designed up front. Kiln's discovery of variation from outcomes (learned weights, gap-driven generation, exploration) is not supported by them and needs its own justification and references (sections 3 and 4).

---

## 3. Dynamic Software Product Lines

Primary sources: Hallsteinsen, Hinchey, Park, Schmid, *Dynamic Software Product Lines*, IEEE Computer 41(4), 2008, pp. 93 to 95 (abstract and catalogue records read, not the full text). Bencomo, Hallsteinsen, Santana de Almeida, *A View of the Dynamic Software Product Line Landscape*, IEEE Computer 45(10), 2012 (abstract read). Trinidad, Ruiz-Cortés, Peña, Benavides, *Mapping Feature Models onto Component Models to Build Dynamic Software Product Lines* (abstract read).

### Definitions
- Traditional product lines recognize that variation points can be bound at different stages, but usually bind them before the software is delivered.
- A dynamic product line binds variation points at runtime, in response to changes in environment, user requirements, or devices. Mixed approaches are recognized: static properties bound before runtime, dynamic properties at runtime.
- Monitoring the current situation and controlling adaptation are the central tasks.
- Feature models can represent the possible states of a running product, mapped onto component models.

### Implications for Kit and Kiln
1. **Binding time is a declaration.** Each variation point should state when it is bound: at build (Kit and Alchemy plan), at stage (Kiln deployment of a permutation), or at request (a runtime rank). This lines up with the fitness function categories, triggered and continual.
2. Kiln's permutation deployment is a dynamic product line whose selector is learned rather than written as rules.
3. Feature-model constraints (requires, excludes) are rules over a combination of variants. Kit expressions can state them, so Kit can reject an invalid combination at plan time instead of at runtime.
4. Monitoring corresponds to the ledger and measures; control corresponds to the rank. No new concept is needed for either.
5. Read the full 2008 and 2012 papers before an ADR cites specific DSPL mechanisms.

---

## 4. Offline evaluation of learned selectors (contextual bandits)

Primary source: Li, Chu, Langford, Wang, *Unbiased Offline Evaluation of Contextual-bandit-based News Article Recommendation Algorithms*, WSDM 2011, arXiv:1003.5956. Abstract and introduction read.

### Definitions
- Recommendation with exploration is modelled as a contextual bandit: for each request, context is observed, an arm (an item) is chosen, and a reward is observed only for the chosen arm.
- Feedback is partial-label: the outcome of items not shown is never observed. This is the key difference from supervised evaluation.
- Live bucket tests are the ideal evaluation but cost engineering effort and can harm user experience.
- The paper's replay method evaluates a new selector from logged data alone and is provably unbiased under the paper's stated assumptions.

### Condition to confirm
From the method as generally described, and to be confirmed against the full text: the replay's unbiasedness depends on how the logged choices were made. The paper's setting logs choices made uniformly at random. Later work generalizes this by recording the probability with which each logged choice was made (inverse propensity scoring). Without that, replaying logs under new weights reproduces the old policy's selection bias.

### Implications for Kit and Kiln
1. **Counterfactual replay of match outcomes (proposed for ADR 0017) is only valid if exploration is recorded.** Every ranked response must record which candidates were shown, the parameter version, and the probability with which each was shown. Today CoreMatch records the chosen provider and its breakdown, which is not enough.
2. The exploration budget in Kiln (`explore`) is the source of those probabilities. Exploration is required for safe evaluation, not only for discovering new variants.
3. The partial-label problem applies to both levels: a member's outcome with a provider they were not shown, and a phenotype's response to a block variant that was not deployed, are never observed.
4. In a care setting, the cost of a live bucket test falls on members. This is the argument for evaluating weights offline first, and for bounding exploration with a `require` objective.

---

## Synthesis for ADR 0017 and the Kiln ADR

| Forge concept | Taken from |
|---|---|
| Rules as composable, inspectable specifications | Specifications (Composite); already ADR 0004 |
| Validation, selection, building to order as three uses of one rule | Specifications |
| Unmet remainder as attribution and as generation contract input | Specifications (Partially Satisfied) |
| Plan-time containment checks between rules, including block requirements | Specifications (Subsumption) |
| Scores separate from rules | Specifications (ranking out of scope), CoreMatch |
| Factory economics as economies of scope | Software Factories |
| Manifest as schema, Layout and Blocks as template | Software Factories |
| Generation only at declared variability points | Software Factories (framework completion) |
| Commercial signal as factory input | Software Factories (integrated value chain) |
| Binding time per variation point: build, stage, request | Dynamic Software Product Lines |
| Variant combinations constrained by rules at plan time | Dynamic Software Product Lines (feature models) |
| Ranked responses log shown set, parameter version, and probabilities | Contextual bandit offline evaluation |
| Exploration budget as a recorded, bounded declaration | Contextual bandit offline evaluation |
| Learning from outcomes, phenotypes, gap-driven generation | New to Forge; no source above supports it directly |

## Open questions
1. Is a score a separate node type in the manifest, or an expression with a numeric result type? The Specifications paper argues against folding it into rules; ADR 0004's operator process could still host the numeric operators.
2. Is the remainder computed for every failed rule, or only on request? Cost and decision log volume bear on this.
3. Which binding times does Kit declare, and which belong to Kiln alone?
4. What is the minimum exploration record for unbiased replay, and where is it stored (decision log, or its own record class)?
5. Clinical safety of exploration: which domains forbid it, and how is that stated as a rule?

## To read before the ADRs cite them
- *Domain-Driven Design* (Evans), the chapters on specifications and supple design.
- *Software Factories* (Greenfield, Short, Cook, Kent), the chapters on schemas, feature modelling, and product line evolution.
- Hallsteinsen et al. 2008 and Bencomo et al. 2012, full text.
- Li et al. 2011, full text: the assumptions behind the replay method.

## Sources
- Evans and Fowler, Specifications: https://martinfowler.com/apsupp/spec.pdf
- Greenfield and Short, Software Factories (OOPSLA 2003, hosted copy): https://www.scribd.com/doc/164813428/Software-Factories
- Greenfield, The Case for Software Factories (2004): https://learn.microsoft.com/en-us/previous-versions/aa480032(v=msdn.10)
- Greenfield and Short, Moving to Software Factories: https://learn.microsoft.com/en-us/archive/blogs/askburton/moving-to-software-factories-2
- Software Factories talk abstract (Springer, 2004): https://rd.springer.com/chapter/10.1007/978-3-540-28630-1_19
- Hallsteinsen et al., Dynamic Software Product Lines (2008): https://doi.org/10.1109/MC.2008.123
- Bencomo et al., A View of the DSPL Landscape (2012): https://research.aston.ac.uk/en/publications/a-view-of-the-dynamic-software-product-line-landscape/
- Trinidad et al., Mapping Feature Models onto Component Models: https://core.ac.uk/download/51389483.pdf
- Li et al., Unbiased Offline Evaluation (WSDM 2011): https://arxiv.org/abs/1003.5956
