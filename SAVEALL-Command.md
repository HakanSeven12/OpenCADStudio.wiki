# SAVEALL (Command)

Saves every open drawing that already has a file, without closing any of them.

| | |
|---|---|
| **Command** | `SAVEALL` |
| **Web app** | In the web app every changed drawing that has been saved before is downloaded in one pass. |
| **Since** | 0.7.0 |

## Usage
1. Type `SAVEALL`.
2. Each open drawing with a file is saved to that file. The command line reports how many drawings were saved.

## Notes
- Drawings that have never been saved are skipped. The report says how many still need [`SAVEAS`](SAVEAS-Command).
- A drawing that is already being saved is skipped with a note.
- If one drawing fails to save, an error names it and the others are still saved.
- Saving is refused in a read-only session.

## Related

[`SAVE`](SAVE-Command) · [`SAVEAS`](SAVEAS-Command) · [`CLOSEALL`](CLOSEALL-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
