# Every postfix completion

A postfix completion starts with the expression you already typed and puts a
transformation after a dot. XZLS then rewrites the whole expression when you select
the completion. The suffix is an editing shortcut, not new Zig syntax.

For example, type `answer.ret`, open completion, and choose **return**:

```zig
return answer;
```

Do not leave `answer.return` in the file and expect Zig to understand it. Choose the
completion. XZLS needs a recognizable receiver expression and a nonempty suffix;
some surrounding/incomplete syntax can prevent the transformation from being offered.

## Control flow and cleanup

In this table, `EXPR` means your existing expression. Replace the explanatory
`…` with real code. The editor places the cursor or a placeholder in the generated body.

| Type/select | Generated shape | What you must know |
| --- | --- | --- |
| `EXPR.try` | `try EXPR` | Propagate a possible error to the caller; the enclosing function must permit it. |
| `EXPR.catch` | `EXPR catch \|err\| { … }` | Handle the error. If a value is required, the handler must produce a compatible value or leave the control flow. |
| `EXPR.if` | `if (EXPR) { … }` | The condition must be suitable for an `if`; this template does not automatically capture an optional payload. |
| `EXPR.orelse` | `EXPR orelse …` | Supply a fallback for an optional value. |
| `EXPR.return` | `return EXPR;` | Return the expression from the enclosing function. |
| `EXPR.defer` | `defer EXPR;` | Schedule the expression for when the current scope exits. |
| `EXPR.errdefer` | `errdefer EXPR;` | Schedule it only for an error exit from the scope. |
| `EXPR.switch` | `switch (EXPR) { … }` | Fill in cases and their results/bodies. |
| `EXPR.while` | `while (EXPR) { … }` | Fill in a loop body and make sure the loop can stop. |
| `EXPR.for` | `for (EXPR) \|elem\| { … }` | Iterate over a suitable collection; `elem` is a placeholder name. |

A practical cleanup example is typing `owned.deinit().def` and selecting **defer**
where the receiver is recognized. The resulting statement is:

```zig
defer owned.deinit();
```

`defer` runs on ordinary and error exits. `errdefer` runs only on an error exit.
Choosing the wrong one can leak a resource or release it at the wrong time.
See [resource cleanup](Resource-Cleanup-and-Release-Annotations) before using either
to manage memory, files, or other owned objects.

## Cast and coercion postfixes

A cast changes how a value is represented or interpreted. These templates wrap the
expression in Zig builtins; they do not prove that the conversion is safe.

| Suffix | Expansion | Meaning |
| --- | --- | --- |
| `.as` | `@as(T, EXPR)` | State the desired type `T`; fill in its placeholder. |
| `.intFromFloat` | `@intFromFloat(EXPR)` | Convert a floating-point number to an integer. |
| `.floatFromInt` | `@floatFromInt(EXPR)` | Convert an integer to a floating-point number. |
| `.intCast` | `@intCast(EXPR)` | Convert between integer types when the value fits. |
| `.floatCast` | `@floatCast(EXPR)` | Convert between floating-point types. |
| `.ptrCast` | `@ptrCast(EXPR)` | Convert a pointer type; validity and lifetime remain your responsibility. |
| `.alignCast` | `@alignCast(EXPR)` | Assert the stronger alignment required by the destination type. |
| `.bitCast` | `@bitCast(EXPR)` | Reinterpret the same number of bits as another suitable type. |
| `.truncate` | `@truncate(EXPR)` | Drop high integer bits to fit a smaller integer representation. |

Most of these infer the destination type from context. For example:

```zig
const wide: u32 = 42;
const narrow: u8 = @intCast(wide);
```

In an editing demonstration, `const narrow: u8 = wide.intC<cursor>;` can become
the second declaration after choosing `intCast`.

`.as` needs snippet placeholders and is omitted when snippet support is unavailable.
The other cast wrappers can be plain-text completions. Disabling snippets changes
placeholder behavior; a cast is still subject to Zig's normal type/safety rules.

## If a suffix is missing

Check that your editor is showing the completion menu, the expression before the
dot can be identified, and [snippet completion](Settings-Reference) is enabled when
needed. Postfix suggestions coexist with genuine fields and methods. A similarly
named field is not necessarily the transformation you intended.

The full current postfix catalog is the 10 control/cleanup suffixes and 9 cast
suffixes listed above. There are no implicit auto-import or arbitrary user-defined
postfix templates in the current server.
