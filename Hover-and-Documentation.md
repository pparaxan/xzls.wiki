# Hover and documentation

Hover means leave your mouse over a name, or invoke the editor's Hover command.
XZLS can show the declaration, resolved/inferred type, documentation, and supported
memory-layout details. Markdown-capable editors can display code blocks and links;
plain-text editors receive a simpler presentation.

## Write a comment readers can see

An ordinary comment starts with `//`. A documentation comment for a declaration
starts with `///` and belongs immediately before it:

```zig
/// Add two unsigned integers and return the result.
/// Both inputs must fit in u32.
pub fn add(a: u32, b: u32) u32 {
    return a + b;
}
```

Hover over `add` at a call site to read this documentation. `pub` means the declaration
is public. The documentation explains the function; it is not executed as code.

For supported aliases, hover can combine documentation attached to the alias with
documentation from its resolved declaration/definition. If an alias and its target
describe different things, make both descriptions accurate; XZLS does not rewrite
one into a new ownership/API contract.

Consecutive documentation lines are collected. Markdown text, lists, inline code,
and fenced code examples can be rendered by a supporting editor. Use a brief first
sentence and explain inputs, output, ownership, and failure behavior in ordinary prose.
There is no special XZLS `@param` or `@returns` processing to rely on; those strings
would just be text in the documentation.

## Document a module

Use `//!` at the beginning of a file for module/container documentation:

```zig
//! Small geometry helpers used by the renderer.
//! Positions are measured in pixels.

pub const Point = struct { x: f32, y: f32 };
```

In another file, hovering the import string in `@import("geometry.zig")` can show
that module's top-level documentation. Imported package/module strings work when
XZLS can resolve them. This is different from hovering a particular function in
the imported module.

## Link to a declaration

XZLS recognizes these supported intra-document link shapes in hover documentation:

```zig
/// Use [close] when you finish.
/// See [close()] for cleanup.
/// The related type is [Widget.Options].
/// Another label can target [cleanup](close).
```

The target must resolve from the declaration's context. XZLS can turn a resolved
symbol into a file URI and source-line link. Clicking it still depends on the editor.
The spelling inside `[]` is also the visible label; a trailing `()` is stripped
when resolving a function target.

## Link to another file

For a relative Zig/ZON source file, the parenthesized path supplies a file target:

```zig
/// See [deinit](Widget.zig).
/// Related configuration: [Config](options.zig).
/// API container: [api.Options](api.zig).
```

File fallback and dotted-name resolution are supported, but this is not a full
documentation-site generator. A target must actually exist and be discoverable.
If XZLS cannot resolve a link, it leaves the text rather than inventing a destination.
For external web documentation, use a normal URL:

```zig
/// Read [the Zig website](https://ziglang.org/).
```

HTTP/HTTPS links are kept as external links rather than treated as Zig names.

## The special cleanup annotation

```zig
/// [release]: [deinit]
```

This is metadata for resource checking, not just an ordinary link. It belongs on
the function that creates/returns the owned object. XZLS hides the annotation line
from ordinary hover prose. The full example and accepted forms are on
[resource cleanup and release annotations](Resource-Cleanup-and-Release-Annotations).

## Other hover information

- Builtins can show their signature and documentation.
- Supported Zig keywords can show language-reference text shipped with the server.
- `build.zig.zon` fields can have package-field documentation.
- Names, fields, payload captures, labels, pointers, optional unwraps, arrays,
  slices, tuples, aliases, and supported type functions can expose resolved types.
- A doctest name such as `test someFunction { … }` can resolve to that declaration.
- Referenced types can appear as **Go to …** links below a signature.
- Multiline function signatures are normalized for readable indentation.

An `(unknown)` result means analysis could not establish that type/value. It does
not prove the program is invalid. Missing imports/build metadata and unfinished
expressions are common causes. See [troubleshooting](Troubleshooting).
