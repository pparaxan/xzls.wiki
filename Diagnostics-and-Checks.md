# Diagnostics and checks

A **diagnostic** is a message attached to a place in your source. Editors often draw
a squiggle and put the message in a Problems panel. An error, warning, information
message, and hint have different severities; the editor decides their colors/icons.

Hover the squiggle to read the complete message. Put the cursor there and open
[code actions](Code-Actions-and-Refactoring) when you want to see supported fixes.

## There are several layers

| Layer | What it does | Important limit |
| --- | --- | --- |
| Syntax parsing | Detects malformed Zig/ZON structure | Bad syntax can prevent a region from being understood. |
| AST checking | Uses Zig AST checking, either in-process or with `zig ast-check` | It is not complete compiler semantic analysis. |
| Eager semantic checks | Looks for unresolved names, supported missing members, and argument-count mismatches | Inference is best effort and can be incomplete in generic/dynamic contexts. |
| Extra checks | Looks for unused declarations, swallowed errors, and unsafe `undefined` uses | These are configurable heuristics, not a complete linter/type checker. |
| Resource/style diagnostics | Looks for common missing cleanup and optional style issues | These are separate from the `enable_checks` gate. |
| Build-on-save | Gets compiler/build diagnostics from a project build | It uses the project's saved files/build environment. |

An editor can show messages from several layers at once. Some current diagnostics
still have historical source labels; identify the message itself and the producing
layer rather than assuming all warnings have the same switch.

## `undefined` is not an empty value

`undefined` means you have not supplied a usable value. It is not equivalent to zero,
`null`, or a special sentinel you can compare against. Reading it before initialization
is a bug. If you want “there may be no value,” use a suitable optional type and `null`.

The extra checker warns about supported non-array declarations initialized to
`undefined` without a nearby `SAFETY:` explanation. Explicit array-type initializers
are exempt from that particular warning in the current implementation.

```zig
// SAFETY: This field is assigned before the following read.
var value: u32 = undefined;
value = 42;
```

These are example statements for a function body. A comment does not initialize
anything. The checker currently searches the preceding context for `SAFETY:`;
put a truthful `// SAFETY:` line directly above the declaration. Do not rely on a
comment elsewhere accidentally suppressing another declaration's warning.

Comparisons such as `value == undefined` and `value != undefined` receive a separate
diagnostic. A safety comment does not make those comparisons meaningful.

## Unused declarations

The `orphans` check counts uses of names for supported top-level variable/constant
declarations. It skips public declarations and names starting with `_` in the
current implementation. A warning can help remove forgotten private declarations,
but it is not whole-program reachability analysis. Names shared by unrelated scopes
can confuse a simple count. Zig's own unused-parameter/value diagnostics are separate.

## Swallowed errors

`catch {}` can silently throw away an error; `catch unreachable` can assert that an
error is impossible. XZLS warns about supported empty/unreachable catch forms when
`suppressed_errors` is enabled. Decide whether the error should propagate with `try`,
be handled with a fallback, or deliberately terminate. The offered quick fixes have
different runtime behavior; selecting one is a design choice.

## Eager semantic checking

With `eager_semantic_check`, XZLS checks supported names, member accesses, and calls
without waiting for every body to be used by a compiler build. Method calls account
for an implicit receiver; namespace calls still pass their arguments explicitly.
For example, `std.fmt.bytesToHex(input, .lower)` has two explicit arguments, even
though its first parameter is `anytype`.

An eager diagnostic can be wrong when analysis lacks type/build information. Verify
with the compiler and report a small reproducer instead of changing correct code
merely to silence a false positive.

## Configure or exclude checks

```json
{
    "Diagnostics": {
        "EnableChecks": true,
        "UnsafeUndefined": true,
        "Orphans": false,
        "SuppressedErrors": true,
        "EagerSemanticCheck": true
    }
}
```

`EnableChecks` gates the orphans/suppressed-errors/undefined check family. Eager
checking, style, global-variable highlights, and resource checking have different
paths. Use [settings](Settings-Reference) to choose an exact toggle, a
[path override](Project-Configuration) for selected options, or
[`.xzlsignore`](Ignoring-Checks) to skip all extra checks for matching files.
Syntax/AST diagnostics and compiler/build errors remain visible for ignored files.
