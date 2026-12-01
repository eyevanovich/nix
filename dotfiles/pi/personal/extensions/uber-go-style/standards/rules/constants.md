# Constants Over Strings for Normalized Data

**Prefer package-private constants over repeated raw string literals for any
normalized/enumerated value** (statuses, modes, type names, identifiers). Declare
in `defs.go`.

```go
// BAD — raw literals scattered across files
return ServiceHealth{Status: "unreachable"}

// GOOD — constants in defs.go
const (
    _statusUp          = "up"
    _statusDown        = "down"
    _statusDegraded    = "degraded"
    _statusUnreachable = "unreachable"
)
return ServiceHealth{Status: _statusUnreachable}
```

- Use `_` prefix for package-private constants (unexported global convention).
- Export (`StatusUp`, etc.) only when values cross package boundaries or are public API.
- Applies to mode strings (`"LAMBDA"`, `"HTTP"`), type discriminators, slug
  identifiers — any string used in more than one place.
