# Build, test, and maintain XZLS

This page is optional. You do not need to build the server to use a compatible
downloaded release. A terminal runs commands; the repository's `build.zig` defines
the commands/steps available to `zig build`.

## Common commands

```sh
zig build
zig build -Doptimize=safe
zig build check test --summary all
zig build test -Dtest-filter='postfix'
zig build check -Dtarget=wasm32-wasi
```

`zig build` installs the normal executable under `zig-out/bin`.
`check` checks compilation; `test` runs the repository's test groups.
The current compiler's optimization names shown by `zig build --help` are
`debug`, `safe`, `fast`, and `small`. Use the spelling accepted by your compiler,
not an old copied optimization enum name.

WASI is a WebAssembly system interface target. Compiling for it does not mean
every native process-spawning/build-on-save feature is available in that environment.
Running its tests requires a compatible WASI runtime/preopens, not just the target flag.

## Project-specific build controls

| Flag | Purpose |
| --- | --- |
| `-Doptimize=debug/safe/fast/small` | Choose the compiler optimization/safety mode. |
| `-Dtarget=...`, `-Dcpu=...` | Choose the compilation target/CPU. |
| `-Dofmt=...`, `-Ddynamic-linker=...` | Override supported output/target details; use `--help` for your toolchain. |
| `-Dpie=true/false` | Control position-independent executable generation. |
| `-Dstrip=true/false` | Control stripping of executable metadata/debug information. |
| `-Duse-llvm=true/false` | Select the supported LLVM backend path. The build wires the linker selection accordingly. |
| `-Dtest-filter=...` | Filter compiled/run tests by a matching name; multiple values can be supplied as the build option permits. |
| `-Ddebug-allocator=true` | Force the debug allocator in release modes for investigation. |
| `-Denable-failing-allocator=true` | Deliberately inject allocation failure behavior; this is a debugging tool. |
| `-Denable-failing-allocator-likelihood=256` | Set the failure probability denominator, used when fault injection is enabled. |
| `-Denable-tracy=true` | Enable optional Tracy profiling integration. |
| `-Dtracy-allocation=true/false` | Include/exclude allocation profiling information. |
| `-Dtracy-callstack=6` | Select the profiling call-stack depth. |

Run `zig build --help` for the current build script and standard Zig build flags.
`release` creates release artifacts for the declared target matrix and needs the
archive tools named by the build (`tar` and `7z`). `test-analysis` runs the analysis
fixture group. CI also exercises supported native systems and a WASI path.

## Generate configuration files

The option source is `src/tools/config.json`. `src/Config.zig` and `schema.json` are
generated artifacts. Grouped project aliases live in
`src/tools/project_config_groups.zig`, shared with schema generation.

```sh
zig build gen
```

Do not hand-edit only the generated struct or only the schema and expect the
configuration surfaces to stay synchronized. The `config-gen` step runs the
configuration-generation tool with supplied arguments; the tool can also generate
the shipped language-reference/builtin metadata.

For the separate VS Code extension checkout:

```sh
node scripts/sync-xzls-settings.cjs /path/to/xzls/schema.json
npm test
npm run typecheck
npm run lint
npm run package
```

That script updates the extension's setting map and bundled JSON schema, keeping
grouped JSON blocks out of the flat editor-setting controls.

## Runtime diagnostic controls

The executable supports `--config-path`, `--log-file`, `--log-level`,
`--enable-stderr-logs`, and `--disable-lsp-logs`, plus help/version/env commands.
`--log-level` accepts `err`, `warn`, `info`, or `debug`. `xzls env` reports the
startup environment/config/log paths; it is not a per-document dump of all inherited
project rules. See [troubleshooting](Troubleshooting) before enabling noisy logs.

## Maintaining this wiki

Add a beginner explanation, an example, the relevant setting, and a real limitation
when a feature changes. Check the actual code/test behavior as well as the commit
title. Keep [history coverage](Feature-History-and-Coverage), every settings entry,
the snippet/postfix catalog, and `_Sidebar.md` synchronized. Removed actions belong
on [known limits](Known-Limits), not in current “click this” instructions.
