# Findings: Effect Logger, Effect OTLP export, and LogLayer

- Date: 2026-12-06
- Feeds: ADR 0006 decision 8 (logging contract and router)
- Sources: Effect v4 `Logger` API page (effect v4.2.0); Effect-TS/effect-smol `packages/effect/src/Logger.ts` (stored copy retrieved 2026-10-09); Effect v4 `unstable/observability` pages (`Otlp`, `OtlpLogger`, `OtlpTracer`); loglayer.dev introduction; LogLayer README and package listings
- Pinned version in this Project: `effect@4.1.7`. The Logger page is written for v4.2.0. Nothing below has been compiled against the pin.

## Effect Logger (Observed)

- `Logger.make(log)` takes a function from `Options<Message>` to `Output`. `log` runs synchronously in the logging fiber. A throw becomes a defect in the log effect.
- `Options` has `cause`, `date`, `fiber`, `logLevel`, `message`. `annotations` and `spans` are not fields of `Options`.
- Formatters read annotations with `fiber.getRef(CurrentLogAnnotations)` and spans with `fiber.getRef(CurrentLogSpans)`. The same read is available to a custom logger through `options.fiber`. The Logger page does not document this use; the source copy shows it in `formatStructured`.
- `Logger.log` returns a plain `Output`, so a logger cannot fail through the type system and cannot run an effect inside `log`.
- `Logger.batched({ window, flush })` formats each event during the log call, buffers it, and calls an `Effect`-returning `flush` once per window from a background fiber. It returns `Effect<Logger<Message, void>, never, Scope>`. Closing the scope interrupts the fiber and flushes the remainder.
- `Logger.layer(loggers, { mergeWithExisting? })` replaces the current logger set by default. `mergeWithExisting: true` keeps it. Entries may be loggers or effects that produce loggers, resolved when the layer is built.
- `CurrentLoggers` defaults to `defaultLogger` and `tracerLogger`. `tracerLogger` records log messages as events on the current local span.
- `Logger.map` transforms output. `withConsoleLog`, `withConsoleError`, and `withLeveledConsole` write to the console. `Logger.toFile` is unstable and built on `batched`. Zip and filter combinators are not documented on the page.
- Trace and span ids are not read in `Logger.ts`.

## Effect OTLP export (Observed)

- `Otlp.layer` installs the OTLP logger, metrics exporter, and tracer exporter from one configuration. It posts to `/v1/logs`, `/v1/metrics`, and `/v1/traces` below a base URL and requires an `OtlpSerialization`.
- `OtlpLogger` carries level, message, annotations, cause, fiber id, optional log spans, and current trace and span ids when present. It reads these from the fiber, not from a record handed to it.
- Community guidance: use `effect/unstable/observability` for new projects and `@effect/opentelemetry` where an OpenTelemetry SDK already exists.
- The modules are under `unstable`.

## LogLayer (Observed)

- Transports are created with an `id` and a `logger`. The `transport` option takes one or an array, and one log fans out to all of them.
- `groups` option: each group names `transports` (by `id`) and a `level`. `log.withGroup("database")` tags one entry or returns a subsystem logger. `LOGLAYER_GROUPS=database:debug` sets levels at runtime.
- Plugins modify data before it reaches a transport. The introduction shows `onBeforeDataOut`, used for redaction.
- `withContext` persists across later logs. `withMetadata` and `withError` apply to one entry.
- An OpenTelemetry transport and an OpenTelemetry plugin that adds trace context exist. Option names were not read.
- The Go port has an ungrouped routing mode. The TypeScript behavior for logs with no group when groups exist was not read.

## Not confirmed

- Whether `fiber.getRef(CurrentLogAnnotations)` is stable public API in the pinned version.
- Whether the runtime reads `CurrentLoggers` on every log call.
- LogLayer plugin hooks beyond `onBeforeDataOut`, the transport interface, and the OpenTelemetry option names.
- Whether Effect's `OtlpLogger` output can be filtered or redacted before export.

## Implications for ADR 0006

- A router can be one `Logger.make` logger that reads the group from the fiber's annotations, applies processors, and hands records to per-transport queues drained by background fibers.
- The logger path is synchronous and cannot deny an operation. Records whose failure must deny take an acknowledged path outside the logger.
- `Logger.layer` with `mergeWithExisting: true` preserves `tracerLogger` and the default logger.
- `OtlpLogger` reads annotations from the fiber, so router processors cannot redact before it.
