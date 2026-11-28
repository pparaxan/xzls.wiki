# Your first editing exercise

Create `hello.zig` and paste the following complete program:
```zig
const std = @import("std");

fn add(a: u32, b: u32) u32 {
    return a + b;
}

pub fn main() void {
    const answer = add(20, 22);
    std.debug.print("answer: {d}\n", .{answer});
}
```
Save it. You can run it from a terminal with `zig run hello.zig`.
The following exercises demonstrate editor assistance without requiring a build.

## Ask what something means

Leave your mouse over `answer` or use your editor's **Hover** command. XZLS can
show its inferred type. Hover over `add` to see the function signature: its name,
parameters, and result type. Hovering a supported keyword such as `return` can show
language-reference documentation.

The popup is information, not source code. Editing the popup does not edit your file.
Learn more in [hover and documentation](Hover-and-Documentation).

## Get a suggestion

Inside `main`, start typing `std.deb` and open the completion menu. In VS Code,
`Ctrl + Space` commonly requests it manually. Choose `debug`, then type `.` and
choose `print`. Selecting an item can insert more than its name when snippets are
enabled. `Tab` commonly moves between the inserted placeholders.

A completion is a suggestion, not proof that the finished expression is correct.
You still need appropriate argument values and punctuation.

## Jump to code instead of searching text

Put the cursor on `add` in `add(20, 22)` and choose **Go to Definition**. In a
default VS Code keymap, `F12` commonly does this. You should arrive at `fn add`.
Use the editor's back navigation to return. **Find References** shows the places
that use the name; **Rename Symbol** changes the connected uses together.

## Ask for a fix

Change `const answer` to `var answer` without assigning to it again. Zig can report
that the variable is never mutated. Put the cursor on the reported declaration and
use **Quick Fix / Code Action**, commonly `Ctrl + .` in VS Code (or your preferred
choice of IDE, but we'll just be calling it "VS Code"). If offered, **Replace 'var'
with 'const'.** restores the more precise declaration.

Read the action title before accepting it. Some actions remove text or change
error-handling behavior. Undo is your friend, and [the action guide](Code-Actions-and-Refactoring)
explains the individual choices.

## Keep typing through incomplete code

While you type an unfinished field, switch case, or initializer, the file may
temporarily be invalid Zig. XZLS tries to preserve useful context so unrelated
completion, hover, and hints can continue. Recovery is best effort: a malformed
region can still prevent a particular type from being understood.

Save often, review diagnostics, and compile/test your program. Editor assistance
helps you work; it does not replace checking that the program behaves as intended.
