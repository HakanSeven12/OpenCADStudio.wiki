# OLEFRAME (System Variable)

Controls whether the frames of OLE objects are shown and plotted.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 2 (shown but not plotted) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | OLE frames are hidden. |
| 1 | OLE frames are shown and plotted. |
| 2 | OLE frames are shown but not plotted. |

## Notes
- A value outside 0 to 2 is refused.

## Related

[`INSERTOBJ`](INSERTOBJ-Command) · [`OLEHIDE`](OLEHIDE-System-Variable) · [`OLEQUALITY`](OLEQUALITY-System-Variable) · [`FRAME`](FRAME-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
