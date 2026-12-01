# Embedding Non-Go Snippets

**Don't inline multi-line Lua/SQL/shell/template snippets as Go string literals** —
move them to a `.lua`/`.sql`/etc. file and load via `//go:embed` for syntax
highlighting and clean diffs. Keep embedded files in a `scripts/` subdir next to
the package. Small one-liners can stay inline.

```go
import _ "embed"

//go:embed scripts/refresh.lua
var casScript string
```
