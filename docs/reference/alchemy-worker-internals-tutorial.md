# Alchemy Effect Workers, from the inside: a compositional tutorial

Verified against `@alchemy.run/cloudflare@2.0.0-beta.88`, `alchemy@2.0.0-beta.88` and `effect@4.2.1` on 2026-12-06. Every exercise below runs; `npm test` in the companion project executes all of them plus a typecheck.

## Terminal objective

Write this program from a blank file, explain every line, and build the machinery under it yourself on Effect:

```ts
export const Uploads = Cloudflare.R2.Bucket("Uploads");

export default Cloudflare.Worker(
  "Api",
  { main: import.meta.url },
  Effect.gen(function* () {
    const bucket = yield* Cloudflare.R2.ReadWriteBucket(Uploads);
    return {
      fetch: Effect.gen(function* () {
        const obj = yield* bucket.get("hello.txt");
        return obj
          ? HttpServerResponse.text(yield* obj.text())
          : HttpServerResponse.text("Not found", { status: 404 });
      }),
    };
  }).pipe(Effect.provide(Cloudflare.R2.ReadWriteBucketBinding)),
);
```

## Part 1. What happens under the hood

### The one fact everything else follows from

This file is executed twice, in two different places.

1. **Plan/deploy run.** `alchemy deploy` executes the `.ts` file directly with Bun or Node. `globalThis.__ALCHEMY_RUNTIME__` is `undefined`. The program's job here is to *describe* infrastructure: which resources exist, and what each Worker needs injected into its `env`.
2. **Runtime run.** `main: import.meta.url` tells Alchemy to bundle *this same file* as the Worker script. The bundler (rolldown) substitutes `globalThis.__ALCHEMY_RUNTIME__` with `true` (`alchemy/src/Bundle/Bundle.ts`, `ALCHEMY_DEFINE`), so every `if (!globalThis.__ALCHEMY_RUNTIME__)` branch becomes `if (!true)` and is removed from the shipped code. In workerd, the program's job is to *serve requests* using the `env` Cloudflare injected.

Every line of the example is written so it means something sensible in both runs.

### Line by line

**`Cloudflare.R2.Bucket("Uploads")`** (`cloudflare/src/R2/Bucket.ts`, `alchemy/src/Resource.ts`)

`Bucket` is `Resource<Bucket>("Cloudflare.R2.Bucket")`. Calling it returns an **Effect**, not a bucket. Nothing is registered at import time. When the Effect runs inside a stack, it:

- reads `StackContext` and computes a fully qualified name from the current namespace and the logical id `"Uploads"`;
- registers the resource in `stack.resources[fqn]`, idempotently (yielding it twice returns the same object; yielding the same id with a different type dies with `DuplicateLogicalIdError`);
- returns a `Proxy`. Known keys (`Type`, `LogicalId`, `bind`, …) are real; any other property, such as `bucket.bucketName`, returns an `Output.PropExpr`: a deferred reference to an attribute that only exists after the bucket is created.

Exporting `Uploads` lets other Workers bind the same declaration.

**`Cloudflare.Worker("Api", { main: import.meta.url }, init)`** (`cloudflare/src/Workers/Worker.ts`, `alchemy/src/Platform.ts`)

`Worker` is built by `Platform(WorkerTypeId, hooks)`. Its `make(props, impl)` builds a Layer that:

- normalizes props (`transformProps` rewrites an absolute `main` to a cwd-relative path so state stays portable);
- registers the Worker resource, then runs the `onCreate` hook (deploy-only; skipped at runtime);
- creates a `WorkerRuntimeContext` for this Worker id;
- runs your `init` Effect with `Scope`, `Platform`, `RuntimeContext` and the host Worker in context, plus a `ConfigProvider` interceptor that, during plan, turns `Config` reads into Worker env entries. During plan, `WorkerEnvironment` is provided as `{}` (`planServices`).

**`yield* Cloudflare.R2.ReadWriteBucket(Uploads)`** (`cloudflare/src/R2/ReadWriteBucket.ts`, `alchemy/src/Binding.ts`)

`ReadWriteBucket` is a `Binding.Service`: one value that is simultaneously a `Context` tag (usable in `Layer.effect` and `Effect.provide`) and a callable. Calling it:

- resolves every argument that is an Effect (this is why you can pass the *declaration* `Uploads` rather than a bucket value);
- looks up the tag's implementation, `(bucket) => Effect<ReadWriteBucketClient>`, and calls it;
- at plan time records the acquisition (`binding: "Cloudflare.R2.ReadWriteBucket"`, `targets: ["Cloudflare.R2.Bucket(Uploads)"]`) in the capability graph; at runtime wraps the client in `guardClient` so it can only touch what the plan listed.

