# Comptime and memory layout

**Compile time** is when Zig analyzes/builds a program. **Runtime** is when the built
program executes. A compile-time-known constant is different from a value that will
only be available after reading a file, receiving input, or calling runtime code.

## View Comptime

Put the cursor on a supported symbol and open code actions. **View Comptime** asks
XZLS for the type/value information it can resolve there. The VS Code extension
also has **View Comptime Value/Type** in its command palette.

For example, try inspecting a declaration like:

```zig
const limit: u32 = 42;
```

The result can include a name, type name, whether the result is itself a type,
a value string when available, and supported members of a container/type.
The editor integration may display a notification or another custom view.

XZLS is not a complete Zig interpreter. The command does not promise to execute
every `comptime` block, arbitrary generic program, or runtime function. Unsupported
or unresolved values can produce no result. A runtime variable does not become
compile-time-known because you clicked an inspection action.

## Read memory information on hover

A value's **size** is how much storage it occupies. **Alignment** restricts the
addresses where it can be placed. A field's **offset** is its position within a
containing object. Padding can appear between fields or at the end of a struct.

Hover over a supported type/variable to see XZLS's memory-layout information when
`hover_show_memory_layout` / `Hover.ShowMemoryLayout` is enabled:

```zig
const Point = extern struct {
    x: u32,
    y: u8,
};
```

Do not assume its storage is simply `4 + 1` bytes. Layout depends on the type and
target's rules. XZLS's analysis is useful for inspection, but unresolved, complex,
or target-specific layouts can be incomplete. Use Zig's own `@sizeOf`, `@alignOf`,
and appropriate field-layout builtins when your program needs compiler-authoritative facts.

## Memory-layout command availability

The normal user-facing path is hover. A dedicated memory-layout quick-fix/action
was removed from the action menu. However, the current source still advertises and
handles the advanced `xzls.viewMemoryLayout` command and `xzls/viewMemoryLayout`
request. An integration can expose those explicitly; the standard editor UI need
not provide a menu item for them.

See [server commands](Server-Commands-and-Protocol) for their inputs/results. There
is no current package-graph inspection command and no automatic “insert layout/value
comment” action to rely on.
