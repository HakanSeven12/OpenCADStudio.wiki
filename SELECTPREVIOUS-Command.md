# SELECTPREVIOUS (Command)

Selects again the set of objects that the last command started with.

| | |
|---|---|
| **Command** | `SELECTPREVIOUS` |
| **Web app** | Available |
| **Since** | 2026.44.0 |

## Usage
1. Type `SELECTPREVIOUS`.
2. The previous selection set is selected again. The command line reports how many objects are selected.

## Notes
- The set is captured each time you start a command with objects selected, and by [`SELECT`](SELECT-Command).
- If there is no previous selection, an error is shown.

## Related

[`SELECT`](SELECT-Command) · [`SELECTALL`](SELECTALL-Command) · [`DESELECT`](DESELECT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
