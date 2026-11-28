# Every editor-extension setting

These are the settings contributed by the current XZLS VS Code extension. They are not all keys to paste into `xzls.json`. Keys beginning with `zig.xzls` belong in VS Code settings; the server receives corresponding flat options where applicable. The installed extension version can differ from this source.

For project rules shared across editors, use [project configuration](Project-Configuration). For executable discovery and setup, see [editor setup](Editor-Setup).


## `zig.path`

**Default:** `not set`. **Declared scope:** `machine-overridable`.

Choose the compiler executable. Use zig for PATH lookup, or a real absolute/config-expanded path. XZLS still has its separate executable setting.

## `zig.libPath`

**Default:** `not set`. **Declared scope:** `machine-overridable`.

Override the compiler library directory for the integration. Normally the compiler resolves it. This is not an executable path.

## `zig.version`

**Default:** `not set`. **Declared scope:** `resource`.

Select the Zig compiler version to install. It takes priority over the integration's .zigversion/build.zig.zon version selection. It is not the XZLS release number.

## `zig.formattingProvider`

**Default:** `"xzls"`. **Declared scope:** `resource`.

Choose xzls for server formatting, extension for direct document zig fmt, or off. Use the server for its advertised range/on-type support.

**Allowed values:** `off`, `extension`, `xzls`.

## `zig.testArgs`

**Default:** `["test", "--test-filter", "${filter}", "${path}"]`. **Declared scope:** `VS Code default scope`.

Arguments used by the extension to run tests. ${filter} and ${path} are substitution variables, not literal values to pass to the compiler. For build-based test runs, define and forward a matching -D option in the build script.

## `zig.debugTestArgs`

**Default:** `["test", "${path}", "--test-filter", "${filter}", "--test-no-exec", "-femit-bin=${binaryPath}"]`. **Declared scope:** `VS Code default scope`.

Arguments used to build a debug test binary. ${path}, ${filter}, and ${binaryPath} are substituted by the extension. Custom build workflows must produce the binary the debugger will launch.

## `zig.debugAdapter`

**Default:** `"lldb"`. **Declared scope:** `resource`.

Select the configured debug-adapter command used by the extension. A debugger/debug adapter is a separate tool; this setting does not install every debugger or give XZLS a new debug protocol.

## `zig.buildOnSaveProvider`

**Default:** `"auto"`. **Declared scope:** `resource`.

Choose off, auto, extension, or xzls. auto lets server automatic behavior decide; extension uses a compiler watch task; xzls explicitly enables the server provider. Avoid duplicate build watchers.

**Allowed values:** `off`, `auto`, `extension`, `xzls`.

## `zig.buildOnSaveArgs`

**Default:** `[]`. **Declared scope:** `VS Code default scope`.

Extra build-on-save arguments, used by the selected provider. They can include --build-file when that workflow needs a different build script.

## `zig.buildErrorStyle`

**Default:** `"verbose"`. **Declared scope:** `VS Code default scope`.

Choose verbose, minimal, verboseClear, or minimalClear for build-command error presentation. Clear variants clear the terminal at update boundaries. This is extension/compiler output presentation, not diagnostic suppression.

**Allowed values:** `verbose`, `minimal`, `verboseClear`, `minimalClear`.

## `zig.buildMultilineErrors`

**Default:** `"indent"`. **Declared scope:** `VS Code default scope`.

Choose indent, newline, or none for multiline build-error presentation. It affects how errors print, not whether the program has an error.

**Allowed values:** `indent`, `newline`, `none`.

## `zig.xzls.enabled`

**Default:** `true`. **Declared scope:** `resource`.

Enable or disable starting the language server. A disabled server cannot answer completion, hover, or navigation requests.

## `zig.xzls.path`

**Default:** `""`. **Declared scope:** `machine-overridable`.

Use a custom XZLS executable. An empty value allows PATH discovery and then a release download. Invalid custom paths are reported rather than silently replaced. Supports the integration's configured path expansion such as ~ and workspace variables.

## `zig.xzls.version`

**Default:** `"latest"`. **Declared scope:** `window`.

Select latest or a release tag/version such as v0.3.0 for managed GitHub downloads. This does not change a custom executable or a working PATH binary. Older downloaded versions can lack newer wiki features.

## `zig.xzls.trace.server`

**Default:** `"off"`. **Declared scope:** `window`.

