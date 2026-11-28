# Inlay hints and highlighting

An **inlay hint** is a faint label drawn between your source characters. It is not
part of the file. For example, a call written as `add(20, 22)` might visually show
parameter labels resembling `a: 20` and `b: 22`. You did not type those names into
the call, and copying the source normally does not copy the visual labels.

## Which hints can appear

- Inferred types of variables without an explicit annotation.
- Types of struct/union literal fields in supported contexts.
- Parameter names at function calls.
- Parameter-name information for supported builtin calls.

XZLS avoids some redundant type hints when an initializer already spells the type,
such as `@as(T, value)` or an explicit typed initializer in supported cases.
You can also hide parameter labels that repeat the supplied identifier or its last
token. These are readability choices, not changes to type checking.

```json
{
    "InlayHints": {
        "VariableTypes": true,
        "FieldTypes": true,
        "ParameterNames": true,
        "Builtins": true,
        "ExcludeSingleArgument": true,
        "HideRedundantParamNames": false,
        "HideRedundantParamNamesLastToken": false
    }
}
```

Put these settings in `xzls.json`. Each field maps to a flat server option listed in
[the complete settings reference](Settings-Reference). Your editor may also have a
master inlay-hint switch; a server setting cannot make an editor draw disabled hints.
Path overrides can reduce visual noise in generated files without disabling analysis.

## Semantic highlighting

Basic syntax highlighting colors text from its spelling. **Semantic tokens** add
what XZLS understands about a name: for example, whether it represents a type,
function, parameter, field, or variable. The editor's theme decides the resulting colors.

```json
{
    "SemanticTokens": { "Level": "full" }
}
```

- `full` requests the server's full semantic information.
- `partial` limits output to information requiring semantic analysis, letting the
  editor's syntax grammar cover more of the rest.
- `none` disables semantic-token output.

An editor can request whole-document or ranged tokens according to the advertised
capabilities. Some clients intentionally use a ranged strategy to avoid visual artifacts.
Turning semantic tokens off does not disable completion or diagnostics.

If a hint disappears while you type an incomplete expression, XZLS may temporarily
lack the expected type. If all imported types disappear together, investigate
[dependency/build metadata](Troubleshooting) rather than assuming your theme broke.
