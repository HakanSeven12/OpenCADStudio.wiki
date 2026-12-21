# REDO (Command)

Reverses the last `UNDO`.

| | |
|---|---|
| **Command** | `REDO` |
| **Shortcut** | Ctrl+Shift+Z · Ctrl+Y |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Run the command. The last step that was undone is done again. One `REDO` brings back everything that one `UNDO` took back.

## Notes
- While you edit a table cell, the command redoes the last text change in the cell instead.
- The Redo button on the Quick Access Toolbar has a list that redoes several steps at once. The list, and the list of the Undo button, show one row for each command.

## Related

[`UNDO`](UNDO-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
