# Functions & Methods

- **Guard clauses first** — handle errors/edge cases with early return; reduce nesting.
- **Combine map lookup + type assertion into one comma-ok** — `v, ok := m["k"].(T)` is safe on a missing key (nil interface → `(zero, false)`). Prefer it over the nested `raw, ok := m["k"]; if ok { if v, ok := raw.(T); ok {...} }`.
- **No unnecessary `else`** — if both branches assign a variable, use default + override.
- **Handler as orchestrator** — an entry-point method performing 2+ independent operations (each with its own resource/lifecycle or distinct failure semantics) delegates each to a private helper and stays a thin coordinator (~<30 lines). Caveat: don't extract no-op forwarders — each helper must carry real logic.
- **Function ordering** — group by receiver, sorted by rough call order.
- **Functional options** — for constructors with 3+ optional params.
- **No useless private wrappers** — don't add a method that only forwards to another call with no logic; inline it.
- **No method/package-func name shadowing** — if an interface requires `Service.BuildFoo`, implement it directly on the method; don't keep a package-level `BuildFoo(...)` that the method just calls.
- **Free function vs. struct method** — a helper that only ever operates on one struct's data should be a method on that struct (alias receiver). Stateless helpers shared across types → package-level func. Externally-called stateless helpers → `util.go`.

## Variables & Scope

- **`:=` for locals**, `var` for package-level or zero-value.
- **Reduce scope** — declare close to use; prefer `if err := ...; err != nil`.
- **`nil` is a valid slice** — return `nil` not `[]int{}`, check `len(s) == 0` not `s == nil`.
- **Avoid mutable globals** — inject dependencies.