The tag has no default implementation. That is why `init` ends with `.pipe(Effect.provide(Cloudflare.R2.ReadWriteBucketBinding))`. Remove it and the Worker no longer typechecks, because `ReadWriteBucket` stays in the requirements.

**`Cloudflare.R2.ReadWriteBucketBinding`** (`cloudflare/src/R2/ReadWriteBucketBinding.ts`, `BucketBinding.ts`)

```ts
export const ReadWriteBucketBinding = Layer.effect(
  ReadWriteBucket,
  Effect.suspend(() => makeBucketBinding({ makeClient: makeReadWrite })),
);
```

`makeBucketBinding` yields `WorkerEnvironment` and the host `Worker`, and returns the implementation function. For each bucket:

- **plan only:** `host.bind\`${bucket}\`({ bindings: [{ type: "r2_bucket", name: bucket.LogicalId, bucketName: bucket.bucketName, jurisdiction }] })`. This pushes a wire binding onto `stack.bindings` for the Worker. Note `bucketName` is still an `Output`; note `name` is the logical id, so the env key at runtime is `env.Uploads`.
- **both phases:** return a client built from `makeHelpers(env, bucket)`, where `raw = Effect.sync(() => env[bucket.LogicalId])` and every call goes through `Effect.tryPromise` with `fromRuntimeError`, which turns workerd's thrown `Error("… (10001)")` into a typed `R2Error` with `code: 10001`.

The same tag has other implementations: `ReadWriteBucketHttp` (the R2 HTTP API, authorized by a scoped account API token it creates, for use outside a Worker) and `ReadWriteBucketLocal` (dev emulation). Swapping the Layer swaps the transport; the handler code does not change.

**`return { fetch: Effect.gen(...) }`** (`alchemy/src/Platform.ts`, `alchemy/src/Workers/Workerd/WorkerRuntimeContext.ts`)

Platform takes the returned shape and calls `runtimeContext.serve(shape.fetch, { shape })`. `serve` registers a request listener. When the runtime asks for the module's exports, the context builds `default: { fetch, queue, scheduled, … }`, each a dispatcher that wraps workerd's `(request, env, ctx)` into a `WorkerEvent` and runs the matching listener Effect. Any other method on the shape becomes an RPC method on the deployed entrypoint.

**`bucket.get("hello.txt")` and `obj.text()`**

`get` returns `Effect<ObjectBody | null, R2Error>`. `ObjectBody` wraps workerd's `R2ObjectBody`: `text`, `json`, `bytes`, `arrayBuffer` are Effects, and `body` is an Effect `Stream`.

### The deploy, end to end

1. **Plan.** The program runs with plan services. Result: resources `{ Api: Worker, Uploads: R2.Bucket }`, bindings `{ Api: [r2_bucket Uploads, bucketName: Output] }`.
2. **Order.** The Worker's binding holds an `Output` from the bucket, so the bucket is created first.
3. **Create bucket.** The R2 provider creates it; its physical `bucketName` goes into state.
4. **Bundle and upload Worker.** The Output resolves to the real name; the script is bundled with the runtime flag folded to `true` and uploaded with an `r2_bucket` binding named `Uploads` that points at the physical bucket.
5. **First request.** workerd builds `env.Uploads` as an `R2Bucket`. The init Effect runs once per isolate, this time with the real `env`, registering no bindings. Then each request runs the `fetch` Effect.

## Part 2. Build it yourself

### Epitome

`src/units/u0-epitome.ts` is the whole idea in plain TypeScript: a global registry, a `Bucket` that pushes into it, a `Worker` that calls `init` with a `bindBucket` callback, a module-level `IS_RUNTIME` flag, and a `fetch(env)` handler. It runs and passes its check.

Its shortcomings, each fixed by a unit below:

