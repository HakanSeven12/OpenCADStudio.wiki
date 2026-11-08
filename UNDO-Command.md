# UNDO (Command)

Undoes the last action, or the given number of actions.

| | |
|---|---|
| **Command** | `UNDO` |
| **Aliases** | `U` |
| **Shortcut** | Ctrl+Z |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
- Type `UNDO` to take back the last action.
- Type `UNDO <number>` to take back that many actions at once, for example `UNDO 5`.

## Notes
- If you ask for more steps than there are, everything that can be undone is undone. `UNDO 0` does nothing.
- When there is nothing left, the command line shows `Nothing to undo.`
- While a drawing command is running, undo steps that command back first (for example, it removes the last vertex of a polyline you are drawing) instead of undoing earlier work.
- While you edit a table cell, undo works on the text you are typing.
- Each drawing tab has its own undo history.
- Use [`REDO`](REDO-Command) to bring back what you undid.

## Related

[`REDO`](REDO-Command) · [`OOPS`](OOPS-Command) · [`U`](U-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
