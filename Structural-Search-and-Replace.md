# Structural search and replace

Ordinary search finds matching text. **Structural search and replace**, abbreviated
**SSR**, tries to match a supported code shape. A placeholder such as `$value` can
capture an expression instead of requiring its exact spelling.

## Start with a small example

Imagine you renamed an API from `legacy.add` to `modern.add`. An SSR query can be:

```text
legacy.add($a, $b) ==>> modern.add($a, $b)
```

The text before `==>>` is the pattern. The text after it is the replacement.
`$a` and `$b` are placeholder names: they are part of the SSR query language,
not Zig variable declarations. A call such as `legacy.add(left + 1, right)` can
be replaced with `modern.add(left + 1, right)` when the supported structure matches.

## Run it

In the XZLS VS Code extension, use **Structural Search & Replace (SSR)** from the
command palette. Enter the query and review the changes with the editor/Git diff.
The current extension applies the returned workspace edit; it does not guarantee
a separate preview/confirmation step before applying it. Save or commit your work
first if you want an easy point to compare against.

Other editors need an integration for the custom command/request. The server accepts
a combined `query`, or separate `pattern` and `replacement` fields. An optional `uri`
restricts the request to one document. See [the protocol reference](Server-Commands-and-Protocol).

## What matching can understand

The matcher supports selected AST shapes, including function calls with matching
argument counts, identifiers, literals, field accesses, optional unwraps, supported
unary/binary operations, and other handled/fallback shapes. It can try to parse
patterns as expressions, statements, or top-level declarations. It is not a promise
to match every Zig grammar construct.

Placeholder names begin with a letter or underscore and can continue with letters,
digits, or underscores. Repeated captures must be consistent with the current
matcher's checks. Replacement placeholders are filled with the captured source;
an unbound replacement name is not an instruction to invent code.

## Scope and limitations

Workspace operation covers documents the store knows about, not an arbitrary
unbounded search of every file on disk. Unsupported node shapes can fall back to
more literal matching. This is not semantic equivalence checking, an automatic
import manager, a type-safe migration engine, or a hygienic macro system.

For example, changing `$x` to `f($x, $x)` can evaluate an expression twice. Moving a
call can change side effects. Matching a name does not establish that it refers to
the library you intended. Review the edit, run formatting if needed, compile, and
test the result.

Use [Rename Symbol](Navigation-and-Code-Lenses) for a semantic name change when that
is the operation you actually need. Use SSR for a deliberate supported pattern change.