| # | Shortcoming of the epitome | Failure you hit | Fixed by |
|---|---|---|---|
| S1 | One global, mutable registry | Two plans in one process (tests, multiple stacks) accumulate into each other | Unit 1 |
| S2 | `bucketName: "uploads"` is hardcoded at plan time | The real name is assigned by the provider; the Worker binds a bucket that does not exist | Unit 2 |
| S3 | `await env[id].get(k)` throws untyped | R2 error `10001` or a missing binding crashes the handler; the type says nothing can fail | Unit 3 |
| S4 | `bindBucket` is hard-wired to `env` | No way to run the same handler against an in-memory bucket, an HTTP client, or an emulator | Unit 4 |
| S5 | `bindBucket` closes over the Worker id by hand | A shared helper that binds a bucket cannot know which Worker it is binding for | Unit 5 |
| S6 | `IS_RUNTIME` is checked inline and mutated globally | Plan-only side effects run in production; forgetting the check registers bindings per request | Unit 6 |
| S7 | `fetch(env)` is not workerd's `fetch(request, env, ctx)` | The platform cannot call it; init would rerun per request | Unit 7 |
| S8 | No deploy step | Nothing orders creation or turns the manifest into real bindings | Unit 8 |

### Prerequisite graph

```
Track A (describe)        Track B (use)              Track C (wire)
U1 Stack                  U3 Promise → Effect        U4 Capability tag + Layer
U2 Output                                            U5 Host scoping
                                                     U6 Phase branch  (uses U4, U5)
                                                     U7 Platform fetch export
        \_____________________ | ______________________/
                     U8 Apply (uses U1, U2)
                     Recompose (all)
```

U1, U2, U3 and U4 have no prerequisites and can be learned in any order. U6 needs the ideas of U4 and U5. Everything meets in the recomposition.

---

### Unit 1. Declare resources into a Stack service

- **Why:** S1. With a module-level registry, two `plan()` calls in one test file see each other's resources.
- **Concrete first:** pass an explicit `registry` object into `Bucket(registry, id)`. It works, and every function signature grows a parameter.
- **Build:** make the registry a service the Effect *requires*, so it is supplied by whoever runs the program.

```ts
class Stack extends Context.Service<Stack, { readonly resources: Map<string, { type: string; id: string }> }>()("u1/Stack") {}
const StackLive = Layer.effect(Stack, Effect.sync(() => ({ resources: new Map() })))

const Bucket = (id: string) =>
  Effect.gen(function* () {
    const stack = yield* Stack
    if (!stack.resources.has(id)) stack.resources.set(id, { type: "R2.Bucket", id })
    return { type: "R2.Bucket" as const, id }
  })

const Uploads = Bucket("Uploads") // a description; nothing registered yet
```

- **Check:** `src/units/u1-stack.ts`. Yielding `Uploads` twice registers one resource; two runs with two `StackLive` builds each see exactly `["Uploads"]`.
- **Composes into:** `export const Uploads = Mini.Bucket("Uploads")`. Replaces the epitome's global `registry` and `Bucket`. Alchemy's equivalent: `StackContext` and `Resource(...)`.

### Unit 2. Defer a value until deploy

- **Why:** S2. At plan time the bucket does not exist, so its physical name is unknown. Hardcoding it binds the Worker to the wrong bucket.
- **Concrete first:** store a function `(state) => state.Uploads.bucketName` instead of a string.
- **Build:** give that function a tag so the deployer can find and resolve it inside any record.

```ts
interface Output<A> { readonly _tag: "Output"; readonly resolve: (state: State) => A }
const attr = (id: string, key: string): Output<string> => ({
  _tag: "Output",
  resolve: (state) => {
    const value = state[id]?.[key]
    if (value === undefined) throw new Error(`${id}.${key} is not in state yet`)
    return value
  },
})
```

- **Check:** `src/units/u2-output.ts`. Resolving against empty state throws; against `{ Uploads: { bucketName: "uploads-prod-7f3a" } }` returns that name.
- **Composes into:** the `bucketName` field of `Bucket` and of the wire binding. Replaces the epitome's `bucketName: "uploads"`. Alchemy's equivalent: `Output`, produced by the resource `Proxy` for unknown keys.

### Unit 3. Wrap a Promise API as a typed Effect

- **Why:** S3. `env.Uploads.get()` rejects with a plain `Error` whose message ends in an R2 code, and `env.Uploads` is `undefined` if the binding was never declared. Both crash the request with no type-level warning.
- **Concrete first:** `try { await raw.get(k) } catch (e) { return { error: e } }` at every call site.
- **Build:** one `attempt` helper; read the raw binding lazily so a missing one fails inside the Effect.

```ts
class R2Error extends Data.TaggedError("R2Error")<{ readonly message: string; readonly cause: unknown }> {}
const attempt = <A>(f: () => Promise<A>) =>
  Effect.tryPromise({ try: f, catch: (cause) => new R2Error({ message: String(cause), cause }) })

const makeRead = (resolve: () => RawBucket) => ({
  get: (key: string) =>
    attempt(() => resolve().get(key)).pipe(
      Effect.map((o) => (o === null ? null : { text: () => attempt(() => o.text()) })),
    ),
})
```

