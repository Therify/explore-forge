# Routing prior art: findings

Date: 2026-12-07. Stage 1 of `handoffs/routing-tutorial-handoff-2026-12-07.md`. Researcher: Claude, for Warren Sadler.

Scope: three kinds of routing (intent, model, gating), how routers are assessed before and after shipping, and which implementations a tutorial should compare. Every source below was read in this session unless marked otherwise. "Measured" means numbers the source produced itself; vendor figures about the vendor's own product are labeled as vendor claims.

## 1. Ranked source list

### Tier 1: primary definitions and production guides

| # | Source | Date | Kind | Teaches | Measured |
|---|---|---|---|---|---|
| 1 | Anthropic, "Building effective agents". https://www.anthropic.com/engineering/building-effective-agents | 2024-12-19 (page notes tooling has changed) | Primary | Defines routing as a workflow: classify an input, send it to a specialized follow-up task. Classifier may be an LLM or a traditional model. Two examples: customer-service queries to separate processes/prompts/tools; easy questions to a small model, hard ones to a capable one. | Nothing. Advises measuring and iterating. |
| 2 | Anthropic, "Ticket routing" use-case guide. https://platform.claude.com/docs/en/about-claude/use-case-guides/ticket-routing | Undated; current default model Claude Haiku 5.5 at low effort | Primary, runnable Python | Intent routing as classification; when to use an LLM vs traditional ML (little labeled data, changing categories, need for explanations); eval harness comparing predicted to labeled intent with cost per call. | Example targets only: 95% accuracy on 100 tests, 50% cost reduction, 71% to 93% on variable tickets with retrieval. Says to set thresholds before running. No F1 or latency target. |
| 3 | Anthropic, "Claude Code auto mode: a safer way to skip permissions". https://anthropic.com/engineering/claude-code-auto-mode | 2026-03-25 | Primary, production gating system | Gating: three tiers (allowlist, in-project edits, classifier), two-stage classifier (fast filter biased to block, then reasoning stage), reasoning-blind input (sees user messages and tool calls only), injection probe on tool outputs, deny-and-continue with escalation to the human after 3 consecutive or 20 total denials. | Vendor-measured on named sets: FPR 0.4% on 10,000 real benign actions; FNR 17% on 52 real overeager actions; FNR 5.7% on 1,000 synthetic exfiltration tasks. Per-stage rates reported (stage 1 FPR 8.5%, FNR 6.6%). |
| 4 | Ji et al., "Measuring the Permission Gate: A Stress-Test Evaluation of Claude Code's Auto Mode" (AmPermBench). https://arxiv.org/abs/2604.04978 | 2026-04-04 | Research, independent | Stress-testing a gate on a workload built around ambiguous authorization. | End-to-end FNR 81.0% (95% CI 73.8% to 87.4%) on its workload; authors state this reflects a different workload, not a contradiction of the 17%. Pair with #3 as the lesson that error rates belong to a test set. |

### Tier 2: model routing research with released code or data

| # | Source | Date | Kind | Teaches | Measured |
|---|---|---|---|---|---|
| 5 | Ong et al., "RouteLLM: Learning to Route LLMs with Preference Data". https://arxiv.org/abs/2406.18665 | v1 2024-06-26, v4 2025-02-23; ICLR 2025 | Research, open-source framework | Binary strong/weak routing with a threshold α on predicted strong-win probability. Routers: similarity-weighted ranking, matrix factorization, BERT classifier, causal LLM classifier, random baseline. Metrics: PGR, CPT(x%), APGR. | Over 2x cost reduction without quality loss on public benchmarks (MT Bench, MMLU, GSM8K out of domain); routers transfer to unseen model pairs. |
| 6 | Hu et al., "RouterBench: A Benchmark for Multi-LLM Routing System". https://arxiv.org/abs/2403.12031, code https://github.com/withmartian/routerbench | 2024-03; ICML 2024 | Research, benchmark | Cost-quality plane, non-decreasing convex hull, AIQ (area under hull), Zero router baseline (mixes models with no per-prompt information), Oracle upper bound. Predictive routers (KNN, MLP) vs cascades with a judge. | 405k+ inference outcomes. KNN and MLP routers did not significantly beat the Zero router overall. Cascades beat it while judge error stays at or below about 0.1 and degrade fast above about 0.2. Comparable models differ 2 to 5x in cost. |
| 7 | Chen, Zaharia, Zou, "FrugalGPT". https://arxiv.org/abs/2305.05176 | 2023-05; TMLR 2024 | Research | Cascades: call models in order, accept an answer when a learned scorer (DistilBERT) clears a per-step threshold; order and thresholds optimized under budget. | Up to 98% cost reduction matching the best single model, or +4% accuracy at equal cost, on its suite. |
| 8 | "LLMRouterBench: A Massive Benchmark and Unified Framework for LLM Routing". https://arxiv.org/abs/2601.07206, code https://github.com/ynulihao/LLMRouterBench | 2026-01-12 | Research, benchmark | Baselines every router comparison should include: Random, Best Single (best one model in hindsight), Oracle, Dataset Oracle. Pareto analysis with latency as a third axis. | 400K instances, 21 datasets, 33 models. Most methods perform about the same under unified evaluation; several, including commercial routers, fail to beat Best Single; binary routers (HybridLLM, FrugalGPT) struggle to save cost without losing accuracy; large Oracle gap from missing the one correct model. |

