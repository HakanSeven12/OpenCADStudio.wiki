# OLEQUALITY (System Variable)

Sets the plot quality that new OLE objects get.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 3 (automatic) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | Monochrome |
| 1 | Low quality graphics |
| 2 | High quality graphics |
| 3 | Automatic (new objects get high quality graphics) |

## Notes
- The value is written to each OLE object placed with [`INSERTOBJ`](INSERTOBJ-Command). Objects already in the drawing are not changed.
- A value outside 0 to 3 is refused.

## Related

[`INSERTOBJ`](INSERTOBJ-Command) · [`OLEFRAME`](OLEFRAME-System-Variable) · [`OLEHIDE`](OLEHIDE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
