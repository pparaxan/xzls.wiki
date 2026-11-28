# Known limits and removed features

This page keeps old screenshots, commit messages, and menu items from being mistaken
for current behavior. A server feature also needs client support to appear in an editor.

## Deliberately absent or limited

- **Auto-import completion:** removed. Completion does not insert a missing import
  declaration for an unknown symbol. Ordinary import/path completion remains.
- **Full compiler diagnostics on all unsaved text:** not provided. Live parsing,
  AST checks and eager analysis are not a complete compiler semantic pass.
- **Arbitrary compile-time evaluation:** not provided. View Comptime uses the
  analysis/type/value information XZLS can resolve.
- **General extraction/inlining:** current refactorings support a conservative subset;
  selection must be the supported local initializer, and effectful/capture-sensitive
  cases can be declined. See [refactoring](Code-Actions-and-Refactoring).
- **Run/Debug server lenses:** not provided by the reference-count CodeLens feature.
  The editor extension can supply Run/Debug independently.
- **Type-safe SSR migrations:** SSR matches supported syntax shapes, not the meaning
  or side effects of every expression.
- **Guaranteed type inference:** complex dynamic builds, generic programs, incomplete
  code and unresolved imports can still produce unknown types or missing suggestions.
- **Every-file rename rewriting:** import edits cover loaded documents and appropriate
  editor file-operation notifications; they do not rewrite arbitrary strings on disk.
- **Per-file compiler toolchains:** one running server uses one compiler/library/cache
  set. Process settings are not valid per-file overrides.
- **Complete gitignore/regex syntax:** `.xzlsignore` and config rules implement their
  documented glob subsets. Config path rules are not clangd regular expressions.
- **Diagnostic-code suppression/severity remapping:** no generic clangd-style diagnostic
  code catalog, `Suppress` array, or severity-remapping system is implemented here.
  Use the actual check toggles/path rules/ignore mechanism.

## Removed interfaces

The package-graph inspection command/action was removed. Auto-import settings were
removed with that completion feature. Dedicated memory-layout and insert-value/layout
comment code actions were removed from the menu; memory-layout hover remains.

The current source still advertises/handles an advanced memory-layout protocol
command/request. Its existence does not mean the removed menu actions came back.
Use [the current protocol reference](Server-Commands-and-Protocol), rather than an old
commit's list of menu titles.

Old configuration aliases such as `enable_zlint`, `zlint_orphans`,
`zlint_suppressed_errors`, `zlint_unsafe_undefined`, `filter_translate_c`, and
`auto_import_on_completion` are not controls to add to current project config.
`skip_std_references` is still accepted as a compatibility field but has no current effect.

## Version differences

This wiki describes the reviewed checkout, through `b8f5b03`. A released binary can
predate project configuration, ignore files, refactoring, formatting, recovery fixes,
or other pages. Verify the actual installed binary before reporting a missing feature.
See [feature history](Feature-History-and-Coverage) for when behavior changed.
