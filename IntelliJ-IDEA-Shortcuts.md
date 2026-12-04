# IntelliJ IDEA Shortcuts for Java Developers

A practical reference for becoming faster and more confident with IntelliJ IDEA while working on Java projects.

> **Default keymap:** Windows. Shortcuts can change if you use another keymap, customize IntelliJ, or have operating-system shortcuts that conflict with them. Check **Settings → Keymap** when a shortcut does not work.

## 1. Start with these 10 shortcuts

Learn these first. They solve common problems in everyday Java development.

| Shortcut | Action | Why it matters |
|---|---|---|
| `Shift + F6` | Rename | Safely rename a class, method, field, or variable and update its references. |
| `Alt + Enter` | Show intention actions / quick fixes | Add imports, implement methods, and apply useful code fixes. |
| `Alt + Insert` | Generate code | Generate constructors, getters, setters, and other common methods. |
| `Ctrl + B` | Go to declaration | Jump to the declaration of a class, method, or variable. |
| `Double Shift` | Search Everywhere | Find classes, files, symbols, settings, and actions. |
| `Ctrl + Alt + L` | Reformat code | Apply the project's formatting rules. |
| `Ctrl + Alt + M` | Extract Method | Move selected logic into a separate method. |
| `Ctrl + Shift + A` | Find Action | Search for an IntelliJ action when you do not know its shortcut. |
| `Ctrl + F8` | Toggle line breakpoint | Add or remove a breakpoint while debugging. |
| `Shift + F9` | Debug | Start the selected run configuration in debug mode. |

## 2. Code generation and coding assistance

| Shortcut | Action | When to use it |
|---|---|---|
| `Alt + Insert` | Generate | Create constructors, getters/setters, `toString()`, and more. |
| `Ctrl + O` | Override methods | Choose methods from a superclass to override. |
| `Ctrl + I` | Implement methods | Implement methods required by an interface or abstract class. |
| `Alt + Enter` | Intention actions | Add a missing import or see available fixes and improvements. |
| `Ctrl + Space` | Basic completion | Get suggestions for classes, methods, and variables. |
| `Ctrl + Shift + Space` | Type-matching completion | Get suggestions that fit the expected type. |
| `Ctrl + P` | Parameter information | See the parameters expected by a method or constructor. |
| `Ctrl + Q` | Quick documentation | Read documentation for a class or method without leaving the editor. |
| `Ctrl + Shift + Enter` | Complete current statement | Finish a statement and let IntelliJ add required syntax where possible. |
| `Ctrl + Alt + O` | Optimize imports | Remove unused imports and organize imports. |

### Example: Generate a constructor

Suppose your `Account` class has fields such as `name`, `accountNumber`, and `balance`.

1. Place the cursor inside the class.
2. Press `Alt + Insert`.
3. Select **Constructor**.
4. Select the fields that should be constructor parameters.
5. Confirm.

IntelliJ generates the constructor. Review the generated code to make sure it matches your design.

### Example: Implement an interface

When a class implements an interface but has not implemented its required methods:

1. Place the cursor inside the class.
2. Press `Ctrl + I`.
3. Select the methods.
4. Confirm.

**Important:** Code generation saves typing, but it does not decide whether a constructor, getter, setter, or override is appropriate. You still make that design decision.

## 3. Navigation: Understand a project faster

| Shortcut | Action | Example |
|---|---|---|
| `Double Shift` | Search Everywhere | Find `AccountService` without browsing folders. |
| `Ctrl + N` | Go to Class | Find a Java class by name. |
| `Ctrl + Shift + N` | Go to File | Find a file by filename. |
| `Ctrl + Alt + Shift + N` | Go to Symbol | Find a method or field by name. |
| `Ctrl + E` | Recent Files | Return to a file you recently edited. |
| `Ctrl + B` | Go to Declaration | Open the declaration of `withdraw()`. |
| `Ctrl + Alt + B` | Go to Implementation | Find the class that implements an interface method. |
| `Alt + F7` | Find Usages | Find where `withdraw()` is called. |
| `Ctrl + F12` | File Structure | See the methods and fields in the current class. |
| `Alt + 7` | Structure tool window | Browse the current file's structure. |
| `Ctrl + Alt + Left/Right` | Navigate Back/Forward | Return to the previous code location. |
| `Alt + Up/Down` | Previous/Next Method | Move between methods in the current file. |

### Do not confuse these shortcuts

| Shortcut | Question it answers |
|---|---|
| `Ctrl + B` | Where is this symbol declared? |
| `Alt + F7` | Where is this symbol used? |
| `Ctrl + Alt + B` | Where is this method implemented? |