Choose off, messages, or verbose for protocol tracing. Use the XZLS output channel when debugging requests; turn noisy tracing off when finished.

**Allowed values:** `off`, `messages`, `verbose`.

## `zig.xzls.enableSnippets`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `enable_snippets`. Allow template completions rather than only literal names. A template may insert a function call or block and let Tab move through editable placeholders. The editor must support snippets too. Turning this off also removes postfix .as, which needs a destination-type placeholder.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.enableArgumentPlaceholders`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `enable_argument_placeholders`. Let supported function/builtin completion insert editable argument positions. Turn this off if you prefer writing arguments yourself. It does not change what arguments the actual function requires, and placeholders depend on snippet support.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.completionLabelDetails`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `completion_label_details`. Include additional function-signature information in completion labels/details where supported by the client. This is a display/readability choice; it neither changes the source inserted nor proves a suggestion is valid in every context.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.semanticTokens`

**Default:** `"full"`. **Declared scope:** `resource`.

Forwards the server option `semantic_tokens`. Choose full, partial, or none. full provides full semantic-token information; partial limits it to information requiring analysis so an editor grammar can cover the rest; none disables semantic-token output. Theme colors and whether tokens are drawn remain editor decisions.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

**Allowed values:** `none`, `partial`, `full`.

## `zig.xzls.inlayHintsShowVariableTypeHints`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `inlay_hints_show_variable_type_hints`. Show inferred type labels beside supported variable declarations. These labels are drawn by the editor, not added to your source. Some redundant hints are already omitted when the initializer explicitly states the type.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.inlayHintsShowStructLiteralFieldType`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `inlay_hints_show_struct_literal_field_type`. Show field-type hints in supported struct/union literal contexts. A field name tells you which part is being initialized; the hint tells you the type expected there. Unresolved initializers can temporarily lack hints.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.inlayHintsShowParameterName`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `inlay_hints_show_parameter_name`. Show labels naming the parameters associated with call arguments. This can make calls with several numbers or booleans easier to read. The labels do not change Zig call syntax.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.inlayHintsShowBuiltin`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `inlay_hints_show_builtin`. Include supported builtin-call hints. Zig builtins begin with @, such as casts or type operations. This flag affects hints, not whether builtin completion/documentation works.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.inlayHintsExcludeSingleArgument`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `inlay_hints_exclude_single_argument`. Hide parameter-name hints for calls with a single argument. true means exclude those hints, so its name is intentionally negative. Set false if a one-argument call should still show an eligible label.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.inlayHintsHideRedundantParamNames`

**Default:** `false`. **Declared scope:** `resource`.

Forwards the server option `inlay_hints_hide_redundant_param_names`. Hide a parameter label when it repeats the identifier passed as the argument, such as a visual foo: foo. true removes that redundancy; false leaves eligible labels visible.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.inlayHintsHideRedundantParamNamesLastToken`

**Default:** `false`. **Declared scope:** `resource`.

Forwards the server option `inlay_hints_hide_redundant_param_names_last_token`. Hide a parameter label when it repeats the final meaningful identifier/token in a supported argument shape, such as bar.foo or &foo for a parameter named foo. This is broader than the simple-identifier redundancy option.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.hoverShowMemoryLayout`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `hover_show_memory_layout`. Show supported size/alignment/field-offset information in hover documentation. This is useful when thinking about storage, but complex or unresolved/target-dependent layouts still need compiler-authoritative verification. It does not enable a separate memory-layout quick fix.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.eagerSemanticCheck`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `eager_semantic_check`. Run the extra supported name/member/argument-count analysis on function bodies without waiting for them all to be used by a build. This can catch mistakes early, including in otherwise unused code. It is best effort and separate from the enable_checks gate.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.enableChecks`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `enable_checks`. Enable the orphans, suppressed-errors, and unsafe-undefined check family. It is not a universal switch for all diagnostics: syntax/AST checks, eager semantics, resource checking and separately controlled style/highlight paths are distinct. Use .xzlsignore to skip the extra check paths together for a file.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.orphans`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `orphans`. Warn about supported private top-level variable/constant declarations whose names appear unused. The current heuristic skips public declarations and names beginning with _. It counts identifier uses, rather than proving whole-program reachability. Requires enable_checks.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.suppressedErrors`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `suppressed_errors`. Warn about supported catch blocks that discard errors or use unreachable. You should choose propagation, a valid fallback, or deliberate failure based on the API contract. Requires enable_checks; the quick-fix choices do not all preserve the same runtime behavior.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.unsafeUndefined`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `unsafe_undefined`. Warn about supported non-array declarations initialized to undefined without a nearby SAFETY: explanation, and diagnose comparisons with undefined. The comment must explain real initialization; it does not make a value valid. Requires enable_checks. Explicit array-type declarations are currently exempt from the initialization-comment warning.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.warnStyle`