- **Check:** `src/units/u3-client.ts`. A working bucket yields `"hi"`; a rejecting bucket and an unbound one both fail with `_tag === "R2Error"`.
- **Composes into:** `bucket.get("hello.txt")` and `obj.text()` in the handler. Replaces the epitome's `await bucket(env).get(...)`. Alchemy's equivalent: `makeHelpers` and `fromRuntimeError` in `BucketBinding.ts`.

### Unit 4. Declare a capability as a tag, implement it as a Layer

- **Why:** S4. The handler should say "I need read-write access to a bucket", not "I read `env[id]`". Otherwise it cannot run against an in-memory bucket in a test.
- **Concrete first:** pass a `getClient(bucket)` function into the handler factory.
- **Build:** make that function a service. The tag is the *what*; each Layer is a *how*.

```ts
class ReadWriteBucket extends Context.Service<ReadWriteBucket, (bucket: Bucket) => Effect.Effect<Client>>()("u4/ReadWriteBucket") {}

const InMemory = Layer.succeed(ReadWriteBucket, (bucket) =>
  Effect.succeed({ get: (key) => Effect.succeed(key === "hello.txt" ? `from ${bucket.id}` : null) }),
)

const handler = Effect.gen(function* () {
  const bind = yield* ReadWriteBucket
  const client = yield* bind({ id: "Uploads" })
  return yield* client.get("hello.txt")
})
```

- **Check:** `src/units/u4-capability.ts` returns `"from Uploads"`. Negative check (verified): delete `Effect.provide(InMemory)` and `tsc` rejects the program because `ReadWriteBucket` is still required.
- **Composes into:** `Mini.ReadWriteBucket(Uploads)` and the `.pipe(Effect.provide(Mini.ReadWriteBucketBinding))` line. Replaces the epitome's `bindBucket` callback. Alchemy fuses tag and callable into one value (`Binding.Service`, via `taggedFunction`); the mini version exports a small `ReadWriteBucket(bucket)` function that resolves the bucket declaration and calls the tag, which gives the same call site.

### Unit 5. Scope bindings to the Worker running init

- **Why:** S5. A helper that binds a bucket has no Worker id. Passing it by hand through every layer of helpers breaks as soon as two Workers share code.
- **Concrete first:** `bindBucket(workerId, bucket)`.
- **Build:** the Worker provides a `Host` service to its own init; anything inside init attaches to whichever host is current.

```ts
class Host extends Context.Service<Host, { readonly id: string; readonly bind: (name: string) => Effect.Effect<void> }>()("u5/Host") {}

const Worker = <A, E, R>(id: string, init: Effect.Effect<A, E, R>) =>
  init.pipe(Effect.provideService(Host, {
    id,
    bind: (name) => Effect.sync(() => void bindings.set(id, [...(bindings.get(id) ?? []), name])),
  }))
```

- **Check:** `src/units/u5-host.ts`. The same `useBucket("Uploads")` helper, used by `Api` and `Jobs`, records `{ Api: ["Uploads"], Jobs: ["Uploads"] }`.
- **Composes into:** `Mini.Worker("Api", { main: import.meta.url }, init)`. Replaces the epitome's `Worker` closing over `id`. Alchemy's equivalent: `const host = yield* Worker` inside `makeBucketBinding`, and `host.bind\`${bucket}\`(...)`.

### Unit 6. Branch on phase: record at plan, read env at runtime

- **Why:** S6. Binding registration must happen during plan and never in production; reading `env` must work in production and be harmless during plan.
- **Concrete first:** `if (!IS_RUNTIME) record(...)` inside `bindBucket`, with a mutable global.
- **Build:** make the phase and the env services, and branch once, exhaustively, in the binding Layer.

```ts
class Phase extends Context.Service<Phase, "plan" | "runtime">()("u6/Phase") {}
class WorkerEnv extends Context.Service<WorkerEnv, Readonly<Record<string, unknown>>>()("u6/WorkerEnv") {}

const ReadBucketBinding = Layer.effect(ReadBucket, Effect.gen(function* () {
  const phase = yield* Phase
  const host = yield* Host
  const env = yield* WorkerEnv
  return (id) => Effect.gen(function* () {
    yield* Match.value(phase).pipe(
      Match.when("plan", () => host.bind({ type: "r2_bucket", name: id })),
      Match.when("runtime", () => Effect.void),
      Match.exhaustive,
    )
    return () => env[id]
  })
}))
```

