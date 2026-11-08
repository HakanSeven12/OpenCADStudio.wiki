# PLOTOFFSET (System Variable)

Sets where the plot offset is measured from.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 0 (Printable area) |
| **Since** | 2026.38 |

## Values
| Value | Meaning |
|---|---|
| 0 | The offset is measured from the corner of the printable area. |
| 1 | The offset is measured from the edge of the paper. |

## Notes
- It applies to the X and Y offset in the [`PLOT`](PLOT-Command) dialog.
- Only 0 and 1 are accepted.

## Related

[`PLOT`](PLOT-Command) · [`PLOTROTMODE`](PLOTROTMODE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