**Default:** `false`. **Declared scope:** `resource`.

Forwards the server option `warn_style`. Enable supported style warnings, including unnecessary ./ in imports and function/type-function naming conventions. This flag is separate from enable_checks. The checker is a guide, not a complete enforcement of every style preference in a project.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.highlightGlobalVarDeclarations`

**Default:** `false`. **Declared scope:** `resource`.

Forwards the server option `highlight_global_var_declarations`. Emit a hint for mutable global declarations, encouraging you to consider const where mutation is unnecessary. It highlights an opportunity; it does not mean all global mutation is illegal. This is a separate flag from enable_checks.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.preferAstCheckAsChildProcess`

**Default:** `true`. **Declared scope:** `resource`.

Forwards the server option `prefer_ast_check_as_child_process`. Prefer running zig ast-check instead of the in-process AST checker when a usable Zig executable is available. This concerns AST checking, not complete compiler semantic analysis. If process spawning is unavailable, the server uses its supported in-process paths.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.builtinPath`

**Default:** `not set`. **Declared scope:** `resource`.

Forwards the server option `builtin_path`. Override the source file for @import("builtin"). Normally XZLS resolves/generates it; a build-specific compatibility config can also supply a builtin path. This is a file path, not its parent directory. Compiler/path settings belong at the workspace root.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## `zig.xzls.globalCachePath`

**Default:** `not set`. **Declared scope:** `resource`.

Forwards the server option `global_cache_path`. Override XZLS's global cache directory used for server data such as generated builtin information; the compiler's package cache also comes from Zig environment information and is a distinct directory concept. The startup default uses the OS cache directory and currently retains a subdirectory named zls. Use Paths.Cache only when you need a custom writable location.

See [the server settings reference](Settings-Reference) for its grouped project spelling and exact scope.

## Current extension commands

Use the command palette if your keymap differs. These command identifiers are useful when making a custom binding.

| Command ID | Displayed action |
| --- | --- |
| `zig.run` | Zig: Run Zig |
| `zig.debug` | Zig: Debug Zig |
| `zig.createProject` | Zig: Create Project |
| `zig.buildStep` | Zig: Run Build Step... |
| `zig.install` | Zig Setup: Install Zig |
| `zig.uninstall` | Zig Setup: Uninstall Zig & XZLS installations |
| `zig.toggleMultilineStringLiteral` | Zig: Toggle Multiline String Literal |
| `zig.insertLineBreakWithoutContinuation` | Zig: Insert Line Break Without Continuation |
| `zig.xzls.enable` | XZLS language server: Enable Language Server |
| `zig.xzls.startRestart` | XZLS language server: Start / Restart Language Server |
| `zig.xzls.stop` | XZLS language server: Stop Language Server |
| `zig.xzls.ssr` | XZLS: Structural Search & Replace (SSR)... |
| `zig.xzls.viewComptime` | XZLS: View Comptime Value/Type |
| `zig.xzls.openOutput` | XZLS language server: Show Language Server Output |

The extension also contributes a Zig problem matcher, build task type, language grammar, JSON-schema association, and default formatter configuration. It supplies entry-point Run/Debug lenses and a test explorer separately from server reference lenses.

## Gram/Zed configuration surfaces

The source integration reads `lsp.xzls.binary.path` and optional binary arguments, otherwise searches PATH or downloads a release when allowed. It inherits the worktree shell environment on supported platforms. The editor controls binary-download permissions and its own hint/CodeLens UI.

`lsp.xzls.settings` and `lsp.xzls.initialization_options` can provide current flat server options. Exact spelling/merging behavior depends on the installed integration version. Use `xzls.json` to avoid making project policy depend on a particular editor plugin.

## Editor-native preferences

`editor.formatOnSave`, format-on-type, inlay-hint visibility, CodeLens visibility, themes, and shortcuts are editor preferences. They are not undocumented XZLS options. The server cannot force an editor to display a disabled hint or bind Ctrl + . to a particular command.
