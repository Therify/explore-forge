# Handoff: research, then teach routing

Date: 2026-12-07. Learner and owner: Warren Sadler.

## What the next sessions are for

Two stages, run in order. Stage 2 does not start until Warren has reviewed Stage 1's findings.

1. **Research.** Find reputable tutorials on routing model calls, and the accepted methods for assessing a model or classifier used as a router. Record the findings in the project.
2. **Teach.** Build a compositional tutorial that teaches routing, as a follow-on to the Agentic Task Decomposition tutorial.

## Opening prompt for the new chat

> Read `handoffs/routing-tutorial-handoff-2026-12-07.md` in the Forge project and run Stage 1. Write findings to `reference/routing-prior-art-findings.md`, then stop and summarize them for me before any tutorial work.

## Background: where this comes from

- Published tutorial: **Agentic Task Decomposition**, artifact `c6a98e54-bd75-4743-959d-3b0983c2e8cc`, https://claude.ai/artifact/RXqYS8LAUp5vuDuPgisG7M. Thirteen TypeScript units on three tracks (procedural composition; prompt and skill composition; choosing the decomposition), built from the task decomposition page at claudearchitectcertification.com and Anthropic's "Building effective agents".
- Routing was left out of that tutorial on purpose: the source page does not cover it.
- The tutorial already contains a hand-built router. Unit C1 (`classify`) reads hand-set flags on each task (`needsPrevious`, `oneArgument`, missing `subtasks`) and C4 (`dispatch`) sends each task to a runner through a `Record<Pattern, Step>` table. The routing tutorial's natural starting point: the flags were set by hand; now something must decide them, and that decision must be measured.
- The working files (lesson JSON, exercises, `stub.ts`, `harness.ts`) lived in a session workspace and do not carry over. The appendix holds the two files a follow-on needs.

## Stage 1: research brief

### Questions to answer

