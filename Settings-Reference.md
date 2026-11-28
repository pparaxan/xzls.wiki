# Every server setting

This reference covers every option in the current server configuration, including the accepted compatibility field that does nothing. Options below are server settings, not editor key bindings. [Project configuration](Project-Configuration) explains where they go.

`true` enables a boolean option; `false` disables it. `null` generally means automatic/unset. In the current inherited resolver, a null option does not force-clear an earlier non-null override. Omit settings you want to inherit. Arrays replace, rather than append to, inherited arrays.

Root compiler/cache paths, build-process options, and `force_autofix` cannot be used as file-specific overrides. Most other feature flags can be scoped with `Overrides`. `.xzlsignore` takes the extra-check paths out of consideration without turning off editor navigation.

## Quick index

| Flat option | Grouped spelling | Default |
| --- | --- | --- |
| `enable_snippets` | `Completion.Snippets` | `true` |
| `enable_argument_placeholders` | `Completion.ArgumentPlaceholders` | `true` |
| `completion_label_details` | `Completion.LabelDetails` | `true` |
| `enable_build_on_save` | `Build.OnSave` | `null` |
| `build_on_save_args` | `Build.Arguments` | `[]` |
| `semantic_tokens` | `SemanticTokens.Level` | `"full"` |
| `inlay_hints_show_variable_type_hints` | `InlayHints.VariableTypes` | `true` |
| `inlay_hints_show_struct_literal_field_type` | `InlayHints.FieldTypes` | `true` |
| `inlay_hints_show_parameter_name` | `InlayHints.ParameterNames` | `true` |
| `inlay_hints_show_builtin` | `InlayHints.Builtins` | `true` |
| `inlay_hints_exclude_single_argument` | `InlayHints.ExcludeSingleArgument` | `true` |
| `inlay_hints_hide_redundant_param_names` | `InlayHints.HideRedundantParamNames` | `false` |
| `inlay_hints_hide_redundant_param_names_last_token` | `InlayHints.HideRedundantParamNamesLastToken` | `false` |
| `hover_show_memory_layout` | `Hover.ShowMemoryLayout` | `true` |
| `eager_semantic_check` | `Diagnostics.EagerSemanticCheck` | `true` |
| `enable_checks` | `Diagnostics.EnableChecks` | `true` |
| `orphans` | `Diagnostics.Orphans` | `true` |
| `suppressed_errors` | `Diagnostics.SuppressedErrors` | `true` |
| `unsafe_undefined` | `Diagnostics.UnsafeUndefined` | `true` |
| `force_autofix` | Flat only | `false` |
| `warn_style` | `Diagnostics.WarnStyle` | `false` |
| `highlight_global_var_declarations` | `Diagnostics.HighlightGlobalVarDeclarations` | `false` |
| `skip_std_references` | Flat only | `false` |
| `prefer_ast_check_as_child_process` | `Diagnostics.PreferAstCheckAsChildProcess` | `true` |
| `builtin_path` | `Paths.Builtin` | `null` |
| `zig_lib_path` | `Paths.ZigLibrary` | `null` |
| `zig_exe_path` | `Paths.Zig` | `null` |
| `global_cache_path` | `Paths.Cache` | `null` |

## `enable_snippets`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Completion.Snippets`.

Allow template completions rather than only literal names. A template may insert a function call or block and let Tab move through editable placeholders. The editor must support snippets too. Turning this off also removes postfix .as, which needs a destination-type placeholder.

Example flat JSON:

```json
{
    "enable_snippets": true
}
```

Related guide: [completion and snippets](Completion-and-Snippets).

## `enable_argument_placeholders`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Completion.ArgumentPlaceholders`.

Let supported function/builtin completion insert editable argument positions. Turn this off if you prefer writing arguments yourself. It does not change what arguments the actual function requires, and placeholders depend on snippet support.

Example flat JSON:

```json
{
    "enable_argument_placeholders": true
}
```

Related guide: [completion and snippets](Completion-and-Snippets).

## `completion_label_details`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Completion.LabelDetails`.

Include additional function-signature information in completion labels/details where supported by the client. This is a display/readability choice; it neither changes the source inserted nor proves a suggestion is valid in every context.

Example flat JSON:

```json
{
    "completion_label_details": true
}
```

Related guide: [completion and snippets](Completion-and-Snippets).

## `enable_build_on_save`

**Type:** boolean or null. **Default:** `null`. **Scope:** Workspace/process-level.

**Grouped spelling:** `Build.OnSave`.

Control compiler/build diagnostics from project build-on-save. true explicitly enables it; false disables it. The default null selects automatic behavior, which can use a declared check step when supported. Operating-system/compiler watch support affects whether updates are continuous or save-driven. This is not full compiler checking of unsaved text.

Example flat JSON:

```json
{
    "enable_build_on_save": null
}
```

Related guide: [builds and dependencies](Builds-and-Dependencies).

## `build_on_save_args`

**Type:** array of strings. **Default:** `[]`. **Scope:** Workspace/process-level.

