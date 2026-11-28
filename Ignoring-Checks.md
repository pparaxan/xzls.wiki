# Ignore extra checks with .xzlsignore

Use `.xzlsignore` when a generated/vendor file should keep completion and navigation
but should not receive XZLS's additional check warnings. Put it at your project root:

```gitignore
# Individual file
src/generated.zig

# Directory and its contents
generated/

# Pattern
vendor/**

# Re-enable checks for this one file
!vendor/our_code.zig
```

The lines beginning with `#` explain the list. They are comments, not ignored paths.
Do not put this content in `xzls.json`: `.xzlsignore` is a separate plain-text file.

## What is disabled

Matching files skip the additional undefined-initialization, unused-declaration,
swallowed-error, eager semantic, resource, style, global-variable-highlight, and
related extra diagnostic paths. Syntax/AST diagnostics and real compiler/build
errors remain visible. File loading, indexing, hover, completion, symbols, rename,
and navigation remain available.

This differs from hiding a file from the editor or preventing it from being compiled.
Your program still imports/builds the file normally. It also differs from disabling
one check in an [`Overrides` block](Project-Configuration).

## Match rules

- A basename such as `generated.zig` can match at any depth below the ignore file.
- A pattern containing `/` is relative to the ignore file's directory.
- A leading `/` anchors the rule to that directory: `/generated/` does not match
  `src/generated/` farther down the tree.
- A trailing `/` matches directories and their contents.
- `*`, `**`, and `?` have the [project-configuration glob meanings](Project-Configuration).
- Use `/` as the separator on every platform. Patterns are case-sensitive.
- Empty lines and `#` comment lines are ignored. Surrounding whitespace is trimmed;
  CRLF line endings are accepted.
- `\#name.zig` and `\!name.zig` start a literal filename with `#` or `!`.
- The last matching rule wins. `!pattern` re-enables checks for matching files.

Nested `.xzlsignore` files apply after their parents. A child file can re-enable
checks for a file inside a directory ignored by a parent: these rules suppress
checks, rather than pruning directory traversal. Do not assume every Git ignore
feature is implemented; character classes and other escape syntax are not supported.

## Updates

Edits/deletion take effect on the next diagnostic check. When the editor sends
file-watch notifications, XZLS also clears/restores the existing extra diagnostics
for open files automatically. You should not need to restart the server.

If a message remains, read its source and text. A syntax/compiler error intentionally
survives `.xzlsignore`. A `// SAFETY:` comment is another, narrower mechanism for a
supported undefined-initialization warning; it does not exclude a whole file.