1. What kinds of routing are in use, and which tutorials teach each well?
   - Intent or task routing to a specialist, tool, prompt or subagent (Anthropic's "routing" workflow).
   - Model routing by difficulty and cost (cheap model first, capable model when needed; cascades).
   - Gating: routing to "proceed", "human review" or "block" (tool-call approval, uncertain fallbacks).
2. How is a router assessed before and after it ships?
   - Labeled routing sets: size, sourcing, stratification by route.
   - Per-route accuracy and the confusion matrix; which misroutes are costly.
   - Calibration: reliability diagrams, expected calibration error, threshold selection from a confidence-versus-accuracy plot.
   - Thresholds set per action by risk; the explicit "uncertain" route and its rate.
   - Cost, latency and quality together (the cost-quality frontier used in model-routing work).
   - Shadow evaluation, drift monitoring, and calibration of the combined system rather than each judgment alone.
   - Adversarial input: state text that argues for its own classification.
3. Which router implementations should a tutorial compare? Rules in code, embedding similarity, an LLM with structured output, a decision model (Jev), a trained classifier on features.

### Starting leads (verify each; none was read for routing specifically except where noted)

- Anthropic, "Building effective agents": defines routing as a workflow pattern. Primary source; read first.
- Model-routing research and benchmarks commonly cited for cost-quality assessment, such as RouteLLM (LMSYS) and RouterBench. Not read in the prior session; confirm what they measure before citing.
- Jev sources read on 2026-12-07 (TypeSafe's decision model, released 15 Sept 2026). Strong precedent for routing and its assessment:
  - TypeSafe, "How to build with System One": https://docs.typesafe.ai/concepts/how-to-build-with-system-one (code owns control flow; atomic questions; thresholds chosen by plotting confidence against accuracy; example 0.8 auto-route and 0.4 to 0.6 escalation band).
  - TypeSafe primitives: https://docs.typesafe.ai/primitives (questions in one request are independent; a second request only when code needs the first answer; pair a Choice with a Noul asking whether any option fits).
  - Vercel, "Where does Jev fit in an AI agent loop?": https://vercel.com/i/jev-agent-control (evidence routing, hidden-specialist routing in eve with replayed decisions, routing placement before the parent model).
  - Vercel KB, "Classify, route, and score with Jev": https://vercel.com/kb/guide/typesafe-jev-and-ai-sdk (route only when department confidence at least 0.6 and selected probability at least 0.7, otherwise human review; Vitest tests with a mock evaluation model that test thresholds, not fit to data).
  - DataCamp, "Jev API Tutorial": https://www.datacamp.com/tutorial/jev-api-tutorial (routing policy in plain code; thresholds 0.75 and 0.8 as examples to calibrate on 20 or more real tickets; documented failure modes: Noul and Choice disagree, negations do not sum to 1, counting and dates fail, prompt injection through state, confident wrong answers).
  - LangChain, "Building a harness with Jev": https://www.langchain.com/blog/building-a-harness-with-jev (ModelRouterMiddleware for model routing; AutoModeMiddleware blocks risky tool calls; speed and cost figures are vendor claims with no independent data).
  - Parcha AgentRun DSL: https://github.com/Parcha-ai/agentrun (`route` with an explicit uncertain fallback; `judge` at confidence 0.8; zero agent calls for routine cases). Beta.
  - dsebastien, "Atomic Question Decomposition": https://notes.dsebastien.net/30+Areas/33+Permanent+notes/33.02+Content/Atomic+Question+Decomposition (Rajesh Beri's 2,000-email comparison: one broad question 62.6% Jev, 81.3% Claude Haiku 4.5; five atomic questions plus logistic regression 95.0% and 93.2%; the gain needs labeled data and a maintained regression).

### What counts as reputable

- Keep: model-provider and framework documentation, papers with released code or data, tutorials with runnable code and pinned versions, write-ups that report their own measurements.
- Mark as vendor claims: speed, cost and accuracy figures from the company selling the model.
- Exclude: directory and SEO pages that restate other pages without measurements (several surfaced for "Jev" searches).
- Record each source's date and what it measured.

### Stage 1 deliverable

`reference/routing-prior-art-findings.md` in the Forge project, with:

1. A ranked source list: title, URL, date, kind (primary, tutorial, research, vendor), what it teaches, what it measured.
2. An assessment method for routers, assembled from the sources, each step cited.
3. A comparison of router implementations on the same criteria.
4. A proposed curriculum for Stage 2 (units, prerequisites, keystone), marked as a proposal for Warren to change.
5. Open questions for Warren.

Then stop and summarize for Warren. Do not start Stage 2.

## Stage 2: tutorial brief

- Use the `anthropic-skills:compositional-tutorial` skill. Deliver one HTML page as an artifact.
- Follow the conventions of the decomposition tutorial: TypeScript, `tsx` 4.23.12, TypeScript 7.0.2 strict, Node 22; every exercise run and every output taken from a run; contrast checks; versions and date in the page's meta line; a disclosed stub where a model is not called for real.
- Continue the running example: the manager's four requests, the `Task` type, `classify` and `dispatch` from the appendix. Plausible terminal objective, to confirm with Warren: replace the hand-set flags with a router that decides them, give it an uncertain route, and assess it on a labeled set with a threshold chosen from its own calibration plot.
- If routing uses a real decision model or LLM, pin the model version and run the exercises against it. A mock may test threshold logic only, and the page must say so.

## Open decisions for Warren

1. TypeSafe API key: available for real Jev runs, or use the AI SDK mock evaluator with outputs labeled as not real? (Asked on 2026-12-07; unanswered.)
2. Scope: does the routing tutorial absorb the proposed Jev follow-on (Jev as one router implementation among several), or stay separate?
3. Which routing kinds the tutorial covers: intent routing, model routing, gating, or all three.

## Working preferences

- No em dashes. No editorializing or stage directions in deliverables.
- Research from established patterns and real systems; read primary sources before teaching from them.
- Short replies; pros and cons lists when comparing options.

## Appendix A: stub.ts (from the decomposition tutorial)

```ts
export type Model = (prompt: string) => Promise<string>;

export const PROPOSALS = [
  "Acme: 42000 USD, risk low",
  "Birch: 39000 EUR, risk medium",
  "Corva: 51000 USD, risk low",
  "Dunmore: 36000 USD, risk high",
  "Eastgate: 40500 USD, risk low",
] as const;
// The full stub answers <summarize currency="...">, <recommend>, <cost|timing|location site="...">,
// <decide site="...">, <plan> and <research> prompts deterministically with a 100 ms delay.
// It is reproduced in full on the published tutorial page (Setup section).
```

## Appendix B: the router already in harness.ts

```ts
type Task = { goal: string; subtasks?: readonly string[]; needsPrevious?: boolean; oneArgument?: boolean };
type Pattern = "whole" | "chain" | "parallel" | "orchestrate";

const classify = (task: Task): Pattern => {
  if (task.oneArgument) return "whole";
  if (task.subtasks === undefined) return "orchestrate";
  return task.needsPrevious ? "chain" : "parallel";
};

const runners: Record<Pattern, Step<Task, unknown>> = {
  parallel: (task) => summarizeAll(task.subtasks!),
  chain: (task) => chain(summarizeAll, useSkill(model, recommend))(task.subtasks!),
  whole: () => useSkill(model, decide)(FACTS),
  orchestrate: (task) => orchestrate(model, useSkill(model, research))(task.goal),
};

const dispatch: Step<Task, unknown> = async (task) => runners[classify(task)](task);
```

The full `harness.ts` is on the published page (Goal section, collapsed, and Recompose with unit labels).
