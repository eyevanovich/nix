# Performance (Hot Paths Only)

- **`strconv.Itoa(n)`** not `fmt.Sprint(n)` (~2× faster).
- **No `fmt.Sprintf` in hot loops** — use string concat + `strconv`.
- **Slice capacity**: `make([]T, 0, n)` when size is known (~10× faster than growing).
- **Map capacity**: `make(map[K]V, n)` when size is known.
- **Byte conversion**: `[]byte("str")` done once outside loops.

These rules apply to hot paths only. Outside hot paths, `fmt.Sprintf` is fine for
readability — but prefer string concat + `strconv` as a general style habit even
outside hot paths.

| Situation | Use | Why |
|---|---|---|
| Static error, no vars | `errors.New("msg")` | No reflection, fastest |
| Error with vars, no wrapping | `errors.New("msg " + s)` | ~3× faster than Errorf |
| Error with wrapping | `fmt.Errorf("msg %s: %w", s, err)` | Preserves unwrap chain |
| String in hot loop | `"prefix " + s + strconv.Itoa(n)` | ~2.2× faster than Sprintf |
| String outside hot path | `fmt.Sprintf(...)` | Fine for readability |