### Tier 3: calibration and abstention foundations

| # | Source | Date | Kind | Teaches | Measured |
|---|---|---|---|---|---|
| 9 | Guo, Pleiss, Sun, Weinberger, "On Calibration of Modern Neural Networks". https://arxiv.org/abs/1706.04599 | ICML 2017 | Research | Reliability diagrams (accuracy per confidence bin vs the diagonal), Expected Calibration Error (bin-weighted gap), Maximum Calibration Error for high-risk settings, temperature scaling. | Modern networks are poorly calibrated; a one-parameter Platt variant corrects much of it. Notes reliability diagrams hide how many samples sit in each bin. |
| 10 | Geifman and El-Yaniv, "Selective Classification for Deep Neural Networks". https://arxiv.org/abs/1705.08500 | NeurIPS 2017 | Research | Reject option: abstain when in doubt; the risk-coverage curve as the full profile of a selective model; choose a threshold to hit a target risk. This is the formal basis for an explicit "uncertain" route. | 2% top-5 ImageNet error guaranteed at 99.9% probability with about 60% coverage. |
| 11 | Breck et al., "The ML Test Score: A Rubric for ML Production Readiness". https://research.google/pubs/pub46555/ | IEEE Big Data 2017 | Research, practitioner rubric | 28 tests across data, model, infrastructure and monitoring, including training-serving skew and monitoring after launch. Source for drift and post-ship checks. | Rubric drawn from Google production systems; no router-specific numbers. |

### Tier 4: framework documentation with runnable code

| # | Source | Date | Kind | Teaches | Measured |
|---|---|---|---|---|---|
| 12 | Aurelio, semantic-router "Threshold optimization" (0.x; renamed "calibration" in 1.0). https://docs.aurelio.ai/docs/semantic-router/user-guide/features/threshold-optimization | Undated | Framework docs, Colab notebook | Embedding-similarity routing; per-route `score_threshold`; `fit(X, y)` learns thresholds from labeled utterances; `evaluate(X, y)` reports accuracy; `None`-labeled examples teach the router when no route applies. | 34.85% accuracy at default 0.5 thresholds, 89.39% after fit, on 59 route examples plus 7 `None` examples. Thresholds are encoder-specific. |
| 13 | LangChain / LangGraph human-in-the-loop docs. https://docs.langchain.com/oss/python/langchain/human-in-the-loop | Current docs | Framework docs | Gate mechanics: `interrupt_on` per tool, allowed decisions per tool (approve, edit, reject, respond), a `when` predicate, checkpointed pause and resume. Shows risk tiers as configuration. | None. |

### Tier 5: Jev sources (decision model, TypeSafe, released 2026-09-15)

