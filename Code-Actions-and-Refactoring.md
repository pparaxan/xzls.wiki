# Ctrl + .: code actions and refactoring

A **code action** is an edit or command offered for the code near your cursor.
A **quick fix** addresses a reported issue. A **refactoring** reorganizes code while
trying to preserve what it means. Put the cursor on the relevant code or select the
expression first, then use your editor's code-action menu. In a default VS Code
keymap this is usually `Ctrl + .`; the key itself is configured by the editor.

An empty menu does not mean the server crashed. Actions depend on the current
diagnostic, cursor position, selection, and whether the transformation is supported.

## The current action catalog

| Action | When it is useful | What to review |
| --- | --- | --- |
| Apply all available fixes | Several supported fixes are available | Review the combined edit; it is not a general repair of every error. |
| Convert to a multiline string literal | A regular string is easier to read as lines | Check the resulting content and line breaks. |
| Convert to a regular string literal | A multiline string should be compact | Review escaped characters. |
| Convert function name to camelCase | A supported naming-style diagnostic is present | Check the rename/edit and references. |
| Remove unused parameter | A function parameter is unused | Removing it changes the signature; inspect callers and API compatibility. |
| Discard unused value | A supported unused value/parameter/capture needs an explicit discard | Confirm that ignoring the value is intentional. |
| Replace unused capture with `_` | A loop/payload capture is unused | `_` says that the captured value is deliberately unused. |
| Remove unused capture | The capture can be omitted | Check that remaining capture syntax still expresses your intent. |
| Remove unnecessary discard | A value is actually used | Remove a now-redundant `_ = value;`. |
| Implement stub for a name | A supported missing-function diagnostic can identify a name | Fill in and review the generated stub; it is not an inferred implementation. |
| Replace `var` with `const` | A variable is never reassigned | The binding becomes non-reassignable. |
| Organize `@import` | Imports should be grouped/ordered | Inspect the import edit; this does not discover or auto-import unknown names. |
| Replace catch with `try` | A catch block is empty or uses `unreachable` | The error now propagates; the enclosing function must accept that. |
| Replace catch with `@panic` | The same catch context has a panic alternative | This deliberately terminates on error; it is not ordinary recovery. |
| Add a `// SAFETY:` comment | A declaration initializes to `undefined` | Replace the generic explanation with the real initialization guarantee. |
| View Comptime | A supported symbol/type is under the cursor | This runs an inspection command rather than changing source. |
| Move initializer type to variable annotation | A supported explicit initializer type is present | Compare the before/after type information. |
| Extract variable | A supported local initializer is selected | Review the new name and any copied annotation. |
| Extract function | A supported scalar local initializer is selected | Review captured parameters and the new helper's return type. |
| Inline constant | The cursor is on a supported single-use literal constant | The declaration is removed and its use is replaced. |

Titles may include punctuation or the target name in the actual menu.

## A safety comment is an explanation, not a fix

The action can insert `// SAFETY: initialized before use`. It does not initialize
the value for you and cannot prove the statement is true. For example:

```zig
// SAFETY: Both fields are assigned below before any code reads the pair.
var pair: struct { left: u32, right: u32 } = undefined;
pair.left = 10;
pair.right = 20;
```

These statements belong inside a function/block. If you cannot explain which writes
happen before which reads, use an actual initializer instead.

## Move a type annotation

Before:

```zig
const count = @as(u32, 42);
```

After:

```zig
const count: u32 = 42;
```

The action also handles supported explicit struct initializers. It does not invent
an annotation for every expression.

## Extract a variable or function

Select exactly `a + b` in this function's local declaration:

```zig
fn sum(a: u32, b: u32) u32 {
    const result = a + b;
    return result;
}
```

**Extract variable** introduces a fresh local name for the initializer. **Extract
function** can replace it with a call and create a helper taking the captured values.
The current implementation requires selection of the whole local initializer.
It does not extract arbitrary statements, a partial arithmetic expression, or a block.

Function extraction is deliberately limited to supported scalar results. Calls,
control flow, mutations, address-taking, and other evaluation-sensitive constructs
can make it unavailable. This avoids moving code whose behavior the action cannot
reliably preserve.

## Inline a constant

The current action supports local `const` declarations initialized by a numeric,
character, or string literal with exactly one reference. It declines effectful
initializers such as `const value = readSomething();` and declarations with comments
or surrounding same-line code that cannot be safely removed. Explicit types are
preserved using `@as` where necessary.

## Applying fixes on save

The server supports fix-all code actions, but the editor must request them. Prefer
the editor's ordinary **source.fixAll** integration. The `force_autofix` option is
a compatibility workaround using save-time LSP requests; it is not a reason to
accept transformations you have not reviewed.

See [diagnostics](Diagnostics-and-Checks) to understand why an action appears and
[known limits](Known-Limits) for unsupported refactorings.