**Grouped spelling:** `Build.Arguments`.

Arguments supplied to Zig for build-on-save. For a project exposing a check step, ["check"] is an example; only use steps and -D options your project defines. Arrays replace inherited arrays. These arguments do not configure every metadata-loading/compiler invocation.

Example flat JSON:

```json
{
    "build_on_save_args": []
}
```

Related guide: [builds and dependencies](Builds-and-Dependencies).

## `semantic_tokens`

**Type:** one of `none`, `partial`, `full`. **Default:** `"full"`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `SemanticTokens.Level`.

Choose full, partial, or none. full provides full semantic-token information; partial limits it to information requiring analysis so an editor grammar can cover the rest; none disables semantic-token output. Theme colors and whether tokens are drawn remain editor decisions.

Example flat JSON:

```json
{
    "semantic_tokens": "full"
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `inlay_hints_show_variable_type_hints`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `InlayHints.VariableTypes`.

Show inferred type labels beside supported variable declarations. These labels are drawn by the editor, not added to your source. Some redundant hints are already omitted when the initializer explicitly states the type.

Example flat JSON:

```json
{
    "inlay_hints_show_variable_type_hints": true
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `inlay_hints_show_struct_literal_field_type`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `InlayHints.FieldTypes`.

Show field-type hints in supported struct/union literal contexts. A field name tells you which part is being initialized; the hint tells you the type expected there. Unresolved initializers can temporarily lack hints.

Example flat JSON:

```json
{
    "inlay_hints_show_struct_literal_field_type": true
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `inlay_hints_show_parameter_name`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `InlayHints.ParameterNames`.

Show labels naming the parameters associated with call arguments. This can make calls with several numbers or booleans easier to read. The labels do not change Zig call syntax.

Example flat JSON:

```json
{
    "inlay_hints_show_parameter_name": true
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `inlay_hints_show_builtin`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `InlayHints.Builtins`.

Include supported builtin-call hints. Zig builtins begin with @, such as casts or type operations. This flag affects hints, not whether builtin completion/documentation works.

Example flat JSON:

```json
{
    "inlay_hints_show_builtin": true
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `inlay_hints_exclude_single_argument`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `InlayHints.ExcludeSingleArgument`.

Hide parameter-name hints for calls with a single argument. true means exclude those hints, so its name is intentionally negative. Set false if a one-argument call should still show an eligible label.

Example flat JSON:

```json
{
    "inlay_hints_exclude_single_argument": true
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `inlay_hints_hide_redundant_param_names`

**Type:** boolean. **Default:** `false`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `InlayHints.HideRedundantParamNames`.

Hide a parameter label when it repeats the identifier passed as the argument, such as a visual foo: foo. true removes that redundancy; false leaves eligible labels visible.

Example flat JSON:

```json
{
    "inlay_hints_hide_redundant_param_names": false
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `inlay_hints_hide_redundant_param_names_last_token`

**Type:** boolean. **Default:** `false`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `InlayHints.HideRedundantParamNamesLastToken`.

Hide a parameter label when it repeats the final meaningful identifier/token in a supported argument shape, such as bar.foo or &foo for a parameter named foo. This is broader than the simple-identifier redundancy option.

Example flat JSON:

```json
{
    "inlay_hints_hide_redundant_param_names_last_token": false
}
```

Related guide: [inlay hints and highlighting](Inlay-Hints-and-Highlighting).

## `hover_show_memory_layout`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Hover.ShowMemoryLayout`.

Show supported size/alignment/field-offset information in hover documentation. This is useful when thinking about storage, but complex or unresolved/target-dependent layouts still need compiler-authoritative verification. It does not enable a separate memory-layout quick fix.

Example flat JSON:

```json
{
    "hover_show_memory_layout": true
}
```

Related guide: [comptime and memory layout](Comptime-and-Memory-Layout).

## `eager_semantic_check`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.EagerSemanticCheck`.

Run the extra supported name/member/argument-count analysis on function bodies without waiting for them all to be used by a build. This can catch mistakes early, including in otherwise unused code. It is best effort and separate from the enable_checks gate.

Example flat JSON:

```json
{
    "eager_semantic_check": true
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `enable_checks`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.EnableChecks`.

Enable the orphans, suppressed-errors, and unsafe-undefined check family. It is not a universal switch for all diagnostics: syntax/AST checks, eager semantics, resource checking and separately controlled style/highlight paths are distinct. Use .xzlsignore to skip the extra check paths together for a file.

Example flat JSON:

```json
{
    "enable_checks": true
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `orphans`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.Orphans`.

Warn about supported private top-level variable/constant declarations whose names appear unused. The current heuristic skips public declarations and names beginning with _. It counts identifier uses, rather than proving whole-program reachability. Requires enable_checks.

Example flat JSON:

```json
{
    "orphans": true
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `suppressed_errors`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.SuppressedErrors`.

Warn about supported catch blocks that discard errors or use unreachable. You should choose propagation, a valid fallback, or deliberate failure based on the API contract. Requires enable_checks; the quick-fix choices do not all preserve the same runtime behavior.

Example flat JSON:

```json
{
    "suppressed_errors": true
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `unsafe_undefined`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.UnsafeUndefined`.

Warn about supported non-array declarations initialized to undefined without a nearby SAFETY: explanation, and diagnose comparisons with undefined. The comment must explain real initialization; it does not make a value valid. Requires enable_checks. Explicit array-type declarations are currently exempt from the initialization-comment warning.

Example flat JSON:

```json
{
    "unsafe_undefined": true
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `force_autofix`

**Type:** boolean. **Default:** `false`. **Scope:** Workspace/process-level.

**Grouped spelling:** none; use the flat key.

Compatibility workaround for clients lacking normal source.fixAll-on-save support. Depending on client capabilities it uses willSaveWaitUntil or an apply-edit request after save. Prefer native fix-all support when available. It is process-wide and has no grouped alias; do not put it in file Overrides.

Example flat JSON:

```json
{
    "force_autofix": false
}
```

Related guide: [code actions and refactoring](Code-Actions-and-Refactoring).

## `warn_style`

**Type:** boolean. **Default:** `false`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.WarnStyle`.

Enable supported style warnings, including unnecessary ./ in imports and function/type-function naming conventions. This flag is separate from enable_checks. The checker is a guide, not a complete enforcement of every style preference in a project.

Example flat JSON:

```json
{
    "warn_style": false
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `highlight_global_var_declarations`

**Type:** boolean. **Default:** `false`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.HighlightGlobalVarDeclarations`.

Emit a hint for mutable global declarations, encouraging you to consider const where mutation is unnecessary. It highlights an opportunity; it does not mean all global mutation is illegal. This is a separate flag from enable_checks.

Example flat JSON:

```json
{
    "highlight_global_var_declarations": false
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `skip_std_references`

**Type:** boolean. **Default:** `false`. **Scope:** Accepted compatibility field; unused.

**Grouped spelling:** none; use the flat key.

Compatibility field with no current effect. Do not expect it to exclude the standard library from reference searches. It remains in the accepted configuration, so it is listed here explicitly rather than advertised as a working feature.

Example flat JSON:

```json
{
    "skip_std_references": false
}
```

Related guide: [known limits](Known-Limits).

## `prefer_ast_check_as_child_process`

**Type:** boolean. **Default:** `true`. **Scope:** Feature option; file overrides supported.

**Grouped spelling:** `Diagnostics.PreferAstCheckAsChildProcess`.

Prefer running zig ast-check instead of the in-process AST checker when a usable Zig executable is available. This concerns AST checking, not complete compiler semantic analysis. If process spawning is unavailable, the server uses its supported in-process paths.

Example flat JSON:

```json
{
    "prefer_ast_check_as_child_process": true
}
```

Related guide: [diagnostics and checks](Diagnostics-and-Checks).

## `builtin_path`

**Type:** string path or null. **Default:** `null`. **Scope:** Workspace/process-level.

**Grouped spelling:** `Paths.Builtin`.

Override the source file for @import("builtin"). Normally XZLS resolves/generates it; a build-specific compatibility config can also supply a builtin path. This is a file path, not its parent directory. Compiler/path settings belong at the workspace root.

Example flat JSON:

```json
{
    "builtin_path": null
}
```

Related guide: [builds and dependencies](Builds-and-Dependencies).

## `zig_lib_path`

**Type:** string path or null. **Default:** `null`. **Scope:** Workspace/process-level.

**Grouped spelling:** `Paths.ZigLibrary`.

Override Zig's library directory, normally resolved from the configured compiler. This directory contains the standard library; it is not the Zig executable and not your project's src directory. Keep it compatible with the actual compiler.

Example flat JSON:

```json
{
    "zig_lib_path": null
}
```

Related guide: [installation](Installation).

## `zig_exe_path`

**Type:** string path or null. **Default:** `null`. **Scope:** Workspace/process-level.

**Grouped spelling:** `Paths.Zig`.

Override the Zig executable used by XZLS. If unset, discovery can search PATH. Point to zig/zig.exe itself, not the enclosing folder. One server uses one toolchain; different projects requiring incompatible toolchains should have separate server processes.

Example flat JSON:

```json
{
    "zig_exe_path": null
}
```

Related guide: [installation](Installation).

## `global_cache_path`

**Type:** string path or null. **Default:** `null`. **Scope:** Workspace/process-level.

**Grouped spelling:** `Paths.Cache`.

Override XZLS's global cache directory used for server data such as generated builtin information; the compiler's package cache also comes from Zig environment information and is a distinct directory concept. The startup default uses the OS cache directory and currently retains a subdirectory named zls. Use Paths.Cache only when you need a custom writable location.

Example flat JSON:

```json
{
    "global_cache_path": null
}
```

Related guide: [builds and dependencies](Builds-and-Dependencies).
