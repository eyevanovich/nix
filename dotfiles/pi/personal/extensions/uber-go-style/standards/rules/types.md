# Types, Structs & Interfaces

## Constructor-enforced types ("classes")

Expose an exported alias to an **unexported** pointer struct; force construction through `New()`.

```go
type Thing = *thing

type thing struct{ dep Dependency }

func New(dep Dependency) Thing {
    return &thing{dep: dep}
}
```

- All methods use the alias receiver: `func (t Thing) ...` — not `(t *thing)`. Same for `Service`/`Cache`/`Store`/`Repository`/`Controller`.
- **`New(...)` returns the alias**, never the bare `*thing` and never an interface.
- **Never return interfaces from constructors** — return the concrete alias.
- **Alias is already a pointer — never write `*Alias`.** Adding `*` makes a double pointer `**x`; the build breaks with "type X has no field or method …". When you privatize a previously-exported struct and add `type X = *x`, fix every in-package and consumer reference from `*X` to `X`.

## Factory structs for dependency wiring (team pattern)

When a component's setup in `main.go` grows into a long inline block (sub-deps,
config translation, launching goroutines), extract it into a **factory** that owns
the wiring, keeping `main.go` declarative. Use the opaque-type idiom, **not** an
exported struct with public fields built via literal:

```go
// GOOD — unexported struct + alias + NewXFactory constructor
type factory struct { rdb redis.UniversalClient; cfg config.AutoAnalyzerConfiguration }
type Factory = *factory
func NewPollerFactory(rdb redis.UniversalClient, cfg config.AutoAnalyzerConfiguration) Factory { ... }
func (f Factory) Make() Poller { ... }   // creates and returns the wired object

// BAD — exported struct, public fields, literal construction
autoanalyzer.Factory{Redis: rc, Cfg: cfg}.Make()
```

**A factory only creates — it never executes.** Its job is to build a fully-wired
object and hand it back; it must not launch goroutines, own a `context`, manage
shutdown, or log lifecycle events. Those belong to the object it produces (or the caller).

```go
// GOOD — factory creates; the produced object owns its lifecycle; main orchestrates
poller := autoanalyzer.NewPollerFactory(...).Make() // pure creation, nil if disabled
go poller.Start()                                   // orchestration lives on the object
defer poller.Stop()                                 // ...and the caller wires it together

// BAD — factory reaching past construction into lifecycle
func (f Factory) Start() Runner {
    poller := New(...)
    go poller.Run(ctx)   // ← executing, not creating
    return &runner{...}  // ← a separate handle only needed because Start() ran the thing
}
```

- **Lifecycle (`Start`/`Stop`) belongs on the produced object, not the factory.**
  Give the object a stored `cancel` (daemon-style objects may hold their own
  `context.WithCancel` from the constructor) and `Start()`/`Stop()` methods. Don't
  introduce a separate `Runner` handle whose only reason to exist is that the
  factory already launched the goroutine — fold that into the object's own `Stop()`.
- **Naming:** name the constructor for what it builds (`NewPollerFactory`) and the
  creation method `Make()` (reads as `NewPollerFactory(...).Make()`).
- Config-disabled paths: return `nil` from `Make()`, make `Start()`/`Stop()`
  nil-safe, so callers can `go x.Start()` / `defer x.Stop()` unconditionally.

## Structs

- **Field names always**: `Foo{X: 1}` not `Foo{1}`.
- **Omit zero-value fields** unless they provide meaningful context.
- **`var x Foo`** for zero-value structs, not `x := Foo{}`.
- **`&T{}`** not `new(T)` for struct references.
- **Embedded types** at top of field list, blank line before regular fields.
- **No public embedding** — use explicit delegation.
- **Field tags on marshaled structs** — always `json:"field_name"`.
- **No anonymous inline structs** — never declare an anonymous struct type inside a function body. Extract it to a named type in `defs.go`.

```go
// BAD
var parsed struct { Status string `json:"status"` }

// GOOD — named type in defs.go
type goServiceHealthResponse struct { Status string `json:"status"` }
var parsed goServiceHealthResponse
```

## Interfaces

- **Compile-time checks**: `var _ Interface = (*Type)(nil)` — only for interfaces the type legitimately owns (stdlib, or defined in the same package). **Never pin a consumer-defined interface in the producer package — delete it if you see it**; the consumer enforces conformance implicitly.
- **Interface routing**: `switch` with 4+ cases → extract to interface + registry.
- **`MarshalJSON`/`UnmarshalJSON` on a named type** — not a free `MarshalFoo` utility.

```go
// GOOD
type Topology []Edge
func (t Topology) MarshalJSON() ([]byte, error) {
    if len(t) == 0 {
        return []byte("null"), nil
    }
    return json.Marshal([]Edge(t))
}

// BAD
func MarshalEdges(edges []Edge) *string { ... }
```

## `defs.go` pattern

`defs.go` holds the package's *declarative contract surface*:
- Consumer-defined interfaces
- Public / DTO structs (with `json` tags and any `MarshalJSON`/`UnmarshalJSON`)
- Constants and sentinel errors

The **opaque implementation struct does NOT live in `defs.go`** — `type X = *x` and the private struct belong in the impl file, next to the methods. The constructor (`New`) may stay in `defs.go`.

- **No `types.go` for contract surface** — DTOs/response structs/interfaces go in `defs.go`, never a `types.go`, even if a plan scaffold says otherwise (MR !1519).
- A named data type **plus its marshaler** is still contract surface (e.g. `Topology` + `Topology.MarshalJSON`) and stays in `defs.go`.

```go
// defs.go
type analyzer interface { Analyze(ctx context.Context, req Request) (Result, error) }
type AnalysisRequest struct { WorkflowID string `json:"workflow_id"` }
var ErrDuplicateEnqueue = errors.New("...")

// handler.go
type handler struct { svc analyzer; log *slog.Logger }
type Handler = *handler
func (h Handler) Handle(...) { ... }
```
