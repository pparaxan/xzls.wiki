# Formatting

Formatting changes whitespace, indentation, and the presentation of supported Zig
syntax. It does not implement a function, repair its logic, or decide what an
uninitialized value should contain.

## Three server operations

1. **Format Document** formats the whole file using Zig's formatting behavior.
2. **Format Selection / Range Formatting** applies changes confined to the requested
   lines. Select complete lines when you want predictable range boundaries.
3. **On-type Formatting** can format the current/recent line after `;`, `}`, or a
   newline, when the editor requests that operation.

The range/on-type implementation renders the syntax tree and filters the resulting
edits to the requested lines. It is not an arbitrary fragment parser. Edits crossing
the allowed boundary can be omitted. Invalid syntax can make range/on-type formatting
return no edits, so finish the surrounding syntax before retrying.

## VS Code provider choice

The XZLS extension exposes `zig.formattingProvider`:

- `xzls`: use the language server and its advertised formatting capabilities.
- `extension`: invoke `zig fmt` directly for document formatting.
- `off`: disable this integration's formatting.

The direct compiler formatter is not a substitute for every server range/on-type
operation. Use the server provider for those capabilities. You can separately enable
the editor's format-on-save or format-on-type options.

If two Zig extensions register formatters, select the intended default formatter or
disable the duplicate integration. The current XZLS extension's identifier is
`pparaxan.vscode-xzig`.

## A small example

Before formatting:

```zig
const Point=struct{x:u32,y:u32};
```

After formatting:

```zig
const Point = struct { x: u32, y: u32 };
```

Formatting may make your diff look larger, but it should not be confused with a
refactoring. For string conversions, type-annotation movement, and extracted helpers,
use [code actions](Code-Actions-and-Refactoring).
