# Project configuration with xzls.json

Create a file named `xzls.json` in your project folder. XZLS discovers project files
automatically by looking in parent directories of the source file. You can commit
this file so everyone opening the project shares its preferences without importing
an editor-specific settings file.

## Start small

```json
{
    "$schema": "https://raw.githubusercontent.com/pparaxan/xzls/master/schema.json",
    "Diagnostics": {
        "UnsafeUndefined": false,
        "Orphans": false
    }
}
```

JSON uses quoted property names, `true`/`false` booleans, arrays in `[]`, and objects
in `{}`. Put commas between entries, not after the last one. Standard JSON does not
allow comments or trailing commas. The `$schema` line is for your JSON language
server's completion/validation, not a setting that starts XZLS.

## Groups and flat names

These two blocks express the same option:

```json
{ "Diagnostics": { "UnsafeUndefined": false } }
```

```json
{ "unsafe_undefined": false }
```

Groups organize related controls. Legacy flat names remain useful in editor LSP
settings. Use either spelling for an option within a block, not both: a duplicate
flat/grouped definition is rejected. Group and property names are case-sensitive.

| Group | Examples |
| --- | --- |
| `Diagnostics` | `EnableChecks`, `UnsafeUndefined`, `Orphans`, `SuppressedErrors`, `EagerSemanticCheck`, `WarnStyle`, `HighlightGlobalVarDeclarations`, `PreferAstCheckAsChildProcess` |
| `Completion` | `Snippets`, `ArgumentPlaceholders`, `LabelDetails` |
| `Hover` | `ShowMemoryLayout` |
| `InlayHints` | `VariableTypes`, `FieldTypes`, `ParameterNames`, `Builtins`, `ExcludeSingleArgument`, `HideRedundantParamNames`, `HideRedundantParamNamesLastToken` |
| `SemanticTokens` | `Level` |
| `Build` | `OnSave`, `Arguments` |
| `Paths` | `Zig`, `ZigLibrary`, `Builtin`, `Cache` |

[Every setting](Settings-Reference) explains types, defaults, and consequences.
The flat `force_autofix` compatibility option has no grouped alias. The old
`skip_std_references` field is accepted but currently unused; it has no useful effect.

## Inheritance

Suppose your tree contains:

```text
project/
  xzls.json
  src/
    application.zig
    generated/
      xzls.json
      bindings.zig
```

For `bindings.zig`, parent settings apply first and the nested file applies afterward.
An omitted field inherits the earlier value. Arrays replace earlier arrays; they
are not appended automatically. Files outside `generated/` do not inherit that
directory's settings.

The configuration priority is built-in/global settings, editor settings, discovered
project files from outer to inner, then an explicit `--config-path` startup file.
Project files deliberately override editor defaults. An explicit startup file uses
the startup configuration's defaults too, so prefer automatic discovery when you
want ordinary per-directory inheritance and scoped project rules.

## Apply options only to matching files

```json
{
    "Diagnostics": { "UnsafeUndefined": true },
    "Overrides": [
        {
            "If": {
                "PathMatch": ["generated/**", "vendor/**"],
                "PathExclude": ["vendor/our_code/**"]
            },
            "Diagnostics": {
                "UnsafeUndefined": false,
                "Orphans": false
            },
            "InlayHints": { "ParameterNames": false }
        }
    ]
}
```

`If` belongs inside an `Overrides` entry. `PathMatch` and `PathExclude` are arrays
of strings, not a single string. A rule matches any `PathMatch` pattern and none of
its `PathExclude` patterns. Omitting `PathMatch` matches all files; an empty array
matches none. Rules apply in order, so a later matching rule wins within the file.
Nested project configuration still has priority over its parent.

These are **glob patterns**, not regular expressions:

- `*` matches within one directory.
- `**` can span directories; `**/*.zig` includes files at the current level too.
- `?` matches one non-separator position.
- Patterns are relative to the configuration file and use `/` on all platforms.
- Matching is case-sensitive. Character classes/regular-expression syntax are not
  additional supported pattern features.

Compiler paths, build-on-save process controls, and `force_autofix` are not permitted
inside file-specific overrides. Put process settings in the workspace root.
One running server uses one compiler/library/cache set; use separate servers for
projects needing different Zig toolchains. Ordinary feature flags can vary by file
and across roots. Build-on-save preferences apply to workspace roots.

## Relative paths and reloads

```json
{
    "Paths": {
        "Zig": "toolchains/zig/zig",
        "Builtin": "generated/builtin.zig"
    }
}
```

Paths are relative to the file declaring them. They must refer to the actual
executable/library/builtin/cache item, not a placeholder copied from a guide.
The normal automatic Zig/PATH discovery is easier when no override is needed.

Feature settings are read on requests, with parsed files cached by content hash.
File-watch notifications also reload workspace settings and request refreshes for
supported hints/highlighting, and regenerate open-file diagnostics. Removing a file
restores inherited preferences. Without file-watch support, feature requests still
observe changes, but process-wide changes can require a restart.

Project-file parsing rejects unsupported keys, misspellings, invalid value types,
and duplicate flat/group definitions. A JSON language server can show these problems
as you edit. XZLS also reports loading errors; a broken config is not a reason to
assume a missing completion was caused by your Zig code.

## JSON autocomplete

XZLS does not become a JSON language server. Enable your editor's JSON integration
and use the `$schema` URL above. A local checkout can instead use a relative schema
path, such as `"../xzls/schema.json"` for a sibling repository. Published URLs reflect
the schema committed/pushed to that branch; a new local feature may need its local schema.

The XZLS VS Code extension bundles/associates the schema with `xzls.json`, so it can
offer key completion, enum choices, documentation, and validation offline. Gram/Zed
needs a working JSON language server; disabled JSON-server installation cannot be
fixed just by adding `$schema`.
