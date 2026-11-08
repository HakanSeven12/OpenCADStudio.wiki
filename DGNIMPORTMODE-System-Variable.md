# DGNIMPORTMODE (System Variable)

Sets where DGN import puts the imported content.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 0 (New drawing) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | Import into a new drawing. |
| 1 | Import into the current drawing, keeping its own definitions. |
| 2 | Import into the current drawing, with prefixed names for the imported definitions. |

## Notes
- Used by [`DGNIMPORT`](DGNIMPORT-Command).

## Related

[`DGNIMPORT`](DGNIMPORT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
