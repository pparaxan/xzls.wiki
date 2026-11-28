# Builds and dependencies

`build.zig` describes how a Zig project is built. `build.zig.zon` is package metadata:
it can name dependencies and other package information. A dependency is another
package or source module your project uses.

An import like `@import("../geometry.zig")` names a relative file. An import like
`@import("webgpu")` names a module supplied by the build configuration. XZLS needs
the build's module mapping to understand that second form.

## Editing build.zig.zon

ZON resembles a Zig initializer rather than JSON: fields use `.name = value` syntax.
XZLS offers supported package-field completions and hover explanations. In the
current implementation these include:

| Field | What it describes |
| --- | --- |
| `name` | The package's name, written as a suitable enum literal. |
| `version` | The package's semantic-version string. |
| `fingerprint` | Package identity information; use a valid value from the compiler's package workflow. |
| `minimum_zig_version` | The package's minimum compatible Zig version. |
| `dependencies` | Named packages needed by the build. |
| `paths` | Files/directories included in the package. |
| Dependency `url` | Where a remote dependency is obtained. |
| Dependency `hash` | The expected package-content hash. |
| Dependency `path` | A local dependency path. |
| Dependency `lazy` | Whether fetching is deferred until requested by the build. |

Completions preserve the surrounding dot/initializer context in supported cases.
Inserted example names, versions, paths and hashes still need to be replaced with
real package data. A snippet's example version is not XZLS's runtime requirement.
The server does not silently add a dependency to the package just because you typed
an unknown symbol elsewhere.

## How XZLS learns a build

XZLS communicates with Zig's build system and loads the resulting module graph.
It can also use conservative source-based fallbacks for explicitly declared module
paths and dependency build APIs. It does not require the main source to be named
`main.zig`; a declared root such as `app/sola.zig` can be resolved.

Build-script completion can resolve supported dependency APIs from local dependency
paths, cached packages, and vendored package paths without requiring every edited
build script to evaluate successfully. Dependency **build APIs** and a dependency's
exported **runtime module** are different targets; XZLS tries to use the correct one.

The fallback follows declarations it can understand rather than guessing a universal
file such as `src/main.zig`. Highly dynamic build logic, imported helper scripts,
missing packages, and complex module graphs may still require working compiler metadata.
Functions merely named `create` in build scripts are not automatically allocator leaks.

## Build-on-save

Build-on-save asks a real project build to provide compiler diagnostics. The default
`enable_build_on_save` is `null`: automatic behavior can use a project `check` step
when supported. Explicit `true` enables it; `false` disables it. File-watch support
depends on the operating system/compiler, and some configurations use manual save
updates instead of continuous watch behavior.

```json
{
    "Build": {
        "OnSave": true,
        "Arguments": ["check"]
    }
}
```

`Build.Arguments` configures build-on-save arguments. It is not a list of arbitrary
language-server compiler flags or a replacement for every build-configuration input.
The extension can instead run its own `zig build --watch` provider, selected with
`zig.buildOnSaveProvider`; avoid accidentally running competing providers.

Build diagnostics generally describe saved files. XZLS's normal live checks are
not complete compiler semantic checking of all unsaved buffers.

## Recovery after a broken build

An interrupted/failed metadata load can leave named imports unresolved even while
local hover still works. XZLS now remembers failed loads and retries them on relevant
project saves and watched source changes. A reload requested during a failing load
is retained. Saving `build.zig` explicitly requests a build configuration reload too.

These recovery paths do not guarantee that a genuinely invalid build becomes valid
or that all dynamic build-input changes can be inferred automatically. See
[troubleshooting](Troubleshooting) for distinguishing missing metadata from a hung server.

## Build metadata compatibility file

The current loader still recognizes a file named **`zls.build.json`** next to
`build.zig`. This is a legacy filename, not the general project-settings file.
Do not assume `xzls.build.json` is recognized.

```json
{
    "relative_builtin_path": "generated/builtin.zig",
    "build_options": [
        { "name": "target", "value": "x86_64-linux" },
        { "name": "some_boolean_option" }
    ]
}
```

`relative_builtin_path` supplies a builtin-module path relative to the build file.
Each `build_options` entry becomes `-Dname=value`, or `-Dname` if the value is omitted.
Only use option names your build script actually defines. This configures build
metadata loading; it is separate from `Build.Arguments` for build-on-save.

For normal feature preferences, use [`xzls.json`](Project-Configuration) instead.
