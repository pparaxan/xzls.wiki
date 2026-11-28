# Feature history and coverage

This edition reviews **all 96 commits**, from the initial source commit `05fd03a` through `b8f5b03`. The initial commit contains an entire implementation, so the first row is not treated as a tiny empty baseline. Its feature handlers, snippets, diagnostics, annotations and tests are included in the topic guides. Later changes are checked against the current source rather than assumed to remain available forever.

History is evidence, not a second set of installation instructions. Use the current guide linked from each row. Removed interfaces are identified explicitly. Cosmetic, API-migration, test, build and reliability commits are included so the coverage does not silently stop at feature-named commits.

## Current feature inventory

| Surface | Where it is explained | Source/test evidence |
| --- | --- | --- |
| Completion, contextual expected types, generics, switch/error/payload handling | [Completion and Snippets](Completion-and-Snippets) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/completions.zig) |
| All top-level, statement and keyword snippet labels | [Completion and Snippets](Completion-and-Snippets) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/snippets.zig) |
| All 19 postfix suffixes | [Postfix Completions](Postfix-Completions) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/completions.zig) |
| Current quick fixes, fix-all, annotation movement and conservative refactoring | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/code_actions.zig) |
| Extract variable/function and inline literal limits | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/refactor.zig) |
| Doc comments, symbol/file links, module/keyword/builtin hover | [Hover and Documentation](Hover-and-Documentation) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/hover.zig) |
| Resource acquisition/release heuristics and release annotations | [Resource Cleanup and Release Annotations](Resource-Cleanup-and-Release-Annotations) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/diagnostics.zig) |
| Parse/AST, eager, extra/style/resource diagnostics | [Diagnostics and Checks](Diagnostics-and-Checks) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/diagnostics.zig) |
| Definition/type definition/references/rename/call hierarchy/symbols | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/Server.zig) |
| Lazy function reference-count lenses | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/code_lens.zig) |
| Relative import edits during file/folder renames | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/file_operations.zig) |
| Hints and semantic highlighting | [Inlay Hints and Highlighting](Inlay-Hints-and-Highlighting) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/inlay_hints.zig) |
| Document/range/on-type formatting | [Formatting](Formatting) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/formatting.zig) |
| Comptime and memory-layout inspections | [Comptime and Memory Layout](Comptime-and-Memory-Layout) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/Server.zig) |
| Structural search/replace and its matcher limits | [Structural Search and Replace](Structural-Search-and-Replace) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/features/ssr.zig) |
| Build metadata, dependency paths and recovery | [Builds and Dependencies](Builds-and-Dependencies) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/bsp.zig) |
| Project discovery, inheritance, path overrides and alias groups | [Project Configuration](Project-Configuration) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/project_config.zig) |
| Every server setting and default | [Settings Reference](Settings-Reference) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/tools/config.json) |
| Ignore-file matching and preservation of language features | [Ignoring Checks](Ignoring-Checks) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/src/check_ignore.zig) |
| Queued changes and lifecycle/recovery regression coverage | [Troubleshooting](Troubleshooting) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/tests/lifecycle.zig) |
| ZON field/import completion, package-field hover | [Completion and Snippets](Completion-and-Snippets) | [Source](https://github.com/pparaxan/xzls/blob/b8f5b03/tests/lsp_features/completion.zig) |

The editor-extension reference was checked separately against the current sibling VS Code extension manifest: all 37 contributed setting keys and all contributed commands are covered. Server settings and extension settings are different catalogs.

## Every commit in order

| Commit | Change reviewed | Guide | Current interpretation |
| --- | --- | --- | --- |
| [05fd03a](https://github.com/pparaxan/xzls/commit/05fd03a) | Initial source: editing/navigation, completion/snippets/postfixes, diagnostics, documentation links, cleanup annotations, inspections and SSR. | [Home](Home) | Baseline; current behavior documented by topic |
| [f8510ba](https://github.com/pparaxan/xzls/commit/f8510ba) | README.md: Update image from .forgejo/ to .github/. | [Home](Home) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [5df53b2](https://github.com/pparaxan/xzls/commit/5df53b2) | README.md: Add a spacing before the closing statement for Features. | [Home](Home) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [2f017e6](https://github.com/pparaxan/xzls/commit/2f017e6) | Use XZLS branding in startup logs. | [Troubleshooting](Troubleshooting) | Maintenance |
| [e051c03](https://github.com/pparaxan/xzls/commit/e051c03) | README.md: For the AI notice, specific that commits are generated via llms. | [Home](Home) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [0a6d471](https://github.com/pparaxan/xzls/commit/0a6d471) | src/features/diagnostics.zig: Remove dead space. | [Diagnostics and Checks](Diagnostics-and-Checks) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [50c6b20](https://github.com/pparaxan/xzls/commit/50c6b20) | Update enum-conversion API in navigation. | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | Compatibility |
| [aaeb4d9](https://github.com/pparaxan/xzls/commit/aaeb4d9) | Update enum-conversion API in hover. | [Hover and Documentation](Hover-and-Documentation) | Compatibility |
| [b0f98cc](https://github.com/pparaxan/xzls/commit/b0f98cc) | Update enum-conversion API in analysis. | [Completion and Snippets](Completion-and-Snippets) | Compatibility |
| [76f7684](https://github.com/pparaxan/xzls/commit/76f7684) | Remove auto-import completion. | [Known Limits](Known-Limits) | Removed; ordinary import completion remains |
| [abac7de](https://github.com/pparaxan/xzls/commit/abac7de) | Expose the custom commands via workspace/executeCommand. | [Server Commands and Protocol](Server-Commands-and-Protocol) | Current behavior or regression coverage |
| [6985ad5](https://github.com/pparaxan/xzls/commit/6985ad5) | Expose the features as code actions and showMessage notifications. | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | Current behavior or regression coverage |
| [734a2fd](https://github.com/pparaxan/xzls/commit/734a2fd) | Remove package-graph protocol functionality. | [Known Limits](Known-Limits) | Removed |
| [a227f19](https://github.com/pparaxan/xzls/commit/a227f19) | Fix build.zig.zon autocomplete from replacing the . when starting. | [Builds and Dependencies](Builds-and-Dependencies) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [788fdb4](https://github.com/pparaxan/xzls/commit/788fdb4) | Change general configuration discovery naming. | [Project Configuration](Project-Configuration) | Superseded by current discovery implementation |
| [c6bb19b](https://github.com/pparaxan/xzls/commit/c6bb19b) | Fix an bug where XZLS will crash when using the "View Comptime" feature on something that isn't comptime. | [Comptime and Memory Layout](Comptime-and-Memory-Layout) | Current behavior or regression coverage |
| [edb0cd2](https://github.com/pparaxan/xzls/commit/edb0cd2) | Add a fallback for associating files with build modules when import traversal is inconclusive. | [Builds and Dependencies](Builds-and-Dependencies) | Conservative fallback |
| [324991a](https://github.com/pparaxan/xzls/commit/324991a) | Remove dedicated memory-layout/value-comment code actions. | [Comptime and Memory Layout](Comptime-and-Memory-Layout) | Menu actions removed; hover/advanced layout protocol remain |
| [d9dce50](https://github.com/pparaxan/xzls/commit/d9dce50) | Remove the remaining package-graph action. | [Known Limits](Known-Limits) | Removed |
| [c7f986f](https://github.com/pparaxan/xzls/commit/c7f986f) | Offer try/panic catch alternatives and SAFETY comments. | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | Available in supported contexts |
| [c9400a7](https://github.com/pparaxan/xzls/commit/c9400a7) | Update the JSON config schema to the 12/2020 draft. | [Project Configuration](Project-Configuration) | Current behavior or regression coverage |
| [8da6088](https://github.com/pparaxan/xzls/commit/8da6088) | Enable hover memory layout to true. | [Hover and Documentation](Hover-and-Documentation) | Current behavior or regression coverage |
| [15bbc00](https://github.com/pparaxan/xzls/commit/15bbc00) | README.md: Remove the Memory layout inspection point under Features. | [Home](Home) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [efab7a4](https://github.com/pparaxan/xzls/commit/efab7a4) | Update schema branding descriptions. | [Project Configuration](Project-Configuration) | Documentation |
| [c94e278](https://github.com/pparaxan/xzls/commit/c94e278) | Update generated configuration descriptions. | [Settings Reference](Settings-Reference) | Documentation |
| [11c998a](https://github.com/pparaxan/xzls/commit/11c998a) | Add the Eager Semantic check in schema.json. | [Project Configuration](Project-Configuration) | Current behavior or regression coverage |
| [6404010](https://github.com/pparaxan/xzls/commit/6404010) | Add the Eager Semantic check in src/Config.zig. | [Project Configuration](Project-Configuration) | Current behavior or regression coverage |
| [da21b75](https://github.com/pparaxan/xzls/commit/da21b75) | Remove auto import on completion in src/tools/config.json. | [Project Configuration](Project-Configuration) | Current behavior or regression coverage |
| [11818f7](https://github.com/pparaxan/xzls/commit/11818f7) | Remove auto_import_on_completion and duplicate eager_semantic_check in src/Config. | [Project Configuration](Project-Configuration) | Current behavior or regression coverage |
| [54dbe1a](https://github.com/pparaxan/xzls/commit/54dbe1a) | Extend eager analysis and extra diagnostic coverage. | [Diagnostics and Checks](Diagnostics-and-Checks) | Current supported subset described |
| [4f1b049](https://github.com/pparaxan/xzls/commit/4f1b049) | Update some Diagnostics message. | [Diagnostics and Checks](Diagnostics-and-Checks) | Current behavior or regression coverage |
| [f76bf6b](https://github.com/pparaxan/xzls/commit/f76bf6b) | Make hover tolerate unsupported/unexpected declaration shapes. | [Troubleshooting](Troubleshooting) | Robustness |
| [f32cdfc](https://github.com/pparaxan/xzls/commit/f32cdfc) | build.zig.zon: Restart version to 0.1.0. | [Builds and Dependencies](Builds-and-Dependencies) | Version/release metadata |
| [e19cd11](https://github.com/pparaxan/xzls/commit/e19cd11) | Add Tests CI. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [69cc515](https://github.com/pparaxan/xzls/commit/69cc515) | Add Artifacts CI. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [8a0f0f2](https://github.com/pparaxan/xzls/commit/8a0f0f2) | Update some more Diagnostic messages. | [Diagnostics and Checks](Diagnostics-and-Checks) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [e480b68](https://github.com/pparaxan/xzls/commit/e480b68) | Resource leak detection now checks both const and var allocations. | [Resource Cleanup and Release Annotations](Resource-Cleanup-and-Release-Annotations) | Current behavior or regression coverage |
| [c1db8c4](https://github.com/pparaxan/xzls/commit/c1db8c4) | Clean up build definitions and executable/module naming. | [Development](Development) | Maintenance |
| [b30ad31](https://github.com/pparaxan/xzls/commit/b30ad31) | Use the XZLS public module name in source/tests. | [Development](Development) | Maintenance |
| [afce200](https://github.com/pparaxan/xzls/commit/afce200) | Update some more stuff like 8a0f0f2 for code actions. | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | Current behavior or regression coverage |
| [ccf79b2](https://github.com/pparaxan/xzls/commit/ccf79b2) | Remove the obsolete module entry point. | [Development](Development) | Maintenance |
| [5072c4f](https://github.com/pparaxan/xzls/commit/5072c4f) | Update tests to latest commit. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [1bfcae7](https://github.com/pparaxan/xzls/commit/1bfcae7) | CI[Artifacts]: Remove the tests step. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [e3da24a](https://github.com/pparaxan/xzls/commit/e3da24a) | for/while loop peer type resolution and @typeInfo type inference. | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [92e274b](https://github.com/pparaxan/xzls/commit/92e274b) | Improve signature help for methods and function aliases. | [Completion and Snippets](Completion-and-Snippets) | Available when callable types resolve |
| [90cf8d3](https://github.com/pparaxan/xzls/commit/90cf8d3) | Module documentation hover. | [Hover and Documentation](Hover-and-Documentation) | Current behavior or regression coverage |
| [828b38c](https://github.com/pparaxan/xzls/commit/828b38c) | Misclassification of modules named build.zig. | [Builds and Dependencies](Builds-and-Dependencies) | Current behavior or regression coverage |
| [42255a8](https://github.com/pparaxan/xzls/commit/42255a8) | Add some context aware snippets and some dot completion in switch (err). | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [9bc2533](https://github.com/pparaxan/xzls/commit/9bc2533) | References and renaming in asm blocks. | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | Current behavior or regression coverage |
| [1e84e54](https://github.com/pparaxan/xzls/commit/1e84e54) | Update xzls to v0.2.0. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [f4a05a3](https://github.com/pparaxan/xzls/commit/f4a05a3) | Start the release of v0.3.0. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [75c8cc9](https://github.com/pparaxan/xzls/commit/75c8cc9) | zig fmt. | [Formatting](Formatting) | Current behavior or regression coverage |
| [abcbcda](https://github.com/pparaxan/xzls/commit/abcbcda) | Fix argument count diagnostics for method calls. | [Diagnostics and Checks](Diagnostics-and-Checks) | Current behavior or regression coverage |
| [cc8ce89](https://github.com/pparaxan/xzls/commit/cc8ce89) | Fix indentation of multiline function hover signatures. | [Hover and Documentation](Hover-and-Documentation) | Current behavior or regression coverage |
| [e8565fa](https://github.com/pparaxan/xzls/commit/e8565fa) | Infer error unions from orelse error values. | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [6931fae](https://github.com/pparaxan/xzls/commit/6931fae) | Follow function return types in type definition navigation. | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | Current behavior or regression coverage |
| [9ea7eda](https://github.com/pparaxan/xzls/commit/9ea7eda) | Hide redundant type hints for explicitly typed initializers. | [Inlay Hints and Highlighting](Inlay-Hints-and-Highlighting) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [3668075](https://github.com/pparaxan/xzls/commit/3668075) | Cover completions on conditional packed struct types. | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [2855a72](https://github.com/pparaxan/xzls/commit/2855a72) | Preallocate normalized function signature storage. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [3e4840c](https://github.com/pparaxan/xzls/commit/3e4840c) | Complete partial initializers passed to std.mem.zeroInit. | [Development](Development) | Current behavior or regression coverage |
| [a6e5b9b](https://github.com/pparaxan/xzls/commit/a6e5b9b) | Add refactor to move initializer types to variable annotations. | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | Current behavior or regression coverage |
| [6508bd0](https://github.com/pparaxan/xzls/commit/6508bd0) | Complete members of multiline call results. | [Completion and Snippets](Completion-and-Snippets) | Available when the return type resolves |
| [91eb3aa](https://github.com/pparaxan/xzls/commit/91eb3aa) | Add postfix completions for casts and type coercion. | [Diagnostics and Checks](Diagnostics-and-Checks) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [164ee96](https://github.com/pparaxan/xzls/commit/164ee96) | Show language reference documentation when hovering keywords. | [Hover and Documentation](Hover-and-Documentation) | Current behavior or regression coverage |
| [5e51607](https://github.com/pparaxan/xzls/commit/5e51607) | Verify syntax diagnostics clear after multiline edits. | [Diagnostics and Checks](Diagnostics-and-Checks) | Current behavior or regression coverage |
| [64768da](https://github.com/pparaxan/xzls/commit/64768da) | Clarify implementation comments for multiline completion. | [Completion and Snippets](Completion-and-Snippets) | Maintenance |
| [65fd23e](https://github.com/pparaxan/xzls/commit/65fd23e) | Preserve editor features while struct fields are incomplete. | [Troubleshooting](Troubleshooting) | Current behavior or regression coverage |
| [062d649](https://github.com/pparaxan/xzls/commit/062d649) | Recover incomplete switch cases and their completions. | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [bb5e0a6](https://github.com/pparaxan/xzls/commit/bb5e0a6) | Cover nested completions with a missing semicolon. | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [657ac86](https://github.com/pparaxan/xzls/commit/657ac86) | Retain editor context around unfinished initializer values. | [Troubleshooting](Troubleshooting) | Current behavior or regression coverage |
| [11f6068](https://github.com/pparaxan/xzls/commit/11f6068) | Coalesce queued document edits before semantic diagnostics. | [Diagnostics and Checks](Diagnostics-and-Checks) | Current behavior or regression coverage |
| [60c6088](https://github.com/pparaxan/xzls/commit/60c6088) | Batch queued text changes into one parse per document update. | [Development](Development) | Current behavior or regression coverage |
| [464a0bb](https://github.com/pparaxan/xzls/commit/464a0bb) | Infer nested generic wrapper fields from callsite arguments. | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [203f6f4](https://github.com/pparaxan/xzls/commit/203f6f4) | Align code action tests with current user facing messages. | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [94c3eb3](https://github.com/pparaxan/xzls/commit/94c3eb3) | Use allocator print instead of deprecated allocPrint. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [2482457](https://github.com/pparaxan/xzls/commit/2482457) | Update the main snippet to std.process.Init. | [Completion and Snippets](Completion-and-Snippets) | Current snippet catalog |
| [e5bdcc4](https://github.com/pparaxan/xzls/commit/e5bdcc4) | Wire linker selection to the chosen compiler backend. | [Development](Development) | Build compatibility |
| [2e419ed](https://github.com/pparaxan/xzls/commit/2e419ed) | Start the release of v0.4.0. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [c138a27](https://github.com/pparaxan/xzls/commit/c138a27) | Expand initializer completions to generic functions and equality checks. | [Completion and Snippets](Completion-and-Snippets) | Current behavior or regression coverage |
| [c397462](https://github.com/pparaxan/xzls/commit/c397462) | Resolve dependency build APIs for build script autocomplete. | [Builds and Dependencies](Builds-and-Dependencies) | Current behavior or regression coverage |
| [f1f1762](https://github.com/pparaxan/xzls/commit/f1f1762) | Resolve declared module paths without filename or machine specific assumptions. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [669b9ea](https://github.com/pparaxan/xzls/commit/669b9ea) | Support selected line and on type formatting. | [Formatting](Formatting) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [38500f3](https://github.com/pparaxan/xzls/commit/38500f3) | Update relative imports when files and folders are renamed. | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | Current behavior or regression coverage |
| [853c0db](https://github.com/pparaxan/xzls/commit/853c0db) | Provide lazy reference count code lenses for functions. | [Navigation and Code Lenses](Navigation-and-Code-Lenses) | Current behavior or regression coverage |
| [60b3de6](https://github.com/pparaxan/xzls/commit/60b3de6) | Add conservative extract and inline refactoring actions. | [Code Actions and Refactoring](Code-Actions-and-Refactoring) | Current behavior or regression coverage |
| [023bf6b](https://github.com/pparaxan/xzls/commit/023bf6b) | Document current feature availability and limits. | [Known Limits](Known-Limits) | Documentation |
| [8abf5e3](https://github.com/pparaxan/xzls/commit/8abf5e3) | Fix namespace calls incorrectly consuming an implicit receiver. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [1e5dc4e](https://github.com/pparaxan/xzls/commit/1e5dc4e) | Refine repository introduction text. | [Home](Home) | Documentation |
| [ea23277](https://github.com/pparaxan/xzls/commit/ea23277) | Handle relative global cache paths when resolving dependencies. | [Builds and Dependencies](Builds-and-Dependencies) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [820a1e7](https://github.com/pparaxan/xzls/commit/820a1e7) | Use XZLS configuration namespace and accept pushed settings. | [Project Configuration](Project-Configuration) | Current behavior or regression coverage |
| [9305f52](https://github.com/pparaxan/xzls/commit/9305f52) | Recover failed build metadata on project saves and file changes. | [Builds and Dependencies](Builds-and-Dependencies) | Current behavior or regression coverage |
| [a609870](https://github.com/pparaxan/xzls/commit/a609870) | Initialize diagnostics for unsupported coercions. | [Diagnostics and Checks](Diagnostics-and-Checks) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [3f33a5a](https://github.com/pparaxan/xzls/commit/3f33a5a) | Avoid emitting unwritten tracing buffer bytes. | [Development](Development) | Maintenance, compatibility, tests or documentation; not a separate editor command |
| [49d128e](https://github.com/pparaxan/xzls/commit/49d128e) | Explain why undefined scratch/output storage is safe before use. | [Diagnostics and Checks](Diagnostics-and-Checks) | Source explanations; not a new suppression directive |
| [adc54b6](https://github.com/pparaxan/xzls/commit/adc54b6) | Support inherited project configuration and path scoped settings. | [Project Configuration](Project-Configuration) | Current behavior or regression coverage |
| [b8f5b03](https://github.com/pparaxan/xzls/commit/b8f5b03) | Support per file check exclusions with .xzlsignore. | [Ignoring Checks](Ignoring-Checks) | Current behavior or regression coverage |

## Keeping this complete

For a new commit, ask whether it changes a current user operation, a setting/default, a completion/action label, documentation syntax, runtime/build compatibility, or a known limit. Update the relevant guide and reference rather than merely appending a release-note sentence. A removed UI action must not remain in a list of things a beginner is told to click.
