# Server commands and protocol

This page is for editor-extension authors and advanced users. A beginner can use
the ordinary menus described elsewhere without sending JSON requests manually.
XZLS speaks the Language Server Protocol over standard input/output.

## Standard capabilities

| Capability/request family | User-facing guide |
| --- | --- |
| Completion, builtin/path/member suggestions | [Completion](Completion-and-Snippets) |
| Signature help | [Everyday editing](Everyday-Editing) |
| Hover | [Hover and documentation](Hover-and-Documentation) |
| Declaration/definition/type definition | [Navigation](Navigation-and-Code-Lenses) |
| References, rename/prepareRename, document highlights | [Navigation](Navigation-and-Code-Lenses) |
| Document/workspace symbols | [Navigation](Navigation-and-Code-Lenses) |
| Prepare/incoming/outgoing call hierarchy | [Navigation](Navigation-and-Code-Lenses) |
| Folding and selection ranges | [Navigation](Navigation-and-Code-Lenses) |
| Semantic tokens, full/range according to client support | [Highlighting](Inlay-Hints-and-Highlighting) |
| Inlay hints | [Hints](Inlay-Hints-and-Highlighting) |
| Code actions and fix-all | [Code actions](Code-Actions-and-Refactoring) |
| CodeLens list/resolve | [Reference lenses](Navigation-and-Code-Lenses) |
| Document/range/on-type formatting | [Formatting](Formatting) |
| Publish diagnostics, progress and supported refresh requests | [Diagnostics](Diagnostics-and-Checks) |
| Workspace configuration/folders/watched files | [Project configuration](Project-Configuration) |
| File/folder willRenameFiles and didRenameFiles | [File-operation support](Navigation-and-Code-Lenses) |

Use the initialize result to discover the current server's advertised capabilities.
Do not assume an old release has every method in this source edition.

Document synchronization uses open/close, incremental changes, and save notifications.
The server coalesces queued edits while preserving request boundaries. Clients must
still send correctly ordered versions/ranges; coalescing does not repair a broken
client's text synchronization.

## Custom inspections

The current source advertises these `workspace/executeCommand` names:

- `xzls.viewComptime`
- `xzls.viewMemoryLayout`
- `xzls.ssr`

Inspection commands take one argument object shaped like a hover request:

```json
{
    "command": "xzls.viewComptime",
    "arguments": [
        {
            "textDocument": { "uri": "file:///path/to/main.zig" },
            "position": { "line": 10, "character": 8 }
        }
    ]
}
```

This is the request's **params**, not a full JSON-RPC envelope. Lines and characters
are zero-based, and character offsets must use the encoding negotiated at initialization.
Replace the URI/position with an actual open document/symbol.

Equivalent custom request methods exist as `xzls/viewComptime` and
`xzls/viewMemoryLayout`, using the argument object directly as params.

Comptime results can contain `name`, `type_name`, `is_type`, optional `value_str`,
and `members` entries containing `name`, `kind`, and `type_str`.
Memory-layout results contain `type_name`, `size`, `alignment`, and `fields` entries
with `name`, `offset`, `size`, and `alignment`. Unsupported targets can return `null`.

The execute-command inspection handlers can also emit a `window/showMessage`
notification. An extension should account for that if it additionally presents the
returned data. A working protocol command does not imply a built-in standard menu
item: memory-layout inspection is normally exposed through hover.

## Structural search and replace

```json
{
    "command": "xzls.ssr",
    "arguments": [
        {
            "query": "legacy.add($a, $b) ==>> modern.add($a, $b)",
            "uri": "file:///path/to/main.zig"
        }
    ]
}
```

Use `xzls/ssr` with the argument object directly for the custom request form.
`pattern` and `replacement` can be supplied instead of `query`. Omitting `uri`
targets the workspace documents currently known to the store. The result is a
workspace edit: the client must apply/review it. See [SSR limitations](Structural-Search-and-Replace).

## Configuration and reference commands

Current workspace-configuration requests use section `xzls`. The server also accepts
supported pushed settings, including a namespaced object or the flat settings object.
Legacy wire compatibility is not a reason to advertise obsolete editor setting aliases.

A resolved reference lens uses `editor.action.showReferences` with a document URI,
position, and reference locations. A VS Code integration must convert protocol
objects into the editor's URI/Position/Location objects before executing that command.
Other clients need an equivalent command handler to make lens clicks useful.

The removed package-graph command is not part of this interface. Do not invent
custom method names for features that are already standard LSP requests.