- **Check:** `src/units/u6-phase.ts`. Plan run records one binding and reads `undefined` from the empty env; runtime run records nothing and reads the injected value.
- **Composes into:** `Mini.ReadWriteBucketBinding`. Replaces the epitome's `IS_RUNTIME`. Alchemy decides the phase at bundle time instead (`globalThis.__ALCHEMY_RUNTIME__` folded to `true`), which also deletes the plan branch from the shipped bundle; a `Phase` service cannot do that. That is the trade the mini version makes for testability without a bundler.

### Unit 7. Adapt the handler to the platform's fetch export

- **Why:** S7. workerd calls `default.fetch(request, env, ctx)` and expects a `Response`. Running init per request would rebuild every client on every call.
- **Concrete first:** `export default { fetch: (req, env) => runInit(env).then(s => s.fetch()) }`.
- **Build:** memoize init per isolate; run the `fetch` Effect per request and convert with `HttpServerResponse.toWeb`.

```ts
const toExportedHandler = <E>(w: Effect.Effect<Shape, E, WorkerEnv>) => {
  let shape: Promise<Shape> | undefined
  return {
    fetch: async (_req: Request, env: Record<string, string>) => {
      shape ??= Effect.runPromise(w.pipe(Effect.provideService(WorkerEnv, env)))
      const { fetch } = await shape
      return Effect.runPromise(fetch.pipe(Effect.map((r) => HttpServerResponse.toWeb(r))))
    },
  }
}
```

- **Check:** `src/units/u7-serve.ts`. Two requests return `"hello"` and `200`; init ran once.
- **Composes into:** `Mini.toExportedHandler(Api)`, the object workerd receives. Replaces the epitome's `Api.fetch(env)`. Alchemy's equivalent: `runtimeContext.serve` and the `exports.default` dispatchers in `WorkerRuntimeContext.ts`, which also provide the per-event `HttpServerRequest`, `ExecutionContext` and a per-event scope.

### Unit 8. Apply the plan in dependency order

- **Why:** S8. Plan order is the order things were yielded, and the Worker is declared *before* its bucket (init declares the bucket while running). Creating in plan order uploads a Worker whose binding points at a bucket that does not exist yet.
- **Concrete first:** create all buckets, then all Workers. It works until a Worker binds another Worker.
- **Build:** derive edges from bindings, topologically sort, resolve Outputs against the state built so far.

```ts
const order = (m: Manifest) => {
  const out: Array<Declared> = []
  const visit = (id: string, path: ReadonlyArray<string>) => {
    if (out.some((r) => r.id === id)) return
    if (path.includes(id)) throw new Error(`cycle: ${[...path, id].join(" -> ")}`)
    for (const b of m.bindings[id] ?? []) visit(b.name, [...path, id])
    out.push(m.resources.find((r) => r.id === id)!)
  }
  m.resources.forEach((r) => visit(r.id, []))
  return out
}
```

- **Check:** `src/units/u8-apply.ts`. Order is `["Uploads", "Api"]`; the Worker upload carries `bucketName: "uploads-dev"`.
- **Composes into:** `Mini.apply(manifest, cloud)` and `Mini.envFor(cloud, "Api")` in `e2e.ts`. Replaces nothing in the epitome (it had no deploy). Alchemy's equivalent: the planner and `Apply.ts`, which diff against persisted state and call each resource's provider.

---

## Recompose

`src/mini/` holds the assembled library (each module is the build code of one unit, typed to work together). Replace the epitome one part at a time, running `npm run e2e` after each step from step 4 onward:

1. Global `registry` + `Bucket` → `Stack`, `StackLive`, `declare`, `Bucket` (Unit 1).
2. Hardcoded `bucketName` → `attr(id, "bucketName")` on `Bucket` (Unit 2).
3. Raw `env[id].get` → `makeRead` / `makeReadWrite` returning `R2Error` failures (Unit 3).
4. `bindBucket` callback → `ReadWriteBucketTag` + `ReadWriteBucket(bucket)` + `.pipe(Effect.provide(...))` (Unit 4).
5. Worker closing over `id` → `Worker(id, props, init)` providing `Host` (Unit 5).
6. `IS_RUNTIME` → `Phase`, `WorkerEnv`, `ReadWriteBucketBinding` (Unit 6).
7. `Api.fetch(env)` → `toExportedHandler(Api)` (Unit 7).
8. No deploy → `plan`, `apply`, `envFor` (Unit 8).

