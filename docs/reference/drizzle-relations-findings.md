# Drizzle relations: findings for the kit relationship API

Date: 2026-12-01. Scope: how Drizzle declares relationships, as input to ADR 0001 open decision 1.

## Sources

| Source | Pin |
|---|---|
| `drizzle-orm/src/relations.ts` | tag `v1.0.0-rc.6`, commit `f163324decffcc67b47c6f3dda43ca7bb5aaec49`, package version `1.0.0-rc.6` |
| Docs: Relations v2 | https://orm.drizzle.team/docs/relations-v2, read 2026-12-01 |
| Docs: v1 to v2 migration | https://orm.drizzle.team/docs/relations-v1-v2, read 2026-12-01 |

`main` at `3bcb6a2` is still `0.45.4` and carries the v1 `relations()` API. The v2 API below exists only on the 1.0 release candidates. Line numbers refer to `relations.ts` at the pinned tag.

## Findings

### 1. Relations are declared separately from tables, over the whole schema

`defineRelations(schema, (r) => config)` takes every table at once and returns a config keyed by table name, then relation name (L1855 to L1875). Tables never reference each other. The result is passed to the client: `drizzle({ client, relations })`.

`defineRelationsPart` builds the same shape for a subset of tables (L1885 to L1904). Parts are merged by object spread when the client is created. The docs state two rules: the main config is spread after the parts, and at least one part must cover every table.

### 2. The builder is generated from the schema's keys

`r` is `RelationsBuilderTables & RelationsHelperStatic` (L1791 to L1793).

- `r.one.<table>` and `r.many.<table>` exist for each table key (L1753 to L1765).
- `r.<table>.<column>` exists for each column (L1775 to L1789).

A misspelled table or column name is a compile error because the key does not exist.

### 3. `from` and `to` are not typed against the source or target table

`OneConfig.from` and `OneConfig.to` are typed `RelationsBuilderColumnBase` with the default `string` table name (L1699 to L1705, L1506 to L1510). At the type level, any column of any table is accepted in either slot. Column type compatibility between the two ends is not checked at any point.

Table membership is checked at runtime when relations are processed (L148 to L161):

- every `from` column must belong to the source table
- every `to` column must belong to the target table
- `from` and `to` must have the same length unless `through` is used (L141 to L146)

### 4. Inverses are declared, not derived

A relation may omit both `from` and `to` (L193 to L197 rejects only one of the two). It is then resolved against a relation declared on the target table (L199 to L254):

- With an `alias`, the target table must hold exactly one relation with the same alias.
- Without an `alias`, the target table must hold exactly one unaliased relation back to the source table.
- The resolved relation copies the reverse relation's columns, swapped, and its `through` and `where`.

A relation with no counterpart is valid if it has `from` and `to`. The v1 requirement that a `many` have a matching `one` was removed in v2 (migration doc, item 2). Drizzle never creates a relation that was not written.

### 5. `alias` names a pairing, not a relation

The relation's name is its key in the config object. `alias` exists only to pair two ends when more than one relation joins the same two tables (L205 to L221). It replaces v1's `relationName`.

### 6. Many-to-many is a junction table with `.through`

`r.users.id.through(r.usersToGroups.userId)` marks a column as routed through a junction table (L1538 to L1545). Rules checked at runtime (L163 to L188): either every column in `from` and `to` uses `.through` or none does, and all of them name the same junction table. The other side can be a bare `r.many.users()` resolved by finding 4.

### 7. `one` is nullable by default

`optional` defaults to `true` (L396). `RelationResultKind` adds `null` to a `one` result when `optional` is true, or when the query includes a `where` on that relation (L764 to L771). `optional: false` changes the type only and creates no constraint. `many` has no `optional` and always yields an array.

### 8. Other behaviour

- A relation name that equals a column name of its table throws (L123 to L127).
- `where` on a relation is a predefined filter over the target table (`OneConfig.where`, `ManyConfig.where`).
- Relations are application level. They create no foreign keys and do not require them (docs).
- Query types come from `ExtractTablesWithRelations` (L739 to L748): per table, `{ table, name, relations }`.

### 9. Possible error in the docs

The Relations v2 page's disambiguation example gives the `reviewer` relation `from: r.posts.authorId`, the same column as `author`, while the table defines `reviewerId`. Not checked against source tests.

## What this means for kit

| Drizzle | Kit, as ADR 0001 stands |
|---|---|
| Tables first, relations declared over the full schema | Matches: models first, relationships after registration |
| Builder keyed from schema: table and column typos are compile errors | Matches the tested fallback |
| `from`/`to` table membership checked at runtime only | Kit's fallback checks the backing field at compile time. Kit can go further than Drizzle here |
| No id type check between ends | Open for kit. Requires the prototype |
| Inverses written explicitly, paired by uniqueness or `alias` | Kit's working direction derives inverses. This departs from Drizzle |
| `defineRelationsPart` merged by spread | Analogue for per-aggregate relationships collected into one graph |
| No notion of boundary: every relation is a join | Kit adds `contains` and `references`. No Drizzle precedent |
| Many-to-many only through a junction table | Kit models may hold an array of ids. No Drizzle precedent |
