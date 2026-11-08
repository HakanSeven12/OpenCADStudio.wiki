# COLORTHEME (System Variable)

Switches the program window between the dark and the light theme.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 0 (Dark) |
| **Since** | 2026.36 |

## Values
| Value | Meaning |
|---|---|
| 0 | Dark theme. |
| 1 | Light theme. |

## Notes
- When read, the value is 1 if the background of the current theme is light, otherwise 0. The theme name is shown too.
- For other themes use [`COLORSCHEME`](COLORSCHEME-System-Variable).

## Related

[`COLORSCHEME`](COLORSCHEME-System-Variable) · [`OPTIONS`](OPTIONS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
