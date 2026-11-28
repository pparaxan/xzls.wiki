# Navigation and code lenses

Navigation helps you move between a name and the code connected to it. It is more
precise than searching for a word because two unrelated functions can have the same name.
Your editor supplies the menu items and key bindings.

## Definition, declaration, and type definition

- **Go to Definition** asks where a symbol is implemented/declared in the source.
- **Go to Declaration** asks for the declaration recognized by the language server.
- **Go to Type Definition** asks where the symbol's type is defined.

In Zig the first two destinations often coincide. Type-definition navigation can
follow a function's return type in supported cases, rather than stopping at the
function's own declaration. Aliases, imported declarations, labels, error/optional
payloads, and container fields are supported when analysis can resolve them.

In VS Code, `F12`, the context menu, and **Peek Definition** are common entry points.
Other editors can use different shortcuts or modifier-click behavior.

## References and rename

**Find References** lists connected uses of a declaration. **Rename Symbol** edits
the declaration and uses XZLS identifies. In VS Code, `Shift + F12` and `F2` are common
bindings, but always check your keymap.

References/renaming include supported names inside inline `asm` blocks. That does
not mean every string in an assembly template or every generated name is semantically
tracked. Inspect the editor's preview before accepting a large rename.

Rename a source **symbol** with Rename Symbol. Rename a **file** through the editor's
file explorer if you want its LSP file-operation support to participate.

## Renaming files and folders

When the editor sends the appropriate rename requests/notifications, XZLS can update
relative `.zig` and `.zon` import strings in loaded documents. It considers both a
moved import target and a moved source file whose relative path changes. Directory
matching respects boundaries so a folder `src` does not accidentally match `src-old`.
Open unsaved document contents are preserved when their URIs move.

This does not rewrite every arbitrary string, update every unopened file on disk,
or discover a filesystem rename performed without an editor notification. Named
build-module imports are different from relative file imports.

## Symbols, highlights, and callers

- **Document symbols / outline** lists declarations in the current file.
- **Workspace symbols** searches symbols in the workspace documents XZLS knows about.
- **Document highlights** marks connected occurrences in the current file.
- **Call hierarchy** shows supported incoming and outgoing function-call relationships.
- **Selection ranges** let a supporting editor expand a selection to larger syntax units.
- **Folding ranges** let the editor collapse supported code/comment regions.

Folding and expanding a selection change the editor view/selection, not the code's
meaning. The editor must expose a command for each capability.

## Reference-count CodeLens

An annotation such as **3 references** above a function is a CodeLens. XZLS first
lists function locations; it computes reference counts when the editor resolves a
lens. That avoids doing all reference searches up front. The declaration itself is
not counted as a use.

Clicking the annotation asks the editor to show those references. The current server
uses `editor.action.showReferences`, which the client must support/translate.
An editor can display the count while lacking support for the click command.

XZLS's server lenses are reference lenses. Run/Debug annotations in the VS Code
extension are separate extension features. There is no server setting to pretend
that those Run/Debug commands are part of the reference-count capability.