These are especially useful when a Java project uses interfaces and multiple classes.

## 4. Editing code efficiently

| Shortcut | Action | When to use it |
|---|---|---|
| `Ctrl + D` | Duplicate line or selection | Duplicate a line before changing it. |
| `Ctrl + Y` | Delete line | Remove the current line quickly. |
| `Alt + Shift + Up/Down` | Move line up/down | Reorder a line without cutting and pasting. |
| `Ctrl + Shift + Up/Down` | Move statement up/down | Move a complete code statement. |
| `Ctrl + /` | Toggle line comment | Comment or uncomment a line. |
| `Ctrl + Shift + /` | Toggle block comment | Comment or uncomment a selected block. |
| `Ctrl + W` | Extend selection | Select a larger meaningful code section. |
| `Ctrl + Shift + W` | Shrink selection | Reduce the selected code section. |
| `Alt + J` | Select next occurrence | Edit repeated occurrences together. |
| `Ctrl + Alt + I` | Auto-indent lines | Correct indentation of selected lines. |
| `Shift + Enter` | Start new line | Start a new line without moving to the end of the current line. |

### Example: Multiple occurrences

If you need to edit repeated occurrences of the same word in a file:

1. Place the cursor on the word.
2. Press `Alt + J` to select the next occurrence.
3. Repeat to select more occurrences.
4. Type the replacement.

Use this for repeated text that should change together. For renaming Java symbols, prefer **Rename** (`Shift + F6`) because it understands code references.

## 5. Refactoring: Improve code safely

Refactoring changes the structure of code while keeping its intended behavior the same.

| Shortcut | Action | Example |
|---|---|---|
| `Shift + F6` | Rename | Rename `accNum` to `accountNumber`. |
| `Ctrl + Alt + M` | Extract Method | Move validation logic into `validateAmount()`. |
| `Ctrl + Alt + V` | Introduce Variable | Give a complex condition a meaningful name. |
| `Ctrl + Alt + F` | Introduce Field | Turn an expression or local value into a class field. |
| `Ctrl + Alt + P` | Introduce Parameter | Make a value an explicit method parameter. |
| `Ctrl + F6` | Change Signature | Change method parameters and update calls. |
| `F6` | Move | Move a class or member to another location. |
| `Alt + Delete` | Safe Delete | Remove a symbol after checking its usages. |
| `Ctrl + Alt + Shift + T` | Refactor This | Open refactoring options for the current code. |

### Extract Method vs Introduce Variable

- **Extract Method** (`Ctrl + Alt + M`) is useful when a block of logic deserves its own method.
- **Introduce Variable** (`Ctrl + Alt + V`) is useful when an expression needs a clear name.

For example, in a bank account withdrawal operation, you might extract a group of validation steps into a method, or introduce a boolean variable named `hasEnoughBalance` for a condition.

**Good habit:** Review the refactoring preview and resulting code. IntelliJ can perform the mechanical change, but you are responsible for choosing a clear design.

## 6. Debugging: Find the cause instead of guessing

| Shortcut | Action | Meaning |
|---|---|---|
| `Ctrl + F8` | Toggle Line Breakpoint | Pause execution at the selected line. |
| `Shift + F9` | Debug | Start the selected run configuration in debug mode. |
| `F8` | Step Over | Execute the current line without entering a called method. |
| `F7` | Step Into | Enter a method call to inspect its code. |
| `Shift + F8` | Step Out | Finish the current method and return to its caller. |
| `F9` | Resume Program | Continue until the next breakpoint or program end. |
| `Alt + F8` | Evaluate Expression | Evaluate an expression while paused. |
| `Alt + F9` | Run to Cursor | Continue execution until the cursor's line. |
| `Ctrl + F2` | Stop | Stop the running process. |

### Example: Debug a withdrawal

Imagine the balance becomes incorrect after calling `account.withdraw(100)`.

1. Put the cursor on the line that changes the balance.
2. Press `Ctrl + F8` to add a breakpoint.
3. Press `Shift + F9` to start debugging.
4. When execution pauses, inspect the current values in the Debug window.
5. Use `F8` to move line by line.
6. Use `F7` if you need to enter a called method.
7. Use `F9` to continue execution.

**Step Over vs Step Into:**

- Step Over runs a method call without opening its internal code.
- Step Into enters the method so you can inspect its behavior.

## 7. Find code, errors, and information

