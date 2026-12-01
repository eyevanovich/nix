# Database (Squirrel)

**Always use the chainable API** — never `ToSql()` + separate exec:

```go
// GOOD
rows, err := Select("id", "name").
    From(db.UsersTable).
    Where(Eq{db.UsersColActive: 1}).
    RunWith(dbConn).
    QueryContext(ctx)

// BAD
query, args, err := sq.Select(...).ToSql()
rows, err := db.QueryContext(ctx, query, args...)
```

- **Dot-import Squirrel** — `import . "github.com/Masterminds/squirrel"` so it reads `Select(...)`, `Eq{...}` without the `sq.` prefix.
- **Import the db constants package as `db`** — not `dbpkg` or other aliases.
- **Use db constants for every table and column** — `db.JobAnalysisTable`, `db.JobAnalysisColJobName`. No raw SQL string literals.
- **No raw multi-line SQL strings** — build even complex queries with Squirrel; use `Expr(...)` for computed columns.

## sql.Null* integer types — always assert int64

`sql.NullInt32.Value()` and `sql.NullInt16.Value()` return `int64`, NOT `int32`/`int16`. The `database/sql/driver` package normalises all integers to `int64`. A type assertion `v.(int32)` always fails silently and returns `nil`.

```go
// BAD — v.(int32) always fails; returns nil silently
if v, ok := n.Value(); ok {
    use(v.(int32))
}

// GOOD — assert int64, then cast to the narrower type
if v, err := n.Value(); err == nil && v != nil {
    use(int32(v.(int64)))
}
```

Applies to `NullInt16` and `NullInt32`. `NullInt64` is fine — its `Value()` already returns `int64`.

## Nullable columns → `db.NullToPointer[T]`

**Prefer the shared `db.NullToPointer[T]` generic over hand-written `if n.Valid`
blocks.** `libraries/go/db/util.go` exposes `NullToPointer[T any](ns driver.Valuer) *T`
(nil when NULL) — the house way to scan a nullable column into a pointer field.
Don't write a new `nullStrPtr`/`nullIntPtr` helper or hand-roll `if x.Valid` blocks.

```go
ov.Image     = db.NullToPointer[string](image)    // sql.NullString → *string
ov.GPUMemory = db.NullToPointer[int64](gpuMemory) // sql.NullInt64  → *int64
```

Per the driver-normalisation rule above, use `[int64]` for *every* integer column
(`[int32]`/`[int16]` silently return nil). **Design domain/DTO structs with
`*int64` (not `*int`) for nullable int columns** so it lines up with no cast; JSON
output is identical.

## Always route through `db.PrepareContext`

**Every repository method opens with `db.PrepareContext` and `defer`s its finish
func** — *before* any `BeginTx`/`Query`/`Exec`:

```go
func (r Repository) Get(ctx context.Context, id string) (Thing, error) {
    ctx, finish := db.PrepareContext(ctx, db.Read) // db.Write for writes; Read for reads, incl. decrypt-only SELECTs
    defer finish()
    // ... Squirrel query RunWith(r.db) ...
}
```

- **Prepare at every level — don't rely on the caller.** Every DB-touching function
  calls `db.PrepareContext` itself, even a shared helper only ever called under an
  already-prepared context.
- **Match intent to the operation:** `db.Read` for reads (incl. decrypt-only
  `SELECT`s with `SET @@session.block_encryption_mode` + `AES_DECRYPT` — these run
  fine on a reader), `db.Write` for anything that persists.
- **Nesting behaves per intent, not a key lock.** Only transaction state pins a
  connection: `BeginTx` sets `IsInTransaction` (until `Commit`/`Rollback`); while in
  a tx the wrapper won't switch connections. Requesting `db.Write` inside a reader tx
  is a hard error. Safe when intents agree, the nested call precedes `BeginTx`, or a
  `db.Read` is nested in an outer `db.Write` (in-tx guard blocks a switch). Unsafe:
  flipping intent *before* `BeginTx`, or `db.Write` in a reader tx.
- **Practical rule:** an outer `db.Write` scope can call `db.Read` helpers downstream safely.
- **Review cue:** a repo method touching the raw `*sql.DB` with no `db.PrepareContext`
  above it is a bug (may switch connection mid-tx or route to a recycled read-only connection).

### Session-mutating / multi-statement transactions

`db.Write` alone does not prevent a failover/EFM connection swap. Two things do,
regardless of Read vs Write:

1. **Set routing intent once, before `BeginTx`** (via `db.PrepareContext`) and never
   change it during the tx — stops `readWriteSplitting` flipping reader↔writer mid-tx.
2. **Retry the whole transaction** (`BeginTx → SET → query → Commit`) on
   `errors.Is(err, driver.ErrBadConn)` / invalid-connection.

Single-shot queries survive a connection blip; a session-mutating multi-statement
tx does not — so *route once + retry*. Where possible, avoid the `SET` by supplying
the value inline per-query.

> **Known offender:** `components/api/pkg/mysql/module_store.go` `getModules` (the
> secret-decrypt `SET @@session` + `AES_DECRYPT SELECT` + `Commit` tx) calls
> `BeginTx` on the raw `*sql.DB` with no routing set and no retry. Don't copy it;
> fix is `db.PrepareContext(ctx, db.Read)` + whole-tx retry on `driver.ErrBadConn`.

**Why:** we run on the **AWS Advanced Go Wrapper** (`awssql-mysql`) with
`failover`+`efm` (and `readWriteSplitting` when enabled) over one shared `*sql.DB`
pool. The physical connection can change mid-flight, a recycled connection can come
back read-only, and switching connections during a transaction throws an error.

## Don't let the underlying DB error get lost

When wrapping a DB failure, keep the *original* driver error both **chained** and **observable**:

- **Chain with `%w`, don't restate.** `fmt.Errorf("...: %w", err)` preserves
  `errors.Is`/`errors.As` so callers can detect `driver.ErrBadConn` and retry.
- **Message and indexed log must agree.** Log the underlying error at an
  indexed/retained level (or include its string in the surfaced error) — otherwise
  the cause is unretrievable (job-1970).

## Transactions

- **`defer tx.Rollback()` bare — do NOT "fix" the unchecked error.** Plain `defer tx.Rollback()` right after `BeginTx` is the house pattern (60+ call sites). On the happy path `tx.Commit()` runs first so the rollback returns the harmless `sql.ErrTxDone`. Do not rewrite as `defer func() { _ = tx.Rollback() }()`.
- Pass `*sql.Tx` to `RunWith` inside transactions.

## Connections & Schemas

- **One shared `*sql.DB` pool per service** — do not open a second client for a different schema.
- **Schema-qualify cross-schema reads** — `From(db.CodaSchema + "." + db.OrganizationTable)`.