| # | Source | Date | Kind | Teaches | Measured |
|---|---|---|---|---|---|
| 14 | TypeSafe, "How to build with System One". https://docs.typesafe.ai/concepts/how-to-build-with-system-one | Undated | Vendor docs | Code owns control flow; atomic questions ("probably the most important concept"); route on confidence with thresholds matched to the risk of each action; choose thresholds by plotting confidence against accuracy on your own data. Example cutoffs: review below 0.8 topic confidence; spam uncertain band 0.4 to 0.6. | Vendor claims only (about 100 ms per call; >100x intelligence-to-speed-and-cost target). |
| 15 | TypeSafe, primitives. https://docs.typesafe.ai/primitives | Undated | Vendor docs | Choice, Score, Noul, Box. Questions in one request are evaluated independently; make a second request only when code needs the first answer to build it. A Choice always picks an option, so pair it with a Noul asking whether any option fits, which the docs say beats an "other" option. | None. |
| 16 | Vercel KB, "Classify, route, and score with Jev". https://vercel.com/kb/guide/typesafe-jev-and-ai-sdk | 2026-09-19, updated 2026-09-22 | Tutorial, runnable TS (AI SDK >= 7.0.105) | `routeTicket`: three questions in one call; assign when department confidence >= 0.6 and selected probability >= 0.7, else human review; missing confidence defaults to review. Vitest with `Experimental_EvaluationMockModelV4`. | Four passing tests. The guide states these test branching only, not accuracy, which needs labeled tickets run through the model. Thresholds called starting points. |
| 17 | DataCamp, "Jev API Tutorial", Tom Farnschläder. https://www.datacamp.com/tutorial/jev-api-tutorial | 2026-09-24 | Tutorial, runnable | Ordered routing policy in plain code; calibrate on 20+ real tickets; run in shadow alongside existing routing; fix questions before thresholds; version questions, criteria and thresholds together and replay the set on any change; pin model version and log it. Failure modes from TypeSafe's Jev 1.13 list: Noul and Choice disagree; negated Nouls need not sum to 1; scores are ranks; injection through state; counting and dates unreliable; literal reading; confident wrong answers. | Example thresholds (0.75, 0.8, 2.0) labeled as not recommendations. |
| 18 | Vercel, "Where does Jev fit in an AI agent loop?". https://vercel.com/i/jev-agent-control | 2026-09-18 | Vendor article | Evidence routing (pick next evidence source); hidden-specialist routing (specialists absent from the parent's tool list); routing decisions recorded inside a step so resumed workflows replay them; placing the router before the parent model when every request must pass through it. | None. |
| 19 | Rajesh Beri's test, reported by Sébastien Dubois. https://notes.dsebastien.net/30+Areas/33+Permanent+notes/33.02+Content/Atomic+Question+Decomposition | Note dated 2026-09-23 | Secondary report of an independent test | Broad question vs atomic questions combined by a fitted logistic regression. | 2,000 phishing emails (1,000 fit, 1,000 held out). Broad: Jev 62.6%, Claude Haiku 4.5 81.3%. Atomic + regression: Jev 95.0%, Haiku 93.2%; Haiku's best single signal alone 94.2%. One dataset, no variance reported; gain mixes decomposition with supervised fitting. Cites Anthony Maio: calibrated judgments do not make a calibrated workflow; measure the combined system. |
| 20 | LangChain, "Building a harness with Jev". https://www.langchain.com/blog/building-a-harness-with-jev | 2026-09-17 | Vendor article | `ModelRouterMiddleware` picks a fast or powerful model from the latest user message for the whole run; `AutoModeMiddleware` blocks risky tool calls before execution. | None of its own. Speed and cost figures (up to 200x faster, 400x cheaper) are TypeSafe's vendor claims. No thresholds stated. |
| 21 | Parcha, AgentRun DSL. https://github.com/Parcha-ai/agentrun | Last commit date not shown; packages `@beta`; Apache-2.0 | Beta library | `judge` node with yes/no/uncertain criteria; support workflow requires "yes" at confidence >= 0.8, allows one agent attempt, then escalates. | None. Correction to the handoff lead: the README read here does not describe a `route` construct, and does not say what the workflow does on `uncertain`. Treat as a pattern example only. |

### Excluded

- SEO and directory pages restating Jev or OWASP material without measurements.
- Commentary posts on auto mode (Backslash, digitalapplied, Medium). Their figures restate #3; #3 and #4 are the citable sources.
- OWASP LLM Top 10 (2025) secondary summaries. The prompt-injection point is better carried by #3, #4 and #17, which test it on routers and gates directly. If a security standard is wanted, read the OWASP primary document first.

