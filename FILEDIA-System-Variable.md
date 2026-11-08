# FILEDIA (System Variable)

Controls whether file commands show a file dialog or ask for the file name on the command line.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | File commands ask for the file name on the command line. |
| 1 | File commands show a file dialog. |

## Notes
- It affects commands that have a command-line form, such as opening, saving, attaching references and underlays, and importing files.
- While a script runs, file commands always ask on the command line.

## Related

[`FILEASSOC`](FILEASSOC-System-Variable) · [`OPEN`](OPEN-Command) · [`SAVE`](SAVE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
