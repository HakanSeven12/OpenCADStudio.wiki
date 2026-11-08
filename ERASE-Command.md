# ERASE (Command)

<img src="images/icons/erase.svg" width="32" alt="">

Removes the selected objects from the drawing.

| | |
|---|---|
| **Command** | `ERASE` |
| **Aliases** | `E` |
| **Ribbon** | Draw tab › Modify panel |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Select the objects to remove, then run `ERASE`. The objects are removed at once.
2. If nothing is selected, the command asks you to select objects. Pick them, then press Enter.

## Notes
- Objects on locked layers are skipped.
- [`OOPS`](OOPS-Command) brings back the objects removed by the last `ERASE`. [`UNDO`](UNDO-Command) also reverses it.
- Erasing an associative hatch removes its link to the boundary; the command line says so.
- In the Block Editor, a selected parameter or action is deleted when no objects are selected.
- Pressing the Delete key with objects selected also removes them.

## Related

[`OOPS`](OOPS-Command) · [`UNDO`](UNDO-Command) · [`SELECT`](SELECT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
