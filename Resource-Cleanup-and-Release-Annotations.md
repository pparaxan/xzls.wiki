# Resource cleanup and release annotations

A **resource** is something you acquire and must eventually release: allocated
memory, an open file, a directory handle, or a held lock. If you forget the release,
the program can waste memory, leave files open, or keep another operation waiting.
XZLS has extra diagnostics that look for common cleanup mistakes.

## Put cleanup next to acquisition

For an allocation inside a function:

```zig
const buffer = try allocator.alloc(u8, 128);
defer allocator.free(buffer);
```

`allocator` is a value of type `std.mem.Allocator`. `try` propagates allocation
failure. `defer` schedules the release for the end of the current scope. The cleanup
does not happen on the line where you write `defer`.

Use `allocator.destroy(pointer)` for a matching `allocator.create(Type)` allocation.
Use the release operation appropriate to the API; do not substitute `free` for every
resource. Files/directories generally need `close`; locks need `unlock`.

## Tell XZLS which function releases your object

Put a `[release]:` annotation in the **creating function's documentation**:

```zig
const std = @import("std");

const Text = struct {
    allocator: std.mem.Allocator,
    bytes: []u8,

    /// Make an owned copy of text. The caller must release it.
    /// [release]: [deinit]
    pub fn create(allocator: std.mem.Allocator, input: []const u8) !Text {
        return .{
            .allocator = allocator,
            .bytes = try allocator.dupe(u8, input),
        };
    }

    /// Release the owned text. Do not use the bytes afterward.
    pub fn deinit(self: *Text) void {
        self.allocator.free(self.bytes);
    }
};

test "owned text has cleanup" {
    var text = try Text.create(std.testing.allocator, "hello");
    defer text.deinit();
    try std.testing.expectEqualStrings("hello", text.bytes);
}
```

This is a complete test file. Run it with `zig test filename.zig` after saving it.
The annotation associates `Text.create` with a release function named `deinit`.
It does not generate `deinit`, add `defer`, free memory automatically, or change
Zig's ownership rules. You still write and call the release function.

`var text` is used because `deinit` takes a mutable pointer, `*Text`.
The `defer` runs after the assertion, including if that assertion returns an error.

## Accepted annotation forms

The current parser accepts a release function name after the exact marker `[release]:`:

```zig
/// [release]: deinit
/// [release]: [deinit]
/// [release]: [deinit()]
/// [release]: [deinit](Text.zig)
```

Use **one** of these on an initializer, not all four. The optional file path can also
serve as a documentation-link convention, but the resource diagnostic currently
extracts the release **name**. It does not prove that a path identifies the correct
release implementation. Avoid qualified release names when a simple name suffices.

The annotation is stripped from ordinary hover prose. Write a human-readable
ownership sentence above it so someone using a plain editor still understands the API.

## What the checker recognizes

It examines supported `const` and `var` initializers/assignments inside functions,
including calls wrapped by `try`, `catch`, or related wrappers in supported cases.
Allocator acquisition names include `alloc`, `allocSentinel`, `allocWithOptions`,
`create`, `dupe`, `dupeZ`, and `dupeSentinel`. A function named `create` alone is not
enough: the checker tries to distinguish allocator calls from unrelated build/factory APIs.

It also recognizes certain file/directory acquisition names and lock calls. Some
locking patterns may not be covered, especially APIs returning `void` without a
tracked variable. Cleanup recognition includes method calls such as `value.deinit()`
and free-function calls such as `release(value)` or `release(&value)` in supported
forms. A return containing the tracked variable can be treated as ownership transfer.

This is a syntax/name-based heuristic, **not a proof of all control-flow paths**.
A release somewhere in a function may satisfy it even if a particular branch leaks.
Conversely, helper functions, ownership wrappers, aliasing, and arena-wide cleanup
can be correct while still being difficult to recognize. Inspect the program's actual
lifetime behavior and use tests/allocator diagnostics too.

## `defer` versus `errdefer`

`defer` runs whenever the scope exits. `errdefer` runs when the scope exits with an
error. A constructor that transfers ownership on success often needs `errdefer` for
cleanup of partially constructed state; ordinary users of an owned object commonly
use `defer`. XZLS recognizing a release call does not establish that you chose the
right lifetime or scope.

To exclude a generated/vendor file from these extra checks, use
[`.xzlsignore`](Ignoring-Checks). The `enable_checks` toggle controls a different
group of diagnostics; it is not the resource-check master switch.
