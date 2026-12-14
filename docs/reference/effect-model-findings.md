# Effect Model: findings for kit models

Date: 2026-12-02. Scope: whether kit models can be built on Effect's `Model`, and what it settles in ADR 0002 open decision 6.

## Source

| Source | Pin |
|---|---|
| `Effect-TS/effect` | tag `effect@4.1.7`, commit `a941c311b27b97c58ab30cfa0eb8774f2da1baa8` |
| `packages/effect/src/schema/Model.ts` | 947 lines, `@stability unstable` |
| `packages/effect/src/schema/VariantSchema.ts` | 719 lines |
| `packages/effect/src/sql/SqlModel.ts` | 366 lines, `@stability unstable` |
| `packages/effect/src/Schema.ts` | `TaggedUnion` (L6633, stable), `brand` (L5371) |
| `packages/effect/src/Arbitrary.ts` | `schema` (L478), `@stability unstable` |

The import path in 4.1.7 is `effect/schema` (`import { Model } from "effect/schema"`), not an `unstable` subpath.

## Findings

### 1. Model is one VariantSchema configuration

`Model.ts` calls `VariantSchema.make({ variants: ["select", "insert", "update", "json", "jsonCreate", "jsonUpdate"], defaultVariant: "select" })` (L28 to L40). It exports the resulting `Class`, `Struct`, `Union`, `Field`, `FieldOnly`, `FieldExcept`, `fieldEvolve`, and `extract`. `VariantSchema.make` is public, so a different variant set can be built the same way.

### 2. A model is a field record, not a `Schema.Struct`

`Model.Class<Self>(identifier)(fields)` and `Model.Struct(fields)` take a record whose values are plain schemas or variant `Field`s. A plain schema appears in every variant. `Model.fields(self)` returns the record (L195).

### 3. Field helpers

| Helper | Present in | Lines |
|---|---|---|
| `GeneratedByDb(s)` | select, json | L224 to L253 |
| `GeneratedByApp(s)` | select, insert, update, json | L264 to L288 |
| `Sensitive(s)` | select, insert, update; omitted from all JSON variants | L298 to L319 |
| `FieldOption(s)` | all; `Option` decoded from null in database variants, optional key in JSON | L364 to L412 |
| `DateTimeInsert` | select, insert (defaults to now), json | L523 to L556 |
| `DateTimeUpdate` | select, insert, update (default to now), json | L625 to L660 |
| `UuidV7Insert(brand)` | select, insert (generated), update, json | L889 to L947 |

`UuidV7WithGenerate` takes its timestamp from the Effect `Clock` and its random bytes from `SecureRandom.randomBytesUnsafe` (L919 to L930).

### 4. SqlModel derives a repository from a model

`SqlModel.makeRepository(Model, { tableName, spanPrefix, idColumn, softDeleteColumn? })` returns `insert`, `update`, `findById`, and `delete`. With `softDeleteColumn`, reads exclude deleted rows and `delete` sets the column (L23 to L80).

### 5. Open decision 6 items

- `Schema.TaggedUnion(casesByTag)` exists with cases as field records, matching ADR 0002's usage. Stable.
- `Schema.brand(identifier)` exists.
- `Arbitrary.schema(schema, options?)` derives a generator of values from a schema. Unstable.

## What this means for kit

- Kit models can keep `{ description, schema }` with `schema` taking `Model.Struct(...)`. Variant fields cannot be spread into a plain `Schema.Struct`.
- `Kit.SoftDelete.fields` and `Kit.Timestamps.fields` can be `Model` fields, and a SQL store adapter can delegate to `SqlModel.makeRepository` with `softDeleteColumn`.
- `Model.Sensitive` is static exclusion. Kit's `Kit.restricted` is visibility by rule. Both are needed.
- `GeneratedByDb` conflicts with ADR 0002 decision 12, which requires kit to mint ids.
- `UuidV7WithGenerate` uses `Clock` but not a random service, so its output is not reproducible in stories. Kit's `IdGenerator` service remains needed.
- The build-time evolution graph can draw sample states from `Arbitrary.schema`.
