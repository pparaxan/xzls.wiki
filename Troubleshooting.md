# Troubleshooting

Start with one source file and one symptom. Keep the exact error message and the
executable/compiler versions. A missing hover is not always a crashed server.

## No features anywhere

1. Check that the file's language mode is Zig and its extension is `.zig` or `.zon`.
2. Check that your Zig integration starts **XZLS**, using the intended executable.
3. Run `xzls --version` and `zig version` in the relevant local/remote environment.
4. Open the editor's language-server output. Look for startup or process-exit errors.
5. Check that another Zig extension is not running a competing server.

In Gram/Zed, **dev: open language server logs** can expose a server log/RPC view,
depending on the editor version. Enable RPC logging and trigger one Hover or Go to
Definition operation. In VS Code, use the XZLS output command and
`zig.xzls.trace.server` when protocol tracing is useful.

## Local names work, imported members do not

For example, `webgpu` might navigate to your `const webgpu = @import("webgpu");`
declaration while `webgpu.VertexAttribute` returns no result. That can indicate
missing/stale build module metadata, not a dead transport.

Read the log for build-server `EndOfStream`, `BrokenPipe`, missing package, or build
evaluation failures. Check that the project builds/evaluates under the configured
Zig version. Save the relevant source/build files after fixing the build. Current
XZLS retries failed metadata loads on project saves and watched file changes.
Saving `build.zig` explicitly requests a reload too.

The source fallback helps with supported declared paths and dependency APIs, but
cannot infer arbitrary dynamic build logic. Do not rename your entry file to a
special filename as a general workaround.

## The process is alive but the editor looks dead

Keep it running long enough to gather evidence if you can reproduce the issue:

- Does the editor send a request when you hover?
- Does XZLS reply with a result, with `null`, with an error, or not at all?
- Do local declarations work while imported members fail?
- Is the process using CPU, or waiting?

An immediate `null` response means the request completed without a resolved result.
An idle process waiting for input is different from a worker stuck analyzing code.
Neither fact alone establishes what the editor is doing. Logs and, for advanced
debugging, a thread stack can distinguish these cases. Debugger attachment may
require OS permissions; do not kill the only reproduction before collecting evidence.

After collecting useful details, restarting is a recovery step, not a diagnosis.
A rebuilt executable is loaded only on a new server process.

## Completion disappears while code is unfinished

XZLS recovers useful context around many unfinished fields, initializers, switch
cases, and missing semicolons. It is still best effort. Finish the nearest declaration
or delimiter and retry. A single malformed region should not be treated as proof
that every server feature is intentionally disabled on invalid source.

## My config is ignored or rejected

Use the exact filename `xzls.json` and current keys from [settings](Settings-Reference).
Use valid JSON. Do not duplicate a flat key and its grouped equivalent. `If` belongs
inside an `Overrides` entry, path patterns are arrays of globs, and process settings
are not allowed in per-file overrides. Old `zlint_*`/auto-import switches are not current options.

If using `--config-path`, remember its priority over discovered project settings.
For compiler overrides, use a workspace-root config and an actual executable path.
An explicit startup file/global config has different scope from a nested project file.

## JSON config has no suggestions

Ensure the editor's JSON language server is running. Add the schema declaration,
or use the VS Code extension's bundled schema association. A local schema path
helps when the feature is not yet pushed to the public schema URL. XZLS itself does
not supply ordinary JSON completion.

## A warning seems wrong

Compare it with the compiler's result. Extra checks and generic inference have
limits. For a `SAFETY` warning, put the comment immediately above the declaration
and explain the true initialization order. For file-wide exclusions use
[`.xzlsignore`](Ignoring-Checks); compiler errors will remain. For a false resource
warning, check [release annotations](Resource-Cleanup-and-Release-Annotations).

## Useful bug report

Include XZLS/Zig/editor versions, OS/architecture, the smallest source/build example,
relevant config/ignore rules, the operation performed, and a short RPC/log excerpt.
Remove private tokens and unrelated personal information before posting logs.
Do not include an entire workspace when a few declarations reproduce the issue.