| Shortcut | Action | When to use it |
|---|---|---|
| `Ctrl + F` | Find in current file | Search for text in the open file. |
| `Ctrl + R` | Replace in current file | Replace text in the open file. |
| `Ctrl + Shift + F` | Find in Files | Search across project files. |
| `Ctrl + Shift + R` | Replace in Files | Replace text across project files. |
| `F2` | Next highlighted problem | Move to the next warning or error. |
| `Shift + F2` | Previous highlighted problem | Move to the previous warning or error. |
| `Ctrl + F1` | Error Description | Read a description of the highlighted error. |
| `Ctrl + Shift + A` | Find Action | Search for an IntelliJ feature by its name. |

### The shortcut to remember when you forget shortcuts

Press `Ctrl + Shift + A`, then type an action name such as **Generate Constructor**, **Optimize Imports**, or **Reformat Code**. IntelliJ searches for the action and shows its available shortcut.

## 8. Project and tool windows

| Shortcut | Action |
|---|---|
| `Alt + 1` | Project window |
| `Alt + 4` | Run window |
| `Alt + 5` | Debug window |
| `Alt + 6` | Problems window |
| `Alt + 7` | Structure window |
| `Alt + 9` | Version Control window |
| `Alt + F12` | Terminal |
| `Ctrl + Alt + S` | Settings |
| `Ctrl + Shift + F12` | Hide/show tool windows to maximize the editor |
| `Ctrl + E` | Recent Files |

## 9. IntelliJ features worth learning

Shortcuts are only one part of using an IDE well.

### Search Everywhere

Press `Double Shift`. Search for classes, files, symbols, settings, and actions from one place.

### Local History

Right-click a file or folder and open **Local History → Show History**. You can review earlier local changes and restore a previous version. It is useful, but it is not a replacement for Git.

### Code Inspections

IntelliJ highlights errors, warnings, unused code, and possible improvements while you work. Read the warning and understand it instead of automatically suppressing it.

### Structure

Use `Ctrl + F12` or `Alt + 7` to see the members of a class. This is helpful when a file contains many methods.

### Database tools

IntelliJ IDEA's database features can help you explore database connections, tables, and SQL. Available database functionality depends on the IntelliJ IDEA edition and version.

### Refactor This

Press `Ctrl + Alt + Shift + T` to see refactoring actions available for the current code.

## 10. A simple memorization plan

Do not try to memorize every shortcut at once.

### First: Daily essentials

- [ ] `Shift + F6` — Rename
- [ ] `Alt + Enter` — Quick fixes
- [ ] `Alt + Insert` — Generate code
- [ ] `Ctrl + B` — Go to declaration
- [ ] `Double Shift` — Search Everywhere
- [ ] `Ctrl + Alt + L` — Reformat code
- [ ] `Ctrl + Shift + A` — Find Action

### Next: Project navigation and refactoring

- [ ] `Ctrl + E` — Recent files
- [ ] `Ctrl + F12` — File structure
- [ ] `Alt + F7` — Find usages
- [ ] `Ctrl + Alt + B` — Go to implementation
- [ ] `Ctrl + Alt + M` — Extract Method
- [ ] `Ctrl + Alt + V` — Introduce Variable

### Then: Debugging

- [ ] `Ctrl + F8` — Toggle breakpoint
- [ ] `Shift + F9` — Debug
- [ ] `F8` — Step Over
- [ ] `F7` — Step Into
- [ ] `Shift + F8` — Step Out
- [ ] `F9` — Resume

## 11. Check or change your keymap

If a shortcut does not work:

1. Press `Ctrl + Alt + S` to open Settings.
2. Select **Keymap**.
3. Check that the selected keymap is **Windows**.
4. Search for the action by name to see its assigned shortcut.
5. If needed, assign a different shortcut.

Some shortcuts can conflict with Windows, graphics drivers, keyboard layouts, or other applications. Function keys may also require the `Fn` key on some laptops.

## Official JetBrains references

- [Predefined Windows keymap](https://www.jetbrains.com/help/idea/reference-keymap-win-default.html)
- [Configure keyboard shortcuts](https://www.jetbrains.com/help/idea/configuring-keyboard-and-mouse-shortcuts.html)
- [Troubleshoot keyboard shortcuts](https://www.jetbrains.com/help/idea/keyboard-shortcuts-troubleshooting.html)
- [Write and edit source code](https://www.jetbrains.com/help/idea/working-with-source-code.html)

---

**Remember:** The goal is not to use shortcuts just to type faster. Use IntelliJ to navigate unfamiliar code, understand behavior, refactor safely, and debug problems systematically.
