# Completion and snippets

Completion is the menu that suggests names or code while you type. A **snippet**
is a completion that inserts a template, sometimes with places for you to fill in.
Your editor decides whether suggestions appear automatically and how you accept them.
In VS Code, `Ctrl + Space` commonly opens the menu and `Tab` moves through placeholders.

## What XZLS can complete

- Names visible in the current scope: variables, constants, functions, and types.
- Members after a dot, such as fields and methods of a known struct.
- Builtins beginning with `@`, with their signatures/documentation where available.
- Import paths and package/module names known from the build configuration.
- Enum values and error values in contexts where their expected type is known.
- Struct/union initializer fields, including many nested initializers.
- Members reached through pointers, optional/error payloads, generic wrappers,
  conditional container types, and multiline function-call results when types resolve.
- Context-aware keyword templates and [postfix transformations](Postfix-Completions).

These suggestions depend on information XZLS can infer. It cannot evaluate every
possible compile-time program or invent missing dependency build metadata.
Completion does **not** automatically add an `@import` declaration for an unknown name.

## Signature help while you type a call

When you enter `(` or `,` in a supported function call, the editor can ask for
**signature help**: a popup showing the parameter list and the argument position
you are currently filling. VS Code commonly exposes a manual parameter-hints
command with `Ctrl + Shift + Space`; keymaps vary.

Signature help describes a call you are editing; completion suggests text to insert.
XZLS supports method-call and aliased-function signatures when it can resolve them.
An implicit method receiver is handled differently from an explicit namespace call.
You still supply valid arguments—the highlighted parameter is guidance, not a value
automatically passed by the server.

## Finish an initializer

Suppose you have:

```zig
const Options = struct {
    width: u32,
    visible: bool,
};
```

When editing `const options: Options = .{ .<cursor> };`, the declared type tells
XZLS to offer `width` and `visible`. `<cursor>` means the insertion point, not text
to type. Fill each field with a suitable value, for example `.width = 800`.

Expected types can also flow through an explicitly typed generic parameter:

```zig
fn identity(comptime T: type, value: T) T {
    return value;
}
```

In `identity(Options, .{ .<cursor> })`, XZLS can use `Options` for field suggestions.
Current coverage also includes partial/nested `std.mem.zeroInit` initializers,
aliases of that function, and expected-value contexts in supported equality helpers
such as `std.testing.expectEqual` and `expectEqualDeep`.
An unrelated `anytype` parameter does not establish that relationship merely because
another argument happens to be a type.

## Switch and payload completion

For a switch on an enum/error set, XZLS can suggest suitable cases and avoid already
used values in supported contexts. In an error switch arm, a leading `.` can offer
error names without requiring you to type the complete `error.` prefix.

Optional values can expose the unwrap operator `?`; pointer values can expose `*`.
Those operators are not arbitrary fields. Unwrapping an empty optional can fail,
and dereferencing a pointer requires it to point to valid memory. See [the glossary](Glossary).

## Declaration snippets

The top-level snippet catalog contains all of these labels:

| Label | What it inserts |
| --- | --- |
| `std` | `const std = @import("std");` |
| `builtin` | `const builtin = @import("builtin");` |
| `root` | `const root = @import("root");` |
| `import` | A named `@import` declaration with name/path placeholders |
| `fn` | A function template with name, parameters, result type, and body |
| `pub fn` | A public function template |
| `struct` | A named struct declaration |
| `error set` | A named error set |
| `enum` | A named enum |
| `union` | A named union |
| `union tagged` | A named tagged union using `union(enum)` |
| `test` | A named test block |
| `main` | `pub fn main(init: std.process.Init) !void {…}` |
| `std_options` | A `std.Options` declaration |
| `panic` | A panic-handler function template |

The `main` snippet uses the current Zig process-initialization API. Fill in or use
its `init` parameter; a template may need adjustment before the compiler accepts it.

## Statement and keyword snippets

| Label | Purpose |
| --- | --- |
| `asmv` | Start an `asm volatile` expression |
| `fori` | A `for` loop with both an element and an index |
| `if else` | An `if` branch and an `else` branch |
| `catch switch` | Catch an error and switch on its value |
| `print` | A `std.debug.print` call |
| `log err` | A `std.log.err` call |
| `log warn` | A `std.log.warn` call |
| `log info` | A `std.log.info` call |
| `log debug` | A `std.log.debug` call |
| `format` | A custom `format` method using `*std.Io.Writer` |

Keyword completion also has templates for `callconv`, `else`, `enum`, `fn`, `for`,
`if`, `struct`, `switch`, `test`, and `while`. For example, `for` adds places for
the collection, captured element, and body. These are templates, not fully solved programs.

Context matters. `else` inside a switch can become `else => { … },` instead of an
ordinary `else` block. Struct/enum snippets include or omit a trailing semicolon
according to whether they are declarations or expression/function-argument contexts.

## Declarations that deliberately report a compile error

A library can leave an old name bound to `@compileError("use the new name")` as a
migration hint. When XZLS resolves that form and the client supports deprecated
completion tags, the suggestion can be marked deprecated and carry the message.
The editor decides whether to strike it out or dim it. Hover can also expose the
compile-error information. This is not a special documentation tag or permission
to use the old declaration successfully.

## Configure completion

```json
{
    "Completion": {
        "Snippets": true,
        "ArgumentPlaceholders": true,
        "LabelDetails": true
    }
}
```

These belong in [`xzls.json`](Project-Configuration). The equivalent flat options
are `enable_snippets`, `enable_argument_placeholders`, and `completion_label_details`.
Snippet placeholders require editor support. Label details describe the suggestion;
they do not change your code. See [settings](Settings-Reference) for defaults.