The result, `src/app.ts`, has the shape of the original:

```ts
export const Uploads = Mini.Bucket("Uploads")

export default Mini.Worker(
  "Api",
  { main: import.meta.url },
  Effect.gen(function* () {
    const bucket = yield* Mini.ReadWriteBucket(Uploads)
    return {
      fetch: Effect.gen(function* () {
        const obj = yield* bucket.get("hello.txt")
        return obj
          ? HttpServerResponse.text(yield* obj.text())
          : HttpServerResponse.text("Not found", { status: 404 })
      }),
    }
  }).pipe(Effect.provide(Mini.ReadWriteBucketBinding)),
)
```

`src/e2e.ts` runs both phases against an in-memory cloud. Observed output:

```
plan:  resources [Api (Worker, main: file:///…/app.ts), Uploads (R2.Bucket)]
       bindings  { Api: [{ type: "r2_bucket", name: "Uploads", bucketName: <Output> }] }
state: { Uploads: { bucketName: "uploads-dev" }, Api: { scriptName: "api-dev" } }
       Api bindings [{ type: "r2_bucket", name: "Uploads", bucketName: "uploads-dev" }]
runtime: 404, then 200 "hello from R2" after hello.txt is written
```

Verified negative check: delete `.pipe(Effect.provide(Mini.ReadWriteBucketBinding))` from `app.ts` and `tsc` rejects `Mini.plan(Api)` with `Type 'ReadWriteBucketTag' is not assignable to type 'Phase | Stack | WorkerEnv'`.

### What the mini version leaves out

Bundling and dead-code elimination of plan branches; persisted state and diffs (update, replace, delete); the capability graph and runtime client guard; RPC methods on the shape; per-event `HttpServerRequest`; the `ConfigProvider` interceptor that turns `Config` reads into env entries; the `Proxy` that makes any resource property an Output. Each is a separate unit you could add on the same pattern.

## Transfer

**Problem.** One `Uploads` bucket, two Workers. `Uploader` may only write; `Reader` may only read. `Uploader.fetch` stores `hello.txt` and returns `201`; `Reader.fetch` behaves like `Api`. Plan both in one program, apply once, and show that `Reader` sees what `Uploader` wrote.

**Constraints.** Use the same components in a new arrangement: one declaration bound by two hosts (Units 1, 5), two narrower capability tags with their own Layers (Units 4, 6), one dependency graph with two edges into the bucket (Unit 8). Make `bucket.put` on the reader a compile error.

**Acceptance.** `npm run transfer` prints `transfer ok`, the manifest holds exactly three resources (`Reader`, `Uploader`, `Uploads`), and the file compiles with a `// @ts-expect-error` above `bucket.put` in `Reader`.

A reference solution is in `src/transfer.ts`; `ReadBucket`, `WriteBucket` and their Layers are in `src/mini/Capabilities.ts`. This is the same split Alchemy ships as `Cloudflare.R2.ReadBucket`, `WriteBucket` and `ReadWriteBucket`.

## Source map

| Concept | Alchemy source (beta.88) | Mini |
|---|---|---|
| Runtime phase flag | `alchemy/src/Bundle/Bundle.ts` (`ALCHEMY_DEFINE`) | `mini/Runtime.ts` (`Phase`) |
| Resource declaration | `alchemy/src/Resource.ts` | `mini/Stack.ts`, `mini/Bucket.ts` |
| Deferred attributes | `alchemy/src/Output.ts` | `mini/Output.ts` |
| Capability tag + callable | `alchemy/src/Binding.ts` (`Binding.Service`) | `mini/Capabilities.ts` |
| R2 binding implementation | `cloudflare/src/R2/BucketBinding.ts`, `ReadWriteBucketBinding.ts` | `mini/Capabilities.ts` (`bucketBinding`) |
| R2 client wrappers | `cloudflare/src/R2/BucketBinding.ts` (`makeHelpers`) | `mini/R2Client.ts` |
| Worker resource + init | `cloudflare/src/Workers/Worker.ts`, `alchemy/src/Platform.ts` | `mini/Worker.ts` |
| workerd export bridge | `alchemy/src/Workers/Workerd/WorkerRuntimeContext.ts` | `mini/Serve.ts` |
| Plan / apply | `alchemy/src/Plan.ts`, `Apply.ts` | `mini/Plan.ts`, `mini/Apply.ts` |
