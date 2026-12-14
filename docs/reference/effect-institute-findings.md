# effect.institute: format findings

Source: `kitlangton/effect-institute` at `4826cce` (2026-11-27). MIT.

## Stack

- Effect `4.1.7`, `@effect/atom-react`, TanStack Start, React 19, Vite 8, Cloudflare Worker serving static files.
- Shiki for highlighting, PixiJS and Tone.js for demos and sound, motion for animation.
- TypeScript `7.0.2`, typechecked with `effect-tsgo`. Bun. Biome. Vitest.

## Lesson format

- `content/<chapter>/<section>.ts`, one file per section; `content/<chapter>/index.ts` lists sections and groups. `draft: true` hides a chapter from the published build.
- A section is a Markdown `transcript` plus either `code` or `component`.
- `code.animation`: a tree of `stack`, `line(id, content)`, `slot(name, values)`, `slot.optional`. Lines keep stable ids; slots are choice points the renderer morphs between.
- `code.flow`: steps keyed to spoken words, `on("word").slots({...}).focus(...).cursor(...)`, with `nth` and `after` for repeated words.
- `component`: a React demo from `src/components/narrated/`, registered in `componentRegistry.ts`, driven by `on("word").state({...})`.
- Reference docs: `docs/animation-dsl.md`, `docs/animation-flow.md`, `docs/animation-patterns.md`.

## Narration

- Every published section needs `assets/audio/<chapter>/<section>.webm` and `public/content/<chapter>/<section>.timings.json`.
- Three sources: record in the browser (ffmpeg), generate with ElevenLabs, or import a file. Alignment of word timings needs an ElevenLabs key; without one, timings are estimated.
- `bun narrate words | steps | build | doctor` verify a section from the CLI.

## Exercises and checks

- None. No editor, no code execution, no type checking of learner code, no graded exercises. "Semi-interactive" means narrated code animation plus step-driven demo components.
- Progress and hotkeys are stored in `localStorage` (`ProgressService`).

## Bearing on the kit tutorial

- The animation DSL and narration pipeline can carry each lesson's explanation (shape steps 1 and 2).
- Exercises with failing type tests and vitest specs (shape steps 3 and 4) have no counterpart and would be built separately.
