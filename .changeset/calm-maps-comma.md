---
"@marko/tree-sitter": patch
---

Match htmljs-parser: an object type after a comma in a tag variable's type arguments, tuple or function type parameters (`<let/m: Map<string, { a: number }>=x/>`) no longer ends the type, which left the tag an error.
