# ISAVEBAK (System Variable)

Controls whether a backup copy (.bak) of a file is made when you save over it.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | No backup copy is made. |
| 1 | Before a file is overwritten, the old file is copied to a `.bak` file next to it. |

## Notes
- Automatic saves never make a backup copy.
- The same switch is in the Options dialog.

## Related

[`SAVE`](SAVE-Command) · [`SAVEFILEPATH`](SAVEFILEPATH-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