## 2. Assessment method for routers

Assembled from the sources; each step cites where it comes from.

**Before shipping**

1. **Fix the decision first.** Write the routes, the action each triggers, and which misroutes are costly, before collecting data. Set pass thresholds before running the eval (#2). Match thresholds to the risk of each action (#14); configure gates per tool (#13).
2. **Build a labeled routing set.** Historical inputs paired with the correct route (#2). Size: 20+ as a floor for a first calibration (#17); 100 in Anthropic's example targets (#2); larger sets are needed for per-route rates, since 52 examples gave a 17% FNR with no interval (#3) while #4 reports a confidence interval. Stratify by route so rare routes appear; include examples that should match no route (#12) and edge cases scored separately (#2). Hold out a test split separate from any data used to fit thresholds or regressions (#19, #6 uses 70/30).
3. **Score per route, not only overall.** Accuracy plus a confusion matrix. For gates, report false positive and false negative rates on separate sets of benign and dangerous actions, and per stage (#3).
4. **Compare against baselines.** Rules in code (the current `classify`); for model routing, Random, Best Single, Oracle and the Zero router (#6, #8). A router that does not beat these is not earning its cost.
5. **Check calibration.** Reliability diagram and ECE; MCE where the worst bin matters (#9). Plot confidence against accuracy on your own data (#14). Report sample counts per bin, because the diagram hides them (#9).
6. **Choose thresholds from the plot.** Use the risk-coverage curve to pick the confidence floor that hits a target error rate, and report coverage at that floor (#10). Below the floor, send to an explicit uncertain route (human review or a stronger model) (#14, #16). Track the uncertain-route rate as a cost (#3: false positives cost a retry).
7. **Measure cost, latency and quality together.** Plot on the cost-quality plane; summarize with APGR (#5) or AIQ (#6); add latency as a third axis (#8). For cascades, measure the judge's error rate, since cascades fail above about 0.2 (#6).
8. **Measure the combined system.** Calibrated individual judgments do not make a calibrated workflow once thresholds and branches combine (#19). Score the end-to-end decision, not each question.
9. **Test adversarial state.** Include inputs whose text argues for its own classification (#17). Structural defenses: keep the gate blind to the agent's reasoning and tool output, and probe inputs for injection (#3). Expect a stress-test workload to report much worse rates than production traffic (#4).
10. **Unit-test the branching separately.** A mock model tests threshold logic only; accuracy needs labeled data through the real model (#16).

**After shipping**

11. **Shadow first.** Run the router alongside the existing routing without changing behavior and compare (#17).
12. **Version and replay.** Version questions, criteria and thresholds together; replay the labeled set on any change; pin and log the model version (#17). Record routing decisions so resumed runs replay them (#18).
13. **Monitor drift and outcome metrics.** Watch for training-serving skew and monitor after launch (#11). Operational signals: rerouting rate, escalation rate, time to assignment, cost per item (#2). For gates, count consecutive and total denials and escalate past a limit (#3).

## 3. Router implementations compared

Criteria drawn from section 2.

| Implementation | Example source | Labeled data needed | Confidence signal | Calibration route | Uncertain route | Cost and latency | Injection exposure | Fit for this tutorial |
|---|---|---|---|---|---|---|---|---|
| Rules in code | Current `classify` (Appendix B) | None to build; needed to score | None | Not applicable | Must be coded as a rule | Free, instant | None from text | Baseline every other router must beat |
| Embedding similarity | semantic-router (#12) | Example utterances per route; labeled set to `fit` thresholds | Similarity score | Per-route thresholds fit to labels; encoder-specific | Built in (`None`) | One embedding call | Low; no instruction following | Good contrast; Python-first library, would need a TS equivalent |
| LLM with structured output | Ticket routing guide (#2) | Few; labeled set to evaluate | None unless asked for; self-reported confidence needs calibration | Plot accuracy vs stated confidence | Add as an output option | One generation call; highest per call | High; reads instructions in state | Natural next step from the stub `Model` |
| Decision model (Jev) | #14 to #17 | Labeled set to choose thresholds; more if fitting a combiner | Probabilities and confidence per question | Vendor aims for calibration; still plot on own data | Noul companion asking whether any option fits (#15); confidence floor (#16) | Vendor-claimed about 100 ms; needs API key | Documented (#17) | Strong fit to atomic flags (`needsPrevious`, `oneArgument`, has subtasks) |
| Trained classifier on features | RouteLLM routers (#5); logistic regression over atomic answers (#19) | Most: training plus held-out sets | Predicted probability | Temperature or Platt scaling (#9) | Threshold on probability (#5) | Cheap at inference; training cost | Depends on features | Shows the supervised gain and its maintenance cost |
| Cascade | FrugalGPT (#7), RouterBench (#6) | Labeled set to train or check the judge | Judge score | Per-stage thresholds | Final model is the fallback | Variable; pays for failed cheap attempts | Judge can be steered | Model-routing unit only |

## 4. Proposed curriculum for Stage 2

**Proposal for Warren to change.** Continues the decomposition tutorial: same `Task` type, `classify`, `dispatch`, the manager's four requests, TypeScript strict, disclosed stub where no real model runs.

**Prerequisites:** decomposition units C1 (`classify`) and C4 (`dispatch`); `Model` type from `stub.ts`.

**Keystone (terminal objective):** replace the hand-set flags with a router that decides them through atomic questions, add an uncertain route, and score it on a labeled set of vendor tasks against the rules baseline, with the confidence floor chosen from the router's own calibration plot.

**Track R: deciding**

- R1. `Decision` type: `{ route, confidence } | { route: "uncertain", reason }`. `dispatch` gains an uncertain runner.
- R2. Rules router: the current `classify` wrapped to return a `Decision` with no confidence. Baseline.
- R3. Atomic router: three independent questions (needs previous output? one argument? has subtasks?) asked in one request, combined in code (#14, #15).
- R4. "Does any route fit?" companion question gating R3's answer (#15).
- R5. LLM structured-output router through the stub, for contrast (#2).

**Track M: measuring**

- M1. Labeled set: 30 to 60 vendor tasks, stratified by pattern, with no-route and edge cases (#2, #12, #17). Proposed size is an assumption to confirm.
- M2. Per-route accuracy and confusion matrix; name the costly misroute (#2, #3).
- M3. Reliability diagram and ECE with bin counts (#9).
- M4. Risk-coverage curve; pick the floor; report coverage and uncertain rate (#10, #14).
- M5. End-to-end score of the composed router, not per question (#19).
- M6. Branch tests with a mock, kept separate from accuracy (#16).

**Track G: other kinds of routing (scope depends on decision 3)**

- G1. Model routing: cheap vs capable model per task, plotted on the cost-quality plane against Best Single, Random and Oracle (#5, #6, #8).
- G2. Gating: proceed, review or block for `dispatch` actions, per-action thresholds, denial and escalation counts (#3, #13).
- G3. Adversarial state: a task whose goal text argues for its own route (#3, #17).
- G4. Shadow run, versioned thresholds, replay on change (#11, #17).

Minimum path to the keystone: R1, R2, R3, M1, M2, M3, M4, M5. R4, R5, M6 and Track G are optional extensions.

## 5. Open questions for Warren

1. **TypeSafe API key** (from the handoff). Without it, R3 runs on a stub and every accuracy and calibration figure in Track M would be produced by a stub, which defeats the measurement units. Alternative: run R3 and R5 against a real Claude model (Haiku) and keep Jev as a documented comparison.
2. **Jev scope** (from the handoff). Proposed: Jev as one implementation in Track R rather than a separate tutorial.
3. **Routing kinds** (from the handoff). Proposed: intent routing as the core (it is what `classify` does), with model routing and gating as Track G.
4. **Who labels the set.** M1 needs 30 to 60 vendor tasks with correct patterns. Options: Warren labels; Claude drafts and Warren reviews; derive from the existing four requests plus generated variants (weaker, since generated tasks may not reflect real requests).
5. **Statistical honesty at small n.** With 30 to 60 items, per-route rates will have wide intervals. Should the tutorial report confidence intervals (as #4 does) and say what n would be needed?
6. **Python sources.** semantic-router, RouteLLM and the Anthropic guide are Python. Port the ideas to TS, or include a short Python contrast?
7. **Cascade unit.** G1 as a cascade needs a quality judge, which is a second router to assess. Include, or keep G1 to a single-decision strong/weak router?
